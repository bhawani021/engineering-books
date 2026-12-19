# Chapter 24 — Thousands of Requests Rebuilt the Same Cache Entry

*Distributed Systems Through Production Failures · Part 5 — Caching Failures*  
**Bhawani Shanker**

When the championship final ends, 30,000 viewers open the public leaderboard in one second. A minute later the leaderboard expires. The score database receives 6,000 requests for exactly the same ranking.

The query plan is good. The index is present. Each request has the right competition ID and score revision. The first few queries finish in 200 milliseconds. The last requests wait several seconds for a connection.

An engineer compares two completed responses. They are identical down to the last byte.

“What did we learn by running the query the second time?”

This fictional incident examines a cache stampede. A popular result becomes unavailable and many callers discover the absence before anyone finishes rebuilding it. The examples use synthetic measurements. The labs demonstrate how to coordinate equivalent requests and how a paused worker can publish after its lease expires.

## 1. One expensive answer

A sports platform publishes a public leaderboard after a match. The top 100 positions depend on the competition, scoring rules, published score revision and tie-breaking order. Building a complete response requires a ranked query, a badge lookup and a translation step.

Personal details such as a viewer’s own rank are displayed separately. They depend on the authenticated user and cannot be shared with other viewers.

```mermaid
flowchart TD
    V[Viewer] --> G[Results gateway]
    G --> A[Leaderboard API]
    A --> R[(Redis public ranking)]
    A -->|Miss| D[(Ranking database)]
    A --> B[Badge service]
    G --> U[Personal rank service]
    U --> P[(Private user records)]
```

The public result has a 60-second cache lifetime. Forty application processes share one Redis instance. Each process handles hundreds of concurrent requests. Any process can rebuild the ranking.

The original code follows a familiar sequence. Read the cache. If the value is missing, calculate the leaderboard, store it and return the answer. A successful application test verifies that the second request hits Redis.

That test issues the second request after the first has finished. The production problem lives in the interval between the first miss and the first successful publication.

### Calculate the exposure window

At a steady 30,000 requests per second for one key, a 200-millisecond rebuild exposes roughly 6,000 arrivals to the missing value. Each arrival can start another rebuild. If the origin slows to 800 milliseconds before the first result becomes available, as many as 24,000 arrivals can encounter the absence.

These are estimates of offered attempts, assuming every caller checks the missing key and no protection intervenes. Pool limits, deadlines and request admission determine how much work actually starts. The calculation helps explain why a short gap can saturate a system with a high average hit rate.

## 2. The minute after the match

| Time (UTC) | Observation | Decision |
|---|---|---|
| 20:00:00 | Final score revision 917 is published | Build the public leaderboard |
| 20:00:01 | Viewers receive the same cached result | Continue live coverage |
| 20:01:00.000 | The key expires | First process begins rebuilding |
| 20:01:00.050 | Hundreds of equivalent reads reach the origin | Database pool begins to queue |
| 20:01:00.200 | First replacement becomes available | Existing rebuilds continue |
| 20:01:02 | Newly arrived viewers see the ranking while earlier requests still wait | Inspect in-flight work and request age |
| 20:01:08 | Incident lead switches the public route to the approved snapshot | Protect score correction and private rank traffic |
| 20:02:00 | Next scheduled boundary passes under observation | Compare rebuilds per key across the fleet |

The leaderboard appears recovered shortly after the first cache write. The database graph remains elevated. Hundreds of tasks are still waiting for permission to perform a calculation whose result is already available.

A viewer who arrived later receives a faster response than a viewer who arrived just after expiry. That pattern gives the on-call team a useful clue. New requests and old work are following different paths.

### Why a small increase in origin time matters

The ranking database originally completes a rebuild in 200 milliseconds with one worker. During the incident, parallel copies compete for buffers and I/O. Badge requests exceed their own connection budget. The time until the first complete response grows.

```mermaid
flowchart TD
    E[Popular result expires] --> M[Many simultaneous misses]
    M --> Q[Duplicate builds compete for resources]
    Q --> L[First publication takes longer]
    L --> M
    Q --> T[Unrelated requests wait]
    T --> R[Viewer retries]
    R --> M
```

The system now produces two sources of demand. New viewers arrive naturally and impatient clients repeat earlier requests. A retry can enter a process that has no knowledge of the first attempt. Extending the cache lifetime from one minute to five minutes reduces how often the event occurs. It leaves the same failure window at each expiry.

## 3. Prove that the requests are equivalent

### Step 1 — Count builds separately from misses

A miss is an observation. A rebuild is a decision. The service adds counters for the cache outcome, origin load attempts, joined requests, successful publications, rejected publications and caller timeouts.

For a short controlled sample, it also records a safe fingerprint of the public computation. Production metric labels remain low-cardinality. A leaderboard ID per metric series would create an observability problem of its own.

