# Chapter 42 — Practice 34 — Design a Digital Wallet & Peer-to-Peer Transfer Service (Venmo / PayPal)

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 42 of 60 · Practice 34 of 50 (Level 2 — Intermediate) · Previously: Commenting & Nested Discussion Thread System · Now: Digital Wallet & Peer-to-Peer Transfer Service · Next: Job Board & Candidate Matching Platform  
> **One-sentence big idea:** Protect every penny with **integer cents**, **deterministic lock ordering** (`min(a,b)` → `max(a,b)`), an immutable **Double-Entry Ledger**, **idempotency keys**, and a **Saga + Outbox** for cross-shard transfers.

---

## Step 1 (R): Clarifying Requirements

In fintech interviews, correctness beats raw throughput every single time. Lock down money rules in the first three minutes.

**Functional requirements:**
- **P2P transfer (`A → B`):** A user sends money from their wallet to another user's wallet instantly.
- **View balance & history:** Users see their exact current balance and a paginated list of past transfers.
- **Daily spend / velocity limits:** Block transfers if a user exceeds their daily cap (e.g., \$2,500/day).
- **Safe client retries:** Retrying a timed-out transfer request must **never** charge the sender twice.
- **Top-up & withdraw (boundary):** Users can fund or cash out via an external bank/PSP rail (treated as an external ledger account).

**Non-functional requirements:**
- **Strong ACID consistency:** Zero lost money, zero double-spending, and zero negative balances.
- **Low latency:** `< 300 ms` p99 for P2P transfers; `< 80 ms` p99 for balance reads.
- **Full auditability:** Every balance must be mathematically provable by summing immutable ledger rows.
- **High availability:** `99.99%` uptime with zero data loss (`RPO = 0`).

**Out of scope:** Multi-currency FX conversion, crypto custody, social feed comments, and tax reporting.

---

## Step 2 (E): Back-of-the-Envelope Math

Use clean round numbers to prove whether a single database works or when sharding kicks in:

- **Users:** 50 million active wallets.
- **Transfers:** 100 million P2P transfers/day ≈ **1,150 TPS** (peak holiday/payday 4× ≈ **5,000 TPS**).
- **Balance & history reads:** 800 million/day ≈ **9,300 QPS** (peak ≈ **30,000 QPS**).
- **Ledger storage:** Every transfer creates **2 immutable ledger rows** (1 debit + 1 credit). 200M rows/day × ~200 B = **40 GB/day** (~14.6 TB/year).
- **Velocity & idempotency cache:** 50M daily counters + recent 24h idempotency keys ≈ **25 GB RAM** in Redis.

**Math takeaway:** 5,000 ACID write TPS with 15 TB/year of ledger growth outgrows one single Postgres primary over time, so we shard wallets by `wallet_id` and need both **deadlock-free same-shard locking** and **Saga-based cross-shard transfers**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST APIs

| Method & Endpoint | Headers / Body | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/transfers` | `Idempotency-Key: uuid`, `{ from_wallet, to_wallet, amount_cents, currency }` | `200 { transfer_id, status }` | Execute atomic P2P transfer (idempotent) |
| `GET /v1/wallets/{wallet_id}/balance` | Auth header | `200 { available_cents, held_cents, currency }` | Fetch strongly consistent wallet balance |
| `GET /v1/wallets/{wallet_id}/ledger` | `?cursor={entry_id}&limit=20` | `200 { entries[], next_cursor }` | Paginated immutable transaction statement |
| `POST /v1/wallets/{wallet_id}/topup` | `Idempotency-Key: uuid`, `{ amount_cents, bank_token }` | `202 { transfer_id, status: "PENDING" }` | Move funds from external rail into wallet |

### High-Level Architecture

```mermaid
flowchart LR
    C["Client App"] --> GW["API Gateway"]
    GW --> TS["Transfer Service"]
    TS --> VL["Velocity & Risk Service"]
    VL --> RD[("Redis Velocity + Idempotency")]
    TS --> S1[("Wallet Shard 1 (PG)")]
    TS --> S2[("Wallet Shard 2 (PG)")]
    S1 --> OB["Outbox Relay (CDC)"]
    OB --> K["Kafka (transfer.saga)"]
    K --> SO["Saga Worker"]
    SO --> S2
    SO --> S1
