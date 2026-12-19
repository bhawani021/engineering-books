# Chapter 39 — Practice 31 — Design a Hotel & Vacation Rental Booking System (Airbnb / Booking.com)

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 39 of 60 · Practice 31 of 50 (Level 2 — Intermediate) · Previously: Food Delivery Platform · Now: Hotel & Vacation Rental Booking System · Next: Podcast & Music Streaming Service (Spotify)  
> **One-sentence big idea:** Serve fast geo-and-date search from Elasticsearch, then enforce zero double-booking in PostgreSQL using per-night inventory rows or date-range exclusion constraints with atomic price snapshots.

---

## Step 1 (R): Clarifying Requirements

Booking platforms handle two very different property types: **hotels** (many interchangeable rooms of the same type, e.g., 50 Deluxe Queens) and **vacation rentals** (unique homes with quantity = 1). Clarify both early.

**Functional requirements:**
- **Search available stays:** Search by city/map bounding box, check-in/check-out dates, guest count, and price range.
- **View dynamic pricing:** Show accurate nightly rates (base rate + weekend/seasonal rules + occupancy adjustments) and total stay cost.
- **Book without double-booking:** Atomically reserve a hotel room type or unique rental for `[check_in, check_out)` even when two guests click "Book" simultaneously.
- **Cancel & refund:** Guests can cancel according to the property's cancellation tier and immediately release inventory back for sale.

**Non-functional requirements:**
- **Extreme read-to-write ratio:** Roughly **100:1 to 500:1** (hundreds of date/map searches per actual booking).
- **Strong consistency on booking writes:** Zero unintended double-bookings. Eventual consistency (a few seconds lag) is fine on search results.
- **Low latency:** Search responses under 300 ms p99; booking confirmation under 1 second.

**Out of scope:** Payment processor ledger (Practice 16), host messaging chat, reviews/ratings moderation, and flight bundling.

---

## Step 2 (E): Back-of-the-Envelope Math

Estimate inventory rows and search QPS to size the database and search cluster.

- **Properties & Room Types:** 5M unique vacation rentals + 500K hotels (avg 5 room types each = 2.5M room types) = **7.5M bookable listing/room types**.
- **Per-night inventory horizon:** Bookings open up to 365 days ahead → 7.5M × 365 = **~2.7 billion inventory rows**.
  - At ~80 bytes/row (IDs, date, total, reserved, price, version) = **~220 GB** of raw data (~450 GB with indexes) — fits cleanly across 8–16 PostgreSQL shards!
- **Search QPS:** 50M DAU × 10 searches/day = 500M searches/day ≈ **5,800 QPS average** (peak holiday traffic 4× ≈ **23,000 QPS**).
- **Booking writes:** 2M bookings/day ≈ **23 writes/sec average** (peak 10× during holiday flash deals ≈ **230 writes/sec**).

This math reveals the golden rule of booking systems: **230 writes/sec is tiny for PostgreSQL**, so never sacrifice ACID safety on bookings. Put all horizontal scaling effort into the **23,000 QPS search layer**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST APIs

| Endpoint | Method | Request / Params | Response & Notes |
| :--- | :--- | :--- | :--- |
| `/v1/stays/search` | `GET` | `?bbox=...&check_in=2026-07-10&check_out=2026-07-13&guests=2&max_price=250` | Paginated available listings + estimated total price |
| `/v1/listings/{id}/quote` | `POST` | `{ "room_type_id", "check_in", "check_out", "guests" }` | Exact nightly breakdown + signed `quote_token` (10-min TTL) |
| `/v1/reservations` | `POST` | `{ "room_type_id", "check_in", "check_out", "quote_token" }` + `Idempotency-Key` | `201 Created` (atomic inventory lock) or `409 Conflict` |
| `/v1/reservations/{id}/cancel` | `POST` | `{ "reason": "change_of_plans" }` | Atomically releases nightly inventory & triggers refund |
| `/v1/hosts/pricing-rules` | `PUT` | `{ "room_type_id", "start_date", "end_date", "nightly_cents" }` | Updates nightly base rates & publishes index refresh |

### High-Level Architecture

