# Chapter 51 — Practice 43 — Design a Multi-Tenant SaaS Billing & Usage Metering Engine

*System Design Interview Preparation: From Zero to Offer · Part 9 — Extended Advanced Practice Projects (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 51 of 60 · Practice 43 of 50 (Level 3 — Advanced) · Previously: Search Engine & Page Ranking System (Google Search) · Now: Multi-Tenant SaaS Billing & Usage Metering Engine · Next: Stock Exchange & Low-Latency Order Matching Engine  
> **One-sentence big idea:** Deduplicate high-volume usage events by **`event_id`**, price tiered usage and mid-cycle changes in **exact integer minor units (zero floats!)**, freeze **immutable invoice snapshots** at cycle close, and recover failed cards via **smart dunning retries and signed webhooks**.

---

## Step 1 (R): Clarifying Requirements

Modern cloud and AI SaaS products (Stripe Billing, Snowflake, OpenAI, Datadog) mix flat monthly subscriptions with pay-as-you-go metering. Getting one cent wrong erodes customer trust and breaks finance audits.

**Functional requirements:**
- **Flexible pricing plans:** Support **flat-rate**, **per-seat**, **tiered usage-based** (**Graduated** and **Volume** pricing), and **hybrid** subscriptions (e.g., \$99/month + \$0.002 per 1K API calls).
- **High-volume usage metering:** Ingest real-time usage events (`api_calls`, `llm_tokens`, `storage_gb_hours`) per tenant with strict deduplication (`event_id`).
- **Mid-cycle upgrades & proration:** When a tenant upgrades from Pro (\$100/mo) to Enterprise (\$300/mo) halfway through the month, compute exact prorated credits and charges to the second.
- **Billing-cycle closing & immutable invoices:** Close billing periods automatically, generate permanent, uneditable invoice snapshots, and charge stored payment methods via a PSP (Stripe/Adyen).
- **Smart dunning & webhooks:** Retry failed card payments intelligently and emit signed webhooks (`invoice.finalized`, `invoice.paid`, `invoice.payment_failed`, `subscription.past_due`).

**Non-functional requirements:**
- **Zero double-billing & zero float drift:** Exactly-once usage metering via idempotent `event_id`s; **100% integer minor-unit math** (cents / micro-cents — never `float`/`double`).
- **High metering throughput:** Sustain **100,000 usage events/sec** across **50,000+ tenants**.
- **Strong tenant isolation & auditability:** Every dollar billed must trace back to immutable line items and raw usage aggregates.
- **High availability on ingestion:** Metering ingestion must never drop billable events even if the billing database is under maintenance.

**Out of scope:** Raw PCI-DSS card vaulting (use PSP payment tokens), global VAT/GST tax-rate maintenance (call Stripe Tax / Avalara), and enterprise CPQ quote-approval UIs.

---

## Step 2 (E): Back-of-the-Envelope Math

Numbers highlight two classic SaaS billing bottlenecks: **event volume** and **month-end thundering herds**.

- **Tenants & subscriptions:** **50,000 active tenants**, **200,000 active subscriptions** (averaging 4 billable meters each).
- **Usage event ingestion:** **100,000 events/sec** → **8.64 billion events/day** (~260 billion events/month).
- **Storage sizing:** 8.64B events × 250 bytes raw JSON ≈ **2.1 TB/day**. Storing raw events in columnar **ClickHouse / S3 Parquet** (10× compression) shrinks this to **~210 GB/day** (~6.3 TB/month). Hourly aggregated rollups in Postgres take only ~50M rows/month (~8 GB)!
- **Dedup state:** Keeping 24 hours of raw `event_id` strings in plain Redis (~60 bytes/key × 8.6B) would cost **> 500 GB RAM**! Instead, shard a **Flink / Kafka Streams RocksDB state store** by `tenant_id` (plus ClickHouse `ReplacingMergeTree` / Postgres unique constraints for late arrivals).
- **Cycle-closing spike (Thundering Herd):** If all 200,000 subscriptions billed on the 1st of the month at `00:00 UTC`, you would slam Postgres and Stripe with 200K invoice closures in one minute! Using **anniversary billing** (billing on each tenant's signup day/hour) smooths load **30×** to ~280 invoices/hour (~0.08/sec).

**Math takeaway:** Separate the **high-throughput streaming metering plane** (Kafka + Flink + ClickHouse) from the **ACID financial billing plane** (PostgreSQL + Outbox + PSP).

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST APIs

| Method & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/usage/events` | `{ events: [{ event_id, tenant_id, metric, qty, ts }] }` | `202 { accepted, deduplicated }` | Idempotent batch ingestion of raw usage events |
| `POST /v1/subscriptions` | `{ tenant_id, plan_id, billing_anchor_ts }` | `201 { subscription_id, status: "ACTIVE" }` | Create tenant subscription with anniversary anchor |
| `PATCH /v1/subscriptions/{id}/plan` | `{ new_plan_id, effective_at, idempotency_key }` | `200 { proration_credit_cents, proration_charge_cents }` | Mid-cycle upgrade/downgrade with exact proration |
| `GET /v1/tenants/{tid}/invoices/{iid}` | None | `200 { invoice_id, status, total_cents, line_items[] }` | Read immutable finalized invoice snapshot |
| `POST /v1/webhooks/psp` | Signed PSP payload (`payment_intent.succeeded/failed`) | `200 { received: true }` | Update invoice status or trigger dunning state |

### High-Level Architecture

```mermaid
flowchart LR
    APP["Tenant Services / API Gateway"] -->|"Batch Usage (event_id)"| ING["Metering Ingestion API"]
    ING --> K["Kafka (usage.raw, key=tenant_id)"]
    K --> FL["Stream Dedup & Rollup Engine (Flink / RocksDB)"]
    FL --> CH[("ClickHouse (Raw Audit + Hourly Meters)")]
    FL --> RD[("Redis Real-Time Spend Alerts")]
    FL --> PG[("PostgreSQL Billing DB (ACID)")]
    SCH["Billing Cycle Scheduler"] --> RATE["Pricing, Proration & Invoice Engine"]
    RATE --> CH
    RATE --> PG
    RATE -->|"Charge (Idempotency-Key)"| PSP["Payment Provider (Stripe / Adyen)"]
    PSP -->|"Signed Callback"| DUN["Dunning & Retry Manager"]
    DUN --> PG
    PG -->|"Transactional Outbox"| WH["Signed Webhook Dispatcher"]
    WH --> CUST["Tenant Webhook Endpoints"]
```

**Flow summary:** Tenant systems emit usage batches carrying a deterministic `event_id` to `Metering Ingestion API`, which validates and writes to Kafka keyed by `tenant_id`. `Flink` deduplicates by `event_id` in local RocksDB state, writes raw audit rows to ClickHouse, and flushes periodic rollups to PostgreSQL. When a subscription's billing period ends (plus a 1-hour late-event grace window), `Billing Cycle Scheduler` triggers `Pricing & Invoice Engine` to calculate exact integer amounts, freeze immutable `invoice_line_items`, charge the PSP idempotently, and hand failures to `Dunning Manager`.

### UML Design

#### Billing & Metering Domain Class Diagram

```mermaid
classDiagram
    class UsageIngestService {
        -KafkaProducer kafka
        +ingestBatch(tenantId, events) IngestAck
    }
    class DeduplicatingAggregator {
        -RocksDBStateStore seenEventIds
        -RollupSink rollupSink
        +processEvent(event) boolean
        +flushHourlyWindow(tenantId, metric) void
    }
    class PricingAndProrationEngine {
        +rateGraduated(qty, tiers) long
        +rateVolume(qty, tiers) long
        +computeProration(oldCents, newCents, elapsedSec, totalSec) ProrationPair
    }
    class InvoiceClosingWorker {
        -BillingRepository db
        -PricingAndProrationEngine pricer
        -PSPClient psp
        +closeBillingPeriod(subscriptionId, periodStart, periodEnd) Invoice
    }
    class DunningManager {
        -List~int~ retryDays
        +onPaymentFailed(invoiceId, declineType, declineCode) DunningAction
    }
    class WebhookDispatcher {
        +signPayload(secret, timestamp, body) String
        +deliverWithBackoff(tenantUrl, event) void
    }
    UsageIngestService --> DeduplicatingAggregator : streams via Kafka
    InvoiceClosingWorker --> PricingAndProrationEngine : prices in integer cents
    InvoiceClosingWorker --> DunningManager : delegates failed charges
    DunningManager --> WebhookDispatcher : emits invoice.payment_failed
```

#### Invoice & Dunning Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Billing period ends (1h late-event grace window)
    DRAFT --> FINALIZED : Line items frozen & hashed (immutable!)
    FINALIZED --> OPEN : Charge submitted to PSP
    OPEN --> PAID : PSP payment succeeded
    OPEN --> PAST_DUE : Soft decline (insufficient_funds)
    OPEN --> ACTION_REQUIRED : Hard decline (stolen_card / expired)
    PAST_DUE --> RETRY_SCHEDULED : Smart Dunning (Day 1, 3, 7, 14)
    RETRY_SCHEDULED --> PAID : Retry succeeded
    RETRY_SCHEDULED --> PAST_DUE : Retry failed (attempts left)
    RETRY_SCHEDULED --> UNCOLLECTIBLE : All retries exhausted -> suspend tenant
    ACTION_REQUIRED --> PAID : Customer updates card & pays
    FINALIZED --> VOID : Issued in error (offset via Credit Note)
```

### Detailed Database & Storage Schema Design

All financial tables live in **PostgreSQL** with strict `tenant_id` scoping, **zero floating-point columns**, and unique constraints that make double-billing structurally impossible.

#### Billing & Metering Entity-Relationship Diagram

```mermaid
erDiagram
    PLANS ||--o{ PRICE_TIERS : "defines"
    PLANS ||--o{ SUBSCRIPTIONS : "subscribed via"
    SUBSCRIPTIONS ||--o{ USAGE_ROLLUPS : "accumulates"
    SUBSCRIPTIONS ||--o{ INVOICES : "billed by"
    INVOICES ||--o{ INVOICE_LINE_ITEMS : "freezes snapshot"
    INVOICES ||--o{ DUNNING_ATTEMPTS : "retries via"

    PLANS {
        uuid plan_id PK
        varchar code UK
        varchar pricing_model
        bigint base_fee_cents
        char currency
        boolean is_active
    }
    PRICE_TIERS {
        uuid tier_id PK
        uuid plan_id FK
        varchar metric_name
        bigint up_to_units
        bigint unit_price_microcents
    }
    SUBSCRIPTIONS {
        uuid subscription_id PK
        uuid tenant_id
        uuid plan_id FK
        varchar status
        timestamp current_period_start
        timestamp current_period_end
    }
    USAGE_ROLLUPS {
        uuid tenant_id PK
        varchar metric_name PK
        timestamp window_start PK
        bigint total_quantity
        timestamp updated_at
    }
    INVOICES {
        uuid invoice_id PK
        uuid tenant_id
        uuid subscription_id FK
        timestamp period_start
        timestamp period_end
        varchar status
        bigint subtotal_cents
        bigint tax_cents
        bigint total_cents
        timestamp finalized_at
    }
    INVOICE_LINE_ITEMS {
        uuid line_item_id PK
        uuid invoice_id FK
        varchar line_type
        varchar description
        bigint quantity
        bigint unit_price_microcents
        bigint amount_cents
        jsonb pricing_snapshot
    }
    DUNNING_ATTEMPTS {
        uuid attempt_id PK
        uuid invoice_id FK
        smallint attempt_no
        varchar decline_type
        varchar psp_error_code
        timestamp next_retry_at
    }
```

#### Relational SQL DDL (PostgreSQL — Strict Integer Minor Units)

```sql
CREATE TABLE plans (
    plan_id        UUID        PRIMARY KEY,
    code           VARCHAR(64) NOT NULL UNIQUE,
    pricing_model  VARCHAR(16) NOT NULL CHECK (pricing_model IN ('FLAT', 'GRADUATED', 'VOLUME')),
    base_fee_cents BIGINT      NOT NULL DEFAULT 0 CHECK (base_fee_cents >= 0),
    currency       CHAR(3)     NOT NULL DEFAULT 'USD',
    is_active      BOOLEAN     NOT NULL DEFAULT TRUE
);

CREATE TABLE price_tiers (
    tier_id               UUID        PRIMARY KEY,
    plan_id               UUID        NOT NULL REFERENCES plans(plan_id),
    metric_name           VARCHAR(64) NOT NULL,
    up_to_units           BIGINT      NULL, -- NULL represents infinity (last tier)
    unit_price_microcents BIGINT      NOT NULL CHECK (unit_price_microcents >= 0) -- 1 cent = 10,000 microcents
);

CREATE INDEX idx_price_tiers_plan_metric
    ON price_tiers (plan_id, metric_name, up_to_units NULLS LAST);

CREATE TABLE subscriptions (
    subscription_id      UUID        PRIMARY KEY,
    tenant_id            UUID        NOT NULL,
    plan_id              UUID        NOT NULL REFERENCES plans(plan_id),
    status               VARCHAR(20) NOT NULL CHECK (status IN ('ACTIVE','PAST_DUE','CANCELED','SUSPENDED')),
    current_period_start TIMESTAMPTZ NOT NULL,
    current_period_end   TIMESTAMPTZ NOT NULL,
    CHECK (current_period_end > current_period_start)
);

-- Powers Billing Cycle Scheduler sweep for due subscriptions
CREATE INDEX idx_subscriptions_due_close
    ON subscriptions (current_period_end, status)
    WHERE status IN ('ACTIVE', 'PAST_DUE');

CREATE TABLE invoices (
    invoice_id      UUID        PRIMARY KEY,
    tenant_id       UUID        NOT NULL,
    subscription_id UUID        NOT NULL REFERENCES subscriptions(subscription_id),
    period_start    TIMESTAMPTZ NOT NULL,
    period_end      TIMESTAMPTZ NOT NULL,
    status          VARCHAR(20) NOT NULL CHECK (status IN ('DRAFT','FINALIZED','OPEN','PAID','PAST_DUE','UNCOLLECTIBLE','VOID')),
    subtotal_cents  BIGINT      NOT NULL,
    tax_cents       BIGINT      NOT NULL DEFAULT 0,
    total_cents     BIGINT      NOT NULL,
    finalized_at    TIMESTAMPTZ NULL,
    -- Structural guard: a subscription can NEVER be double-invoiced for the same cycle!
    CONSTRAINT uq_invoice_sub_period UNIQUE (subscription_id, period_start, period_end)
);

CREATE INDEX idx_invoices_tenant_status
    ON invoices (tenant_id, status, finalized_at DESC);

CREATE TABLE invoice_line_items (
    line_item_id          UUID         PRIMARY KEY,
    invoice_id            UUID         NOT NULL REFERENCES invoices(invoice_id),
    line_type             VARCHAR(24)  NOT NULL CHECK (line_type IN ('BASE_FEE','USAGE','PRORATION_CREDIT','PRORATION_CHARGE')),
    description           VARCHAR(256) NOT NULL,
    quantity              BIGINT       NOT NULL,
    unit_price_microcents BIGINT       NOT NULL,
    amount_cents          BIGINT       NOT NULL, -- Signed integer: negative allowed for PRORATION_CREDIT!
    pricing_snapshot      JSONB        NOT NULL  -- Frozen tier rates at invoice time
);

CREATE TABLE dunning_attempts (
    attempt_id     UUID        PRIMARY KEY,
    invoice_id     UUID        NOT NULL REFERENCES invoices(invoice_id),
    attempt_no     SMALLINT    NOT NULL CHECK (attempt_no >= 1),
    decline_type   VARCHAR(16) NOT NULL CHECK (decline_type IN ('SOFT','HARD')),
    psp_error_code VARCHAR(64) NOT NULL,
    next_retry_at  TIMESTAMPTZ NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (invoice_id, attempt_no)
);
```

#### ClickHouse & Redis Metering Schema

| Store | Table / Key Pattern | Partition / Sort Key | TTL / Retention | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **ClickHouse** | `usage_events_raw` (`ReplacingMergeTree`) | Partition `toYYYYMM(ts)`, Order `(tenant_id, metric, event_id)` | `365d` | Immutable raw event audit log + background dedup safety net |
| **Redis** | `spend_alert:{tenant_id}:{yyyymm}` | `STRING` (running cents estimate) | `35d` | Real-time usage dashboard & soft-cap spend webhook alerts |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. High-Volume Idempotent Usage Ingestion & Late Arrivals

Network retries mean tenant SDKs *will* send the same usage event twice. Every event must carry a client-generated **`event_id`** (e.g., `req_9f81a2c`).
- **Stream deduplication:** Partition Kafka topic `usage.raw` by `tenant_id`. Each Flink worker keeps a local **RocksDB state store** of seen `event_id`s for a 7-day rolling window—checking duplicates in microseconds without hammering Postgres!
- **Late-arriving events:** What if a client's mobile app or batch worker uploads events from `23:58 UTC` fifteen minutes after midnight? Wait a **1-hour grace window** after `current_period_end` before moving an invoice from `DRAFT` → `FINALIZED`. Any event arriving *after* finalization is never silently dropped or hacked onto a closed invoice—instead, roll it cleanly onto the **next cycle's invoice** as a labeled *"Prior-period usage adjustment"*.

### 2. Graduated vs. Volume Pricing & Mid-Cycle Proration (Zero Floats!)

Never store prices or compute bills using IEEE-754 floating-point numbers (`0.1 + 0.2 = 0.30000000000000004`!). Store currency in **integer cents** (e.g., `$19.99 = 1999`) and sub-cent unit rates in **integer micro-cents** (`$0.0005/token = 500 micro-cents`, where `10,000 micro-cents = 1 cent`). Only round once at the **line-item level** using integer half-up or banker's rounding.

Know the exact difference between the two SaaS tier models:
- **Graduated Pricing (like income tax brackets):** First 1,000 calls at `$0.01`, next 4,000 calls at `$0.005`. A customer making 2,000 calls pays `1,000 × $0.01 + 1,000 × $0.005 = $15.00`.
- **Volume Pricing (all units get the bracket rate):** Total usage of 2,000 calls lands in the `1,001–5,000` tier, so **all 2,000 calls** are billed at `$0.005 = $10.00`.
- **Exact Second-Level Proration:** If a tenant on a `$100.00` plan (`10,000 cents`) upgrades to `$300.00` (`30,000 cents`) after exactly `elapsed_sec` of a `total_sec` cycle, create **two explicit line items**:
  1. `PRORATION_CREDIT = -(old_cents * remaining_sec) // total_sec` (unused time on old plan),
  2. `PRORATION_CHARGE = +(new_cents * remaining_sec) // total_sec` (remaining time on new plan).
  Keeping both lines separate makes the customer's invoice crystal clear and auditable!

### 3. Billing-Cycle Closing & Immutable Invoice Snapshots

**Golden rule of billing:** Once an invoice enters `FINALIZED`, **never mutate it**—and never re-compute historical totals from live `plans` or `price_tiers` tables! If product managers raise the Pro plan price next month, last month's PDF and API response must remain bit-for-bit identical.
- Copy `plan.code`, tier rates (`pricing_snapshot` JSONB), quantities, and exact `amount_cents` into `invoice_line_items` inside one Postgres transaction.
- Enforce `UNIQUE (subscription_id, period_start, period_end)` on `invoices` and send `Idempotency-Key: inv_{invoice_id}_att_{n}` to Stripe so worker crashes can never double-charge a customer's card.
- Need to fix a mistake on a finalized invoice? Issue an immutable **Credit Note** referencing the original `invoice_id`—just like real accounting!

### 4. Smart Dunning Retries & Signed Webhooks

Roughly **5–10% of SaaS recurring card charges fail** on the first attempt—most are temporary! Blindly cancelling accounts loses huge revenue.
- **Classify PSP decline codes:**
  - **Soft declines** (`insufficient_funds`, `do_not_honor`, `issuer_unavailable`): Schedule **Smart Dunning** retries on **Day +1, Day +3, Day +7, and Day +14** (ideally timed to the 1st/15th payday mornings) while emailing polite reminders.
  - **Hard declines** (`stolen_card`, `card_expired`, `invalid_account`): **Stop retrying immediately** (retrying hard declines incurs card-network penalty fees!), move invoice to `ACTION_REQUIRED`, and email the customer a 1-click payment-update link.
- **Signed Webhooks:** Publish events via a **Transactional Outbox** (`invoice.finalized`, `invoice.payment_failed`) and attach an `X-Billing-Signature: t={ts},v1={HMAC_SHA256(secret, ts + "." + body)}` header so tenants can verify authenticity and block replay attacks.

---

## Easy way to remember this

Think of SaaS billing as a **utility water meter plus a bank vault**: the **water meter** (Kafka + Flink + ClickHouse) ignores duplicate ticks using serial numbers (`event_id`), the **calculator** counts strictly in whole pennies (zero floats!), the **printed bill** is laminated in plastic at month-end (**immutable invoice snapshot**), and if a check bounces, a polite clerk follows up on payday (**smart dunning**) instead of shutting off the water on day one.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Idempotent Metering + Graduated/Volume Integer Pricing & Mid-Cycle Proration (Zero Floats!)

```python
class MeteringAndPricingEngine:
    MICROCENTS_PER_CENT = 10_000

    def __init__(self):
        self.seen_events = set()
        self.usage = {}  # (tenant_id, metric) -> int total_qty

    def ingest(self, event_id, tenant_id, metric, qty):
        if event_id in self.seen_events:
            return False  # Idempotent dedup!
        self.seen_events.add(event_id)
        key = (tenant_id, metric)
        self.usage[key] = self.usage.get(key, 0) + int(qty)
        return True

    def _micro_to_cents_half_up(self, microcents):
        # Pure integer rounding (zero floats!)
        return (microcents + self.MICROCENTS_PER_CENT // 2) // self.MICROCENTS_PER_CENT

    def rate_graduated(self, qty, tiers):
        """tiers: [(up_to_units_or_None, unit_price_microcents)]"""
        remaining, prev_cap, total_micro = int(qty), 0, 0
        for cap, rate_micro in tiers:
            if remaining <= 0:
                break
            band = remaining if cap is None else min(remaining, cap - prev_cap)
            total_micro += band * rate_micro
            remaining -= band
            prev_cap = cap or prev_cap
        return self._micro_to_cents_half_up(total_micro)

    def rate_volume(self, qty, tiers):
        qty = int(qty)
        for cap, rate_micro in tiers:
            if cap is None or qty <= cap:
                return self._micro_to_cents_half_up(qty * rate_micro)
        return 0

    def compute_proration(self, old_plan_cents, new_plan_cents, elapsed_sec, total_sec):
        rem_sec = total_sec - elapsed_sec
        # Integer arithmetic only: separate credit & charge line items
        credit_cents = -((old_plan_cents * rem_sec + total_sec // 2) // total_sec)
        charge_cents = (new_plan_cents * rem_sec + total_sec // 2) // total_sec
        return credit_cents, charge_cents, credit_cents + charge_cents


eng = MeteringAndPricingEngine()
assert eng.ingest("ev_1", "t1", "api_calls", 1_500) is True
assert eng.ingest("ev_1", "t1", "api_calls", 1_500) is False  # Duplicate retry blocked!
assert eng.ingest("ev_2", "t1", "api_calls", 1_000) is True
total_calls = eng.usage[("t1", "api_calls")]
assert total_calls == 2_500

# Tier 1: 0..1,000 @ $0.01 (10,000 microcents); Tier 2: 1,001..5,000 @ $0.005 (5,000 microcents)
tiers = [(1_000, 10_000), (5_000, 5_000), (None, 2_000)]
grad_cents = eng.rate_graduated(total_calls, tiers)  # 1000*1c + 1500*0.5c = 1750c ($17.50)
vol_cents = eng.rate_volume(total_calls, tiers)      # 2500*0.5c = 1250c ($12.50)
assert grad_cents == 1750 and vol_cents == 1250 and isinstance(grad_cents, int)

# Mid-cycle upgrade: $100 -> $300 exactly 10 days into a 30-day cycle (20 days remaining)
credit, charge, net = eng.compute_proration(10_000, 30_000, 10 * 86400, 30 * 86400)
assert (credit, charge, net) == (-6667, 20000, 13333)  # Net +$133.33 exact integer cents!
print("Lab A PASS: Dedup qty =", total_calls, "| Graduated =", grad_cents, "c | Volume =", vol_cents, "c | Proration net =", net, "c")
```

### Lab B: Immutable Invoice Closing, Smart Dunning Retries & HMAC-SHA256 Webhook Signer

```python
import hashlib
import hmac
import json


class InvoiceAndDunningEngine:
    SOFT_CODES = {"insufficient_funds", "do_not_honor", "issuer_unavailable"}
    RETRY_SCHEDULE_DAYS = [1, 3, 7, 14]

    def __init__(self, webhook_secret):
        self.webhook_secret = webhook_secret.encode()
        self.plan_prices = {"pro": 10_000}  # Mutable catalog price
        self.invoices = {}  # (sub_id, period_key) -> immutable invoice dict

    def close_cycle(self, sub_id, period_key, plan_code, usage_cents):
        key = (sub_id, period_key)
        if key in self.invoices:
            return self.invoices[key], False  # Idempotent cycle close!
        base_cents = self.plan_prices[plan_code]
        # Freeze immutable snapshot of prices and line items
        line_items = (
            {"type": "BASE_FEE", "plan": plan_code, "amount_cents": base_cents},
            {"type": "USAGE", "plan": plan_code, "amount_cents": usage_cents},
        )
        inv = {
            "invoice_id": f"inv_{sub_id}_{period_key}",
            "status": "OPEN",
            "line_items": line_items,
            "total_cents": base_cents + usage_cents,
            "attempts": 0,
            "next_retry_day": None,
        }
        self.invoices[key] = inv
        return inv, True

    def handle_payment_failure(self, inv, psp_code):
        inv["attempts"] += 1
        if psp_code not in self.SOFT_CODES:
            inv["status"] = "ACTION_REQUIRED"  # Hard decline -> stop retrying immediately!
            inv["next_retry_day"] = None
            return "STOP_HARD_DECLINE"
        if inv["attempts"] <= len(self.RETRY_SCHEDULE_DAYS):
            inv["status"] = "RETRY_SCHEDULED"
            inv["next_retry_day"] = self.RETRY_SCHEDULE_DAYS[inv["attempts"] - 1]
            return f"RETRY_DAY_{inv['next_retry_day']}"
        inv["status"] = "UNCOLLECTIBLE"
        inv["next_retry_day"] = None
        return "EXHAUSTED_SUSPEND"

    def sign_webhook(self, timestamp, payload_dict):
        body = json.dumps(payload_dict, sort_keys=True, separators=(",", ":"))
        msg = f"{timestamp}.{body}".encode()
        sig = hmac.new(self.webhook_secret, msg, hashlib.sha256).hexdigest()
        return f"t={timestamp},v1={sig}", body


billing = InvoiceAndDunningEngine("whsec_super_secret")
inv, created = billing.close_cycle("sub_7", "2026-03", "pro", usage_cents=1750)
inv_dup, created_dup = billing.close_cycle("sub_7", "2026-03", "pro", usage_cents=1750)
assert created is True and created_dup is False and inv["total_cents"] == 11_750

# Catalog price increases tomorrow -> finalized invoice snapshot MUST NOT change!
billing.plan_prices["pro"] = 25_000
assert inv["total_cents"] == 11_750 and inv["line_items"][0]["amount_cents"] == 10_000

# Soft decline retries on Day 1, then Day 3; hard decline stops immediately
assert billing.handle_payment_failure(inv, "insufficient_funds") == "RETRY_DAY_1"
assert billing.handle_payment_failure(inv, "insufficient_funds") == "RETRY_DAY_3"
assert billing.handle_payment_failure(inv, "stolen_card") == "STOP_HARD_DECLINE"
assert inv["status"] == "ACTION_REQUIRED" and inv["next_retry_day"] is None

header, body = billing.sign_webhook(1774000000, {"event": "invoice.payment_failed", "invoice_id": inv["invoice_id"]})
assert header.startswith("t=1774000000,v1=") and len(header.split("v1=")[1]) == 64
print("Lab B PASS: Immutable total =", inv["total_cents"], "c | Final status =", inv["status"], "| Signed webhook ok")
```

### 3 quick variations to try

1. **Prepaid Credits & Rollover:** Add a `credit_grants` table (with `expires_at`) and deduct expiring credits first before charging the tenant's credit card at cycle close.
2. **Real-Time Spend Cap Alerts:** Track running estimated spend in Redis (`INCRBY`) and fire a one-time `usage.threshold_80pct` webhook when a tenant crosses 80% of their monthly budget.
3. **Credit Note Refunds:** Implement `issue_credit_note(invoice_id, refund_cents)` that inserts a linked negative adjustment record without mutating the finalized invoice.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a tenant switches plans *three times* inside the same billing month?**  
   Treat a subscription's billing period as an ordered list of **non-overlapping time segments** (`[t0..t1] Plan A`, `[t1..t2] Plan B`, `[t2..t3] Plan C`). Each change closes the active segment and appends a proration credit/charge pair—or in arrears billing, simply sums each segment's exact integer share `(plan_cents * segment_sec) // total_sec`.

2. **How do you handle multi-currency tenants (USD, EUR, JPY) without currency-unit bugs?**  
   Never assume every currency has 2 decimal places! Japanese Yen (`JPY`) has **0 decimals** (`¥500 = 500`), while Kuwaiti Dinar (`KWD`) has **3 decimals**. Store `currency` alongside `amount_minor_units` and consult an ISO-4217 exponent lookup table only when formatting display strings or calling PSP APIs.

3. **How do you prevent a noisy whale tenant (sending 50,000 events/sec) from delaying metering for 49,999 other tenants?**  
   Apply **per-tenant rate limits & Kafka quota isolation**, partition Kafka cleanly with enough partitions (or dedicate an isolated topic/consumer pool for top-1% enterprise tenants), and use ClickHouse tenant-aware ingestion buffers so one tenant's backlog never stalls another tenant's invoice closure.

4. **How do you guarantee the billing database stays 100% reconciled with Stripe / Adyen payouts?**  
   Back every finalized invoice, payment, refund, and credit note with an **immutable double-entry ledger** (Practice 16: Accounts Receivable vs. Revenue vs. Cash Clearing) and run a daily **3-way reconciliation job** comparing our Postgres ledger, PSP settlement reports, and bank deposits—flagging even a 1-cent discrepancy immediately.

5. **What if a customer's webhook endpoint is down for 6 hours when `invoice.payment_failed` fires?**  
   Never block the billing worker! Persist webhook deliveries in an `outbox_webhooks` table and dispatch asynchronously with **exponential backoff + jitter** over 72 hours (e.g., 1m, 5m, 30m, 2h, 6h...), include a stable `event_id` so the tenant can deduplicate retries, and expose a self-serve webhook replay API in the dashboard.

---

## 30-second chapter cheat sheet

- **Two-plane architecture:** Stream **100K usage events/sec** through **Kafka + Flink (RocksDB `event_id` dedup) + ClickHouse**, while keeping subscriptions, invoices, and dunning strictly **ACID in PostgreSQL**.
- **Exact money math:** **Zero floating-point numbers**—store totals in integer cents (`BIGINT`) and sub-cent usage rates in **integer micro-cents**, with second-level proration split into explicit credit + charge lines.
- **Zero double-billing:** Combine **anniversary billing** (avoids month-end thundering herds), **`UNIQUE (subscription_id, period_start, period_end)`**, **immutable `invoice_line_items` snapshots**, and PSP `Idempotency-Key`s.
- **Revenue recovery:** Run **Smart Dunning** (retry soft declines on Day 1/3/7/14; halt immediately on hard declines) and deliver **HMAC-SHA256 signed webhooks** via a transactional outbox.

**Next chapter — Practice 44 — Design a Stock Exchange & Low-Latency Order Matching Engine.**

---

## Technical References

- [Stripe Documentation: Usage-Based Billing & Metering Architecture](https://docs.stripe.com/billing/subscriptions/usage-based)
- [Stripe Documentation: Prorations for Mid-Cycle Subscription Changes](https://docs.stripe.com/billing/subscriptions/prorations)
- [Stripe Documentation: Smart Retries & Revenue Recovery (Dunning)](https://docs.stripe.com/billing/revenue-recovery/smart-retries)
- [Martin Fowler: Patterns of Enterprise Application Architecture — Money Pattern](https://martinfowler.com/eaaCatalog/money.html)
- [Stripe Engineering: Idempotent Requests & Webhook Signature Verification](https://docs.stripe.com/webhooks/signatures)
