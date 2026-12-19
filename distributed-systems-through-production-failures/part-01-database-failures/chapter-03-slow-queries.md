# Chapter 3 — A Single Query Brought Down the Database

*Distributed Systems Through Production Failures · Part 1 — Database Failures*  
**Bhawani Shanker**

At 08:59, a merchant opens the settlements dashboard. The first page shows 50 payments. At 09:01, another merchant opens the same page and sees a spinning wheel. By 09:04, customers who have never used the dashboard are waiting for payment confirmations.

The on-call engineer opens a trace. Acquiring a database connection took two milliseconds. The next span, a single SQL statement, consumed almost the entire five-second request deadline.

“How many rows did we ask for?”

“Fifty.”

“How many did PostgreSQL have to look at?”

Nobody knows. The application records the size of the response.

This fictional incident follows one query through a shared payment platform. The times, measurements and plan excerpts are illustrative. The two labs use synthetic records. **A limit on rows returned tells you very little about the work required to find them.**

## 1. Two workloads on one primary

A payment service records transactions and updates their settlement status. A merchant portal lets finance teams check the latest settled payments before releasing orders. Merchants expect a payment that just settled to appear immediately. For that reason the dashboard reads from the same PostgreSQL primary that accepts payment writes.

```mermaid
flowchart TD
    C[Customer checkout] --> P[Payment service]
    P --> W[Payment pool]
    W --> D[(PostgreSQL primary)]
    M[Merchant dashboard] --> H[History API]
    H --> R[History pool]
    R --> D
    D --> S[(Physical standby)]
    S --> E[Overnight exports]
```

The two services have separate connection pools. A reporting request cannot borrow a payment connection. Both pools still compete for processor time, memory and storage bandwidth on the primary. The standby runs overnight exports and can lag during busy periods.

The history table contains 120 million rows. Each payment has a globally unique payment ID, a tenant ID, a status, an amount in minor currency units and a creation timestamp. The timestamp and payment ID never change. Status can change after creation.

The original dashboard retrieved one payment by its ID. The primary key made that operation cheap. A second index on tenant ID supported occasional account investigations. The new dashboard adds a list of the most recently **created** payments that are currently settled.

```sql
SELECT payment_id, created_at, amount_minor
FROM payment_history
WHERE tenant_id = $1
  AND status = 'settled'
ORDER BY created_at DESC, payment_id DESC
LIMIT 50;
```

The second ordering column matters. Two payments can share a timestamp. Without a unique tie-breaker, either one could occupy the last position on the page. Also notice that the request asks for creation order. Ordering by settlement time would answer a different business question.

The release passed its functional tests. The largest test account had 800 payments. In production, one merchant alone had 18 million. Both datasets produced the same neat page of 50 rows.

## 2. The incident unfolds

At nine every weekday, finance teams sign in to check settlement totals. The new page refreshes automatically. A client retry policy also repeats a failed read once. A query that used to run on demand now runs whenever someone leaves a browser tab open.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 08:45 | New dashboard reaches all merchants | Watch HTTP errors and response time |
| 08:59 | First large account opens the list | A slow query appears in the database log |
| 09:01 | Several large accounts refresh together | Compare traces by tenant size |
| 09:04 | Checkout confirmation latency rises | Declare a major incident and protect writes |
| 09:06 | Primary storage reads surge while lock waits stay low | Inspect active statements and their callers |
| 09:08 | The team disables automatic refresh and retries | Measure whether active queries drain |
| 09:10 | In-flight requests still saturate storage | Disable the list and cancel verified remaining reads |
| 09:12 | Payment latency returns to its usual range | Reconcile uncertain payment outcomes |
| 09:35 | A restored copy reproduces the expensive plan | Test alternative indexes away from production |

The database process stayed up throughout the outage. A connection probe could still execute `SELECT 1`. From a customer’s perspective, the payment service was unavailable whenever it could no longer confirm an order within its deadline.

### What support needs to know

A customer who sees a timeout may already have paid. The payment team looks up the original idempotency key, checks the processor reference and reconciles the local payment record. Support asks customers to check the original order before trying again. A retry that creates a fresh payment identity could charge a customer twice.

