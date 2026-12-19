# Chapter 28 — A Memory Leak Crashed Production Services

*Distributed Systems Through Production Failures · Part 6 — Scalability and Performance Failures*  
**Bhawani Shanker**

At 07:30 the daily reconciliation job starts. At 08:42 its first worker dies. A replacement joins the pool and starts processing statements. Seventy-two minutes later it dies too.

The engineer on call has seen a similar pattern during end-of-month spikes. She doubles the worker’s memory allowance in an isolated replay. The replacement now lasts a little over two and a half hours.

For a moment it looks like a capacity problem. Then she stops the replay halfway through a batch, lets the last active statement complete and takes a second heap measurement. The worker has no requests left. It still owns nearly a gigabyte of statement data.

**Which object needs a completed statement after its receipt has been written?**

This fictional incident follows a Python reconciliation service, although the same investigation applies to many managed runtimes. The traces and production measurements are illustrative. Both labs use small synthetic records and finish without exhausting memory.

## 1. What a worker is supposed to retain

A corporate banking platform compares incoming settlement statements with a transaction journal. Each message refers to one statement in object storage. A worker downloads it, parses its rows, calculates differences and writes a reconciliation receipt.

A second service publishes status updates to the operations portal. The worker sends a small in-process notification after each receipt commits. An event dispatcher delivers the notification to listeners registered for that job.

```mermaid
flowchart TD
    Q[Statement queue] --> W[Reconciliation worker]
    S[(Statement storage)] --> W
    W --> P[Parse and compare]
    J[(Transaction journal)] --> P
    P --> R[(Receipt store)]
    P --> D[Process-wide event dispatcher]
    D --> O[Operations status feed]
```

Workers run for many hours. Keeping a few objects alive for the life of a worker is intentional. Database pools, bounded reference tables, metric instruments and the dispatcher itself belong to that category.

The parsed statement belongs to one job. Its useful life ends after the receipt and any required evidence are durable. A listener needs the job ID, completion status and a small summary. A recent release captures the entire job context so the listener can format a diagnostic message if delivery fails.

### Two different lifetimes

| Object | Owner | Intended lifetime |
|---|---|---|
| Database connection pool | Worker process | Until shutdown |
| Exchange-rate table | Reference cache | Until replacement or expiry |
| Parsed statement | One reconciliation attempt | Until comparison and persistence finish |
| Per-job listener | Notification scope | Until delivery finishes or the attempt exits |
| Receipt | Durable reconciliation store | According to the business retention policy |

The production implementation registers one listener per job in a process-wide dictionary. The normal completion path invokes it. Nobody removes it.

The defect is easy to miss in a review of individual functions. The parser frees its local variables on return. The dispatcher delivers the correct event. A receipt is written exactly once. Only a test that reuses the same dispatcher across many completed jobs reveals the growing ownership problem.

## 2. A repeating crash with a changing clock

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 07:30 | Eight workers begin a larger regional batch | Track processed statements and queue age |
| 08:42 | One worker is killed at its memory limit | Preserve termination evidence and job identity |
| 08:46 | Other workers show similar rising memory floors | Stagger replacement and reduce intake |
| 09:00 | A low-traffic worker is healthy despite running the same build | Compare memory per completed job |
| 09:19 | A drained replica retains completed-job contexts | Capture two controlled allocation snapshots |
| 09:36 | A listener registry grows one entry per job | Disable the new diagnostic listener in a canary |
| 09:54 | The first replacement from 08:42 fails on the old path | Move remaining workers to the verified fallback |
| 10:18 | Queue age begins to decline | Reconcile interrupted jobs and outstanding receipts |

The queue is configured for redelivery. A worker can die after committing a receipt but before acknowledging its message. The replacement must look up the durable receipt using the statement identity and source version. A duplicate notification is annoying. A duplicate financial adjustment would require a separate repair.

### Convert uptime into work

A regional worker starts with a stable 240 MiB process footprint after warm-up. The platform allows 1,024 MiB in this simplified example. Under steady load the observed baseline rises roughly 10 MiB per minute. Short-lived parsing activity can add another 64 MiB.

The approximate remaining growth budget is \(1,024 - 240 - 64 = 720\) MiB. At 10 MiB per minute it takes about 72 minutes to exhaust. At half the completion rate the slope also halves. The failure moves to about 144 minutes.

