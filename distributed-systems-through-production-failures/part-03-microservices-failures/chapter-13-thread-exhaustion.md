# Chapter 13 — A Slow Dependency Exhausted All Application Threads

*Distributed Systems Through Production Failures · Part 3 — Microservices Failures*  
**Bhawani Shanker**

At 11:06, a customer opens a receipt that has been sitting in object storage since yesterday. The gateway gives up after two seconds. The object store records no request for that receipt.

A support engineer tries again with a different account. Same result. The network team checks the connection to storage, finds nothing unusual and asks for a trace ID. There is no application trace to send.

Thirty seconds later, the engineer captures a thread dump from one of the affected instances. All 64 request workers are waiting for a merchant directory that the receipt endpoint never calls.

How did a slow directory prevent the application from reading a file?

This fictional incident follows a merchant portal through an afternoon of stalled requests. The measurements are illustrative. The labs use a scheduling model and real local threads. **A request can consume the entire time available to its caller before the first line of its handler runs.**

## 1. Two paths through the portal

Finance teams use the portal for two closely related jobs. The transactions page displays completed payments with a friendly merchant name. The receipts page retrieves an immutable document by payment ID. Both routes authenticate the user and check access to the payment. The directory supplies a display label only. The payment record already contains the stable merchant identifier.

```mermaid
flowchart TD
    U[Portal] --> G[Gateway]
    G --> Q[Server admission queue]
    Q --> W[64 shared request workers]
    W --> T[Transaction list]
    W --> R[Receipt lookup]
    T --> D[Merchant directory]
    T --> P[(Payment store)]
    R --> O[Object storage]
    R --> P
```

Each application instance runs a blocking HTTP server with 64 workers and a bounded waiting queue. Once a worker begins the transactions handler, it reads one page from the payment store, releases the database connection and submits a batch of merchant IDs to the directory. It waits synchronously for the response before encoding the page.

There is one directory request per page. The team removed per-row calls months ago. The directory HTTP client has enough connection capacity to occupy every request worker. It allows up to 15 seconds for a response. The gateway gives the entire request two seconds. Closing the gateway connection does not interrupt a blocking directory read in this implementation.

The receipt handler uses the same server pool. Both paths return quickly under ordinary conditions. Changing a merchant name takes effect on the next page load. Product managers like the freshness. Nobody has written down what should happen when a name is unavailable.

### Price the time a worker is occupied

Consider a representative instance. The arrival rate and average worker ownership time come from the same healthy five-minute interval.

| Route | Requests per second | Mean worker time | Average workers occupied |
|---|---:|---:|---:|
| Transactions | 24 | 125 ms | 3.00 |
| Receipts | 16 | 50 ms | 0.80 |
| Total | 40 | | 3.80 |

The portal looks generously provisioned. Now suppose each transactions request holds a worker for eight seconds. At the same offered rate the directory path alone would require 192 concurrent workers to sustain throughput. The 64 available workers can complete at most eight such requests per second if they do nothing else.

The 192 figure describes demand. A saturated pool cannot actually run 192 requests at once. The difference becomes a queue, a rejection or a request abandoned somewhere upstream. That distinction matters when a dashboard says “concurrency stable at 64.”

## 2. When the gateway goes quiet

An internal directory release changes how large merchant groups are expanded. Its database still returns quickly for most tenants. A small set of accounts takes several seconds to resolve. The portal serves many of those accounts together during a regional accounting cutoff.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 11:00 | Directory rolls out the new expansion path | Monitor its normal success and error counters |
| 11:02 | Directory client spans lengthen on large accounts | Compare response time by merchant-group size |
| 11:04 | Portal workers reach 64 on several instances | Record worker stacks and queue depth |
| 11:06 | Customers report inaccessible receipts | Trace one receipt from the gateway to storage |
| 11:08 | The gateway times out requests missing from application traces | Compare arrival and handler-start counts |
| 11:10 | Incident lead disables directory enrichment | Preserve stable IDs and access checks |
| 11:11 | Workers finish outstanding reads and the queue drains | Check receipt delivery from affected accounts |
| 11:18 | Directory owner rolls back the expansion change | Keep enrichment disabled until an isolated test passes |

