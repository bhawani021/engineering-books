# Chapter 29 — One Customer Consumed Most Platform Resources

*Distributed Systems Through Production Failures · Part 6 — Scalability and Performance Failures*  
**Bhawani Shanker**

At 08:00, a retailer requests its first year of transaction history. At 08:01, a pharmacy asks for yesterday’s settlement file. The pharmacy normally receives the file in two seconds. This morning its request waits almost ten minutes.

The retailer has stayed within its contract. The pharmacy has stayed within its contract. The platform reports a record number of completed reports per minute.

A support engineer opens the job queue. Of the first thousand entries, 998 belong to the same organization. Their API keys differ. Their billing account is identical.

**Who is entitled to the next available worker?**

This fictional incident follows a shared reporting platform through a noisy-neighbour outage. The counts, service terms and times are illustrative. The labs use a simulated clock to compare scheduling policies under identical demand.

## 1. A shared pool that worked well for small reports

A financial platform provides two kinds of exports. Daily reconciliation files cover one merchant account and a short date range. Historical exports can span hundreds of accounts and months of data. Both enter through the same API.

The API authenticates the caller, validates the date range, records a job and returns a reference. A dispatcher reads a shared first-in, first-out queue. Twelve workers fetch pages from a reporting replica, transform records and upload encrypted files to the customer’s isolated storage location.

```mermaid
flowchart TD
    R[Retail group and branch keys] --> G[API gateway]
    P[Pharmacy] --> G
    M[Other merchants] --> G
    G --> Q[Shared FIFO queue]
    Q --> W[Twelve export workers]
    W --> D[(Reporting replica)]
    W --> S[Authorized file delivery]
```

Each credential is limited to five submissions per second. A daily export usually occupies one worker for two seconds. A historical chunk often occupies one for twelve seconds. The system charges both requests one admission token.

Under ordinary demand, independent customers submit work at different times. A single shared queue keeps the workers busy without reserving idle resources. The historical service originally served a small pilot. Its volume was too low to affect the daily file deadline.

### The contract the queue never learned

The pharmacy expects its eligible daily files within two minutes. The retailer has a four-hour completion window for the historical export. The accounting team bills the parent organization for all branch keys together. The scheduler sees individual jobs in arrival order and knows none of those facts.

| Decision | Identity used before the incident | Consequence |
|---|---|---|
| Authenticate a caller | API credential | Correctly identifies a branch application |
| Authorize report data | Legal account and permitted scope | Prevents one branch reading another branch’s records |
| Rate-limit submissions | Individual credential | Additional keys increase aggregate admission |
| Allocate worker time | Queue position | Early bulk arrivals can occupy every slot |
| Bill usage | Parent organization | Reveals a concentration hidden from the scheduler |

The correction will use a common parent for capacity accounting. Authorization must still respect branch-level boundaries. Grouping requests for fairness never grants one branch access to another branch’s report.

## 2. The morning import

The retailer starts a migration across twenty branch applications. Each key submits one historical job per second for thirty seconds. The resulting 600 jobs all meet the per-key request limit.

Assume the twelve workers complete one historical job each every twelve seconds. That gives the system one historical completion per second on average. During the submission burst it receives twenty per second. The backlog grows by roughly nineteen jobs per second, subject to the timing of worker completions.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 08:00:00 | Retailer begins the approved migration | Observe submission and completion rates |
| 08:00:30 | 600 historical chunks accepted | Inspect worker occupation and oldest waiting job |
| 08:01:00 | Pharmacy submits its daily file | API returns a job reference in 35 ms |
| 08:03:00 | Daily delivery objective expires | Escalate the missing file and inspect queue placement |
| 08:03:40 | Most active worker time maps to one billing account | Pause new historical admission for that account |
| 08:04:00 | Dispatcher gives the next free slots to urgent eligible work | Preserve the existing historical manifest |
| 08:04:14 | Pharmacy receives a validated file | Check other customers at risk |
| 08:12:00 | Historical processing continues under bounded concurrency | Confirm the remaining migration fits its window |

The pharmacy waited three minutes and fourteen seconds in the actual mitigated incident. Without intervention the team estimates the delay would have approached ten minutes. The estimate and the observed result must stay separate in the incident report.

### Calculate the impact before mitigation

If all 600 twelve-second jobs were ready at the beginning and ran on twelve equal workers, they would require 50 waves. The last wave would finish at 600 seconds. A daily request arriving at second 60 behind that batch would wait about 540 seconds before it could start. Staggered initial submissions can shift the exact result.

