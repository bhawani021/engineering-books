# Chapter 30 — Practice 22 — Design a Smart Parking Lot & Occupancy System

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 30 of 60 · Practice 22 of 50 (Level 1 — Beginner) · Previously: Pastebin / Code Snippet Service (Practice 21) · Now: Smart Parking Lot & Occupancy System · Next: Feature Flag & Dynamic Config Service  
> **One-sentence big idea:** Bridge clean Object-Oriented Design (OOP/UML) with a resilient distributed system by assigning the **nearest compatible spot in `O(log N)` using per-type min-heaps**, committing entry tickets atomically, and keeping local gate controllers working even if the cloud goes offline.

"Design a Parking Lot" is the classic bridge between Low-Level Design (OOP/UML) and High-Level Distributed System Design. Junior candidates only draw classes (`Car`, `Spot`, `Ticket`). Strong candidates design **both** clean domain classes and a real-world multi-garage cloud platform with physical gates, overhead bay sensors, live occupancy displays, and offline fallback.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

### Functional Requirements
1. **Multi-floor, multi-vehicle support:** Support multiple garages and floors with spot types: `COMPACT`, `REGULAR` (SUV/sedan), `EV_CHARGING`, and `ACCESSIBLE`.
2. **Nearest-spot allocation:** At an entry gate, assign the closest available compatible spot to that gate (e.g., compact car can use a compact or regular spot; EV prefers EV spot).
3. **Entry & exit ticketing:** Issue an atomic ticket (QR/license plate) on entry; calculate dynamic hourly fee, accept payment, and lift the exit barrier on exit.
4. **Live occupancy & sensor sync:** Overhead ultrasonic/camera sensors confirm when a car actually parks or leaves, updating floor LED signs and the mobile app in real time.
5. **Pre-booking & offline gate resilience:** Allow optional spot reservations, and never trap cars inside a garage if internet connectivity drops.

### Non-Functional Requirements
- **Zero double-assignment:** Two cars entering two gates at the same millisecond must **never** be assigned the same parking spot.
- **Fast gate response:** Barrier lift and ticket print must finish in **< 500 ms** p99 so traffic does not back up onto the street.
- **High availability (edge-first):** Each physical garage must remain **99.99% operational** even during WAN/cloud outages.
- **Scale target:** 500 smart garages managed on one platform, 2,000 spots per garage (1 million total spots), ~2M entry/exit events per day.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Total Managed Spots** | 500 garages × 2,000 spots | **1,000,000 spots** |
| **Entry/Exit Events (avg / peak 10x)** | 2M / 86,400 ≈ 23/s (morning rush × 10) | **~23/s avg (~230/s peak)** |
| **Sensor Heartbeats (every 30s)** | 1M spots / 30s | **~33,300 msgs/sec** |
| **Ticket Storage (5 years)** | 1M trips/day × 365 × 5 × 400 B | **~730 GB** |
| **Per-Garage RAM for Spot Heaps** | 2,000 spots × 128 B | **~256 KB (fits in tiny Edge box!)** |
| **Sensor Bandwidth (100 B/msg)** | 33,300 × 100 B | **~3.3 MB/sec** |

Notice the huge insight from the math: **2,000 spots take only 256 KB of RAM!** That means a small local Edge Controller inside each garage can hold the entire garage's live spot state in memory and a local SQLite/PostgreSQL database, syncing asynchronously to the central cloud.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### REST & Edge-Gateway APIs