The merchant page displays an explicit temporary-unavailability message. An empty table would imply that no payments had settled. That distinction affects whether a warehouse releases orders.

## 3. Follow the time through the system

In Chapter 2 the request spent most of its time waiting to borrow a connection. This time the earliest slow trace tells a different story.

```text
08:59:42 UTC  GET /payments/recent  trace=7fa2  result=200
request duration          4,892 ms
  routing and auth           12 ms
  pool checkout               2 ms
  database client span    4,861 ms
  encode and respond         17 ms
rows returned                50
```

A client span includes network transit, server execution and result transfer. It cannot tell us which part dominated. The team matches the trace to a database log entry using the application name, backend PID and time window. The server reports 4,835 ms for the statement. Investigating JSON encoding can wait.

| Signal | Before rollout | During incident |
|---|---:|---:|
| Checkout confirmation p95 | 110 ms | 2,400 ms |
| History pool acquisition p95 | 2 ms | 780 ms |
| Concurrent copies of the list query in a sample | 0 | 24 |
| Primary storage read throughput | 85 MiB/s | 760 MiB/s |
| Sessions observed waiting on a lock in that sample | 0 | 0 |

Why did pool acquisition rise if the first trace acquired a connection immediately? Each slow query occupied a connection for longer. Eventually the next wave of requests had to queue. Enlarging the pool at that point would let more scans compete for the same storage.

### One query or twenty-four?

The incident title refers to one SQL shape. Twenty-four sessions were executing copies with different parameter values. A single slow invocation could inconvenience one merchant. Repeated concurrent executions put the payment path at risk.

Suppose six requests arrive per second and the average execution takes four seconds. At a stable rate that implies roughly 24 executions in progress. At 40 milliseconds the same arrival rate would average 0.24. This calculation uses a mean duration. Substituting a p95 would give a misleading capacity estimate.

```mermaid
flowchart TD
    A[More dashboard reads] --> B[Concurrent scans]
    B --> C[Storage queue grows]
    C --> D[Queries hold connections longer]
    D --> E[Requests miss deadlines]
    E --> F[Clients retry]
    F --> B
    C --> G[Payment confirmations slow down]
```

The team can break this cycle before it understands every detail of the plan. Stopping refreshes reduces new work. Cancelling selected reads releases capacity already in use.

## 4. Investigate the live database

### Step 1 — Identify work in progress

Use an authorized monitoring session. Capture several short samples in separate transactions. A single sample favors long-running work and misses many short calls. Treat query text as sensitive because it may contain customer values.

```sql
SELECT pid, backend_start, application_name, query_id,
       clock_timestamp() - query_start AS elapsed,
       wait_event_type, wait_event,
       left(query, 160) AS statement
FROM pg_stat_activity
WHERE datname = current_database()
  AND backend_type = 'client backend'
  AND state = 'active'
  AND pid <> pg_backend_pid()
ORDER BY query_start
LIMIT 20;
```

Several history sessions alternate between an I/O wait such as `DataFileRead` and no reported wait. A null wait event alone cannot prove CPU saturation. Check host CPU, read latency, storage queue depth and throughput over the same interval. If a session reports a lock wait, inspect its blockers before blaming a scan.

```sql
SELECT pid, application_name, pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname = current_database()
  AND wait_event_type = 'Lock';
```

A blocked indexed lookup can be slower than a table scan. Changing the index while a transaction holds a conflicting lock would leave the immediate problem unresolved.

### Step 2 — Rank completed work

If the team already collects `pg_stat_statements`, compare snapshots across the incident window. The following query gives a starting inventory for the current database. It assumes the extension is installed and accessible.

```sql
SELECT userid, queryid, calls, rows,
       round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 1) AS mean_ms,
       shared_blks_hit, shared_blks_read, temp_blks_written,
       left(query, 120) AS sample
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database
              WHERE datname = current_database())
  AND toplevel
ORDER BY total_exec_time DESC
LIMIT 10;
```

These counters can cover days of activity. Match entries by database, user, query ID and top-level flag. Check for resets or evictions. For a stable entry, divide the change in total execution time by the change in calls. Subtracting two lifetime averages does not produce the interval average.