The gateway’s 35 ms acceptance time was accurate. It measured the first thirty-five milliseconds of a promise that lasted several minutes. A customer waiting for a downloadable file experiences queue delay, processing and delivery verification together.

## 3. Find the scarce resource

The customer with the highest request count may not be the one consuming the constrained resource. Begin with the service objective that failed and follow its work through the system.

### Step 1 — Decompose one late file

```text
job D-7102    class daily       entitlement pharmacy
08:01:00.000  request received
08:01:00.035  accepted and queued
08:04:12.000  worker lease obtained
08:04:13.600  file uploaded
08:04:14.000  checksum verified and delivery visible
```

The pharmacy’s own processing time remains two seconds. Almost the entire delay occurs before a worker starts. Tuning the daily query from 1.6 seconds to 800 ms would leave the incident largely unchanged.

The team next checks whether workers are actually busy, stalled behind a database lock or waiting on storage. Slow historical queries can indirectly create a worker shortage. Increasing the worker count when the database is already saturated would push more queries into the same bottleneck.

### Step 2 — Attribute resource time to a trusted identity

The dispatcher records the authenticated entitlement, job class, start time, end time and lease owner. The entitlement comes from a trusted mapping maintained by the platform. A request parameter supplied by the caller cannot choose which quota gets charged.

Assume a PostgreSQL activity table with one row per execution attempt. The following query clips each execution to the measurement window. Failed and retried attempts consume capacity too. The query includes running attempts and assumes the measurement window ends no later than the observation time.

```sql
WITH bounds AS (
  SELECT timestamptz '2026-01-12 08:01:00+00' AS lo,
         timestamptz '2026-01-12 08:03:00+00' AS hi
), slices AS (
  SELECT a.entitlement_id, a.job_class,
         LEAST(COALESCE(a.finished_at, b.hi), b.hi)
           - GREATEST(a.started_at, b.lo) AS occupied
  FROM export_attempts a CROSS JOIN bounds b
  WHERE a.started_at < b.hi
    AND (a.finished_at IS NULL OR a.finished_at > b.lo)
)
SELECT entitlement_id, job_class,
       sum(extract(epoch FROM occupied)) AS worker_seconds
FROM slices
GROUP BY entitlement_id, job_class
ORDER BY worker_seconds DESC;
```

Twelve continuously occupied slots provide 1,440 worker-seconds over two minutes. If one tenant accounts for 1,404, its observed share is 97.5%. An apparent total of 2,000 worker-seconds would prompt an investigation of overlapping leases, worker-count changes, duplicate telemetry or a time-zone error.

A worker-second is elapsed occupancy. A worker can hold a slot while consuming very little CPU. Collecting CPU seconds, database connection time, rows scanned and output bytes helps identify whether a second resource will become limiting after the queue is fixed.

### Step 3 — Check what is invisible in the average

A platform-wide percentile can be dominated by the organization submitting almost all the work. A small tenant can have every request miss its deadline and contribute little to the global histogram. Report completion by contractual class and monitor how many active entitlements are breaching their objective.

Use low-cardinality dimensions for routine metrics. A restricted usage ledger can retain per-entitlement detail for investigations and billing. Hashing a million customer IDs still leaves a million possible metric label values. A small number of operational tiers and separate top-consumer reports are easier to operate.

```mermaid
flowchart TD
    A[One late file] --> B{Where did time go?}
    B -->|Before worker start| Q[Check queued cost by entitlement]
    B -->|Inside worker| W[Measure CPU and dependency waits]
    B -->|After upload| S[Check verification and visibility]
    Q --> T[Inspect who owns active slots]
    T --> W
    W --> D[Identify the limiting resource]
```

### Step 4 — Distinguish a burst from a permanent deficit

If demand continues at twenty twelve-second jobs per second, it requires 240 worker-seconds per second. Twelve workers cannot keep up regardless of dispatch policy. Fair scheduling determines who waits. Admission control and capacity planning determine whether the backlog is sustainable.

For the approved one-time batch the total is 7,200 worker-seconds. Spread over four hours, it needs an average of half a worker under the simplified cost model. There is ample calendar time. The incident comes from letting a flexible job monopolize the first few minutes of a deadline-sensitive service.

## 4. Protect urgent work without losing the batch

### Stop growth at the correct boundary

The on-call team pauses new historical work for the parent entitlement. It leaves daily file submission open for authorized branches. A broad tenant block would prevent the retailer from collecting its own urgent settlement reports.