```mermaid
flowchart LR
    C["Web / Mobile Guest"] --> GW["API Gateway"]
    H["Host / Hotel Portal"] --> GW

    GW --> SRCH["Search Service"]
    GW --> PRC["Pricing & Quote Service"]
    GW --> RES["Reservation Service"]

    SRCH --> ES[("Elasticsearch (Geo + Dates + Price)")]
    SRCH --> RC[("Redis Listing Cache")]
    PRC --> DB[("Sharded PostgreSQL (Inventory & Bookings)")]
    RES --> DB
    RES --> PAY["Payment Service"]
    RES --> K["Kafka (CDC / Outbox)"]
    H --> DB

    K --> IDX["Search Indexer Workers"]
    IDX --> ES
```

Search reads hit **Elasticsearch** (backed by async Kafka/CDC updates), while checkout quotes and booking writes go straight to the authoritative **PostgreSQL** shard for that `property_id`.

### UML Design

#### Core Booking & Inventory Class Diagram

```mermaid
classDiagram
    class SearchService {
        -ElasticClient esClient
        -ListingCache cache
        +searchStays(bbox, checkIn, checkOut, guests, filters) List
    }

    class PricingService {
        -InventoryRepository invRepo
        -PricingRuleEngine ruleEngine
        +computeStayQuote(roomTypeId, checkIn, checkOut) StayQuote
    }

    class ReservationService {
        -InventoryRepository invRepo
        -ReservationRepository resRepo
        -PaymentClient payments
        -OutboxPublisher outbox
        +bookStay(guestId, roomTypeId, checkIn, checkOut, idemKey) Reservation
        +cancelStay(reservationId, guestId) RefundReceipt
    }

    class RoomNightInventory {
        +long roomTypeId
        +date stayDate
        +int totalRooms
        +int reservedRooms
        +int overbookLimit
        +int nightlyPriceCents
        +int version
        +hasCapacity(qty) bool
    }

    class Reservation {
        +long reservationId
        +long roomTypeId
        +date checkIn
        +date checkOut
        +int lockedTotalCents
        +string status
    }

    ReservationService --> PricingService : locks quote snapshot
    ReservationService --> RoomNightInventory : atomically updates per night
    ReservationService --> Reservation : creates / cancels
```

#### Zero Double-Booking Checkout Sequence Diagram

