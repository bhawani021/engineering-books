# Chapter 7 — Real-Time Updates, Search, and Location Indexing

*System Design Interview Preparation: From Zero to Offer · Part 2 — Must-Know Distributed Patterns & Interview Defenses*  
**Bhawani Shanker**

> **Where we are:** Step 7 of 60 · Part 2 (Core Patterns) · Previously: Reliability, Consistency, and Trade-Offs · Now: Real-Time Updates, Search, and Location Indexing · Next: Common Interview Traps and Answering "What If Traffic Grows 10×?"  
> **One-sentence big idea:** Pick the lightest real-time transport that fits the direction of data, use an inverted index for fast text search, and use spatial grids (Geohash, Quadtree, or H3) so location lookups touch only nearby cells.

---

Open Uber, Slack, or Yelp and notice three features that feel like magic: a driver's car glides across your map in real time, a search bar finds matching restaurants before you finish typing, and the app knows which drivers are within 2 km of your exact corner.

A normal SQL table (`SELECT * FROM drivers WHERE ...`) cannot power any of those three features cleanly at scale. In interviews, these three patterns show up over and over—chat apps, live scores, stock tickers, autocomplete, Yelp, Uber, and DoorDash. Once you learn the building blocks below, half of all system design prompts become familiar puzzles.

---

## 1. Real-Time Updates: Polling vs. SSE vs. WebSockets

How does a server push fresh data to a phone or browser? Think of waiting for a pizza delivery:

- **Short Polling:** You open the front door every 5 seconds and yell, "Is the pizza here?" Simple to build, works over normal HTTP, but wastes huge bandwidth and server CPU on empty `"No"` replies.
- **Long Polling:** You call the shop and stay on the line until the pizza leaves the oven, then immediately call back for the next update. Better than short polling, but still reconnects after every message.
- **Server-Sent Events (SSE):** The shop opens a one-way megaphone straight to your house over standard HTTP. Awesome for **server → client** streams like live sports scores, stock tickers, notifications, and AI chat token streaming—and browsers auto-reconnect for free!
- **WebSockets:** A full two-way phone call over a single persistent TCP connection. Both sides talk at once with tiny frame overhead. Best for **two-way** chat, multiplayer games, and collaborative docs (Google Docs), at the cost of stateful connection servers.

| Method | Direction | Protocol | Best Interview Use Cases | Watch Out For |
| :--- | :--- | :--- | :--- | :--- |
| **Short Polling** | Client → Server | HTTP | Low-frequency status checks | High wasted QPS |
| **Long Polling** | Client ↔ Server | HTTP | Legacy fallback when WS blocked | Reconnect churn |
| **SSE** | Server → Client | HTTP | Live feeds, notifications, LLM streaming | One-way only |
| **WebSockets** | Bidirectional | WS (TCP) | Chat, live maps, gaming, collab editors | Sticky/stateful servers; LB limits |

```mermaid
flowchart LR
    subgraph OneWay["Server-to-Client Only (SSE)"]
        S1["Event Service"] -->|HTTP Stream| C1["Browser / App"]
    end
    subgraph TwoWay["Bidirectional (WebSockets)"]
        C2["Chat Client A"] <-->|Persistent WS| GW["WS Gateway"]
        GW <--> PubSub["Redis Pub/Sub / Kafka"]
        PubSub <--> GW2["WS Gateway 2"]
        GW2 <-->|Persistent WS| C3["Chat Client B"]
    end
```

---

## 2. Full-Text Search: The Inverted Index

Why is `SELECT * FROM products WHERE description LIKE '%wireless%'` painfully slow on 50 million rows? Because a leading `%` forces the database to read every single row from disk—a standard B-Tree index cannot help!

Search engines like **Elasticsearch** and **OpenSearch** flip the lookup upside down using an **Inverted Index**—just like the alphabetical word index at the back of a printed book:

