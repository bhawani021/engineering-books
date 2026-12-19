# Chapter 2 — Requirements and Back-of-the-Envelope Math

*System Design Interview Preparation: From Zero to Offer · Part 1 — Start Here: How System Design Interviews Work & Core Building Blocks*  
**Bhawani Shanker**

> **Where we are:** Step 2 of 60 · Part 1 (Foundations & Building Blocks) · Previously: How to Crack Any System Design Interview (R-E-D-S) · Now: Gathering requirements and doing fast back-of-the-envelope math · Next: Core Building Blocks Part 1: Traffic & Compute  
> **One-sentence big idea:** Asking five focused questions and doing two minutes of rounded math tells you almost every major box your architecture needs before you draw a single line.

---

## Why guessing numbers beats exact arithmetic

Imagine you are throwing a backyard dinner party. You do not need to know if 48 or 53 guests are coming to plan the night. You only need to know whether you are cooking for **5 people, 50 people, or 5,000 people**.

Five people need one stove. Fifty people need a caterer. Five thousand people need a stadium.

System design estimations work the exact same way. Interviewers do not care if your answer is 11.5 QPS or 12 QPS. They care whether you recognize that **100 QPS fits on one cheap server**, while **100,000 QPS needs load balancers, caching, and sharding**.

---

## The 5 clarifying questions that impress every interviewer

In the first 5 minutes (**R** in R-E-D-S), ask these five crisp questions. They cover both **functional** (what it does) and **non-functional** (how well it performs) requirements without wasting time.

| # | Question to Ask | Category | Why It Changes Your Design |
| :--- | :--- | :--- | :--- |
| **1** | *"What are the top 2–3 user flows we should focus on, and what is out of scope?"* | Functional | Keeps you from designing 10 features in 45 minutes |
| **2** | *"How many daily active users (DAU) and requests should we design for?"* | Scale | Decides single-node vs. distributed architecture |
| **3** | *"Is this system mostly reads, mostly writes, or balanced?"* | Traffic Shape | Read-heavy → caches & replicas; Write-heavy → queues & LSM stores |
| **4** | *"Do we need strict consistency, or is slight staleness okay?"* | Consistency | Bank balance needs ACID SQL; social feed tolerates 2-second delay |
| **5** | *"What are our latency and availability targets, and are users global?"* | SLA / Geo | Low global latency (< 100 ms) signals CDN + multi-region |

```mermaid
flowchart TD
    Q["5 Clarifying Questions"] --> F["Functional: 3 Core Flows"]
    Q --> NF["Non-Functional: Scale, Read/Write, Consistency, Latency"]
    NF --> R1["Read-Heavy -> Cache + Read Replicas"]
    NF --> W1["Write-Heavy -> Queue + Sharded Store"]
    NF --> C1["Strict Consistency -> Relational DB (ACID)"]
    NF --> G1["Global + Fast -> CDN + Edge Routing"]
```

Notice how clean this is: every answer directly points to an architectural decision later in the interview.

---

## Mental-math shortcuts you can do in your head

Under interview pressure, dividing by `86,400` seconds in a day is a trap. Round aggressively to powers of 10! Being off by 15% does not change a single architecture choice.

### The 5 Golden Shortcuts

1. **1 day ≈ `100,000` seconds (`10^5`)** — Actual is `86,400`, which is close enough for fast division.
2. **1 million requests/day ≈ `12` QPS** (or just say `10` QPS using `10^6 / 10^5`).
3. **100 million requests/day ≈ `1,000` QPS** (`10^8 / 10^5`).
4. **Peak traffic = `2×` to `3×` average QPS** (lunchtime, breaking news, or evening spikes).
5. **Storage growth:** `1 year ≈ 365 days ≈ 400 days` (round up slightly for safety), and `5 years ≈ 2,000 days`.

### Quick Byte-Size Ladder (Powers of 10)

| Unit | Approx Bytes | Everyday Example |
| :--- | :--- | :--- |
| **1 KB** | `10^3` (1 thousand) | One short tweet or JSON metadata row |
| **1 MB** | `10^6` (1 million) | One compressed smartphone photo |
| **1 GB** | `10^9` (1 billion) | One 1-hour compressed HD video |
| **1 TB** | `10^12` (1 trillion) | 1 million photos (fits on 1 modern SSD) |
| **1 PB** | `10^15` (1 quadrillion) | 1 billion photos (needs object storage like S3) |

