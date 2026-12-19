# Chapter 32 — Practice 24 — Design an Uptime & API Health Monitoring Service (Pingdom)

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 32 of 60 · Practice 24 of 50 (Level 1 — Beginner) · Previously: Feature Flag & Dynamic Config Service (Practice 23) · Now: Uptime & API Health Monitoring Service · Next: Real-Time Gaming Leaderboard Service  
> **One-sentence big idea:** Distribute scheduled HTTP/TCP health checks across multi-region probe workers using **consistent hashing**, and confirm every outage via a **2-of-3 multi-region quorum + hysteresis** so you never wake an on-call engineer at 3 AM for a single-region network blip.

When a company's website or checkout API goes down, every minute costs money and trust. Uptime monitors like Pingdom, UptimeRobot, or Datadog Synthetics probe endpoints from around the globe every 30–60 seconds, track 99.95% SLA dashboards, and page on-call engineers immediately. The hard part is not sending `GET https://site.com`—it is **zero false alarms** and **rock-solid scheduling** across millions of checks!

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

### Functional Requirements
1. **Register health checks:** Users configure HTTP/HTTPS, TCP, or DNS checks with target URL, interval (`30s`, `1m`, `5m`), timeout (`5s`), expected status code (`200`), optional response substring, and selected probe regions.
2. **Global multi-region probing:** Execute checks reliably from multiple geographic regions (`us-east`, `eu-west`, `ap-south`).
3. **Confirmed outage alerting:** Send alerts (Slack, PagerDuty, Email, Webhook) when an endpoint goes `DOWN` and a recovery notice when it returns `UP`, without false alarms or alert spam.
4. **Uptime SLA & latency reports:** Display live status pages, response time charts (DNS/TLS/TTFB), and monthly uptime percentages (e.g., `99.98%`).

### Non-Functional Requirements
- **Zero false positives:** A fiber cut in one probe datacenter must **never** page 50,000 customers! Require cross-region confirmation.
- **Accurate scheduling:** A 60-second check should fire within `±2s` of its interval and never get silently dropped if a worker crashes.
- **High write throughput for results:** Checking 1 million endpoints every minute produces ~16,700 check results/sec continuously.
- **Scale target:** 1 million active monitors, average 60s interval, 3 probe regions per check (~50,000 probes/sec globally).

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Total Probes / Sec** | 1M checks × 3 regions ÷ 60s | **~50,000 probes/sec** |
| **Per-Region Probe Load** | 50,000 ÷ 3 regions (or ÷ 10 regions) | **~5k–17k probes/sec** |
| **Raw Check Result Size** | `{check_id, region, ts, status, ms, err}` | **~80 bytes / result** |
| **Daily Raw Result Storage** | 50,000 × 86,400 × 80 B | **~345 GB / day** |
| **1-Year Storage (Compressed TSDB)** | 345 GB × 365 × 0.15 (compression + rollups) | **~18.9 TB / year** |
| **Inbound Result Bandwidth** | 50,000 × 80 B | **~4 MB/sec** |
| **Monitor Config Memory** | 1M checks × 500 B | **~500 MB total RAM** |

Two numbers jump right off the page: all 1 million monitor configs fit in just **500 MB of RAM**, while raw check results are **345 GB/day**—meaning we need a **Time-Series Database (TSDB)** with automatic rollups and retention policies, not plain PostgreSQL rows!

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### REST APIs

