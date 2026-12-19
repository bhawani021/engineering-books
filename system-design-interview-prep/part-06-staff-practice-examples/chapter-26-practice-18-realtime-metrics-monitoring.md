# Chapter 26 — Practice 18 — Design a Real-Time Metrics & Monitoring System (Datadog / Prometheus)

*System Design Interview Preparation: From Zero to Offer · Part 6 — Staff-Level Practice Examples (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 26 of 60 · Practice 18 of 50 (Level 4 — Staff) · Previously: E-Commerce Flash Sale & Inventory Platform · Now: Real-Time Metrics & Monitoring System · Next: Collaborative Document Editor  
> **One-sentence big idea:** Ingest tens of millions of numeric metrics per second cheaply by buffering into a time-partitioned TSDB with Gorilla delta-of-delta compression, rolling up raw data (`1s → 1m → 1h`) for 1-year retention, blocking high-cardinality tag explosions, and deduplicating noisy alerts.

---

## Step 1 (R): Clarifying Requirements

Monitoring systems have an unusual traffic pattern: **massive, non-stop writes** from every server on earth, paired with **relatively small, range-based reads** for dashboards and alerts. Even more important: your monitoring system MUST stay alive *especially* when production is on fire!

**Functional requirements:**
- **Ingest time-series metrics:** Collect numeric metrics (CPU %, p99 latency, HTTP 5xx count) with labels/tags (e.g., `service="checkout"`, `region="us-east"`).
- **Real-time dashboard queries:** Render line charts and aggregations (`sum`, `avg`, `p99`) over recent minutes or the past 12 months.
- **Automated alerting:** Evaluate threshold rules (e.g., `error_rate > 5% for 5m`) and send deduplicated alerts to PagerDuty or Slack.
- **Long-term retention:** Keep high-resolution data for days and downsampled trends for 1+ year cheaply.

**Non-functional requirements:**
- **Extreme write throughput:** Handle **10M+ data points per second** with low ingestion lag (< 5 seconds).
- **High availability (AP over CP):** Losing 1 out of 1,000 CPU ticks during a partition is totally fine; crashing the monitoring system during an outage is unacceptable.
- **Fast dashboard reads:** Queries over the last hour should finish in **< 500 ms**; 1-year queries in **< 2 seconds**.
- **Cost efficiency:** Raw uncompressed metrics would cost millions in storage—compression and downsampling are mandatory.

**Out of scope:** Full-text log search (Elasticsearch/Splunk) and distributed request tracing (Jaeger/Zipkin)—we focus strictly on numeric time-series metrics.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a cloud-scale monitoring system watching **100,000 servers/containers**, each emitting **100 distinct time series** every **10 seconds**.

- **Active time series:** 100,000 hosts × 100 series = **10 million active series**.
- **Write rate (DPS):** 10M series / 10 sec = **1,000,000 data points/sec (1M DPS)** sustained, scaling up to **10M DPS** at enterprise multi-tenant scale (Datadog).
- **Uncompressed storage:** Each raw point (`timestamp: 8B + value: 8B`) = **16 bytes**.
  - At 1M DPS: 16 MB/sec × 86,400 sec ≈ **1.38 TB/day** ≈ **500 TB/year** (way too expensive on SSD!).
- **With Gorilla Compression (~1.4 bytes/point, ~11× reduction):**
  - 1M DPS drops from 1.38 TB/day to just **~120 GB/day**!
- **With Downsampling (`10s` kept 7 days → `1m` kept 30 days → `1h` kept 1 year):**
  - 7 days raw (compressed): **~840 GB**.
  - 30 days at 1m (6× fewer points): **~600 GB**.
  - 1 year at 1h (360× fewer points): **~120 GB**.
  - **Total 1-year storage drops from 500 TB down to ~1.6 TB!**

This math is a Staff-level goldmine: **Gorilla compression + tiered downsampling cuts storage cost by over 300×.**

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- **Push Ingestion:** `POST /v1/metrics` — Batched, gzipped protobuf payload: `[{ "name": "http_req_duration_ms", "tags": {"svc": "pay", "env": "prod"}, "ts": 1734600010, "val": 42.5 }]`
- **Pull Scrape Endpoint (Prometheus-style):** Target apps expose `GET /metrics` in plain text; collectors scrape every 10–15 seconds.
- **Query API:** `GET /v1/query_range?metric=http_req_duration_ms&tags=svc:pay&start=T1&end=T2&step=60s&agg=avg`

### Detailed Database & Storage Schema Design

Why does a normal B-Tree SQL database choke on metrics? Random inserts across 10M series cause massive disk thrashing, and deleting 30-day-old rows causes horrific `DELETE` vacuum overhead.

Instead, a **TSDB** splits hot time-series storage from relational control-plane metadata:
1. **Inverted Tag Index (in memory/SSD):** Maps tag pairs like `svc=pay` → roaring bitmap of `series_id`s (`[102, 108, 405]`).
2. **Time-Partitioned Append-Only Chunks (2-hour blocks):** Inside each 2-hour block, each `series_id` stores a tightly compressed sequential array of `(timestamp, value)` pairs. Expiring old data is simply **`rm -rf block_2026_11_01/`**—instant, zero vacuum cost!
3. **Control-Plane Relational DB (PostgreSQL):** Stores tenant quotas, alert rule definitions, alert incident history, and silence windows.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    TENANT_QUOTAS {
        varchar tenant_id PK
        int max_active_series
        int max_dps
        int max_query_series
        timestamptz updated_at
    }
    SERIES_REGISTRY {
        bigint series_id PK
        varchar tenant_id FK
        varchar metric_name
        jsonb sorted_labels
        char label_fingerprint UK
        timestamptz last_seen_at
    }
    TSDB_BLOCKS {
        uuid block_id PK
        varchar tenant_id FK
        varchar resolution_tier
        bigint min_time_ms
        bigint max_time_ms
        bigint num_samples
        varchar s3_uri
        timestamptz expires_at
    }
    ALERT_RULES {
        uuid rule_id PK
        varchar tenant_id FK
        varchar alert_name
        text promql_expr
        int for_duration_sec
        varchar severity
        jsonb group_by_labels
        boolean enabled
    }
    ALERT_INCIDENTS {
        uuid incident_id PK
        uuid rule_id FK
        varchar group_fingerprint
        varchar state
        jsonb affected_hosts
        timestamptz pending_since
        timestamptz fired_at
        timestamptz resolved_at
    }

    TENANT_QUOTAS ||--o{ SERIES_REGISTRY : "caps active series"
    TENANT_QUOTAS ||--o{ TSDB_BLOCKS : "owns immutable blocks"
    TENANT_QUOTAS ||--o{ ALERT_RULES : "configures"
    ALERT_RULES ||--o{ ALERT_INCIDENTS : "triggers deduplicated"
```

#### TSDB Storage Layout (Local NVMe WAL + Immutable S3 Blocks)

```text
# 1. Local Ingester Write-Ahead Log (NVMe SSD, crash recovery)
/var/tsdb/wal/{tenant_id}/segment_000142.wal
  -> Append-only frames: [series_id: uint64 | ts_ms: int64 | val: float64]

# 2. Immutable 2-Hour Block Layout (Flushed to S3/GCS)
s3://metrics-tsdb/{tenant_id}/{tier: raw_10s|rollup_1m|rollup_1h}/{YYYY}/{MM}/{DD}/{block_ulid}/
  ├── meta.json          # {min_time, max_time, resolution_sec, num_series, num_samples}
  ├── index              # Posting lists (Roaring Bitmaps): ("svc","pay") -> [102, 108, 405]
  ├── chunks/000001      # Gorilla-compressed binary chunks (delta-of-delta ts + XOR float64)
  └── rollup_chunks/     # Pre-aggregated structs: {bucket_ts, min, max, sum, count, hist_buckets[]}
```

#### Concrete SQL DDL (PostgreSQL — Quotas, Alert Rules & Deduplicated Incidents)

```sql
-- 1. Multi-Tenant Cardinality & Ingestion Quotas
CREATE TABLE tenant_quotas (
    tenant_id         VARCHAR(64) PRIMARY KEY,
    max_active_series INT NOT NULL DEFAULT 100000 CHECK (max_active_series > 0),
    max_dps           INT NOT NULL DEFAULT 50000 CHECK (max_dps > 0),
    max_query_series  INT NOT NULL DEFAULT 50000,
    disallowed_labels TEXT[] NOT NULL DEFAULT ARRAY['user_id','request_id','trace_id'],
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Block Catalog Index (Used by Query Engine to prune S3 blocks by time range)
CREATE TABLE tsdb_blocks (
    block_id        UUID PRIMARY KEY,
    tenant_id       VARCHAR(64) NOT NULL REFERENCES tenant_quotas(tenant_id),
    resolution_tier VARCHAR(16) NOT NULL CHECK (resolution_tier IN ('raw_10s','rollup_1m','rollup_1h')),
    min_time_ms     BIGINT NOT NULL,
    max_time_ms     BIGINT NOT NULL,
    num_samples     BIGINT NOT NULL,
    s3_uri          TEXT NOT NULL,
    expires_at      TIMESTAMPTZ NOT NULL,
    CHECK (max_time_ms > min_time_ms)
);

CREATE INDEX idx_tsdb_blocks_time_lookup
    ON tsdb_blocks (tenant_id, resolution_tier, min_time_ms, max_time_ms);

-- 3. Alert Rules & State-Machine Incident Deduplication
CREATE TABLE alert_rules (
    rule_id          UUID PRIMARY KEY,
    tenant_id        VARCHAR(64) NOT NULL REFERENCES tenant_quotas(tenant_id),
    alert_name       VARCHAR(128) NOT NULL,
    promql_expr      TEXT NOT NULL,
    for_duration_sec INT NOT NULL DEFAULT 300 CHECK (for_duration_sec >= 0),
    severity         VARCHAR(16) NOT NULL CHECK (severity IN ('INFO','WARN','CRITICAL')),
    group_by_labels  TEXT[] NOT NULL,
    enabled          BOOLEAN NOT NULL DEFAULT TRUE,
    UNIQUE (tenant_id, alert_name)
);

CREATE TABLE alert_incidents (
    incident_id       UUID PRIMARY KEY,
    rule_id           UUID NOT NULL REFERENCES alert_rules(rule_id),
    group_fingerprint CHAR(64) NOT NULL, -- SHA-256 of (tenant_id, alert_name, group_by values)
    state             VARCHAR(16) NOT NULL CHECK (state IN ('PENDING','FIRING','RESOLVED','SILENCED')),
    affected_hosts    JSONB NOT NULL DEFAULT '[]'::jsonb,
    pending_since     TIMESTAMPTZ NOT NULL,
    fired_at          TIMESTAMPTZ,
    resolved_at       TIMESTAMPTZ
);

-- Guarantees only ONE open incident per alert group (prevents 500-pod alert storms)
CREATE UNIQUE INDEX uq_alert_incidents_open_group
    ON alert_incidents (rule_id, group_fingerprint)
    WHERE state IN ('PENDING', 'FIRING');
```

**Sharding, Indexing & Retention Rules:**
- **Ingestion sharding:** Partition Kafka topics and TSDB Ingesters by `hash(tenant_id, series_fingerprint)` with RF=3 across availability zones so every sample for a series hits the same Gorilla chunk encoder in RAM.
- **Tiered retention:** S3 Lifecycle rules + block compactor enforce `raw_10s` = **7 days**, `rollup_1m` = **30 days**, and `rollup_1h` = **365 days**—dropping expired blocks in `O(1)` without table vacuums.

### High-Level Architecture

```mermaid
flowchart LR
    Hosts["100K App Servers / Containers"] -->|Push Agent or Pull Scrape| Ingest["Metrics Collectors (Stateless)"]
    Ingest --> Kafka["Kafka (Partitioned by series_id)"]
    Kafka --> TSDB["TSDB Ingesters (WAL + Memory Chunks)"]
    TSDB -->|Flush 2h Blocks| Obj[("Object Storage (S3 / GCS)")]
    Obj --> Rollup["Downsampling Workers (10s -> 1m -> 1h)"]
    Rollup --> Obj
    Query["Query Engine (Fan-out + Cache)"] --> TSDB
    Query --> Obj
    Alert["Alert Evaluator"] --> Query
    Alert --> Dedup["Alertmanager (Group / Dedup / Silence)"]
    Dedup --> Notify(("PagerDuty / Slack"))
```

**End-to-end flow:** `Metrics Collectors` gather batches via Push or Pull and publish to `Kafka` (buffering spikes so TSDB restarts lose zero data). `TSDB Ingesters` append points to a local Write-Ahead Log (WAL) and Gorilla-compressed in-memory chunks, flushing immutable 2-hour blocks to `Object Storage` (S3). Background `Downsampling Workers` roll up old blocks (`10s → 1m → 1h`), while the `Query Engine` merges hot RAM chunks with cold S3 blocks for dashboards and the `Alert Evaluator`.

### UML Design (Domain Model & Ingestion-to-Alert Flow)

#### Domain & Service Class Diagram

```mermaid
classDiagram
    class MetricsCollector {
        +ingestPushBatch(tenantId, samples) IngestAck
        +scrapeTarget(endpointUrl) MetricSample[]
        -publishToKafka(partitionKey, batch) void
    }
    class CardinalityGuard {
        +checkQuota(tenantId, metricName, tags) bool
        +stripDisallowedLabels(tenantId, tags) Map
    }
    class TSDBIngester {
        +appendSample(seriesId, tsMs, value) void
        +flushTwoHourBlock() TSDBBlock
        +queryHeadChunks(seriesIds, startMs, endMs) SeriesData[]
    }
    class GorillaChunkEncoder {
        +encodeTimestampDoD(tsMs) bits
        +encodeFloatXOR(value) bits
        +decodeChunk(bytes) DataPoint[]
    }
    class DownsamplingWorker {
        +compactToTier(rawBlocks, bucketSec) TSDBBlock
        -mergeRollupStats(points) RollupBucket
    }
    class QueryEngine {
        +queryRange(tenantId, expr, startMs, endMs, stepSec) TimeSeriesResult[]
        -selectResolutionTier(rangeSeconds) String
        -intersectTagBitmaps(tagMatchers) RoaringBitmap
    }
    class AlertEvaluator {
        +evaluateRule(rule, nowMs) AlertTransition[]
    }
    class Alertmanager {
        +routeAndDeduplicate(firingAlerts) IncidentPage
        +applyInhibitionRules(activeAlerts) void
    }
    class AlertRule {
        +UUID ruleId
        +String alertName
        +String promqlExpr
        +int forDurationSec
    }

    MetricsCollector --> CardinalityGuard : validates tags & caps
    MetricsCollector ..> TSDBIngester : streams via Kafka
    TSDBIngester --> GorillaChunkEncoder : compresses in RAM
    DownsamplingWorker ..> TSDBIngester : reads flushed S3 blocks
    QueryEngine --> TSDBIngester : merges hot head chunks
    AlertEvaluator --> QueryEngine : executes PromQL
    AlertEvaluator --> AlertRule : tracks PENDING/FIRING
    AlertEvaluator --> Alertmanager : emits firing alerts
```

#### Critical Sequence: Ingestion, Gorilla Block Flush, Downsampling & Deduplicated Alerting

```mermaid
sequenceDiagram
    participant Agent as App Host / OTel Agent
    participant Col as MetricsCollector + Guard
    participant Ing as TSDBIngester (WAL + RAM)
    participant S3 as Object Storage (2h Blocks)
    participant Eval as AlertEvaluator
    participant AM as Alertmanager (Dedup)

    Agent->>Col: POST /v1/metrics (batch: http_5xx, svc=checkout, pod=1..50)
    Col->>Col: Check CardinalityGuard (block user_id tags, enforce series cap)
    alt Exceeds Cardinality Cap
        Col-->>Agent: 429 / Drop excess series (increment metric_dropped_total)
    else Within Quota
        Col->>Ing: Kafka partition by hash(tenant_id, series_id)
        Ing->>Ing: Append NVMe WAL + Gorilla encode (DoD ts + XOR float)
        Ing-->>Col: Ack
    end

    Note over Ing,S3: Every 2 hours, flush immutable compressed block & compact 10s -> 1m -> 1h
    Ing->>S3: PUT 2h block (inverted roaring bitmap index + Gorilla chunks)

    Note over Eval,AM: Every 60s, AlertEvaluator queries hot RAM + recent S3 blocks
    Eval->>Ing: Query error_rate{svc="checkout"} > 5%
    Ing-->>Eval: 50 pods breaching threshold
    Eval->>Eval: Check state machine: INACTIVE -> PENDING (wait 5m) -> FIRING
    Eval->>AM: Emit 50 FIRING alerts for (HighErr, svc=checkout)
    AM->>AM: Group by (alert_name, svc) + Check Inhibition (RegionDown?)
    AM-->>AM: Deduplicate 50 pod alerts into 1 incident page -> PagerDuty
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Pull (Prometheus) vs. Push (StatsD / Datadog) Collection

Interviewers *always* ask whether you should pull or push metrics. Know the trade-offs cold:

| Dimension | Pull Model (Prometheus) | Push Model (Datadog / StatsD) |
| :--- | :--- | :--- |
| **How it works** | Collector discovers targets via Kubernetes/Consul and scrapes `GET /metrics` every 15s. | Local daemon/agent batches metrics and pushes over HTTP/UDP to Collectors. |
| **Health detection** | Instantly knows if a host is dead (scrape fails → `up == 0`). | Hard to tell if a host is dead or simply had zero traffic. |
| **Short-lived jobs (Lambdas/Cron)** | Poor fit—a 3-second Lambda exits before the 15s scrape arrives! | Great fit—function pushes metrics right before exiting. |
| **Firewalls & multi-tenant SaaS** | Collectors need inbound network access to every customer server. | Works easily through corporate firewalls (outbound HTTPS only). |

**Staff answer:** Support **both**—run a lightweight local agent (like OpenTelemetry Collector) that scrapes long-lived Kubernetes pods locally and batches/pushes securely over HTTPS to your central ingestion gateway.

### 2. TSDB Internals: Gorilla Compression & Time-Partitioned Blocks

Facebook's **Gorilla** paper showed how to shrink 16-byte `(timestamp, float64)` points down to **~1.37 bytes** without losing precision:

```mermaid
flowchart LR
    Raw["Raw Stream: t=1000, 1010, 1020, 1030"] --> D1["1st Delta: 10, 10, 10"]
    D1 --> D2["Delta-of-Delta: 0, 0, 0 (1 single '0' bit each!)"]
    Val["Raw Float Values: 42.5, 42.5, 42.6"] --> XOR["XOR with Previous Value (Trailing zeros stripped)"]
    D2 --> Chunk["2-Hour Compressed Immutable Chunk"]
    XOR --> Chunk
```

- **Timestamp Delta-of-Delta:** Metrics arrive on regular intervals (every 10s). First delta is `10`, so the *change in delta* (`delta-of-delta`) is **`0`**, encoded as a single **`0` bit** instead of 64 bits!
- **Float XOR Compression:** Consecutive CPU or latency readings are usually identical or very close. XORing consecutive IEEE-754 floats yields mostly zeros—an identical value encodes in just **1 bit**!
- **Time-Partitioned Blocks:** Grouping compressed chunks into immutable 2-hour blocks makes compaction, S3 tiering, and TTL deletion super cheap.

### 3. Downsampling & Rollups (`10s → 1m → 1h`)

If a user opens a **1-year dashboard**, scanning 3.15 million raw 10-second points per series would melt CPU and network. Instead, background workers periodically compact old blocks into coarser **rollup tiers** storing `min`, `max`, `sum`, and `count` (never just `avg`, because you cannot average averages accurately—you need `sum / count`!). When a query spans > 7 days, the Query Engine transparently routes to the `1m` or `1h` rollup tier for sub-second charts.

### 4. High-Cardinality Tag Explosions (The #1 TSDB Killer)

Every unique combination of `(metric_name + tag values)` creates a brand-new **time series** in the inverted index and allocates a new RAM chunk.
- `region` (5 values) × `service` (50 values) × `status_code` (10 values) = **2,500 series** (totally fine!).
- Now an engineer accidentally adds `user_id` (10,000,000 values) or `request_uuid` as a metric tag → **25 billion series** → instant **OOM crash** across the entire TSDB cluster!

**Defenses:** Enforce **per-tenant/per-metric active series caps** at the ingestion gateway, reject or drop disallowed high-cardinality labels (`user_id`, `ip`, `trace_id`), and tell engineers to send high-cardinality fields to **Logs or Traces**, never Metrics.

### 5. Alert Evaluation & Alert Deduplication

When a database dies, 500 microservices fail at once. Without smart alerting, the on-call engineer gets **500 phone calls at 3:00 AM**.
1. **State machine (`INACTIVE → PENDING → FIRING`):** Require a condition to stay breached for `for: 5m` before firing, filtering out 10-second network blips.
2. **Grouping & Deduplication:** Hash alerts by `(alert_name, cluster, service)` so 200 failing pods in `us-east-checkout` collapse into **one single incident page** listing affected hosts.
3. **Inhibition & Silencing:** If `RegionDown` is firing, automatically suppress lower-level pod alerts in that region.

---

## Easy way to remember this

Think of a **smart home electricity meter**. Instead of writing down full 10-digit timestamps every second in a giant binder, it notes *"same 10-second tick, same wattage"* in a tiny **shorthand code** (**Gorilla compression**). At the end of the week it summarizes minute-by-minute usage into **hourly bar charts** (**Downsampling**), refuses to track every individual dust speck in the house (**Cardinality Cap**), and sends you **one single smoke alarm text** instead of texting you once per room (**Alert Deduplication**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Gorilla Delta-of-Delta Timestamp Encoder + Multi-Tier Rollup Downsampler

```python
def encode_delta_of_delta(timestamps):
    """Stores t0, first delta, then compact delta-of-delta values."""
    if len(timestamps) < 2:
        return timestamps[:]
    t0 = timestamps[0]
    d1 = timestamps[1] - t0
    dods = []
    prev_delta = d1
    for i in range(2, len(timestamps)):
        cur_delta = timestamps[i] - timestamps[i - 1]
        dods.append(cur_delta - prev_delta)
        prev_delta = cur_delta
    return (t0, d1, dods)


def decode_delta_of_delta(encoded):
    t0, d1, dods = encoded
    out = [t0, t0 + d1]
    prev_delta = d1
    for dod in dods:
        cur_delta = prev_delta + dod
        out.append(out[-1] + cur_delta)
        prev_delta = cur_delta
    return out


def downsample_rollup(points, bucket_seconds):
    """Roll up (ts, val) into exact mergeable {min, max, sum, count} buckets."""
    buckets = {}
    for ts, val in points:
        b_ts = (ts // bucket_seconds) * bucket_seconds
        if b_ts not in buckets:
            buckets[b_ts] = {"min": val, "max": val, "sum": val, "count": 1}
        else:
            b = buckets[b_ts]
            b["min"] = min(b["min"], val)
            b["max"] = max(b["max"], val)
            b["sum"] += val
            b["count"] += 1
    return buckets


# 1. Verify lossless Gorilla-style delta-of-delta compression on 10s ticks (+1s jitter)
base_ts = 1700000040  # aligned to exact 60-second boundary
raw_ts = [base_ts + i * 10 for i in range(20)]
raw_ts[10] += 1  # tiny network jitter creates +1, -2, +1 dods; all other 15 are 0!
encoded = encode_delta_of_delta(raw_ts)
assert encoded[2].count(0) == 15  # 15 out of 18 intervals collapse to a single 0 bit!
assert decode_delta_of_delta(encoded) == raw_ts

# 2. Verify accurate 10s -> 60s downsampling (preserving exact sum/count for true avg)
raw_points = [(base_ts + i * 10, 10.0 + i) for i in range(12)]  # 2 exact minutes of 10s data
rollups = downsample_rollup(raw_points, bucket_seconds=60)
assert len(rollups) == 2
# Verify rollup stores sum & count so global avg matches raw average exactly!
total_sum = sum(b["sum"] for b in rollups.values())
total_cnt = sum(b["count"] for b in rollups.values())
assert abs((total_sum / total_cnt) - (sum(v for _, v in raw_points) / len(raw_points))) < 1e-9
print("Lab A PASS: Gorilla delta-of-delta lossless round-trip & mergeable rollups verified")
```

### Lab B: High-Cardinality Guard + Sliding-Window Alert Evaluator with Deduplication

```python
class MetricsGuardAndAlertManager:
    def __init__(self, max_series_per_metric=5, pending_duration=300):
        self.max_series = max_series_per_metric
        self.pending_duration = pending_duration
        self.active_series = {}      # metric -> set of frozen tag tuples
        self.breach_start = {}       # rule_key -> first breach timestamp
        self.open_incidents = {}     # group_key -> set of affected hosts

    def ingest_allowed(self, metric, tags):
        key = tuple(sorted(tags.items()))
        seen = self.active_series.setdefault(metric, set())
        if key not in seen:
            if len(seen) >= self.max_series:
                return False  # Cardinality explosion blocked!
            seen.add(key)
        return True

    def evaluate_alert(self, alert_name, service, host, value, threshold, now):
        rule_key = (alert_name, service, host)
        group_key = (alert_name, service)
        if value <= threshold:
            self.breach_start.pop(rule_key, None)
            return "OK"
        first_seen = self.breach_start.setdefault(rule_key, now)
        if now - first_seen < self.pending_duration:
            return "PENDING"
        # FIRING: deduplicate by (alert_name, service) so 50 hosts trigger ONE page!
        already_paged = group_key in self.open_incidents
        self.open_incidents.setdefault(group_key, set()).add(host)
        return "DEDUP_SUPPRESSED" if already_paged else "PAGE_SENT"


mgr = MetricsGuardAndAlertManager(max_series_per_metric=3, pending_duration=300)

# 1. Block high-cardinality user_id explosion after cap=3
for uid in range(3):
    assert mgr.ingest_allowed("login_ms", {"user_id": f"u{uid}"}) is True
assert mgr.ingest_allowed("login_ms", {"user_id": "u999"}) is False  # blocked!

# 2. Alert must stay breached for 300s (PENDING -> PAGE_SENT) and deduplicate sibling hosts
assert mgr.evaluate_alert("HighErr", "checkout", "pod-1", 8.5, 5.0, now=1000) == "PENDING"
assert mgr.evaluate_alert("HighErr", "checkout", "pod-2", 9.0, 5.0, now=1000) == "PENDING"
assert mgr.evaluate_alert("HighErr", "checkout", "pod-1", 8.7, 5.0, now=1300) == "PAGE_SENT"
assert mgr.evaluate_alert("HighErr", "checkout", "pod-2", 9.2, 5.0, now=1305) == "DEDUP_SUPPRESSED"
assert mgr.open_incidents[("HighErr", "checkout")] == {"pod-1", "pod-2"}
print("Lab B PASS: Cardinality cap, 5-min pending window & multi-host alert deduplication verified")
```

### 3 quick variations to try

1. **Float XOR byte estimator:** Extend Lab A to XOR consecutive `struct.pack("!d", val)` IEEE-754 doubles and count leading/trailing zero bits to measure real compression ratio on smooth CPU curves.
2. **Histogram quantile rollups:** Store bucket counts (`le=10ms`, `le=50ms`, `le=200ms`) in `downsample_rollup()` so you can accurately compute `p99` across 100 servers (you can never average `p99`s!).
3. **Alert inhibition rule:** Add an `inhibit` rule to Lab B so whenever `("ClusterDown", "us-east")` is firing, all per-service `HighErr` alerts in `us-east` are automatically muted.

---

## 5 Tough Staff-Level Interviewer Follow-Up Q&As

1. **Why can't you compute fleet-wide `p99` latency by averaging each server's `p99`?**  
   Percentiles are not mathematically aggregatable! If 99 quiet servers have `p99 = 10 ms` and 1 overloaded server handling half the traffic has `p99 = 2,000 ms`, the average of the `p99`s is ~30 ms—completely hiding a catastrophic outage. Instead, have each server emit **Histogram buckets** (or **DDSketch / HdrHistogram** sketches), sum the buckets across servers at query time, and compute the true fleet-wide `p99`.

2. **How do you monitor the monitoring system itself? What if the Alert Evaluator crashes silently?**  
   Use a **Dead Man's Switch (Watchdog Alert)**: configure an always-firing heartbeat alert (`vector(1)`) that pings an external third-party service (like PagerDuty Dead Man's Snitch) every 60 seconds. If the external watchdog stops receiving the heartbeat for 3 minutes, it immediately pages the infrastructure team—even if your entire internal cluster is dead!

3. **How do you isolate one noisy tenant (or rogue deployment) from taking down monitoring for the entire company?**  
   Enforce multi-layer ingestion quotas: per-tenant rate limits on **data points/sec**, **active series cardinality caps**, and **query concurrency/memory budgets**. Partition Kafka and TSDB ingester pools into isolated tenant cells (cell-based architecture) so a rogue script in Team A can never OOM Team B's dashboards.

4. **What happens if a TSDB Ingester crashes while holding 90 minutes of uncompressed/unflushed chunks in RAM?**  
   Every incoming point is written to a local append-only **Write-Ahead Log (WAL)** on fast SSD before acknowledging, *and* replicated to a quorum (e.g., RF=3 across availability zones, as in Cortex/Mimir/VictoriaMetrics). If one ingester dies, queries read seamlessly from the surviving replicas while the restarted node replays its WAL in seconds.

5. **How do you make the Inverted Tag Index fast when a user runs a wildcard regex like `host=~"prod-web-.*"` across 10 million series?**  
   Use **Roaring Bitmaps** for posting lists (super fast bitwise `AND`/`OR` intersections in L2/L3 cache), maintain trigram indexes for regex queries, enforce a strict **query series limit** (e.g., reject any single query touching > 100,000 series unless pre-aggregated), and use **recording rules** to pre-compute expensive dashboard queries every 60 seconds.

---

## 30-second chapter cheat sheet

- **Shape of workload:** Extremely **write-heavy** (1M–10M DPS), **AP over CP**, range reads over recent time windows.
- **Collection:** **Pull (Prometheus)** gives instant dead-host detection; **Push (StatsD/Datadog)** handles short-lived jobs & firewalls—use an OpenTelemetry agent for the best of both.
- **TSDB internals:** **Inverted Tag Index** (Roaring Bitmaps) + **2-hour time-partitioned blocks** + **Gorilla compression** (timestamp delta-of-delta + float XOR ≈ 11× smaller) flushed to Object Storage.
- **Cheap 1-year retention:** Downsample raw `10s` points into mergeable `1m` and `1h` rollups (`min`, `max`, `sum`, `count`, histogram buckets—never average `p99`!).
- **Production survival:** Cap **high-cardinality tags** (`user_id`, `uuid`) at ingestion, use `PENDING → FIRING` windows + **alert grouping/dedup**, and run an external **Dead Man's Switch**.

**Next chapter — Practice 19 — Design a Collaborative Document Editor (Google Docs).**

---

## Technical References

- [Pelkonen et al. (Facebook): Gorilla — A Fast, Scalable, In-Memory Time Series Database (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)
- [Prometheus Documentation: TSDB Storage Internals & Block Compaction](https://prometheus.io/docs/prometheus/latest/storage/)
- [Grafana Mimir Architecture: Horizontally Scalable Prometheus-Compatible TSDB](https://grafana.com/docs/mimir/latest/references/architecture/)
- [Datadog Engineering: DDSketch — Accurate Distributed Quantile Aggregation](https://www.datadoghq.com/blog/engineering/computing-accurate-percentiles-with-ddsketch/)
- [Prometheus Alertmanager: Grouping, Inhibition & Silencing](https://prometheus.io/docs/alerting/latest/alertmanager/)