```text
competition=final-7 revision=917 locale=en ranking_rule=3
lookup_misses=6000 origin_attempts=6000 distinct_build_keys=1
first_publish_ms=200 queued_after_publish=5240
```

If 6,000 misses cover 6,000 independent keys, a singleflight implementation has little to share. Here 6,000 misses map to one result. That difference separates this incident from the broad expiration burst in Chapter 22.

### Step 2 — Inspect the key’s meaning

The service initially proposes using the URL path as the coordination key. Two requests with the same path can differ in language, scoring rule, competition phase or access entitlement. Sharing the first computed answer could display the wrong rules or reveal private information.

The public computation uses a normalized identity with competition ID, published revision, ranking rule, page boundary, language and public visibility scope. The service verifies access before joining. Personalized rank remains a separate call.

A more efficient variant shares an untranslated public ranking and applies language-specific labels afterward. That reduces the number of computations while retaining correct local presentation. Only use this split when the language does not change the ranking scope or sorting rules.

### Step 3 — Follow a worker after its wait

The team captures a slow trace from a queued request. It performed its initial Redis lookup at 20:01:00.070, acquired a database slot at 20:01:01.320 and started querying immediately. The replacement had been available for more than a second.

A second cache check after acquiring permission would have avoided that query. The optimization matters even with a coordinator. A new leader chosen after another process has finished may discover that the answer is already present.

The second check cannot prevent every simultaneous build. Two processes can both pass it before either publishes. It is a cheap way to drain obsolete work rather than a global exclusion guarantee.

### Step 4 — Inspect the failures being shared

The badge service times out for some requests. The original response builder treats the entire ranking as failed when one optional badge is unavailable. The product owner confirms that the public ranking can be shown without badges.

The redesign separates correctness-critical score computation from optional decoration. A missing badge should not force 30,000 viewers to retry a completed ranking. A missing score revision still requires an explicit decision about whether an older result can be shown.

## 4. Stabilize the public route

The event controller publishes an approved snapshot for revision 917 to a static delivery path. The page displays the score revision and publication time. The platform can withdraw the snapshot when a correction is pending. The private rank route retains its own access checks and resource budget.

The service then stops unnecessary new rebuilds, reduces retry volume and allows the database queue to drain. Where the application owns a queued task that has not yet started, it can discard that work after checking that an acceptable replacement exists. A database cancellation requires separate verification of the operation and its side effects.

### Define a stale response precisely

The platform permits an old public ranking for up to 15 seconds during ordinary refresh when no score correction has invalidated it. A competition administrator can revoke a disputed result immediately. An old snapshot that includes a removed participant cannot be reused simply because it is still within the age allowance.

| State | Viewer response | Background action |
|---|---|---|
| Current public result available | Return it | None |
| Approved previous result within the refresh allowance | Display the result with revision and age | Start or join a refresh |
| No result and capacity available | Wait up to the caller deadline | Join one build for the desired identity |
| No result and wait capacity exhausted | Show results temporarily unavailable | Avoid another build |
| Revision withdrawn | Withhold the disputed ranking | Fetch the authorized replacement under budget |

Serving an old answer during refresh can eliminate a large waiting population. The policy belongs to the product and integrity teams. A ranking for a live event and a balance used for a payment authorization have different consequences.

## 5. Collapse the work within one process

A singleflight coordinator maintains a map from computation identity to an in-progress result. The first caller creates the shared task. Equivalent callers obtain a reference to it. The coordinator removes the entry when the task finishes, whether it succeeds or fails.

```mermaid
sequenceDiagram
    participant A as Viewer A
    participant G as Local coordinator
    participant B as Viewer B
    participant D as Origin
    A->>G: Request revision 917
    G->>D: Start build
    B->>G: Request revision 917
    Note over G: Attach B to existing task
    D-->>G: Return public ranking
    G-->>A: Ranking 917
    G-->>B: Ranking 917
```

The coordinator protects the creation and lookup of the shared task. It does not hold a global mutex while calling the database. A slow ranking for one competition must leave unrelated competitions free to proceed.

### Separate caller lifetime from work lifetime

Viewer A has 50 milliseconds remaining on a mobile request. Viewer B has 500 milliseconds. A happens to arrive first and starts a build that normally takes 200 milliseconds.

If the build inherits A’s cancellation directly, B loses a result it could have received. If the build ignores every deadline, an unavailable dependency can hold the registry indefinitely. Give the work a service-owned timeout and each caller an independent wait budget.

When every caller leaves, decide whether finishing the build is worth the remaining cost. For a public leaderboard with thousands of expected future reads, completing it may be useful. For a rare computation with no cacheable result, cancellation may be preferable. Bound both choices.

### Share errors deliberately