```

**Same-shard fast path:** `Transfer Service` validates the `Idempotency-Key` and daily spend cap. If both wallets live on the same shard, it executes **one local ACID transaction** locking `min(a,b)` then `max(a,b)`, updating both balances, and writing 2 double-entry ledger rows. **Cross-shard path:** `Transfer Service` debits Shard A and writes an `Outbox` event in one atomic TX; `Outbox Relay` publishes to Kafka, and `Saga Worker` idempotently credits Shard B (or issues a compensating credit to Shard A if Shard B rejects the credit).

### UML Design

#### Digital Wallet Domain & Service Class Diagram

```mermaid
classDiagram
    class TransferService {
        -ShardRouter router
        -VelocityLimiter velocity
        -IdempotencyStore idemStore
        +transfer(idemKey, fromId, toId, cents) TransferResult
        -executeSameShard(shard, req) TransferResult
        -startCrossShardSaga(req) TransferResult
    }
    class VelocityLimiter {
        -RedisClient redis
        -long dailyCapCents
        +checkAndReserve(userId, cents) bool
        +release(userId, cents) void
    }
    class SagaWorker {
        -ShardRouter router
        +onDebitReserved(event) void
        +compensateDebit(transferId, fromId, cents) void
    }
    class Wallet {
        +long walletId
        +long availableCents
        +long heldCents
        +string currency
        +string status
    }
    class LedgerEntry {
        +long entryId
        +long transferId
        +long walletId
        +string direction
        +long amountCents
        +timestamp createdAt
    }
    TransferService --> VelocityLimiter : enforces daily cap
    TransferService --> Wallet : debits / credits
    TransferService --> LedgerEntry : appends 2 rows
    SagaWorker --> Wallet : credits or compensates
```

#### Critical Path Sequence Diagram (Cross-Shard Transfer via Saga + Outbox)

```mermaid
sequenceDiagram
    participant C as Client
    participant TS as TransferService
    participant SA as Shard A (Sender)
    participant K as Kafka (Outbox Relay)
    participant SW as SagaWorker
    participant SB as Shard B (Receiver)

    C->>TS: POST /v1/transfers (Idempotency-Key: k1, A -> B, $50)
    TS->>SA: BEGIN TX: INSERT idempotency(k1) + Debit A ($50) + INSERT ledger(DEBIT) + INSERT outbox(CREDIT_B)
    SA-->>TS: COMMIT OK
    TS-->>C: 202 Accepted { transfer_id: t9, status: "PROCESSING" }

    SA--)K: Outbox Relay publishes CREDIT_B(t9, B, $50)
    K->>SW: Consume CREDIT_B(t9)
    SW->>SB: BEGIN TX: INSERT ledger(CREDIT, UNIQUE transfer_id=t9) + Credit B ($50)
    alt Receiver Active (99.9%)
        SB-->>SW: COMMIT OK
        SW->>SA: Mark transfer t9 = COMPLETED
    else Receiver Frozen / Closed
        SB-->>SW: REJECTED (WALLET_FROZEN)
        SW->>SA: Compensating TX: Credit A ($50) + INSERT ledger(REFUND) + Mark t9 = FAILED
    end