### Worked Example: Designing a Mini-Twitter (in 90 seconds)

Suppose the interviewer gives you **100M DAU**. Each user posts **2 tweets/day** and reads **20 timelines/day**. Each tweet record is **1 KB**.

- **Write QPS:** `100M × 2 = 200M writes/day` → `200M / 10^5 = 2,000 writes/sec` (Peak `3×` ≈ **6,000 writes/sec**).
- **Read QPS:** `100M × 20 = 2B reads/day` → `2B / 10^5 = 20,000 reads/sec` (Peak `3×` ≈ **60,000 reads/sec**).
- **Read-to-Write Ratio:** `10:1` read-heavy → we definitely want a **Redis cache** for hot timelines!
- **Daily Storage:** `200M tweets × 1 KB = 200 GB/day`.
- **5-Year Storage:** `200 GB × 2,000 days = 400 TB` (with `3×` replication ≈ **1.2 PB**) → too big for one DB node; we need **sharding**.

```mermaid
flowchart LR
    DAU["100M DAU"] --> W["Write: 2k avg / 6k peak QPS"]
    DAU --> R["Read: 20k avg / 60k peak QPS"]
    DAU --> S["5-Yr Storage: ~400 TB raw (1.2 PB w/ 3x)"]
    R --> D1["Decision: Add Redis Cache"]
    S --> D2["Decision: Shard Database"]
```

---

## The 8 Latency & Storage numbers every engineer should memorize

Adapted from Jeff Dean's famous "Numbers Every Programmer Should Know," these eight ballpark numbers help you spot impossible latency claims immediately.

| # | Operation / Limit | Ballpark Number | Why It Matters in Interviews |
| :--- | :--- | :--- | :--- |
| **1** | **Memory (RAM) read** | `~100 ns` (`0.0001 ms`) | RAM is insanely fast; in-memory caches like Redis fly |
| **2** | **SSD random read** | `~100 µs` (`0.1 ms`) | ~1,000× slower than RAM, still great for DB indexes |
| **3** | **Same-datacenter network hop** | `~0.5 ms` | Microservice calls inside one region are cheap |
| **4** | **HDD disk seek** | `~10 ms` | ~100× slower than SSD; avoid random HDD seeks in hot paths |
| **5** | **Cross-continent round trip (US ↔ EU)** | `~150 ms` | Speed of light cannot be cheated; use CDNs & regional caches |
| **6** | **Single PostgreSQL/MySQL write capacity** | `~5k–10k writes/sec` | Above this, start thinking about sharding or write batching |
| **7** | **Single Redis node throughput** | `~50k–100k ops/sec` | One cache node absorbs massive read traffic |
| **8** | **Single modern DB server storage** | `~1 TB – 10 TB` | Once you cross a few terabytes, plan to partition data |

**Quick sanity check:** If a user in London calls a server in California and makes 4 sequential database round trips across the Atlantic, that is `4 × 150 ms = 600 ms` in network travel alone—before your code even runs! That single fact justifies putting read replicas or a CDN closer to users.

```mermaid
flowchart LR
    RAM["RAM Read (0.0001 ms)"] --> SSD["SSD Read (0.1 ms)"]
    SSD --> DC["Same-DC Hop (0.5 ms)"]
    DC --> HDD["HDD Seek (10 ms)"]
    HDD --> Ocean["Cross-Ocean RTT (150 ms)"]
```

---

## Two bonus shortcuts: Cache Memory & Bandwidth

Two quick follow-ups show up constantly in media-heavy and read-heavy interviews:

1. **The 80/20 Cache Sizing Rule:** In almost every consumer app, **20% of daily data drives 80% of all reads**. To size Redis RAM, calculate `1 day of read data × 0.20`.
   - *Example:* If 200M tweets (`1 KB` each) are read per day, `200 GB × 0.20 = 40 GB` of Redis RAM easily fits on one standard memory-optimized server!
2. **Bandwidth Math (`QPS × Payload Size`):** Only compute bandwidth for photos, videos, or file uploads.
   - *Example:* `1,000 photo uploads/sec × 1 MB = 1 GB/sec` (`8 Gbps`) ingress—way too heavy to push through one small app server, which immediately justifies direct-to-S3 pre-signed URLs.

