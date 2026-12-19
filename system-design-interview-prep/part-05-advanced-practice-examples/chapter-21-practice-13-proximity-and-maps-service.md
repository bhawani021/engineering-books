# Chapter 21 — Practice 13 — Design a Proximity & Maps Service (Yelp / Google Maps)

*System Design Interview Preparation: From Zero to Offer · Part 5 — Advanced Practice Examples (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 21 of 60 · Practice 13 of 50 (Level 3 — Advanced) · Previously: Ride-Hailing System (Uber / Lyft) · Now: Proximity & Maps Service (Yelp / Google Maps) · Next: Distributed Job Scheduler  
> **One-sentence big idea:** Serve billions of nearby-place lookups from a tiny in-memory Quadtree/Geohash index separated from full business details, deliver pre-rendered map tiles from a CDN, and compute fast ETAs over tiled road graphs with live traffic speeds.

---

## Step 1 (R): Clarifying Requirements

Unlike Uber (where cars move every 4 seconds), a Proximity & Maps service like Yelp or Google Maps is **overwhelmingly read-heavy**: coffee shops rarely move, while millions of users pan maps, search nearby places, and ask for driving directions every minute.

**Functional requirements:**
- **Nearby business search (Proximity):** Given `(lat, lng, radius, category)`, return matching businesses sorted by distance or rating.
- **Business details:** View address, hours, photos, and reviews for any selected place; allow business owners to add/update listings.
- **Interactive map display:** Pan and zoom smoothly from whole-world view down to individual street buildings.
- **Turn-by-turn routing & live ETA:** Compute the fastest route between Point A and Point B using live traffic speeds.

**Non-functional requirements:**
- **Ultra-low read latency:** Nearby search and map tile loads under **100–200 ms**.
- **Read-heavy workload (~1,000:1 reads to writes):** Optimize aggressively for read replicas, spatial RAM indexes, and CDN caching.
- **Eventual consistency for place updates:** A newly added restaurant taking a few minutes (or overnight) to appear in search is totally fine.
- **High availability:** Global geo-replicated read clusters so maps stay online during regional failures.

**Out of scope:** Street View 360° photography pipeline, indoor mall floorplans, and full natural-language review search.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a service with **200 million places (POIs)** globally and **100 million daily active users (DAU)**.

- **Nearby search QPS:** Suppose each DAU runs **5 proximity queries/day** = **500M queries/day** ≈ **5,800 QPS average** (~**20,000 QPS peak**).
- **Business update QPS:** ~100,000 edits/day ≈ **1–2 writes/sec**! Almost static!
- **Spatial index RAM footprint:** If each spatial entry stores only `(business_id: 8B, lat: 8B, lng: 8B)` = **24 bytes**, then **200 million businesses** take only **4.8 GB of RAM**! The entire planet's spatial index fits on **one single memory-optimized machine** (replicated across read replicas for QPS and availability)!
- **Map tile count (Zoom 0 to 21):** Zoom `z` has `4^z` tiles. Zoom 0 = 1 tile, Zoom 15 = ~1 billion tiles, Zoom 21 = ~4.4 trillion tiles—most of which are empty oceans or deserts! We only pre-render or cache populated land tiles (roughly ~100 TB total on S3 + CDN).

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `GET /v1/places/nearby?lat=40.758&lng=-73.985&radius_m=1500&category=coffee` — Returns list of `{ business_id, name, lat, lng, distance_m, rating }`.
- `GET /v1/places/{business_id}` — Returns full business details, opening hours, and photos.
- `GET https://tiles.maps.example/{z}/{x}/{y}.pbf` — Fetches pre-rendered vector/raster map tile from CDN.
- `GET /v1/routes?origin=lat1,lng1&dest=lat2,lng2` — Returns polyline geometry, turn-by-turn steps, and live traffic ETA.

### Detailed Database & Storage Schema Design

Proximity and Maps workloads are **1,000:1 read-heavy**, so we intentionally separate the tiny spatial search index from rich business profiles, static map tiles, and tiled road graphs:

- **Spatial Index Cluster (In-Memory Quadtree / Geohash Read Replicas):** Tiny `(business_id, lat, lng, category_mask)` index ONLY—no descriptions, photos, or reviews!
- **Business DB (PostgreSQL + PostGIS Primary & Read Replicas) + Redis Cache:** Stores full `businesses`, `business_hours`, and `reviews_summary` keyed by `business_id`.
- **Map Tile Store (Object Storage / S3 + Global CDN):** Stores pre-rendered vector tiles keyed by `/{z}/{x}/{y}.pbf`.
- **Road Graph & Live Traffic Store:** Tiled road network (`road_nodes`, `road_edges`, precomputed Contraction Hierarchy shortcuts) overlaid with live traffic speed buckets in Redis.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    BUSINESSES ||--o{ BUSINESS_HOURS : "open_during"
    BUSINESSES ||--o{ BUSINESS_PHOTOS : "displays"
    ROAD_NODES ||--o{ ROAD_EDGES : "starts_at"
    ROAD_NODES ||--o{ ROAD_EDGES : "ends_at"
    ROAD_EDGES ||--o| LIVE_TRAFFIC_SPEEDS : "has_live_speed"

    BUSINESSES {
        bigint business_id PK
        varchar name
        varchar category
        bigint category_mask
        double lat
        double lng
        varchar geohash_7
        varchar address
        decimal avg_rating
        int review_count
        timestamp updated_at
    }

    BUSINESS_HOURS {
        bigint hours_id PK
        bigint business_id FK
        smallint day_of_week
        time open_time
        time close_time
    }

    BUSINESS_PHOTOS {
        bigint photo_id PK
        bigint business_id FK
        varchar cdn_url
        smallint sort_order
    }

    ROAD_NODES {
        bigint node_id PK
        int graph_tile_id
        double lat
        double lng
        int ch_rank
    }

    ROAD_EDGES {
        bigint edge_id PK
        bigint from_node_id FK
        bigint to_node_id FK
        int graph_tile_id
        int length_meters
        smallint free_flow_kph
        boolean is_shortcut
    }

    LIVE_TRAFFIC_SPEEDS {
        bigint edge_id PK
        smallint current_kph
        decimal congestion_factor
        timestamp observed_at
    }
```

#### SQL DDL (PostgreSQL + PostGIS Source of Truth)

```sql
CREATE TABLE businesses (
    business_id     BIGINT PRIMARY KEY,
    name            VARCHAR(180) NOT NULL,
    category        VARCHAR(64) NOT NULL,
    category_mask   BIGINT NOT NULL DEFAULT 0,      -- Bitmask for fast Quadtree pre-filtering
    lat             DOUBLE PRECISION NOT NULL CHECK (lat BETWEEN -90 AND 90),
    lng             DOUBLE PRECISION NOT NULL CHECK (lng BETWEEN -180 AND 180),
    geohash_7       VARCHAR(12) NOT NULL,           -- ~150m grid cell for fallback/prefix scans
    address         TEXT NOT NULL,
    avg_rating      NUMERIC(3, 2) NOT NULL DEFAULT 0.00,
    review_count    INT NOT NULL DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Incremental Quadtree snapshot builder polls only recently changed POIs
CREATE INDEX idx_businesses_updated
    ON businesses (updated_at DESC)
    WHERE is_active = TRUE;

-- Fallback SQL/Geohash lookup by cell prefix + category
CREATE INDEX idx_businesses_geohash_cat
    ON businesses (geohash_7 varchar_pattern_ops, category)
    WHERE is_active = TRUE;

CREATE TABLE business_hours (
    hours_id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    business_id     BIGINT NOT NULL REFERENCES businesses(business_id) ON DELETE CASCADE,
    day_of_week     SMALLINT NOT NULL CHECK (day_of_week BETWEEN 0 AND 6),
    open_time       TIME NOT NULL,
    close_time      TIME NOT NULL
);

CREATE INDEX idx_business_hours_biz ON business_hours (business_id, day_of_week);

CREATE TABLE road_edges (
    edge_id         BIGINT PRIMARY KEY,
    from_node_id    BIGINT NOT NULL,
    to_node_id      BIGINT NOT NULL,
    graph_tile_id   INT NOT NULL,                   -- Maps to Zoom-12 road graph tile
    length_meters   INT NOT NULL CHECK (length_meters > 0),
    free_flow_kph   SMALLINT NOT NULL CHECK (free_flow_kph > 0),
    is_shortcut     BOOLEAN NOT NULL DEFAULT FALSE  -- Precomputed Contraction Hierarchy edge
);

-- Routing workers bulk-load an entire road graph tile into RAM in one scan
CREATE INDEX idx_road_edges_tile_from
    ON road_edges (graph_tile_id, from_node_id)
    INCLUDE (to_node_id, length_meters, free_flow_kph, is_shortcut);
```

#### Spatial RAM Index, Tile CDN & Live Traffic Key Schemas

| Store | Key / Path Schema | Value / Layout | TTL & Scaling Rationale |
| :--- | :--- | :--- | :--- |
| **In-Memory Quadtree Replica** | Tree of bounding boxes `(lat_min, lng_min, lat_max, lng_max)` | Leaf array of compact 32-byte structs `(business_id, lat, lng, cat_mask)` | Entire planet (200M POIs) fits in ~6.4 GB RAM; scaled horizontally via stateless read replicas. |
| **Redis Business Cache** | `biz:card:{business_id}` | Compact Protobuf/JSON card `{name, category, rating, address, thumb_url}` | TTL **6 hours** (invalidated on owner edit); hydrated in one `MGET` batch of 50 IDs (~2 ms). |
| **S3 + CDN Vector Tiles** | `s3://map-tiles/v{map_ver}/{z}/{x}/{y}.pbf` | Mapbox Vector Tile binary (roads, buildings, labels) | Versioned path (`v42/`) enables **1-year immutable CDN caching** without stale tile purges. |
| **Redis Traffic Overlay** | `traffic:tile:{graph_tile_id}` (Hash) | `edge_id -> current_kph` | Updated every 60s by Flink from GPS speed probes; **5-min TTL** falls back cleanly to `free_flow_kph`. |

**Indexing & sharding rationale:** Because 200M POIs fit in under 7 GB of RAM, replicating the Quadtree across regional read replicas eliminates cross-shard scatter-gather completely. When geographic scale grows further, partition the root Quadtree by continent/region (`na`, `eu`, `apac`) so each region rebuilds snapshots independently.

### UML Design

#### Core Domain & Service Class Diagram

```mermaid
classDiagram
    class LocationBasedService {
        +searchNearby(lat, lng, radiusM, category) PlaceCard[]
        +getPlaceDetail(businessId) BusinessDetail
        +upsertBusiness(biz) void
    }

    class QuadtreeIndex {
        +int maxCapacity
        +int maxDepth
        +insert(businessId, lat, lng, catMask) bool
        +queryRadius(lat, lng, radiusM, catMask) int[]
        +hotSwapSnapshot(newRoot) void
    }

    class BusinessCache {
        +mgetCards(businessIds) PlaceCard[]
        +invalidate(businessId) void
    }

    class TileServerCDN {
        +latLngToTile(lat, lng, zoom) TileCoord
        +fetchVectorTile(z, x, y) bytes
    }

    class RoutingEngine {
        +computeRoute(origin, dest) RouteResult
        +loadGraphTiles(bbox) RoadGraph
        +runBidirectionalAStar(graph, traffic) RouteResult
    }

    class TrafficOverlayService {
        +ingestSpeedProbe(edgeId, speedKph) void
        +getLiveSpeeds(graphTileIds) map
    }

    LocationBasedService --> QuadtreeIndex : Step 1 - candidate IDs
    LocationBasedService --> BusinessCache : Step 2 - batch MGET
    RoutingEngine --> TrafficOverlayService : overlays live speeds
    TileServerCDN ..> LocationBasedService : client overlays pins
```

#### Critical Flow: 2-Step Proximity Search & Live-Traffic ETA Routing

```mermaid
sequenceDiagram
    participant U as Mobile Map Client
    participant CDN as Map Tile CDN
    participant LBS as Location-Based Service
    participant QT as In-Memory Quadtree
    participant RC as Redis Business Cache
    participant RT as Routing & ETA Service
    participant TR as Live Traffic Cache

    par Render Map + Find Nearby Coffee
        U->>CDN: GET /v42/15/9649/12314.pbf
        CDN-->>U: Cached Vector Tile (15 ms)
    and
        U->>LBS: GET /v1/places/nearby?lat=40.758&lng=-73.985&r=1500&cat=coffee
        LBS->>QT: queryRadius(40.758, -73.985, 1500, mask=COFFEE)
        QT-->>LBS: Top 50 candidate business_ids (4 ms)
        LBS->>RC: MGET biz:card:id1 ... biz:card:id50
        RC-->>LBS: Hydrated names, ratings & hours (3 ms)
        LBS-->>U: Sorted nearby coffee shops
    end
    U->>RT: GET /v1/routes?origin=40.758,-73.985&dest=40.761,-73.977
    RT->>TR: HGETALL traffic:tile:12_1206_1539
    TR-->>RT: Live edge speeds (jam detected on 5th Ave)
    RT-->>U: Fastest route polyline + live ETA (9 min)
```

### High-Level Architecture

```mermaid
flowchart LR
    Client["Mobile / Web Map Client"] --> CDN["Global CDN (Map Tiles /z/x/y)"]
    CDN --> TileS3[("Pre-Rendered Tile Storage (S3)")]
    Client --> LB["API Gateway / LB"]
    LB --> LBS["Location-Based Service (LBS)"]
    LBS --> Spatial[("In-Memory Quadtree / Geohash Replicas")]
    LBS --> BizCache[("Redis Business Cache")]
    BizCache --> BizDB[("Business Metadata DB (SQL Replicas)")]
    LB --> RouteSvc["Routing & ETA Service"]
    RouteSvc --> RoadGraph[("Tiled Road Graph + CH Shortcuts")]
    RouteSvc --> Traffic[("Live Traffic Speed Cache")]
```

**End-to-end flow:** Map visuals load straight from `CDN` (`/{z}/{x}/{y}`). Nearby searches hit `LBS`, which asks `Spatial Replicas` for candidate `business_id`s inside the radius, then hydrates names and ratings in one batch `MGET` from `Redis Business Cache`. Navigation calls `Routing Service`, which runs fast graph search over the tiled road network overlaid with live traffic speeds.

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Read-Heavy Spatial Index: Quadtree vs. Geohash

Why does **Quadtree** shine so brightly for Yelp and Google Maps? Because real-world businesses are **wildly uneven in density**: one block in Manhattan has 500 restaurants, while 500 square miles of the Sahara Desert has zero!

A **Quadtree** starts as one bounding box covering the world. Whenever a square holds more than `K` places (say `K = 100`), it **splits into 4 equal quadrants (NW, NE, SW, SE)**. Dense downtowns subdivide deeply into tiny city-block squares, while rural deserts stay as huge, cheap single leaves!

```mermaid
flowchart TD
    Root["World Box (>100 places -> Split)"] --> NW["NW Quadrant (Ocean: 0 places -> Leaf)"]
    Root --> NE["NE Quadrant (Rural: 18 places -> Leaf)"]
    Root --> SW["SW Quadrant (Suburb: 45 places -> Leaf)"]
    Root --> SE["SE Quadrant (Manhattan: 420 places -> Split)"]
    SE --> SE1["Midtown NW (95 places -> Leaf)"]
    SE --> SE2["Midtown NE (88 places -> Leaf)"]
    SE --> SE3["Downtown SW (120 places -> Split)"]
    SE --> SE4["Downtown SE (92 places -> Leaf)"]
```

| Dimension | Quadtree | Geohash (Fixed Grid) |
| :--- | :--- | :--- |
| **Density adaptation** | **Automatic!** Tiny boxes in Manhattan, giant boxes in deserts | Fixed cell size per precision; sparse regions require zooming out to shorter prefixes |
| **Write / move speed** | Slower to rebalance if items move constantly | Super fast O(1) string update (why Uber prefers H3/Geohash) |
| **RAM & rebuild time** | 200M places fit in ~5 GB RAM; rebuild takes a few minutes on startup | Even simpler in Redis (`GEOADD`), zero tree pointers |
| **Best fit** | **Read-heavy static POIs** (Yelp, Google Maps) | **Write-heavy moving objects** (Uber, DoorDash) |

### 2. Separating Business Metadata from Spatial Index

Never stuff 10 KB of business descriptions, menus, and review counts into your Quadtree nodes—200M × 10 KB would explode to **2 TB of RAM**!
- Keep the **Spatial Index ultra-lean** (`business_id, lat, lng` → ~5 GB total).
- Run a **2-step lookup**: (1) Query the Quadtree for the nearest 50 `business_id`s (~5 ms); (2) Fetch their rich profiles via a single pipelined `MGET` from Redis (falling back to SQL read replicas on cache miss, ~10 ms).
- Because business edits happen ~1–2 times/sec, apply updates asynchronously or rebuild fresh Quadtree snapshots periodically and swap them in with zero downtime.

### 3. Pre-Rendered Map Tiles on CDN

Sending raw vector coordinates for every street on Earth to a phone would crash the browser. Instead, Google Maps uses the **Web Mercator Slippy Map Tile pyramid**:
- At zoom `z = 0`, the entire planet is **1 tile** (`256×256` px). Each zoom level doubles width and height (`2^z × 2^z` tiles total).
- The client converts the visible viewport into a handful of integer tile keys `/{z}/{x}/{y}` (e.g., `/15/9649/12314.pbf`) and fetches them directly from a **Global CDN**.
- Modern apps prefer **Vector Tiles (`.pbf`)** over static PNG images: they are 5× smaller, stay razor-sharp when zoomed or rotated, and let the phone render dark mode or hide labels locally.

### 4. Routing & Live Traffic ETA (Road Graph Tiles + A\* / Contraction Hierarchies)

Finding the fastest drive from New York to Los Angeles across **100 million road intersections** with plain Dijkstra's algorithm takes several seconds—way too slow!

Maps engines combine three simple tricks to drop routing under **50 ms**:
1. **Road Graph Tiles:** Slice the road graph into geographic tiles (similar to map tiles) so workers load only the relevant tiles along the corridor.
2. **A\* Search:** Prioritize exploring roads headed *toward* the destination using straight-line distance as a heuristic.
3. **Contraction Hierarchies (CH):** Precompute **highway shortcuts** offline (e.g., *"Exit 12 to Exit 48 on I-95 = 34 mins"*). At query time, a bidirectional search quickly climbs local streets onto precomputed highway shortcuts, cutting visited nodes from millions down to a few hundred!
4. **Live Traffic Overlay:** Anonymized GPS speed pings from active drivers stream through Kafka/Flink to update edge travel times in a fast **Traffic Cache** every 1–2 minutes.

---

## Easy way to remember this

Think of a **printed city atlas paired with a tiny pocket index card**. The **atlas pages** are pre-printed and stocked at every corner newsstand (**Map Tiles on CDN**). The **pocket index** zooms into dense downtown pages while leaving empty deserts as one big box (**Quadtree**), listing only shop IDs so it fits in your pocket (**separated metadata**), while **express highway stickers** let you plan cross-country drives in a heartbeat (**Contraction Hierarchies + Live Traffic**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Adaptive Quadtree Spatial Index & Radius Search

```python
import math


class QuadtreeNode:
    def __init__(self, x_min, y_min, x_max, y_max, capacity=2):
        self.bounds = (x_min, y_min, x_max, y_max)
        self.capacity = capacity
        self.points = []      # [(biz_id, x, y)]
        self.children = None  # [NW, NE, SW, SE]

    def _contains(self, x, y):
        x0, y0, x1, y1 = self.bounds
        return x0 <= x <= x1 and y0 <= y <= y1

    def _intersects(self, qx0, qy0, qx1, qy1):
        x0, y0, x1, y1 = self.bounds
        return not (qx1 < x0 or qx0 > x1 or qy1 < y0 or qy0 > y1)

    def _subdivide(self):
        x0, y0, x1, y1 = self.bounds
        mx, my = (x0 + x1) / 2, (y0 + y1) / 2
        self.children = [
            QuadtreeNode(x0, my, mx, y1, self.capacity),  # NW
            QuadtreeNode(mx, my, x1, y1, self.capacity),  # NE
            QuadtreeNode(x0, y0, mx, my, self.capacity),  # SW
            QuadtreeNode(mx, y0, x1, my, self.capacity),  # SE
        ]
        for pt in self.points:
            for ch in self.children:
                if ch.insert(*pt):
                    break
        self.points = []

    def insert(self, biz_id, x, y):
        if not self._contains(x, y):
            return False
        if self.children is None and len(self.points) < self.capacity:
            self.points.append((biz_id, x, y))
            return True
        if self.children is None:
            self._subdivide()
        return any(ch.insert(biz_id, x, y) for ch in self.children)

    def query_radius(self, cx, cy, r, out):
        if not self._intersects(cx - r, cy - r, cx + r, cy + r):
            return
        if self.children is None:
            for biz_id, x, y in self.points:
                dist = math.hypot(x - cx, y - cy)
                if dist <= r:
                    out.append((round(dist, 2), biz_id))
        else:
            for ch in self.children:
                ch.query_radius(cx, cy, r, out)


qt = QuadtreeNode(0, 0, 100, 100, capacity=2)
# Dense urban cluster near (10, 10) forces subdivision; rural point stays coarse
for biz in [("cafe_1", 10, 10), ("cafe_2", 11, 10), ("cafe_3", 10, 12), ("diner_far", 85, 85)]:
    assert qt.insert(*biz) is True

assert qt.children is not None  # automatically subdivided!
found = []
qt.query_radius(10, 10, r=3.0, out=found)
found.sort()
assert [b for _, b in found] == ["cafe_1", "cafe_2", "cafe_3"]
print(f"Lab A PASS: Quadtree subdivided dense area & found {len(found)} nearby places: {found}")
```

### Lab B: Slippy Map Tile Mapper (`z/x/y`) & Live-Traffic A\* ETA Router

```python
import heapq
import math


def lat_lng_to_tile(lat, lng, zoom):
    n = 2 ** zoom
    x = int((lng + 180.0) / 360.0 * n)
    lat_rad = math.radians(lat)
    y = int((1.0 - math.asinh(math.tan(lat_rad)) / math.pi) / 2.0 * n)
    return zoom, x, y


def astar_eta(coords, edges, traffic_mult, start, goal):
    # Heuristic: straight-line distance divided by max highway speed (2.0 units/min)
    def h(u):
        return math.hypot(coords[u][0] - coords[goal][0], coords[u][1] - coords[goal][1]) / 2.0

    pq = [(h(start), 0.0, start, [start])]
    best_g = {start: 0.0}
    while pq:
        _, g, u, path = heapq.heappop(pq)
        if u == goal:
            return round(g, 1), path
        if g > best_g.get(u, float("inf")):
            continue
        for v, base_min in edges.get(u, []):
            cost = g + base_min * traffic_mult.get((u, v), 1.0)
            if cost < best_g.get(v, float("inf")):
                best_g[v] = cost
                heapq.heappush(pq, (cost + h(v), cost, v, path + [v]))
    return None, []


# 1. Verify Web Mercator tile coordinates for Times Square, NYC at zoom 15
tile = lat_lng_to_tile(40.7580, -73.9855, zoom=15)
assert tile == (15, 9649, 12314)

# 2. Verify A* reroutes around a live traffic jam on the highway!
coords = {"Home": (0, 0), "Hwy": (5, 0), "Local": (5, 4), "Office": (10, 0)}
edges = {
    "Home": [("Hwy", 5.0), ("Local", 8.0)],
    "Hwy": [("Office", 5.0)],
    "Local": [("Office", 6.0)],
}
eta_clear, path_clear = astar_eta(coords, edges, {}, "Home", "Office")
eta_jam, path_jam = astar_eta(coords, edges, {("Hwy", "Office"): 4.0}, "Home", "Office")

assert (eta_clear, path_clear) == (10.0, ["Home", "Hwy", "Office"])
assert (eta_jam, path_jam) == (14.0, ["Home", "Local", "Office"])
print(f"Lab B PASS: NYC tile={tile}; clear={path_clear}({eta_clear}m) -> jam reroute={path_jam}({eta_jam}m)")
```

### 3 quick variations to try

1. **Quadtree depth limit:** Add a `max_depth=12` guard in `QuadtreeNode._subdivide()` so 100 businesses sharing the exact same mall coordinates don't recurse infinitely.
2. **Nearest-K expansion:** Modify `query_radius()` to double the search radius (`r *= 2`) automatically when fewer than `K` results are found in a sparse rural area.
3. **Category bitmask filtering:** Store a tiny 64-bit category bitmask inside each Quadtree tuple `(biz_id, x, y, cat_mask)` so `"coffee"` filters out gas stations before hitting Redis.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if 200 businesses exist at the exact same `(lat, lng)`—for example, inside a 50-story shopping mall?**  
   A naive Quadtree would try to subdivide infinitely! Fix it by setting a **maximum tree depth** (e.g., cell width ~50 meters) and allowing leaf nodes at max depth to hold an overflow list of points.

2. **How do you handle a business opening or closing without stalling live Quadtree reads?**  
   Because updates are rare (~1–2/sec) and eventual consistency is acceptable, buffer updates in SQL and either apply **copy-on-write leaf swaps** periodically or rebuild a fresh Quadtree snapshot offline every few hours and hot-swap replicas via rolling restarts.

3. **What if the user's chosen radius (e.g., 500 meters) returns zero restaurants in a rural town?**  
   Don't return an empty screen! Either dynamically expand the search radius (`500m → 2km → 10km`) on the server, or in a Quadtree walk up to the **parent node** and inspect sibling quadrants until you collect `K` nearest places.

4. **How does Google Maps know a road is jammed *right now* without installing sensors on every street?**  
   **Crowdsourced GPS telemetry (floating car data):** Phones running navigation stream anonymized location/speed batches every few seconds. A stream processor (Flink/Kafka) maps those GPS traces onto road edges (**map matching**), compares live speed to historical free-flow speed, and publishes congestion updates within 1–2 minutes.

5. **How do you handle a search that combines location AND text/filters, like *"open vegan tacos near me rated 4.5+"*?**  
   Use a geo-enabled search engine like **Elasticsearch** (which combines an inverted text index with a **BKD-tree** geo-index) or run a two-stage pipeline: use the Quadtree to fetch candidate `business_id`s in the area, then intersect with filtered attributes in memory/cache.

---

## 30-second chapter cheat sheet

- **Workload profile:** **1,000:1 read-heavy**; 200M static POIs fit in **~5 GB of RAM** when you separate `(business_id, lat, lng)` from full metadata.
- **Spatial index:** **Quadtree** adapts automatically to Manhattan vs. rural desert density; **Geohash** is simpler if already on Redis.
- **Two-step lookup:** Fast RAM spatial query returns `business_id`s → single batch `MGET` hydrates details from **Redis + SQL read replicas**.
- **Map display:** Pre-rendered **Vector Tiles (`/{z}/{x}/{y}.pbf`)** served globally from **CDN + S3**.
- **Routing & ETA:** Slice roads into **graph tiles**, accelerate queries with **A\* + Contraction Hierarchies**, and overlay live GPS traffic speeds.

**Next chapter — Practice 14 — Design a Distributed Job Scheduler.**

---

## Technical References

- [OpenStreetMap Wiki: Slippy Map Tilenames (`z/x/y` Math)](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames)
- [Geisberger et al.: Contraction Hierarchies — Faster and Simpler Hierarchical Routing in Road Networks](https://algo2.iti.kit.edu/documents/routeplanning/geisberger_dipl.pdf)
- [Quadtree Data Structure Overview (Wikipedia)](https://en.wikipedia.org/wiki/Quadtree)
- [Mapbox Vector Tile Specification](https://github.com/mapbox/vector-tile-spec)
- [Google Research Blog: Predicting Traffic & ETAs with Graph Neural Networks](https://deepmind.google/discover/blog/traffic-prediction-with-advanced-graph-neural-networks/)
