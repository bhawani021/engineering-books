# Chapter 20 — Practice 12 — Design a Ride-Hailing System (Uber / Lyft)

*System Design Interview Preparation: From Zero to Offer · Part 5 — Advanced Practice Examples (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 20 of 60 · Practice 12 of 50 (Level 3 — Advanced) · Previously: Video Streaming Platform (YouTube / Netflix) · Now: Ride-Hailing System (Uber / Lyft) · Next: Proximity & Maps Service (Yelp / Google Maps)  
> **One-sentence big idea:** Ingest live driver GPS pings into an in-memory spatial index (Geohash / H3 hexagons) instead of SQL, match riders across cell plus neighbor cells, and guard every dispatch with an atomic lock and strict trip state machine.

---

## Step 1 (R): Clarifying Requirements

A ride-hailing app is a **real-time moving-target matching problem**. Unlike Yelp where restaurants sit still for years, cars move every second and two riders must never book the same driver.

**Functional requirements:**
- **Live driver location tracking:** Online drivers send GPS coordinates every 3–5 seconds.
- **Fare & ETA estimate:** Riders enter pickup and drop-off points to see price (including surge) and estimated arrival time.
- **Ride matching & dispatch:** Find the nearest available drivers, send a ride offer (15-second accept window), and lock the driver once accepted.
- **Trip lifecycle tracking:** Track trip state from `REQUESTED` → `ACCEPTED` → `ARRIVED` → `IN_PROGRESS` → `COMPLETED` with live car location on the rider's map.

**Non-functional requirements:**
- **High write throughput for locations:** Handle hundreds of thousands of GPS updates per second smoothly.
- **Low matching latency:** Match a rider to a driver in under 1–2 seconds.
- **Strong consistency for trip assignment:** Zero double-dispatch (never assign one driver to two riders at once).
- **High availability & regional isolation:** Trips in Tokyo must never be impacted by an outage in New York.

**Out of scope:** Credit card payment gateway internals, driver background checks, carpool/shared-ride routing optimization, and rating/tipping workflows.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a global platform with **20 million daily rides** and **1 million concurrent active drivers** at peak.

- **Driver GPS write QPS:** 1 million active drivers pinging every **4 seconds** = **250,000 location writes/sec**!
  - Notice: each location ping is ~64 bytes (`driver_id, lat, lng, timestamp, status`).
  - Total RAM for all 1M live driver locations: 1M × 100 bytes ≈ **100 MB of RAM**! It easily fits in memory!
- **Ride request QPS:** 20M rides/day ≈ **230 rides/sec** average, **~1,500 rides/sec** peak (Friday night / New Year's Eve).
- **Historical GPS storage (for trip receipts & safety audits):** 250K writes/sec × 64 bytes ≈ **16 MB/sec** ≈ **1.4 TB/day** (written asynchronously to cold/time-series storage, never on the hot path).

The math immediately reveals the secret: **live driver coordinates are tiny in RAM (100 MB) but ferocious in write QPS (250K/sec)**. Keep them in an in-memory Geo Index, not an on-disk SQL table!

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/drivers/location` (or WebSocket stream) — `{ "driver_id": "d42", "lat": 37.7749, "lng": -122.4194, "ts": 1730000100 }`
- `POST /v1/rides/estimate` — `{ "pickup": [lat, lng], "dropoff": [lat, lng] }` → returns `{ "fare_cents": 1850, "surge": 1.4, "eta_min": 4 }`
- `POST /v1/rides/request` — `{ "rider_id": "r99", "pickup": [...], "dropoff": [...], "idempotency_key": "uuid" }` → returns `trip_id`.
- `POST /v1/rides/{trip_id}/accept` — Driver accepts offer; atomically locks driver and transitions trip to `ACCEPTED`.

### Detailed Database & Storage Schema Design

Ride-hailing separates **ephemeral high-write GPS state** (in-memory) from **strictly consistent trip state** (ACID SQL) and **append-only telemetry history** (wide-column/object storage):

- **Live Location Index (In-Memory Redis GEO / Custom H3 Shard Cluster):** Holds active drivers by cell with a 15-second TTL (auto-evicts offline drivers).
- **Trip DB (Sharded ACID SQL by `city_id` / `trip_id`):** Stores durable `riders`, `drivers`, `trips`, and `dispatch_offers` with strict optimistic/state-checked transitions.
- **Lock & Offer Store (Redis):** Short-lived atomic locks (`lock:driver:{id}` with 15s TTL) while a ride offer is pending.
- **Location History (Kafka → Cassandra / S3):** Async append-only GPS trail for receipts, fraud detection, and ETA training.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    RIDERS ||--o{ TRIPS : "requests"
    DRIVERS ||--o{ TRIPS : "fulfills"
    TRIPS ||--o{ DISPATCH_OFFERS : "generates"
    DRIVERS ||--o{ DISPATCH_OFFERS : "receives"

    RIDERS {
        bigint rider_id PK
        varchar name
        float rating
        bigint home_city_id
    }

    DRIVERS {
        bigint driver_id PK
        bigint city_id
        varchar vehicle_type
        varchar availability_status
        float rating
        timestamp updated_at
    }

    TRIPS {
        uuid trip_id PK
        bigint city_id
        bigint rider_id FK
        bigint driver_id FK
        uuid idempotency_key UK
        varchar state
        float pickup_lat
        float pickup_lng
        float dropoff_lat
        float dropoff_lng
        varchar pickup_h3_cell
        int fare_cents
        decimal surge_multiplier
        int version
        timestamp requested_at
        timestamp updated_at
    }

    DISPATCH_OFFERS {
        uuid offer_id PK
        uuid trip_id FK
        bigint driver_id FK
        varchar status
        int eta_sec
        timestamp expires_at
        timestamp created_at
    }
```

#### SQL DDL (Regional Sharded PostgreSQL by `city_id`)

```sql
CREATE TABLE drivers (
    driver_id           BIGINT PRIMARY KEY,
    city_id             INT NOT NULL,
    vehicle_type        VARCHAR(24) NOT NULL,       -- 'SEDAN', 'XL', 'BLACK'
    availability_status VARCHAR(20) NOT NULL DEFAULT 'OFFLINE'
                        CHECK (availability_status IN ('OFFLINE', 'AVAILABLE', 'ON_TRIP')),
    rating              NUMERIC(3, 2) NOT NULL DEFAULT 5.00,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE trips (
    trip_id             UUID PRIMARY KEY,
    city_id             INT NOT NULL,               -- Regional shard key
    rider_id            BIGINT NOT NULL,
    driver_id           BIGINT REFERENCES drivers(driver_id),
    idempotency_key     UUID NOT NULL,
    state               VARCHAR(20) NOT NULL DEFAULT 'REQUESTED'
                        CHECK (state IN ('REQUESTED', 'OFFERED', 'ACCEPTED', 'ARRIVED', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED')),
    pickup_lat          DOUBLE PRECISION NOT NULL,
    pickup_lng          DOUBLE PRECISION NOT NULL,
    dropoff_lat         DOUBLE PRECISION NOT NULL,
    dropoff_lng         DOUBLE PRECISION NOT NULL,
    pickup_h3_cell      VARCHAR(16) NOT NULL,       -- Resolution 8 H3 index
    fare_cents          INT NOT NULL CHECK (fare_cents >= 0),
    surge_multiplier    NUMERIC(4, 2) NOT NULL DEFAULT 1.00,
    version             INT NOT NULL DEFAULT 1,     -- Optimistic concurrency guard
    requested_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (rider_id, idempotency_key)
);

-- Enforce at most ONE active trip per rider (prevents duplicate concurrent rides)
CREATE UNIQUE INDEX uq_trips_one_active_rider
    ON trips (rider_id)
    WHERE state IN ('REQUESTED', 'OFFERED', 'ACCEPTED', 'ARRIVED', 'IN_PROGRESS');

-- Enforce at most ONE active trip per driver (hard DB safety net against double-dispatch)
CREATE UNIQUE INDEX uq_trips_one_active_driver
    ON trips (driver_id)
    WHERE driver_id IS NOT NULL AND state IN ('ACCEPTED', 'ARRIVED', 'IN_PROGRESS');

-- Rider & driver trip history screens
CREATE INDEX idx_trips_rider_recent ON trips (rider_id, requested_at DESC);
CREATE INDEX idx_trips_driver_recent ON trips (driver_id, requested_at DESC) WHERE driver_id IS NOT NULL;

CREATE TABLE dispatch_offers (
    offer_id            UUID PRIMARY KEY,
    trip_id             UUID NOT NULL REFERENCES trips(trip_id) ON DELETE CASCADE,
    driver_id           BIGINT NOT NULL REFERENCES drivers(driver_id),
    status              VARCHAR(16) NOT NULL DEFAULT 'SENT'
                        CHECK (status IN ('SENT', 'ACCEPTED', 'DECLINED', 'EXPIRED')),
    eta_sec             INT NOT NULL,
    expires_at          TIMESTAMPTZ NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_offers_trip_created ON dispatch_offers (trip_id, created_at DESC);
```

#### In-Memory Geo Index, Redis Locks & Telemetry Schemas

| Store | Key / Partition Schema | Fields / Value | TTL & Sharding Rationale |
| :--- | :--- | :--- | :--- |
| **Redis GEO / H3 Index** | `geo:drivers:{city_id}:{h3_res8}` (Set/Hash) or `GEOADD geo:city:{city_id} lng lat driver_id` | `{driver_id -> (lat, lng, heading, ts)}` | Partitioned by `city_id`; per-driver heartbeat key `driver:alive:{driver_id}` uses **15s TTL** to auto-evict dropped connections. |
| **Redis Offer Lock** | `lock:driver:{driver_id}` | `trip_id` via `SET ... NX EX 15` | Guarantees at most one active offer per driver during the 15-second accept window. |
| **Redis Surge Cache** | `surge:{city_id}:{h3_res7}` | Hash `{demand_5m, supply_now, multiplier}` | Updated every 10s by Flink sliding window; **30s TTL** fallback to `1.0x`. |
| **Cassandra GPS History** | Partition Key: `(driver_id, bucket_date)` · Clustering Key: `ts DESC` | `(lat, lng, speed_mps, trip_id)` | Write-optimized LSM tree absorbs 250K pings/sec asynchronously; **90-day TTL** before S3 Parquet archive. |

**Locking & sharding rationale:** Regional sharding by `city_id` keeps GPS reads, dispatch locks, and SQL commits inside the same data center. Even if a Redis lock fails over during a network blip, the partial unique index `uq_trips_one_active_driver` in PostgreSQL guarantees **zero double-dispatch**.

### UML Design

#### Core Domain & Service Class Diagram

```mermaid
classDiagram
    class LocationIngestionService {
        +ingestPing(driverId, lat, lng, ts) void
        +evictStaleDrivers() int
    }

    class SpatialDriverIndex {
        +int h3Resolution
        +updateDriverCell(driverId, lat, lng) void
        +queryNeighbors(lat, lng, radiusKm) DriverCandidate[]
    }

    class DispatchService {
        +requestRide(riderId, pickup, dropoff, idemKey) Trip
        +matchNextDriver(trip) DispatchOffer
        +acceptOffer(tripId, driverId) Trip
    }

    class SurgePricingEngine {
        +computeMultiplier(h3Cell) float
        +estimateFare(pickup, dropoff) FareQuote
    }

    class Trip {
        +string tripId
        +int riderId
        +int driverId
        +string state
        +int fareCents
        +int version
        +transition(nextState) bool
    }

    class DispatchOffer {
        +string offerId
        +string tripId
        +int driverId
        +string status
        +datetime expiresAt
        +isExpired(now) bool
    }

    LocationIngestionService --> SpatialDriverIndex : writes 250K/s
    DispatchService --> SpatialDriverIndex : queries 7 H3 cells
    DispatchService --> SurgePricingEngine : fetches surge
    DispatchService --> Trip : commits ACID state
    Trip "1" *-- "0..*" DispatchOffer : tracks offers
```

#### Critical Flow: Cross-Cell Driver Matching & Atomic Offer Lock

```mermaid
sequenceDiagram
    participant R as Rider App
    participant D as Dispatch Service
    participant Geo as H3 Geo Index
    participant Lock as Redis Offer Lock
    participant DB as Trip DB (SQL)
    participant Dr as Driver App

    R->>D: POST /v1/rides/request (idempotency_key)
    D->>DB: INSERT trip (state=REQUESTED)
    D->>Geo: Query center H3 cell + 6 neighbor cells
    Geo-->>D: Top 15 candidate drivers (sorted by ETA)
    D->>Lock: SET lock:driver:42 trip_101 NX EX 15
    alt Lock Acquired
        Lock-->>D: OK
        D->>DB: UPDATE trip SET state='OFFERED' + INSERT offer
        D-->>Dr: Push Ride Offer (15s countdown)
        Dr->>D: POST /v1/rides/trip_101/accept
        D->>DB: UPDATE trips SET state='ACCEPTED', driver_id=42 WHERE state='OFFERED'
        DB-->>D: 1 row updated (Committed!)
        D-->>R: WebSocket: Driver #42 en route (ETA 3m)
    else Driver Already Locked by Another Rider
        Lock-->>D: NIL (Conflict)
        D->>Lock: Try next closest candidate (driver:77)
    end
```

### High-Level Architecture

```mermaid
flowchart LR
    Driver["Driver App (GPS every 4s)"] --> GW["API Gateway / WebSocket Edge"]
    Rider["Rider App"] --> GW
    GW --> LocSvc["Location Ingestion Service"]
    LocSvc --> GeoIdx[("In-Memory Geo Index (H3 / Redis GEO)")]
    LocSvc -.->|Async Fire-and-Forget| Kafka["Kafka GPS Stream"]
    Kafka --> HistDB[("GPS History Store")]
    GW --> MatchSvc["Dispatch & Matching Service"]
    MatchSvc --> GeoIdx
    MatchSvc --> Lock[("Redis Atomic Driver Locks")]
    MatchSvc --> TripSvc["Trip Service (State Machine)"]
    MatchSvc --> Surge["Surge Pricing Engine"]
    TripSvc --> TripDB[("Trip DB (ACID SQL)")]
    TripSvc --> Push["Push / WebSocket Notification"]
    Push -.-> Driver
    Push -.-> Rider
```

**End-to-end flow:** Drivers continuously stream GPS pings into `Location Ingestion Service`, updating the in-memory `Geo Index` and publishing async breadcrumbs to Kafka. When a rider requests a car, `Dispatch Service` queries the rider's H3 cell plus neighbors, ranks nearest drivers, acquires an atomic Redis lock on the top driver, and sends an offer. Once accepted, `Trip Service` commits the transition in `Trip DB`.

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. High-Write Location Ingestion (Why SQL Dies Here)

Updating a SQL row with a spatial index 250,000 times per second causes constant disk B-Tree/R-Tree locks, write amplification, and replication lag.
- **Solution:** Store current driver coordinates purely in RAM (**Redis GEO** or sharded in-memory **H3 spatial maps** partitioned by city/region).
- **Batching & TTL:** Drivers only need to send updates every **3–5 seconds** (or only when moving >10 meters). Every entry carries a **15-second TTL** so drivers who close the app or lose signal vanish cleanly from dispatch.

### 2. Spatial Indexing: Geohash vs. Uber H3 Hexagons (+ Neighbor Cells)

To find drivers within 3 km quickly, we divide the map into spatial cells. **Critical edge-case bug:** if a rider stands right next to a cell border, querying only the rider's cell misses a driver parked 20 meters away across the border! You must **always query the center cell + all surrounding neighbor cells** (9 cells for Geohash, 7 cells for H3), then filter exact candidates using **Haversine distance** and road-network ETA.

| Spatial Index | Shape & Neighbors | Strengths | Weaknesses |
| :--- | :--- | :--- | :--- |
| **SQL Lat/Lng Index** | Bounding box scan | Built into SQL | Terrible at 250K writes/sec; slow range intersections |
| **Geohash** | Rectangles (8 neighbors) | Simple base32 prefix strings; built into Redis GEO | Corner neighbors are farther away than edge neighbors; distortion near poles |
| **H3 (Uber Hexagons)** | Hexagons (6 equidistant neighbors) | Every neighbor center is the **exact same distance**; ideal for smooth radius search & surge zones | Slightly more math than Geohash; child hexagons don't tile parent perfectly |

### 3. Trip State Machine & Atomic Driver Locking (Zero Double-Dispatch)

Imagine Rider A and Rider B request cars 5 milliseconds apart, and Driver #42 is the closest car to both. Without atomic locking, both requests offer Driver #42 simultaneously!

Protect dispatch in two layers:
1. **Offer Lock (Redis `SET lock:driver:42 trip_101 NX EX 15`):** Only one dispatch worker can hold an active offer on Driver #42 at a time. If Driver #42 declines or ignores the 15-second timeout, the lock expires and Dispatch offers the trip to the next closest driver.
2. **Strict Trip State Machine (ACID SQL):** Every state change validates the current state (`UPDATE trips SET state = 'ACCEPTED', driver_id = 42 WHERE trip_id = 101 AND state = 'OFFERED'`). Illegal jumps (like jumping from `REQUESTED` to `COMPLETED`) are rejected immediately.

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> OFFERED: Lock Driver (15s TTL)
    OFFERED --> REQUESTED: Timeout / Driver Declines
    OFFERED --> ACCEPTED: Driver Accepts (Atomic Commit)
    ACCEPTED --> ARRIVED: Driver Reaches Pickup
    ARRIVED --> IN_PROGRESS: Rider Boards Car
    IN_PROGRESS --> COMPLETED: Drop-Off & Billing
    REQUESTED --> CANCELLED: Rider Cancels
    ACCEPTED --> CANCELLED: Rider / Driver Cancels
```

### 4. Surge Pricing by Zone Supply/Demand Ratio

When a concert lets out, 500 riders open the app in a single neighborhood with only 25 free drivers. Surge pricing balances supply and demand in real time:
- Partition each city into **H3 hexagon zones** (Resolution 7 or 8, roughly 0.5–5 km²).
- Maintain a **1–5 minute sliding window** of `active_requests` (demand) and `available_drivers` (supply) per hexagon using Kafka Streams / Flink + Redis counters.
- Compute `surge_multiplier = clamp(1.0 + k * (demand / max(supply, 1) - 1.0), 1.0, max_cap)` and smooth across neighboring hexagons so prices don't jump wildly if a rider walks across the street!

---

## Easy way to remember this

Think of an **air traffic control radar screen divided into honeycombs**. Every plane blinks its position onto the glowing screen every few seconds without printing paper reports (**in-memory H3 Geo Index**). To match a passenger, control checks the passenger's honeycomb plus its 6 neighbors, puts a **15-second sticky note on one pilot** so nobody else calls them (**atomic Redis lock**), and raises ticket prices smoothly whenever a honeycomb has way more passengers than planes (**H3 surge pricing**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Spatial Grid Neighbor Matcher + Atomic Driver Lock (No Double-Dispatch)

```python
import math
from collections import defaultdict


def haversine_km(lat1, lng1, lat2, lng2):
    r = 6371.0
    p1, p2 = math.radians(lat1), math.radians(lat2)
    dp = math.radians(lat2 - lat1)
    dl = math.radians(lng2 - lng1)
    a = math.sin(dp / 2) ** 2 + math.cos(p1) * math.cos(p2) * math.sin(dl / 2) ** 2
    return 2 * r * math.asin(math.sqrt(a))


class RideDispatchIndex:
    def __init__(self, cell_deg=0.01):  # ~1.1 km cells
        self.cell_deg = cell_deg
        self.cells = defaultdict(set)   # (cx, cy) -> set of driver_ids
        self.drivers = {}               # driver_id -> (lat, lng, cell)
        self.driver_locks = {}          # driver_id -> (trip_id, expires_at)

    def _cell(self, lat, lng):
        return (math.floor(lat / self.cell_deg), math.floor(lng / self.cell_deg))

    def update_driver(self, driver_id, lat, lng):
        new_cell = self._cell(lat, lng)
        if driver_id in self.drivers:
            _, _, old_cell = self.drivers[driver_id]
            if old_cell != new_cell:
                self.cells[old_cell].discard(driver_id)
        self.drivers[driver_id] = (lat, lng, new_cell)
        self.cells[new_cell].add(driver_id)

    def _try_lock(self, driver_id, trip_id, now, ttl=15):
        existing = self.driver_locks.get(driver_id)
        if existing and existing[1] > now:
            return False  # already locked for another offer!
        self.driver_locks[driver_id] = (trip_id, now + ttl)
        return True

    def dispatch(self, trip_id, rider_lat, rider_lng, now, radius_km=3.0):
        cx, cy = self._cell(rider_lat, rider_lng)
        candidates = []
        # Query center cell + all 8 neighboring cells to avoid border misses!
        for dx in (-1, 0, 1):
            for dy in (-1, 0, 1):
                for d_id in self.cells[(cx + dx, cy + dy)]:
                    dlat, dlng, _ = self.drivers[d_id]
                    dist = haversine_km(rider_lat, rider_lng, dlat, dlng)
                    if dist <= radius_km:
                        candidates.append((dist, d_id))

        for dist, d_id in sorted(candidates):
            if self._try_lock(d_id, trip_id, now):
                return d_id, round(dist, 2)
        return None, None


idx = RideDispatchIndex(cell_deg=0.01)
# Rider is at border (37.7799); d1 is just across the cell border (37.7802)!
idx.update_driver("d1", 37.7802, -122.4100)
idx.update_driver("d2", 37.7750, -122.4150)

# Two riders request at exact same timestamp t=100
m1 = idx.dispatch("trip_A", 37.7799, -122.4100, now=100)
m2 = idx.dispatch("trip_B", 37.7799, -122.4100, now=100)

assert m1[0] == "d1"  # found d1 across cell border!
assert m2[0] == "d2"  # d1 locked -> no double dispatch!
assert idx.dispatch("trip_C", 37.7799, -122.4100, now=100) == (None, None)
# After 15s TTL expires, d1 can be offered again
assert idx.dispatch("trip_D", 37.7799, -122.4100, now=116)[0] == "d1"
print(f"Lab A PASS: Cross-border match={m1}, atomic lock dispatched {m2} cleanly")
```

### Lab B: Trip State Machine & H3-Zone Surge Pricing Engine

```python
VALID_TRANSITIONS = {
    "REQUESTED": {"OFFERED", "CANCELLED"},
    "OFFERED": {"ACCEPTED", "REQUESTED", "CANCELLED"},
    "ACCEPTED": {"ARRIVED", "CANCELLED"},
    "ARRIVED": {"IN_PROGRESS", "CANCELLED"},
    "IN_PROGRESS": {"COMPLETED"},
    "COMPLETED": set(),
    "CANCELLED": set(),
}


class TripStateMachine:
    def __init__(self, trip_id):
        self.trip_id = trip_id
        self.state = "REQUESTED"

    def transition(self, next_state):
        if next_state not in VALID_TRANSITIONS[self.state]:
            return False
        self.state = next_state
        return True


def compute_zone_surge(demand, supply, neighbor_surges=(), max_cap=3.0):
    ratio = demand / max(supply, 1)
    raw = 1.0 if ratio <= 1.2 else min(max_cap, 1.0 + 0.5 * (ratio - 1.2))
    # Smooth with neighboring zones so surge doesn't cliff-drop across one street
    if neighbor_surges:
        avg_neighbor = sum(neighbor_surges) / len(neighbor_surges)
        smoothed = 0.7 * raw + 0.3 * avg_neighbor
    else:
        smoothed = raw
    return round(min(max_cap, max(1.0, smoothed)), 2)


trip = TripStateMachine("trip_42")
assert trip.transition("COMPLETED") is False  # illegal jump blocked!
assert trip.transition("OFFERED") is True
assert trip.transition("ACCEPTED") is True
assert trip.transition("ARRIVED") is True
assert trip.transition("IN_PROGRESS") is True
assert trip.transition("COMPLETED") is True
assert trip.transition("CANCELLED") is False  # cannot cancel after completion

normal = compute_zone_surge(demand=10, supply=12)
concert_spike = compute_zone_surge(demand=60, supply=10, neighbor_surges=[1.4, 1.6])
assert normal == 1.0
assert 2.0 < concert_spike <= 3.0
print(f"Lab B PASS: Trip reached {trip.state}; surge normal={normal}x, spike={concert_spike}x")
```

### 3 quick variations to try

1. **Driver TTL eviction:** Store `last_seen_ts` per driver in Lab A and skip any driver whose ping is older than 15 seconds.
2. **Expanding search radius:** If no driver is found within 1 cell ring (`dx, dy in -1..1`), automatically expand to a 2-ring search (`-2..2`).
3. **Batch dispatch:** Instead of matching 1 rider greedily, collect riders in a 3-second window and minimize total pickup distance across all rider-driver pairs.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **Why isn't straight-line (Haversine) distance good enough for choosing the best driver?**  
   A driver 300 meters away across a river or separated by a one-way highway might take **12 minutes** to reach the rider, while a driver 900 meters away on the same avenue arrives in **2 minutes**. Use H3/Geohash + Haversine to narrow down the top **10–15 nearby candidates**, then call a fast **ETA / Routing service** to rank those 15 by true driving time!

2. **What if a driver loses cell reception mid-trip inside a tunnel?**  
   The driver app buffers GPS breadcrumbs locally in SQLite and uploads them in a batch once connectivity returns. On the server side, keep the active `IN_PROGRESS` trip alive (never auto-cancel due to a missed ping) and show the rider *"Driver signal temporarily weak."*

3. **How do you handle a massive New Year's Eve spike in one city without crashing other cities?**  
   **Cell-based regional sharding (city/geo cells):** Partition the Geo Index, Dispatch workers, and Trip DB by geographic region (`us-west`, `eu-central`, `ap-south`). Each region runs independently, keeping both network latency low and blast radius isolated.

4. **How do you prevent a buggy client retry from creating two duplicate rides for the same rider?**  
   Require a client-generated **`idempotency_key`** (UUID) on `POST /v1/rides/request` plus enforce a unique constraint or check for "at most 1 active non-terminal trip per `rider_id`" inside the Trip DB transaction.

5. **What if we send a ride offer to 1 driver, they ignore it for 15 seconds, and the rider waits forever?**  
   If a driver doesn't respond within 10–15 seconds, the lock expires and Dispatch immediately tries the next driver (or uses **batched global matching** every few seconds to optimize fleet-wide pickup times). Drivers who repeatedly ignore offers are automatically paused or deprioritized.

---

## 30-second chapter cheat sheet

- **Location ingestion:** 250K GPS pings/sec go into an **in-memory Geo Index** (Redis GEO / sharded H3) with 15s TTLs—never synchronous SQL—and archive asynchronously via Kafka.
- **Spatial matching:** Divide cities into **H3 hexagons** (6 equidistant neighbors) or **Geohash** cells; always search **center + neighbor cells**, then rank top candidates by real driving ETA.
- **Zero double-dispatch:** Protect every pending offer with an **atomic Redis lock** (`SET NX EX`) and commit state changes in an ACID **Trip State Machine**.
- **Surge pricing:** Compute real-time supply/demand ratios per H3 hexagon over a sliding window, smoothed across neighbor cells with a hard cap.
- **Scale pattern:** Shard all services geographically by **city / region** to keep latency low and failures isolated.

**Next chapter — Practice 13 — Design a Proximity & Maps Service (Yelp / Google Maps).**

---

## Technical References

- [Uber Engineering: H3 — Uber's Hexagonal Hierarchical Spatial Index](https://www.uber.com/blog/h3/)
- [Redis Documentation: Geospatial Indexes (`GEOADD` / `GEOSEARCH`)](https://redis.io/docs/latest/develop/data-types/geospatial/)
- [Uber Engineering: Marketplace Matching & Dynamic Dispatch Overview](https://www.uber.com/us/en/marketplace/matching/)
- [Geohash Algorithm & Precision Reference (Wikipedia)](https://en.wikipedia.org/wiki/Geohash)
- [Martin Kleppmann: How to Do Distributed Locking (Fencing & Leases)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