The team sees 160 completions per minute per worker. Dividing the slope by completions gives an average retained amount of 64 KiB per job. That is a useful search target. The statement parser typically builds about that much auxiliary data per job, even though the raw file can be considerably larger.

| Controlled run | Completion rate | Growth per minute | Growth per completion |
|---|---:|---:|---:|
| Busy worker | 160 | 10 MiB | 64 KiB |
| Quiet worker | 40 | 2.5 MiB | 64 KiB |
| Drained worker | 0 | Approximately zero | Undefined |
| Fixed worker after warm-up | 160 | No sustained growth observed | Within measurement noise |

The estimate assumes a stable mix and a nearly linear slope. Larger statements, allocator behavior and concurrent work change the actual time. The team uses the estimate to choose a safe replacement window while investigating. It keeps a margin because the next file might be unusually large.

## 3. Separate allocation pressure from retention

A worker can allocate gigabytes over its lifetime while using very little memory at any one time. Parsing a record, writing the result and releasing temporary objects is normal. The important quantity is how much remains reachable when comparable work finishes.

Imagine three workers serving the same stream.

```mermaid
flowchart TD
    A[Memory rises during a batch] --> B{After work drains}
    B -->|Live objects return to baseline| C[Inspect peaks and allocator behavior]
    B -->|Live objects rise each round| D[Inspect retained owners]
    B -->|Python heap flat but process grows| E[Inspect native allocations and mappings]
    D --> F{Does growth stop at a known bound?}
    F -->|Yes| G[Check that the bound fits]
    F -->|No| H[Find the path keeping objects alive]
```

The first worker parses large statements and releases its temporary objects. The second retains a reference to every parsed statement. The third builds a legitimate reference cache that reaches a steady size after it sees all supported currencies. Looking at the first ten minutes of resident memory alone may leave these cases indistinguishable.

### Which measurement answers which question?

| Signal | Useful question | Limitation |
|---|---|---|
| Process resident set size (RSS) | How many pages are resident for this process? | Includes memory outside the managed heap and can include shared pages |
| Python traced allocations | Which traced allocation sites account for live blocks? | Tracing misses earlier allocations and some native memory |
| Managed live heap after collection | How much managed state survives comparable work? | The runtime may reserve more memory than it currently uses |
| Container memory | What is charged against the workload’s resource boundary? | The scope may include other processes, file pages and kernel accounting |
| Active jobs and queue depth | Is unfinished work growing? | External queue growth does not by itself imply in-process retention |
| Registered listeners | How many outstanding subscriptions exist? | A listener count alone cannot quantify its retained object graph |

The incident team records all six on a single time axis. Active jobs return to zero on the drained worker. Listener count remains equal to completed jobs. Traced memory grows with that count. The process footprint also rises, although the two curves differ by allocator overhead and other allocations.

### Why forced garbage collection disappoints

A garbage collector needs to preserve objects reachable through live references. The application’s dictionary deliberately points at each listener. Each listener deliberately refers to a job. From the runtime’s point of view these objects remain in use.

CPython generally uses reference counting together with a collector for eligible reference cycles. A reachable chain from a global dictionary is enough to keep the statement alive even when the chain contains no cycle. Calling `gc.collect()` repeatedly may add latency without changing that fact.

An object can become unreachable and its storage available to the runtime while RSS remains elevated. Allocator arenas and partially occupied pages can stay mapped. A useful follow-up experiment runs a second equal-sized batch. If the process reuses the space and live object counts flatten, a high but stable RSS has a different explanation from an ever-growing floor.

## 4. Investigate without making the outage worse

### Step 1 — Keep one source of evidence

Before restarting every worker, record the affected version, process start, resource boundary, termination reason, last durable receipt and last acknowledged message. Preserve a representative worker only if the rest of the fleet can carry the load. A controlled replay from synthetic statements is preferable when the live process holds sensitive financial records.

The platform reports an out-of-memory termination. This establishes how the process ended. The next task is to explain why memory grew. Chapter 32 examines cases where the same termination occurs with no leak at all.

### Step 2 — Compare repeatable boundaries

Warm the service with a representative request mix. Record a baseline after the internal queue drains. Feed 1,000 statements, wait until the last callback completes and record another observation. Repeat with the same distribution, unique job IDs and the same worker.