For synchronous admission, the API can use HTTP 429 for a caller exceeding its applicable limit and provide a realistic retry hint when it knows when more capacity becomes available. A client should avoid immediate resubmission and retain the original operation identity. A platform-wide outage may call for a different availability response.

For work already durably accepted, keep the original job reference. Do not silently drop a job or tell the client it was rejected after promising eventual delivery. Show an updated estimate and an explicit deferred state. If contracts allow rescheduling, record the decision against the manifest.

### Recover workers gradually

The dispatcher stops assigning new long chunks until urgent work has a path forward. Jobs already running finish at their next safe boundary. If the queue system supports only strict head consumption, the team needs a reliable way to defer an accepted item before acknowledging it. A crash between removal and resubmission could lose work.

In this implementation a durable job table owns pending state, and queue messages signal availability. The dispatcher can select the next eligible record transactionally. Existing workers hold expiring leases. The completion transaction verifies the lease generation so an old worker cannot publish over a reassigned attempt.

```mermaid
sequenceDiagram
    participant D as Dispatcher
    participant H as Historical worker
    participant Q as Job table
    participant P as Daily worker
    D->>Q: Restrict new historical leases
    H->>Q: Commit completed chunk and release slot
    D->>Q: Claim oldest eligible daily job
    Q-->>P: Issue lease and generation
    P->>Q: Publish verified artifact under lease
    D->>Q: Resume bounded historical work
```

A lease protects the job state only when the publishing path checks it. If both attempts can write a public object at the same name, a late worker can still replace the file. Write attempt-specific artifacts and atomically publish the chosen reference through the authoritative job record.

### Verify both customers

The operations team checks that the pharmacy received the correct business date, record count, currency totals and file checksum. For the retailer it compares the accepted manifest with completed, queued and active identities. A sudden drop in backlog caused by lost messages would make a dangerous recovery graph.

The retailer also needs a credible completion estimate. With two dedicated historical workers and all 600 chunks remaining, the ideal completion time is 3,600 seconds. That leaves three hours of the original four-hour window for overhead and variability if processing starts immediately. Recompute using the actual remaining interval and observed cost distribution.

## 5. Build a scheduler around the actual promise

The redesigned path makes three separate decisions. Admission asks whether the platform can accept the obligation. Scheduling chooses who receives the next unit of capacity. Execution limits how much of a shared resource a running job may occupy.

```mermaid
flowchart TD
    G[Authenticated requests] --> A[Resolve entitlement and class]
    A --> B[Charge admission budget]
    B --> J[(Durable job manifest)]
    J --> U[Deadline-sensitive daily work]
    J --> H[Historical queues by entitlement]
    U --> D[Dispatcher with protected daily capacity]
    H --> D
    D --> L[Worker and database concurrency limits]
    L --> F[Verified artifact publication]
    F --> C[Reconcile measured usage]
```

### Choose the unit of admission

A token bucket can accumulate up to a fixed burst allowance and replenish at a configured rate. In a cost-based bucket, a daily file might reserve two worker-seconds while a historical chunk reserves twelve. Estimate from historical data, row counts, partitions or requested dates. Adjust future estimates using observed cost.

A job larger than the bucket’s maximum balance can never become eligible. Split it into bounded chunks or provide an explicit large-job path. Reserve credit atomically across dispatcher instances. Four independent replicas each enforcing the full parent allowance can admit four times the intended aggregate.

Admission estimates are imperfect. Charge appropriate resources for failed work and retries while treating platform faults according to the customer agreement. If the platform underestimates an unusually large report, a hard execution bound and a checkpoint keep one estimate error from blocking a complete pool.

### Protect a minimum and allow borrowing

Suppose four slots are protected for eligible daily work and eight can handle bulk traffic. When the daily queue is empty, allowing bulk workers to borrow the four slots improves utilization. Those borrowed slots cannot be recovered instantly if running jobs are non-preemptible.

The design limits borrowed chunks to a measured safe duration and reserves at least one genuinely idle or promptly reclaimable path when the deadline requires it. A guarantee about reclaim time must include dependency stalls and cancellation behavior. Checking the priority queue every second does little when every worker is inside a thirty-minute export.

### Schedule by cost within a class

Round robin gives each active customer one job per turn. If jobs take twelve and two seconds respectively, equal turn counts yield a six-to-one share of worker time. A deficit round robin scheduler gives each active queue a credit quantum, carries unused credit between visits and dispatches work when the current head fits.

Larger contractual weights can receive larger quanta. When a queue empties, the implementation in the lab discards its unused credit. An idle customer cannot accumulate unlimited priority for the next burst.

