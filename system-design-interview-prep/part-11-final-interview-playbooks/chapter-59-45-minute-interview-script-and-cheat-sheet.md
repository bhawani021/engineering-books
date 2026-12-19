# Chapter 59 — The 45-Minute Interview Script & Numbers Cheat Sheet

*System Design Interview Preparation: From Zero to Offer · Part 11 — Final Interview Playbooks*  
**Bhawani Shanker**

> **Where we are:** Step 59 of 60 · Part 11 (Final Interview Playbooks) · Previously: Practice 50 — Enterprise Multi-Agent AI Orchestration & Evaluation Platform · Now: The 45-Minute Interview Script & Numbers Cheat Sheet · Next: Mock Interview Scorecards, Grading Rubric & 30-Day Prep Plan  
> **One-sentence big idea:** Walking into your interview with a memorized 45-minute **R-E-D-S** script, calm recovery phrases, a 1-page numbers sheet, and an instant Pattern Picker eliminates panic so you can think like a calm Staff engineer.

---

## Why a script beats winging it

In a 45-minute system design interview, your biggest enemy is not hard distributed systems—it is **running out of time**. Candidates regularly spend 20 minutes debating database column names and never draw a working end-to-end system.

A repeatable script puts time management on autopilot. You already know what comes at minute 5, minute 10, minute 25, and minute 40—leaving 100% of your mental energy for the actual engineering trade-offs.

```mermaid
flowchart LR
    M1["0-5m: R - Scope & NFRs"] --> M2["5-10m: E - Rounded Math"]
    M2 --> M3["10-25m: D - APIs + Schema + Happy Path"]
    M3 --> M4["25-40m: S - Bottlenecks & Trade-Offs"]
    M4 --> M5["40-45m: Wrap-Up & Questions"]
```

---

## The exact minute-by-minute 45-minute R-E-D-S script

Keep a glanceable timer next to your screen (or glance at the room clock) and hit these five checkpoints every single time.

### Minutes 0–5: R — Requirements & Scope Lock
- **What to write:** 3–4 functional features, 2–3 out-of-scope items, and 3–4 non-functional targets (scale, latency, consistency, availability).
- **Exact opener to say:**  
  *"Before I draw any boxes, let's spend 3–4 minutes agreeing on scope. I'll focus on [Feature 1], [Feature 2], and [Feature 3], and leave [Feature X] out of scope for now. For non-functional goals, should we aim for roughly [100M DAU], sub-200ms reads, and eventual consistency—or do you have different constraints in mind?"*
- **Checkpoint at minute 5:** Stop asking questions and confirm alignment: *"Great—we're locked on scope. I'll do 3 minutes of quick math to size our traffic and storage."*

### Minutes 5–10: E — Back-of-the-Envelope Math
- **What to write:** Write QPS, Read QPS, Peak QPS (`3×`), 5-year storage, and cache RAM (20% of daily hot data) in the top corner of the board.
- **Exact transition to say:**  
  *"We're looking at ~2,000 writes/sec, ~60,000 peak reads/sec, and ~50 TB over 5 years. That tells me three things immediately: reads dominate 30:1 so we need a Redis cache, storage exceeds one node so we'll plan for sharding, and peak writes fit comfortably on a few partitions."*
- **Checkpoint at minute 10:** Never spend more than 5 minutes on arithmetic! Move straight to the design.

### Minutes 10–25: D — High-Level Design (Working End-to-End!)
- **What to do in order:**
  1. **Minute 10–13:** Write 2–3 core APIs (`POST`, `GET`) with request/response fields.
  2. **Minute 13–16:** Sketch 2–3 core tables/entities (only key columns and primary/partition keys—skip `created_by_ip` clutter!).
  3. **Minute 16–23:** Draw the clean happy-path diagram (`Client → LB → Service → Cache/DB/Queue`).
  4. **Minute 23–25:** Trace **one write flow** and **one read flow** aloud with your cursor/marker so the interviewer sees every arrow works.
- **Exact transition to say:**  
  *"That gives us a working end-to-end baseline. Before I dive deeper, I see three clear bottlenecks at 10× scale: [Bottleneck A], [Bottleneck B], and [Bottleneck C]. I'd suggest starting with [Bottleneck A]—does that sound good, or would you prefer another area?"*