Merchants need receipts to challenge disputed payments before a cutoff. The incident lead asks support to identify submissions close to expiry and record their original request times. An outage on a read path can still carry a financial consequence.

### What the gateway knows

```text
11:06:03.100  request=r92 route=receipt upstream=portal-7 admitted
11:06:05.101  request=r92 status=504 upstream_response_headers=absent
11:06:08.442  request=r92 event=handler_started client_connected=false
```

The last line comes from the server’s dispatch hook, added during diagnosis. That request waited 5,342 milliseconds before dispatch. In this case the gateway had already left 3,341 milliseconds earlier. The handler discarded the request before retrieving the object.

The team had instrumented the handler rather than the server’s admission boundary. A trace that begins there can describe only requests that reach it. During severe saturation, the missing portion of the latency distribution is exactly the portion the team needs.

## 3. Follow an occupied worker

```mermaid
sequenceDiagram
    participant G as Gateway
    participant S as Server queue
    participant W as Shared worker
    participant D as Directory
    G->>S: Transactions page
    S->>W: Dispatch
    W->>D: Resolve merchant names
    G->>S: Receipt request
    Note over S: All workers occupied
    Note over G: Both deadlines expire
    D-->>W: Names after eight seconds
    W-->>S: Worker available
    S->>W: Receipt already expired
```

### Step 1 — Separate the queues

The team records three intervals. The first is gateway acceptance to server dispatch. The second is dispatch to outbound directory call. The third is outbound call to actual release of the worker. Clock comparisons between hosts require synchronized clocks or a measured tolerance. Within a process a monotonic clock avoids adjustments to wall time.

| Observation | Healthy instance | Affected instance |
|---|---:|---:|
| Busy request workers | 4 of 64 | 64 of 64 |
| Waiting server requests | 0 | 183 |
| Directory client connections in use | 3 | 64 |
| Directory connection acquisition p95 | 2 ms | 3 ms |
| Receipt object fetch p95 for calls that reach storage | 34 ms | 35 ms |
| Process CPU | 21% | 13% |

The receipt p95 is conditional on reaching storage. It excludes the requests stuck in front of a worker. A low value helps narrow the search but cannot establish that receipts are available.

### Step 2 — Sample the owners

In this example the service runs on the JVM. Use the runtime’s approved diagnostic mechanism to collect several thread snapshots a few seconds apart. The abbreviated stacks below show representative frames. Production captures may contain sensitive application details and should use restricted storage.

```text
sample 11:07:01  workers busy=64
  61  DirectoryClient.resolve -> HttpResponse.read -> socket read
   3  TransactionsPage.load -> encode

sample 11:07:04  workers busy=64
  64  DirectoryClient.resolve -> HttpResponse.read -> socket read
```

A thread state label alone is ambiguous. A thread inside native I/O may look runnable while consuming almost no CPU. Compare the frames, worker identities, downstream durations and completion counters. A busy loop would suggest a different intervention. Threads all waiting on one local mutex would point toward the owner of that mutex.

### Step 3 — Check which timeout fired

The directory team can find a successful eight-second response for the transaction page. The portal gateway recorded a timeout at two seconds. Both observations are accurate. One measures delivery to the portal client library. The other measures service to the customer.

The four relevant limits are independently configured.

| Limit | Controls | Blind spot |
|---|---|---|
| Gateway request deadline | How long the gateway waits for an answer | Outstanding work may continue elsewhere |
| Pool acquisition timeout | How long a caller waits for an outbound connection | Does not bound a read after acquisition |
| Read inactivity timeout | How long the client tolerates no incoming data under its particular implementation | A response that trickles bytes can keep resetting the timer |
| End-to-end operation deadline | Time remaining for the whole operation when enforced across boundaries | Needs propagation and cooperation from the work being cancelled |

