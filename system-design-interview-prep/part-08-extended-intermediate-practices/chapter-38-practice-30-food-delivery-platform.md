# Chapter 38 — Practice 30 — Design a Food Delivery Platform (DoorDash / Swiggy / Zomato)

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 38 of 60 · Practice 30 of 50 (Level 2 — Intermediate) · Previously: Instagram Photo & Reels Platform · Now: Food Delivery Platform · Next: Hotel & Vacation Rental Booking System (Airbnb / Booking.com)  
> **One-sentence big idea:** Coordinate customers, restaurants, and couriers through a strict order state machine, predict delivery time by adding kitchen prep plus travel time, and batch nearby orders on a live geospatial dispatch grid.

---

## Step 1 (R): Clarifying Requirements

Food delivery is a **3-sided real-time marketplace**. Clarify the boundaries early so you cover all three actors cleanly.

**Functional requirements:**
- **Browse & Order (Customer):** Search nearby open restaurants, view menus, place an order, and watch the courier move live on a map.
- **Accept & Prepare (Restaurant):** Receive incoming orders on a kitchen tablet, accept/reject them, adjust prep time, and mark food ready for pickup.
- **Dispatch & Deliver (Courier):** Stream live GPS location, receive single or batched delivery offers, accept/decline within 30 seconds, pick up, and mark delivered.
- **Real-Time ETA:** Show an accurate ETA both *before* checkout (search list) and *after* checkout (live countdown).

**Non-functional requirements:**
- **Strict order consistency:** An order must never skip states, get assigned to two couriers at once, or double-charge the customer.
- **Low latency:** Search results under 300 ms; GPS tracking updates arrive on the customer's phone within 3–5 seconds.
- **Dinner-rush burstiness:** Traffic spikes 5×–8× between 6:30 PM and 8:30 PM local time (and on rainy evenings).

**Out of scope:** Payment gateway internals (Practice 16), restaurant onboarding/KYC, and coupon/loyalty rule engines.

---

## Step 2 (E): Back-of-the-Envelope Math

Estimate peak dinner-rush load to size the dispatch engine and location store.

- **Users & Partners:** 20M DAU customers, 500K restaurants, 1M active couriers at peak.
- **Orders:** 10M orders/day ≈ 115 orders/sec average, but dinner rush is 6× higher → **~700 orders/sec peak**.
- **Menu reads:** 20M users × 10 restaurant views/day = 200M reads/day ≈ 2,300 QPS average → **~14,000 QPS peak** (heavily cacheable).
- **Courier GPS pings:** 1M active couriers send `(lat, lng, speed, ts)` every 4 seconds → **250,000 location writes/sec**.
- **Location memory:** 1M couriers × ~100 bytes in Redis Geo / in-memory H3 grid = **~100 MB of RAM** (fits comfortably in memory, sharded by city/region).
- **Order storage:** 10M orders/day × 2 KB = **20 GB/day (~7.3 TB/year)** in sharded PostgreSQL.

The math makes the split clear: **order state** is low-QPS (~700/sec) and needs strong ACID transactions, while **courier GPS** is high-QPS (250K/sec) and belongs in an ephemeral in-memory geospatial store.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST & Streaming APIs

| Endpoint | Method | Actor | Request / Payload | Response & Notes |
| :--- | :--- | :--- | :--- | :--- |
| `/v1/restaurants/search` | `GET` | Customer | `?lat=...&lng=...&cuisine=thai` | Ranked open restaurants with pre-checkout ETA |
| `/v1/orders` | `POST` | Customer | `{ "restaurant_id", "items", "address_id" }` + `Idempotency-Key` | `201 Created`; starts in `PLACED` state |
| `/v1/orders/{id}/status` | `PATCH` | Restaurant / Courier | `{ "target_status": "PREPARING", "expected_version": 2 }` | Strict state transition with optimistic lock |
| `/v1/couriers/location` | `POST` | Courier | `{ "lat", "lng", "ts" }` | `204 No Content`; updates Redis Geo + active order stream |
| `/v1/dispatch/offers/{id}/accept` | `POST` | Courier | `{ "courier_id" }` | Atomic lock assigning courier to order (or batch) |
| `/v1/orders/{id}/track` | `WS/SSE` | Customer | Subscribes to `order_id` | Pushes status changes, live GPS & refreshed ETA |

### High-Level Architecture