| Method & Endpoint | Request Payload | Response | Notes |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/garages/{id}/entries` | `{gate_id, plate_number, vehicle_type, idempotency_key}` | `201 Created` `{ticket_id, spot_code, floor, entry_time}` | Atomic spot lock + ticket creation |
| `POST /api/v1/tickets/{id}/checkout` | `{exit_gate_id, payment_token}` | `200 OK` `{amount_cents, status, gate_open: true}` | Computes dynamic fee, releases spot |
| `GET /api/v1/garages/{id}/occupancy` | Query: `?floor=2` | `200 OK` `{available_by_type, total_free}` | Feeds LED boards & mobile app |
| `POST /api/v1/sensors/events` | `{garage_id, spot_id, occupied: bool, ts}` | `202 Accepted` | MQTT/HTTP edge sensor ingest |

### High-Level Architecture

```mermaid
flowchart LR
    subgraph Garage["Physical Garage (Works Offline)"]
        Gates["Entry / Exit Gates + LPR Camera"] --> Edge["Local Edge Controller (Heaps + Local DB)"]
        Sensors["Bay Ultrasonic Sensors (MQTT)"] --> Edge
        Edge --> LED["Floor LED Availability Signs"]
    end
    Edge <-->|"Async Sync + Outbox"| CloudGW["Cloud API Gateway"]
    CloudGW --> ParkingSvc["Central Parking & Pricing Service"]
    ParkingSvc --> SQL["PostgreSQL (Garages, Spots, Tickets)"]
    ParkingSvc --> Redis["Redis (Live Availability Cache)"]
    ParkingSvc --> Pay["Payment Gateway"]
    CloudGW --> Mobile["Driver Mobile App"]
```

**Why Edge-First wins:** Every garage runs a lightweight Edge Controller on-site. Entry gates talk to the local Edge Controller over the garage LAN (`< 10 ms`), allocate a spot atomically, print the ticket, and queue events in a local outbox to sync with the cloud. If the fiber line outside the building gets cut, cars keep entering and exiting smoothly.

### UML Design

#### Core OOP Domain & Strategy Class Diagram

```mermaid
classDiagram
    class ParkingGarage {
        +long garageId
        +string name
        +List~ParkingFloor~ floors
        +allocateSpot(gateId, vehicleType) ParkingSpot
        +releaseSpot(spotId) void
    }
    class ParkingFloor {
        +int floorNumber
        +Map~SpotType, MinHeap~ freeSpotHeaps
        +getAvailableCount(type) int
    }
    class ParkingSpot {
        +long spotId
        +string spotCode
        +SpotType spotType
        +SpotStatus status
        +int distanceRank
        +bool sensorOccupied
        +int version
    }
    class Ticket {
        +string ticketId
        +long spotId
        +string plateNumber
        +VehicleType vehicleType
        +timestamp entryTime
        +timestamp exitTime
        +int feeCents
        +TicketStatus status
    }
    class AllocationStrategy {
        <<interface>>
        +findBestSpot(gateId, vehicleType) ParkingSpot
    }
    class NearestSpotStrategy {
        +findBestSpot(gateId, vehicleType) ParkingSpot
    }
    class PricingStrategy {
        <<interface>>
        +calculateFee(ticket, now, occupancyPct) int
    }
    class DynamicHourlyPricing {
        +int baseRateCents
        +float surgeMultiplier
        +calculateFee(ticket, now, occupancyPct) int
    }
    ParkingGarage "1" *-- "*" ParkingFloor : contains
    ParkingFloor "1" *-- "*" ParkingSpot : owns
    ParkingGarage --> AllocationStrategy : delegates
    AllocationStrategy <|.. NearestSpotStrategy
    PricingStrategy <|.. DynamicHourlyPricing
    Ticket --> ParkingSpot : reserves
```

#### Spot Lifecycle State Diagram (`stateDiagram-v2`)

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> RESERVED : Mobile Pre-Book (TTL 15m)
    RESERVED --> AVAILABLE : Reservation Expired / Cancelled
    AVAILABLE --> ASSIGNED : Entry Gate Ticket Issued
    RESERVED --> ASSIGNED : Reserved Plate Arrives at Gate
    ASSIGNED --> OCCUPIED : Bay Sensor Detects Vehicle
    ASSIGNED --> AVAILABLE : Ghost Entry Timeout (15m, no car)
    OCCUPIED --> AVAILABLE : Exit Gate Paid + Sensor Clear
    AVAILABLE --> OUT_OF_SERVICE : Maintenance Flag
    OUT_OF_SERVICE --> AVAILABLE : Maintenance Cleared
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    GARAGES ||--o{ PARKING_SPOTS : "has"
    PARKING_SPOTS ||--o{ TICKETS : "assigned to"
    TICKETS ||--o{ PAYMENTS : "settled by"
    PARKING_SPOTS ||--o{ SENSOR_EVENTS : "emits"

    GARAGES {
        bigint garage_id PK
        varchar name
        varchar timezone
        int total_spots
    }
    PARKING_SPOTS {
        bigint spot_id PK
        bigint garage_id FK
        int floor_number
        varchar spot_code
        varchar spot_type
        varchar status
        int distance_from_entry
        boolean sensor_occupied
        int version
    }
    TICKETS {
        uuid ticket_id PK
        bigint garage_id FK
        bigint spot_id FK
        varchar plate_number
        varchar vehicle_type
        varchar status
        timestamp entry_time
        timestamp exit_time
        int fee_cents
    }
    PAYMENTS {
        uuid payment_id PK
        uuid ticket_id FK
        int amount_cents
        varchar provider_ref UK
        varchar status
        timestamp created_at
    }
    SENSOR_EVENTS {
        bigint event_id PK
        bigint spot_id FK
        boolean occupied
        timestamp recorded_at
    }
```

