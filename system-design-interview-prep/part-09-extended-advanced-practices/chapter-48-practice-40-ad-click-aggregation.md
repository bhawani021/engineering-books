# Chapter 48 — Practice 40 — Design a Real-Time Ad Click Aggregation & Billing Pipeline

*System Design Interview Preparation: From Zero to Offer · Part 9 — Extended Advanced Practice Projects (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 48 of 60 · Practice 40 of 50 (Level 3 — Advanced) · Previously: Distributed Log Aggregation & Search Platform · Now: Real-Time Ad Click Aggregation & Billing Pipeline · Next: Distributed Message Broker & Event Streaming Platform  
> **One-sentence big idea:** Stream signed clicks through **Kafka → Apache Flink** using **event-time 1-minute tumbling windows, watermarks, exact `click_id` deduplication, and checkpointed idempotent upserts** for `< 5s` live dashboards—while reconciling **immutable S3 raw logs** via batch jobs for 100% penny-accurate advertiser billing.

---

## Step 1 (R): Clarifying Requirements

Ad clicks are literally money. If you double-count clicks, advertisers sue for overbilling; if you drop clicks, your ad platform loses millions in revenue. And advertisers still want to see live campaign charts update every minute!

**Functional requirements:**
- **Capture & redirect clicks:** When a user clicks an ad, record the event durably and redirect the browser to the advertiser's landing page immediately.
- **Real-time click aggregation:** Aggregate valid clicks per `ad_id` (and `campaign_id`, `country`) in **1-minute tumbling windows**, plus power **"Top-K most-clicked ads"** over the last M minutes.
- **Click-fraud & bot deduplication:** Drop duplicate clicks (accidental double-taps, network retries, replay attacks) and filter obvious bot bursts before billing.
- **Exact advertiser billing:** Produce auditable, penny-accurate hourly/monthly invoices that reconcile late-arriving clicks and post-hoc fraud investigations.

**Non-functional requirements:**
- **Fast user redirect:** `< 50 ms` p99 on the click-redirect endpoint (never block the user on analytics!).
- **Low dashboard freshness:** Live metrics visible within **5–15 seconds**; dashboard queries `< 300 ms` p99.
- **Zero double-billing (Exactly-Once Semantics):** Worker crashes, Kafka replays, or sink retries must **never** double-count a billable click.
- **High durability & auditability:** Retain immutable raw click logs for at least 90–365 days for advertiser dispute audits.

**Out of scope:** Ad auction / RTB bidding engine, ad-ranking ML models, impression viewability tracking, and credit-card payment processing.

---

## Step 2 (E): Back-of-the-Envelope Math

This is a classic **high-throughput stateful stream-processing** problem:

- **Click volume:** **1 billion ad clicks/day** ≈ **12,000 clicks/sec** average; peak holiday/Super Bowl traffic (5×) ≈ **60,000 clicks/sec**.
- **Active ads:** **10 million active ads** across 500,000 advertisers (power-law skew: top 1% viral ads get 40% of all clicks!).
- **Raw click event size:** `~250 bytes` JSON/Avro (`click_id, ad_id, advertiser_id, user_hash, ip, country, bid_cents, event_ts, hmac_sig`).
  - Raw ingest throughput: `60,000/sec × 250 B` = **15 MB/sec** peak (~**250 GB/day**, **~90 TB/year** uncompressed; **~18 TB/year** in S3 Parquet!).
- **Deduplication state RAM/SSD (RocksDB):** Keep a **15-minute exact `click_id` dedup window**:
  - `60,000 clicks/sec × 900 sec = 54 million keys`.
  - `54M × 32 bytes ≈ 1.7 GB` total state across the Flink cluster—tiny for distributed RocksDB!
- **Aggregated 1-minute rows:** Suppose 2M ads receive clicks in a given minute → `2M rows/min × 1,440 min/day ≈ 2.8B rows/day`, easily handled by a small **ClickHouse / Apache Pinot** cluster.

**Math takeaway:** Raw throughput (15 MB/sec) is easy for Kafka. The real engineering challenge is **stateful accuracy under disorder, duplicates, fraud, and crashes**—not raw disk space.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core Capture, Analytics & Billing APIs

| Method & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `GET /v1/click` | `?token=<signed_click_payload>` | `302 Found` (`Location: landing_url`) | Verify HMAC signature, emit raw click to Kafka, redirect fast |
| `GET /v1/ads/{ad_id}/metrics` | `?start_ts=...&end_ts=...&granularity=1m` | `200 { series: [{ window, clicks, spend_cents }] }` | Live advertiser dashboard time-series |
| `GET /v1/advertisers/{aid}/top-ads` | `?last_minutes=10&limit=20` | `200 { top_ads[] }` | Live Top-K performing ads |
| `GET /v1/billing/invoices/{aid}/{ym}` | None | `200 { billed_clicks, amount_cents, audit_hash }` | Reconciled, immutable monthly billing statement |

### High-Level Architecture (Lambda / Reconciled Streaming)

```mermaid
flowchart LR
    USR["User Browser"] -->|GET /v1/click?token=...| RED["Click Redirector (HMAC Verify + 302)"]
    RED -->|Async Produce| K["Kafka (ad.clicks.raw, Partitioned by ad_id)"]

    subgraph SpeedLayer["Real-Time Speed Layer (Apache Flink)"]
        DEDUP["Exact Dedup (click_id) & Bot Velocity Filter"]
        WIN["1-Min Tumbling Window + Watermarks (RocksDB State)"]
        LATE["Late Clicks Side Output"]
    end

    K --> DEDUP --> WIN
    WIN -->|Idempotent UPSERT| OLAP[("ClickHouse / Pinot (Live Dashboard)")]
    WIN -->|Post-Watermark| LATE --> K_LATE["Kafka (ad.clicks.late)"]
    WIN -.->|Chandy-Lamport Snapshots| CHK[("S3 Flink Checkpoints")]

    subgraph BatchLayer["Auditable Batch Billing Layer"]
        S3[("S3 Immutable Raw Clicks (Parquet)")]
        SPK["Hourly/Daily Spark Reconciliation + Deep Fraud Job"]
        PG[("PostgreSQL Billing Ledger")]
    end

    K -->|Kafka Connect| S3
    K_LATE --> S3
    S3 --> SPK --> PG
    SPK -->|Correct Late/Fraud Deltas| OLAP

    ADV["Advertiser Dashboard & Billing UI"] --> OLAP
    ADV --> PG
```

**Dual-path design:** When a user clicks an ad, `Click Redirector` validates the short-lived HMAC-signed token (minted when the ad impression was served), redirects the user in `< 20 ms`, and publishes the raw event to **Kafka**. From Kafka, two independent consumers read the exact same stream:
1. **Speed Layer (Apache Flink):** Deduplicates `click_id`s, blocks obvious bot velocity spikes, aggregates valid clicks into **1-minute event-time tumbling windows**, and writes **idempotent upserts** to `ClickHouse` for the live dashboard.
2. **Batch Billing Layer (S3 + Spark → PostgreSQL):** Archives every raw click immutably to **S3 Parquet**. Hourly and nightly batch jobs re-run full dedup, include late-arriving mobile clicks, apply heavy offline ML fraud detection, write the official **Billing Ledger** in Postgres, and backfill any delta corrections into ClickHouse.

### UML Design

#### Stream Aggregation & Billing Reconciliation Class Diagram

```mermaid
classDiagram
    class ClickRedirector {
        -bytes hmacSecret
        -KafkaProducer producer
        +handleClick(signedToken, clientIp, ua) HttpRedirect
    }
    class FraudAndDedupFilter {
        -RocksDBStore seenClickIds
        -RocksDBStore ipVelocityCounters
        +isValidBillableClick(event) FilterDecision
    }
    class TumblingWindowAggregator {
        -int windowSizeSec
        -int allowedLatenessSec
        -long currentWatermarkMs
        +onClickEvent(event) List~WindowAggregate~
        +advanceWatermark(maxEventTsMs) List~WindowAggregate~
    }
    class CheckpointManager {
        -S3Client checkpointStore
        +snapshotOperatorState(checkpointId) void
        +restoreFromLatestCheckpoint() void
    }
    class BillingReconciliationJob {
        -ParquetReader rawClickLake
        -BillingLedgerRepo ledger
        +reconcileHour(hourBucket) ReconciliationReport
    }
    ClickRedirector --> FraudAndDedupFilter : streams via Kafka
    FraudAndDedupFilter --> TumblingWindowAggregator : emits clean clicks
    TumblingWindowAggregator --> CheckpointManager : snapshots RocksDB state
    BillingReconciliationJob --> TumblingWindowAggregator : reconciles deltas vs truth
```

#### Event-Time Watermark & Idempotent Upsert Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User Mobile
    participant R as Click Redirector
    participant K as Kafka (ad.clicks.raw)
    participant F as Flink (Dedup + 1m Window)
    participant CH as ClickHouse (OLAP)
    participant S3 as S3 Raw + Batch Billing

    U->>R: GET /v1/click?token=sig_abc (event_ts=12:00:50)
    R-->>U: 302 Redirect to advertiser.com (15 ms)
    R->>K: Produce click_id=c1, ad_id=42, ts=12:00:50
    K->>F: Deliver c1 (not in seenClickIds -> accept!)
    K->>S3: Append immutable raw Parquet record
    Note over F: Event at 12:03:05 arrives -> Watermark advances to 12:01:05
    F->>F: Close [12:00, 12:01) window (count=184, spend=$92.00)
    F->>CH: UPSERT (ad_id=42, win=12:00, ver=1, clicks=184)
    Note over U,F: Offline subway click c9 (ts=12:00:40) arrives at 12:05:00!
    F->>S3: Route c9 to Late-Events Side Output (past watermark)
    S3->>CH: Hourly Reconciliation UPSERT (ad_id=42, win=12:00, ver=2, clicks=185)
```

### Detailed Database & Storage Schema Design

Separate the **high-ingest OLAP serving store (ClickHouse)** for live dashboards from the **ACID Billing Ledger (PostgreSQL)** for invoices and audits.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    AD_CLICK_AGG_1M ||--o{ BILLING_RECONCILED_HOURLY : "rolled up & audited into"
    ADVERTISER_INVOICES ||--o{ BILLING_RECONCILED_HOURLY : "billed by"

    AD_CLICK_AGG_1M {
        bigint advertiser_id PK
        bigint ad_id PK
        timestamp window_start PK
        varchar country PK
        bigint valid_clicks
        bigint filtered_fraud_clicks
        bigint spend_cents
        bigint version
    }
    BILLING_RECONCILED_HOURLY {
        bigint advertiser_id PK
        bigint ad_id PK
        timestamp hour_bucket PK
        bigint stream_clicks
        bigint batch_truth_clicks
        bigint billed_spend_cents
        timestamp reconciled_at
    }
    ADVERTISER_INVOICES {
        bigint invoice_id PK
        bigint advertiser_id
        char billing_month
        bigint total_billed_clicks
        bigint total_amount_cents
        varchar status
    }
```

#### OLAP Serving DDL (ClickHouse — Idempotent `ReplacingMergeTree`)

```sql
-- ReplacingMergeTree(version) makes Flink retries AND later batch reconciliation
-- 100% idempotent: writing the same (advertiser_id, ad_id, window_start, country)
-- with an equal or higher version safely overwrites without double-counting!
CREATE TABLE ad_click_agg_1m (
    advertiser_id         UInt64,
    ad_id                 UInt64,
    window_start          DateTime,          -- Truncated to exact 1-minute boundary
    country               LowCardinality(String),
    valid_clicks          UInt64,
    filtered_fraud_clicks UInt64,
    spend_cents           UInt64,
    version               UInt64             -- 1 = Flink speed layer, 2+ = Batch truth
) ENGINE = ReplacingMergeTree(version)
PARTITION BY toYYYYMM(window_start)
ORDER BY (advertiser_id, ad_id, window_start, country)
TTL window_start + INTERVAL 90 DAY;
```

#### Relational SQL DDL (PostgreSQL — Exact Financial Billing Ledger)

```sql
CREATE TABLE billing_reconciled_hourly (
    advertiser_id      BIGINT      NOT NULL,
    ad_id              BIGINT      NOT NULL,
    hour_bucket        TIMESTAMPTZ NOT NULL,
    stream_clicks      BIGINT      NOT NULL CHECK (stream_clicks >= 0),
    batch_truth_clicks BIGINT      NOT NULL CHECK (batch_truth_clicks >= 0),
    billed_spend_cents BIGINT      NOT NULL CHECK (billed_spend_cents >= 0),
    reconciled_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (advertiser_id, ad_id, hour_bucket)
);

CREATE TABLE advertiser_invoices (
    invoice_id          BIGINT      PRIMARY KEY,
    advertiser_id       BIGINT      NOT NULL,
    billing_month       CHAR(7)     NOT NULL, -- e.g. '2026-12'
    total_billed_clicks BIGINT      NOT NULL CHECK (total_billed_clicks >= 0),
    total_amount_cents  BIGINT      NOT NULL CHECK (total_amount_cents >= 0),
    status              VARCHAR(16) NOT NULL CHECK (status IN ('DRAFT', 'FINALIZED', 'PAID')),
    CONSTRAINT uq_advertiser_month UNIQUE (advertiser_id, billing_month)
);

CREATE INDEX idx_invoices_advertiser_month
    ON advertiser_invoices (advertiser_id, billing_month DESC);
```

#### Kafka & Flink State Key Schemas

| Component | Key / Partition Layout | TTL / Retention | Purpose |
| :--- | :--- | :--- | :--- |
| **Kafka `ad.clicks.raw`** | Key=`ad_id` (or `ad_id:salt` for viral hot ads) | `7 days` | Guarantees all clicks for an ad hit the same Flink subtask |
| **Flink Dedup State** | RocksDB key=`click_id` → `1` | `15 min` TTL | O(1) exact double-click & replay deduplication |
| **Flink Velocity State** | RocksDB key=`ip_hash:ad_id` → rolling count | `60 sec` TTL | Flags click-farm / botnet bursts (`> 5 clicks/min` from one IP) |
| **S3 Immutable Lake** | `s3://ad-clicks-raw/dt={yyyy-mm-dd}/hr={hh}/part.parquet` | `365 days` | Auditable single source of truth for invoices & disputes |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Tumbling 1-Minute Windows & Watermarks for Late-Arriving Clicks

Never aggregate clicks by **processing time** (when the server received the packet)—if a Kafka consumer pauses for 3 minutes, clicks from 12:00 would wrongly show up in the 12:03 bucket! Always group by **event time** (the timestamp signed into the ad click token).

But how does Flink know when the `[12:00, 12:01)` window is finished if phones on spotty cellular networks deliver clicks 45 seconds late? **Watermarks!**
- Maintain a **Watermark** = `max_seen_event_ts - allowed_lateness` (for example, `2 minutes`).
- When the watermark crosses `12:01:00`, Flink closes `[12:00, 12:01)` and flushes the final aggregate to ClickHouse.
- What if a commuter's phone emerges from a subway tunnel **10 minutes later**? That click is past the watermark, so Flink doesn't drop it or keep windows in RAM forever—it routes the straggler to a **Late-Events Side Output** so the hourly reconciliation job folds it into exact billing.

### 2. Click-Fraud & Bot Deduplication (Two-Tier Defense)

Ad click fraud costs billions every year. Defend at two speeds:
1. **Real-Time Stream Defense (Flink, `< 50 ms`):**
   - **Signed Impression Tokens:** Every ad render generates a unique `click_id` signed with HMAC-SHA256 + timestamp. Forged URLs or expired tokens (`> 30 min`) are rejected immediately at the redirector.
   - **Exact `click_id` Deduplication:** Store seen `click_id`s in Flink's RocksDB state (15-min TTL) so accidental double-clicks or retry loops are counted **exactly once**.
   - **IP / Device Velocity Rules:** If one IP or browser fingerprint clicks the same ad `> 5 times` in 60 seconds—or clicks 100 ms after impression (inhuman speed)—tag it `FRAUD` and exclude it from `spend_cents`.
2. **Offline Deep Fraud ML (Hourly Batch):** Run graph analysis across millions of clicks to catch distributed botnets rotating residential IPs, then credit back fraudulent spend before finalizing the monthly invoice.

### 3. Lambda vs. Kappa Reconciliation (Live Dashboard vs. Exact Billing)

Should you use **Kappa** (one streaming pipeline for everything) or **Lambda** (Speed layer + Batch reconciliation layer)?
- **Pure Kappa** is simpler to maintain (one codebase), and works well if you can replay Kafka for 30 days whenever fraud logic changes.
- **Reconciled Lambda** wins in ad billing! Advertisers forgive a live dashboard being off by `0.2%` for 10 minutes because of subway late clicks or newly discovered botnets—they **never** forgive an inaccurate monthly bill. By treating **immutable S3 raw Parquet logs** as the financial truth, hourly Spark jobs cleanly merge late arrivals + offline ML fraud lists, write exact invoices to PostgreSQL, and publish `version = 2` correction rows to ClickHouse (`ReplacingMergeTree`).

### 4. Checkpointing, Hot-Key Skew & Exactly-Once Sink Writes

What happens if a Flink worker crashes halfway through writing a 1-minute window?
- **Chandy-Lamport Checkpointing:** Every 30 seconds, Flink injects lightweight **checkpoint barriers** into the Kafka stream. Each operator snapshots its RocksDB state + Kafka offsets asynchronously to S3—guaranteeing exact state recovery on crash without pausing ingestion.
- **Idempotent Upsert Sinks (No Double-Billing):** Even with checkpoints, a network timeout right after a sink write can cause a retry. Never execute `UPDATE SET clicks = clicks + 50` (not idempotent—a retry adds 100!). Instead, write the **complete window total** via an **idempotent UPSERT** keyed by `(advertiser_id, ad_id, window_start, country)` with monotonic `version`. Retrying the exact same upsert 10 times produces the exact same dollar total!
- **Handling Viral Hot Ads (Two-Stage Aggregation):** If one Super Bowl ad gets 30,000 clicks/sec, keying straight by `ad_id` overloads a single Flink partition. Fix it with **salted two-stage aggregation**: Stage 1 keys by `(ad_id, hash(click_id) % 16)` to sum partial counts across 16 workers, and Stage 2 sums those 16 tiny numbers into the final `ad_id` window!

---

## Easy way to remember this

Think of an **airport cash register plus a nightly bank audit**. Every ticket scan gets a stamped serial number (**Signed `click_id` Dedup**), rings up on the live 1-minute scoreboard as soon as the 2-minute late-passenger buffer closes (**Tumbling Window + Watermark**), overwrites the exact minute total so re-printing a receipt never double-charges (**Idempotent UPSERT**), and gets cross-checked against the locked paper tape vault every night (**S3 Batch Billing Reconciliation**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Event-Time 1-Minute Tumbling Window Aggregator with Watermarks & Idempotent Upserts

```python
from collections import defaultdict


class TumblingWindowAggregator:
    def __init__(self, window_sec=60, allowed_lateness_sec=30):
        self.window_sec = window_sec
        self.allowed_lateness_sec = allowed_lateness_sec
        self.max_event_ts = 0
        self.watermark = 0
        self.open_windows = defaultdict(lambda: {"clicks": 0, "spend_cents": 0})
        self.late_side_output = []
        self.olap_sink = {}  # Idempotent UPSERT table: (ad_id, win_start) -> (ver, clicks, spend)

    def ingest(self, ad_id, event_ts, bid_cents):
        win_start = (event_ts // self.window_sec) * self.window_sec
        win_end = win_start + self.window_sec
        # Route stragglers past watermark to late-events side output
        if win_end <= self.watermark:
            self.late_side_output.append((ad_id, win_start, bid_cents))
            return "LATE_SIDE_OUTPUT"

        bucket = self.open_windows[(ad_id, win_start)]
        bucket["clicks"] += 1
        bucket["spend_cents"] += bid_cents

        if event_ts > self.max_event_ts:
            self.max_event_ts = event_ts
            self.watermark = max(0, self.max_event_ts - self.allowed_lateness_sec)
        self._flush_closed_windows()
        return "ACCEPTED"

    def _flush_closed_windows(self):
        closed = [k for k in self.open_windows if k[1] + self.window_sec <= self.watermark]
        for key in closed:
            stats = self.open_windows.pop(key)
            self.upsert_sink(key[0], key[1], version=1, clicks=stats["clicks"], spend=stats["spend_cents"])

    def upsert_sink(self, ad_id, win_start, version, clicks, spend):
        cur = self.olap_sink.get((ad_id, win_start))
        if cur is None or version >= cur["version"]:
            self.olap_sink[(ad_id, win_start)] = {"version": version, "clicks": clicks, "spend": spend}


agg = TumblingWindowAggregator(window_sec=60, allowed_lateness_sec=30)
assert agg.ingest("ad_42", event_ts=10, bid_cents=50) == "ACCEPTED"   # Window [0, 60)
assert agg.ingest("ad_42", event_ts=55, bid_cents=50) == "ACCEPTED"   # Window [0, 60)
assert agg.ingest("ad_42", event_ts=40, bid_cents=50) == "ACCEPTED"   # Out-of-order, still before watermark!
assert agg.ingest("ad_42", event_ts=95, bid_cents=50) == "ACCEPTED"   # Watermark -> 65 -> closes [0, 60)!
assert agg.olap_sink[("ad_42", 0)] == {"version": 1, "clicks": 3, "spend": 150}

# Simulate idempotent sink retry on crash -> count stays 3 (zero double-billing!)
agg.upsert_sink("ad_42", 0, version=1, clicks=3, spend=150)
assert agg.olap_sink[("ad_42", 0)]["clicks"] == 3

# Very late subway click for [0, 60) goes safely to late side output
assert agg.ingest("ad_42", event_ts=20, bid_cents=50) == "LATE_SIDE_OUTPUT"
assert len(agg.late_side_output) == 1
print("Lab A PASS: Closed [0,60) =", agg.olap_sink[("ad_42", 0)], "| Late stragglers =", len(agg.late_side_output))
```

### Lab B: Exact `click_id` Deduplication, Bot Velocity Filter & Batch Billing Reconciliation

```python
from collections import defaultdict


class AdClickBillingPipeline:
    def __init__(self, ip_limit_per_ad=2):
        self.ip_limit_per_ad = ip_limit_per_ad
        self.seen_click_ids = set()
        self.ip_ad_counts = defaultdict(int)
        self.speed_counts = defaultdict(int)
        self.raw_s3_lake = []

    def process_stream(self, event):
        self.raw_s3_lake.append(event)  # Immutable raw audit log
        cid, ad_id, ip = event["click_id"], event["ad_id"], event["ip"]
        if cid in self.seen_click_ids:
            return "DUPLICATE"
        self.seen_click_ids.add(cid)
        self.ip_ad_counts[(ip, ad_id)] += 1
        if self.ip_ad_counts[(ip, ad_id)] > self.ip_limit_per_ad:
            return "FRAUD_VELOCITY"
        self.speed_counts[ad_id] += 1
        return "VALID"

    def batch_reconcile(self, offline_fraud_ips, late_events):
        # Recompute exact auditable billing truth from immutable S3 raw + late logs
        deduped = {}
        for ev in self.raw_s3_lake + late_events:
            deduped[ev["click_id"]] = ev
        truth_clicks, truth_cents = defaultdict(int), defaultdict(int)
        ip_seen = defaultdict(int)
        for ev in deduped.values():
            if ev["ip"] in offline_fraud_ips:
                continue
            ip_seen[(ev["ip"], ev["ad_id"])] += 1
            if ip_seen[(ev["ip"], ev["ad_id"])] > self.ip_limit_per_ad:
                continue
            truth_clicks[ev["ad_id"]] += 1
            truth_cents[ev["ad_id"]] += ev["bid_cents"]
        return dict(truth_clicks), dict(truth_cents)


pipe = AdClickBillingPipeline(ip_limit_per_ad=2)
stream = [
    {"click_id": "c1", "ad_id": "ad_7", "ip": "1.1.1.1", "bid_cents": 100},
    {"click_id": "c1", "ad_id": "ad_7", "ip": "1.1.1.1", "bid_cents": 100},  # Replay duplicate
    {"click_id": "c2", "ad_id": "ad_7", "ip": "1.1.1.1", "bid_cents": 100},
    {"click_id": "c3", "ad_id": "ad_7", "ip": "1.1.1.1", "bid_cents": 100},  # 3rd from same IP -> fraud!
    {"click_id": "c4", "ad_id": "ad_7", "ip": "9.9.9.9", "bid_cents": 100},  # Later caught by offline ML
]
outcomes = [pipe.process_stream(e) for e in stream]
assert outcomes == ["VALID", "DUPLICATE", "VALID", "FRAUD_VELOCITY", "VALID"]
assert pipe.speed_counts["ad_7"] == 3  # Speed layer saw 3 valid clicks

# Nightly reconciliation removes offline bot IP 9.9.9.9 & adds 1 valid late mobile click
late = [{"click_id": "c5", "ad_id": "ad_7", "ip": "2.2.2.2", "bid_cents": 100}]
truth_clicks, truth_cents = pipe.batch_reconcile(offline_fraud_ips={"9.9.9.9"}, late_events=late)
assert truth_clicks == {"ad_7": 3} and truth_cents == {"ad_7": 300}
print("Lab B PASS: Stream outcomes =", outcomes, "| Reconciled exact billing =", truth_cents, "cents")
```

### 3 quick variations to try

1. **Salted two-stage hot-ad aggregation:** Split a viral ad's clicks across 8 salted keys `(ad_id, hash(click_id) % 8)` in Stage 1 and merge them in Stage 2 to verify identical totals with 8× lower skew.
2. **Sliding Top-K leaderboard:** Track the top 5 clicked ads over the last 5 tumbling 1-minute windows using a min-heap (`heapq.nlargest`).
3. **Budget pacing kill-switch:** Emit a `PAUSE_AD` event to Kafka as soon as an ad's real-time `spend_cents` crosses its daily budget cap to stop overspending within seconds.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if an ad goes viral during the Super Bowl and sends 40,000 clicks/sec to a single Kafka partition (`key = ad_id`)?**  
   A single Flink subtask handling one `ad_id` becomes a hot-key bottleneck! Solve it with **two-stage salted aggregation**: append a random salt `0..15` to hot ad keys (`ad_id:salt`) so 16 parallel workers compute partial 1-minute counts, then a lightweight second stage sums those 16 partial totals per minute into the final `ad_id` row.

2. **How do you prevent a malicious script from forging fake `GET /v1/click?ad_id=42` requests to drain a competitor's ad budget?**  
   Never accept raw `ad_id` parameters! When the Ad Server renders an impression, it mints a unique `click_id` + `impression_ts` + `bid_cents` signed with a rotating **HMAC-SHA256** secret. The `Click Redirector` rejects any tampered, expired (`> 30 min`), or missing-signature token before it ever enters Kafka.

3. **How do you compute "Top 100 most-clicked ads in the last 10 minutes" in under 100 ms?**  
   Don't scan raw clicks! Every minute, Flink emits the closed 1-minute aggregates into ClickHouse (or a second lightweight Flink sliding-window operator) that merges only the last 10 pre-aggregated 1-minute buckets per ad—or maintains a rolling **Redis Sorted Set (`ZSET`)** updated every 60 seconds.

4. **If the advertiser pauses their campaign at 12:00:00, what about users who loaded the page at 11:59:50 and click at 12:00:15?**  
   Honor valid signed impression tokens within a short grace window (e.g., 15–30 minutes) so users still reach the landing page smoothly, while **budget pacing** absorbs tiny tail clicks using a built-in ~1% overdelivery buffer (or absorbs clicks beyond the hard daily cap as non-billable platform goodwill so advertisers are never overcharged).

5. **Why is `ReplacingMergeTree` (or Postgres `ON CONFLICT DO UPDATE`) safer than Kafka exactly-once transactions alone?**  
   End-to-end two-phase commit (2PC) across external OLAP databases is slow and fragile under partial network partitions. Combining **Flink checkpointing** with **deterministic composite keys + idempotent UPSERTs** (`(advertiser_id, ad_id, window_start, version)`) gives practical **effective-once** billing accuracy at 10× higher throughput.

---

## 30-second chapter cheat sheet

- **Fast capture:** Verify HMAC-signed click token, return `302 Redirect` in `< 50 ms`, and emit raw events asynchronously to **Kafka**.
- **Accurate stream windows:** Aggregate in **Apache Flink** using **event-time 1-minute tumbling windows + watermarks**, routing post-watermark stragglers to a **late-events side output** instead of dropping them.
- **Zero double-billing:** Deduplicate exact `click_id`s in RocksDB, block IP velocity bots, checkpoint state with **Chandy-Lamport snapshots**, and write full window totals via **idempotent UPSERTs** (`ReplacingMergeTree`).
- **Auditable invoices:** Reconcile **immutable S3 raw Parquet logs** hourly/nightly with offline ML fraud checks into a **PostgreSQL Billing Ledger** and backfill deltas to the live dashboard.

**Next chapter — Practice 41 — Design a Distributed Message Broker & Event Streaming Platform (Kafka).**

---

## Technical References

- [Apache Flink Documentation: Event Time, Watermarks & Late Data](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/)
- [Apache Flink Documentation: Checkpointing & Fault Tolerance (Chandy-Lamport)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/checkpointing/)
- [ClickHouse Documentation: ReplacingMergeTree for Idempotent Upserts](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/replacingmergetree)
- [Google Research: The Dataflow Model (Streaming Watermarks & Windowing)](https://research.google/pubs/the-dataflow-model-a-practical-approach-to-balancing-correctness-latency-and-cost-in-massive-scale-unbounded-out-of-order-data-processing/)
- [Jay Kreps: Questioning the Lambda Architecture (Lambda vs. Kappa)](https://www.oreilly.com/radar/questioning-the-lambda-architecture/)