Over one minute the list query adds 300 completed calls and 1,200,000 milliseconds of execution time. That is four seconds per call and 1,200 seconds of accumulated execution during 60 seconds of wall time. Concurrent sessions explain the apparent contradiction. In-flight work and failed calls can be missing from the completed totals.

The result counter increases by 15,000 rows. That is exactly 50 per call. We still have no measure of the rows discarded along the way.

### Step 3 — Recover the parameter distribution

A normalized statement can group a tiny merchant and a national retailer under the same query ID. Use approved trace metadata to compare small, typical and exceptionally large tenants. Include accounts with few settled payments. Avoid collecting raw customer data just to reproduce a plan.

Check the deployed index definitions, statistics freshness and recent changes in data volume. On the incident system the tenant index exists and statistics are recent. Running `ANALYZE` again cannot give that index an ordering it lacks.

## 5. Read the plan from the bottom up

Start with plain `EXPLAIN` for the SELECT. Use a representative parameter value in a controlled environment. Plain EXPLAIN asks the planner how it would execute the statement. Adding `ANALYZE` executes it. A query that overloaded production can do so again while you measure it.

```sql
EXPLAIN (COSTS ON)
SELECT payment_id, created_at, amount_minor
FROM payment_history
WHERE tenant_id = 42 AND status = 'settled'
ORDER BY created_at DESC, payment_id DESC
LIMIT 50;
```

On a representative isolated copy, the team runs the same statement with `EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)`. Turning off per-node timing reduces instrumentation overhead while keeping row counts and overall execution time. The following abbreviated example shows a serial plan for clarity.

```text
Limit  (actual rows=50 loops=1)
  -> Sort  (actual rows=50 loops=1)
       Sort Key: created_at DESC, payment_id DESC
       Sort Method: top-N heapsort  Memory: 31kB
       -> Seq Scan on payment_history  (actual rows=14400000 loops=1)
            Filter: ((tenant_id = 42) AND (status = 'settled'))
            Rows Removed by Filter: 105600000
```

### The scan

The sequential scan emitted 14.4 million rows and rejected 105.6 million. With one loop, that accounts for all 120 million rows. PostgreSQL could use the tenant index to locate 18 million entries, but fetching their table pages in scattered order might cost more than reading the table sequentially. The planner chooses among the paths it has.

For a small tenant the same SQL might produce an index scan or a bitmap heap scan. A bitmap can group table fetches by page to reduce scattered reads. That loses the index ordering, so the result may still need sorting.

### The sort

The sort reports 50 rows because its parent requested 50. Its child supplied 14.4 million candidates. A bounded top-N sort can retain a small set of winners as it works. It still has to inspect the last candidate because that payment could be the newest.

The sort used 31 kB in this example. Increasing memory for every sort would do little for a scan that dominated storage traffic. If a plan instead shows an external merge and disk use, investigate temporary I/O and the number of concurrent operations before changing memory limits.

### The limit

The limit stops asking for more rows once it receives 50. Whether that saves substantial work depends on what the child must do before it can deliver the first row.

```mermaid
flowchart TD
    A[Read 120 million rows] --> B[Keep 14.4 million matches]
    B --> C[Consider every match for top 50]
    C --> D[Return 50 payments]
    E[Seek to tenant and status] --> F[Read in requested order]
    F --> G[Stop after 50 visible matches]
    G --> D
```

### Four details that change the diagnosis

| Plan detail | How to interpret it |
|---|---|
| Estimated rows versus actual rows | Compare at the same node. A parent limit may stop a child early. A large discrepancy on a fully consumed scan warrants checking statistics and data skew. |
| Loops | Actual row counts are per-loop averages. A node returning 20 rows across 10,000 loops can emit about 200,000 rows overall. |
| Buffers | A shared hit found a block in PostgreSQL’s cache. A shared read may still be served by the operating system. Parent counts include child activity, so avoid summing the tree. |
| Cost | Planner cost uses relative units. A cost of 9,000 does not predict nine seconds of elapsed time. |

A prepared statement adds another variable. A generic plan reused across tenants can behave differently from the plan for a literal value. Reproduce the application’s preparation behavior and inspect `EXPLAIN EXECUTE` when a console test looks fast but the application remains slow.