```mermaid
sequenceDiagram
    participant G as Guest Client
    participant RS as ReservationService
    participant DB as PostgreSQL (Property Shard)
    participant PAY as PaymentService
    participant K as Kafka -> Elasticsearch

    G->>RS: POST /v1/reservations (room=42, Jul 10-13, IdemKey=k9)
    RS->>DB: BEGIN TX
    RS->>DB: SELECT stay_date, total_rooms, reserved_rooms, overbook_limit, version FROM room_inventory WHERE room_type_id=42 AND stay_date IN ('07-10','07-11','07-12') ORDER BY stay_date ASC FOR UPDATE
    DB-->>RS: 3 locked night rows (all have capacity)
    RS->>DB: UPDATE room_inventory SET reserved_rooms = reserved_rooms + 1, version = version + 1 WHERE room_type_id=42 AND stay_date IN ('07-10','07-11','07-12')
    RS->>DB: INSERT INTO reservations (..., status='PENDING_PAYMENT', total_cents=54000)
    RS->>DB: COMMIT TX

    RS->>PAY: Charge $540 (IdemKey=k9)
    alt Payment Succeeded
        PAY-->>RS: 200 OK (charge_id)
        RS->>DB: UPDATE reservations SET status='CONFIRMED' + Outbox event
        RS--)K: InventoryChanged -> refresh Elasticsearch
        RS-->>G: 201 Created (CONFIRMED)
    else Payment Failed / Timeout
        PAY-->>RS: 402 Declined
        RS->>DB: Compensating TX: status='FAILED' & reserved_rooms = reserved_rooms - 1
        RS-->>G: 402 Payment Failed
    end
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    PROPERTIES ||--o{ ROOM_TYPES : "offers"
    ROOM_TYPES ||--o{ ROOM_INVENTORY : "has per-night stock"
    ROOM_TYPES ||--o{ RESERVATIONS : "booked by"
    RESERVATIONS ||--o{ RESERVATION_NIGHTS : "locks price snapshot"

    PROPERTIES {
        bigint property_id PK
        bigint host_id
        varchar property_kind
        varchar cancel_policy
        double lat
        double lng
    }
    ROOM_TYPES {
        bigint room_type_id PK
        bigint property_id FK
        varchar name
        int max_guests
        int base_price_cents
        smallint overbook_pct
    }
    ROOM_INVENTORY {
        bigint room_type_id PK
        date stay_date PK
        int total_rooms
        int reserved_rooms
        int overbook_limit
        int nightly_price_cents
        int version
    }
    RESERVATIONS {
        bigint reservation_id PK
        bigint room_type_id FK
        bigint guest_id
        date check_in
        date check_out
        int total_cents
        varchar status
        varchar idempotency_key UK
    }
    RESERVATION_NIGHTS {
        bigint reservation_id PK
        date stay_date PK
        int locked_price_cents
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `property_id`)

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

-- Model 1: Per-Night Inventory Table (Ideal for Hotels & Flexible Rentals)
CREATE TABLE room_inventory (
    room_type_id       BIGINT   NOT NULL,
    stay_date          DATE     NOT NULL,
    total_rooms        INTEGER  NOT NULL CHECK (total_rooms > 0),
    reserved_rooms     INTEGER  NOT NULL DEFAULT 0 CHECK (reserved_rooms >= 0),
    overbook_limit     INTEGER  NOT NULL DEFAULT 0 CHECK (overbook_limit >= 0),
    nightly_price_cents INTEGER NOT NULL CHECK (nightly_price_cents > 0),
    version            INTEGER  NOT NULL DEFAULT 1,
    PRIMARY KEY (room_type_id, stay_date),
    -- Hard DB-level safety net: impossible to exceed allowed capacity even under bugs
    CONSTRAINT chk_no_oversell CHECK (reserved_rooms <= total_rooms + overbook_limit)
);

CREATE TABLE reservations (
    reservation_id   BIGINT       PRIMARY KEY,
    property_id      BIGINT       NOT NULL,
    room_type_id     BIGINT       NOT NULL,
    guest_id         BIGINT       NOT NULL,
    check_in         DATE         NOT NULL,
    check_out        DATE         NOT NULL,
    stay_range       DATERANGE    GENERATED ALWAYS AS (daterange(check_in, check_out, '[)')) STORED,
    total_cents      INTEGER      NOT NULL CHECK (total_cents > 0),
    status           VARCHAR(24)  NOT NULL CHECK (status IN (
                         'PENDING_PAYMENT','CONFIRMED','CANCELLED','FAILED')),
    idempotency_key  VARCHAR(64)  NOT NULL UNIQUE,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_valid_dates CHECK (check_out > check_in)
);

CREATE INDEX idx_res_guest_recent ON reservations (guest_id, created_at DESC);

-- Model 2: Optional Exclusion Constraint for Unique Vacation Rentals (qty = 1)
-- Guarantees PostgreSQL itself rejects any overlapping [check_in, check_out) booking!
CREATE TABLE rental_unit_locks (
    reservation_id  BIGINT    PRIMARY KEY REFERENCES reservations(reservation_id),
    unit_id         BIGINT    NOT NULL,
    stay_range      DATERANGE NOT NULL,
    EXCLUDE USING gist (unit_id WITH =, stay_range WITH &&)
);
```

#### Elasticsearch & Redis Key Schemas

| Store | Index / Key Pattern | Structure & Fields | Sharding & Refresh Rationale |
| :--- | :--- | :--- | :--- |
| **Elasticsearch Stays** | `stays_v1` (routed by `geo_region`) | `geo_point` (`lat,lng`), `max_guests`, `min_nightly_cents`, `unavailable_dates[]` (date array of sold-out nights) | Fast `geo_bounding_box` + `must_not` terms query on requested dates (`[Jul 10, Jul 11, Jul 12]`) |
| **Redis Quote Token** | `quote:{quote_token}` | JSON `{room_type_id, dates, nightly_breakdown, total_cents}` | TTL `600s`; guarantees guest pays the exact price shown on checkout screen |
| **Redis Booking Idempotency** | `idem:res:{idempotency_key}` | `STRING` (`reservation_id`) | TTL `24h`; stops accidental double-clicks on slow hotel Wi-Fi |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Fast Date-Range Availability Search

Running `JOIN room_inventory` across 100,000 hotels in a city on every search query would destroy PostgreSQL. Instead, denormalize into **Elasticsearch**:

- Each listing document stores `location` (`geo_point`), amenities, base price, and an array of **`sold_out_dates`** (e.g., `["2026-07-11", "2026-07-12"]`) for the next 365 days.
- To search for `[2026-07-10, 2026-07-13)`, `SearchService` expands the requested nights to `["2026-07-10", "2026-07-11", "2026-07-12"]` and asks Elasticsearch for listings inside the map box whose `sold_out_dates` has **zero overlap** (`bool.must_not.terms`).
- Why is a 2-second CDC lag to Elasticsearch totally fine? Because `ReservationService` **always re-verifies real inventory inside PostgreSQL** at checkout! If the very last room sold 1 second ago, the guest gets a clean `409 Conflict` instead of a double-booking.