### Side-by-Side Sanity Check: 3 Classic Interview Prompts

| System Prompt | Traffic Shape | Dominant Bottleneck | First Architecture Trigger |
| :--- | :--- | :--- | :--- |
| **URL Shortener** | `100:1` read-heavy | Hot redirect reads | Redis Cache + CDN |
| **Instagram / TikTok** | Huge media downloads | Bandwidth & blob storage | S3 + CDN + Pre-signed uploads |
| **Chat App (WhatsApp)** | High concurrent connections + writes | Open sockets & message storage | Stateful WebSockets + LSM DB |

### Four Common Estimation Traps to Avoid

| Trap | Why It Trips Candidates | Quick Fix |
| :--- | :--- | :--- |
| **Mixing bits vs. bytes** | Network speeds use **Gbps** (bits), files use **GB** (bytes) | Remember `1 Byte = 8 bits` (`1 GB/s = 8 Gbps`) |
| **Forgetting peak traffic** | Averages hide evening spikes and viral bursts | Always multiply average QPS by `2×–3×` |
| **Forgetting replication** | Raw storage underestimates real disk cost by `3×` | Multiply 5-year raw storage by `3` for replicas |
| **Doing math nobody uses** | Spending 12 minutes calculating unused numbers wastes time | Only compute Read QPS, Write QPS, and Storage |

---

## Easy way to remember this

Use the **5-10-3 Rule** for fast interview math:

- **5** clarifying questions first (Flows, Scale, Read/Write, Consistency, Latency).
- **10^5** seconds in a day (drop 5 zeros from daily requests to get QPS).
- **3×** multiplier for **Peak traffic** and **Replication storage** (`Peak = 3× avg`, `Replicated Storage = 3× raw`).

And for latency, remember the **0.1 → 0.5 → 10 → 150** ladder (in milliseconds):
- SSD read: **0.1 ms**
- Same-DC network: **0.5 ms**
- HDD seek: **10 ms**
- Across the ocean: **150 ms**

---

## Hands-on Labs

### Lab A: Back-of-the-Envelope Capacity Estimator

This script compares exact daily QPS (`86,400` sec/day) against the interview shortcut (`100,000` sec/day), and computes peak QPS, 5-year replicated storage, and required cache/sharding decisions.

```python
def estimate_system(dau, writes_per_user, reads_per_user, record_kb, peak_mult=3, replicas=3):
    daily_writes = dau * writes_per_user
    daily_reads = dau * reads_per_user

    # Shortcut vs exact QPS
    write_qps_shortcut = daily_writes / 100_000
    write_qps_exact = daily_writes / 86_400
    read_qps_shortcut = daily_reads / 100_000

    peak_read_qps = read_qps_shortcut * peak_mult
    daily_gb = (daily_writes * record_kb) / 1_000_000
    five_year_replicated_tb = (daily_gb * 2_000 * replicas) / 1_000

    return {
        "write_qps_shortcut": round(write_qps_shortcut, 1),
        "write_qps_exact": round(write_qps_exact, 1),
        "peak_read_qps": round(peak_read_qps, 1),
        "five_year_tb": round(five_year_replicated_tb, 1),
        "needs_cache": peak_read_qps > 10_000,
        "needs_sharding": five_year_replicated_tb > 10,
    }

res = estimate_system(dau=100_000_000, writes_per_user=2, reads_per_user=20, record_kb=1)
error_pct = abs(res["write_qps_shortcut"] - res["write_qps_exact"]) / res["write_qps_exact"]

assert error_pct < 0.15
assert res["peak_read_qps"] == 60_000.0
assert res["five_year_tb"] == 1_200.0
assert res["needs_cache"] and res["needs_sharding"]
print("Estimate:", res, f"| Shortcut diff: {error_pct:.1%}")
print("PASS")
```

### Lab B: End-to-End Latency Budget Simulator

This script models how cross-continent network calls vs. local caching change total request latency using the memorized latency numbers.