## 6. Restore service before building the index

### Stop new work

Disable the expensive route at the server. Older browsers may continue polling long after a frontend rollback. Stop automatic retries, cap concurrent history requests and keep the cheaper payment-by-ID lookup available if measurements show it is safe.

### Drain the remaining scans

Recheck the PID, backend start, query start, role, application and statement immediately before intervention. A pooled backend can finish a dashboard read and start unrelated work between samples. Prefer cancellation through the owning application when possible.

For a verified active read, an authorized operator can request cancellation with `pg_cancel_backend(pid)`. A successful signal request does not prove the statement stopped. Resample activity and check that the client returns or discards the connection correctly. In an explicit transaction, the client must roll back after the error before continuing.

Terminating a session interrupts its other transaction work as well. Reserve that action for a separately assessed case. Restarting the primary would also disconnect healthy payment sessions and invite a surge of reconnects.

### Decide when to reopen

The incident lead watches checkout latency, uncertain payment outcomes, storage read latency, active history queries and pool wait time. The first recovery milestone is normal payment processing with the dashboard disabled. The second is sustained normal processing with a controlled fraction of dashboard traffic restored.

The team keeps the feature disabled during index construction. A concurrent build needs additional I/O and disk capacity. Starting it while storage is saturated could extend the incident.

## 7. Give the query a way to stop early

The query fixes two values and requests a particular order within that group. A multicolumn B-tree can represent precisely that arrangement.

```sql
CREATE INDEX CONCURRENTLY payment_history_recent_idx
ON payment_history
    (tenant_id, status, created_at DESC, payment_id DESC);
```

With tenant and status fixed, the first eligible entry is already at the newest end of the requested range. PostgreSQL can walk forward until it finds 50 visible payments. It may visit additional entries because of row visibility or dead tuples. The amount still comes from the table.

A desirable plan for this workload looks like the following abbreviated example.

```text
Limit  (actual rows=50 loops=1)
  -> Index Scan using payment_history_recent_idx on payment_history
       (actual rows=50 loops=1)
       Index Cond: ((tenant_id = 42) AND (status = 'settled'))
```

The separate sort is gone. Check the number of buffers touched and latency under representative load before declaring victory. An index scan on creation time alone could still search through millions of other tenants’ payments to find 50 for a quiet account.

### Alternatives worth testing

| Design | When it helps | What to measure |
|---|---|---|
| Tenant-only index | Small histories and other tenant lookups | Rows fetched and sorted for the largest accounts |
| Ordered composite index | Several status filters share the same access pattern | Index size, write latency and WAL during status changes |
| Partial ordered index restricted to settled rows | The route always requests settled payments | Whether the planner can prove the query implies the index predicate, especially with parameters |
| Add `INCLUDE (amount_minor)` | Frequent reads of mostly unchanged pages | Index growth and heap fetches during index-only scans |
| Dedicated read model | Repeated reporting competes with checkout despite tuning | Update lag, replay correctness and cost of rebuilding |

An index-only scan can still visit the heap to verify visibility. A recent-payments page often reads actively changing pages. Measure heap fetches before paying to store another column in every index entry.

### Roll out the change

Run the concurrent build outside a transaction block. Check free space, long-running transactions, write load and replica lag first. Track progress through `pg_stat_progress_create_index`. Concurrent builds allow normal writes but require extra work and can wait for existing transactions.

After a failure, inspect the catalog before retrying. An invalid index can consume space and impose update overhead. A matching name alone does not prove the index is usable or has the intended definition.

```sql
SELECT indexrelid::regclass AS index_name, indisvalid, indisready,
       pg_get_indexdef(indexrelid) AS definition
FROM pg_index
WHERE indrelid = 'payment_history'::regclass;
```

Compare results on the same snapshot, then send a small share of live traffic through the optimized route. Include high-volume merchants in that sample. Pause rollout if checkout latency regresses, even if dashboard latency improves.

### Bound the work that remains

The service gives the dashboard a two-second end-to-end deadline. In this example it allows 200 ms to acquire a connection, 1,200 ms for a single statement and 600 ms for other application work and communication. A short lock timeout prevents a read from waiting through a long schema change.

