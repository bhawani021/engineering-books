# Chapter 24 — Practice 16 — Design a Payment System & Double-Entry Ledger (Stripe / UPI)

*System Design Interview Preparation: From Zero to Offer · Part 6 — Staff-Level Practice Examples (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 24 of 60 · Practice 16 of 50 (Level 4 — Staff) · Previously: Ticket Booking System · Now: Payment System & Double-Entry Ledger · Next: E-Commerce Flash Sale & Inventory Platform  
> **One-sentence big idea:** Guarantee zero double-charges and penny-perfect accounting by gating every payment request with an Idempotency Key, recording immutable Double-Entry Ledger rows that always sum to zero, and verifying every dollar daily with 3-Way Bank Reconciliation.

---

## Step 1 (R): Clarifying Requirements

In social media, losing a "Like" is annoying. In payments, losing one cent or charging a customer twice causes lawsuits, bank fines, and immediate loss of trust. Make **correctness and auditability** your top priority from minute one.

**Functional requirements:**
- **Pay-in (Charge customer):** Accept a payment request from a checkout service and charge the buyer via an external Payment Service Provider (PSP) like Stripe, Adyen, Visa, or UPI.
- **Pay-out (Settle to merchant):** Track how much money belongs to each seller and pay them out to their bank account.
- **Immutable Double-Entry Ledger:** Record every money movement as append-only debit and credit entries for accounting and audits.
- **Idempotent retries & refunds:** Safely handle flaky mobile networks, duplicate clicks, timeouts, and partial/full refunds.
- **Daily reconciliation:** Match internal ledger records against external PSP and bank settlement files to catch silent discrepancies.

**Non-functional requirements:**
- **Exactly-once financial effect:** Network requests happen *at-least-once*, so our system must enforce *effectively-once* charging.
- **Strong ACID consistency:** Money cannot appear out of thin air or vanish during a crash.
- **High auditability:** Never `UPDATE` or `DELETE` historical money rows—only append new entries (even refunds are new entries!).
- **High durability & security:** Zero data loss (`RPO = 0`), synchronous cross-AZ replication, and PCI-DSS tokenization (never store raw card numbers).

**Out of scope:** Building a card network (Visa/Mastercard), real-time ML fraud detection models, and multi-currency FX trading desks.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a global payment platform processing **10 million payment transactions per day** (like Uber, Airbnb, or a mid-sized PSP).

- **Write throughput:** 10M payments / 86,400 sec ≈ **115 payments/sec** average. At 10× peak (Black Friday / festival sales) ≈ **1,150 payments/sec**.
- **Ledger rows per payment:** One payment with a 3% platform fee creates **4 ledger lines** (Buyer Clearing debit, Merchant Payable credit, Platform Fee credit, PSP Receivable balancing entries) — about **4,600 ledger inserts/sec** at peak.
- **Storage growth:** 40M ledger rows/day × ~250 bytes/row = **10 GB/day** ≈ **3.65 TB/year** (or ~25 TB over a 7-year legal retention window).
- **Latency budget:** Our internal API should respond in **< 100 ms** for async acceptance, while external PSP/bank calls typically take **500 ms – 3 seconds** (and sometimes time out!).

Look at what the math tells you: **1,150 TPS is NOT a massive throughput problem!** Even a modest PostgreSQL cluster handles that easily. The real Staff-level challenge is **state-machine correctness under network timeouts, duplicate webhooks, and bank settlement mismatches.**

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/payments`  
  Header: `Idempotency-Key: pay_req_9f8a7b`  
  Body: `{ "order_id": "ord_123", "buyer_id": "u_1", "merchant_id": "m_9", "amount_minor": 5000, "currency": "USD", "payment_token": "tok_visa" }`  
  *(Always use integer minor units like `5000` cents—NEVER floating-point floats like `50.00`!)*
- `POST /v1/webhooks/psp` — Receives asynchronous payment confirmation (`SUCCEEDED` / `FAILED`) signed by the external PSP.
- `GET /v1/accounts/{account_id}/balance` — Returns current balance derived from the ledger.

### Detailed Database & Storage Schema Design

All financial state lives in an **ACID Relational Database (PostgreSQL / Spanner)** using integer minor units (`BIGINT`) and strict append-only accounting rules:

- `payment_orders`: `payment_id` PK, `idempotency_key` UNIQUE, `status` (`INITIATED`, `PENDING_PSP`, `SUCCEEDED`, `FAILED`), `amount_minor`, `currency`, `psp_reference`, `created_at`.
- `ledger_transactions`: `tx_id` PK, `reference_id` (e.g., `payment_id`), `idempotency_key` UNIQUE, `description`, `created_at`.
- `ledger_entries` *(Append-only!)*: `entry_id` PK, `tx_id` FK, `account_id`, `direction` (`DEBIT` or `CREDIT`), `amount_minor` (> 0). **Invariant:** For every `tx_id`, `SUM(DEBIT) == SUM(CREDIT)`.
- `outbox_events`: `event_id` PK, `topic`, `payload`, `published` (`false` / `true`).

#### Entity-Relationship Diagram

```mermaid
erDiagram
    ACCOUNTS {
        varchar account_id PK
        varchar owner_id
        varchar account_type
        char currency
        smallint shard_id
        bigint checkpoint_balance_minor
        bigint version
        timestamptz updated_at
    }
    PAYMENT_ORDERS {
        uuid payment_id PK
        varchar order_id
        varchar idempotency_key UK
        char request_fingerprint
        varchar buyer_id
        varchar merchant_id
        bigint amount_minor
        char currency
        varchar status
        varchar psp_name
        varchar psp_reference
        timestamptz created_at
        timestamptz updated_at
    }
    LEDGER_TRANSACTIONS {
        uuid tx_id PK
        uuid payment_id FK
        varchar idempotency_key UK
        varchar tx_type
        text description
        timestamptz posted_at
    }
    LEDGER_ENTRIES {
        bigint entry_id PK
        uuid tx_id FK
        varchar account_id FK
        varchar direction
        bigint amount_minor
        char currency
        timestamptz created_at
    }
    OUTBOX_EVENTS {
        bigint event_id PK
        varchar aggregate_id
        varchar topic
        jsonb payload
        boolean published
        timestamptz created_at
        timestamptz published_at
    }

    PAYMENT_ORDERS ||--o{ LEDGER_TRANSACTIONS : "generates"
    PAYMENT_ORDERS ||--o{ OUTBOX_EVENTS : "emits atomically"
    LEDGER_TRANSACTIONS ||--|{ LEDGER_ENTRIES : "contains balanced legs"
    ACCOUNTS ||--o{ LEDGER_ENTRIES : "records postings"
```

#### Concrete SQL DDL (PostgreSQL)

```sql
-- 1. Payment Orders (Idempotency Gate + State Machine)
CREATE TABLE payment_orders (
    payment_id          UUID PRIMARY KEY,
    order_id            VARCHAR(64) NOT NULL,
    idempotency_key     VARCHAR(128) NOT NULL UNIQUE,
    request_fingerprint CHAR(64) NOT NULL,           -- SHA-256 of amount+currency+merchant
    buyer_id            VARCHAR(64) NOT NULL,
    merchant_id         VARCHAR(64) NOT NULL,
    amount_minor        BIGINT NOT NULL CHECK (amount_minor > 0),
    currency            CHAR(3) NOT NULL,
    status              VARCHAR(24) NOT NULL
                        CHECK (status IN ('INITIATED','PENDING_PSP','SUCCEEDED','FAILED','REFUNDED')),
    psp_name            VARCHAR(32) NOT NULL,
    psp_reference       VARCHAR(128),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Prevent two active or completed charges for the same business order
CREATE UNIQUE INDEX uq_payment_orders_active_order
    ON payment_orders (order_id)
    WHERE status IN ('INITIATED', 'PENDING_PSP', 'SUCCEEDED');

-- Fast lookup for background poller recovering stuck PENDING_PSP rows
CREATE INDEX idx_payment_orders_pending_poll
    ON payment_orders (status, updated_at)
    WHERE status = 'PENDING_PSP';

-- 2. Chart of Accounts (Supports Sharded Hot Accounts)
CREATE TABLE accounts (
    account_id               VARCHAR(96) PRIMARY KEY, -- e.g. 'merchant_payable:bob' or 'fees:shard_07'
    owner_id                 VARCHAR(64) NOT NULL,
    account_type             VARCHAR(16) NOT NULL CHECK (account_type IN ('ASSET','LIABILITY','REVENUE','EXPENSE')),
    currency                 CHAR(3) NOT NULL,
    shard_id                 SMALLINT NOT NULL DEFAULT 0,
    checkpoint_balance_minor BIGINT NOT NULL DEFAULT 0,
    version                  BIGINT NOT NULL DEFAULT 0,
    updated_at               TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Ledger Transactions & Append-Only Double-Entry Lines (Monthly Range Partitioned)
CREATE TABLE ledger_transactions (
    tx_id           UUID PRIMARY KEY,
    payment_id      UUID REFERENCES payment_orders(payment_id),
    idempotency_key VARCHAR(128) NOT NULL UNIQUE,
    tx_type         VARCHAR(24) NOT NULL CHECK (tx_type IN ('CHARGE','REFUND','PAYOUT','FEE_ADJUSTMENT')),
    description     TEXT,
    posted_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ledger_entries (
    entry_id     BIGINT GENERATED ALWAYS AS IDENTITY,
    tx_id        UUID NOT NULL REFERENCES ledger_transactions(tx_id),
    account_id   VARCHAR(96) NOT NULL REFERENCES accounts(account_id),
    direction    VARCHAR(6) NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
    amount_minor BIGINT NOT NULL CHECK (amount_minor > 0),
    currency     CHAR(3) NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (entry_id, created_at)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_ledger_entries_acct_time ON ledger_entries (account_id, created_at DESC);
CREATE INDEX idx_ledger_entries_tx_id     ON ledger_entries (tx_id);

-- 4. Transactional Outbox (Committed in the exact same SQL tx as payment_orders)
CREATE TABLE outbox_events (
    event_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    aggregate_id VARCHAR(64) NOT NULL,
    topic        VARCHAR(64) NOT NULL,
    payload      JSONB NOT NULL,
    published    BOOLEAN NOT NULL DEFAULT FALSE,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished
    ON outbox_events (event_id)
    WHERE published = FALSE;
```

**Storage, Immutability & Retention Rules:**
- **Append-only enforcement:** Revoke `UPDATE` and `DELETE` privileges on `ledger_entries` and `ledger_transactions` from the application DB role; corrections always append reversing rows.
- **Partitioning & sharding:** Range-partition `ledger_entries` by month (`2026_12`, `2027_01`, ...) so cold partitions older than 12 months move cleanly to archive tablespaces/Parquet on S3 for the **7-year regulatory retention window**. Shard `payment_orders` by `merchant_id` or `payment_id` once write QPS exceeds a single primary.
- **Hot-account defense:** Split global fee accounts (`platform_revenue:fees:00..31`) across 32 rows (`shard_id`) so concurrent ledger postings never contend on a single account checkpoint lock.

### High-Level Architecture

```mermaid
flowchart LR
    Client["Checkout Service"] -->|Idempotency-Key| PayAPI["Payment Service"]
    PayAPI --> PayDB[("Payment + Outbox DB (ACID SQL)")]
    PayAPI --> PSP(("External PSP / UPI / Bank"))
    PSP -->|Async Signed Webhook| Hook["Webhook Handler"]
    Hook --> PayDB
    PayDB -->|Outbox Relay| Kafka["Event Bus (Kafka)"]
    Kafka --> Ledger["Double-Entry Ledger Service"]
    Ledger --> LedgerDB[("Append-Only Ledger DB")]
    PSP -->|Daily Settlement CSV| Recon["3-Way Reconciliation Engine"]
    LedgerDB --> Recon
    PayDB --> Recon
```

**End-to-end flow:** `Checkout Service` calls `Payment Service` with a unique `Idempotency-Key`. `Payment Service` saves a `PENDING_PSP` row in `Payment DB` and calls the external `PSP` with that same idempotency key. When the `PSP` confirms (synchronously or via signed async `Webhook`), we atomically update `payment_orders` and insert an `outbox_events` row in one SQL transaction. The Outbox Relay publishes to `Kafka`, and the `Ledger Service` posts balanced debit/credit rows to the `Ledger DB`.

### UML Design (Domain Model & Payment-to-Ledger Flow)

#### Domain & Service Class Diagram

```mermaid
classDiagram
    class PaymentOrder {
        +UUID paymentId
        +String orderId
        +String idempotencyKey
        +String requestFingerprint
        +long amountMinor
        +String currency
        +String status
        +String pspReference
        +transitionTo(nextStatus) void
    }
    class PaymentService {
        +createPayment(req, idempotencyKey) PaymentResult
        +pollPendingPayments() int
        +initiateRefund(paymentId, amountMinor) RefundResult
    }
    class PSPAdapter {
        +charge(paymentOrder, token, idempotencyKey) PSPResponse
        +verifyWebhookSignature(headers, rawBody) bool
        +fetchChargeStatus(idempotencyKey) PSPResponse
    }
    class WebhookHandler {
        +handlePspWebhook(headers, payload) HttpStatus
        -commitStatusAndOutbox(paymentId, status) bool
    }
    class OutboxRelay {
        +publishUnpublishedBatch(limit) int
    }
    class DoubleEntryLedgerService {
        +postTransaction(idempotencyKey, lines) PostStatus
        +getAccountBalance(accountId) long
        -validateZeroSum(lines) void
    }
    class LedgerTransaction {
        +UUID txId
        +UUID paymentId
        +String idempotencyKey
        +String txType
    }
    class LedgerEntry {
        +long entryId
        +String accountId
        +String direction
        +long amountMinor
    }
    class ReconciliationEngine {
        +runDailyThreeWayRecon(settlementDate) ReconReport
    }

    PaymentService --> PaymentOrder : manages
    PaymentService --> PSPAdapter : calls with idempotency key
    WebhookHandler --> PSPAdapter : verifies HMAC
    WebhookHandler --> PaymentOrder : updates atomically + outbox
    OutboxRelay ..> DoubleEntryLedgerService : publishes via Kafka
    DoubleEntryLedgerService --> LedgerTransaction : creates
    LedgerTransaction "1" *-- "2..*" LedgerEntry : balanced debits & credits
    ReconciliationEngine ..> PaymentOrder : compares
    ReconciliationEngine ..> LedgerEntry : compares
```

#### Critical Sequence: Idempotent Charge, Async Webhook, Transactional Outbox & Double-Entry Posting

```mermaid
sequenceDiagram
    participant C as CheckoutService
    participant Pay as PaymentService
    participant DB as Payment + Outbox DB
    participant PSP as External PSP (Stripe/UPI)
    participant WH as WebhookHandler
    participant Relay as OutboxRelay / Kafka
    participant Led as DoubleEntryLedgerService

    C->>Pay: POST /v1/payments (Idempotency-Key: K1, amount=10000)
    Pay->>DB: INSERT payment_orders (K1, status=INITIATED, fingerprint)
    alt Duplicate Idempotency-Key K1
        DB-->>Pay: Unique conflict -> return cached status/response
        Pay-->>C: Replay original response (zero double-charge)
    else New Payment
        Pay->>PSP: Charge(token, amount=10000, Idempotency-Key=K1)
        PSP-->>Pay: 202 PENDING (psp_ref=ch_99)
        Pay->>DB: UPDATE status='PENDING_PSP', psp_reference='ch_99'
        Pay-->>C: 202 Accepted (payment_id, PENDING_PSP)
    end

    Note over PSP,WH: Asynchronous bank confirmation arrives seconds later
    PSP->>WH: POST /v1/webhooks/psp (HMAC signed, SUCCEEDED, ch_99)
    WH->>WH: Verify HMAC-SHA256 + timestamp (< 5 min)
    WH->>DB: BEGIN TX
    WH->>DB: UPDATE payment_orders SET status='SUCCEEDED' WHERE status='PENDING_PSP'
    WH->>DB: INSERT outbox_events (topic='payment.succeeded', payment_id)
    WH->>DB: COMMIT TX
    WH-->>PSP: 200 OK

    Relay->>DB: Fetch unpublished outbox_events (or Debezium CDC)
    Relay->>Led: Deliver payment.succeeded (idempotency_key=payment_id)
    Led->>Led: Assert SUM(DEBIT) == SUM(CREDIT) (10000 == 9700 + 300)
    Led->>Led: Append immutable ledger_entries (ignore if already posted)
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Double-Entry Ledger (Never Overwrite a Balance!)

Junior engineers model a wallet as `UPDATE wallets SET balance = balance + 100`. That breaks horribly in production: if a bug runs the query twice or a hacker alters a row, you have **zero proof** of where the money came from or went.

Banks solved this 500 years ago with **Double-Entry Accounting**. Every transaction creates at least two immutable rows—a **Debit** and a **Credit**—whose net sum is always **zero**.

Suppose Alice buys a USD 100 item from Merchant Bob, and our platform takes a USD 3 fee:

| Account | Direction | Amount (cents) | Meaning |
| :--- | :--- | :--- | :--- |
| `psp_receivable:stripe` | **DEBIT** | 10,000 | Stripe now owes our platform USD 100 |
| `merchant_payable:bob` | **CREDIT** | 9,700 | Our platform now owes Bob USD 97 |
| `platform_revenue:fees` | **CREDIT** | 300 | Our platform earned USD 3 in fees |

Check the math: **Total Debits (10,000) == Total Credits (9,700 + 300)**. If someone issues a refund, you NEVER delete those rows—you append a new reversing transaction! To keep balance reads fast without summing millions of rows, maintain a **checkpointed balance snapshot** (updated atomically alongside the ledger insert) and periodically verify it against the full entry sum.

### 2. Idempotency Keys Across Retries & Timeouts

Networks drop packets right *after* a bank charges a card and *before* the response reaches you. Without idempotency, retrying charges the buyer twice.

1. **Client-generated UUID:** The checkout screen generates `Idempotency-Key` once per payment attempt and keeps it across retries.
2. **Unique DB constraint:** `payment_orders.idempotency_key` has a `UNIQUE` index. First request inserts `IN_PROGRESS`; concurrent duplicate gets rejected or waits; completed duplicate immediately replays the cached result.
3. **Pass it downstream:** Forward the exact same key to Stripe/Adyen/UPI! Even if our server crashes mid-request and retries 10 seconds later, the PSP recognizes the key and returns the original charge without double-billing.

### 3. Async PSP Webhooks & the Transactional Outbox

Many payment rails (UPI, 3D-Secure cards, SEPA, ACH) do not finish synchronously—they return `PENDING` and send a **webhook** seconds or minutes later.

How do we guarantee that once we mark a payment `SUCCEEDED`, our Ledger and Order Services *always* hear about it—even if Kafka is down?

```mermaid
flowchart LR
    WH["PSP Webhook (Signed)"] --> Verify["Verify HMAC + Check Status"]
    Verify --> TX["Single SQL Transaction"]
    subgraph TX["Single ACID DB Transaction"]
        U["UPDATE payment_orders SET status='SUCCEEDED'"]
        O["INSERT INTO outbox_events (payment_succeeded)"]
    end
    TX --> Relay["Outbox Relay Worker (Poll / Debezium CDC)"]
    Relay --> Bus["Kafka Topic"]
    Bus --> Ledger["Ledger Consumer (Idempotent by payment_id)"]
```

- **Never do "DB write + Kafka publish" separately:** If the process crashes between the two, the payment is marked succeeded in SQL, but the ledger never records the money!
- **Transactional Outbox solves it:** Write the status change and the `outbox_events` row in the **same database commit**. A background relay (or CDC via Debezium) publishes outbox rows at-least-once to Kafka, and the Ledger consumer deduplicates by `idempotency_key = payment_id`.

### 4. Daily 3-Way Reconciliation

Even with idempotency and outboxes, external banks have bugs, missed webhooks, chargebacks, and rounding quirks. Every night, run an automated **3-Way Reconciliation** pipeline comparing:

| Source | What It Represents | What a Mismatch Means |
| :--- | :--- | :--- |
| **1. Internal Order / Payment DB** | What checkout thinks was paid | Missing webhook or stuck `PENDING_PSP` payment |
| **2. Internal Double-Entry Ledger** | What accounting says we owe merchants | Outbox lag, duplicate posting bug, or missing fee entry |
| **3. External PSP / Bank Settlement File** | Actual cash hitting our bank account | Chargeback, bank fee change, or silent PSP double-charge |

Small timing differences (e.g., midnight cutoff) auto-resolve the next day (`T+1`). Any real discrepancy triggers a high-priority alert to Finance Engineering and freezes automated merchant payout until resolved.

---

## Easy way to remember this

Think of a **numbered paper checkbook with carbon copies**. The **check number** is your **Idempotency Key**—even if you fax the same check three times, the bank only cashes Check #1042 once. Writing every payment in ink on both the **Paid Out** and **Received** columns (never erasing mistakes, only writing a correction line) is your **Double-Entry Ledger**. Balancing your checkbook against the **monthly bank statement** is **3-Way Reconciliation**.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Idempotent Payment Processor + Immutable Double-Entry Ledger

```python
class LedgerError(Exception):
    pass


class DoubleEntryLedger:
    def __init__(self):
        self.entries = []             # append-only immutable log!
        self.processed_keys = set()   # idempotency guard

    def post(self, idempotency_key, lines):
        """lines = list of (account, direction, amount_minor)."""
        if idempotency_key in self.processed_keys:
            return "DUPLICATE_IGNORED"

        debits = sum(amt for _, d, amt in lines if d == "DEBIT")
        credits = sum(amt for _, d, amt in lines if d == "CREDIT")
        if debits != credits or any(amt <= 0 for _, _, amt in lines):
            raise LedgerError(f"Unbalanced entry! debits={debits}, credits={credits}")

        for acct, direction, amt in lines:
            self.entries.append((idempotency_key, acct, direction, amt))
        self.processed_keys.add(idempotency_key)
        return "POSTED"

    def balance(self, account):
        # Credit-normal helper (for payable/revenue accounts: credits - debits)
        bal = 0
        for _, acct, direction, amt in self.entries:
            if acct == account:
                bal += amt if direction == "CREDIT" else -amt
        return bal


ledger = DoubleEntryLedger()
payment_lines = [
    ("psp_receivable:stripe", "DEBIT", 10000),   # $100.00 collected by Stripe
    ("merchant_payable:bob", "CREDIT", 9700),    # $97.00 owed to Bob
    ("platform_revenue:fees", "CREDIT", 300),    # $3.00 platform fee
]

assert ledger.post("pay_101", payment_lines) == "POSTED"
assert ledger.post("pay_101", payment_lines) == "DUPLICATE_IGNORED"  # safe retry!

# Verify trial balance: global sum of all debits == global sum of all credits
total_d = sum(a for _, _, d, a in ledger.entries if d == "DEBIT")
total_c = sum(a for _, _, d, a in ledger.entries if d == "CREDIT")
assert total_d == total_c == 10000
assert ledger.balance("merchant_payable:bob") == 9700
assert ledger.balance("platform_revenue:fees") == 300

# Verify unbalanced write is strictly rejected
try:
    ledger.post("bad_tx", [("a", "DEBIT", 500), ("b", "CREDIT", 499)])
    assert False, "Should have rejected unbalanced entry"
except LedgerError:
    pass

print("Lab A PASS: Idempotent Double-Entry Ledger with zero-sum invariant verified")
```

### Lab B: Transactional Outbox + 3-Way Daily Reconciliation Detector

```python
class PaymentWithOutbox:
    def __init__(self):
        self.payments = {}     # payment_id -> {status, amount}
        self.outbox = []       # queued events written atomically with DB update

    def record_psp_success(self, payment_id, amount):
        # Simulates a single ACID SQL transaction updating payment + outbox together
        if payment_id in self.payments and self.payments[payment_id]["status"] == "SUCCEEDED":
            return False  # webhook replay ignored safely
        self.payments[payment_id] = {"status": "SUCCEEDED", "amount": amount}
        self.outbox.append({"event": "PAYMENT_SUCCEEDED", "payment_id": payment_id, "amount": amount})
        return True


def reconcile_three_way(payment_db, ledger_totals, bank_settlement):
    """Compare Payment DB vs Ledger vs Bank Settlement file by payment_id."""
    all_ids = set(payment_db) | set(ledger_totals) | set(bank_settlement)
    discrepancies = []
    for pid in sorted(all_ids):
        p_amt = payment_db.get(pid, {}).get("amount", 0)
        l_amt = ledger_totals.get(pid, 0)
        b_amt = bank_settlement.get(pid, 0)
        if not (p_amt == l_amt == b_amt):
            discrepancies.append({"payment_id": pid, "payment_db": p_amt, "ledger": l_amt, "bank": b_amt})
    return discrepancies


svc = PaymentWithOutbox()
assert svc.record_psp_success("p1", 5000) is True
assert svc.record_psp_success("p1", 5000) is False  # duplicate webhook!
assert svc.record_psp_success("p2", 3000) is True
assert len(svc.outbox) == 2

# Simulate reconciliation: p1 matches all 3; p2 missed ledger; p3 exists only at bank (missed webhook!)
ledger_totals = {"p1": 5000}
bank_settlement = {"p1": 5000, "p2": 3000, "p3": 2500}

breaks = reconcile_three_way(svc.payments, ledger_totals, bank_settlement)
assert len(breaks) == 2
assert breaks[0]["payment_id"] == "p2" and breaks[0]["ledger"] == 0
assert breaks[1]["payment_id"] == "p3" and breaks[1]["payment_db"] == 0
print(f"Lab B PASS: Atomic Outbox dedup & 3-Way Reconciliation caught {len(breaks)} real mismatches")
```

### 3 quick variations to try

1. **Full & partial refund postings:** Add a `refund(payment_id, refund_amount)` method to `DoubleEntryLedger` that posts reversing entries without deleting a single prior row.
2. **Idempotency payload fingerprint check:** Reject a retried `Idempotency-Key` with `422 Unprocessable Entity` if the caller changed the `amount_minor` while reusing the old key.
3. **Hot-account sharding:** Split `platform_revenue:fees` into 16 sub-accounts (`platform_revenue:fees:00`..`15`) and sum them on read to avoid lock contention on a single global balance row.

---

## 5 Tough Staff-Level Interviewer Follow-Up Q&As

1. **What if we have a "hot account" like `platform_revenue:fees` that every single transaction touches—won't updating its balance row create a database lock bottleneck?**  
   Yes! This is a classic Staff-level trap. If every payment updates a single balance row for the platform fee account, all 1,150 TPS serialize on one row lock. Fix it in two ways: (a) keep `ledger_entries` pure **append-only inserts** (no row lock contention!), and compute the platform account's balance asynchronously via periodic rollups, OR (b) **shard the hot account** into 32–64 sub-accounts (e.g., `fees:shard_0..63`) picked randomly per transaction and sum them when reporting.

2. **What happens if our server calls Stripe, Stripe charges the card, and the network dies before Stripe's response comes back?**  
   Our DB row stays in `PENDING_PSP` (unknown outcome). We NEVER immediately mark it failed or tell the user to pay with another card! Instead, a background **Status Poller** calls Stripe's `GET /charges?idempotency_key=...` (or awaits the async webhook) to discover the true final state, then transitions our DB cleanly to `SUCCEEDED` or `FAILED`.

3. **How do you handle a customer clicking "Pay" twice in two browser tabs at the exact same millisecond?**  
   Generate the `Idempotency-Key` tied to the `order_id` + attempt token, and enforce a `UNIQUE` database constraint on `idempotency_key` (and optionally a partial unique index `WHERE status IN ('PENDING_PSP', 'SUCCEEDED')` on `order_id`). PostgreSQL guarantees only one transaction enters the PSP call while the second gets an instant conflict or replayed result.

4. **Why not use floating-point numbers (`FLOAT` / `DOUBLE`) for money?**  
   Binary floating-point cannot represent `0.1 + 0.2` cleanly (`0.30000000000000004`), causing silent penny drift across millions of transactions. Always store integer **minor units** (`BIGINT`, e.g., cents for USD, paise for INR, yen for JPY) alongside an explicit ISO-4217 `currency` code.

5. **How do you prevent a malicious attacker from spoofing fake `PAYMENT_SUCCEEDED` webhooks to get free goods?**  
   Every PSP signs webhook payloads with a shared secret (e.g., HMAC-SHA256 in the `Stripe-Signature` header) plus a timestamp. Always verify the signature using constant-time comparison, reject timestamps older than 5 minutes to block replay attacks, and optionally cross-check high-value payments directly against the PSP's status API.

---

## 30-second chapter cheat sheet

- **Zero double-charges:** Require a client `Idempotency-Key`, enforce a `UNIQUE` constraint in SQL, and forward the same key to the external PSP.
- **Double-Entry Ledger:** Never `UPDATE balance = balance + X` blindly; append immutable **Debit + Credit** rows that strictly sum to zero, using integer minor units (`BIGINT`).
- **Async safety:** Pair payment status updates with a **Transactional Outbox** in the same SQL commit so Kafka and the Ledger never drift out of sync.
- **Hot accounts:** Avoid single-row lock contention on platform fee accounts via append-only inserts or sharded sub-accounts.
- **Trust but verify:** Run nightly **3-Way Reconciliation** (Payment DB vs. Ledger vs. Bank Settlement File) to catch missed webhooks, chargebacks, and silent bugs.

**Next chapter — Practice 17 — Design an E-Commerce Flash Sale & Inventory Platform (Amazon).**

---

## Technical References

- [Stripe Engineering: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [Uber Engineering: LedgerStore — Building a Scalable Immutable Financial Ledger](https://www.uber.com/blog/ledgerstore/)
- [Square Engineering: Books — An Immutable Double-Entry Accounting Database Service](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/)
- [Martin Fowler / Microservices.io: Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- [Modern Treasury: Why Double-Entry Accounting Matters for Software Engineers](https://www.moderntreasury.com/journal/accounting-for-developers-part-i)