The incident owner tests cancellation with a controlled delayed response. The gateway terminates the call. The request worker stays checked out until the directory response arrives. That result explains why a graph of customer timeouts leads the graph of server completions by several seconds.

## 4. Recover receipts first

### Make the optional path genuinely optional

The product owner confirms that the display label can be replaced by the stable merchant ID. The authorization path depends on payment ownership, independent of the directory. The team verifies that a missing name cannot cause two legal entities to be combined in an export or hide the identity required on a receipt.

For this portal the safe fallback is a page labelled “Merchant name temporarily unavailable” with the original identifier. A feature flag bypasses the outbound call before it borrows a connection. The flag is applied to every instance and the team confirms the directory call rate falls. Returning a fallback only after an eight-second wait would leave the workers occupied.

### Deal with old work

The bypass affects newly dispatched requests. A queued request cannot read a flag until a worker takes it. Existing directory calls require separate attention. The team stops automatic refresh, rejects expired queued work at dispatch and uses supported cancellation for outstanding reads where available. The directory owner reduces traffic to the bad release.

If no worker is available to execute a control request, a management route using the same pool will time out too. The incident team uses a separately provisioned configuration channel. Before a rolling restart, it checks the capacity of the remaining instances and the chance that restarting all clients together would create a new connection surge.

### Verify a business outcome

For the next ten minutes, a synthetic client signs in as a dedicated test merchant, retrieves a transaction by stable ID and downloads the matching receipt. The check validates the payment ID and document checksum. The team compares the number of successful receipt deliveries with gateway attempts and watches the age of the oldest waiting request.

A return to low CPU would have told the team very little. The original failure already had low CPU.

## 5. Give the directory a concurrency budget

A bulkhead limits how much shared capacity one category of work can occupy. The first implementation gives directory calls at most 12 concurrent permits per instance. If a permit is unavailable, the transactions handler returns the approved fallback immediately. It never waits in an unbounded line for that permit.

```mermaid
flowchart TD
    G[Gateway] --> Q[Admission and expiry check]
    Q --> W[Shared request workers]
    W --> R[Authorized receipt lookup]
    W --> T[Load transaction page]
    T --> B{Directory permit available?}
    B -->|No| F[Return stable IDs]
    B -->|Yes| D[Deadline-bound directory call]
    D -->|Timeout| F
    D -->|Success| N[Return names]
```

The number 12 leaves room for ordinary variations in directory demand above the observed average of three. It is a hypothesis to test. If 30 instances each admit 12 calls, the directory may see 360 concurrent requests from this service alone. The downstream team must be able to support the total or supply a stricter shared limit.

### Pick the mechanism that limits the scarce resource

| Mechanism | Benefit | Failure mode to test |
|---|---|---|
| Nonblocking semaphore around the call | Low overhead and a clear concurrency ceiling | An early release on caller timeout can leave uncounted background calls |
| Dedicated fixed-size executor with a bounded queue | Separates worker ownership for a blocking client | The submitting handler can still block while waiting for a future |
| Asynchronous I/O | Frees a request thread while waiting for network progress | Outstanding calls still retain memory, connections and downstream capacity |
| Separate service deployment | Isolates CPU, heap and release risk | Adds routing, operational cost and an additional network boundary |

A queue rejection policy that runs the rejected task on the caller’s thread can defeat the intended separation. A policy that silently drops it can leave a future without a completion signal. For optional enrichment, explicit refusal and immediate fallback have a straightforward product meaning.

### Design the deadline backwards

The portal now budgets 1,500 ms internally under a two-second gateway deadline. A typical allocation reserves 150 ms for admission, 400 ms for authorization and page retrieval, 300 ms for enrichment, 200 ms for encoding and transfer, and 450 ms for variability. Each stage checks the remaining time. A request that has already spent 1,250 ms has only 250 ms left before the internal deadline.

If 200 ms must remain for the response, that request has at most 50 ms for enrichment. The team skips the directory when the remaining allowance is below its useful minimum. The limit includes connection acquisition and network work. Any permitted retry shares the same deadline.