| Policy | Useful property | Important failure mode |
|---|---|---|
| Global FIFO | Simple ordering and high utilization | A long batch blocks urgent jobs behind it |
| Strict priority | Fast urgent service under light urgent load | Continuous urgent demand can starve eligible bulk work |
| Equal turns | Easy to explain and implement | Different job costs distort actual shares |
| Weighted deficit scheduling | Allocates estimated work over repeated rounds | Needs bounded cost units and accurate estimates |
| Dedicated pool | Stronger resource separation | Reduced sharing and higher idle cost |

The team chooses protected capacity between classes and cost-based scheduling among busy accounts within a class. Historical work has a minimum service allocation as long as the system is healthy. These choices need explicit overload behavior when all customers simultaneously claim their maximum contractual rates.

### Identify secondary bottlenecks

A fair worker pool can still generate unfair database traffic. One tenant may scan an entire partition while others read a handful of indexed rows. A common connection pool can also allow bulk queries to occupy every session.

Measure connection ownership by class and cap expensive concurrent scans. Use a common query budget, workload-specific pools or physically separate reporting resources where appropriate. Review storage throughput and delivery concurrency too. Isolation at the first queue is only as strong as the next shared resource.

## 6. Hands-on lab A — Why equal turns can be unfair

Run this block with Python 3. A single simulated worker processes two continuously busy queues. One customer has twelve-second jobs. The other has two-second jobs. We stop scheduling when the next job would extend beyond 84 seconds.

Before running, predict which customer receives the most completed files and which receives the most worker time.

```python
from collections import Counter

cost = {"retail": 12, "pharmacy": 2}

def turns():
    while True:
        yield "retail"
        yield "pharmacy"

def deficit(quantum):
    credit = Counter()
    while True:
        for tenant in cost:
            credit[tenant] += quantum[tenant]
            while credit[tenant] >= cost[tenant]:
                credit[tenant] -= cost[tenant]
                yield tenant

def run(policy, horizon):
    work, files = Counter(), Counter()
    elapsed = 0
    for tenant in policy:
        duration = cost[tenant]
        if elapsed + duration > horizon:
            break
        elapsed += duration
        work[tenant] += duration
        files[tenant] += 1
    print("worker seconds", dict(work), "files", dict(files))
    return work, files

a, af = run(turns(), 84)
b, bf = run(deficit({"retail": 6, "pharmacy": 6}), 84)
assert a == {"retail": 72, "pharmacy": 12}
assert af["retail"] == af["pharmacy"] == 6
assert b == {"retail": 36, "pharmacy": 42}
assert bf == {"retail": 3, "pharmacy": 21}
c, _ = run(deficit({"retail": 6, "pharmacy": 6}), 240)
assert c == {"retail": 120, "pharmacy": 120}
print("PASS")
```

### Why does the second result total only 78 seconds?

At second 78 the scheduler selects a twelve-second job. It would finish at second 90. The lab stops before counting that job because it measures completed work within a fixed horizon. A continuously running worker could already have spent six seconds on it at the observation boundary.

In production distinguish completed work, reserved work and actual elapsed occupancy. The SQL query earlier in the chapter clips a running attempt to the measurement window. The lab deliberately exposes the boundary effect by choosing an awkward horizon.

Over a complete 240-second sequence the equal-credit policy allocates 120 seconds to each tenant. It finishes ten historical chunks and sixty daily files. A dashboard counting only completions might call that unfair. The chosen service unit explains the difference.

The generator assumes both queues are continuously backlogged, so it never exercises the empty-queue policy. A production implementation needs explicit rules for removing empty queues, clearing credit, admitting a new tenant and reconciling inaccurate cost estimates.

## 7. Hands-on lab B — How quickly can borrowed capacity return?

This model uses twelve workers. Six hundred historical jobs arrive at second zero. At second 61, four daily files arrive together. Every historical job takes twelve seconds. Each daily file takes two. The model starts a new job only when a worker becomes available.

Compare a strict FIFO dispatch with immediate preference for eligible daily work at the next free slot and with four permanently reserved slots. A reserved worker can wait idle until second 61.