```mermaid
flowchart LR
    Cust["Customer App"] --> GW["API Gateway"]
    Rest["Restaurant Tablet"] --> GW
    Cour["Courier App"] --> GW

    GW --> CAT["Catalog & Search Service"]
    GW --> ORD["Order Service (State Machine)"]
    GW --> LOC["Location Service"]
    GW --> TRK["Tracking WebSocket Gateway"]

    CAT --> ES[("Elasticsearch + Menu Cache")]
    ORD --> ODB[("Sharded Orders DB (PostgreSQL)")]
    ORD --> K["Kafka Event Bus"]
    K --> DSP["Dispatch & Batching Engine"]
    K --> ETA["ETA Prediction Service"]
    K --> TRK

    LOC --> GEO[("Redis Geo / H3 Index")]
    LOC --> K
    DSP --> GEO
    DSP --> ETA
    DSP --> Cour
```

### UML Design

#### Order State Machine (`stateDiagram-v2`)

Every order follows an enforced finite state machine. Invalid jumps (like `PLACED` directly to `DELIVERED`) are rejected at the service and database layers.

```mermaid
stateDiagram-v2
    [*] --> PLACED : Customer pays & submits
    PLACED --> ACCEPTED : Restaurant accepts
    PLACED --> CANCELLED : Timeout (3m) / Restaurant rejects
    ACCEPTED --> PREPARING : Kitchen starts cooking
    ACCEPTED --> CANCELLED : Customer cancels (policy check)
    PREPARING --> READY_FOR_PICKUP : Food bagged
    READY_FOR_PICKUP --> PICKED_UP : Courier scans order
    PICKED_UP --> DELIVERED : Photo proof at door
    DELIVERED --> [*]
    CANCELLED --> [*]
```

#### Core Service Class Diagram

