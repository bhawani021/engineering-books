# Chapter 47 — Practice 39 — Design a Distributed Log Aggregation & Search Platform (ELK / Splunk)

*System Design Interview Preparation: From Zero to Offer · Part 9 — Extended Advanced Practice Projects (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 47 of 60 · Practice 39 of 50 (Level 3 — Advanced) · Previously: Live Streaming & Chat Platform · Now: Distributed Log Aggregation & Search Platform · Next: Real-Time Ad Click Aggregation & Billing Pipeline  
> **One-sentence big idea:** Protect apps with a **disk-buffered log shipper**, absorb traffic storms in **Kafka**, scrub PII at ingest, write **time-partitioned inverted indexes** tiered across **Hot SSD → Warm HDD → Cold S3**, and isolate noisy tenants with strict shard pruning and query quotas.

---

## Step 1 (R): Clarifying Requirements

When production breaks at 3:00 AM, on-call engineers open the log platform to search `service:checkout AND level:ERROR AND order_id:88421` across 5,000 servers. If logging goes down—or worse, slows down the checkout app—everything melts.

**Functional requirements:**
- **Collect logs reliably:** Tail structured JSON and unstructured text logs from tens of thousands of hosts, containers, and microservices.
- **Parse & scrub PII at ingest:** Automatically extract fields (`timestamp`, `service`, `trace_id`, `level`) and redact credit cards, emails, SSNs, and auth tokens *before* logs hit permanent storage.
- **Full-text & structured search:** Search by keyword, exact field match, and time range (e.g., last 15 minutes or 6 months ago) with facet aggregations (`count by status_code`).
- **Retention tiering & compliance:** Keep recent logs super fast for debugging and archive older logs cheaply for 1 year of audit retention.
- **Multi-tenancy:** Support hundreds of engineering teams/customers on a shared cluster with strict data isolation and fair query limits.

**Non-functional requirements:**
- **Zero app impact:** A downstream logging outage must **never** crash, OOM, or stall application servers.
- **Freshness (Ingest-to-Search):** New logs become searchable within **5–15 seconds**.
- **Query latency:** `< 2 seconds` p95 for last-24h hot queries; `< 30 seconds` acceptable for archived cold S3 scans.
- **Extreme write-heavy workload:** Write-to-read ratio is often **10,000:1** or higher!

**Out of scope:** Distributed tracing flamegraphs (Jaeger), numeric time-series metrics (Prometheus—covered in Chapter 26), and SIEM threat-hunting ML models.

---

## Step 2 (E): Back-of-the-Envelope Math

Logs are pure **write volume + storage compression math**:

- **Fleet & log rate:** **50,000 application containers/nodes**, each emitting an average of **20 log lines/sec** → **1,000,000 log events/sec** steady state (peak incident error storm 5× = **5,000,000 events/sec**!).
- **Raw ingest bandwidth:** 1M events/sec × 500 bytes/event = **500 MB/sec** raw (peak **2.5 GB/sec**). With zstd compression (~4:1), network ingest is **~125 MB/sec**.
- **Daily & annual storage:**
  - `500 MB/sec × 86,400 sec/day` ≈ **43 TB/day** uncompressed.
  - **Hot tier (3 days on NVMe SSD, 2× replication, ~1.2× raw with inverted index overhead):** `3 × 43 TB × 2 × 0.5 (compressed) ≈ 130 TB` NVMe SSD.
  - **Warm tier (27 days on HDD, read-only force-merged, 1× replica):** `27 × 43 TB × 0.35 ≈ 400 TB` HDD.
  - **Cold / Frozen tier (335 days on S3 Parquet/zstd, ~10:1 columnar compression):** `335 × 43 TB / 10 ≈ 1.4 PB` on S3 (~$30K/month vs. **$500K+/month** if left on SSD!).
- **Read QPS:** Only ~**200–500 search queries/sec** (mostly dashboards, alerts, and on-call engineers).

**Math takeaway:** Keeping 1 year of logs on SSD costs half a million dollars a month and is completely unnecessary because **95% of searches touch the last 24–72 hours**. **Time-partitioned Hot/Warm/Cold tiering** cuts storage cost by **~90%**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core Ingestion, Search & Governance APIs

| Method & Endpoint | Request / Payload | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/ingest/logs` | zstd-compressed NDJSON batch (`X-Tenant-Id`) | `202 { accepted, dropped_bytes }` | High-throughput batch ingestion from shipper agents |
| `POST /v1/logs/search` | `{ query, start_ts, end_ts, limit, cursor }` | `200 { hits[], scanned_shards, next_cursor }` | Multi-shard time-pruned full-text & field search |
| `POST /v1/logs/aggregate` | `{ query, start_ts, end_ts, group_by, interval }` | `200 { buckets[] }` | Power error-rate histograms & alert rules |
| `PUT /v1/tenants/{tid}/policy` | `{ hot_days, warm_days, cold_days, qps_limit }` | `200 { policy_version }` | Configure ILM retention tiering & query quotas |
| `POST /v1/tenants/{tid}/pii-rules` | `{ rule_name, regex, replacement }` | `201 { rule_id }` | Add custom redaction patterns enforced at ingest |

### High-Level Architecture

```mermaid
flowchart LR
    subgraph Hosts["50K App Hosts"]
        APP["Microservice (stdout / log file)"]
        AGT["Log Shipper Agent (Fluent Bit + Disk Ring Buffer)"]
    end

    APP --> AGT
    AGT -->|HTTPS / gRPC zstd Batch| GW["Ingest Gateway (Auth + PII Scrubber + JSON Parser)"]
    GW --> K["Kafka Buffer (logs.raw.tenant_tier)"]
    K --> IDX["Indexer Worker Fleet"]
    K --> ARCH["Cold Archiver (Parquet Writer)"]

    IDX --> HOT[("Hot Tier: NVMe SSD (0-3d Inverted Index)")]
    HOT -->|ILM Rollover| WARM[("Warm Tier: HDD (3-30d Read-Only Merged)")]
    ARCH --> COLD[("Cold / Frozen Tier: S3 Parquet (30-365d)")]

    UI["Search UI & Alert Engine"] --> QC["Query Coordinator (Tenant Quota + Time Pruner)"]
    QC -->|Scatter-Gather| HOT
    QC -->|Scatter-Gather| WARM
    QC -->|On-Demand Scan| COLD
    QC --> META[("PostgreSQL (Tenant Policies & Partition Catalog)")]
```

**Ingest path:** A lightweight sidecar (`Log Shipper Agent`) tails container logs, checkpoints file offsets, compresses batches, and buffers to a **bounded local disk ring buffer** if the network stalls. `Ingest Gateway` authenticates the tenant, scrubs PII, parses JSON/regex, and pushes into **Kafka**. `Indexer Workers` consume Kafka in micro-batches to build Lucene-style **time-partitioned inverted indexes** on Hot SSDs, while a parallel `Cold Archiver` streams columnar Parquet files straight to S3.

**Query path:** `Query Coordinator` enforces per-tenant rate/memory quotas, checks `Partition Catalog` to **prune away irrelevant days/shards**, scatters the query only to matching shards, merges top-K results, and streams them back.

### UML Design

#### Log Pipeline & Query Isolation Class Diagram

```mermaid
classDiagram
    class LogShipperAgent {
        -int maxDiskBufferBytes
        -RingBuffer diskQueue
        -Map~string, long~ fileInodeOffsets
        +tailFile(path) void
        +flushBatch(endpoint) bool
    }
    class PIIScrubber {
        -List~RedactionRule~ compiledRules
        +scrubRecord(rawJson) Map~string, any~
    }
    class IndexerWorker {
        -KafkaConsumer consumer
        -InvertedIndexWriter luceneWriter
        +processBatch(records) void
        +rolloverPartitionIfNeeded(ts, sizeBytes) void
    }
    class TimePartitionedIndex {
        +string partitionId
        +string tier
        +Map~string, PostingList~ invertedIndex
        +indexDoc(docId, fields) void
        +search(tenantId, terms) Set~int~
    }
    class ScatterGatherCoordinator {
        -TenantQuotaGuard quotaGuard
        -PartitionCatalog catalog
        +executeSearch(tenantId, query, startTs, endTs) SearchResult
    }
    LogShipperAgent --> PIIScrubber : ships compressed batches
    PIIScrubber --> IndexerWorker : emits scrubbed events via Kafka
    IndexerWorker --> TimePartitionedIndex : writes immutable segments
    ScatterGatherCoordinator --> TimePartitionedIndex : prunes by time & gathers hits
```

#### Ingest, Scrubbing & Time-Pruned Search Sequence Diagram

```mermaid
sequenceDiagram
    participant A as App + Shipper Agent
    participant IG as Ingest + PII Scrubber
    participant K as Kafka
    participant IDX as Hot Indexer
    participant QC as Query Coordinator
    participant ENG as On-Call Engineer

    A->>IG: Send zstd batch (contains email + Bearer token)
    IG->>IG: Scrub PII -> "[REDACTED_EMAIL]", "[REDACTED_TOKEN]"
    IG->>K: Produce to logs.raw (key = tenant_id + hash)
    K-->>IDX: Consume batch of 5,000 logs
    IDX->>IDX: Tokenize & append to logs-2026-12-19-hot shard
    ENG->>QC: Search tenant=pay, "timeout", last 2 hours
    QC->>QC: Check tenant quota + prune 364 old daily partitions!
    QC->>IDX: Scatter search to 1 matching hot partition
    IDX-->>QC: Return top 50 hits (45 ms)
    QC-->>ENG: 200 OK merged timeline
```

### Detailed Database & Storage Schema Design

Control-plane metadata (tenants, ILM partition catalog, PII rules) lives in **PostgreSQL**. Actual log data lives in **Time-Partitioned OpenSearch/Lucene Inverted Indexes** (Hot/Warm) and **Hive-Partitioned S3 Parquet** (Cold).

#### Entity-Relationship Diagram

```mermaid
erDiagram
    TENANTS ||--o{ INDEX_PARTITIONS : "owns"
    TENANTS ||--o{ PII_REDACTION_RULES : "enforces"

    TENANTS {
        varchar tenant_id PK
        int hot_days
        int warm_days
        int cold_days
        int max_concurrent_queries
        int daily_ingest_gb_quota
    }
    INDEX_PARTITIONS {
        varchar partition_id PK
        varchar tenant_id FK
        varchar tier
        timestamp min_event_ts
        timestamp max_event_ts
        bigint doc_count
        text s3_parquet_uri
    }
    PII_REDACTION_RULES {
        bigint rule_id PK
        varchar tenant_id FK
        varchar rule_name
        text regex_pattern
        varchar replacement_token
        boolean enabled
    }
```

#### Relational SQL DDL (PostgreSQL — Tenant Control Plane & Partition Catalog)

```sql
CREATE TABLE tenants (
    tenant_id              VARCHAR(64) PRIMARY KEY,
    hot_days               SMALLINT    NOT NULL DEFAULT 3   CHECK (hot_days >= 1),
    warm_days              SMALLINT    NOT NULL DEFAULT 27  CHECK (warm_days >= 0),
    cold_days              SMALLINT    NOT NULL DEFAULT 335 CHECK (cold_days >= 0),
    max_concurrent_queries SMALLINT    NOT NULL DEFAULT 10  CHECK (max_concurrent_queries > 0),
    daily_ingest_gb_quota  INTEGER     NOT NULL DEFAULT 500 CHECK (daily_ingest_gb_quota > 0)
);

CREATE TABLE index_partitions (
    partition_id   VARCHAR(96) PRIMARY KEY, -- e.g. 'logs-t_pay-2026-12-19-00'
    tenant_id      VARCHAR(64) NOT NULL REFERENCES tenants(tenant_id),
    tier           VARCHAR(16) NOT NULL CHECK (tier IN ('HOT', 'WARM', 'COLD', 'DELETED')),
    min_event_ts   TIMESTAMPTZ NOT NULL,
    max_event_ts   TIMESTAMPTZ NOT NULL,
    doc_count      BIGINT      NOT NULL DEFAULT 0,
    s3_parquet_uri TEXT        NULL,
    CHECK (max_event_ts >= min_event_ts)
);

-- Instant time-range shard pruning for every multi-tenant search query
CREATE INDEX idx_partitions_tenant_time
    ON index_partitions (tenant_id, tier, min_event_ts, max_event_ts);

CREATE TABLE pii_redaction_rules (
    rule_id           BIGINT      PRIMARY KEY,
    tenant_id         VARCHAR(64) NOT NULL REFERENCES tenants(tenant_id),
    rule_name         VARCHAR(64) NOT NULL,
    regex_pattern     TEXT        NOT NULL,
    replacement_token VARCHAR(32) NOT NULL DEFAULT '[REDACTED]',
    enabled           BOOLEAN     NOT NULL DEFAULT TRUE
);
```

#### Inverted Index Mapping (OpenSearch / Lucene) & Storage Key Layout

```json
{
  "settings": { "index.number_of_shards": 6, "index.refresh_interval": "5s", "index.codec": "best_compression" },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "ts":         { "type": "date" },
      "tenant_id":  { "type": "keyword" },
      "service":    { "type": "keyword" },
      "level":      { "type": "keyword" },
      "trace_id":   { "type": "keyword" },
      "message":    { "type": "text" },
      "attributes": { "type": "flattened" }
    }
  }
}
```

> **Why `"attributes": { "type": "flattened" }`?** If developers log arbitrary JSON keys (`user_1234_flag`), dynamic mapping explodes the cluster with 50,000 fields and crashes cluster state! Storing unknown sub-fields as `flattened` (single keyword bucket) prevents **mapping explosion** while keeping core fields indexed fast.

| Layer | Partition / Key Scheme | TTL / Rollover | Why It Works |
| :--- | :--- | :--- | :--- |
| **Kafka Topic** | `logs.raw.{tier}` (key=`tenant_id:shard_salt`) | `24h` retention | Absorbs 5× incident spikes; salted key avoids hot partition |
| **Hot/Warm Index** | `logs-{tenant}-{yyyy-mm-dd}-{seq}` | Roll at `50 GB` or `24h` | Optimal Lucene shard size (`30–50 GB`); instant time pruning |
| **Cold S3 Archive** | `s3://logs-cold/tenant={tid}/dt={yyyy-mm-dd}/hr={hh}/part.parquet` | `365d` S3 Lifecycle | Cheap columnar compliance archive queried on demand |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Log Shipper Agents: Backpressure & Bounded Local Disk Ring Buffer

Rule #1 of observability: **logging must never take down the app it monitors.**
- **Tail files, don't block stdout synchronously:** Apps write fast to local ephemeral files or stdout; a tiny daemon (`Fluent Bit` / `Vector`, using `< 30 MB` RAM) tails files while tracking `(inode, byte_offset)` so log rotation never loses or duplicates lines.
- **Backpressure & Ring Buffer:** If Kafka or the network goes down for 10 minutes, the shipper writes unsent compressed batches into a **capped local disk ring buffer** (e.g., max 2 GB). If the buffer fills up completely, the shipper **drops oldest non-ERROR debug logs** (never letting disk hit 100% and crash the app!).

### 2. Kafka Buffer & Time-Partitioned Inverted Indexes (Hot / Warm / Cold ILM)

Why put **Kafka** between the ingest gateway and OpenSearch indexers? During a major outage, every microservice suddenly logs 10× more stack traces. Writing straight to search nodes would OOM them right when engineers need logs most! Kafka absorbs the spike cleanly while indexers catch up at max sustainable speed.

Inside the indexers, logs are written to **immutable Lucene segments** grouped into daily (or 50 GB) time-partitioned indices. Each segment stores an **inverted index** (`"timeout" -> [doc_4, doc_19, doc_88]` compressed with Roaring Bitmaps) so keyword search finishes in milliseconds. An automated **Index Lifecycle Management (ILM)** controller transitions partitions by age:
1. **Hot Tier (0–3 days, NVMe SSD):** Active writes + fast 5s refresh interval + 1 replica for HA.
2. **Warm Tier (3–30 days, Cheap HDD):** Read-only, `forcemerge` segments down to 1 large file (saves ~40% RAM/disk), move off expensive SSDs.
3. **Cold / Frozen Tier (30–365 days, S3):** Columnar Parquet (or searchable snapshots) stored on object storage—near-zero compute cost until an auditor runs a historical query.

### 3. Structured JSON vs. Unstructured Regex Parsing & PII Scrubbing at Ingest

- **Structured JSON wins:** Parsing 5 million unstructured Apache/Java lines/sec with greedy regex (`Grok`) burns massive CPU and breaks whenever someone edits a log string. Push teams to emit **structured JSON** (`{"ts":..., "service":"pay", "err":"timeout"}`), and only apply fallback regex parsers for legacy third-party binaries (like Nginx).
- **Scrub PII *before* Kafka/Storage:** Never index raw passwords, credit cards, SSNs, or `Authorization: Bearer ...` headers—once PII lands inside an immutable Lucene segment and an S3 Parquet snapshot, GDPR deletion is a nightmare! Run compiled linear-time regex/Aho-Corasick scrubbers (RE2—immune to catastrophic backtracking!) right at the stateless `Ingest Gateway`.

### 4. Multi-Tenant Query Isolation (Stopping the "Noisy Neighbor")

On a shared cluster, one engineer running `*a*b*c*` across 30 days can chew 100% CPU and stall incident alerts for every other team. Defend with four guardrails:
1. **Mandatory tenant & time filters:** Reject any search missing `tenant_id` or an explicit time window.
2. **Dedicated routing / silo tiers:** Small tenants share pooled indices filtered by `routing=tenant_id` (hitting only 1 shard); huge enterprise tenants get dedicated index partitions and node pools.
3. **Per-tenant concurrency & memory circuit breakers:** Cap concurrent queries per tenant (e.g., max 10) and abort any query exceeding its heap/timeout budget (`15s`).
4. **Separate Alerting vs. Ad-Hoc Query Pools:** Route automated PagerDuty alert queries to dedicated coordinator nodes so human ad-hoc regexes never delay outage alerts.

---

## Easy way to remember this

Think of a **hospital records office with a smart mailroom**. Nurses drop notes into a fireproof drop-box (**Shipper + Disk Ring Buffer**) so they never stop treating patients. Mailroom clerks black out patient SSNs with a Sharpie (**Ingest PII Scrubber**) and file today's charts in an indexed desk drawer (**Hot SSD**), last month's boxes in the basement (**Warm HDD**), and last year's microfilm in a cheap warehouse (**Cold S3**)—while limiting each visitor to one folder at a time (**Multi-Tenant Isolation**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Backpressure-Safe Log Shipper (Bounded Ring Buffer) & Ingest PII Scrubber

```python
import re
from collections import deque


class BoundedLogShipper:
    def __init__(self, max_buffer_items=3):
        self.buffer = deque(maxlen=max_buffer_items)  # Bounded ring buffer protects host disk/RAM
        self.dropped_count = 0

    def emit(self, log_line):
        if len(self.buffer) == self.buffer.maxlen:
            self.dropped_count += 1  # Oldest line auto-evicted; app NEVER blocks!
        self.buffer.append(log_line)

    def flush(self, kafka_healthy=True):
        if not kafka_healthy:
            return []  # Hold in local ring buffer until downstream recovers
        sent = list(self.buffer)
        self.buffer.clear()
        return sent


class PIIScrubber:
    RULES = [
        (re.compile(r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"), "[REDACTED_EMAIL]"),
        (re.compile(r"\b(?:\d[ -]*?){13,16}\b"), "[REDACTED_CARD]"),
        (re.compile(r"Bearer\s+[A-Za-z0-9\-._~+/]+=*"), "Bearer [REDACTED_TOKEN]"),
    ]

    def scrub(self, text):
        for pattern, repl in self.RULES:
            text = pattern.sub(repl, text)
        return text


shipper = BoundedLogShipper(max_buffer_items=3)
# Kafka goes down while app emits 5 logs -> ring buffer keeps newest 3, drops 2 safely
for i in range(1, 6):
    shipper.emit(f"evt_{i}: user alice@example.com card 4111-2222-3333-4444 Bearer secretXYZ99")
assert shipper.flush(kafka_healthy=False) == []
assert shipper.dropped_count == 2

# Kafka recovers -> flush & scrub PII at ingest
scrubber = PIIScrubber()
ingested = [scrubber.scrub(line) for line in shipper.flush(kafka_healthy=True)]
assert len(ingested) == 3 and ingested[0].startswith("evt_3:")
assert "alice@example.com" not in ingested[0] and "4111" not in ingested[0] and "secretXYZ99" not in ingested[0]
assert "[REDACTED_EMAIL]" in ingested[0] and "[REDACTED_CARD]" in ingested[0] and "Bearer [REDACTED_TOKEN]" in ingested[0]
print("Lab A PASS: Bounded buffer dropped", shipper.dropped_count, "safely | Scrubbed sample =", ingested[0])
```

### Lab B: Time-Partitioned Inverted Index with Tier Pruning & Multi-Tenant Query Isolation

```python
import re
from collections import defaultdict


class TimePartitionedLogStore:
    def __init__(self, tenant_query_budget=2):
        # (tenant_id, day_str) -> {"tier": ..., "docs": {}, "inv": term -> set(doc_id)}
        self.partitions = {}
        self.tenant_query_budget = tenant_query_budget
        self.tenant_queries_used = defaultdict(int)

    def index_log(self, tenant_id, day_str, tier, doc_id, message):
        key = (tenant_id, day_str)
        part = self.partitions.setdefault(key, {"tier": tier, "docs": {}, "inv": defaultdict(set)})
        part["docs"][doc_id] = message
        for token in re.findall(r"[a-z0-9_]+", message.lower()):
            part["inv"][token].add(doc_id)

    def search(self, tenant_id, term, start_day, end_day):
        if self.tenant_queries_used[tenant_id] >= self.tenant_query_budget:
            raise PermissionError(f"Tenant {tenant_id} exceeded query quota")
        self.tenant_queries_used[tenant_id] += 1

        hits, scanned_partitions = [], 0
        for (t_id, day_str), part in self.partitions.items():
            # Strict tenant isolation + time-range shard pruning!
            if t_id != tenant_id or not (start_day <= day_str <= end_day):
                continue
            scanned_partitions += 1
            for doc_id in sorted(part["inv"].get(term.lower(), ())):
                hits.append((day_str, part["tier"], doc_id, part["docs"][doc_id]))
        return hits, scanned_partitions


store = TimePartitionedLogStore(tenant_query_budget=2)
store.index_log("payments", "2026-12-01", "COLD", 1, "gateway timeout order_10")
store.index_log("payments", "2026-12-18", "WARM", 2, "payment success order_11")
store.index_log("payments", "2026-12-19", "HOT",  3, "db timeout order_12")
store.index_log("ads",      "2026-12-19", "HOT",  4, "bid timeout ad_99")  # Different tenant!

hits, scanned = store.search("payments", "timeout", "2026-12-18", "2026-12-19")
assert len(hits) == 1 and hits[0][2] == 3 and scanned == 2  # Pruned COLD day + isolated from 'ads'

store.search("payments", "success", "2026-12-18", "2026-12-19")
blocked = False
try:
    store.search("payments", "timeout", "2026-12-18", "2026-12-19")  # 3rd query exceeds quota
except PermissionError:
    blocked = True
assert blocked
print("Lab B PASS: Pruned to", scanned, "partitions | Isolated hit =", hits[0], "| Noisy tenant throttled!")
```

### 3 quick variations to try

1. **Priority-aware drop policy:** Modify `BoundedLogShipper` so when the ring buffer is full, it drops `DEBUG`/`INFO` lines first while preserving `ERROR`/`FATAL` logs.
2. **Boolean AND/NOT search:** Extend `TimePartitionedLogStore.search()` to intersect posting sets for `timeout AND order_12 NOT healthcheck`.
3. **Mapping-explosion guard:** Track unique field names per tenant in an indexer dict and automatically route any field beyond 500 keys into an `attributes_flattened` map.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do you prevent a bad developer deploy (logging inside a tight `while` loop) from bankrupting the logging cluster?**  
   Enforce **per-tenant / per-service ingest rate quotas** at the `Ingest Gateway` (token bucket in Redis) and at the shipper agent itself. When a service breaches 10× normal volume, automatically switch it to **sampling** (keep 100% of `ERROR`, sample 1% of `INFO`/`DEBUG`) and fire a quota-burn alert to the owning team.

2. **Why not just store all logs directly in S3 and query them with Athena/Trino (like Grafana Loki) instead of maintaining an expensive OpenSearch inverted index?**  
   Great trade-off! **Loki-style label-only indexing** (index only `{service, env, level}` and grep compressed S3 chunks) cuts storage & RAM costs by **5–10×**, which is awesome when you know the exact service and a narrow 10-minute window. Full **inverted indexes (ELK/OpenSearch)** cost more but shine when you need sub-second needles-in-a-haystack searches (`trace_id` or `user_id` across 200 microservices) and rich facet aggregations.

3. **How do you guarantee a log line isn't lost if an Indexer node crashes right after reading from Kafka?**  
   Disable Kafka auto-commit! The `Indexer Worker` commits the Kafka consumer offset **only after** OpenSearch/Lucene acknowledges the bulk index batch is safely flushed to its write-ahead transaction log (`translog`). On crash, another worker replays from the last committed offset (at-least-once), using a deterministic `doc_id` hash for idempotent deduplication.

4. **What if an application's system clock is skewed by 5 minutes—how does that affect search?**  
   Record **both** `event_ts` (from the app) and `ingest_ts` (stamped by the gateway). Route into time partitions using `ingest_ts` (or clamp wildly future/past `event_ts`) so a misconfigured server set to year `1970` or `2099` never spawns rogue partitions or breaks ILM retention!

5. **How do you support live tail (`tail -f`) in the web UI across 1,000 containers?**  
   Don't poll OpenSearch every second! Attach a lightweight **Live-Tail Fan-Out Service** directly as a Kafka consumer group on `logs.raw`, filter incoming streams in memory by `(tenant_id, service, level)`, and push matching lines straight to the engineer's browser over WebSocket/SSE in `< 500 ms`.

---

## 30-second chapter cheat sheet

- **Protect the app first:** Use a tiny **log shipper + bounded local disk ring buffer** so downstream logging outages never OOM or stall production services.
- **Smooth storms & protect privacy:** Buffer 5× error spikes in **Kafka**, prefer **structured JSON + `flattened` dynamic fields** (no mapping explosion), and **scrub PII at ingest** before logs ever touch storage.
- **Cut storage cost 90%:** Write **time-partitioned inverted indexes** managed by **Hot SSD (0–3d) → Warm HDD (3–30d) → Cold S3 Parquet (30–365d)** ILM tiering.
- **Stop noisy neighbors:** Enforce **mandatory tenant + time-range shard pruning**, per-tenant query quotas, and separate pools for alerts vs. ad-hoc searches.

**Next chapter — Practice 40 — Design a Real-Time Ad Click Aggregation & Billing Pipeline.**

---

## Technical References

- [OpenSearch Documentation: Index State Management (Hot-Warm-Cold Tiering)](https://opensearch.org/docs/latest/im-plugin/ism/index/)
- [Fluent Bit Documentation: Buffering & Backpressure Storage](https://docs.fluentbit.io/manual/administration/buffering-and-storage)
- [Apache Lucene Core: Inverted Index & Immutable Segment Architecture](https://lucene.apache.org/core/)
- [Grafana Loki Architecture: Indexing Labels vs. Full-Text Inverted Indexes](https://grafana.com/docs/loki/latest/get-started/architecture/)
- [Google RE2: Linear-Time Regular Expression Engine (Safe PII Scrubbing)](https://github.com/google/re2)