#### Relational SQL DDL (PostgreSQL — Partitioned/Sharded by `garage_id`)

```sql
CREATE TABLE garages (
    garage_id   BIGINT PRIMARY KEY,
    name        VARCHAR(120) NOT NULL,
    timezone    VARCHAR(64)  NOT NULL,
    total_spots INT          NOT NULL CHECK (total_spots > 0)
);

CREATE TABLE parking_spots (
    spot_id             BIGINT PRIMARY KEY,
    garage_id           BIGINT      NOT NULL REFERENCES garages(garage_id),
    floor_number        INT         NOT NULL,
    spot_code           VARCHAR(16) NOT NULL,
    spot_type           VARCHAR(16) NOT NULL CHECK (spot_type IN ('COMPACT','REGULAR','EV','ACCESSIBLE')),
    status              VARCHAR(16) NOT NULL DEFAULT 'AVAILABLE',
    distance_from_entry INT         NOT NULL,
    sensor_occupied     BOOLEAN     NOT NULL DEFAULT FALSE,
    version             INT         NOT NULL DEFAULT 0,
    UNIQUE (garage_id, spot_code)
);

-- Instant nearest-available spot query per garage & spot type
CREATE INDEX idx_spots_nearest_free
    ON parking_spots (garage_id, spot_type, distance_from_entry ASC)
    WHERE status = 'AVAILABLE';

CREATE TABLE tickets (
    ticket_id    UUID PRIMARY KEY,
    garage_id    BIGINT      NOT NULL REFERENCES garages(garage_id),
    spot_id      BIGINT      NOT NULL REFERENCES parking_spots(spot_id),
    plate_number VARCHAR(20) NOT NULL,
    vehicle_type VARCHAR(16) NOT NULL,
    status       VARCHAR(16) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE','PAID','EXITED','VOID')),
    entry_time   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    exit_time    TIMESTAMPTZ NULL,
    fee_cents    INT         NOT NULL DEFAULT 0 CHECK (fee_cents >= 0)
);

-- Prevents two ACTIVE tickets from ever referencing the same spot simultaneously
CREATE UNIQUE INDEX uq_tickets_one_active_per_spot
    ON tickets (spot_id)
    WHERE status = 'ACTIVE';

CREATE INDEX idx_tickets_plate_active
    ON tickets (garage_id, plate_number)
    WHERE status = 'ACTIVE';
```

#### Redis & Edge Cache Key Schemas

| Store / Tier | Key / Partition Pattern | Stored Value | TTL / Policy | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Edge In-Memory Heap** | `heap:{gate_id}:{spot_type}` | Min-Heap of `(distance, spot_id)` | Rebuilt from local DB on restart | `O(log N)` nearest-spot pick with zero network RTT |
| **Redis (Live Counts)** | `garage:{id}:free_counts` | Hash `{COMPACT: 42, EV: 8, ...}` | `30s` refresh | Drives mobile app & lobby boards without DB load |
| **Edge Outbox Table** | `sync_outbox(seq_id, payload)` | Unsynced tickets & payments | Purged after cloud ACK | Guarantees zero lost revenue during WAN outages |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Nearest-Spot Allocation with Min-Heaps & Vehicle Compatibility
Every entry gate has a pre-computed distance to every spot (meters or walking steps). Maintain a **Min-Heap** per `(gate_id, spot_type)` keyed by `(distance, spot_id)`. Compatibility rules follow a clean fallback chain:
- `COMPACT` car → checks `COMPACT` heap first, falls back to `REGULAR` if compact is full.
- `SUV` → only `REGULAR`.
- `EV` → checks `EV` heap first, falls back to `REGULAR` if driver accepts non-charging.
- `ACCESSIBLE` → checks `ACCESSIBLE` first, then nearest `REGULAR`.

