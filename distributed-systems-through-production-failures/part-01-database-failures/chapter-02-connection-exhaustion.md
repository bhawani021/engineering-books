# Chapter 2 — Database Connections Are Exhausted

*Distributed Systems Through Production Failures · Part 1 — Database Failures*  
**Bhawani Shanker**

At 09:12 on Monday morning, a support engineer opens a customer’s payment history. The page spins for two seconds and displays “Try again.” She refreshes. This time it loads in 60 milliseconds.

The database dashboard shows 24% CPU utilization. The slow-query dashboard looks normal. A database engineer runs a payment lookup and gets the answer in four milliseconds.

Then an application engineer shares a trace from a failed request. It contains no SQL statement at all.

**The request spent its entire two-second deadline waiting for a connection.** The database never received the query.

This fictional incident follows a payment platform through diagnosis, containment and redesign. The numbers illustrate one workload. The first lab reproduces the problem using Python’s standard library. The second uses PostgreSQL 17 to demonstrate a different failure with similar symptoms.

## 1. Two features, one pool

The payment service runs eight application instances. Each instance owns a pool of 20 PostgreSQL connections. Interactive history requests and background report jobs borrow from the same local pool. A report worker reads payment rows, asks an external service to enrich them with merchant names, and generates a downloadable report.

```mermaid
flowchart TD
    U[Customer] --> G[API gateway]
    G --> H[History handler]
    Q[Report queue] --> W[Report worker]
    H --> P[Shared pool on one instance]
    W --> P
    P --> D[(PostgreSQL)]
    W -->|Merchant lookup while holding connection| M[Merchant directory]
```

The diagram shows one instance. The other seven have their own pools. An idle connection on instance B cannot be borrowed by a request already waiting on instance A.

At 09:00, the scheduled reporting window opens. The merchant directory usually responds in 40 milliseconds. Today some responses take three seconds. This should delay reports. Why does it also break payment history?

### What a checkout actually owns

When a handler borrows a pooled connection, it gets exclusive use of that connection until it returns it. Finishing a query, closing a cursor, committing a transaction and returning a connection are distinct operations. A framework may combine some of them. Check the contract of the driver and pool you use.

```mermaid
sequenceDiagram
    participant W as Report worker
    participant P as Pool
    participant D as PostgreSQL
    participant M as Merchant directory
    W->>P: Borrow connection
    P-->>W: Lease granted
    W->>D: Read payment rows
    D-->>W: Rows after 4 ms
    W->>M: Request names
    Note over W,P: Lease remains checked out
    M-->>W: Names after 3 seconds
    W->>P: Return connection
```

During the merchant lookup, PostgreSQL can report the session as **idle** while the application pool reports the connection as **in use**. Both are correct. PostgreSQL is waiting for another command. The pool is waiting for the borrower to return its lease.

## 2. Reconstructing the outage

| Time | Evidence | Interpretation |
|---|---|---|
| 09:00 | Scheduled reports start | Background work rises |
| 09:04 | Merchant lookup latency rises sharply | Workers spend longer waiting on the network |
| 09:07 | Three instances show 20 of 20 leases in use | Local capacity is exhausted on part of the fleet |
| 09:10 | History errors rise while completed SQL remains fast | Investigate time before query execution |
| 09:12 | A support engineer reproduces intermittent failures | Routing to another instance can mask the problem |
| 09:15 | On-call engineer pauses new report claims | Existing work can finish without replacement |
| 09:17 | Pool waiters drain and history requests recover | Report traffic is implicated |
| 09:25 | A controlled replay reproduces the fault | Moving the remote call outside checkout restores capacity |

The 09:15 action is a containment measure. Pausing a workload changes several variables at once. It cannot, by itself, prove which line of code caused the outage.

### The evidence that separates the hypotheses

The team compares one affected instance with a healthy peer over the same minute. These are illustrative measurements.

| Signal | Instance A | Instance B |
|---|---:|---:|
| Pool capacity | 20 | 20 |
| Checked-out connections at sample time | 20 | 8 |
| Waiting borrowers at sample time | 47 | 0 |
| Successful SQL duration, p95 | 8 ms | 7 ms |
| Completed connection hold time, p95 | 3,120 ms | 90 ms |
| Acquisition timeouts in the minute | 86 | 0 |