### 2. Preventing Double Booking Across Overlapping Date Ranges

Notice we model stays as **half-open intervals** `[check_in, check_out)`: checking out on July 13 and another guest checking in on July 13 is **not** a conflict (only the nights of July 10, 11, 12 are occupied).

There are two rock-solid ways to enforce zero double-booking in PostgreSQL:

| Pattern | How It Works | Pros | Best Used For |
| :--- | :--- | :--- | :--- |
| **Per-Night `room_inventory` Rows + `CHECK` + Lock** | Lock rows for all stay nights in sorted `stay_date ASC` order (preventing deadlocks) and increment `reserved_rooms` (either `SELECT ... FOR UPDATE` or optimistic `WHERE version = $v`) | Handles multi-room hotels (50 rooms), nightly dynamic prices, and overbooking buffers cleanly | **Hotels & hybrid platforms** |
| **PostgreSQL `EXCLUDE USING gist` on `DATERANGE`** | GiST spatial index enforces at the storage engine level that no two active bookings for the same `unit_id` have overlapping `daterange`s (`&&`) | Impossible to have overlapping dates even without maintaining 365 daily rows | **Unique 1-unit Airbnb homes** |

**Pro tip on deadlock prevention:** Always lock or update `room_inventory` rows in **ascending `stay_date` order**. If Guest A books Jul 10–12 and Guest B books Jul 11–13 concurrently, both acquire locks from earliest date to latest date—making circular deadlocks impossible.

### 3. Dynamic Nightly Pricing & Price Snapshots

Each night of a 3-night stay can have a different price: Friday and Saturday cost more than Thursday, and prices rise automatically when a hotel crosses 80% occupancy.

- **Compute per night:** `effective_price = base_rate * day_of_week_mult * season_mult * occupancy_surge_mult`.
- **Lock a price snapshot:** Save every night's exact price into `reservation_nights` when the booking is created. If the host raises the price tomorrow, existing guests' receipts and refund math never change.

### 4. Cancellations & Overbooking Buffer Policy

Hotels routinely experience 5–10% no-shows and last-minute cancellations, so they intentionally allow a small **overbooking buffer** (e.g., 100 physical rooms with `overbook_limit = 5`, selling up to 105). Unique Airbnb homes **never** overbook (`overbook_limit = 0`) because there is no spare identical house next door.

Modeling `overbook_limit` directly in the SQL constraint `CHECK (reserved_rooms <= total_rooms + overbook_limit)` handles both business models in one table! When a guest cancels, run one atomic transaction: flip `reservations.status = 'CANCELLED'`, decrement `reserved_rooms` for each night, compute refund based on `cancel_policy` (Flexible / Moderate / Strict), and emit an Outbox event to reopen the dates in Elasticsearch.

---

## Easy way to remember this

Think of a booking system like a **travel agency storefront connected to a hotel's iron ledger book**. The glossy window display (Elasticsearch) shows which rooms look free in milliseconds; when you pay, the front desk opens the iron ledger (PostgreSQL), flips to every single night of your stay in calendar order, checks that `reserved <= total + overbook_limit`, and writes your locked price in permanent ink.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Atomic Per-Night Inventory & Double-Booking Guard