When a car enters Gate A, we pop the closest spot in `O(log N)` and lazily skip any spot already taken by Gate B (lazy deletion) before committing the DB row with `SELECT ... FOR UPDATE SKIP LOCKED` (or optimistic `WHERE version = old_version`).

### 2. Atomic Entry Tickets & Gate-Sensor Reconciliation
Drivers do not always park in the exact spot printed on their ticket! Handle real-world messiness cleanly:
- **Atomic entry:** Wrap spot status update (`AVAILABLE -> ASSIGNED`) + `INSERT INTO tickets` in one local DB transaction. The partial unique index `uq_tickets_one_active_per_spot` makes double-booking mathematically impossible.
- **Sensor drift reconciliation:** If a car parks in a different bay, the ultrasonic sensor fires `OCCUPIED` on the *actual* spot while the *assigned* spot stays empty. After a 10-minute grace window, a reconciliation worker flips the unused assigned spot back to `AVAILABLE` and marks the sensor-occupied spot as `OCCUPIED` so occupancy counts stay truthful.

### 3. Dynamic Hourly Pricing & Offline Gate Resilience
- **Pricing Strategy:** Compute fees at checkout using deterministic rules: first 15 minutes free (grace period), tiered hourly brackets, daily max cap, EV kWh surcharge, and an optional peak multiplier (`1.25×`) when garage occupancy `> 85%` at entry time (always lock the rate onto the ticket at entry so drivers are never surprised!).
- **Offline Resilience:** Store the active pricing table and spot map inside the local Edge Controller. During a cloud outage, gates keep issuing tickets locally, accept tap-to-pay via offline EMV store-and-forward (up to a configurable floor limit), and replay the local `sync_outbox` to the cloud once connectivity returns.

### Key Architectural Trade-Offs

| Decision | Option A | Option B | Interview Winner & Why |
| :--- | :--- | :--- | :--- |
| **Control Plane Location** | Cloud-only central API | Local Edge Controller + Cloud Sync | **Edge + Cloud** — internet outage never traps 1,000 cars inside |
| **Spot Concurrency Control** | Global garage lock | `FOR UPDATE SKIP LOCKED` + partial unique index | **Row-level skip-locked** — multiple entry gates run concurrently |
| **Nearest Spot Search** | `ORDER BY distance LIMIT 1` scan | Per-gate Min-Heap + DB commit check | **Min-Heap + DB verify** — sub-ms pick, DB guarantees ACID truth |
| **Sensor Ingestion** | Every heartbeat writes to SQL | Debounce state changes at Edge | **Edge debounce** — slashes 33k msgs/sec down to < 50 state flips/sec |

### Failure Modes & Mitigations
- **Edge Controller hardware crash:** Run an active-passive pair of mini-PCs in the garage booth sharing a replicated local DB; failover takes `< 3 seconds`.
- **Broken bay sensor stuck "OCCUPIED":** Flag any spot stuck occupied for `> 72 hours` with no matching active ticket and alert garage staff.
- **Lost physical ticket:** Look up the active ticket by License Plate Recognition (LPR) camera capture stored in `idx_tickets_plate_active`.

---

## Easy way to remember this

- **OOP + Distributed Bridge:** Clean `Strategy` interfaces for allocation & pricing; Edge + Cloud architecture for scale.
- **256 KB per garage:** A whole 2,000-spot garage easily fits in a local Edge box's RAM!
- **Min-Heap for speed, Partial Unique Index for truth:** `O(log N)` nearest spot + zero double-booking.
- **Debounce sensors, lock rates at entry:** Only send state *changes* to the DB, and freeze the surge multiplier on the ticket at entry time.

---

## Hands-On Labs

### Lab A — Multi-Floor Min-Heap Spot Allocator & Dynamic Hourly Pricing