The SQL chart excludes requests that never reached PostgreSQL. That explains why its reassuring latency figures coexist with a customer outage. The hold-time chart has a blind spot too. A lease that is never returned may never appear in a histogram recorded on return. Track the age of outstanding leases separately.

A trace from an affected report gives the team a more precise hypothesis.

```text
09:12:00.000  report job starts
09:12:00.002  connection acquired
09:12:00.006  payment query complete
09:12:00.007  merchant request begins
09:12:03.107  merchant response received
09:12:03.108  connection returned
```

The job held the connection for 3,106 milliseconds. The query took four. Almost the entire lease served a dependency that did not use PostgreSQL.

## 3. Find the queue before changing a limit

“Connection exhausted” can mean several different things. Identify which component refused or delayed the request.

```mermaid
flowchart TD
    A[Request timed out] --> B{Pool checkout completed?}
    B -->|No| C{New connections rejected?}
    C -->|Yes| D[Inspect server and role limits]
    C -->|No| E[Inspect lease ages and local waiters]
    B -->|Yes| F{SQL reached PostgreSQL?}
    F -->|No| G[Inspect proxy queue and network]
    F -->|Yes| H[Inspect locks and query execution]
```

With a transaction pooler such as PgBouncer, a successful client checkout can still be followed by a wait for a backend. When application and database traces disagree, add the proxy’s view before ruling out queueing.

| Observation | Likely explanation | Next evidence |
|---|---|---|
| Checkout times out on a few instances | Local pool starvation or uneven work | Per-instance lease ages and worker concurrency |
| Checked-out count climbs across quiet periods | Missed returns or stuck operations | Acquisition stack samples and cancellation paths |
| PostgreSQL rejects new sessions with SQLSTATE 53300 | Server, database or role connection limit | Server error text, connection settings and session counts |
| Many sessions are idle in a transaction | Application stopped issuing commands inside an open transaction | Transaction age and owning request |
| Many active sessions wait on locks | Blocking transactions | Blocking process IDs and transaction age |
| Proxy clients wait while database CPU is low | Proxy pool cap or unavailable upstream | PgBouncer pool and server statistics |

## 4. PostgreSQL investigation runbook

Use an approved monitoring connection. During server-wide saturation, opening a new ordinary connection may itself fail. Plan an administrative access path before an incident. Visibility into other users’ sessions depends on monitoring privileges.

### Step 1 — Establish the server budget

```sql
SELECT name, setting, unit, pending_restart
FROM pg_settings
WHERE name IN ('max_connections', 'reserved_connections',
               'superuser_reserved_connections')
ORDER BY name;

SELECT rolname, rolconnlimit
FROM pg_roles
WHERE rolname = 'payments_app';

SELECT datname, datconnlimit
FROM pg_database
WHERE datname = current_database();
```

Replace the example role name with the actual service role. A role or database limit of -1 means no separate limit at that level. Other limits still apply. Reserved slots protect privileged access. Count them only when planning the roles authorized to use them.

### Step 2 — Group sessions by owner and state

```sql
SELECT datname, usename, application_name, state,
       wait_event_type, wait_event, count(*) AS sessions
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY datname, usename, application_name, state,
         wait_event_type, wait_event
ORDER BY sessions DESC;
```

Set a recognizable application name on each service or worker group. Use instance labels in application telemetry to investigate one saturated pool. Avoid customer identifiers in connection labels.

- **active** means a query is executing. A non-null wait event can reveal that it is blocked.
- **idle** means the backend is waiting for another client command. A healthy pool often has idle sessions.
- **idle in transaction** means a transaction remains open between statements. Check what it holds and why it is still open.
- **idle in transaction (aborted)** means an error left an open transaction in a failed state. The caller needs to roll back before continuing.

A PostgreSQL session does not reveal whether an application has returned its lease. Join the database evidence with pool telemetry.

### Step 3 — Locate old transactions and blockers

```sql
SELECT pid, application_name, state,
       clock_timestamp() - xact_start AS transaction_age,
       clock_timestamp() - state_change AS time_in_state,
       wait_event_type, wait_event,
       pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname = current_database()
  AND backend_type = 'client backend'
  AND pid <> pg_backend_pid()
  AND (xact_start IS NOT NULL OR state = 'active')
ORDER BY xact_start NULLS LAST
LIMIT 30;
```