```mermaid
classDiagram
    class OrderService {
        -OrderRepository orderRepo
        -OutboxPublisher outbox
        +placeOrder(customerId, cart, idemKey) Order
        +transitionState(orderId, targetState, expectedVer) Order
    }

    class DispatchEngine {
        -GeoIndex courierGeo
        -ETAService etaService
        -OfferLockStore locks
        +assignOrBatch(order) DispatchOffer
        +acceptOffer(offerId, courierId) bool
        +reassignOnTimeout(offerId) void
    }

    class ETAService {
        -KitchenLoadCache kitchenCache
        -RoutingClient router
        +estimatePrepSeconds(restaurantId, items) int
        +estimateDeliveryETA(order, courierLoc) int
    }

    class LocationService {
        -GeoIndex courierGeo
        -PubSub trackingPubSub
        +ingestPing(courierId, lat, lng, ts) void
        +findNearbyCouriers(lat, lng, radiusKm) List
    }

    OrderService --> DispatchEngine : triggers via Kafka on ACCEPTED
    DispatchEngine --> LocationService : queries nearby couriers
    DispatchEngine --> ETAService : scores candidate couriers & batches
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    RESTAURANTS ||--o{ ORDERS : "fulfills"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    ORDERS ||--o{ ORDER_EVENTS : "audits transitions"
    DELIVERY_BATCHES ||--o{ ORDERS : "groups 1..3 orders"

    RESTAURANTS {
        bigint restaurant_id PK
        varchar name
        double lat
        double lng
        int avg_prep_sec
        boolean is_open
    }
    ORDERS {
        bigint order_id PK
        bigint customer_id
        bigint restaurant_id FK
        bigint courier_id
        bigint batch_id FK
        varchar status
        int version
        int total_cents
        varchar idempotency_key UK
        timestamp updated_at
    }
    ORDER_ITEMS {
        bigint order_item_id PK
        bigint order_id FK
        bigint menu_item_id
        int qty
        int unit_price_cents
    }
    ORDER_EVENTS {
        bigint event_id PK
        bigint order_id FK
        varchar from_status
        varchar to_status
        varchar actor_type
        timestamp created_at
    }
    DELIVERY_BATCHES {
        bigint batch_id PK
        bigint courier_id
        varchar status
        timestamp created_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `city_id` / `order_id`)

```sql
CREATE TABLE delivery_batches (
    batch_id    BIGINT       PRIMARY KEY,
    courier_id  BIGINT       NULL,
    status      VARCHAR(24)  NOT NULL DEFAULT 'OPEN', -- OPEN, ASSIGNED, COMPLETED
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    order_id         BIGINT       PRIMARY KEY,
    city_id          INTEGER      NOT NULL,
    customer_id      BIGINT       NOT NULL,
    restaurant_id    BIGINT       NOT NULL,
    courier_id       BIGINT       NULL,
    batch_id         BIGINT       NULL REFERENCES delivery_batches(batch_id),
    status           VARCHAR(24)  NOT NULL CHECK (status IN (
                         'PLACED','ACCEPTED','PREPARING','READY_FOR_PICKUP',
                         'PICKED_UP','DELIVERED','CANCELLED')),
    version          INTEGER      NOT NULL DEFAULT 1, -- Optimistic concurrency control
    total_cents      INTEGER      NOT NULL CHECK (total_cents >= 0),
    idempotency_key  VARCHAR(64)  NOT NULL UNIQUE,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Fast lookups for active customer orders & restaurant kitchen dashboard
CREATE INDEX idx_orders_customer_recent ON orders (customer_id, created_at DESC);
CREATE INDEX idx_orders_restaurant_active
    ON orders (restaurant_id, status)
    WHERE status IN ('PLACED', 'ACCEPTED', 'PREPARING', 'READY_FOR_PICKUP');
```

#### Redis Geospatial & Real-Time Key Schemas

| Purpose | Redis Key Pattern | Data Structure | TTL & Sharding Rationale |
| :--- | :--- | :--- | :--- |
| **Available Couriers Grid** | `geo:couriers:{city_id}` | `GEO` (`ZSET` geohash) | Sharded by `city_id`; `GEOSEARCH` finds idle couriers within 3 km in ~1 ms |
| **Courier Heartbeat / Meta** | `courier:state:{courier_id}` | `HASH` (`status`, `active_batch_id`, `lat`, `lng`) | TTL `60s` refreshed every ping; vanished keys auto-drop offline couriers |
| **Dispatch Offer Lock** | `offer:lock:{order_id}` | `STRING` (`SET NX EX 35`) | Prevents two couriers from accepting the same order during a race |
| **Live Tracking Channel** | `track:order:{order_id}` | Redis Pub/Sub / Streams | Fan-out courier GPS pings to the customer's WebSocket gateway |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Coordinating the 3-Sided Marketplace

Each side of the marketplace has different failure modes and update frequencies:
- **Customer:** Needs low-latency menu browsing (serve menus from Redis/CDN; invalidate when a restaurant marks an item out of stock) and reliable checkout via an `Idempotency-Key`.
- **Restaurant:** Kitchen tablets sit on flaky Wi-Fi. Push new orders via persistent WebSocket **and** fall back to 10-second polling + automated phone call if an order sits in `PLACED` for >2 minutes.
- **Courier:** Phones go into tunnels and low-battery mode. Treat missing GPS heartbeats (>60s) as temporarily unavailable so Dispatch never sends offers to a dead phone.

### 2. Order State Machine & Concurrency Safety

Two actors can race on the same order—for instance, a customer hits **Cancel** at the exact millisecond the restaurant taps **Preparing**.

Protect every transition with an **explicit allowed-transition table** and an **optimistic lock** in SQL:
```sql
UPDATE orders
SET status = 'PREPARING', version = version + 1, updated_at = NOW()
WHERE order_id = $1 AND status = 'ACCEPTED' AND version = $2;
```
If `rows_affected == 0`, reject the stale request with `409 Conflict` and return the current status. Write the `OrderStatusChanged` event to a transactional **Outbox table** in the same DB transaction so Kafka never misses a transition.

### 3. Real-Time Two-Part ETA (Kitchen Prep + Courier Travel)

Unlike ride-hailing (which only estimates driving time), food delivery ETA is driven by two parallel clocks:

$$\text{Total ETA} = \max\bigl(\text{PrepTime}_{\text{kitchen}},\ \text{DriveTime}_{\text{courier}\to\text{rest}}\bigr) + \text{PickupBuffer} + \text{DriveTime}_{\text{rest}\to\text{customer}}$$

- **Kitchen Prep Time:** Depends on the items ordered (a wood-fired pizza takes 18 min; a cold smoothie takes 3 min) **plus current kitchen queue depth** (how many active orders that restaurant is cooking right now).
- **Just-in-Time Dispatch:** Do not dispatch a courier the second a 35-minute order is placed, or the courier sits idle for 25 minutes. Delay dispatch until `remaining_prep_time ≈ courier_drive_to_restaurant + 3 min`.
- **Two ETA Tiers:** On the search page (14K QPS), use a fast cached heuristic (Haversine distance + restaurant's rolling 30-min avg prep time). At checkout and live tracking (~700 QPS), call the full road-graph routing + ML prep-time model.

### 4. Multi-Order Courier Batching & Live GPS Tracking

During dinner rush, there are more orders than couriers. **Order Batching (Stacking)** lets one courier pick up 2 orders from the same (or very close) restaurant heading in the same direction.

| Dispatch Strategy | Courier Efficiency | Customer Wait Time | Cold-Food Risk |
| :--- | :--- | :--- | :--- |
| **Greedy 1-to-1 Nearest** | Low during rush | Fast for first order | Low |
| **Batched / Stacked (2 orders)** | **+35–50% deliveries/hr** | Slight (+4–6 min) | Controlled via max detour cap |

Dispatch scores candidate batches with a hard **freshness constraint**: never add a second order if it delays the first order's drop-off by more than 8 minutes or adds >1.5 km of detour.

For **Live GPS Tracking**, the courier sends pings every 4 seconds to `LocationService`, which updates Redis Geo and publishes to `track:order:{order_id}`. The customer's WebSocket gateway subscribes only while the order is in `PICKED_UP` (or approaching pickup), keeping fan-out tiny and stopping cleanly on `DELIVERED`.

---

## Easy way to remember this

Think of a food delivery platform as an **air-traffic control tower for hot meals**. Every order passes through strict runway checkpoints (State Machine); the tower times the courier's arrival to match when the oven dings (Prep + Travel ETA); and during rush hour it pairs two passengers heading to the same neighborhood into one shuttle (Batched Dispatch) without letting the first meal get cold.

---

## Hands-On Labs

Both labs run with Python 3 standard library only.

### Lab A: Strict Order State Machine with Optimistic Locking

```python
ALLOWED_TRANSITIONS = {
    "PLACED": {"ACCEPTED", "CANCELLED"},
    "ACCEPTED": {"PREPARING", "CANCELLED"},
    "PREPARING": {"READY_FOR_PICKUP"},
    "READY_FOR_PICKUP": {"PICKED_UP"},
    "PICKED_UP": {"DELIVERED"},
    "DELIVERED": set(),
    "CANCELLED": set(),
}


class OrderStateMachine:
    def __init__(self):
        self.orders = {}     # order_id -> {status, version}
        self.idem_keys = {}  # idem_key -> order_id

    def place_order(self, order_id, idem_key):
        if idem_key in self.idem_keys:
            return self.orders[self.idem_keys[idem_key]]  # Idempotent replay
        self.idem_keys[idem_key] = order_id
        self.orders[order_id] = {"id": order_id, "status": "PLACED", "version": 1}
        return self.orders[order_id]

    def transition(self, order_id, target_status, expected_version):
        order = self.orders[order_id]
        if order["version"] != expected_version:
            return False, "CONFLICT_STALE_VERSION"
        if target_status not in ALLOWED_TRANSITIONS[order["status"]]:
            return False, f"INVALID_TRANSITION_{order['status']}_TO_{target_status}"
        order["status"] = target_status
        order["version"] += 1
        return True, order["status"]


sm = OrderStateMachine()
o1 = sm.place_order("ord_101", idem_key="req_abc")
assert sm.place_order("ord_999", idem_key="req_abc")["id"] == "ord_101"  # Deduped

assert sm.transition("ord_101", "DELIVERED", 1) == (False, "INVALID_TRANSITION_PLACED_TO_DELIVERED")
assert sm.transition("ord_101", "ACCEPTED", 1) == (True, "ACCEPTED")
# Simulate race: restaurant starts PREPARING (v2->v3), customer concurrently sends CANCEL with stale v2
assert sm.transition("ord_101", "PREPARING", 2) == (True, "PREPARING")
assert sm.transition("ord_101", "CANCELLED", 2) == (False, "CONFLICT_STALE_VERSION")

for nxt, ver in [("READY_FOR_PICKUP", 3), ("PICKED_UP", 4), ("DELIVERED", 5)]:
    assert sm.transition("ord_101", nxt, ver) == (True, nxt)
print("Lab A PASS: Order reached", sm.orders["ord_101"]["status"], "at version", sm.orders["ord_101"]["version"])
```

### Lab B: Two-Part Real-Time ETA & Multi-Order Courier Batching

```python
import math


def dist_km(a, b):
    return math.hypot(a[0] - b[0], a[1] - b[1]) * 111.0  # approx km per degree


def estimate_eta_min(prep_min, courier_loc, rest_loc, cust_loc, speed_kmh=24.0):
    drive_to_rest = (dist_km(courier_loc, rest_loc) / speed_kmh) * 60.0
    drive_to_cust = (dist_km(rest_loc, cust_loc) / speed_kmh) * 60.0
    pickup_buffer = 2.0
    return round(max(prep_min, drive_to_rest) + pickup_buffer + drive_to_cust, 1)


def can_batch_orders(rest_loc, order1_drop, order2_drop, max_detour_km=1.5):
    # Compare direct drop1 vs drop1 -> drop2 (only checking detour added to drop1/route efficiency)
    d_r_to_1 = dist_km(rest_loc, order1_drop)
    d_r_to_2 = dist_km(rest_loc, order2_drop)
    d_1_to_2 = dist_km(order1_drop, order2_drop)
    # Route A: rest -> 1 -> 2 adds 0 detour to order1; check extra travel for order2 vs direct
    detour_for_2 = (d_r_to_1 + d_1_to_2) - d_r_to_2
    return detour_for_2 <= max_detour_km


rest = (37.775, -122.419)
courier = (37.765, -122.419)   # ~1.11 km away (~2.8 min drive)
cust_a = (37.795, -122.419)    # ~2.22 km north (~5.6 min drive)
cust_b = (37.800, -122.418)    # close to cust_a (same direction)
cust_far = (37.740, -122.450)  # opposite direction

eta = estimate_eta_min(prep_min=12.0, courier_loc=courier, rest_loc=rest, cust_loc=cust_a)
assert 19.0 <= eta <= 20.5  # max(12, 2.8) + 2.0 + 5.6 = 19.6 min
assert can_batch_orders(rest, cust_a, cust_b, max_detour_km=1.5) is True
assert can_batch_orders(rest, cust_a, cust_far, max_detour_km=1.5) is False
print("Lab B PASS: Two-part ETA =", eta, "min; Nearby batch = True, Opposite batch = False")
```

### 3 quick variations to try

1. **Kitchen load multiplier:** Scale `prep_min` in Lab B by `1 + 0.1 * active_kitchen_orders` so busy restaurants automatically publish longer ETAs.
2. **Offer expiry reassignment:** Add a 30-second offer lock to Lab A so if Courier 1 declines or times out, the order cleanly re-enters dispatch for Courier 2.
3. **3-order stack check:** Extend `can_batch_orders` to test both drop orders (`1 -> 2` and `2 -> 1`) and pick whichever keeps both customers within the freshness cap.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What happens if a courier declines an offer or loses signal before picking up the food?**  
   Each dispatch offer carries a short 30-second TTL lock in Redis. If it expires or is declined, the `DispatchEngine` immediately picks the next highest-scoring courier and increases the order's dispatch priority so food doesn't sit cold.

2. **How do you prevent a restaurant from getting overwhelmed during a sudden dinner surge?**  
   Track `active_orders` per restaurant. Automatically inflate the displayed prep ETA as queue depth grows, and allow restaurants to toggle "Busy (+15 min)" or temporarily pause new orders on their tablet.

3. **What if the courier arrives at the restaurant but the food isn't ready yet?**  
   Feed real courier wait-time events (`arrived_at_restaurant` vs. `picked_up_at`) back into the `ETAService` in real time. That updates the restaurant's live prep-time bias for all pending orders within minutes.

4. **How do you handle a customer changing their delivery address after placing the order?**  
   Allow address edits only before `PICKED_UP` and only if the new address is within the delivery zone. Recalculate distance fee + ETA, update the courier's route, and log an immutable audit event.

5. **Why shard the Orders DB and Redis Geo index by `city_id`?**  
   Food delivery is strictly regional—a customer in Chicago never orders from a restaurant in Austin. Sharding by `city_id` keeps search, dispatch, and courier GPS completely isolated so a rainstorm in one city never slows down another.

---

## 30-second chapter cheat sheet

- **3-sided split:** Separate low-QPS ACID `OrderService` (PostgreSQL) from high-QPS ephemeral `LocationService` (Redis Geo / H3).
- **Order State Machine:** Enforce strict state transitions with optimistic `version` locking + transactional Outbox events.
- **Real-time ETA:** `max(kitchen_prep, courier_to_restaurant) + pickup_buffer + restaurant_to_customer`; dispatch just-in-time so couriers don't idle.
- **Rush-hour scale:** Batch nearby same-direction orders with strict detour/freshness caps, and shard everything by `city_id`.

**Next chapter — Practice 31 — Design a Hotel & Vacation Rental Booking System (Airbnb / Booking.com).**

---

## Technical References

- [DoorDash Engineering: Next-Generation Optimization for Dasher Dispatch](https://careersatdoordash.com/blog/)
- [Uber Engineering: H3 Hexagonal Hierarchical Spatial Index](https://www.uber.com/blog/h3/)
- [Swiggy Bytes: Food Delivery Time Prediction & Dispatch](https://bytes.swiggy.com/)
- [Redis Geospatial Indexes Documentation](https://redis.io/docs/latest/develop/data-types/geospatial/)
- [Martin Fowler / Microservices.io: Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