### Count the call until it actually ends

```mermaid
flowchart TD
    A[Acquire permit] --> B[Start remote work]
    B --> C{Completed before deadline?}
    C -->|Yes| D[Release permit and return result]
    C -->|No| E[Return fallback to caller]
    E --> F[Request cancellation]
    F --> G[Observe resource release]
    G --> H[Release permit exactly once]
```

Suppose a wrapper times out after 300 ms but the underlying operation occupies a thread for eight seconds. Releasing 12 permits every 300 ms could admit about 320 outstanding operations over eight seconds if execution capacity allowed it. A timeout at the caller can therefore make a badly implemented bulkhead appear healthy while work accumulates behind it.

The owner of the permit needs a reliable completion signal for the protected resource. If cancellation cannot stop the call, the permit stays occupied and new callers receive the fallback. Alert on excessive permit age. That condition may require replacing a broken client or isolating it in a process with a bounded lifecycle.

## 6. Hands-on lab A — Measure the requests that never start

Save the following as `portal_queue.py` and run `python3 portal_queue.py`. The simulation uses 50 ms ticks, eight workers and one shared FIFO queue. Each tick brings two page requests and one receipt. A healthy page or receipt takes one tick. A stalled page holds a worker for 20 ticks. The customer deadline is six ticks.

The lab deliberately scales the pool down so you can follow the first few steps by hand. A worker completing after the deadline still releases its slot at the end of its work. A request whose deadline expires in the queue never starts.

```python
from collections import Counter, deque

def run(limit):
    queue = deque()
    running = []
    counts = Counter()
    peak = 0
    for tick in range(150):
        remaining = []
        for end, deadline, route, remote in running:
            if end <= tick:
                outcome = "ok" if end <= deadline else "late"
                counts[route, outcome] += 1
            else:
                remaining.append((end, deadline, route, remote))
        running = remaining

        if tick < 100:
            for route in ("page", "page", "receipt"):
                queue.append((route, tick + 6))
        while queue and queue[0][1] <= tick:
            route, _ = queue.popleft()
            counts[route, "expired"] += 1

        while queue and len(running) < 8:
            route, deadline = queue.popleft()
            active = sum(task[3] for task in running)
            remote = route == "page" and active < limit
            if route == "page" and not remote:
                counts["fallback"] += 1
            duration = 20 if remote else 1
            running.append((tick + duration, deadline, route, remote))
        peak = max(peak, sum(task[3] for task in running))

    assert not queue and not running
    for route, arrivals in (("page", 200), ("receipt", 100)):
        assert sum(counts[route, result]
                   for result in ("ok", "expired", "late")) == arrivals
    print("limit", limit, "peak", peak, dict(counts))
    return counts, peak

shared, shared_peak = run(8)
isolated, isolated_peak = run(2)
assert shared_peak == 8 and shared["receipt", "expired"] > 0
assert isolated_peak == 2 and isolated["receipt", "ok"] == 100
assert isolated["fallback"] > 0 and isolated["page", "late"] > 0
print("PASS")
```

### Interpret the ledger of work

In the shared case a page that starts its remote call occupies a worker across more than three customer deadlines. Eventually every worker is handling a page. Receipts disappear from the handler’s measurements because they expire in the queue.

The two-permit case protects receipts. It still has late pages. Those are precisely the pages admitted to the slow directory work. The simulation separates two improvements often bundled together in a release. Concurrency isolation protects other callers. A working deadline on the directory operation is still needed to protect its own callers.

Change the remote duration from 20 ticks to four. Adjust the last assertion to require zero late pages in the isolated run and review the shared-case expectations. This variant models a remote operation that actually releases its resource in time. Record both the fraction of pages using a fallback and the fraction meeting the deadline.

## 7. Hands-on lab B — A timed-out future can still own a thread

Run this separate Python 3 block locally. A pair of events controls the order. There is no network call and no race to guess whether the task has started.