```sql
BEGIN READ ONLY;
SET LOCAL lock_timeout = '150ms';
SET LOCAL statement_timeout = '1200ms';
-- Execute the parameterized history SELECT here.
COMMIT;
```

The lock wait counts toward statement elapsed time. The statement timeout applies separately to each command. Neither setting limits time spent waiting in the application pool. Propagate the remaining request deadline, cancel abandoned work and issue `ROLLBACK` on error. Transaction-local settings expire when the transaction ends.

```mermaid
flowchart TD
    M[Merchant portal] --> G{History capacity available?}
    G -->|No| B[Show temporary unavailability]
    G -->|Yes| H[Bounded history pool]
    H --> Q[Ordered lookup with deadline]
    Q --> D[(PostgreSQL primary)]
    P[Checkout] --> W[Payment pool]
    W --> D
    H --> T[Track waits and timeouts]
    D --> I[Track reads and write latency]
```

The primary still serves both paths. The redesign limits how much work the dashboard can admit and how long individual statements can occupy a session. A separate reporting service remains an option if the business can define acceptable staleness.

## 8. Hands-on lab A — Same answer, different amount of work

Use Python 3 with its standard SQLite module. Save the block as `slow_query.py` and run `python3 slow_query.py`. Everything lives in memory. SQLite gives us a convenient way to count approximate virtual machine work. Its planner and measurements differ from PostgreSQL’s.

Predict the outcome first. All 100,000 rows belong to one of ten tenants. Each tenant has 10,000 payments. Every fifth group of ten is pending. For tenant 2, ID 99992 is the newest settled payment. Several payments share a timestamp.

```python
import sqlite3
from time import perf_counter

db = sqlite3.connect(":memory:")
db.execute("""CREATE TABLE payments (
    id INTEGER PRIMARY KEY, tenant INTEGER, status TEXT,
    created INTEGER, amount INTEGER)""")
db.executemany("INSERT INTO payments VALUES (?, ?, ?, ?, ?)", (
    (i, i % 10, "pending" if (i // 10) % 5 == 0 else "settled",
     i // 100, 100 + i % 700)
    for i in range(100000)
))
db.commit()
query = """SELECT id, created, amount FROM payments
           WHERE tenant = ? AND status = 'settled'
           ORDER BY created DESC, id DESC LIMIT 50"""

def measure(label):
    ticks = 0

    def progress():
        nonlocal ticks
        ticks += 1
        return 0

    plan = db.execute("EXPLAIN QUERY PLAN " + query, (2,)).fetchall()
    print(label, [row[3] for row in plan])
    db.set_progress_handler(progress, 100)
    try:
        start = perf_counter()
        rows = db.execute(query, (2,)).fetchall()
        elapsed = (perf_counter() - start) * 1000
    finally:
        db.set_progress_handler(None, 0)
    print(len(rows), "rows,", ticks, "callbacks,", round(elapsed, 3), "ms")
    return rows, ticks

before, full_work = measure("No secondary index")
db.execute("CREATE INDEX by_tenant ON payments(tenant)")
middle, tenant_work = measure("Tenant only")
db.execute("""CREATE INDEX recent ON payments
              (tenant, status, created DESC, id DESC)""")
db.execute("ANALYZE")
after, ordered_work = measure("Ordered index")

assert before == middle == after
assert len(after) == 50 and after[0][0] == 99992
assert ordered_work < full_work
db.close()
print("PASS")
```

### Read the evidence

Look for a scan and a temporary B-tree for ordering in the first plan. The tenant index can narrow the search, but the engine still has to decide which payments come first. The ordered index should allow a search without a separate temporary sort.

Each callback represents approximately 100 virtual machine instructions. The callback itself adds overhead. Compare the direction of change and the ordered results. A ratio of callback counts cannot predict a production speedup.

The equality assertion compares all three selected fields in order. A faster query that drops the status filter could easily return 50 rows and pass a count-only test. Here it would include pending payments and fail the comparison.

## 9. Hands-on lab B — Inspect PostgreSQL 17 buffer usage

