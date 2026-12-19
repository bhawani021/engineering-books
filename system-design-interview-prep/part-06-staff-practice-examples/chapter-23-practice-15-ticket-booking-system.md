# Chapter 23 — Practice 15 — Design a Ticket Booking System (Ticketmaster / BookMyShow)

*System Design Interview Preparation: From Zero to Offer · Part 6 — Staff-Level Practice Examples (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 23 of 60 · Practice 15 of 50 (Level 4 — Staff) · Previously: Distributed Job Scheduler · Now: Ticket Booking System · Next: Payment System & Double-Entry Ledger  
> **One-sentence big idea:** Guarantee zero double-booked seats during 1-million-user concert drops by absorbing traffic spikes in an edge Virtual Waiting Room, serving browse views from caches, and protecting every seat reservation with strict ACID holds and 10-minute auto-expiry.

---

## Step 1 (R): Clarifying Requirements

Ticket booking looks simple until two fans click **Seat A12** in the same millisecond—or one million fans hit refresh at 10:00 AM for a Taylor Swift drop. In a Staff interview, draw a hard line between browsing and booking right away.

**Functional requirements:**
- **Browse events and seat maps:** Users search events, view venue layouts, and see which seats are currently open.
- **Hold seats temporarily:** Selecting seats locks them exclusively for **10 minutes** while the user enters payment details.
- **Complete booking:** Once payment succeeds, held seats turn into confirmed tickets.
- **Auto-release expired holds:** If the user abandons checkout or payment fails, seats become available again automatically.
- **Survive flash drops:** Handle massive on-sale spikes fairly using a **Virtual Waiting Room** instead of crashing the database.

**Non-functional requirements:**
- **Zero overselling (strong consistency):** Two users must *never* get confirmed tickets for the same seat.
- **Read/write split:** Browsing can tolerate 2–5 seconds of staleness, but booking needs strict ACID consistency.
- **High availability for browsing:** Users should always be able to view event pages even during peak drops.
- **Fairness and bot protection:** First-in-line users get fair access to the seat map without bots hammering the database.

**Out of scope:** Building the payment gateway itself (covered next in Chapter 24), ticket resale marketplaces, and dynamic airline-style pricing algorithms.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a national ticketing platform like Ticketmaster or BookMyShow handling **10 million daily active users** and mega concert drops.

- **Normal traffic (99% of the time):** ~50M event views/day ≈ **600 reads/sec**, and ~500K bookings/day ≈ **6 writes/sec**. Easily handled by a small database!
- **Mega flash-drop spike (the 1% that kills you):** **1,000,000 users** wait for a 50,000-seat stadium drop at 10:00 AM sharp.
  - Without a waiting room: 1M users refreshing every 2 seconds = **500,000 requests/sec** slamming the exact same 50,000 database rows. Instant meltdown.
  - With a Virtual Waiting Room: Admitting **2,000 users/sec** caps active checkout load at ~2,000–5,000 writes/sec while selling out all 50,000 seats in ~25 seconds.
- **Seat data size:** 100,000 active shows × 5,000 average seats = **500 million seat rows**. At ~200 bytes/row, that is only **100 GB**—small enough to shard cleanly by `event_id` in PostgreSQL!
- **Seat map cache:** A 50,000-seat status bitmap takes only **~12.5 KB** (2 bits per seat: available, held, booked). Redis and CDNs can serve millions of seat-map views per second easily.

The math reveals a Staff-level insight: **storage is tiny, normal traffic is tiny, and the entire problem is extreme hot-key contention on a single `event_id`.**

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `GET /v1/events/{event_id}/seats` — Returns cached seat map (`seat_id`, `section`, `price`, `status`). Slightly stale is fine.
- `POST /v1/bookings/hold` — Body: `{ "event_id": "e1", "seat_ids": ["A12", "A13"], "user_id": "u9", "queue_token": "qt_abc" }`  
  Header: `Idempotency-Key: <uuid>` → Returns `201 Created` with `booking_id` and `expires_at` (now + 10 min), or `409 Conflict` if any seat is taken.
- `POST /v1/bookings/{booking_id}/confirm` — Body: `{ "payment_intent_id": "pi_789" }` → Marks seats `BOOKED` if hold is still valid.

### Detailed Database & Storage Schema Design

Ticket booking is a textbook **CP vs. AP split**: browsing uses ultra-compact Redis/CDN caches, while every seat reservation commits inside an ACID PostgreSQL shard partitioned by `event_id`.

- **Relational Booking DB (PostgreSQL, Sharded by `event_id`):** Stores `events`, `event_seats` (with `status`, `booking_id`, `hold_expires_at`, `version`), `bookings` (with `idempotency_key UNIQUE`), `booking_items`, and an `outbox_events` table for reliable CDC cache updates.
- **Seat Map Cache & Fast-Fail Hold Filter (Redis):** Stores compact seat-status bitmaps (`event:seatmap:{event_id}`) for sub-20 ms browse views and optional short-lived hold keys (`hold:{event_id}:{seat_id}`) to deflect duplicate clicks before SQL.
- **Virtual Waiting Room State (Edge KV / Redis Streams):** Buffers 1M waiting fans outside the booking cluster and validates short-lived signed `queue_token` JWTs at the API Gateway.

Why SQL instead of NoSQL? Because **multi-seat holds must be all-or-nothing**. If a user picks 4 adjacent seats and 1 is taken, an ACID transaction rolls back all 4 cleanly.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    VENUES ||--o{ EVENTS : "hosts"
    EVENTS ||--o{ EVENT_SEATS : "contains"
    EVENTS ||--o{ BOOKINGS : "receives"
    BOOKINGS ||--o{ EVENT_SEATS : "holds_or_books"
    BOOKINGS ||--o{ OUTBOX_EVENTS : "emits"

    VENUES {
        bigint venue_id PK
        varchar name
        varchar city
        int total_capacity
    }

    EVENTS {
        bigint event_id PK
        bigint venue_id FK
        varchar title
        timestamp starts_at
        timestamp on_sale_at
        varchar status
    }

    EVENT_SEATS {
        bigint event_id PK
        varchar seat_id PK
        varchar section
        int price_cents
        varchar status
        uuid booking_id FK
        timestamp hold_expires_at
        int version
    }

    BOOKINGS {
        uuid booking_id PK
        bigint event_id FK
        bigint user_id
        uuid idempotency_key UK
        varchar status
        int total_cents
        varchar payment_intent_id
        timestamp expires_at
        timestamp created_at
    }

    OUTBOX_EVENTS {
        bigint outbox_id PK
        bigint event_id
        uuid booking_id FK
        varchar event_type
        jsonb payload
        boolean published
        timestamp created_at
    }
```

#### SQL DDL (PostgreSQL, Sharded by `event_id`)

```sql
CREATE TABLE events (
    event_id            BIGINT PRIMARY KEY,
    venue_id            BIGINT NOT NULL,
    title               VARCHAR(200) NOT NULL,
    starts_at           TIMESTAMPTZ NOT NULL,
    on_sale_at          TIMESTAMPTZ NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'DRAFT'
                        CHECK (status IN ('DRAFT', 'ON_SALE', 'SOLD_OUT', 'CANCELLED'))
);

CREATE TABLE bookings (
    booking_id          UUID PRIMARY KEY,
    event_id            BIGINT NOT NULL REFERENCES events(event_id),
    user_id             BIGINT NOT NULL,
    idempotency_key     UUID NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'PENDING'
                        CHECK (status IN ('PENDING', 'CONFIRMED', 'EXPIRED', 'CANCELLED', 'REFUND_REQUIRED')),
    total_cents         INT NOT NULL CHECK (total_cents >= 0),
    payment_intent_id   VARCHAR(128),
    expires_at          TIMESTAMPTZ NOT NULL,          -- UI shows 9 min; DB grants 10 min grace
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (event_id, user_id, idempotency_key)
);

CREATE INDEX idx_bookings_user_created
    ON bookings (user_id, created_at DESC);

CREATE TABLE event_seats (
    event_id            BIGINT NOT NULL REFERENCES events(event_id),
    seat_id             VARCHAR(16) NOT NULL,        -- e.g. 'SEC101-A12'
    section             VARCHAR(32) NOT NULL,
    price_cents         INT NOT NULL CHECK (price_cents >= 0),
    status              VARCHAR(16) NOT NULL DEFAULT 'AVAILABLE'
                        CHECK (status IN ('AVAILABLE', 'HELD', 'BOOKED')),
    booking_id          UUID REFERENCES bookings(booking_id),
    hold_expires_at     TIMESTAMPTZ,
    version             INT NOT NULL DEFAULT 1,
    PRIMARY KEY (event_id, seat_id),
    CHECK (
        (status = 'AVAILABLE' AND booking_id IS NULL AND hold_expires_at IS NULL)
        OR (status = 'HELD' AND booking_id IS NOT NULL AND hold_expires_at IS NOT NULL)
        OR (status = 'BOOKED' AND booking_id IS NOT NULL)
    )
);

-- Background sweeper finds expired holds rapidly without scanning BOOKED or AVAILABLE rows
CREATE INDEX idx_event_seats_expired_holds
    ON event_seats (event_id, hold_expires_at)
    WHERE status = 'HELD';

-- Confirm/cancel path looks up all seats belonging to a booking in one index scan
CREATE INDEX idx_event_seats_booking
    ON event_seats (event_id, booking_id)
    WHERE booking_id IS NOT NULL;

CREATE TABLE outbox_events (
    outbox_id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_id            BIGINT NOT NULL,
    booking_id          UUID NOT NULL REFERENCES bookings(booking_id),
    event_type          VARCHAR(32) NOT NULL,        -- 'SEATS_HELD', 'BOOKING_CONFIRMED', 'HOLD_EXPIRED'
    payload             JSONB NOT NULL,
    published           BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_outbox_unpublished
    ON outbox_events (outbox_id)
    WHERE published = FALSE;
```

#### Atomic Multi-Seat Hold Query & Redis / Edge Key Schemas

```sql
-- Inside a single ACID transaction with seat_ids sorted lexicographically to prevent deadlocks:
SELECT seat_id, status, hold_expires_at, version
FROM event_seats
WHERE event_id = $1 AND seat_id = ANY($2::varchar[])
ORDER BY seat_id ASC
FOR UPDATE NOWAIT;
```

| Store | Key / Path Schema | Value / Layout | TTL & Contention Rationale |
| :--- | :--- | :--- | :--- |
| **Redis Seat Map Cache** | `seatmap:{event_id}` (Hash or 2-bit Bitfield) | `seat_id -> 0(AVAIL) / 1(HELD) / 2(BOOKED)` | ~12.5 KB per 50K-seat stadium; updated asynchronously via `outbox_events` CDC (~1s lag); **TTL 60s** safety refresh. |
| **Redis Fast-Fail Hold** | `hold:{event_id}:{seat_id}` | `booking_id` via `SET ... NX EX 600` | Optional sub-millisecond shield deflecting duplicate hot-seat clicks; PostgreSQL remains the sole source of truth. |
| **Edge Waiting Room Queue** | `queue:{event_id}` (Redis Stream / Edge KV FIFO) | `{user_id, device_fp, joined_at}` | Holds 1M+ waiting users at edge; Admission Pacer drips 2,000 users/sec into Booking API. |
| **Signed Admission JWT** | Header `X-Queue-Token` | HMAC/Ed25519 signed `{sub, event_id, exp}` | **15-min TTL**; verified statelessly at API Gateway—zero DB hit for unauthorized bots. |

**Sharding & locking rationale:** Co-locating `events`, `bookings`, `event_seats`, and `outbox_events` on the same PostgreSQL shard keyed by `event_id` keeps multi-seat holds, confirmations, and outbox writes inside a single-node ACID transaction. Sorting `seat_id` before `FOR UPDATE NOWAIT` eliminates circular deadlocks and fails fast under extreme front-row contention instead of exhausting DB connection pools.

### UML Design

#### Core Domain & Service Class Diagram

```mermaid
classDiagram
    class VirtualWaitingRoom {
        +int admitRatePerSec
        +joinLobby(eventId, userId) int
        +shufflePreDropLobby(eventId) void
        +admitNextBatch(eventId) QueueToken[]
        +verifyQueueToken(token) bool
    }

    class EventReadService {
        +getSeatMap(eventId) SeatMapBitmap
        +getEventDetails(eventId) Event
    }

    class BookingService {
        +holdSeats(eventId, userId, seatIds, idemKey) Booking
        +confirmBooking(bookingId, paymentIntentId) Booking
        +releaseExpiredHolds(eventId) int
    }

    class EventSeat {
        +int eventId
        +string seatId
        +string status
        +string bookingId
        +datetime holdExpiresAt
        +int version
        +isClaimable(now) bool
    }

    class Booking {
        +string bookingId
        +int eventId
        +int userId
        +string status
        +int totalCents
        +datetime expiresAt
        +isHoldValid(now) bool
    }

    class PaymentGatewayClient {
        +charge(paymentIntentId, amountCents, idemKey) PaymentResult
        +refund(paymentIntentId, reason) RefundResult
    }

    class OutboxRelayCDC {
        +publishPendingEvents() int
        +refreshSeatMapCache(eventId, changes) void
    }

    VirtualWaitingRoom ..> BookingService : gates with signed JWT
    EventReadService ..> OutboxRelayCDC : reads updated bitmap
    BookingService --> Booking : creates & confirms
    BookingService --> EventSeat : locks sorted rows FOR UPDATE
    BookingService --> PaymentGatewayClient : charges or auto-refunds
    Booking "1" o-- "1..*" EventSeat : reserves
    BookingService ..> OutboxRelayCDC : commits outbox in same TX
```

#### Critical Lifecycle: Seat Hold Lock & Checkout State Machine

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE : Event published
    AVAILABLE --> HELD : Hold TX (FOR UPDATE NOWAIT, 10m TTL)
    HELD --> HELD : Lazy reclaim by new buyer when hold expired
    HELD --> AVAILABLE : Background sweeper releases expired hold
    HELD --> AVAILABLE : Buyer cancels checkout explicitly
    HELD --> BOOKED : Payment OK and hold still valid (Atomic Commit)
    HELD --> REFUND_TRIGGERED : Payment succeeds AFTER hold expired
    REFUND_TRIGGERED --> AVAILABLE : Auto-refund emitted (zero oversell)
    BOOKED --> [*] : Ticket issued (Terminal)
```

### High-Level Architecture

```mermaid
flowchart LR
    Fans["1M Fans (Web / App)"] --> Edge["CDN + Virtual Waiting Room"]
    Edge -->|Browse Traffic| ReadAPI["Event Read Service"]
    ReadAPI --> Cache[("Redis Seat Map Cache")]
    Edge -->|Admitted w/ Queue Token| BookAPI["Booking Service"]
    BookAPI <--> Holds["Redis Hold Leases (Optional Fast Fail)"]
    BookAPI --> DB[("PostgreSQL (Sharded by event_id)")]
    BookAPI --> Pay["Payment Service"]
    DB --> CDC["Change Stream (CDC / Outbox)"]
    CDC --> Cache
```

**End-to-end flow:** Browsing hits `CDN` and `Event Read Service` backed by `Redis Seat Map Cache` (eventual consistency, sub-20 ms). When a high-demand drop starts, `Virtual Waiting Room` queues users at the edge and issues short-lived signed `queue_token`s at a controlled rate. Only admitted users can call `Booking Service`, which runs an ACID transaction on `PostgreSQL` to hold seats for 10 minutes, processes payment, and updates the seat map cache via change events.

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Separating Browse from Book

If 500,000 browsers query the primary booking database for seat availability, their read locks slow down paying buyers. Instead, decouple them completely:
- **Browse path (AP — fast & eventual):** Read seat maps from CDN / Redis, updated every 1–2 seconds via CDC or a lightweight read replica. Showing a seat as open for 1 extra second is harmless; the booking step is the final source of truth.
- **Book path (CP — strict ACID):** Always hits the primary PostgreSQL shard for that `event_id`. Every seat transition is atomic and strongly consistent.

### 2. Zero Overselling: Comparing Three Locking Strategies

How do we stop User A and User B from both grabbing Seat `A12` at the exact same millisecond? Interviewers love when you compare all three approaches clearly:

| Strategy | How It Works | Pros | Cons / When to Use |
| :--- | :--- | :--- | :--- |
| **Pessimistic Row Lock (`SELECT ... FOR UPDATE`)** | Locks the exact `event_seats` rows inside a DB transaction until `COMMIT`. Use `NOWAIT` or `SKIP LOCKED` to avoid thread pileups. | Guaranteed zero overselling; simple mental model; prevents wasted retries under high contention. | Holds DB connections while locked; must sort `seat_ids` alphabetically to prevent deadlocks! |
| **Optimistic Locking (`UPDATE ... WHERE version = v`)** | Reads seat + `version`, then runs conditional `UPDATE ... SET version = v + 1 WHERE version = v AND status = 'AVAILABLE'`. | No long-held DB locks; great throughput when contention is low to medium. | Under extreme hot-seat contention (500 users clicking the same front-row seat), 499 fail and retry. |
| **Redis Distributed Lease (`SET NX EX 600`)** | Acquires atomic Redis key `seat:{event}:{id}` with 10-min TTL before touching SQL. | Blazing fast (<1 ms); shields SQL from obvious duplicate clicks. | Redis failover can lose an un-replicated lock! Use Redis as a **fast front-door filter**, never the sole source of truth without SQL constraints. |

**Staff recommendation:** Use **PostgreSQL `SELECT ... FOR UPDATE NOWAIT` (with sorted `seat_ids`)** or a conditional `UPDATE` as the **source of truth**, optionally fronted by a Redis hold cache to reject already-held seats before they even hit PostgreSQL.

### 3. 10-Minute Seat Holds & Auto-Expiry

Never rely *only* on a background cron job to free expired seats—cron jobs lag and leave seats stuck. Combine **lazy expiry on write** with a **background sweeper**:
1. **Source-of-truth check:** A seat is actually available if `status = 'AVAILABLE'` **OR** `(status = 'HELD' AND hold_expires_at < NOW())`.
2. **Confirmation guard:** When payment finishes, run `UPDATE bookings SET status = 'CONFIRMED' WHERE booking_id = ? AND status = 'PENDING' AND expires_at > NOW()`. If the hold already expired and someone else took the seat, automatically trigger a refund!
3. **Background sweeper:** Runs every 15–30 seconds to flip expired `HELD` seats back to `AVAILABLE` and push updates to the Redis seat map cache.

### 4. Virtual Waiting Room (Surviving 1M-User Flash Drops)

When a superstar tour opens at 10:00 AM, even a great database will drown if 1M users hit `POST /hold` at once. Put a **Virtual Waiting Room** at the CDN/Edge layer (like Cloudflare Waiting Room or Queue-it):

```mermaid
flowchart LR
    U["1M Waiting Fans"] --> Edge["Edge Waiting Room"]
    Edge --> Q["FIFO Queue (Redis Streams / Edge KV)"]
    Pacer["Admission Pacer (2,000 users/sec)"] --> Q
    Q -->|Turn Reached| Token["Issue Signed JWT (15-min TTL)"]
    Token --> Book["Booking Service (Verifies JWT)"]
    Book --> DB[("PostgreSQL Primary")]
```

1. **Pre-drop lobby:** Anyone arriving early gets a randomized spot at 10:00 AM (kills refresh-bot advantage). Late arrivals join FIFO.
2. **Controlled drip:** An Admission Pacer monitors Booking DB CPU and seat inventory, releasing e.g. 2,000 users/sec.
3. **Signed edge token:** Admitted users receive a short-lived cryptographic JWT (`queue_token`) checked at the API Gateway. Direct API requests without a valid token get `403` before touching the database.

---

## Easy way to remember this

Think of an **exclusive nightclub with a velvet rope and stamped wristbands**. The **velvet rope outside** is the **Virtual Waiting Room**—a million fans wait calmly on the sidewalk instead of crushing the bar. Once the bouncer lets you in with a **wristband** (`queue_token`), the **bartender** (`PostgreSQL` row lock) puts a **10-minute coaster** over your exact seats so nobody else can sit there while you pay. If you walk away for 10 minutes, the coaster comes off automatically.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Zero-Oversell Seat Hold Engine (Atomic Lock + Lazy 10-Minute Expiry)

```python
from concurrent.futures import ThreadPoolExecutor
import threading


class SeatBookingStore:
    def __init__(self, seat_ids):
        self._lock = threading.Lock()  # simulates DB row-level ACID lock
        self.seats = {
            sid: {"status": "AVAILABLE", "booking_id": None, "expires_at": 0.0, "version": 1}
            for sid in seat_ids
        }
        self.bookings = {}
        self._seq = 0

    def hold_seats(self, user_id, seat_ids, now, ttl=600.0):
        # Always lock in sorted order to mirror deadlock-free SQL FOR UPDATE
        ordered = sorted(set(seat_ids))
        with self._lock:
            for sid in ordered:
                seat = self.seats[sid]
                is_free = seat["status"] == "AVAILABLE" or (
                    seat["status"] == "HELD" and seat["expires_at"] <= now
                )
                if not is_free:
                    return None  # All-or-nothing rollback: conflict!

            self._seq += 1
            booking_id = f"bk_{self._seq}"
            expires_at = now + ttl
            for sid in ordered:
                seat = self.seats[sid]
                seat["status"] = "HELD"
                seat["booking_id"] = booking_id
                seat["expires_at"] = expires_at
                seat["version"] += 1
            self.bookings[booking_id] = {
                "user_id": user_id, "seats": ordered, "status": "PENDING", "expires_at": expires_at
            }
            return booking_id

    def confirm_booking(self, booking_id, now):
        with self._lock:
            bk = self.bookings.get(booking_id)
            if not bk or bk["status"] != "PENDING" or bk["expires_at"] <= now:
                return False  # Hold expired -> caller must trigger refund!
            for sid in bk["seats"]:
                if self.seats[sid]["booking_id"] != booking_id:
                    return False
            for sid in bk["seats"]:
                self.seats[sid]["status"] = "BOOKED"
            bk["status"] = "CONFIRMED"
            return True


store = SeatBookingStore(["A1", "A2", "A3"])

# 50 concurrent fans try to grab ["A1", "A2"] at t=0 -> strictly ONE wins!
with ThreadPoolExecutor(max_workers=20) as pool:
    results = list(pool.map(lambda i: store.hold_seats(f"fan_{i}", ["A2", "A1"], now=0.0), range(50)))

winners = [r for r in results if r is not None]
assert len(winners) == 1
first_booking = winners[0]

# Fan abandons checkout; at t=601s (past 10-min TTL), another fan reclaims A1+A2!
assert store.confirm_booking(first_booking, now=601.0) is False  # expired!
second_booking = store.hold_seats("fan_late", ["A1", "A2"], now=601.0)
assert second_booking is not None
assert store.confirm_booking(second_booking, now=610.0) is True
assert store.seats["A1"]["status"] == "BOOKED"
print("Lab A PASS: Zero overselling across 50 concurrent users + 10-min lazy hold expiry verified")
```

### Lab B: Virtual Waiting Room (Edge FIFO Admission Queue + Signed Token Check)

```python
from collections import deque
import hashlib
import hmac


class VirtualWaitingRoom:
    def __init__(self, secret_key, max_admit_per_tick=2, token_ttl=900.0):
        self.secret = secret_key.encode()
        self.max_admit = max_admit_per_tick
        self.token_ttl = token_ttl
        self.queue = deque()
        self.in_queue = set()
        self.admitted_tokens = {}

    def join_line(self, user_id):
        if user_id not in self.in_queue and user_id not in self.admitted_tokens:
            self.queue.append(user_id)
            self.in_queue.add(user_id)
        return len(self.queue)

    def _sign_token(self, user_id, expires_at):
        payload = f"{user_id}:{int(expires_at)}"
        sig = hmac.new(self.secret, payload.encode(), hashlib.sha256).hexdigest()[:16]
        return f"{payload}:{sig}"

    def admit_next_batch(self, now):
        newly_admitted = []
        for _ in range(min(self.max_admit, len(self.queue))):
            uid = self.queue.popleft()
            self.in_queue.remove(uid)
            token = self._sign_token(uid, now + self.token_ttl)
            self.admitted_tokens[uid] = token
            newly_admitted.append((uid, token))
        return newly_admitted

    def verify_token(self, token, now):
        try:
            uid, exp_str, sig = token.split(":")
            exp = float(exp_str)
        except ValueError:
            return False
        expected = self._sign_token(uid, exp).split(":")[2]
        return hmac.compare_digest(sig, expected) and exp > now


wr = VirtualWaitingRoom(secret_key="drop-secret-2026", max_admit_per_tick=2)
for i in range(5):
    wr.join_line(f"fan_{i}")

batch1 = wr.admit_next_batch(now=1000.0)
assert [u for u, _ in batch1] == ["fan_0", "fan_1"]
assert len(wr.queue) == 3  # 3 fans still safely buffered at the edge

valid_token = batch1[0][1]
assert wr.verify_token(valid_token, now=1200.0) is True
assert wr.verify_token(valid_token, now=2000.0) is False   # expired token rejected
assert wr.verify_token("fan_0:999999:forged", now=1200.0) is False  # forged rejected
print("Lab B PASS: Edge Virtual Waiting Room drip admission & HMAC token validation verified")
```

### 3 quick variations to try

1. **Idempotency key support:** Add an `idempotency_keys` dictionary to `SeatBookingStore.hold_seats()` so network retries with the same key return the exact same `booking_id` instead of failing with conflict.
2. **Pre-drop lottery shuffle:** Add a `start_drop()` method to `VirtualWaitingRoom` that shuffles early lobby arrivals with `random.shuffle` so bots arriving at 9:59:59 don't beat humans.
3. **Seat map bitmap cache:** Build a compact `get_seat_map()` view that refreshes only when a seat changes state, and measure how many reads/sec it serves without touching the booking lock.

---

## 5 Tough Staff-Level Interviewer Follow-Up Q&As

1. **What if User A's payment succeeds at minute 10:01, one second *after* their hold expired and User B grabbed the seat?**  
   Never force-confirm the seat—that causes double booking! Because `confirm_booking()` atomically checks `expires_at > NOW()` and `booking_id`, it rejects the late confirmation cleanly and emits an automated **Refund + Apology** event to the Payment Service. Also give payments a quiet 30–60 second internal grace buffer beyond the UI countdown timer (UI shows 9 min, DB holds 10 min) so legitimate slow cards almost never hit this edge case.

2. **How do you prevent deadlocks when two users select overlapping seats in opposite orders (User A picks `[A1, A2]`, User B picks `[A2, A1]`)?**  
   Always sort `seat_ids` in ascending lexicographical order before running `SELECT ... FOR UPDATE`. When every transaction acquires row locks in the exact same order, circular waits become mathematically impossible.

3. **If one mega-concert has 100,000 seats on a single `event_id` shard, can PostgreSQL handle the writes?**  
   Yes! With the Virtual Waiting Room capping admission to ~2,000–5,000 users/sec, each `hold` updates only 2–4 rows inside a single PostgreSQL shard (modern PostgreSQL handles 10,000+ short indexed row updates/sec easily). For extreme multi-million-seat festivals (like Olympics), you can further shard by `(event_id, section_id)`.

4. **How do you stop scalper bots from opening 50,000 browser tabs to flood the Virtual Waiting Room?**  
   Require authenticated accounts with verified phone numbers before issuing a queue position, limit 1 queue token per account + device fingerprint, run edge bot-detection/rate-limiting before entering the queue, and randomize the pre-drop waiting lobby so millisecond-fast scripts gain zero advantage.

5. **What if the Redis Seat Map Cache goes down completely during an on-sale drop?**  
   The booking path stays 100% safe because PostgreSQL is the source of truth. For browsing, fall back to short-TTL CDN caching (2–3 seconds) backed by read replicas of PostgreSQL, and temporarily slow the Waiting Room admission rate until Redis recovers.

---

## 30-second chapter cheat sheet

- **Core split:** **Browse** = fast, cached, eventual consistency (CDN + Redis); **Book** = strict ACID consistency (PostgreSQL sharded by `event_id`).
- **Zero overselling:** Use **pessimistic row locks (`SELECT FOR UPDATE NOWAIT` on sorted `seat_ids`)** or versioned conditional `UPDATE`s in SQL; treat Redis locks only as a fast front-door filter.
- **10-minute seat holds:** Combine **lazy expiry checks on write** (`hold_expires_at <= NOW()`) with a **background sweeper** and a 1-minute hidden payment grace buffer.
- **Surviving 1M-user flash drops:** Absorb spikes at the edge with a **Virtual Waiting Room** that drips users in at a steady rate using signed short-lived JWTs.
- **Late payments:** Always guard confirmation with `expires_at > NOW()`; if expired, reject and auto-refund instead of overselling.

**Next chapter — Practice 16 — Design a Payment System & Double-Entry Ledger (Stripe / UPI).**

---

## Technical References

- [PostgreSQL Documentation: Explicit Locking (`SELECT ... FOR UPDATE` & `NOWAIT`)](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Martin Kleppmann: How to Do Distributed Locking (Why Redis Locks Need Fencing / DB Guards)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Cloudflare Blog: How Cloudflare Waiting Room Handles High-Demand Drops at the Edge](https://blog.cloudflare.com/cloudflare-waiting-room/)
- [Stripe Engineering: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [Hello Interview: Design Ticketmaster (High-Contention Booking Breakdown)](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster)