Run diagnostic queries in short transactions so repeated observations are fresh. An old transaction deserves investigation, especially when it holds locks or delays cleanup of obsolete row versions. Age alone is insufficient reason to terminate it.

In this incident the query shows no material blocking chain. That fits the report trace. The worker used an autocommit read and held its lease after the statement finished.

### Step 4 — Review application metrics alongside the database

Record checkout attempts, completed acquisitions, timeouts, returns, current borrowers, pending requests, maximum checkout age and connection-creation failures. Track them per pool and instance. Sample traces around the oldest leases.

If the application uses PgBouncer, an authorized operator can run these commands in its administrative database.

```sql
SHOW POOLS;
SHOW STATS;
SHOW SERVERS;
```

Look for waiting clients, idle server connections and maximum client wait by database and user. A queue for one user can grow even when another user’s pool has idle servers.

## 5. Restoring service safely

The incident lead chooses to protect interactive history and defer enrichment. Payment processing is monitored separately. The team does not restart the entire fleet.

1. **Stop admitting more background work.** Pause report claims and preserve queue offsets or job IDs. Avoid acknowledging unfinished jobs.
2. **Bound the wait.** Reject excess work early when it cannot finish within the caller’s deadline. Prevent immediate retries from creating another queue.
3. **Let outstanding leases drain.** Watch the oldest checkout, current waiters and timeout rate on each affected instance. Verify customer requests from outside the service.
4. **Escalate only when evidence warrants it.** If one verified query is blocking progress, an authorized operator may cancel that statement. Cancelling a query does not close an idle session or guarantee the surrounding transaction ends. Terminating a session disconnects its client and rolls back uncommitted work. Assess retry and payment implications first.
5. **Recover stuck instances gradually.** If leases never return, drain and recycle one affected instance at a time while monitoring reconnect rates and remaining capacity.
6. **Resume reports in small batches.** Check queue age, duplicate job attempts and completion counts. Pause again if checkout waits rise.

If a client timed out after submitting a payment, verify the payment outcome using its business identifier before retrying. A connection error is not proof that a write failed.

### Why increasing the pool can amplify the incident

Doubling every pool from 20 to 40 would lift the fleet ceiling from 160 to 320 connections. The example database allows 200 total connections. A change intended to relieve three overloaded instances could make every instance compete for the same limited server capacity.

Extra backends can also increase memory pressure, context switching and contention. Raising a cap is justified only after measuring capacity and checking the entire path.

## 6. Designing a connection budget

Start with a global ceiling and then estimate demand. Both calculations matter.

### The supply calculation

Assume a direct connection from each application pool to PostgreSQL. There is one pool per instance in this example.

| Allocation | Connections |
|---|---:|
| PostgreSQL maximum | 200 |
| Reserved administrative slots | −5 |
| Other services, monitoring and scheduled tools | −35 |
| Operational headroom | −20 |
| **Available to the payment service** | **140** |

Under normal operation, eight instances with pools of 20 can request 160 connections. During a rollout, two additional instances can bring that ceiling to 200. The original configuration exceeds its budget even before a slowdown.

For ten simultaneous instances, the initial ceiling is **140 ÷ 10 = 14 connections per instance**. One possible split is 12 for interactive requests and two for reports. If each instance runs multiple processes with independent pools, divide the budget across those processes too. Include overflow connections and old instances still draining.

A ceiling is not an instruction to open every connection eagerly. Enforce the same reasoning at the autoscaler’s maximum size, or give the service an independently enforced global backend limit.

### The demand calculation

Little’s Law relates steady-state average concurrency to throughput and mean time in the system. For checked-out leases, use completed checkouts per second and the mean duration from acquisition to return. Exclude time waiting to acquire the lease.

| Workload per instance | Checkouts per second | Mean hold time | Average leases needed |
|---|---:|---:|---:|
| Interactive traffic | 200 | 20 ms | 4 |
| Reports before slowdown | 8 | 50 ms | 0.4 |
| Reports during slowdown, if all demand were served | 8 | 3 seconds | 24 |
| Reports after moving enrichment outside checkout | 8 | 10 ms | 0.08 |

The third row describes offered demand. A pool with 20 connections cannot sustain 24 simultaneous report leases plus interactive work. Requests queue, time out or get rejected. Averages also hide bursts. Validate the proposed allocation under peak traffic, uneven routing, deployment overlap and a degraded dependency.