### Minutes 25–40: S — Scale, Deep-Dives & Failure Modes
- **What to do:** Spend ~5–7 minutes per deep-dive. Always follow the **3-part Senior pattern**:
  1. **State the failure/bottleneck clearly** (*"At 100k QPS, celebrity user IDs melt one Redis shard"*).
  2. **Compare 2 options with explicit trade-offs** (*"Option A is local in-process cache—fastest, slightly stale for 5s; Option B is key salting across 10 Redis shards—consistent, extra scatter-gather"*).
  3. **Pick one and explain failure recovery** (*"I'll pick Option A with jittered TTLs and circuit breakers if Redis drops"*).

### Minutes 40–45: Wrap-Up & Trade-Offs
- **Exact closer to say:**  
  *"Let me take 30 seconds to summarize. We designed a horizontally scalable system that meets `< 200 ms` reads via [Cache/CDN] and protects writes with [Sharding/Idempotency]. If we had another week in production, I'd add golden-signal dashboards (p99 latency, cache hit rate, consumer lag), chaos failover drills, and multi-region active-active routing. What questions can I answer, or would you like me to clarify any component?"*

---

## Exact phrases to say when stuck or redirected

Even Staff engineers blank out for 10 seconds or get interrupted mid-thought. How you respond is a **huge communication signal**.

| Tricky Moment | Don't Say This | Say This Calmly Instead |
| :--- | :--- | :--- |
| **Mind goes blank** | *"Uh... sorry, I forgot..."* (awkward silence) | *"Give me 15 seconds to think through the write-path failure modes so I give you a clean answer."* |
| **Interviewer redirects you** | *"Wait, let me finish this part first."* | *"Good call—let's pause on sharding and zoom into payment idempotency right now."* |
| **You spot your own bug** | Hide it and hope they miss it | *"Actually, looking at my arrow here, that creates a single point of failure. Let's fix it by adding a queue."* |
| **Asked about a tool you don't know** | Fake it and guess buzzwords | *"I haven't operated Pulsar in production, but based on our needs—durable ordered log with consumer groups—it plays the same role as Kafka here."* |
| **Behind schedule at minute 30** | Rush mumbled words | *"To respect our clock, I'll summarize the notification worker at a high level so we keep 10 full minutes for the database deep-dive."* |
| **Interviewer pushes back on your choice** | Instantly cave or get defensive | *"Fair point—if strict consistency matters more than 50 ms latency here, switching from async replication to synchronous quorum solves that at the cost of write speed."* |

---

## The 1-Page Numbers Cheat Sheet

Review this single section 15 minutes before every interview. Everything here is intentionally rounded for fast mental math.

### 1. Powers of 2 & Byte Sizes

| Power of 2 | Exact Value | Approximate | Unit | Quick Real-World Size |
| :--- | :--- | :--- | :--- | :--- |
| `2^10` | `1,024` | `1 Thousand` (`10^3`) | **1 KB** | 1 tweet / JSON metadata row |
| `2^20` | `1,048,576` | `1 Million` (`10^6`) | **1 MB** | 1 compressed smartphone photo |
| `2^30` | `1,073,741,824` | `1 Billion` (`10^9`) | **1 GB** | 1 hour of compressed HD video |
| `2^40` | `~1.1 × 10^12` | `1 Trillion` (`10^12`) | **1 TB** | 1 million photos (1 NVMe SSD) |
| `2^50` | `~1.1 × 10^15` | `1 Quadrillion` (`10^15`) | **1 PB** | 1 billion photos (Object Storage) |

### 2. QPS, Storage & Cache Shortcuts

- **Seconds per day:** `86,400` → round to **`100,000` (`10^5`)**.
- **1 million requests/day** ≈ **`12 QPS`** (or `10 QPS` quick mental math).
- **100 million requests/day** ≈ **`1,000 QPS`**.
- **Peak QPS** = **`2×` to `3×` average QPS** (use `5×–10×` for flash sales or breaking news).
- **Years in days:** `1 year ≈ 400 days`, `5 years ≈ 2,000 days`.
- **80/20 Cache Rule:** Cache **20% of daily read volume** in Redis RAM to serve ~80% of traffic.
- **Replication overhead:** Multiply raw DB storage by **`3×`** (primary + 2 replicas).