```python
from datetime import date, timedelta


def stay_nights(check_in, check_out):
    d = check_in
    nights = []
    while d < check_out:  # Half-open [check_in, check_out)
        nights.append(d)
        d += timedelta(days=1)
    return nights


class BookingLedger:
    def __init__(self):
        # (room_type_id, date) -> {total, reserved, overbook, version}
        self.inventory = {}
        self.reservations = {}

    def seed_room(self, room_type_id, start, days, total_rooms, overbook_limit=0):
        for i in range(days):
            d = start + timedelta(days=i)
            self.inventory[(room_type_id, d)] = {
                "total": total_rooms, "reserved": 0, "overbook": overbook_limit, "version": 1
            }

    def book(self, res_id, room_type_id, check_in, check_out):
        nights = sorted(stay_nights(check_in, check_out))  # Sorted order prevents deadlocks
        # Step 1: Validate all nights before mutating (atomic all-or-nothing check)
        for n in nights:
            row = self.inventory[(room_type_id, n)]
            if row["reserved"] + 1 > row["total"] + row["overbook"]:
                return False, f"SOLD_OUT_ON_{n.isoformat()}"
        # Step 2: Commit increment across all nights
        for n in nights:
            row = self.inventory[(room_type_id, n)]
            row["reserved"] += 1
            row["version"] += 1
        self.reservations[res_id] = (room_type_id, nights, "CONFIRMED")
        return True, "CONFIRMED"

    def cancel(self, res_id):
        room_type_id, nights, status = self.reservations[res_id]
        if status != "CONFIRMED":
            return False
        for n in nights:
            self.inventory[(room_type_id, n)]["reserved"] -= 1
        self.reservations[res_id] = (room_type_id, nights, "CANCELLED")
        return True


ledger = BookingLedger()
# Unique vacation rental (total=1, overbook=0)
ledger.seed_room("airbnb_villa", date(2026, 7, 10), days=6, total_rooms=1, overbook_limit=0)
assert ledger.book("r1", "airbnb_villa", date(2026, 7, 10), date(2026, 7, 13)) == (True, "CONFIRMED")
# Overlapping stay fails atomically (Jul 12 is already booked -> Jul 13 stays untouched!)
assert ledger.book("r2", "airbnb_villa", date(2026, 7, 12), date(2026, 7, 14)) == (False, "SOLD_OUT_ON_2026-07-12")
assert ledger.inventory[("airbnb_villa", date(2026, 7, 13))]["reserved"] == 0
# Back-to-back check-in on Jul 13 succeeds because [10, 13) does not include Jul 13!
assert ledger.book("r3", "airbnb_villa", date(2026, 7, 13), date(2026, 7, 15)) == (True, "CONFIRMED")

# Hotel with 2 rooms + 1 overbooking buffer allows 3rd booking, blocks 4th
ledger.seed_room("hotel_queen", date(2026, 7, 10), days=3, total_rooms=2, overbook_limit=1)
for i in range(3):
    assert ledger.book(f"h{i}", "hotel_queen", date(2026, 7, 10), date(2026, 7, 12))[0] is True
assert ledger.book("h3", "hotel_queen", date(2026, 7, 10), date(2026, 7, 12))[0] is False
assert ledger.cancel("h0") is True
assert ledger.book("h3", "hotel_queen", date(2026, 7, 10), date(2026, 7, 12))[0] is True
print("Lab A PASS: Zero double-booking, back-to-back check-in, overbook cap & cancel release verified!")
```

### Lab B: Date-Range Availability Search & Dynamic Nightly Pricing

```python
from datetime import date, timedelta


def get_nights(check_in, check_out):
    return [check_in + timedelta(days=i) for i in range((check_out - check_in).days)]


class StaySearchAndPricing:
    def __init__(self):
        self.listings = []  # {id, city, base_cents, occupancy_pct, sold_out_dates: set}

    def add_listing(self, listing_id, city, base_cents, occupancy_pct, sold_out_dates):
        self.listings.append({
            "id": listing_id, "city": city, "base": base_cents,
            "occ": occupancy_pct, "sold_out": set(sold_out_dates)
        })

    def dynamic_stay_total(self, listing, nights):
        total = 0
        for d in nights:
            mult = 1.25 if d.weekday() in (4, 5) else 1.0  # Fri/Sat +25%
            if listing["occ"] >= 80:
                mult *= 1.15  # High occupancy +15%
            total += int(round(listing["base"] * mult))
        return total

    def search(self, city, check_in, check_out, max_total_cents):
        nights = get_nights(check_in, check_out)
        night_set = set(nights)
        results = []
        for lst in self.listings:
            if lst["city"] != city or (lst["sold_out"] & night_set):
                continue
            total = self.dynamic_stay_total(lst, nights)
            if total <= max_total_cents:
                results.append((lst["id"], total))
        return sorted(results, key=lambda x: x[1])


engine = StaySearchAndPricing()
engine.add_listing("stay_a", "Paris", base_cents=10000, occupancy_pct=50, sold_out_dates=[date(2026, 7, 11)])
engine.add_listing("stay_b", "Paris", base_cents=10000, occupancy_pct=85, sold_out_dates=[date(2026, 7, 15)])
engine.add_listing("stay_c", "Paris", base_cents=9000, occupancy_pct=40, sold_out_dates=[])

# Thu Jul 9 -> Sun Jul 12 (Thu, Fri, Sat): stay_a blocked on Jul 11!
matches = engine.search("Paris", date(2026, 7, 9), date(2026, 7, 12), max_total_cents=45000)
assert [m[0] for m in matches] == ["stay_c", "stay_b"]
# stay_c: Thu(9000) + Fri(11250) + Sat(11250) = 31500
assert matches[0][1] == 31500
print("Lab B PASS: Available Paris stays with dynamic pricing =", matches)
```