```python
import heapq

def replay(mode):
    slots = [(0, i) for i in range(12)]
    heapq.heapify(slots)
    bulk, daily = 600, 4
    delivered = []
    bulk_end = 0
    while bulk or daily:
        now, worker = heapq.heappop(slots)
        reserved = mode == "reserved" and worker < 4
        if reserved and not daily:
            continue
        priority = mode == "borrow" and now >= 61
        if daily and (reserved or priority or not bulk):
            end = max(61, now) + 2
            delivered.append(end - 61)
            daily -= 1
        else:
            end = now + 12
            bulk_end = max(bulk_end, end)
            bulk -= 1
        heapq.heappush(slots, (end, worker))
    assert len(delivered) == 4
    print(mode, "daily latency", delivered, "historical finish", bulk_end)
    return max(delivered), bulk_end

fifo = replay("fifo")
borrow = replay("borrow")
reserved = replay("reserved")
assert fifo == (541, 600)
assert borrow == (13, 602)
assert reserved == (2, 900)
print("PASS")
```

### Read the trade-off

Under FIFO the historical batch finishes at second 600. The daily files finish at second 602, 541 seconds after arrival. With borrowing, the daily files arrive just after the workers start their next wave at second 60. They wait eleven seconds for that wave and run for two.

The reserved policy delivers the daily files immediately after their own processing time. It leaves eight workers to finish 600 historical jobs in 75 waves. The 300-second difference in bulk completion is the price of this deliberately rigid reservation policy.

The simulation avoids threads, network variability and database contention. Use it to isolate the scheduling rule. A production test should include long queries, lease expiration, worker failure and tenants that start or stop during a round.

### Try three variations

1. Give the retail queue twice the credit in lab A. Choose a horizon covering complete rounds. Check the work ratio and the file-count ratio separately.
2. Change the historical duration in lab B to 90 seconds. Move daily arrival to second one. Compare the worst wait under borrowing against a thirty-second objective.
3. Replace four daily files with forty and use a consistent arrival time. Measure the last file’s completion. A single fast daily request cannot establish the deadline for a burst.

## 8. Release the scheduler under observation

The team first mirrors admissions into a shadow scheduler. It reads job metadata and records which work it would choose without publishing a file or acquiring a live lease. Historical traces reveal how often the new policy would defer a large customer and how quickly it responds to a newly active small tenant.

A shadow replay has limits. Production service times may change when different queries run together. The team next moves a bounded cohort into the real dispatcher, using one authoritative lease mechanism and monitoring duplicate starts. Each job has exactly one active scheduling owner during migration.

The release checklist includes a surge from several keys under one entitlement, a customer with one expensive request, a stream of cheap requests, an idle period followed by a sudden deadline and a database slowdown. Recovery succeeds only when urgent deadlines, historical completion windows and artifact integrity all hold together.

## 9. Five interview questions and model answers

### 1. Why did a compliant customer cause an outage?

The platform limited each credential and counted jobs equally. Many credentials shared one entitlement and the jobs had very different costs. I would enforce aggregate admission against trusted identity and allocate service using the constrained resource.

### 2. Would one queue per tenant solve the problem?

Separate queues make tenant selection possible. They still need a dispatch policy, bounded execution and control over shared dependencies. A tenant can monopolize the database after winning only one worker slot.

### 3. How do you prevent a large customer from starving while protecting small customers?

I would give eligible bulk work a minimum share, bound individual chunks and allocate additional capacity according to contracted weights. I would measure the oldest pending job and projected completion for both classes under sustained demand.

### 4. What is the hidden cost of letting bulk jobs borrow reserved workers?

Reclaim time depends on when the running job can release its slot safely. Without bounded execution or checkpointing, an apparently reserved worker may be unavailable for most of the deadline. I would test arrivals immediately after a long job starts.

### 5. How do you know the emergency reordering did not lose accepted reports?

I would reconcile the original manifest against durable completed, pending, active and exception identities. I would verify the selected artifact and lease generation for each completed job. Message counts can include retries and hide missing business records.

## 10. Closing the incident

The pharmacy receives its daily file before the next cutoff. The retailer finishes the migration inside its original window. Neither customer changes its request pattern.

The team changes the morning review. The first line now shows the oldest eligible file by service class. The second shows the largest shares of occupied worker time. Together they make the original incident visible before support has to ask whose job runs next.

**Next chapter — Autoscaling Failed to Handle a Traffic Spike.** What happens when the scheduler is fair, the workers are busy and new capacity becomes available only after the queue has already missed its deadline?

## Technical references

- [AWS Builders’ Library — Fairness in multi-tenant systems](https://aws.amazon.com/builders-library/fairness-in-multi-tenant-systems/)
- [Azure Architecture Center — Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor)
- [RFC 6585 — HTTP status 429](https://www.rfc-editor.org/rfc/rfc6585#section-4)
- [Linux — Deficit round robin](https://man7.org/linux/man-pages/man8/tc-drr.8.html)