| Method & Endpoint | Request Payload / Params | Response | Notes |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/monitors` | `{url, method, interval_sec, timeout_ms, regions[], expected_status}` | `201 Created` `{monitor_id}` | Validates URL & SSRF blocklist |
| `GET /api/v1/monitors/{id}/sla` | Query: `?from=2026-11-01&to=2026-12-01` | `200 OK` `{uptime_pct, p95_ms, incidents[]}` | Reads pre-aggregated TSDB rollups |
| `GET /api/v1/monitors/{id}/incidents` | Query: `?limit=20` | `200 OK` `{incidents: [...]}` | Active & historical confirmed outages |
| `POST /api/v1/monitors/{id}/pause` | `{paused: true}` | `200 OK` `{status: "PAUSED"}` | Maintenance window suppression |

### High-Level Architecture

```mermaid
flowchart LR
    User["Customer / Status Page"] --> API["Monitor Control API"]
    API --> MetaDB["PostgreSQL (Monitors, Incidents, Alert Rules)"]
    API --> Ring["Coordinator / Consistent Hash Ring"]
    Ring -->|"Assigned Slice"| P1["Probe Worker Pool (us-east)"]
    Ring -->|"Assigned Slice"| P2["Probe Worker Pool (eu-west)"]
    Ring -->|"Assigned Slice"| P3["Probe Worker Pool (ap-south)"]
    P1 & P2 & P3 -->|"Check Result Events"| Kafka["Kafka (probe-results)"]
    Kafka --> TSDB["Time-Series DB (TimescaleDB / ClickHouse)"]
    Kafka --> AlertEng["Quorum & Hysteresis Alert Engine"]
    AlertEng --> Redis["Redis (Recent Probe State Window)"]
    AlertEng --> MetaDB
    AlertEng --> Notify["Notification Service (PagerDuty / Slack / Webhook)"]
```

**Flow in one breath:** Customers save monitor configs in PostgreSQL. Regional Probe Workers claim disjoint slices of monitors via consistent hashing, run HTTP/TCP checks on schedule, and publish lightweight results to Kafka. Two independent consumers read Kafka: one writes compressed metrics/rollups to the TSDB, and the **Alert Engine** runs 2-of-3 region quorum + flapping suppression before opening an incident and firing a single alert.

### UML Design

#### Core Domain & Probing Service Class Diagram

```mermaid
classDiagram
    class MonitorConfig {
        +long monitorId
        +string url
        +int intervalSec
        +int timeoutMs
        +int expectedStatus
        +List~string~ regions
        +bool paused
    }
    class ProbeResult {
        +long monitorId
        +string region
        +timestamp checkedAt
        +bool ok
        +int httpStatus
        +int latencyMs
        +string errorCode
    }
    class ProbeScheduler {
        -ConsistentHashRing ring
        -TimingWheel wheel
        +syncAssignments(nodeId) void
        +executeProbe(config) ProbeResult
    }
    class QuorumAlertEngine {
        -StateStore stateWindow
        -IncidentRepo incidentRepo
        -Notifier notifier
        +onProbeResult(result) void
        -hasOutageQuorum(monitorId) bool
        -checkHysteresis(monitorId, nextState) bool
    }
    class Incident {
        +long incidentId
        +long monitorId
        +string state
        +timestamp openedAt
        +timestamp resolvedAt
        +string confirmedRegions
    }
    ProbeScheduler --> MonitorConfig : schedules
    ProbeScheduler ..> ProbeResult : emits
    QuorumAlertEngine --> ProbeResult : consumes
    QuorumAlertEngine --> Incident : opens / resolves