1. **Tokenize & Normalize:** Break `"Fast Wood-Fired Pizza!"` into lowercase tokens `["fast", "wood", "fired", "pizza"]`, strip stop words (`"the"`, `"a"`), and optionally stem (`"running" → "run"`).
2. **Build Posting Lists:** Map each word to the sorted list of document IDs containing it (plus term frequency for ranking, like **BM25**).
3. **Intersect Fast:** To search `"fast pizza"`, look up `posting["fast"]` and `posting["pizza"]` and intersect two tiny sorted lists in memory in milliseconds!

| Term (Word) | Posting List (Document IDs) |
| :--- | :--- |
| `"fast"` | `[doc_1, doc_4, doc_9]` |
| `"pizza"` | `[doc_2, doc_4, doc_7, doc_9]` |
| `"vegan"` | `[doc_3, doc_9]` |

> **Interview tip:** Keep your source of truth in Postgres/MySQL, and sync changes asynchronously (via CDC or Kafka) into Elasticsearch for full-text search. Never treat a search index as your primary database of record!

### Search Ranking & Autocomplete in One Minute

Once an inverted index finds 500 matching documents, how does it pick the top 10?

- **BM25 (Modern TF-IDF):** Rewards documents where rare query words appear often (matching `"margherita"` beats matching `"the"`), while adjusting for document length so huge essays do not unfairly dominate.
- **Business Boosts:** Combine text score with freshness, star ratings, or popularity (for example, a 4.9-star pizza place 500 meters away beats a 2.5-star one).
- **Autocomplete (Typeahead):** For `"piz..."` suggestions as the user types, use a **Trie (Prefix Tree)** in memory (or edge-ngram tokens in Elasticsearch) that caches the top 5–10 popular completions at every prefix node.

---

## 3. Location Indexing: Geohash, Quadtree, and H3

Suppose Uber has 1 million active drivers updating their GPS coordinates `(lat, lon)` every 4 seconds. Scanning two separate B-Tree indexes (`lat BETWEEN ... AND lon BETWEEN ...`) is slow because each dimension alone matches tens of thousands of drivers across the whole hemisphere.

Instead, we collapse 2D coordinates into **spatial cells** so nearby points live near each other:

1. **Geohash:** Repeatedly splits the world map in half (alternating longitude and latitude bits) and encodes the bits into a short base32 string like `"9q8yyk"`. **Longer shared prefix = closer together!** Easy to store as a plain string key in Redis or SQL. *Quirk:* Edge cases across grid borders require checking the 8 surrounding neighbor cells.
2. **Quadtree:** A tree where every square splits into 4 smaller quadrants *only* when it holds too many points (say, > 500 restaurants). Dense Manhattan gets tiny squares; empty deserts keep one huge square. Great for **static places** like Yelp; harder to rebalance if points move every 4 seconds.
3. **H3 (Uber's Hexagonal Grid):** Divides Earth into **hexagons** instead of squares. Why hexagons? Every neighbor hexagon is the exact same distance from the center (unlike squares, where diagonal corners are `1.41×` farther away!). That makes radius searches and surge-pricing zones smooth and clean.

| Spatial Index | Shape | Handles Dense vs. Sparse? | Fast Updates (Moving Drivers)? | Best Interview Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Geohash** | Rectangle | Fixed grid per precision | Very fast (simple string key) | Redis `GEO`, simple nearby lookup |
| **Quadtree** | Adaptive square | Excellent (auto-splits) | Slow (tree rebalancing locks) | Yelp, Google Maps POIs, hotels |
| **H3** | Hexagon | Hierarchical resolutions | Very fast (integer cell ID) | Uber, DoorDash, surge heatmaps |

```mermaid
flowchart TD
    Q["User Location (lat, lon)"] --> Choice{"Do points move every few seconds?"}
    Choice -->|"Mostly static (Yelp, Hotels)"| QT["Quadtree / PostGIS R-Tree"]
    Choice -->|"Fast-moving (Uber, Delivery)"| GH["Geohash (Redis GEO) or H3 Hexagons"]
    GH --> Neigh["Fetch Center Cell + Ring Neighbors"]
    Neigh --> Filter["Compute Exact Haversine Distance + Rank"]
```

---

## Easy way to remember this

- **Real-time:** "Need to talk back? **WebSockets**. Just listening? **SSE**. Checking once a minute? **Short Polling**."
- **Search:** "SQL `LIKE '%word%'` scans rows; an **Inverted Index** maps `word → doc_ids`."
- **Location:** "**Quadtree** for places that stay still (Yelp), **Geohash / H3** for cars that keep moving (Uber)—always check neighbor cells and finish with exact distance."

---

## Hands-on Lab A: Mini Inverted Index for Multi-Word Search

Run this script to build an inverted index from scratch and execute an instant multi-word search.

```python
import re
from collections import defaultdict


class MiniSearchIndex:
    def __init__(self):
        self.postings = defaultdict(set)
        self.docs = {}

    def _tokenize(self, text: str) -> list[str]:
        return re.findall(r"[a-z0-9]+", text.lower())

    def add_doc(self, doc_id: int, text: str):
        self.docs[doc_id] = text
        for token in set(self._tokenize(text)):
            self.postings[token].add(doc_id)

    def search_and(self, query: str) -> list[int]:
        tokens = self._tokenize(query)
        if not tokens:
            return []
        sets = [self.postings.get(t, set()) for t in tokens]
        return sorted(set.intersection(*sets))


idx = MiniSearchIndex()
idx.add_doc(1, "Fast wood-fired Margherita Pizza downtown")
idx.add_doc(2, "Slow-cooked ramen and sushi bar")
idx.add_doc(3, "Fast vegan burger and fries")
idx.add_doc(4, "24-hour fast New York pizza delivery")

pizza_fast = idx.search_and("fast pizza")
vegan_fast = idx.search_and("fast vegan")
missing = idx.search_and("fast sushi")

print(f"'fast pizza' -> {pizza_fast}")
print(f"'fast vegan' -> {vegan_fast}")
print(f"'fast sushi' -> {missing}")

assert pizza_fast == [1, 4], "Should match both fast pizza restaurants"
assert vegan_fast == [3], "Should match doc 3"
assert missing == [], "No doc has both fast and sushi"
print("PASS")
```

## Hands-on Lab B: Geohash Encoder + Nearby Driver Lookup

Run this script to encode `(lat, lon)` coordinates into real base32 Geohashes and filter nearby drivers by shared prefix plus exact distance.

```python
import math

BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz"


def encode_geohash(lat: float, lon: float, precision: int = 6) -> str:
    lat_lo, lat_hi = -90.0, 90.0
    lon_lo, lon_hi = -180.0, 180.0
    bits = []
    even = True
    while len(bits) < precision * 5:
        if even:
            mid = (lon_lo + lon_hi) / 2
            if lon >= mid:
                bits.append(1); lon_lo = mid
            else:
                bits.append(0); lon_hi = mid
        else:
            mid = (lat_lo + lat_hi) / 2
            if lat >= mid:
                bits.append(1); lat_lo = mid
            else:
                bits.append(0); lat_hi = mid
        even = not even
    chars = []
    for i in range(0, len(bits), 5):
        val = 0
        for b in bits[i : i + 5]:
            val = (val << 1) | b
        chars.append(BASE32[val])
    return "".join(chars)


def haversine_km(lat1, lon1, lat2, lon2) -> float:
    r = 6371.0
    p1, p2 = math.radians(lat1), math.radians(lat2)
    dp, dl = math.radians(lat2 - lat1), math.radians(lon2 - lon1)
    a = math.sin(dp / 2) ** 2 + math.cos(p1) * math.cos(p2) * math.sin(dl / 2) ** 2
    return 2 * r * math.asin(math.sqrt(a))


rider = (37.7749, -122.4194)  # San Francisco
drivers = {
    "d1": (37.7755, -122.4185),  # ~0.1 km away (SF)
    "d2": (37.7790, -122.4150),  # ~0.6 km away (SF)
    "d3": (34.0522, -118.2437),  # ~559 km away (LA)
}

rider_gh = encode_geohash(*rider, precision=5)
candidates = []
for did, loc in drivers.items():
    gh = encode_geohash(*loc, precision=5)
    print(f"Driver {did}: geohash={gh} (rider={rider_gh})")
    if gh[:4] == rider_gh[:4]:
        dist = round(haversine_km(*rider, *loc), 2)
        if dist <= 2.0:
            candidates.append((did, dist))

print(f"Nearby drivers within 2km: {candidates}")
assert [d for d, _ in candidates] == ["d1", "d2"], "Should find SF drivers and skip LA"
print("PASS")
```

**Three practice ideas:**
1. Extend Lab A with a simple relevance score (count how many query words appear in the title vs. body) so better matches rank first.
2. In Lab B, inspect how changing `precision` from `4` to `7` shrinks the cell size and discuss which precision fits city-wide vs. block-level search.
3. Sketch on paper how two users connected to *different* WebSocket servers exchange a chat message using Redis Pub/Sub.

---

## 5 Realistic Interview Q&As

**Q1: When should I choose SSE instead of WebSockets?**  
**A:** Choose SSE whenever data flows strictly from server to client—live stock prices, order-tracking updates, dashboards, or streaming LLM answers. SSE runs over standard HTTP/2, passes easily through corporate proxies, and reconnects automatically without extra plumbing.

**Q2: How do WebSockets scale across 100 servers when User A is on Server 1 and User B is on Server 42?**  
**A:** Keep a lightweight session directory in Redis mapping `user_id → gateway_server_id` (or subscribe each gateway to per-room/per-user Pub/Sub channels). When Server 1 gets a message for User B, it publishes to Redis Pub/Sub (or routes directly to Server 42), which pushes it over User B's open socket.

**Q3: Why not just use PostgreSQL for full-text search instead of Elasticsearch?**  
**A:** PostgreSQL `tsvector` + GIN indexes work great up to a few million documents and keep your stack simple! Move to Elasticsearch/OpenSearch when you need fuzzy typo tolerance, multi-language analyzers, faceted filters, custom relevance scoring (BM25 + boost), or sharded search across hundreds of millions of docs.

**Q4: What is the Geohash boundary problem, and how do you fix it?**  
**A:** Two people standing 50 meters apart on opposite sides of a grid line can have completely different Geohash prefixes! The fix is simple and standard: always query the user's cell **plus its 8 surrounding neighbor cells** (9 cells total), then filter by exact Haversine distance.

**Q5: Why does Uber prefer H3 hexagons over Geohash squares?**  
**A:** Squares have two neighbor distances—4 edge neighbors and 4 farther diagonal neighbors—which makes circular radius queries awkward. Every hexagon has 6 neighbors at the exact same center-to-center distance, making ring expansion (`kRing`) and driver-supply heatmaps much cleaner.

---

## 30-second chapter cheat sheet

- **Real-time transport:** Short Polling (simple/slow) → Long Polling → **SSE** (server→client HTTP stream) → **WebSockets** (full two-way TCP).
- **WebSocket scaling:** Gateway servers hold connections; **Redis Pub/Sub or Kafka** fans messages across gateways.
- **Full-text search:** Tokenize text into an **Inverted Index** (`term → doc_ids`), synced asynchronously from your primary DB.
- **Location indexing:** **Quadtree** for static POIs (Yelp); **Geohash** or **H3 hexagons** for fast-moving drivers (Uber).
- **Boundary rule:** Always query center cell + neighbor cells, then run exact distance filtering on the small candidate set.

**Next chapter — Common Interview Traps and Answering "What If Traffic Grows 10×?".**

---

## Technical References

1. [MDN Web Docs — Using Server-Sent Events (SSE)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
2. [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
3. [Elastic Documentation — Inverted Index & Text Analysis](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html)
4. [Uber Engineering — H3: Uber's Hexagonal Hierarchical Spatial Index](https://www.uber.com/blog/h3/)
5. [Redis Documentation — Geospatial Indexes (`GEOADD` / `GEOSEARCH`)](https://redis.io/docs/latest/develop/data-types/geospatial/)