```

### Detailed Database & Storage Schema Design

Always store money as **64-bit integer minor units (`BIGINT`, e.g., cents)**—never `FLOAT` or `DOUBLE`, where `0.1 + 0.2 != 0.3`.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    WALLETS ||--o{ LEDGER_ENTRIES : "records"
    TRANSFERS ||--|{ LEDGER_ENTRIES : "produces (DEBIT + CREDIT)"
    TRANSFERS ||--o{ OUTBOX_EVENTS : "emits"
    WALLETS ||--o{ TRANSFERS : "sends / receives"

    WALLETS {
        bigint wallet_id PK
        bigint user_id
        char currency
        bigint available_cents
        bigint held_cents
        varchar status
        timestamp updated_at
    }
    TRANSFERS {
        bigint transfer_id PK
        varchar idempotency_key UK
        bigint from_wallet_id FK
        bigint to_wallet_id FK
        bigint amount_cents
        varchar status
        timestamp created_at
    }
    LEDGER_ENTRIES {
        bigint entry_id PK
        bigint transfer_id FK
        bigint wallet_id FK
        varchar direction
        bigint amount_cents
        bigint balance_after_cents
        timestamp created_at
    }
    OUTBOX_EVENTS {
        bigint event_id PK
        bigint transfer_id FK
        varchar event_type
        jsonb payload
        boolean published
        timestamp created_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `wallet_id`)

```sql
CREATE TABLE wallets (
    wallet_id       BIGINT      PRIMARY KEY,
    user_id         BIGINT      NOT NULL,
    currency        CHAR(3)     NOT NULL DEFAULT 'USD',
    available_cents BIGINT      NOT NULL DEFAULT 0 CHECK (available_cents >= 0),
    held_cents      BIGINT      NOT NULL DEFAULT 0 CHECK (held_cents >= 0),
    status          VARCHAR(16) NOT NULL DEFAULT 'ACTIVE', -- ACTIVE, FROZEN, CLOSED
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE transfers (
    transfer_id     BIGINT      PRIMARY KEY,
    idempotency_key VARCHAR(64) NOT NULL UNIQUE, -- Blocks duplicate retries
    from_wallet_id  BIGINT      NOT NULL,
    to_wallet_id    BIGINT      NOT NULL,
    amount_cents    BIGINT      NOT NULL CHECK (amount_cents > 0),
    status          VARCHAR(16) NOT NULL, -- PROCESSING, COMPLETED, FAILED
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_distinct_wallets CHECK (from_wallet_id <> to_wallet_id)
);

CREATE TABLE ledger_entries (
    entry_id            BIGINT      PRIMARY KEY,
    transfer_id         BIGINT      NOT NULL,
    wallet_id           BIGINT      NOT NULL REFERENCES wallets(wallet_id),
    direction           VARCHAR(8)  NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
    amount_cents        BIGINT      NOT NULL CHECK (amount_cents > 0),
    balance_after_cents BIGINT      NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    -- Prevents duplicate saga retries from crediting/debiting twice
    CONSTRAINT uq_ledger_transfer_wallet_dir UNIQUE (transfer_id, wallet_id, direction)
);

CREATE INDEX idx_ledger_wallet_recent
    ON ledger_entries (wallet_id, entry_id DESC);

CREATE TABLE outbox_events (
    event_id    BIGINT      PRIMARY KEY,
    transfer_id BIGINT      NOT NULL,
    event_type  VARCHAR(32) NOT NULL,
    payload     JSONB       NOT NULL,
    published   BOOLEAN     NOT NULL DEFAULT FALSE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_outbox_unpublished ON outbox_events (created_at ASC) WHERE published = FALSE;
```

#### Redis Key Schema (Velocity Limits & Fast Idempotency)

| Purpose | Redis Key Pattern | Data Type | TTL | Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| **Daily Spend Velocity** | `vel:daily:{user_id}:{YYYYMMDD}` | `STRING` (integer cents) | `48h` | Atomic Lua check-and-increment blocks over-limit bursts in `< 1 ms` |
| **Idempotency Fast Cache** | `idem:{idempotency_key}` | `STRING` (JSON response) | `24h` | Returns instant cached receipt on mobile network retries before hitting Postgres |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Atomic A→B Transfers & Deterministic Lock Ordering (Zero Deadlocks!)

Imagine Alice (`wallet 101`) sends \$20 to Bob (`wallet 202`) at the exact same millisecond Bob sends \$15 to Alice.
- **Broken approach:** Transaction 1 locks `101` then waits for `202`. Transaction 2 locks `202` then waits for `101`. **Instant deadlock!**
- **Winning approach (Deterministic Lock Ordering):** Always acquire row locks in ascending ID order: lock `first = min(from_id, to_id)` via `SELECT ... FOR UPDATE`, then lock `second = max(from_id, to_id)`. Both transactions try to lock `101` first, so one waits cleanly and finishes milliseconds later with **zero deadlocks**.

### 2. Double-Entry Ledger (Why Updating Only `balance` Is Dangerous)

Updating `available_cents` alone leaves no proof of *why* a balance changed. With a **Double-Entry Ledger**, every money movement appends two immutable rows: a `DEBIT` on the sender and a `CREDIT` of the exact same `amount_cents` on the receiver.

- **Global invariant:** Across the entire system, `SUM(CREDIT) - SUM(DEBIT) == 0` at all times.
- **Never `UPDATE` or `DELETE` a ledger row:** If a transfer is reversed or refunded, append a new reversing pair of entries. A nightly reconciliation job verifies `wallet.available_cents == SUM(credits) - SUM(debits)` for every active wallet.

### 3. Cross-Shard Transfers: Saga + Transactional Outbox vs. 2PC

| Approach | Consistency | Latency & Locking | Failure Resilience | Interview Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Two-Phase Commit (2PC)** | Synchronous strong | Holds locks across shards during network RTT | Coordinator crash blocks rows | Avoid at high TPS |
| **Saga + Outbox Pattern** | Eventual across shards, ACID per shard | Local locks only (`< 5 ms` hold) | Survives crashes via durable outbox + idempotent retries | **Industry standard** |

**How the Outbox prevents the dual-write bug:** Never do *"commit Postgres, then call Kafka."* If the process crashes in between, the sender loses money and the receiver never gets it! Instead, insert the `outbox_events` row **inside the exact same Postgres transaction** as the debit. A CDC relay (like Debezium) tails the outbox and guarantees at-least-once delivery to Kafka, while `UNIQUE (transfer_id, wallet_id, direction)` makes the receiver's credit **100% idempotent**.

### 4. Daily Velocity Limits & Idempotent Retry Keys

Mobile networks drop responses all the time. If the client clicks **Pay**, times out after 5 seconds, and automatically retries, the client sends the **same `Idempotency-Key` UUID**.
- On the first call, the server stores `idempotency_key` in the `transfers` table (`UNIQUE` constraint).
- On any retry, the server sees the existing key and returns the **original transfer receipt** without moving another penny.
- For **daily velocity limits**, run an atomic Redis Lua script checking `current_daily_spend + amount <= daily_cap` before debiting; if the transfer fails later (e.g., insufficient funds), decrement the velocity counter so failed attempts never eat up the user's daily quota.

---

## Easy way to remember this

Think of **two bankers passing cash through a vault door**. They always unlock the **lower-numbered vault first** (no deadlocks), write both sides in a **permanent ink ledger** (double-entry), stamp every request with a **unique receipt number** (idempotency), and drop a **sealed note in the outbox tray** whenever the second vault sits across town (Saga + Outbox).

---

## Hands-On Labs

Both labs run with Python 3's standard library only.

### Lab A: Deadlock-Free Lock-Ordered Transfers & Double-Entry Zero-Sum Ledger

```python
import threading


class SameShardWalletDB:
    def __init__(self, initial_balances):
        self.balances = dict(initial_balances)  # wallet_id -> cents
        self.locks = {wid: threading.Lock() for wid in initial_balances}
        self.ledger = []  # immutable (transfer_id, wallet_id, dir, cents)
        self._ledger_lock = threading.Lock()

    def transfer(self, transfer_id, src, dst, cents):
        assert src != dst and cents > 0
        # Deterministic lock ordering: ALWAYS lock min(id) then max(id)
        first, second = (src, dst) if src < dst else (dst, src)
        with self.locks[first]:
            with self.locks[second]:
                if self.balances[src] < cents:
                    return False
                self.balances[src] -= cents
                self.balances[dst] += cents
                with self._ledger_lock:
                    self.ledger.append((transfer_id, src, "DEBIT", cents))
                    self.ledger.append((transfer_id, dst, "CREDIT", cents))
                return True


db = SameShardWalletDB({101: 100_000, 202: 100_000})  # $1,000 each


def send_many(prefix, src, dst, count):
    for i in range(count):
        db.transfer(f"{prefix}-{i}", src, dst, 100)  # $1 each


# Opposite concurrent transfers: would deadlock without ordered locking!
t1 = threading.Thread(target=send_many, args=("A2B", 101, 202, 200))
t2 = threading.Thread(target=send_many, args=("B2A", 202, 101, 150))
t1.start(); t2.start(); t1.join(); t2.join()

total_debits = sum(amt for _, _, d, amt in db.ledger if d == "DEBIT")
total_credits = sum(amt for _, _, d, amt in db.ledger if d == "CREDIT")
assert total_debits == total_credits == 35_000
assert db.balances[101] == 95_000 and db.balances[202] == 105_000
assert sum(db.balances.values()) == 200_000  # Conservation of money!
print("Lab A PASS: 350 concurrent opposing transfers, 0 deadlocks, balances =", db.balances)
```

### Lab B: Cross-Shard Saga + Outbox with Idempotency & Daily Velocity Limit

```python
class CrossShardWalletSystem:
    def __init__(self, daily_cap_cents=50_000):
        self.shards = {
            "A": {"balance": 100_000, "status": "ACTIVE"},
            "B": {"balance": 20_000, "status": "ACTIVE"},
            "C": {"balance": 10_000, "status": "FROZEN"},
        }
        self.daily_cap = daily_cap_cents
        self.daily_spent = {}   # wallet_id -> cents
        self.idem_results = {}  # idem_key -> result dict
        self.applied_credits = set()  # (tx_id, wallet_id) idempotent guard
        self.outbox = []

    def submit_transfer(self, idem_key, tx_id, src, dst, cents):
        if idem_key in self.idem_results:
            return self.idem_results[idem_key]  # Safe retry!

        spent = self.daily_spent.get(src, 0)
        if spent + cents > self.daily_cap:
            res = {"tx_id": tx_id, "status": "REJECTED_VELOCITY_LIMIT"}
            self.idem_results[idem_key] = res
            return res

        if self.shards[src]["balance"] < cents:
            res = {"tx_id": tx_id, "status": "REJECTED_INSUFFICIENT_FUNDS"}
            self.idem_results[idem_key] = res
            return res

        # Step 1 (Shard A TX): Debit + Reserve Velocity + Write Outbox atomically
        self.shards[src]["balance"] -= cents
        self.daily_spent[src] = spent + cents
        self.outbox.append({"tx_id": tx_id, "src": src, "dst": dst, "cents": cents})
        res = {"tx_id": tx_id, "status": "PROCESSING"}
        self.idem_results[idem_key] = res
        return res

    def run_outbox_saga(self):
        while self.outbox:
            ev = self.outbox.pop(0)
            key = (ev["tx_id"], ev["dst"])
            if key in self.applied_credits:
                continue  # Idempotent duplicate event skip
            if self.shards[ev["dst"]]["status"] != "ACTIVE":
                # Compensating TX on Shard A!
                self.shards[ev["src"]]["balance"] += ev["cents"]
                self.daily_spent[ev["src"]] -= ev["cents"]
                ev["final"] = "COMPENSATED"
            else:
                self.shards[ev["dst"]]["balance"] += ev["cents"]
                self.applied_credits.add(key)
                ev["final"] = "COMPLETED"


sys_w = CrossShardWalletSystem(daily_cap_cents=50_000)
r1 = sys_w.submit_transfer("k1", "tx1", "A", "B", 30_000)
r1_retry = sys_w.submit_transfer("k1", "tx1", "A", "B", 30_000)  # Duplicate retry
assert r1 == r1_retry and len(sys_w.outbox) == 1

r2 = sys_w.submit_transfer("k2", "tx2", "A", "B", 25_000)  # Exceeds $500 daily cap
assert r2["status"] == "REJECTED_VELOCITY_LIMIT"

sys_w.submit_transfer("k3", "tx3", "A", "C", 10_000)  # Receiver C is FROZEN
sys_w.run_outbox_saga()

assert sys_w.shards["A"]["balance"] == 70_000   # tx1 debited, tx3 compensated!
assert sys_w.shards["B"]["balance"] == 50_000   # tx1 credited once
assert sys_w.shards["C"]["balance"] == 10_000   # untouched
print("Lab B PASS: Idempotency, velocity cap, and Saga compensation verified!")
```

### 3 quick variations to try

1. **Duplicate Kafka delivery test:** Append the same `tx1` outbox event twice before calling `run_outbox_saga()` and confirm `applied_credits` prevents double-crediting `B`.
2. **Held balance (2-step authorize/capture):** Move debited funds into `held_cents` on Shard A until Shard B confirms, then clear `held_cents` on completion.
3. **Hot merchant wallet sharding:** Split a mega-merchant wallet into 16 sub-wallets (`merchant#0..15`) to increase write throughput 16× and sum them on settlement.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a mega-merchant (like Uber or Starbucks) receives 5,000 transfers per second into one wallet?**  
   A single wallet row becomes a lock bottleneck. Split hot merchant accounts into **N sharded sub-wallets** (e.g., 32 buckets chosen by `hash(transfer_id) % 32`). Incoming credits spread across 32 rows, and a background sweeper periodically consolidates sub-wallets into the main settlement account.

2. **How do you guarantee the client doesn't send the same `Idempotency-Key` with a different amount by mistake?**  
   Store a `request_hash` (SHA-256 of `from_wallet, to_wallet, amount_cents`) alongside `idempotency_key`. If a retry sends the same key with a mismatched hash, reject it with `422 Unprocessable Entity`.

3. **What if the Saga crashes *after* debiting Shard A and *after* crediting Shard B, but before marking `tx1` as `COMPLETED`?**  
   Because `Outbox Relay` uses at-least-once delivery, `SagaWorker` replays the event. Shard B sees `(tx1, B, CREDIT)` already exists in `ledger_entries` (unique constraint), treats it as a success, and updates `tx1` to `COMPLETED`.

4. **Should balance reads come from a read replica or Redis cache?**  
   For the wallet's own balance screen right after a transfer, read from the **primary shard** (or route with a short sticky-primary token) so the user never sees stale money. Use read replicas only for older paginated history pages.

5. **How do you catch subtle bugs or silent money drift in production?**  
   Run a continuous **reconciliation pipeline** that compares (a) `wallet.available_cents` against `SUM(ledger_entries)`, (b) total debits vs. total credits across shards, and (c) external bank settlement files against internal top-up/withdrawal accounts. Page on-call immediately on even a 1-cent mismatch.

---

## 30-second chapter cheat sheet

- **Money representation:** Always store **64-bit integer cents** (`BIGINT`) with `CHECK (available_cents >= 0)`—never floats.
- **Deadlock prevention:** Lock wallets in **deterministic order** (`min(a,b)` then `max(a,b)` via `SELECT ... FOR UPDATE`).
- **Audit trail:** Use an immutable **Double-Entry Ledger** (`DEBIT` + `CREDIT` per transfer); never `UPDATE` ledger rows.
- **Cross-shard transfers:** Use **Saga + Transactional Outbox** with unique constraints on `(transfer_id, wallet_id, direction)` for idempotent credits and compensating refunds.
- **Safety rails:** Enforce **`Idempotency-Key`** on every transfer and **Redis atomic daily velocity limits** before debiting.

**Next chapter — Practice 35 — Design a Job Board & Candidate Matching Platform (LinkedIn Jobs).**

---

## Technical References

- [PostgreSQL Documentation: Explicit Locking & Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Stripe Engineering: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [Microservices.io: Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- [Microservices.io: Saga Pattern for Distributed Transactions](https://microservices.io/patterns/data/saga.html)
- [Square Engineering: Books — An Immutable Double-Entry Accounting Database Service](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/)