```

#### Incident & Flapping Suppression State Diagram (`stateDiagram-v2`)

```mermaid
stateDiagram-v2
    [*] --> UP
    UP --> SUSPECT : 1 region fails (start fast confirm check)
    SUSPECT --> UP : Confirm check succeeds (no page sent!)
    SUSPECT --> DOWN : 2-of-3 regions fail for K consecutive checks (OPEN INCIDENT + PAGE)
    DOWN --> RECOVERING : >= 2 regions succeed (1st healthy round)
    RECOVERING --> DOWN : Fails again (stay in same incident, no duplicate page)
    RECOVERING --> UP : Healthy for M consecutive rounds (RESOLVE INCIDENT + RECOVERY NOTICE)
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    MONITORS ||--o{ INCIDENTS : "triggers"
    MONITORS ||--o{ ALERT_CHANNELS : "notifies"
    MONITORS ||--o{ CHECK_ROLLUPS_1M : "summarizes into"

    MONITORS {
        bigint monitor_id PK
        bigint tenant_id
        varchar target_url
        int interval_sec
        int timeout_ms
        int expected_status
        varchar status
        boolean paused
        timestamp created_at
    }
    INCIDENTS {
        bigint incident_id PK
        bigint monitor_id FK
        varchar state
        varchar failed_regions
        varchar root_error
        timestamp opened_at
        timestamp resolved_at
    }
    ALERT_CHANNELS {
        bigint channel_id PK
        bigint monitor_id FK
        varchar channel_type
        varchar target_endpoint
    }
    CHECK_ROLLUPS_1M {
        bigint monitor_id PK
        varchar region PK
        timestamp bucket_1m PK
        int total_checks
        int ok_checks
        int avg_latency_ms
        int p95_latency_ms
    }
```

#### Relational SQL DDL (PostgreSQL Control Plane + TimescaleDB/ClickHouse Rollup Table)

```sql
CREATE TABLE monitors (
    monitor_id      BIGINT PRIMARY KEY,
    tenant_id       BIGINT       NOT NULL,
    target_url      VARCHAR(512) NOT NULL,
    interval_sec    INT          NOT NULL CHECK (interval_sec IN (30, 60, 300)),
    timeout_ms      INT          NOT NULL DEFAULT 5000 CHECK (timeout_ms BETWEEN 500 AND 30000),
    expected_status INT          NOT NULL DEFAULT 200,
    regions         TEXT[]       NOT NULL,
    current_state   VARCHAR(16)  NOT NULL DEFAULT 'UP', -- UP, SUSPECT, DOWN, RECOVERING
    paused          BOOLEAN      NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_monitors_tenant_active
    ON monitors (tenant_id, monitor_id)
    WHERE paused = FALSE;

CREATE TABLE incidents (
    incident_id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    monitor_id     BIGINT      NOT NULL REFERENCES monitors(monitor_id),
    state          VARCHAR(16) NOT NULL CHECK (state IN ('OPEN', 'RESOLVED')),
    failed_regions TEXT[]      NOT NULL,
    root_error     VARCHAR(128) NOT NULL,
    opened_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resolved_at    TIMESTAMPTZ NULL
);

-- Guarantees at most ONE open incident per monitor (prevents duplicate paging!)
CREATE UNIQUE INDEX uq_incidents_one_open_per_monitor
    ON incidents (monitor_id)
    WHERE state = 'OPEN';

-- Time-Series 1-minute rollup table (partitioned daily by bucket_1m)
CREATE TABLE check_rollups_1m (
    monitor_id     BIGINT      NOT NULL,
    region         VARCHAR(24) NOT NULL,
    bucket_1m      TIMESTAMPTZ NOT NULL,
    total_checks   INT         NOT NULL,
    ok_checks      INT         NOT NULL,
    avg_latency_ms INT         NOT NULL,
    p95_latency_ms INT         NOT NULL,
    PRIMARY KEY (monitor_id, region, bucket_1m)
);
```

#### Redis & TSDB Key / Partition Schemas

| Store / Tier | Key / Partition Pattern | Stored Value | TTL / Retention | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Redis (Quorum Window)** | `probe:state:{monitor_id}` | Hash `{us-east: "FAIL:ts", eu-west: "OK:ts", ap-south: "FAIL:ts", consec_ok: 0}` | `10m` | `O(1)` cross-region quorum lookup inside Alert Engine |
| **Redis (Alert Dedup)** | `alert:dedup:{incident_id}:{channel_id}` | `"sent"` | `24h` | Stops Kafka retries from paging an engineer twice |
| **TSDB Raw Checks** | Partition `(day, hash(monitor_id))`, sort `(monitor_id, ts DESC)` | Raw probe result (~12 B compressed) | `14 days` TTL | Fast recent debugging without huge disk bills |
| **TSDB 1m / 1h Rollups** | Partition `(month)`, sort `(monitor_id, bucket)` | `{total, ok, avg_ms, p95_ms}` | `2 years` | Powers instant 99.95% annual SLA queries |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Multi-Region Quorum (2-of-3) & Instant Confirmation Probes
A single ISP hiccup in `us-east` should never trigger an outage page. When `us-east` sees a failure on `monitor_42`, the Alert Engine transitions it to `SUSPECT` and immediately triggers an **on-demand confirmation check** from `eu-west` and `ap-south` (instead of waiting 60s for their next tick!). Only if **at least 2 of 3 regions** report failure do we transition to `DOWN`, open an `incidents` row, and alert the customer.

### 2. Distributed Scheduling via Consistent Hashing & Jitter
How do 50 probe workers inside `us-east` divide 1 million monitors without duplicating checks or using a slow central DB lock every second?
- Place active worker nodes on a **Consistent Hash Ring** (with virtual nodes) tracked by etcd/ZooKeeper heartbeats.
- Each worker hashes `monitor_id` onto the ring and claims only the monitors owned by itself (~20,000 per worker—just 10 MB of RAM!).
- Add **initial phase jitter** (`start_offset = hash(monitor_id) % interval_sec`) so all 1 million checks spread evenly across the 60 seconds instead of firing in a giant thundering herd at `:00`!
- If a worker dies, its etcd lease expires in 10 seconds, neighbors automatically inherit its ring slice, and probing resumes seamlessly.

### 3. Time-Series Storage, SLA Rollups & Flapping Suppression (Hysteresis)
- **SLA Math:** Keep raw results for 14 days, roll them up into 1-minute and 1-hour aggregates (`total_checks`, `ok_checks`) kept for 2 years. Monthly SLA is simply `SUM(ok_checks) / SUM(total_checks) * 100` (or incident downtime minutes divided by total minutes).
- **Hysteresis (Flapping Suppression):** Suppose a struggling server alternates `FAIL -> OK -> FAIL -> OK` every 30 seconds. Without hysteresis, the customer gets 60 Slack/PagerDuty alerts in an hour! Fix it with **asymmetric thresholds**: require **2 consecutive failed quorum rounds** to mark `DOWN`, and **3 consecutive healthy rounds** (`RECOVERING -> UP`) before resolving the incident. Combined with `uq_incidents_one_open_per_monitor`, the engineer gets exactly **one** outage alert and **one** clean recovery notice.

### Key Architectural Trade-Offs

| Decision | Option A | Option B | Interview Winner & Why |
| :--- | :--- | :--- | :--- |
| **Alert Confirmation** | Single-region immediate alert | 2-of-3 multi-region quorum + fast confirm | **2-of-3 quorum** — eliminates 99% of false alarms while still alerting in `< 10s` |
| **Work Distribution** | Central DB polling queue (`SELECT ... FOR UPDATE`) | Consistent hashing + local timing wheels | **Consistent hashing** — zero DB lock contention at 50,000 probes/sec |
| **Result Storage** | Raw rows in PostgreSQL forever | TSDB (14d raw + 2yr 1m/1h rollups) | **TSDB + rollups** — cuts 1-year storage from ~126 TB to ~19 TB |
| **Flapping Handling** | Page on every state flip | Hysteresis (2 fails down, 3 passes up) + dedup | **Hysteresis + dedup** — protects on-call engineers from alert fatigue |

### Failure Modes & Mitigations
- **Entire probe region loses internet (e.g., `us-east` outage):** Each probe worker also checks 3 rock-solid canary anchors (Google/Cloudflare/AWS DNS). If all canaries fail, the worker marks itself `SELF_UNHEALTHY` and pauses emitting failures so it never poisons quorums!
- **SSRF Security Attack:** A malicious customer could register `http://169.254.169.254/latest/meta-data` or `http://10.0.0.5` to probe our internal cloud! Run probe workers in an isolated egress-only VPC and block all private/link-local IP ranges **after DNS resolution** (to stop DNS rebinding).
- **Kafka consumer lag:** Partition Kafka by `monitor_id` so all regional results for one monitor land on the same Alert Engine shard in order.

---

## Easy way to remember this

- **2-of-3 regions = real outage:** One region failing is just a `SUSPECT` signal, never a 3 AM page.
- **Canary self-check:** Before blaming the customer's site, verify the probe worker itself still has internet!
- **Consistent hash + phase jitter:** Spreads 50,000 probes/sec smoothly across workers and across every second of the minute.
- **Hysteresis stops flapping:** Fast to confirm `DOWN`, patient (`3` clean checks) to declare `UP`, plus 1 open incident per monitor.

---

## Hands-On Labs

### Lab A — Multi-Region 2-of-3 Quorum & Flapping Suppression (Hysteresis) Engine

```python
class QuorumAlertEngine:
    def __init__(self, regions=("us-east", "eu-west", "ap-south"), recover_streak=3):
        self.regions = regions
        self.recover_streak = recover_streak
        self.latest_by_region = {}  # monitor_id -> {region: bool_ok}
        self.state = {}             # monitor_id -> UP / DOWN
        self.healthy_streak = {}    # monitor_id -> int
        self.alerts = []            # list of (monitor_id, event_type)

    def ingest_round(self, monitor_id: str, results: dict[str, bool]):
        self.latest_by_region.setdefault(monitor_id, {}).update(results)
        cur = self.state.get(monitor_id, "UP")
        reg_map = self.latest_by_region[monitor_id]
        fails = sum(1 for r in self.regions if reg_map.get(r) is False)
        quorum_down = fails >= 2

        if cur == "UP":
            if quorum_down:
                self.state[monitor_id] = "DOWN"
                self.healthy_streak[monitor_id] = 0
                self.alerts.append((monitor_id, "PAGE_DOWN"))
        else:  # currently DOWN
            if quorum_down:
                self.healthy_streak[monitor_id] = 0  # Reset recovery streak; NO duplicate page
            else:
                self.healthy_streak[monitor_id] = self.healthy_streak.get(monitor_id, 0) + 1
                if self.healthy_streak[monitor_id] >= self.recover_streak:
                    self.state[monitor_id] = "UP"
                    self.alerts.append((monitor_id, "PAGE_RECOVERED"))


if __name__ == "__main__":
    eng = QuorumAlertEngine(recover_streak=3)
    # Single region blip -> NO page!
    eng.ingest_round("api-1", {"us-east": False, "eu-west": True, "ap-south": True})
    assert eng.state.get("api-1", "UP") == "UP" and len(eng.alerts) == 0
    # 2-of-3 fail -> Confirmed DOWN (1 page)
    eng.ingest_round("api-1", {"us-east": False, "eu-west": False, "ap-south": True})
    assert eng.state["api-1"] == "DOWN" and eng.alerts == [("api-1", "PAGE_DOWN")]
    # Flapping (OK -> FAIL -> OK -> OK -> OK): must NOT double-page, resolves only after 3 clean rounds
    eng.ingest_round("api-1", {"us-east": True, "eu-west": True, "ap-south": True})
    eng.ingest_round("api-1", {"us-east": False, "eu-west": False, "ap-south": True})
    assert eng.state["api-1"] == "DOWN" and len(eng.alerts) == 1
    for _ in range(2):
        eng.ingest_round("api-1", {"us-east": True, "eu-west": True, "ap-south": True})
    assert eng.state["api-1"] == "DOWN"  # Only 2 healthy rounds so far
    eng.ingest_round("api-1", {"us-east": True, "eu-west": True, "ap-south": True})
    assert eng.state["api-1"] == "UP" and eng.alerts == [("api-1", "PAGE_DOWN"), ("api-1", "PAGE_RECOVERED")]
    print(f"Lab A: 2-of-3 quorum + hysteresis suppressed flapping, total alerts={len(eng.alerts)} -> PASS")
```

### Lab B — Consistent Hashing Probe Distributor & SLA Rollup Calculator

```python
import bisect
import hashlib


class ConsistentHashRing:
    def __init__(self, nodes: list[str], vnodes: int = 50):
        self.ring = []
        self.owner = {}
        for node in nodes:
            for v in range(vnodes):
                h = self._hash(f"{node}#{v}")
                self.ring.append(h)
                self.owner[h] = node
        self.ring.sort()

    @staticmethod
    def _hash(key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest()[:8], 16)

    def assign(self, monitor_id: str) -> str:
        idx = bisect.bisect_left(self.ring, self._hash(monitor_id)) % len(self.ring)
        return self.owner[self.ring[idx]]


if __name__ == "__main__":
    workers = ["worker-1", "worker-2", "worker-3", "worker-4"]
    ring4 = ConsistentHashRing(workers)
    monitors = [f"mon-{i}" for i in range(4_000)]
    before = {m: ring4.assign(m) for m in monitors}
    counts = {w: sum(1 for v in before.values() if v == w) for w in workers}
    assert all(750 <= c <= 1250 for c in counts.values()), f"Unbalanced ring: {counts}"

    # Remove 1 failed worker -> ~25% monitors move, ~75% stay untouched!
    ring3 = ConsistentHashRing(workers[:3])
    moved = sum(1 for m in monitors if ring3.assign(m) != before[m])
    assert 800 <= moved <= 1250, f"Too many monitors moved: {moved}"

    # Verify SLA calculation from 1-minute rollups
    rollups = [{"total": 60, "ok": 60}] * 999 + [{"total": 60, "ok": 48}]
    sla = sum(r["ok"] for r in rollups) / sum(r["total"] for r in rollups) * 100.0
    assert abs(sla - 99.98) < 0.001
    print(f"Lab B: balanced ring, failover moved={moved}/4000, SLA={sla:.2f}% -> PASS")
```

### 3 Quick Interview Variations
1. **Multi-step synthetic browser checks:** Run headless Playwright/Chromium containers in a separate autoscaled worker pool for login-to-checkout flows (billed at higher cost, 5-minute intervals).
2. **SSL certificate & domain expiry monitoring:** Parse the TLS leaf certificate's `notAfter` field during every HTTPS probe and emit warnings at 30, 14, and 7 days before expiry.
3. **Private internal VPC monitoring:** Ship a lightweight Docker **Private Agent** customers run inside their firewall that polls for jobs over outbound HTTPS (no inbound firewall ports needed).

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: What if one of your own probe datacenters loses internet access—won't it report 1 million endpoints down?**  
   **A:** Every probe worker runs a **canary self-check** every 5 seconds against 3 independent internet anchors. If the worker cannot reach the canaries, it stops publishing failure events (circuit-breaks itself). Even if it didn't, our **2-of-3 multi-region quorum** still blocks single-region false alarms.
2. **Q: How do you prevent a malicious user from using your probe workers to attack internal cloud metadata (`169.254.169.254`) or DDoS a competitor?**  
   **A:** Run probe workers in a dedicated egress VPC with no internal access, resolve DNS in a custom dialer and block all RFC1918/loopback/link-local IPs right before `connect()`, and cap check frequency per target domain.
3. **Q: Why not use a single cron server with a PostgreSQL queue to run 50,000 probes/sec?**  
   **A:** Updating 50,000 rows per second in PostgreSQL (`SELECT ... FOR UPDATE` + `UPDATE next_run_at`) burns massive disk IOPS and lock contention. Partitioning monitors across stateless workers via **Consistent Hashing** keeps scheduling 100% in memory with zero DB write load on ticks.
4. **Q: How do you calculate a customer's 1-year uptime SLA in under 100 ms when there are 500,000 raw probes?**  
   **A:** Never scan raw check rows for long ranges. Pre-aggregate results continuously into `check_rollups_1m` and `check_rollups_1h` (storing `total_checks` and `ok_checks`). Querying 1 year of hourly rollups reads only `8,760` tiny rows—finishing in `< 15 ms`.
5. **Q: How do you make sure a Kafka rebalance or retry never sends duplicate PagerDuty pages?**  
   **A:** Combine two locks: a partial unique index `uq_incidents_one_open_per_monitor` in PostgreSQL guarantees only one `OPEN` incident is created, and the Notification Service uses `incident_id + channel_id` as an idempotency key so duplicate dispatches are safely dropped.

---

## 30-second chapter cheat sheet

- **Core load:** 1M monitors × 3 regions / 60s = **50,000 probes/sec**; configs fit in 500 MB RAM, raw results need a TSDB + rollups.
- **Zero false alarms:** **2-of-3 multi-region quorum** with instant cross-region confirmation + worker canary self-checks.
- **Scalable scheduling:** **Consistent hashing + phase jitter** spreads checks evenly across workers and across every second.
- **No alert fatigue:** **Hysteresis** (2 fails → `DOWN`, 3 passes → `UP`) + unique open-incident constraint + idempotent notifications.
- **Security must-mention:** Block private/metadata IPs **post-DNS resolution** inside an isolated egress VPC to prevent SSRF.

**Next chapter — Practice 25 — Design a Real-Time Gaming Leaderboard Service.**

---

## Technical References

1. [TimescaleDB Documentation — Continuous Aggregates for SLA Rollups](https://docs.timescale.com/use-timescale/latest/continuous-aggregates/)
2. [Datadog Synthetics — Multi-Location Probing & Fast Retries](https://docs.datadoghq.com/synthetics/api_tests/)
3. [OWASP Cheat Sheet — Server-Side Request Forgery (SSRF) Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
4. [Apache Kafka Documentation — Partitioning & Consumer Groups](https://kafka.apache.org/documentation/#intro_concepts_and_terms)