Moving enrichment outside the lease removes pressure from PostgreSQL. The report workers still wait on the merchant directory. Give that dependency a concurrency limit and a bounded backlog of its own.

## 7. The permanent fix

The report needs a small set of payment fields. Read a bounded page, materialize the fields, close the cursor and return the connection before calling the merchant directory. When saving the result, borrow a connection briefly and check that the source version still matches.

```mermaid
flowchart TD
    H[History API] --> A[Interactive pool up to 12]
    A --> D[(PostgreSQL)]
    Q[Bounded report queue] --> W[Report worker]
    W --> B[Report pool up to 2]
    B --> D
    W -->|After returning lease| M[Merchant directory]
    M --> V[Version check and save]
    V --> B
```

Releasing a lease between read and write creates a consistency question. What if a payment is refunded while the merchant lookup runs? Store a source version with the job. If the version changes, refresh the affected record or rebuild the page. For an exact historical statement, use an agreed as-of dataset or immutable snapshot. A series of independent reads does not automatically provide one consistent snapshot.

### Timeout boundaries

| Boundary | What it limits | What it misses |
|---|---|---|
| Pool acquisition timeout | Waiting for a lease | Work after checkout |
| Connection establishment timeout | Creating a new connection | Waiting for a borrowed connection |
| PostgreSQL lock_timeout | A lock acquisition wait | CPU-intensive queries |
| PostgreSQL statement_timeout | Time executing a statement, including waits | Time spent waiting in the application pool |
| idle_in_transaction_session_timeout | Idle time inside an open transaction | Idle leases outside transactions |
| Request deadline | End-to-end work if propagated | Detached tasks that ignore cancellation |

For an illustrative two-second API deadline, reserve 150 ms for checkout, 800 ms for SQL, 600 ms for other processing and 450 ms for response delivery and variability. Propagate the remaining deadline at every step. Do not grant each retry a fresh two seconds.

### Where PgBouncer helps

PgBouncer can multiplex many client connections over fewer PostgreSQL backends. In transaction pooling mode, it returns a backend to the pool at the end of a transaction. An application that keeps a transaction open across a remote call can still monopolize a backend. A local application pool can still run out of leases even when PgBouncer has spare capacity.

Check session-dependent features before changing pooling mode. Session-level settings, temporary objects, advisory locks and prepared statements require careful compatibility checks. Budget backend pools across database and user combinations and across proxy replicas. A client limit alone does not define the total backend count.

## 8. Hands-on lab A — Make a fast query time out

**Requirements:** Python 3.10 or later with the standard sqlite3 module. No external service or package is needed. Save the following block as `pool_lab.py` and run `python3 pool_lab.py` with assertions enabled.

The exercise isolates application-side checkout behavior. It uses four independent in-memory SQLite connections and read-only constant queries. It does not emulate PostgreSQL transaction semantics. A barrier makes all four workers reach the same point before the customer lookup begins.

Predict what changes when the remote call moves outside the checkout block. The pool size, SQL and number of workers remain constant.