### 3. Single-Node Capacity Benchmarks

| Component | Safe Single-Node Ballpark | When to Scale Out / Shard |
| :--- | :--- | :--- |
| **Stateless API Server** | `1,000 – 5,000 RPS` (I/O bound) | Add instances behind L7 Load Balancer |
| **PostgreSQL / MySQL** | `5k–10k writes/s`, `20k–50k reads/s`, `~2–10 TB` | Add Read Replicas first; shard when writes or disk hit limit |
| **Redis (In-Memory)** | `50k–100k ops/s`, `64–256 GB RAM` | Redis Cluster sharding + replicas for hot keys |
| **Kafka (1 Broker / 1 Partition)** | `~10–50 MB/s` per partition; `~100k+ msgs/s` per broker | Add partitions by shard key (e.g., `user_id`) |
| **Object Storage (S3/GCS)** | Effectively unlimited storage; `~3.5k PUT / 5.5k GET` per prefix | Prefix partitioning + CloudFront/CDN in front |
| **WebSocket Gateway** | `50k–100k` concurrent open connections / node | Horizontal gateway fleet + Redis/Kafka pub-sub |

### 4. The Latency Ladder

```mermaid
flowchart LR
    L1["RAM Read (0.0001 ms)"] --> SSD["NVMe SSD Read (0.1 ms)"]
    SSD --> DC["Same-DC RPC (0.5 ms)"]
    DC --> HDD["HDD Seek (10 ms)"]
    HDD --> US["Cross-US RTT (50 ms)"]
    US --> Ocean["US to EU RTT (150 ms)"]
    Ocean --> LLM["LLM First Token (500-800 ms)"]
```

---

## Quick Pattern Picker: "If the interviewer says X, draw Y"

Use this lookup table during minutes 5–15 to translate clues directly into proven building blocks.

| Interviewer Clue ("Says X") | Pattern to Draw ("Draw Y") | Chapter Ref |
| :--- | :--- | :--- |
| *"Read-heavy (100:1), low latency"* | **CDN + Redis Cache-Aside + Read Replicas** | Ch 4, 5, 9 |
| *"Celebrity / viral hot key"* | **Hybrid Fan-Out (Push for normal, Pull for celebs) + Local L1 Cache** | Ch 8, 13 |
| *"Money, inventory, no double-charge"* | **ACID SQL + Idempotency Key + Double-Entry Ledger + Outbox** | Ch 6, 24, 25 |
| *"Prevent two users booking the same seat"* | **Redis TTL Hold + SQL Optimistic Locking (`WHERE version = v`) / `FOR UPDATE`** | Ch 23 |
| *"100k+ writes/sec (logs, metrics, clicks)"* | **Kafka Buffer + LSM-Tree / Time-Series DB (Cassandra / ClickHouse)** | Ch 5, 26 |
| *"Instant chat / typing / online status"* | **Stateful WebSocket Gateways + Session Registry + Pub/Sub + Heartbeats** | Ch 7, 14 |
| *"Autocomplete / typeahead `< 50 ms`"* | **In-Memory Trie (Top-K cached per prefix) + Client Debounce (150 ms)** | Ch 7, 16 |
| *"Find nearby drivers / restaurants"* | **Geohash / H3 Hex Grid + In-Memory Spatial Index (Redis GEO)** | Ch 7, 20, 21 |
| *"Huge file/video upload & playback"* | **Pre-Signed S3 URLs + Chunked Resumable Upload + Async Transcode (HLS/DASH) + CDN** | Ch 18, 19 |
| *"Block bots / enforce API quotas"* | **API Gateway + Redis Lua Token Bucket / Sliding Window Counter** | Ch 3, 10 |
| *"Unique sortable 64-bit IDs"* | **Snowflake ID (`Timestamp + Datacenter + Machine + Sequence`)** | Ch 12 |
| *"Enterprise AI chat over private docs"* | **Pre-Filtered ACL + Hybrid Search (BM25 + HNSW) + Reranker + SSE + Semantic Cache** | Ch 28 |

---

## Easy way to remember this