```python
from concurrent.futures import ThreadPoolExecutor, TimeoutError
from threading import Event

entered = Event()
release = Event()

def delayed_directory():
    entered.set()
    if not release.wait(10):
        raise RuntimeError("test harness failed to release the worker")
    return "merchant name"

with ThreadPoolExecutor(max_workers=1) as workers:
    first = workers.submit(delayed_directory)
    try:
        assert entered.wait(5)
        try:
            first.result(timeout=0.01)
        except TimeoutError:
            print("caller stopped waiting")
        else:
            raise AssertionError("directory completed too early")
        assert first.running()
        assert not first.cancel()
        receipt = workers.submit(lambda: "receipt")
        assert not receipt.done()
        print("receipt is waiting for the same worker")
    finally:
        release.set()
    assert receipt.result(timeout=5) == "receipt"
    assert first.result(timeout=5) == "merchant name"
print("PASS")
```

The first future is running when the caller stops waiting. Cancelling the future cannot remove a task already executing in this pool. Once the test releases the directory task, the receipt finally runs.

### Try three variations

1. **Separate the receipt executor.** Create a second one-worker executor. Submit the receipt there and require its result before releasing the first worker. What resource might both handlers still share?
2. **Cancel queued work.** In the original experiment cancel the receipt before releasing the directory. Check its cancelled state in place of the receipt-result assertion. Explain the difference between the two cancellation outcomes.
3. **Remove the fallback.** In the scheduling model record an explicit unavailable response for each refused page. Calculate successful receipts, successful complete pages and rejected pages separately. Decide which product contract permits this trade.

## 8. Five interview questions and model answers

### 1. Customers time out while application latency looks normal. Where would you start?

I would align ingress counts with requests that reach the dispatch hook and inspect the oldest queue entry. A handler histogram excludes requests that never start. I would then sample workers and identify which operation holds them beyond the customer deadline.

### 2. Would increasing the server pool from 64 to 256 solve the incident?

It could absorb the illustrated demand temporarily if the directory and all other resources support it. I would first estimate concurrent work from arrival rate and hold time, check the downstream budget and test a slow dependency. Expanding the pool can send more concurrent work to a system already falling behind.

### 3. What is the difference between a bulkhead and a circuit breaker here?

A bulkhead caps the calls that can occupy capacity at the same time. A breaker can stop new calls after observing failures or slow responses and later probe for recovery. The first burst can fill the pool before a breaker has enough samples, so I would still set a concurrency bound.

### 4. The client returned a fallback after 300 milliseconds. When should the permit be released?

When the resource being protected is actually free. I would inspect how the client implements cancellation and attach permit release to the terminal event for the underlying operation. A separate timeout on the waiting caller can finish much earlier.

### 5. Could the same fallback be used if the directory supplied access permissions?

No. An absent authorization decision cannot safely be interpreted as permission. I would preserve isolation, reject or defer requests that need the unavailable check and keep independent authorized routes available. The fallback decision belongs to the business contract for that data.

## 9. Closing the incident

During the next drill, the directory deliberately holds its responses for eight seconds. A test merchant opens the transactions page, sees stable identifiers and downloads a receipt. The reliability team accounts for every ingress attempt, including the requests that end before dispatch.

The acceptance test has one unexpected benefit. To verify the fallback, the team must write down exactly which display fields a merchant application can rely on. The next release will show how easily a change to one of those fields can break an entire consumer.

**Next chapter — A New API Version Broke Existing Consumers.** The provider reports successful responses. One of its oldest consumers cannot read them.

## Technical references

- [Java SE 21 — ThreadPoolExecutor and queueing policies](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [Resilience4j — Semaphore and thread-pool bulkheads](https://resilience4j.readme.io/docs/bulkhead)
- [gRPC — Deadlines, propagation and cancellation](https://grpc.io/docs/guides/deadlines/)
- [Python — Futures, timeouts and cancellation](https://docs.python.org/3/library/concurrent.futures.html)