```python
import queue
import sqlite3
import threading
import time
from concurrent.futures import ThreadPoolExecutor
from contextlib import contextmanager

SIZE = 4
pool = queue.Queue(maxsize=SIZE)
for _ in range(SIZE):
    # Exclusive checkout ensures only one thread uses a connection at a time.
    pool.put(sqlite3.connect(":memory:", check_same_thread=False))

class PoolTimeout(Exception):
    pass

@contextmanager
def borrow():
    try:
        connection = pool.get(timeout=0.25)
    except queue.Empty as exc:
        raise PoolTimeout("No free connection within 250 ms") from exc
    try:
        yield connection
    finally:
        pool.put_nowait(connection)

def lookup():
    start = time.monotonic()
    try:
        with borrow() as db:
            assert db.execute("SELECT 42").fetchone() == (42,)
        result = "success"
    except PoolTimeout:
        result = "timeout"
    print("lookup:", result, round(1000 * (time.monotonic() - start)), "ms")
    return result

def experiment(hold_during_remote_call):
    ready = threading.Barrier(SIZE + 1, timeout=10)
    release = threading.Event()

    def remote_call():
        ready.wait()
        if not release.wait(timeout=10):
            raise RuntimeError("simulated dependency stalled")

    def report():
        with borrow() as db:
            value = db.execute("SELECT 1").fetchone()[0]
            if hold_during_remote_call:
                remote_call()
        if not hold_during_remote_call:
            remote_call()
        return value

    with ThreadPoolExecutor(max_workers=SIZE) as workers:
        jobs = [workers.submit(report) for _ in range(SIZE)]
        try:
            ready.wait()
            print("free while reports wait:", pool.qsize())
            assert pool.qsize() == (0 if hold_during_remote_call else SIZE)
            outcome = lookup()
            assert outcome == ("timeout" if hold_during_remote_call else "success")
        finally:
            release.set()
        assert [job.result() for job in jobs] == [1] * SIZE
    assert pool.qsize() == SIZE

print("A. Connection retained")
experiment(True)
print("B. Connection released")
experiment(False)

print("C. Leaked checkouts")
lost = []
try:
    for _ in range(SIZE):
        lost.append(pool.get_nowait())
        print("free after missed return:", pool.qsize())
    assert lookup() == "timeout"
finally:
    for connection in lost:
        pool.put_nowait(connection)

print("D. Exception-safe checkout")
for _ in range(2 * SIZE):
    try:
        with borrow() as db:
            db.execute("SELECT 1").fetchone()
            raise ValueError("simulated invalid report")
    except ValueError:
        pass
    assert pool.qsize() == SIZE
assert lookup() == "success"
for _ in range(SIZE):
    pool.get_nowait().close()
print("PASS")
```

### Interpret the results

| Run | Free connections at the key moment | Customer lookup |
|---|---:|---|
| A. Workers hold their leases | 0 | Times out around 250 ms |
| B. Workers return leases first | 4 | Succeeds immediately under normal conditions |
| C. Four borrowers miss their returns | 0 | Times out around 250 ms |
| D. Eight exceptions with guaranteed cleanup | 4 | Succeeds |

A and C produce the same symptom. In A the leases return when the dependency responds. In C they would remain unavailable without the explicit lab cleanup. This difference explains why a temporary slowdown can disappear on its own while a leak often survives a quiet traffic period.

The demonstration pool returns a connection in a finally block. A production pool must also roll back unfinished transactions, reset relevant session state and discard broken connections. Use a driver-supported pool for production.

### Experiments

1. Change SIZE to 8. The simulation also starts eight workers. Run A still times out. Increasing capacity and demand together preserves the failure.
2. Change the checkout timeout to 0.5 seconds. The blocked lookup takes longer to fail. No new capacity appears.
3. Inside report(), put the remote call before the checkout and remove both other calls to it. Both runs should now have free connections. Update the first run’s expected values to reflect your prediction before rerunning.

## 9. Hands-on lab B — Reach a PostgreSQL role limit

This optional exercise demonstrates a server rejection even when the database has spare capacity. Use a fresh disposable container with synthetic data only. It publishes no network ports. The password is a throwaway initialization value for this isolated container. The commands assume the standard local socket authentication supplied by the official image.

### Terminal 1 — Start the sandbox

```bash
docker run --name ch2-pool-lab --rm -d --network none \
  -e POSTGRES_PASSWORD=local_demo_only postgres:17
docker logs -f ch2-pool-lab
```

Wait for initialization to finish and the final server to report that it is ready for connections. Press Ctrl+C to stop following the logs. Then run the following commands in the same terminal.

```bash
docker exec ch2-pool-lab psql -U postgres -d postgres -v ON_ERROR_STOP=1 \
  -c "CREATE ROLE report_demo LOGIN CONNECTION LIMIT 1;"
docker exec -it ch2-pool-lab psql -U report_demo -d postgres
```

At the psql prompt, run the following statement and leave the session open.

```sql
SELECT current_user, pg_backend_pid();
```

### Terminal 2 — Attempt a second connection

```bash
docker exec ch2-pool-lab psql -U report_demo -d postgres -c "SELECT 42;"
```

Expect a fatal error reporting too many connections for the role. The first session is idle, but it still occupies the role’s one slot. Inspect it from the administrative role.

```bash
docker exec ch2-pool-lab psql -U postgres -d postgres \
  -c "SELECT pid, usename, state, wait_event FROM pg_stat_activity WHERE usename = 'report_demo';"
```

In Terminal 1, type `\q` at the psql prompt. Then repeat the failed command in Terminal 2. It should return 42. Remove the disposable instance when finished.

```bash
docker stop ch2-pool-lab
```