```python
import heapq
import math
from dataclasses import dataclass

COMPATIBILITY = {
    "COMPACT": ["COMPACT", "REGULAR"],
    "SUV": ["REGULAR"],
    "EV": ["EV", "REGULAR"],
    "ACCESSIBLE": ["ACCESSIBLE", "REGULAR"],
}


@dataclass
class Spot:
    spot_id: str
    spot_type: str
    distance: int
    status: str = "AVAILABLE"  # AVAILABLE, ASSIGNED, OCCUPIED


class SmartGarage:
    def __init__(self, spots: list[Spot]):
        self.spots = {s.spot_id: s for s in spots}
        self.heaps = {t: [] for t in ("COMPACT", "REGULAR", "EV", "ACCESSIBLE")}
        for s in spots:
            heapq.heappush(self.heaps[s.spot_type], (s.distance, s.spot_id))
        self.active_tickets = {}

    def occupancy_pct(self) -> float:
        used = sum(1 for s in self.spots.values() if s.status != "AVAILABLE")
        return used / len(self.spots)

    def enter(self, ticket_id: str, vehicle_type: str, entry_min: int) -> str:
        for stype in COMPATIBILITY[vehicle_type]:
            heap = self.heaps[stype]
            while heap:
                _, sid = heapq.heappop(heap)
                spot = self.spots[sid]
                if spot.status == "AVAILABLE":
                    spot.status = "ASSIGNED"
                    surge = 1.25 if self.occupancy_pct() > 0.75 else 1.0
                    self.active_tickets[ticket_id] = (sid, entry_min, surge)
                    return sid
        raise RuntimeError("Garage Full")

    def exit(self, ticket_id: str, exit_min: int, hourly_cents: int = 400) -> int:
        sid, entry_min, surge = self.active_tickets.pop(ticket_id)
        duration = max(0, exit_min - entry_min)
        fee = 0 if duration <= 15 else int(math.ceil(duration / 60.0) * hourly_cents * surge)
        spot = self.spots[sid]
        spot.status = "AVAILABLE"
        heapq.heappush(self.heaps[spot.spot_type], (spot.distance, spot.spot_id))
        return fee


if __name__ == "__main__":
    garage = SmartGarage([
        Spot("F1-C1", "COMPACT", 10),
        Spot("F1-R1", "REGULAR", 20),
        Spot("F1-EV1", "EV", 15),
        Spot("F2-R2", "REGULAR", 50),
    ])
    assert garage.enter("T1", "COMPACT", 0) == "F1-C1"
    assert garage.enter("T2", "COMPACT", 5) == "F1-R1"  # Falls back to nearest REGULAR
    assert garage.enter("T3", "EV", 10) == "F1-EV1"
    assert garage.enter("T4", "SUV", 12) == "F2-R2"    # Occupancy >= 75% triggers 1.25x surge
    assert garage.exit("T1", 10) == 0                  # 10 min <= 15 min grace period
    assert garage.exit("T4", 132) == 1000              # 2 hrs * 400 * 1.25 = 1000 cents
    assert garage.enter("T5", "COMPACT", 140) == "F1-C1"  # Nearest freed spot reused
    print("Lab A: nearest-spot min-heap + fallback + dynamic pricing -> PASS")
```

### Lab B — Concurrent Gate Race Test & Offline Outbox Sync

```python
import threading


class AtomicEdgeController:
    def __init__(self, spot_ids: list[str]):
        self._lock = threading.Lock()
        self.free_spots = list(spot_ids)
        self.assignments = {}
        self.outbox = []
        self.cloud_synced = []

    def try_enter(self, car_id: str) -> str | None:
        with self._lock:
            if not self.free_spots:
                return None
            spot = self.free_spots.pop(0)
            self.assignments[car_id] = spot
            self.outbox.append({"event": "ENTRY", "car": car_id, "spot": spot})
            return spot

    def flush_to_cloud(self, cloud_online: bool) -> int:
        if not cloud_online:
            return 0
        with self._lock:
            flushed = len(self.outbox)
            self.cloud_synced.extend(self.outbox)
            self.outbox.clear()
            return flushed


if __name__ == "__main__":
    edge = AtomicEdgeController([f"S{i}" for i in range(25)])
    assigned = []
    threads = [threading.Thread(target=lambda c=i: assigned.append(edge.try_enter(f"CAR-{c}"))) for i in range(40)]
    for t in threads: t.start()
    for t in threads: t.join()

    winners = [s for s in assigned if s is not None]
    assert len(winners) == 25 and len(set(winners)) == 25, "Double assignment detected!"
    assert edge.flush_to_cloud(cloud_online=False) == 0 and len(edge.outbox) == 25
    assert edge.flush_to_cloud(cloud_online=True) == 25 and len(edge.cloud_synced) == 25
    print("Lab B: 40 concurrent cars -> 25 unique spots, 25 outbox events synced -> PASS")
```