The new IDs are essential. Reusing one fixture ID can replace a dictionary entry on every iteration. That test validates one object a thousand times and completely misses the behavior of a thousand distinct statements.

Record the number of live jobs, callbacks, cache keys, threads, open resources and pending futures. Compare allocation snapshots at the same phase. A snapshot halfway through parsing cannot be meaningfully compared with an idle baseline without accounting for work still in progress.

### Step 3 — Treat the allocation site as a lead

An illustrative snapshot difference after 1,000 statements reads as follows.

```text
parser.py:81       +62.5 MiB   decoded auxiliary blocks
listener.py:34     +0.2 MiB    listener objects
dispatcher.py:19   +0.1 MiB    registry entries and keys
```

The parser allocates most of the bytes. A developer proposes reducing the decoded block size by half. That would buy time. It would also leave the registry growing forever.

Trace one completed statement backward to its owner. In an isolated reproduction, inspect the dispatcher entry for a known job ID and the object bound to the callback. The following object graph explains why a small dictionary entry retains a much larger buffer.

```mermaid
flowchart TD
    G[Worker module] --> D[Long-lived dispatcher]
    D --> K[Listeners keyed by job ID]
    K --> M[Bound completion method]
    M --> J[Completed job instance]
    J --> B[Decoded statement buffer]
    J --> A[Auxiliary lookup table]
```

The bound method retains its instance. A closure over the job or a partially applied function carrying the same object could have produced an equivalent path. Removing an unrelated parser variable would leave the owner chain intact.

### Step 4 — Prove the hypothesis with one change

In a clean replay, record a weak reference to one job and register its listener. Complete the job and release the caller’s strong reference. The weak reference still resolves. Remove the subscription and repeat the observation after collection. Now it no longer resolves.

A weak reference lets the test observe whether an object remains alive without becoming its permanent owner. Be careful with a debugger, a loop variable or a list of objects created during inspection. Each can accidentally retain the specimen. Run the test outside the interactive debugger when the result seems contradictory.

### A JVM team encounters the same pattern

For a Java worker the team might compare class histograms under matching loads and inspect a heap dump in an approved isolated environment. A histogram can identify a growing population of byte arrays. A dominator view or path to a garbage-collection root can show that a listener registry retains most of those arrays.

```bash
jcmd "$PID" GC.class_histogram
```

This is an example of an operator diagnostic, not a routine health check. Check the installed JVM’s supported commands and impact first. Heap inspections can pause a busy process. A full dump can require substantial disk space and contain financial data, tokens and personal information. Use restricted storage and a deletion plan. If capacity or privacy rules make live capture inappropriate, reproduce elsewhere.

## 5. Contain the leak and protect reconciliation

### Keep the pipeline recoverable

The incident commander reduces worker prefetch, suspends the optional diagnostic listener and establishes a checkpoint for every in-flight statement. Workers stop accepting new messages before replacement. The team waits for bounded in-flight work to finish and records any job that cannot finish within the drain period.

| Evidence on redelivery | Recovery action |
|---|---|
| Receipt exists for the same statement version and checksum | Return the existing outcome and acknowledge under the normal protocol |
| Receipt absent and no external adjustment started | Run the ordinary reconciliation path |
| Receipt exists but the source checksum differs | Route the version conflict to review |
| Adjustment may have reached another service | Resolve the external operation ID before another submission |

A process restart clears the registry. It also discards unpersisted diagnostics and any local progress. Verify that a job can recover from durable sources before replacing the fleet. A large synchronized restart can cause cold-cache traffic and a second incident in object storage.

### Choose a temporary operating envelope

With the 72-minute failure estimate, operations might rotate workers in staggered cohorts after 40 minutes while the fix is tested. Check the replacement rate against the time it takes to warm a new process. If eight workers were started together, a fixed lifetime without jitter would schedule another synchronized event.

Increasing the memory allowance can also buy time when there is genuine spare node capacity. Record the extra reservation, the slope and the deadline to remove the workaround. A larger worker that consumes the node’s last spare memory can make recovery harder for its neighbours.

### Confirm business recovery

After the first stable cohort finishes a complete batch, compare accepted statements, valid receipts, exceptions and in-flight work. For a closed batch of 8,000 distinct statement versions, 7,950 successful receipts and 30 explicit exceptions leave twenty identities to locate. Queue depth alone cannot explain where they went.