Think of an **airline pilot before takeoff**. Even a captain with 20,000 flight hours never relies on memory alone—they run the exact same **5-step pre-flight checklist** (`R → E → D → S → Wrap-Up`), know their exact speed/altitude limits (**Numbers Cheat Sheet**), and have instant muscle memory for every warning light (**Pattern Picker**). The checklist doesn't make you robotic—it keeps you calm under turbulence!

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Instant Back-of-the-Envelope Capacity & Bottleneck Estimator

```python
import math


def estimate_system(dau, writes_per_user_day, reads_per_user_day, record_kb, peak_mult=3, years=5):
    seconds_per_day = 100_000  # Mental-math shortcut!
    days_total = years * 400   # Rounded slightly up for safety

    daily_writes = dau * writes_per_user_day
    daily_reads = dau * reads_per_user_day
    write_qps = daily_writes / seconds_per_day
    read_qps = daily_reads / seconds_per_day
    peak_write = write_qps * peak_mult
    peak_read = read_qps * peak_mult

    raw_storage_gb = (daily_writes * record_kb) / (1024 * 1024) * days_total
    replicated_tb = (raw_storage_gb * 3) / 1024
    cache_ram_gb = (daily_reads * 0.20 * record_kb) / (1024 * 1024)  # 80/20 rule (unique approx)

    decisions = []
    if peak_read > 20_000 or (read_qps / max(write_qps, 1)) >= 10:
        decisions.append("Add Redis Cache + Read Replicas")
    if peak_write > 10_000 or replicated_tb > 10:
        decisions.append("Shard Primary Database")
    if peak_write > 50_000:
        decisions.append("Buffer Writes with Kafka Queue")

    return {
        "peak_write_qps": math.ceil(peak_write),
        "peak_read_qps": math.ceil(peak_read),
        "storage_5yr_replicated_tb": round(replicated_tb, 2),
        "cache_ram_gb": round(cache_ram_gb, 2),
        "decisions": decisions,
    }


twitter_est = estimate_system(dau=100_000_000, writes_per_user_day=2, reads_per_user_day=20, record_kb=1)
assert twitter_est["peak_write_qps"] == 6000
assert twitter_est["peak_read_qps"] == 60000
assert "Add Redis Cache + Read Replicas" in twitter_est["decisions"]
assert "Shard Primary Database" in twitter_est["decisions"]

small_app = estimate_system(dau=100_000, writes_per_user_day=1, reads_per_user_day=5, record_kb=1)
assert small_app["decisions"] == []  # Fits cleanly on one PostgreSQL box!
print(f"Lab A PASS: Twitter={twitter_est['decisions']} | SmallApp={small_app['decisions']}")
```

### Lab B: 45-Minute Clock Pacer & Instant Pattern Picker

```python
SCHEDULE = [
    (0, 5, "R: Requirements & Scope Lock"),
    (5, 10, "E: Back-of-the-Envelope Math"),
    (10, 25, "D: APIs, Schema & High-Level Flow"),
    (25, 40, "S: Scale, Deep-Dives & Failure Modes"),
    (40, 45, "Wrap-Up: Summary, Observability & Q&A"),
]

PATTERNS = {
    "strict_money": "ACID SQL + Idempotency Key + Double-Entry Ledger + Outbox",
    "geo": "Geohash / H3 Hex Grid + In-Memory Spatial Index",
    "realtime_chat": "WebSocket Gateways + Session Registry + Pub/Sub",
    "celebrity_hotkey": "Hybrid Fan-Out (Push + Pull) + Local L1 Cache",
    "high_write_stream": "Kafka Partitioned Log + Time-Series / LSM Store",
    "ai_rag": "Pre-Filtered ACL + BM25/HNSW Hybrid + Reranker + SSE + Semantic Cache",
}


def current_phase(minute):
    for start, end, label in SCHEDULE:
        if start <= minute < end:
            return label
    return "Interview Complete"


def pick_patterns(clues):
    return [PATTERNS[c] for c in clues if c in PATTERNS]


assert current_phase(3) == "R: Requirements & Scope Lock"
assert current_phase(18) == "D: APIs, Schema & High-Level Flow"
assert current_phase(32) == "S: Scale, Deep-Dives & Failure Modes"
assert current_phase(42) == "Wrap-Up: Summary, Observability & Q&A"

picked = pick_patterns(["strict_money", "ai_rag"])
assert len(picked) == 2
assert "Double-Entry Ledger" in picked[0]
assert "Pre-Filtered ACL" in picked[1]
print("Lab B PASS: 45-minute R-E-D-S pacer & Pattern Picker verified")
```