### 3 quick variations to try

1. **Optimistic version retry:** Add `expected_versions` checking to Lab A's `book()` method so a stale checkout fails with `VERSION_CONFLICT` instead of blind overwrite.
2. **10-minute checkout hold:** Add a `PENDING_PAYMENT` expiry timestamp in Lab A and write a `release_expired_holds(now)` sweeper that returns abandoned rooms to inventory.
3. **Cancellation refund tiers:** In Lab A's `cancel()`, pass `days_before_checkin` and return 100% refund if `>= 7 days`, 50% if `2..6 days`, and 0% if `< 2 days`.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a user clicks "Book", inventory is reserved, and then their credit card takes 20 seconds or their browser closes?**  
   Never hold a PostgreSQL row lock across an external Payment HTTP call! Commit `status='PENDING_PAYMENT'` + increment `reserved_rooms` in a quick DB transaction, call the Payment Service outside the DB lock, and run a background sweeper that cancels and releases any `PENDING_PAYMENT` reservation older than 10 minutes.

2. **What happens during a massive event (like the Olympics) when 10,000 users try to book the last room in one hotel?**  
   Database row contention happens on that specific `room_inventory` row. Put an API rate limiter and short-lived Redis "sold-out" cache flag (`soldout:{room_type_id}:{date}`) in front of `ReservationService` so once `reserved == total + overbook`, traffic is rejected at the edge in 1 ms without hitting PostgreSQL.

3. **How do you sync inventory with external hotel channel managers (Expedia, Marriott PMS)?**  
   Use idempotent webhooks + a reconciliation worker that polls external PMS inventory snapshots. Every external reservation flows through the exact same `ReservationService` transaction so direct bookings and OTA bookings share one source of truth.

4. **Why store `stay_date` rows instead of only start/end timestamps?**  
   Hotels have *per-night* room counts, *per-night* prices, and *per-night* minimum-stay rules. Storing one row per `(room_type_id, stay_date)` makes availability checks, partial-week surge pricing, and occupancy reporting simple `O(nights)` primary-key lookups.

5. **What if a hotel actually gets overbooked beyond physical rooms because fewer guests cancelled than expected?**  
   This is called "walking a guest." Operations workflows flag properties where `reserved_rooms > total_rooms` 48 hours before check-in so staff can proactively upgrade guests or relocate them to a partner hotel.

---

## 30-second chapter cheat sheet

- **Read vs. Write split:** 23K QPS search hits **Elasticsearch** (`geo_point` + `sold_out_dates`); 230 QPS bookings hit **sharded PostgreSQL**.
- **Zero double-booking:** Model stays as half-open `[check_in, check_out)`; lock per-night `room_inventory` rows in ascending date order with `CHECK (reserved_rooms <= total_rooms + overbook_limit)` (or GiST `DATERANGE` exclusion for 1-unit rentals).
- **Never lock across payments:** Reserve in `PENDING_PAYMENT`, call payment outside the DB lock, and expire unpaid holds after 10 minutes.
- **Pricing & cancels:** Compute dynamic nightly rates, snapshot locked nightly prices at booking, and use `overbook_limit > 0` only for hotels (never unique rentals).

**Next chapter — Practice 32 — Design a Podcast & Music Streaming Service (Spotify).**

---

## Technical References

- [PostgreSQL Documentation: Exclusion Constraints & `daterange` Types](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION)
- [Airbnb Engineering: Avoiding Double Payments & Consistency in Distributed Systems](https://medium.com/airbnb-engineering)
- [Elasticsearch Geo-Bounding Box & Date Range Queries](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-geo-bounding-box-query.html)
- [Martin Kleppmann: Designing Data-Intensive Applications — Transactions & Isolation](https://dataintensive.net/)
- [PostgreSQL Row-Level Locking (`SELECT ... FOR UPDATE`)](https://www.postgresql.org/docs/current/explicit-locking.html)