The team identifies twelve unacknowledged messages already covered by successful receipts. Those twelve are duplicates of known identities. They do not reduce the count of twenty missing versions. Compare sets of keys before comparing totals.

## 6. Make the subscription lifetime explicit

The redesigned worker persists the required outcome first. A durable delivery record contains a small payload with the approved fields. A separate consumer can retry delivery without retaining the parsed statement. Optional in-process listeners use a subscription handle closed on every exit path.

```mermaid
flowchart TD
    Q[Statement reference] --> P[Parse and compare]
    P --> T[Persist receipt and delivery record]
    T --> C[Close temporary subscription]
    C --> F[Release job context]
    T --> E[(Small pending events)]
    E --> W[Independent notification worker]
    W --> S[Status feed]
```

Registering a listener should produce an ownership decision. Which component closes it? What if notification fails? What if two jobs share a business identifier? A unique subscription token avoids one attempt unregistering another attempt’s callback.

| Option | Advantage | Design obligation |
|---|---|---|
| Explicit registration with guaranteed cleanup | Predictable lifetime | Handle cancellation, exceptions and partial registration |
| One-shot callback removed before invocation | Prevents repeated dispatch through the same entry | Provide a separate retry mechanism when delivery is required |
| Weak listener references | Avoids an unintended strong owner | A listener may disappear before an event is delivered |
| Bounded cache of immutable summaries | Supports recent diagnostics | Bound payload size as well as entry count |
| Durable delivery record | Survives worker death | Retain only permitted data and make delivery idempotent |

The team chooses explicit cleanup for diagnostics and durable records for required status propagation. A weak reference would let the underlying object disappear, which is acceptable for optional observation and dangerous for required business delivery.

### Test failure paths before rollout

Trigger each exit path deliberately. Make the parser reject a malformed file. Let the receipt writer return an error. Simulate notification failure after persistence. Cancel a queued operation before it starts. In each case assert which record must exist, who will retry and whether the listener count has returned to its expected bound.

An asynchronous callback may still be executing during unregistration. Guaranteeing that future dispatches cannot find the callback differs from proving that an existing invocation is finished. A real implementation may need an awaitable close operation, a bounded cancellation period or a copy of a small independent payload.

## 7. Hands-on lab A — Find the object that owns the buffer

Run this block with Python 3. It uses ordinary bound methods, a dictionary and the standard allocation tracer. It creates 128 synthetic 64 KiB buffers, about 8 MiB of payload. No files, services or production data are required.

Predict whether the weak reference to the first completed job will still resolve after the caller returns.

```python
import gc
import tracemalloc
import weakref

listeners = {}

class Job:
    def __init__(self, key):
        self.key = key
        self.decoded = bytearray(64 * 1024)

    def completed(self):
        return self.key

def finish(key, cleanup):
    job = Job(key)
    witness = weakref.ref(job)
    listeners[key] = job.completed
    try:
        assert listeners[key]() == key
    finally:
        if cleanup:
            listeners.pop(key)
    return witness

tracemalloc.start(8)
gc.collect()
before = tracemalloc.take_snapshot()
first = finish(0, False)
for i in range(1, 128):
    finish(i, False)
gc.collect()
after = tracemalloc.take_snapshot()
print("registered", len(listeners), "first alive", first() is not None)
for diff in after.compare_to(before, "lineno")[:3]:
    print(diff)
assert len(listeners) == 128 and first() is not None
assert listeners[0].__self__ is first()
assert sum(len(fn.__self__.decoded) for fn in listeners.values()) == 8 * 1024**2

listeners.clear()
gc.collect()
assert first() is None
last = None
for i in range(128):
    last = finish(i, True)
gc.collect()
assert last() is None and not listeners
print("registered after fix", len(listeners))
tracemalloc.stop()
print("PASS")
```

### What is actually verified?

The snapshot should show a large increase near the allocation of the byte array. Exact line numbers, object counts and allocation overhead vary by interpreter. The assertions rely on object ownership and payload size, independent of whether the process returns pages to the operating system.

The expression `listeners[0].__self__` exposes the bound instance. It is the same object the weak reference observes. Clearing the registry is safe here because the lab has no active work. Clearing every production subscription would drop valid listeners. The actual fix removes each completed subscription individually.

## 8. Hands-on lab B — Cover errors and repeated IDs

This experiment replaces the large buffer with an integer marker. It compares three cleanup policies across successful and failed deliveries. Each run includes 300 attempts, with every tenth delivery failing.