This exercise uses Docker, Bash and the official PostgreSQL 17 image. It runs a disposable cluster without a host mount or published port. Run the block in a local Bash terminal. The container exits after the exercise and Docker removes it.

The lab deliberately uses ordinary index creation on a private table. It disables parallel query for the session to simplify reading the plans. Neither choice is a production tuning recommendation.

```bash
docker pull postgres:17 &&
docker run --rm -i --network none --user postgres \
  --entrypoint bash postgres:17 -s <<'LAB'
set -Eeuo pipefail
work=$(mktemp -d /tmp/ch3.XXXXXX)
cd "$work"
initdb -D data -A trust --no-locale -E UTF8 >/dev/null
trap 'pg_ctl -D data -m fast -w stop >/dev/null' EXIT
pg_ctl -D data -l "$work/server.log" \
  -o "-k $work -c listen_addresses=''" -w start || {
    cat server.log
    exit 1
  }
psql -X -h "$work" -U postgres -d postgres -v ON_ERROR_STOP=1 <<'SQL'
SET max_parallel_workers_per_gather = 0;
CREATE TABLE payment_history (
    payment_id bigint PRIMARY KEY,
    tenant_id integer NOT NULL,
    status text NOT NULL,
    created_at timestamptz NOT NULL,
    amount_minor integer NOT NULL
);
INSERT INTO payment_history
SELECT i, i % 10,
       CASE WHEN (i / 10) % 5 = 0 THEN 'pending' ELSE 'settled' END,
       timestamptz '2026-01-01 00:00:00+00'
           + (i / 100) * interval '1 second',
       100 + i % 700
FROM generate_series(0, 499999) AS g(i);
ANALYZE payment_history;

CREATE TEMP VIEW recent AS
SELECT payment_id, created_at, amount_minor
FROM payment_history
WHERE tenant_id = 2 AND status = 'settled'
ORDER BY created_at DESC, payment_id DESC LIMIT 50;

EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) SELECT * FROM recent;
CREATE TEMP TABLE baseline AS SELECT * FROM recent;

CREATE INDEX by_tenant ON payment_history (tenant_id);
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) SELECT * FROM recent;

CREATE INDEX recent_idx ON payment_history
    (tenant_id, status, created_at DESC, payment_id DESC);
ANALYZE payment_history;
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) SELECT * FROM recent;

DO $$
BEGIN
    IF (SELECT count(*) FROM recent) <> 50
       OR (SELECT max(payment_id) FROM recent) <> 499992
       OR EXISTS (SELECT * FROM baseline EXCEPT ALL SELECT * FROM recent)
       OR EXISTS (SELECT * FROM recent EXCEPT ALL SELECT * FROM baseline)
    THEN RAISE EXCEPTION 'Result mismatch';
    END IF;
END $$;
SELECT * FROM recent ORDER BY created_at DESC, payment_id DESC LIMIT 5;
SELECT 'PASS' AS result;
SQL
LAB
```

### What should change?

| Check | Expected observation |
|---|---|
| Base table | 500,000 payments |
| Tenant 2 | 50,000 payments, including 40,000 settled |
| First plan if it uses a sequential scan | 40,000 qualifying rows and 460,000 removed by the filter |
| Tenant-only index | A sort is still needed if the scan supplies unordered matches |
| Ordered index | Look for a limit over an ordered index scan with far fewer buffer accesses |
| Final check | 50 rows, highest ID 499992 and matching row contents |

The two set differences check membership and multiplicity. SQL tables have no inherent row order, so the final display explicitly orders the sample. The Python lab separately checks sequence equality.

If the middle plan still shows a sequential scan, examine the distribution. Every tenth row belongs to tenant 2. Fetching those records can touch almost every table page. The optimizer has a reason to ignore the new index.

Record the scan type, rows, buffers and execution time for all three plans. Repeat the measurements in the same session before drawing timing conclusions. Building an index itself reads the table and can warm caches. A faster second run alone is weak evidence.

### Try three variations