**Compare the failure signatures.** Lab A timed out waiting for an existing lease. Lab B attempted to establish a new session and PostgreSQL explicitly refused it. In Lab A, searching the server log for a rejected login would miss the failure.

## 10. Incident review and release checklist

The merchant directory slowdown triggered the incident. Holding a connection across that call transferred the delay into the database pool. Sharing the pool gave report jobs the ability to block interactive reads. Fleet-level dashboards obscured the first affected instances.

Before releasing the fix, replay the same report volume and merchant latency distribution at the same interactive load. Compare results with the original implementation. Define the acceptable error and latency thresholds from the service’s objectives before running the test.

| Test | Required evidence |
|---|---|
| Slow merchant responses | Interactive checkout latency stays within its budget |
| Exception after checkout | Borrowed count returns to baseline |
| Cancellation during SQL | The transaction ends and the next borrower gets a clean session |
| Rolling deployment at peak load | Aggregate connections stay within budget |
| Report queue recovery | Each job completes once from the customer’s perspective |
| Concurrent refund | The report reflects the agreed version or is regenerated |
| Lost database connection | The pool discards the damaged session and reconnects at a bounded rate |

Alert on sustained acquisition waits, checkout timeouts and unusually old leases. Add a secondary alert for growing report age. Otherwise the redesign can protect interactive traffic while an invisible backlog accumulates for hours.

## 11. Five interview questions and model answers

### 1. PostgreSQL CPU is low and queries are fast. Why are API requests timing out?

I would split the request trace into pool acquisition, connection establishment, SQL execution and other dependency calls. If failed requests never acquire a connection, I would compare active leases, pending borrowers and checkout ages per instance. Completed-query metrics exclude requests that time out before sending SQL.

### 2. How would you distinguish a connection leak from a slow dependency?

I would stop new background work and watch whether old leases return as outstanding calls complete. For persistent leases, I would inspect sampled checkout locations, exception handling, cancellation paths and missing cleanup. I would reproduce both paths under controlled load and check that outstanding leases return to baseline.

### 3. How would you size a pool for a service with autoscaling?

I would subtract administrative reserves, other workloads and headroom from the database connection limit. Then I would divide the remaining budget across peak simultaneous instances, including rollout overlap and independent worker processes. I would estimate average demand using checkout throughput and mean hold time, then load-test bursts and degraded dependencies. If demand exceeds supply, I would first reduce lease duration or admitted concurrency.

### 4. Would PgBouncer have prevented this incident?

It could reduce backend use if each query finishes its transaction before the remote call. The application still holds a local lease, so requests may continue to time out at checkout. I would shorten the lease, isolate interactive capacity and verify pooling-mode compatibility before introducing a proxy.

### 5. What would you do in the first five minutes as incident commander?

I would identify the affected customer journeys, pause new nonessential report work and prevent retry amplification. I would assign an engineer to inspect per-instance pools and another to check server limits, blockers and transaction age. I would track customer success and queue depth during recovery, then bring reports back gradually. If writes have uncertain outcomes, I would require reconciliation before replay.

## 12. Closing the incident

A day later, the team repeats the test with the merchant directory deliberately slowed. Reports take longer, as expected. This time customers can still see their payments. The service has preserved the more important promise even while a dependency is unhealthy.

The decisive measurement was the gap between four milliseconds of database work and three seconds of connection ownership. When a scarce resource runs out, find out **who owns it, what they are waiting for and when they give it back**.

**Next chapter — A Single Query Brought Down the Database.** This time the request acquires a connection immediately. Its execution plan explains why the rest of the platform slows down.

## Technical references

- [PostgreSQL 17 — Connections and authentication](https://www.postgresql.org/docs/17/runtime-config-connection.html)
- [PostgreSQL 17 — Monitoring database activity](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL 17 — Client connection defaults and timeouts](https://www.postgresql.org/docs/17/runtime-config-client.html)
- [PostgreSQL 17 — Role attributes and connection limits](https://www.postgresql.org/docs/17/role-attributes.html)
- [PostgreSQL 17 — Server signaling functions](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)
- [PgBouncer — Configuration](https://www.pgbouncer.org/config.html)
- [PgBouncer — Pooling mode compatibility](https://www.pgbouncer.org/features.html)
- [PgBouncer — Administrative commands](https://www.pgbouncer.org/usage.html)