```python
def replay(policy, unique):
    registry = {}
    failed = 0
    for i in range(300):
        key = i if unique else 0
        registry[key] = i
        try:
            if i % 10 == 0:
                raise RuntimeError("synthetic delivery failure")
            if policy == "success":
                registry.pop(key)
        except RuntimeError:
            failed += 1
        finally:
            if policy == "always":
                registry.pop(key)
    return failed, len(registry)

for policy in ("never", "success", "always"):
    print(policy, replay(policy, True), replay(policy, False))
assert replay("never", True) == (30, 300)
assert replay("never", False) == (30, 1)
assert replay("success", True) == (30, 30)
assert replay("success", False) == (30, 0)
assert replay("always", True) == (30, 0)
print("PASS")
```

A test using only key zero can conclude that success-only cleanup is correct. The last successful attempt overwrites the remaining evidence of an earlier failure. Production uses distinct identities. Thirty failed attempts leave thirty entries behind. At a lower failure rate the new slope may be small enough to escape a short canary.

### Try three variations

1. Change the failure interval from ten to one hundred and adjust the assertions. How much longer must the test run to produce the same retained count?
2. In lab A add one extra global list holding `job.completed`. Predict whether clearing the listener dictionary still releases the object. Identify both owners before removing the additional reference.
3. Replace each callback with a tuple containing only the key and a small status. Verify that the weak reference disappears, then inspect the registry size. A smaller leak can still be unbounded.

## 9. Run a meaningful soak test

The test starts with a warm worker and feeds repeated batches of unique IDs. It includes the largest supported statement, realistic error frequencies and repeated cancellation. A control worker runs the old implementation with a safely capped job count.

Measure the post-drain floor for each batch. Normalize the change by completed jobs and record the number of listener entries. Allow enough time for asynchronous delivery cleanup. Define the maximum number of active subscriptions from actual in-flight concurrency. With eight active jobs and one listener per job, a quiescent worker should have zero per-job listeners.

If the control grows by 64 KiB per statement and the candidate stays flat for 10,000 statements, the team has strong evidence against that particular leak. It cannot prove the absence of every smaller leak. Keep a long-running canary through the next busy cycle and include a regression test that fails deterministically when a completed job remains reachable.

## 10. Five interview questions and model answers

### 1. How do you distinguish a leak from a traffic spike?

I would compare live state after equal batches drain and normalize growth by completed work. A spike can raise temporary occupancy. A continuing rise in retained reachable objects after work finishes points toward an ownership problem.

### 2. The largest allocation comes from the parser. Should you rewrite it?

I would first find who retains the parsed object. A small listener registry can own a large buffer through a bound method. Reducing the buffer would extend the time to failure while leaving the lifetime error intact.

### 3. Why can memory stay high after a full collection?

Reachable objects must survive collection. Allocator arenas may also stay mapped after objects are freed, and native memory may lie outside the managed heap. I would compare object counts, traced bytes, process memory and reuse during another batch.

### 4. Would you replace every callback with a weak reference?

Only if disappearing before delivery is acceptable. Required financial status events need durable ownership and explicit delivery semantics. I would close temporary subscriptions on every exit path and keep required outcomes independent of worker memory.

### 5. How would you recover a worker killed between commit and acknowledgement?

I would resolve the statement identity and version against durable receipt and adjustment records. A matching committed outcome can be reused. If an external action is uncertain, I would reconcile that action before sending another instruction.

## 11. Closing the incident

The worker running the repaired build completes the same number of statements that killed its predecessor. It then completes another full batch. At both boundaries the per-job listener count returns to zero.

The most valuable addition to the test suite is small. It completes one failed notification, releases the caller’s reference and verifies that the completed job can disappear.

**Next chapter — One Customer Consumed Most Platform Resources.** Memory now returns to baseline. A new problem appears when one merchant submits enough perfectly valid work to keep every worker busy.

## Technical references

- [Python — Trace memory allocations](https://docs.python.org/3/library/tracemalloc.html)
- [Python — Garbage collection](https://docs.python.org/3/library/gc.html)
- [Python — Function caching](https://docs.python.org/3/library/functools.html)
- [Python — Weak references](https://docs.python.org/3/library/weakref.html)
- [Oracle — Diagnostic commands for the JVM](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)