### 3 Quick Interview Variations
1. **Valet parking mode:** Add a `ValetAttendant` assignment queue and allow double-parked tandem lanes where blocking spots track `blocked_by_spot_id`.
2. **EV charging billing integration:** Stream meter telemetry (`kWh`) from the OCPP charger controller onto the active `ticket_id` and add an idle fee after battery hits 100%.
3. **Airport multi-day reservations:** Split inventory into reserved quota vs. drive-up quota per date bucket using interval availability counts.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: How do you assign the nearest spot when a garage has 4 different entry gates?**  
   **A:** Maintain one Min-Heap per `(gate_id, spot_type)` sorted by distance to *that* gate. When Gate A allocates spot `F1-12`, it marks the spot `ASSIGNED` in the shared spot map; when Gate B later pops `F1-12` from its own heap, it sees `status != AVAILABLE`, skips it lazily, and pops the next closest spot.
2. **Q: What if a driver ignores their assigned spot `F1-12` and parks in `F2-05`?**  
   **A:** Overhead bay sensors detect `F2-05` turned occupied and `F1-12` stayed empty. After a 10-minute grace window, the edge reconciler releases `F1-12` back to the free heap and marks `F2-05` occupied so no other driver is sent into an occupied bay.
3. **Q: Why use a partial unique index on `tickets(spot_id) WHERE status = 'ACTIVE'`?**  
   **A:** It enforces "at most one active car per spot" directly inside the database engine, while still allowing millions of historical `EXITED` tickets for that same spot to stay in the table for billing audits.
4. **Q: How do you handle 33,000 sensor heartbeats per second without melting your cloud database?**  
   **A:** Do **not** forward raw heartbeats to the cloud SQL DB. Aggregate them inside the local Edge Controller over MQTT, debounce noisy readings (require 2 seconds steady state), and only publish actual state transitions (`FREE <-> OCCUPIED`) to the cloud.
5. **Q: How do you prevent double-charging if the exit payment terminal retries on a flaky network?**  
   **A:** Require an `idempotency_key` (derived from `ticket_id + checkout_attempt`) on `POST /checkout` and store `provider_ref` with a `UNIQUE` constraint in `payments`. Retries safely return the original `gate_open: true` receipt.

---

## 30-second chapter cheat sheet

- **OOP + Distributed bridge:** Clean Strategy pattern (`AllocationStrategy`, `PricingStrategy`) backed by an **Edge-First + Cloud-Sync** architecture.
- **Nearest spot:** Per-gate, per-type **Min-Heaps** (`O(log N)`) with compatibility fallback (`COMPACT -> REGULAR`) and lazy deletion.
- **Zero double-booking:** Atomic local transaction + `FOR UPDATE SKIP LOCKED` + partial unique index on active tickets.
- **Sensor scale:** Edge controller debounces 33k/sec MQTT heartbeats and reconciles ghost/mis-parked bays.
- **Offline safety:** 256 KB state fits in an on-site Edge box with a local outbox that replays when WAN recovers.

**Next chapter — Practice 23 — Design a Feature Flag & Dynamic Config Service (LaunchDarkly).**

---

## Technical References

1. [PostgreSQL Documentation — `SELECT ... FOR UPDATE SKIP LOCKED`](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
2. [MQTT 5.0 OASIS Standard — Lightweight IoT Sensor Messaging](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
3. [AWS IoT Greengrass — Local Edge Processing & Offline Sync](https://docs.aws.amazon.com/greengrass/v2/developerguide/what-is-iot-greengrass.html)
4. [Martin Fowler — Strategy Pattern & Domain Modeling](https://martinfowler.com/eaaCatalog/)