### 3 quick variations to try

1. **Bandwidth estimator:** Extend `estimate_system` with `avg_media_mb` to compute egress bandwidth in `Gbps` (`MB/s × 8 / 1000`) and flag `"Add CDN"` whenever egress exceeds `1 Gbps`.
2. **Pacing alert:** Add a `check_pacing(minute, has_diagram)` helper that prints a warning if `minute >= 22` and `has_diagram is False`.
3. **Quiz mode:** Randomly pick 3 clues from `PATTERNS`, print only the clue names, and challenge yourself to recite the exact architecture pattern aloud in under 10 seconds!

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if the interviewer gives a very tiny prompt like *"Design a system"* or says *"You decide the scale"*?**  
   Propose sensible, round defaults immediately instead of asking 15 open-ended questions! Say: *"I'll assume 50M DAU, 10:1 read-to-write ratio, and `< 200 ms` p99 latency—feel free to bump those up or down."* Interviewers love candidates who take initiative.

2. **Should I write out exact SQL `CREATE TABLE` syntax and full JSON schemas?**  
   No—writing verbose boilerplate wastes 8 precious minutes. List only the table name, primary/partition key, and 3–4 critical columns (`user_id`, `status`, `version`, `created_at`), and explain *why* you picked that index or shard key.

3. **What if my math shows everything fits on a single PostgreSQL server?**  
   Say it out loud proudly! *"At 500 QPS and 200 GB over 5 years, a single primary PostgreSQL instance with 1 standby replica easily handles this—I won't over-engineer sharding yet. If we grow 100×, here is how we'd shard."* Restraint is a huge L5/L6 green flag.

4. **How much should I talk while drawing on a virtual whiteboard (Excalidraw / Miro)?**  
   Narrate continuously in short, plain sentences (*"Next I'm adding Kafka between the API and workers so traffic spikes don't drop writes"*). Silence for more than 20 seconds makes interviewers wonder if you are lost.

5. **What if I finish my design 10 minutes early?**  
   Never say *"I'm done!"* and sit quietly. Proactively cover **production readiness**: failure modes (what if a region dies?), observability (which 3 metrics trigger a pager alert?), data migration / backfills, and cost optimization.

---

## 30-second chapter cheat sheet

- **45-minute clock:** `0–5m` Requirements → `5–10m` Math → `10–25m` Working End-to-End Design → `25–40m` Bottlenecks & Trade-Offs → `40–45m` Recap & Ops.
- **Golden rule:** Have a **complete working baseline by minute 25** and always connect your math directly to the boxes you draw.
- **Must-know numbers:** `1 day ≈ 10^5 s`, `100M req/day ≈ 1k QPS`, Peak = `3×`, RAM `0.0001 ms` / SSD `0.1 ms` / Same-DC `0.5 ms` / Cross-Ocean `150 ms`, Postgres `~5k–10k writes/s`, Redis `~50k–100k ops/s`.
- **When stuck:** Pause cleanly for 15 seconds, own mistakes immediately, and pivot gracefully when redirected.
- **Pattern Picker:** Map every clue (*read-heavy, strict money, hot key, geo, realtime, AI RAG*) to its proven building blocks in seconds.

**Next chapter — Mock Interview Scorecards, Grading Rubric & 30-Day Prep Plan.**

---

## Technical References

- [Colin Scott / Jeff Dean: Interactive Latency Numbers Every Programmer Should Know](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
- [Google SRE Book: Monitoring Distributed Systems (The Four Golden Signals)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [AWS Well-Architected Framework: Reliability & Performance Efficiency Pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Kleppmann: Designing Data-Intensive Applications (O'Reilly)](https://dataintensive.net/)
- [System Design Primer (Donne Martin, GitHub)](https://github.com/donnemartin/system-design-primer)