A failed build can deliver one error to thousands of callers at the same instant. Immediate retries from all those callers recreate the stampede. The coordinator clears the failed task so recovery is possible, while a separate retry policy limits when the next build may start.

A short failure cooldown with randomized retry timing can protect the origin. A known permanent absence can sometimes be cached briefly. An authorization failure for one user or a temporary network fault must never be stored as a public statement that the competition does not exist.

### Bound the waiting room

One build can have thousands of waiting HTTP requests. Each can retain response buffers, authentication context and a socket. The team caps waiters per result, overall active keys and total work across the process. Excess callers receive an approved stale answer or a bounded failure.

A registry that accepts arbitrary unbounded keys can become a memory leak. Normalize identities and validate query parameters before creating a shared task. Track how long entries stay active and investigate tasks that outlive their independent work budget.

## 6. Coordinate across the fleet only when needed

With forty application processes and one popular key, local singleflight can reduce roughly 6,000 builds to at most one concurrent build per participating process while each task remains active. Forty database calls may already be within the safe budget.

If forty builds are still too expensive, the team can route refreshes through an owner for each key, prepare results at score publication time or introduce a shared lease. Each option adds a failure mode.

| Approach | Advantage | Failure to test |
|---|---|---|
| Local singleflight | Few moving parts and fast registry access | A simultaneous cold start across many processes |
| Key-based refresh routing | One preferred owner for a computation | Owner loss or a hot owner queue |
| Shared short lease | Limits cross-process duplication under normal conditions | Lease expiry, unavailable coordinator and late publication |
| Precompute on score publication | Viewers rarely pay rebuild latency | Publication backlog and superseded revisions |

The platform chooses precomputation for known finals, local coordination for ordinary misses and a shared source budget for all events. A lease is reserved for a smaller group of expensive computations whose duplicate cost justifies the complexity.

```mermaid
flowchart TD
    S[Score revision published] --> P[Precompute popular results]
    V[Viewer] --> R[Read approved result]
    R -->|Missing| L[Join local build]
    L --> C[Check cache again]
    C -->|Still absent| B[Bounded origin capacity]
    P --> B
    B --> G[Guard published revision]
    G --> K[(Shared result store)]
    K --> R
```

### A lease can expire while work continues

A worker acquires a short Redis lease with an owner token and an expiration. It begins computing revision 917, pauses and resumes after the lease has expired. Another worker has acquired the lease and published revision 918.

An unconditional delete by the original worker would remove the new owner’s lease. An unconditional write could also overwrite the newer result. A release operation must compare the token and delete atomically. Publication requires its own guard against stale owners and old data.

The lease token identifies the owner. A monotonically increasing fencing number can help a destination reject writes from older owners if the destination atomically enforces that order. A score revision expresses something else again. A worker with a newer lease can still have read an older score from a lagging replica. Validate the business revision independently.

A short lease is suitable here for reducing duplicate, repeatable calculations under defined failure assumptions. The platform does not use it as its sole control over irreversible financial operations.

## 7. Hands-on lab A — Cancel the first waiter without losing the build

Save this program as `shared_ranking.py` and run it with Python 3.10 or later. The model uses a single asyncio event loop. Registry lookup and insertion occur without an intervening await, so other tasks on that event loop cannot interleave those operations. A multithreaded implementation needs explicit synchronization.

The test holds the builder at a gate until all callers have joined. It cancels the earliest caller, releases the work and checks that the others receive the same immutable result.

```python
import asyncio

class Flights:
    def __init__(self):
        self.active = {}
        self.joined = 0

    async def run(self, key, build):
        task = self.active.get(key)
        if task is None:
            task = asyncio.create_task(self._work(key, build))
            self.active[key] = task
        self.joined += 1
        return await asyncio.shield(task)

    async def _work(self, key, build):
        try:
            return await asyncio.wait_for(build(), timeout=5)
        finally:
            if self.active.get(key) is asyncio.current_task():
                del self.active[key]

async def main():
    flights = Flights()
    gate = asyncio.Event()
    started = asyncio.Event()
    work = []

    async def build():
        work.append("ranking")
        started.set()
        await gate.wait()
        return (917, "winner-A")

    first = asyncio.create_task(flights.run("public-917", build))
    await started.wait()
    others = [asyncio.create_task(flights.run("public-917", build))
              for _ in range(999)]
    while flights.joined < 1000:
        await asyncio.sleep(0)

    first.cancel()
    try:
        await first
    except asyncio.CancelledError:
        pass
    assert len(flights.active) == 1
    gate.set()
    answers = await asyncio.gather(*others)
    assert answers == [(917, "winner-A")] * 999
    assert len(work) == 1 and not flights.active

    async def failed():
        raise ValueError("score unavailable")

    try:
        await flights.run("public-918", failed)
    except ValueError:
        pass
    assert not flights.active
    assert await flights.run("public-917", build) == (917, "winner-A")
    assert len(work) == 2
    print("PASS: 999 surviving callers, one first-wave build")

asyncio.run(main())
```