1. **Change the business question.** Remove the status predicate from the view. Adjust the expected maximum if needed. The index groups rows by status before time. Can it still provide a single newest-first stream across statuses? Test an index on tenant, creation time and payment ID.
2. **Request a deep page.** Add `OFFSET 30000` after `LIMIT 50` in the view and remove the fixed maximum-ID assertion. Inspect how many entries the child of the limit emits. Then use the previous page’s last timestamp and ID in `AND (created_at, payment_id) < ($1, $2)` with bound values instead of an offset. Compare at a fixed snapshot.
3. **Test a deadline.** Insert the following block before the final SQL delimiter. The sleep represents a slow statement. The lab expects one cancellation and verifies that rolling back makes the session usable again.

```sql
BEGIN;
SET LOCAL statement_timeout = '100ms';
\set ON_ERROR_STOP off
SELECT pg_sleep(1);
\set outcome :SQLSTATE
\set ON_ERROR_STOP on
ROLLBACK;
SELECT :'outcome' = '57014' AS cancelled \gset
\if :cancelled
  SELECT 42 AS session_is_usable;
\else
  DO $$ BEGIN RAISE EXCEPTION 'Expected cancellation'; END $$;
\endif
```

SQLSTATE 57014 indicates query cancellation. In the isolated exercise the timeout is the expected cause. In a production log, check the error message and request context because an operator or client can cancel a query too.

## 10. Five interview questions and model answers

### 1. The endpoint returns only 50 rows. Why does it read millions?

The database must establish which 50 satisfy the requested order. I would inspect the child of the limit, the sort input and rejected rows. With an unordered scan every eligible row could displace a current winner. An index matching the equality predicates and ordering can let the executor stop early.

### 2. The table already has a tenant index. Why would PostgreSQL ignore it?

A large merchant may occupy a significant share of the table, with rows spread over nearly every page. Index traversal plus scattered table access can cost more than a sequential scan. I would compare estimates, actual rows and buffers for several tenant sizes and check whether the index also supports the required order.

### 3. Checkout is failing while reports saturate storage. Would you create the index immediately?

First I would limit new reporting work, stop retries and drain or cancel verified expensive reads. I would confirm that checkout recovered and reconcile ambiguous payments. Next I would test the index on representative data, assess disk and write capacity and schedule a monitored build with a rollback plan for the feature.

### 4. A query runs in 20 milliseconds in a console but takes seconds in the application. What would you compare?

I would separate pool acquisition from execution and compare parameter values, prepared plans, transaction state, lock waits and concurrency. I would verify that both clients use the same database and role. A console test with a small merchant and warm pages may exercise an entirely different path.

### 5. Would a one-second timeout prevent this outage?

It limits the duration of individual statements. Hundreds of requests can still consume substantial resources within that second. I would combine a deadline with admission limits, cancellation propagation and bounded retries. I would load-test the failure case and check that payment traffic stays within its service objective.

## 11. Closing the incident

The team adds a large merchant, a quiet merchant and a merchant with almost no settled payments to the release tests. Each run compares the ordered results, measures work at the database and records checkout latency while dashboards refresh. The release owner can disable the list independently of payment processing.

At the next morning peak, the team watches the first large merchant sign in. The dashboard still returns 50 rows. This time the engineers can explain how the database found them and how much work it did along the way.

**Next chapter — Database Deadlocks During Peak Traffic.** Two transactions update the same pair of records. Each statement is fast in isolation. Why does PostgreSQL abort one of them?

## Technical references

- [PostgreSQL 17 — Using EXPLAIN](https://www.postgresql.org/docs/17/using-explain.html)
- [PostgreSQL 17 — Multicolumn indexes](https://www.postgresql.org/docs/17/indexes-multicolumn.html)
- [PostgreSQL 17 — Indexes and ORDER BY](https://www.postgresql.org/docs/17/indexes-ordering.html)
- [PostgreSQL 17 — Monitoring database activity](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL 17 — Statement statistics](https://www.postgresql.org/docs/17/pgstatstatements.html)
- [PostgreSQL 17 — Creating indexes concurrently](https://www.postgresql.org/docs/17/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [PostgreSQL 17 — Client defaults and timeouts](https://www.postgresql.org/docs/17/runtime-config-client.html)
- [PostgreSQL 17 — Server signaling functions](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)
- [Python — SQLite progress handlers](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.set_progress_handler)
