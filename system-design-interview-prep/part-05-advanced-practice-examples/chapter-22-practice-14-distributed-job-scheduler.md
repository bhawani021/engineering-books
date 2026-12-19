# Chapter 22 — Practice 14 — Design a Distributed Job Scheduler

*System Design Interview Preparation: From Zero to Offer · Part 5 — Advanced Practice Examples (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 22 of 60 · Practice 14 of 50 (Level 3 — Advanced) · Previously: Proximity & Maps Service (Yelp / Google Maps) · Now: Distributed Job Scheduler · Next: Ticket Booking System (Ticketmaster / BookMyShow)  
> **One-sentence big idea:** Partition millions of scheduled jobs by execution time-bucket (or Hierarchical Timing Wheels), hand tasks to workers using renewable leases and heartbeats, and guarantee safe at-least-once execution with idempotency keys and fencing tokens.

---

## Step 1 (R): Clarifying Requirements

A distributed job scheduler (like AWS EventBridge Scheduler, Kubernetes CronJobs at mega-scale, or Uber's Peloton/Cadence timers) powers billing renewals, reminder emails, cache cleanups, and delayed retries. It sounds like `cron` on one Linux box—until you need to fire **10 million jobs per minute** without dropping or duplicating work when machines crash.

**Functional requirements:**
- **Schedule two job types:** One-time delayed jobs (*"charge invoice in 72 hours"*) and recurring cron jobs (*"run daily report at 02:00 UTC"*).
- **Cancel or update jobs:** Let callers cancel pending jobs before they fire.
- **Execute & retry on failure:** Dispatch jobs to worker fleets with exponential backoff retries and a Dead-Letter Queue (DLQ) for permanent failures.
- **Execution history & status:** Track whether each run is `SCHEDULED`, `RUNNING`, `SUCCEEDED`, or `FAILED`.

**Non-functional requirements:**
- **High throughput & scale:** Support **100M+ stored scheduled jobs** and **millions of job triggers per minute** (e.g., top-of-the-hour thundering herd at `00:00`).
- **Trigger accuracy:** Fire jobs within **1–2 seconds** of their scheduled timestamp.
- **Durability & Fault Tolerance:** Zero lost jobs if a scheduler or worker node crashes.
- **At-least-once execution (with idempotency):** Guarantee every job runs at least once, and make duplicate runs harmless.

**Out of scope:** Complex multi-step DAG workflow engines (like Apache Airflow or Temporal) and arbitrary untrusted user code sandboxing.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a scheduler storing **100 million active jobs** and firing **6 million jobs per minute** at peak (top-of-the-hour burst).

- **Peak trigger rate:** 6,000,000 jobs / 60 sec = **100,000 jobs/sec**!
  - Average rate might be 10,000 jobs/sec, so **10× top-of-the-hour spikes** (`:00` of every hour) are the real killer!
- **Storage size:** 100M job rows × ~1 KB (payload, cron expression, metadata) = **100 GB** (plus ~1 TB/year for execution history logs).
- **Worker concurrency:** If each job takes **200 ms** on average, executing 100,000 jobs/sec requires `100,000 × 0.2 = 20,000` concurrent worker slots (e.g., 400 worker nodes running 50 threads/coroutines each).
- **Why single-DB `SELECT * WHERE run_at <= NOW()` dies:** Polling one table at 100K updates/sec creates massive index contention and lock storms. We must shard by **time bucket + shard_id**!

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/jobs` — Body: `{ "job_key": "invoice_881", "schedule_type": "CRON | ONCE", "run_at": 1735689600, "cron": "0 2 * * *", "target_url": "...", "payload": {...} }`
- `DELETE /v1/jobs/{job_id}` — Cancels a pending job cleanly.
- `GET /v1/jobs/{job_id}/runs` — Lists execution attempts, timestamps, and error logs.

### Detailed Database & Storage Schema Design

A distributed scheduler separates **low-write job definitions** from **high-throughput time-bucketed executions** so a `:00` top-of-the-hour burst spreads across dozens of partitions instead of locking a single B-Tree index:

- **Job Definitions Store (PostgreSQL / Sharded SQL by `tenant_id`):** Durable `job_definitions` storing cron expressions, timezones, payloads, concurrency policies, and retry limits.
- **Time-Bucketed Schedule Store (Cassandra / DynamoDB or Range+Hash Partitioned SQL):** Stores `scheduled_executions` partitioned by `(time_bucket_min, shard_id)` with `lease_owner`, `lease_expires_at`, and monotonically increasing `fencing_token`.
- **Execution Audit & Idempotency Store:** Append-only `execution_attempts` log plus downstream `processed_idempotency_keys` / `resource_fences` table to block duplicate and zombie writes.
- **Shard Coordination & In-Flight Queue (etcd/ZooKeeper + Kafka/SQS + Redis Timing Buffer):** Assigns shard ownership cleanly and buffers bursts for stateless workers.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    JOB_DEFINITIONS ||--o{ SCHEDULED_EXECUTIONS : "schedules"
    SCHEDULED_EXECUTIONS ||--o{ EXECUTION_ATTEMPTS : "records"
    SCHEDULED_EXECUTIONS ||--o| DEAD_LETTER_JOBS : "escalates_to"

    JOB_DEFINITIONS {
        uuid job_id PK
        bigint tenant_id
        varchar job_key UK
        varchar schedule_type
        varchar cron_expr
        varchar timezone
        varchar concurrency_policy
        varchar target_url
        jsonb payload
        smallint max_retries
        varchar status
        timestamp updated_at
    }

    SCHEDULED_EXECUTIONS {
        varchar time_bucket_min PK
        smallint shard_id PK
        bigint run_at_sec PK
        uuid exec_id PK
        uuid job_id FK
        varchar state
        varchar lease_owner
        timestamp lease_expires_at
        bigint fencing_token
        smallint attempt_num
    }

    EXECUTION_ATTEMPTS {
        uuid attempt_id PK
        uuid exec_id FK
        varchar worker_id
        bigint fencing_token
        varchar outcome
        int http_status
        text error_message
        timestamp started_at
        timestamp finished_at
    }

    DEAD_LETTER_JOBS {
        uuid dlq_id PK
        uuid exec_id FK
        uuid job_id FK
        text last_error
        timestamp moved_at
    }
```

#### SQL DDL (Job Definitions, Time-Bucketed Executions & Fencing Guard)

```sql
CREATE TABLE job_definitions (
    job_id              UUID PRIMARY KEY,
    tenant_id           BIGINT NOT NULL,
    job_key             VARCHAR(128) NOT NULL,
    schedule_type       VARCHAR(16) NOT NULL CHECK (schedule_type IN ('ONCE', 'CRON')),
    cron_expr           VARCHAR(64),
    timezone            VARCHAR(64) NOT NULL DEFAULT 'UTC',
    concurrency_policy  VARCHAR(16) NOT NULL DEFAULT 'ALLOW'
                        CHECK (concurrency_policy IN ('ALLOW', 'FORBID', 'REPLACE')),
    target_url          VARCHAR(512) NOT NULL,
    payload             JSONB NOT NULL DEFAULT '{}'::jsonb,
    max_retries         SMALLINT NOT NULL DEFAULT 3 CHECK (max_retries BETWEEN 0 AND 20),
    status              VARCHAR(16) NOT NULL DEFAULT 'ACTIVE'
                        CHECK (status IN ('ACTIVE', 'PAUSED', 'CANCELLED')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (tenant_id, job_key)
);

CREATE TABLE scheduled_executions (
    time_bucket_min     CHAR(16) NOT NULL,           -- e.g. '2026-12-20T00:00'
    shard_id            SMALLINT NOT NULL CHECK (shard_id BETWEEN 0 AND 63),
    run_at_sec          BIGINT NOT NULL,             -- Epoch seconds for exact firing
    exec_id             UUID NOT NULL,               -- Deterministic idempotency key
    job_id              UUID NOT NULL REFERENCES job_definitions(job_id) ON DELETE CASCADE,
    tenant_id           BIGINT NOT NULL,
    state               VARCHAR(16) NOT NULL DEFAULT 'SCHEDULED'
                        CHECK (state IN ('SCHEDULED', 'ENQUEUED', 'RUNNING', 'SUCCEEDED', 'RETRY_WAIT', 'DLQ', 'CANCELLED')),
    lease_owner         VARCHAR(64),
    lease_expires_at    TIMESTAMPTZ,
    fencing_token       BIGINT NOT NULL DEFAULT 0,
    attempt_num         SMALLINT NOT NULL DEFAULT 0,
    PRIMARY KEY (time_bucket_min, shard_id, run_at_sec, exec_id)
);

-- Poller reads only due rows in its assigned (time_bucket_min, shard_id) slice
CREATE INDEX idx_sched_poll_due
    ON scheduled_executions (time_bucket_min, shard_id, state, run_at_sec)
    WHERE state IN ('SCHEDULED', 'RETRY_WAIT');

-- Lease sweeper finds crashed workers whose lease expired without scanning active rows
CREATE INDEX idx_sched_expired_leases
    ON scheduled_executions (lease_expires_at)
    WHERE state = 'RUNNING';

-- Downstream target guard: rejects zombie workers and duplicate retries atomically
CREATE TABLE target_fenced_idempotency (
    resource_id         VARCHAR(128) PRIMARY KEY,
    highest_fence_token BIGINT NOT NULL DEFAULT 0,
    last_exec_id        UUID NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### Partitioning, Coordination & Queue Key Schemas

| Store | Partition / Key Schema | Sort Key / Value | TTL & Sharding Rationale |
| :--- | :--- | :--- | :--- |
| **Cassandra / DynamoDB Schedule Bucket** | Partition Key: `bucket#shard` (e.g. `2026-12-20T00:00#17`) | Sort Key: `(run_at_sec, exec_id)` | Random shard `0..63` splits a 6M/min `:00` spike across 64 partitions (~1.5K reads/sec per shard); 7-day TTL cleans old buckets automatically. |
| **etcd / ZooKeeper Shard Lease** | `/scheduler/shards/{shard_id}` | `{dispatcher_id, lease_id}` | Ephemeral 15s lease; if a dispatcher dies, another node acquires the shard and replays un-enqueued rows cleanly. |
| **Kafka Task Topic** | Topic: `jobs.dispatch.v1` · Key: `tenant_id` (or `job_id`) | `{exec_id, job_id, payload, attempt_num, fencing_token}` | Partitioning by `tenant_id` or priority topic (`jobs.high`, `jobs.normal`) isolates noisy tenants from starving others. |
| **Redis Cancellation Set** | `sched:cancelled:{time_bucket_min}` (Set) | `exec_id` | TTL **2 hours**; allows in-memory Timing Wheels to skip cancelled jobs in O(1) without rewriting buckets. |

**Locking & indexing rationale:** Conditional lease acquisition (`UPDATE scheduled_executions SET state='RUNNING', lease_owner=:w, lease_expires_at=NOW()+INTERVAL '30s', fencing_token=fencing_token+1 WHERE exec_id=:id AND (state='ENQUEUED' OR (state='RUNNING' AND lease_expires_at < NOW()))`) guarantees a strictly monotonic `fencing_token` per execution with zero reliance on synchronized wall clocks.

### UML Design

#### Core Domain & Service Class Diagram

```mermaid
classDiagram
    class SchedulerAPIService {
        +createJob(req) JobDefinition
        +cancelJob(jobId) bool
        +listRuns(jobId) ExecutionAttempt[]
    }

    class ShardCoordinator {
        +int totalShards
        +acquireShardLease(dispatcherId, shardId) bool
        +rebalanceOnNodeFailure() void
    }

    class DispatcherNode {
        +int[] ownedShards
        +pollMinuteBucket(bucketMin, shardId) ScheduledExecution[]
        +loadIntoTimingWheel(execs) void
        +enqueueDueToKafka(exec) void
    }

    class HashedTimingWheel {
        +int wheelSize
        +int currentTick
        +schedule(execId, delayTicks) void
        +advanceTick() ScheduledExecution[]
    }

    class LeaseManager {
        +int leaseTtlSec
        +claimExecution(execId, workerId) int
        +heartbeat(execId, workerId) bool
        +sweepExpiredLeases() int
    }

    class WorkerNode {
        +string workerId
        +execute(exec, fencingToken) ExecutionResult
        +sendHeartbeatLoop(execId) void
    }

    class FencedTargetStorage {
        +applyIdempotent(resourceId, execId, token, payload) string
    }

    ShardCoordinator ..> DispatcherNode : assigns shards
    DispatcherNode *-- HashedTimingWheel : ticks in O(1)
    DispatcherNode ..> WorkerNode : pushes via Kafka
    WorkerNode --> LeaseManager : claims & heartbeats
    WorkerNode --> FencedTargetStorage : sends key + fencingToken
    SchedulerAPIService ..> DispatcherNode : writes bucket rows
```

#### Critical Lifecycle: Job Execution, Lease Renewal & Retry State Machine

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED : Job created in time bucket
    SCHEDULED --> CANCELLED : Caller cancels before fire
    SCHEDULED --> ENQUEUED : Timing wheel fires and Kafka ACKs
    ENQUEUED --> RUNNING : Worker claims lease (token N)
    RUNNING --> RUNNING : Heartbeat extends lease (+30s)
    RUNNING --> SUCCEEDED : Downstream 200 OK (ACKed)
    RUNNING --> RETRY_WAIT : Lease expired OR transient error
    RETRY_WAIT --> ENQUEUED : Exponential backoff timer elapsed
    RETRY_WAIT --> DLQ : attempt_num exceeds max_retries
    RUNNING --> DLQ : Non-retryable 4xx error
    SUCCEEDED --> SCHEDULED : If CRON, compute next run_at_utc
    SUCCEEDED --> [*] : If ONCE, terminal
    CANCELLED --> [*]
    DLQ --> [*]
```

### High-Level Architecture

```mermaid
flowchart LR
    Client["Internal Services / Users"] --> API["Scheduler API Service"]
    API --> JobDB[("Time-Bucketed Schedule DB (Sharded)")]
    Coord["Shard Coordinator (etcd / ZooKeeper)"] -.->|Assign Partitions| Poll["Scheduler Dispatchers (Poller + Timing Wheel)"]
    JobDB -->|Read Current Minute Bucket| Poll
    Poll -->|Enqueue Due Jobs| MQ["Durable Task Queue (Kafka / SQS)"]
    MQ --> Workers["Stateless Worker Fleet"]
    Workers -->|Renew Lease / Heartbeat| LeaseMgr["Lease & Fencing Manager"]
    LeaseMgr --> JobDB
    Workers -->|Execute with Idempotency Key + Fencing Token| Target["Downstream Target Service / DB"]
    Workers -.->|Max Retries Exceeded| DLQ["Dead-Letter Queue (DLQ)"]
```

**End-to-end flow:** Clients register jobs via `Scheduler API`, which writes the next trigger into the matching **minute bucket + random shard** in `Schedule DB`. Each `Scheduler Dispatcher` owns a slice of shards (coordinated via etcd/ZooKeeper), loads the upcoming minute into an in-memory **Timing Wheel**, and pushes due jobs to Kafka/SQS at the exact second. `Workers` claim jobs with a **lease + fencing token**, heartbeat while running, and call the downstream target safely using an **idempotency key**.

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Time-Bucketed DB Polling vs. Hierarchical Timing Wheels

How do we find which 100,000 jobs need to run *this exact second* without scanning 100 million rows? Combine **Time-Bucketed DB Polling** (for durability across days/months) with **Hierarchical Timing Wheels** (for O(1) sub-second precision in RAM)!

- **Outer layer (Disk — Time Buckets):** Partition the DB by `time_bucket_min + random_shard(0..63)`. Dispatchers pre-fetch the next 60 seconds' bucket in a single sequential range scan.
- **Inner layer (RAM — Hierarchical Timing Wheel):** Just like a clock with seconds, minutes, and hours wheels, each tick advances one bucket in **O(1) time** (faster than a heap's O(log N) when holding millions of timers) and fires every job slotted in that second!

| Scheduling Mechanism | Time Complexity | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Naive SQL `WHERE run_at <= NOW()`** | Index scan + row locks | Trivial to build | Collapses under lock contention past ~1K jobs/sec |
| **Time-Bucketed DB Polling** | Partition scan per minute | Durable across years; spreads `:00` spikes across shards | Minute/second granularity; still needs RAM timing for exact second |
| **Min-Heap / Redis ZSET** | O(log N) insert/pop | Exact timestamps; easy in Redis | Memory-bound; O(log N) slows down at tens of millions of timers |
| **Hierarchical Timing Wheel** | **O(1)** insert & tick | Ultra-fast for millions of in-flight timers (used in Kafka, Netty) | In-memory only—must pair with durable DB buckets for recovery |

### 2. Leases & Heartbeats (Recovering Crashed Workers)

What if a worker claims `exec_id = 901` (*"charge \$50 invoice"*), and halfway through its server loses power?
- Never mark a job `RUNNING` forever! Instead, grant the worker a **30-second Lease** (`lease_expires_at = now + 30s`).
- While healthy, a background thread on the worker sends a **Heartbeat every 10 seconds** to extend `lease_expires_at` by another 30 seconds.
- If the worker crashes, heartbeats stop. Once `now > lease_expires_at`, a **Lease Sweeper** marks the job ready again and dispatches it to a healthy worker.

### 3. At-Least-Once Execution + Idempotency Keys

Over a real network, **exactly-once delivery is mathematically impossible**: a worker might finish charging a credit card, crash *1 millisecond before* telling the Scheduler *"I'm done!"*, and trigger a lease-expiry retry.

The universal production pattern is **At-Least-Once Delivery + Idempotent Execution**:
- Every scheduled run gets a stable **`execution_id`** (e.g., `job42_2026-12-20T02:00Z`) before the first attempt.
- Workers pass `Idempotency-Key: <execution_id>` to the downstream API/DB.
- If a retry happens, the downstream service sees `execution_id` in its `processed_keys` table and returns `200 OK (already done)` without double-charging the user!

### 4. Handling Clock Skew & Zombie Workers with Fencing Tokens

Now imagine the trickiest distributed systems bug: **Worker A** holds a 30s lease, then freezes for 40 seconds due to a **Java/Go GC pause or network partition**. Thinking Worker A died, the Scheduler issues a new lease to **Worker B**. Suddenly, **Worker A wakes up** (a **Zombie Worker**) and tries to write stale data to the database—clobbering Worker B!

And never rely on wall-clock timestamps to break ties—machines suffer from **NTP clock skew**! Instead, use a monotonically increasing **Fencing Token** generated by the Lease Manager:

```mermaid
sequenceDiagram
    participant LM as Lease Manager (Monotonic Counter)
    participant WA as Worker A (Freezes -> Zombie)
    participant WB as Worker B (Healthy)
    participant DB as Target Storage (Checks Token)
    WA->>LM: Claim Job (Lease 30s)
    LM-->>WA: Granted (fencing_token = 101)
    Note over WA: GC Pause for 40s (Lease expires!)
    WB->>LM: Reclaim Expired Job
    LM-->>WB: Granted (fencing_token = 102)
    WB->>DB: Write Result (token = 102)
    DB-->>WB: 200 OK (highest_token updated to 102)
    Note over WA: Zombie wakes up!
    WA->>DB: Stale Write (token = 101)
    DB-->>WA: 409 REJECTED (101 < 102!)
```

Because `Target Storage` tracks `last_fencing_token` per resource and rejects any token smaller than the highest seen (`101 < 102`), **zombie writes become completely impossible**, even with severe clock skew!

---

## Easy way to remember this

Think of a **hotel wake-up call desk with numbered room keys**. Front-desk clerks file tomorrow's wake-up cards into **one-minute pigeonholes** (**time-bucketed DB**) and load the next minute onto a **spinning kitchen timer** (**Timing Wheel**). Every runner who grabs a job gets a **30-second badge with an ever-increasing badge number** (**Lease + Fencing Token**): if a runner falls asleep in the hallway and a newer runner with Badge #102 takes over, the door lock rejects old Badge #101 automatically!

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Timing Wheel Scheduler (One-Shot + Recurring Cron Jobs)

```python
class HashedTimingWheel:
    def __init__(self, wheel_size=60):
        self.size = wheel_size
        self.slots = [[] for _ in range(wheel_size)]
        self.current_tick = 0

    def schedule(self, job_id, delay_ticks, interval_ticks=None):
        fire_at = self.current_tick + max(1, delay_ticks)
        rounds = (fire_at - self.current_tick) // self.size
        slot_idx = fire_at % self.size
        self.slots[slot_idx].append({
            "job_id": job_id,
            "rounds": rounds,
            "interval": interval_ticks,
        })

    def advance_and_reschedule(self):
        self.current_tick += 1
        slot_idx = self.current_tick % self.size
        remaining, fired = [], []
        reschedule = []
        for task in self.slots[slot_idx]:
            if task["rounds"] > 0:
                task["rounds"] -= 1
                remaining.append(task)
            else:
                fired.append((self.current_tick, task["job_id"]))
                if task["interval"]:
                    reschedule.append((task["job_id"], task["interval"]))
        self.slots[slot_idx] = remaining
        for jid, interval in reschedule:
            self.schedule(jid, delay_ticks=interval, interval_ticks=interval)
        return fired


wheel = HashedTimingWheel(wheel_size=10)
wheel.schedule("send_welcome_email", delay_ticks=3)               # one-time job at t=3
wheel.schedule("cleanup_temp_files", delay_ticks=4, interval_ticks=4)  # recurring at t=4, 8, 12
wheel.schedule("long_delayed_audit", delay_ticks=13)              # wraps around wheel (>10 ticks!)

history = []
for _ in range(14):
    history.extend(wheel.advance_and_reschedule())

assert (3, "send_welcome_email") in history
assert [(t, j) for t, j in history if j == "cleanup_temp_files"] == [
    (4, "cleanup_temp_files"), (8, "cleanup_temp_files"), (12, "cleanup_temp_files")
]
assert (13, "long_delayed_audit") in history
print(f"Lab A PASS: Timing wheel fired {len(history)} scheduled runs accurately: {history}")
```

### Lab B: Lease, Heartbeat, Fencing Token Zombie Defense & Idempotency Store

```python
class FencedIdempotentStorage:
    def __init__(self):
        self.highest_token = {}      # resource_id -> int
        self.processed_execs = set() # idempotency keys
        self.charges = []

    def apply_charge(self, resource_id, exec_id, fencing_token, amount):
        # 1. Reject stale zombie workers using monotonically increasing fencing tokens
        if fencing_token < self.highest_token.get(resource_id, 0):
            return "REJECTED_STALE_ZOMBIE"
        self.highest_token[resource_id] = fencing_token

        # 2. Deduplicate retries safely via Idempotency Key
        if exec_id in self.processed_execs:
            return "IDEMPOTENT_SKIP"
        self.processed_execs.add(exec_id)
        self.charges.append((resource_id, exec_id, amount))
        return "APPLIED"


class LeaseManager:
    def __init__(self, lease_ttl=30):
        self.lease_ttl = lease_ttl
        self.token_counter = 100
        self.leases = {}  # job_id -> (owner, expires_at, token)

    def claim(self, job_id, worker_id, now):
        cur = self.leases.get(job_id)
        if cur and cur[1] > now:
            return None  # active lease still valid
        self.token_counter += 1
        self.leases[job_id] = (worker_id, now + self.lease_ttl, self.token_counter)
        return self.token_counter

    def heartbeat(self, job_id, worker_id, now):
        cur = self.leases.get(job_id)
        if not cur or cur[0] != worker_id or cur[1] <= now:
            return False
        self.leases[job_id] = (worker_id, now + self.lease_ttl, cur[2])
        return True


lm = LeaseManager(lease_ttl=30)
db = FencedIdempotentStorage()

# Worker A claims job at t=0 -> token 101; renews once at t=10 -> expires at t=40
tok_a = lm.claim("bill_u1", "worker_A", now=0)
assert tok_a == 101 and lm.heartbeat("bill_u1", "worker_A", now=10) is True
assert lm.claim("bill_u1", "worker_B", now=25) is None  # still leased by A!

# Worker A freezes! At t=45 lease expired -> Worker B takes over with token 102
tok_b = lm.claim("bill_u1", "worker_B", now=45)
assert tok_b == 102
assert db.apply_charge("acct_1", "exec_jan", tok_b, 50) == "APPLIED"

# Zombie Worker A wakes up with stale token 101 -> blocked!
assert db.apply_charge("acct_1", "exec_jan", tok_a, 50) == "REJECTED_STALE_ZOMBIE"
# Healthy Worker B retries due to lost ACK -> idempotency skips duplicate charge!
assert db.apply_charge("acct_1", "exec_jan", tok_b, 50) == "IDEMPOTENT_SKIP"
assert len(db.charges) == 1
print("Lab B PASS: Lease takeover, zombie fencing rejection & idempotent retry verified")
```

### 3 quick variations to try

1. **Job cancellation:** Add a `canceled_jobs = set()` check inside `HashedTimingWheel` so canceled jobs are skipped in O(1) when their tick arrives.
2. **Exponential backoff + DLQ:** Add a retry counter to failed jobs that reschedules at `2^attempt` ticks and moves the job to a `dlq` list after 3 failures.
3. **Top-of-the-hour jitter:** Spread 100 cron jobs scheduled for `t=60` across `t=60..69` using `random.randint(0, 9)` to smooth thundering-herd spikes.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do you prevent the "top-of-the-hour thundering herd" when 5 million users schedule a daily report for `00:00 UTC`?**  
   Combine three defenses: (1) **Shard each minute bucket** across 64–256 random partitions so no single DB node melts; (2) **Add controlled jitter** (e.g., spread non-strict jobs randomly across `00:00:00` to `00:00:59`); and (3) **Buffer spikes in Kafka/SQS** so downstream workers pull at their maximum safe throughput instead of crashing.

2. **How do you handle a recurring cron job whose previous run is still running when the next interval arrives?**  
   Expose an explicit **concurrency policy** per job (just like Kubernetes CronJobs): `Allow` (run overlapping instances), `Forbid` (skip the new run while the old one holds an active lease), or `Replace` (cancel the old run and start fresh).

3. **What if a Scheduler Dispatcher crashes after reading jobs from the DB but before pushing them to Kafka?**  
   Never delete a job from `scheduled_executions` when the poller reads it! Mark it `ENQUEUED` only after Kafka acknowledges the write (or use a transactional outbox). When another dispatcher takes over that shard via etcd/ZooKeeper, it safely replays any un-enqueued rows from the current bucket—and downstream idempotency keys eliminate duplicates.

4. **How do you handle Daylight Saving Time (DST) and user timezones for recurring cron jobs?**  
   Store every job's **IANA timezone** (e.g., `America/New_York`) alongside its cron expression, and compute the next `run_at_utc` timestamp using a timezone library right after each run completes. Never add a fixed `86,400 seconds` to a local daily job—DST days have 23 or 25 hours!

5. **What if one noisy tenant schedules 500,000 slow jobs and starves all other customers?**  
   Isolate tenants using **per-tenant rate limits** at submission time and **weighted fair queuing / separate priority queues** (or per-tenant concurrency caps) in the worker dispatcher so one customer can never monopolize the whole fleet.

---

## 30-second chapter cheat sheet

- **Scaling storage & polling:** Partition jobs by **`time_bucket_min + random_shard`** to spread `:00` bursts; pre-load the active minute into an in-memory **Hierarchical Timing Wheel** for O(1) firing.
- **Fault recovery:** Workers hold **short-lived Leases** renewed by **Heartbeats**; expired leases are automatically re-dispatched by a sweeper.
- **Safe delivery:** Guarantee **At-Least-Once execution** paired with deterministic **`execution_id` Idempotency Keys** so retries never double-charge or double-send.
- **Clock skew & Zombies:** Reject paused/stale workers using monotonically increasing **Fencing Tokens** verified by downstream storage.
- **Resilience:** Buffer bursts in Kafka/SQS, apply exponential backoff retries, route poison jobs to a **Dead-Letter Queue (DLQ)**, and enforce per-tenant fairness.

**Next chapter — Practice 15 — Design a Ticket Booking System (Ticketmaster / BookMyShow).**

---

## Technical References

- [Varghese & Lauck: Hashed and Hierarchical Timing Wheels (SOSP 1987)](https://dl.acm.org/doi/10.1145/41457.37504)
- [Apache Kafka Internals: Purgatory & Hierarchical Timing Wheels](https://www.confluent.io/blog/apache-kafka-purgatory-hierarchical-timing-wheels/)
- [Martin Kleppmann: How to Do Distributed Locking (Fencing Tokens)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Kubernetes Documentation: CronJob Concurrency Policies & Scheduling](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Stripe Engineering: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