```python
LATENCY_MS = {
    "ram_read": 0.0001,
    "ssd_read": 0.1,
    "same_dc_rtt": 0.5,
    "hdd_seek": 10.0,
    "cross_ocean_rtt": 150.0,
}

def compute_latency_ms(steps):
    return round(sum(LATENCY_MS[step] for step in steps), 2)

# Bad path: London user -> US app -> 2 cross-ocean calls + HDD query
slow_path = ["cross_ocean_rtt", "cross_ocean_rtt", "hdd_seek", "same_dc_rtt"]
# Good path: Edge/same-region app -> Redis in RAM (same DC)
fast_path = ["same_dc_rtt", "ram_read", "same_dc_rtt"]

slow_ms = compute_latency_ms(slow_path)
fast_ms = compute_latency_ms(fast_path)

assert slow_ms > 300.0
assert fast_ms < 5.0
assert slow_ms / fast_ms > 200
print(f"Slow path: {slow_ms} ms | Fast cached path: {fast_ms} ms")
print("PASS")
```

### 3 Quick Practice Ideas
1. Estimate QPS and 5-year storage for a **URL Shortener** with 50M new URLs/month and a 100:1 read/write ratio.
2. Estimate bandwidth (MB/sec) for a **Photo App** where 20M users upload 2 photos/day at 1 MB each.
3. Practice linking every number to a decision: *"Because peak writes are only 500 QPS, one Postgres primary can easily handle writes without sharding."*

---

## 5 Realistic Interview Follow-Up Q&As

**Q1: What if I make an arithmetic slip on the whiteboard?**  
Do not panic. Catch it, fix it aloud, and move on: *"Oops, that's 200 GB, not 20 GB—so over 5 years that's 400 TB, which reinforces our decision to shard."* Interviewers test reasoning, not human calculators.

**Q2: How much time should I spend on estimations?**  
Cap it at 3 to 5 minutes. Only compute the numbers you will actually use (usually Read QPS, Write QPS, and Storage). Skip bandwidth unless you are designing video, photo, or file-sync systems.

**Q3: Should I ask the interviewer for DAU, or propose my own number?**  
Ask first (*"Should we assume around 50M daily active users?"*). Proposing a reasonable anchor shows confidence and saves back-and-forth time.

**Q4: Why do we multiply average QPS by 2×–3× for peak?**  
Traffic is never flat across 24 hours. Most apps see big spikes during waking hours, commuter times, or viral events. Designing only for the daily average guarantees outages during peak hours.

**Q5: When does consistency really need to be strict vs. eventual?**  
Use **strict consistency** when wrong data causes real harm or double-spending (payments, seat bookings, inventory counts). Use **eventual consistency** when a 1–2 second delay is invisible to users (likes, view counts, social feeds).

---

## 30-second chapter cheat sheet

- **5 Questions:** Core flows (and out-of-scope), DAU/scale, read-vs-write ratio, consistency need, latency/geo targets.
- **Fast QPS math:** Divide daily volume by `10^5` (`1M/day ≈ 10–12 QPS`); multiply by `2×–3×` for peak.
- **Fast Storage math:** `1 KB` = text row, `1 MB` = photo, `1 TB` = 1M photos; `5 years ≈ 2,000 days`; multiply by `3×` for replicas.
- **8 Key numbers:** RAM `100 ns`, SSD `0.1 ms`, Same-DC `0.5 ms`, HDD `10 ms`, Cross-ocean `150 ms`; single DB `~5k–10k writes/s` & `~1–10 TB`; single Redis `~50k–100k ops/s`.
- **Golden rule:** Every number must unlock an architecture decision (cache, shard, CDN, or queue).

**Next chapter — Core Building Blocks Part 1: Traffic & Compute.**

---

## Technical References

1. Jeff Dean (Google) — *Numbers Everyone Should Know (Latency Numbers)*: https://colin-scott.github.io/personal_website/research/interactive_latency.html
2. Google Cloud Architecture Center — *Capacity Planning and Estimation*: https://cloud.google.com/architecture
3. AWS Well-Architected Performance Efficiency Pillar — *Selection and Trade-offs*: https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/welcome.html
4. High Scalability — *Latency and Throughput Reference Guides*: http://highscalability.com/
5. Kleppmann, Martin — *Designing Data-Intensive Applications (Reliability, Scalability, Maintainability)*: https://dataintensive.net/