### Why the last call starts another build

The registry shares work only while it is running. It stores no finished results. A real implementation publishes the approved document to the cache before completing the shared task. A later caller first checks that cache.

The shield keeps one caller’s cancellation from propagating to the shared task. The five-second limit belongs to the work itself. Production code should also supervise abandoned task errors, track individual waiter counts and define behavior when all callers leave. This small example keeps a live audience for the successful build.

### Try three variations

1. Remove `asyncio.shield` and repeat the cancellation. Inspect how the first caller’s cancellation reaches the task used by the rest of the group.
2. Start a second key with its own gate. Let that second key complete while the first one remains blocked. Verify that no global operation serializes unrelated rankings.
3. Set a build deadline shorter than the simulated dependency delay. Confirm that the registry clears the failed task and that retries respect a separate cooldown.

## 8. Hands-on lab B — Resume an expired owner

The next experiment models atomic state transitions one at a time. Worker A receives lease number 1. Its lease expires before it publishes. Worker B receives number 2 and publishes a newer ranking.

```python
state = {"owner": None, "until": 0, "epoch": 0,
         "revision": 916, "value": "old"}

def claim(owner, now, lifetime):
    if state["owner"] is not None and now < state["until"]:
        return None
    state.update(owner=owner, until=now + lifetime, epoch=state["epoch"] + 1)
    return owner, state["epoch"]

def current(token, now):
    return (token == (state["owner"], state["epoch"])
            and now < state["until"])

def publish(token, now, revision, value):
    if not current(token, now) or revision < state["revision"]:
        return False
    if revision == state["revision"] and value != state["value"]:
        return False
    state.update(revision=revision, value=value)
    return True

def release(token, now):
    if not current(token, now):
        return False
    state.update(owner=None, until=now)
    return True

a = claim("A", 0, 5)
assert claim("B", 4, 5) is None
b = claim("B", 5, 5)
assert publish(b, 6, 918, "corrected")
assert not publish(a, 7, 917, "outdated")
assert not release(a, 7)
assert not publish(b, 8, 917, "replica-behind")
assert release(b, 9)
assert state["value"] == "corrected"
print("PASS", state)
```

The functions operate on one dictionary in one thread. They model a destination that can check the current owner and data revision in the same atomic transition. Translating them into separate network reads and writes would introduce a race. Another owner could take the lease between the check and the write.

For a separate destination, test whether it can durably remember an accepted fencing number. If it cannot, assume stale writers are possible and choose a publication design that remains correct when duplicate computation occurs.

## 9. Five interview questions and model answers

### 1. The cache hit rate exceeds 99%. Why does the origin still fail once a minute?

I would inspect short intervals around expiry for the hottest key. Thousands of callers can arrive before the first rebuild finishes. The average hides a narrow burst of duplicate work. I would compare distinct missing keys, builds started and time to first publication.

### 2. Does adding random expiration jitter solve a stampede on one key?

Jitter spreads deadlines across different keys. All callers for a single key still observe one expiration. I would coordinate its rebuild, prepare a replacement early or serve an approved previous value while refreshing.

### 3. How many builds remain after adding local singleflight to forty processes?

Each active process can have one concurrent build for the same identity. The fleet could still start forty. Further waves are possible after a failure or when a result is not cached. I would measure whether that load fits the origin budget before adding shared coordination.

### 4. What if the first caller disconnects?

The caller should stop waiting on its own deadline. Shared work should have an independent, bounded lifetime so other callers can receive it. If everybody leaves, the service can decide whether the result is worth completing for future requests.

### 5. Why verify a score revision if the worker already owns the lease?

Ownership says who may publish at a given time. It cannot establish the freshness of the worker’s input. A worker can read a delayed replica or resume after expiration. I would validate ownership and the business revision at the destination.

## 10. Closing the incident

During the replay, a thousand viewers join one local build. The score database sees a bounded number of requests, and a canceled viewer cannot take down the rest of the audience.

The next capacity test keeps the ranking permanently warm. There are no rebuilds at all. One cache node still runs out of bandwidth. Every viewer wants the same successful hit.

**Next chapter — One Popular Product Overloaded a Redis Node.**

## Technical references

- [Go — Singleflight duplicate call suppression](https://pkg.go.dev/golang.org/x/sync/singleflight)
- [Redis — Distributed leases, ownership and safety considerations](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
- [Redis — Atomic SET options](https://redis.io/docs/latest/commands/set/)
- [RFC 5861 — Serving stale responses under explicit HTTP cache policy](https://www.rfc-editor.org/rfc/rfc5861)
- [Python — Shielding asyncio tasks from cancellation](https://docs.python.org/3/library/asyncio-task.html#shielding-from-cancellation)
