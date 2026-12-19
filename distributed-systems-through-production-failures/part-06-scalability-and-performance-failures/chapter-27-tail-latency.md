# Chapter 27 — API Latency Increased from 100 ms to 10 Seconds

*Distributed Systems Through Production Failures · Part 6 — Scalability and Performance Failures*  
**Bhawani Shanker**

At 09:14 a treasury analyst clicks **Review transfers**. Her colleague clicks the same button a second later, checks three payments and closes the page. The first analyst is still looking at a spinner.

At 09:16 the API team shares its dashboard. Median response time is 100 milliseconds. The storage team reports that 99% of its requests finish in under 80 milliseconds. Both teams have the right charts for their own services.

The browser team has one more number. One page in every fifty takes approximately ten seconds.

“Which payments did she open?”

“None. She only asked for the list.”

In this fictional incident, a list of twenty payments carries twenty opportunities to miss a deadline. The timings and traces are illustrative. The labs use a deterministic workload so you can reproduce the tail of the distribution without running a load generator.

## 1. One page, twenty lookups

The portal lets corporate customers release a batch of transfers after a second reviewer checks the beneficiary details. The list service reads the twenty most recent transfers from a regional database. A new release adds a display name and logo to each row. The enrichment service resolves the display information by looking up a merchant profile.

The transfer record already contains the verified legal beneficiary name and account suffix used for approval. The new merchant label is a convenience. Product design made it optional. The implementation waits for every label before it sends the list.

```mermaid
flowchart TD
    B[Reviewer] --> G[Gateway]
    G --> L[Transfer list]
    L --> D[(Regional ledger)]
    L --> F[Launch twenty lookups]
    F --> P[Profile service]
    P --> C[(Profile cache)]
    P --> S[(Profile store)]
    P --> J[Wait for all responses]
    J --> R[Render list]
```

The team launches lookups concurrently. A typical request spends 25 ms in gateway checks and the ledger read, waits 60 ms for its slowest profile, then spends 15 ms assembling and transmitting the result. Total elapsed time is 100 ms.

The profile client permits a single attempt to run for 9,960 ms. That value came from an administrative export service. Export jobs can tolerate a ten-second wait for a record. A human deciding whether to release payroll has a different expectation.

### Which clock matters?

| Measurement | Starts | Ends |
|---|---|---|
| Browser interaction | Reviewer clicks the button | Usable results appear or the browser gives up |
| Gateway request | Gateway accepts the request | Response finishes or the client disconnects |
| Profile client span | List worker submits a lookup | Result, error or cancellation reaches the worker |
| Profile server span | Service accepts a lookup | Service finishes the lookup |

A request can spend time waiting for a connection before the profile server sees it. A browser can abandon a request before the gateway records it as complete. In this chapter the 100 ms and ten-second measurements refer to the same gateway route. The team also counts abandoned browser interactions separately.

## 2. The day the tail moved

A new merchant import finishes at 09:00. One destination in the profile client’s routing table still points to a retired network address. A small fraction of cache misses select that address. The network drops the connection attempts silently. The client eventually returns a timeout, and the list service falls back to rendering the legal name alone.

### Incident timeline

| Time (UTC) | Evidence | Decision |
|---|---|---|
| 08:45 | List route p50 and p99 are both near 100 ms | Record the pre-import baseline |
| 09:00 | New profile keys begin missing the cache | Check the miss path by destination |
| 09:14 | Reviewers report intermittent ten-second pauses | Capture affected interaction IDs and page sizes |
| 09:18 | Gateway p99 reaches ten seconds while median stays flat | Split the histogram by route and result |
| 09:21 | Slow traces contain one long profile client span | Compare client and server observations |
| 09:25 | Operators identify the retired destination | Remove it and refresh the affected clients |
| 09:27 | Optional lookups are bypassed on the list route | Verify approval still shows verified identity |
| 09:35 | A full traffic window passes the latency objective | Restore enrichment to a small test cohort |

On this morning the affected route serves 100,000 pages in a measurement window. Exactly 2,000 take ten seconds and the other 98,000 take 100 ms in the simplified incident dataset. The mean is 298 ms. The median and p95 are 100 ms. The p99 is ten seconds.

The timeout path still returns HTTP 200. An error-rate alert remains quiet. Some reviewers open a second tab before the original page loads. Those tabs generate more profile traffic just as the client is accumulating outstanding attempts.

### What does a two-percent tail cost?

For those 2,000 slow pages the additional wait is 9.9 seconds each. Across the window, that is 19,800 seconds, or five and a half hours of aggregate waiting. It does not mean the business stopped for five and a half hours. Many people waited at the same time.

Operations checks how many approval batches missed the bank cutoff and how many reviewers abandoned the flow. The first measure identifies a financial consequence. The second reveals users who never reached a successful server-side completion. Both matter when deciding whether to disable enrichment entirely.

## 3. Why a fast dependency can produce a slow page

Suppose each profile call independently has probability \(p\) of taking the slow path. A page completes quickly only if all \(n\) lookups are quick. Its chance of encountering at least one slow lookup is

\[
P(\text{slow page}) = 1 - (1-p)^n.
\]

For a per-call probability of 0.001, one lookup is slow about once in a thousand calls. Twenty independent lookups produce a slow page about 1.98% of the time. A component whose p99 looks excellent can dominate the parent’s p99.

| Independent lookups | Probability of at least one slow result |
|---:|---:|
| 1 | 0.10% |
| 5 | 0.50% |
| 20 | 1.98% |
| 50 | 4.88% |
| 100 | 9.52% |

The formula estimates exposure. It does not establish independence. In the observed window there are two million profile attempts, 2,000 slow calls and exactly one slow call on each affected page. Those counts yield the measured 2%. The team has enough evidence to investigate why the slow calls occur; a good fit to the formula alone would be insufficient.

### What if the failures arrive together?

Put the same 2,000 slow calls on 100 pages with twenty slow calls each. Only 0.1% of pages are now slow. An aggregate page p99 can look healthy even though every page from one small customer group fails. Shared DNS caches, affinity, regional routing and merchant batches can all change which calls are slow together.

Look at the number of slow children per parent, the distribution of affected destinations and the fraction of requests that cross the deadline within each important cohort. Avoid embedding merchant IDs in metric labels. Use controlled trace exploration for a specific merchant.

```mermaid
flowchart TD
    A[Two thousand slow calls] --> B[One slow call per affected page]
    A --> C[Twenty slow calls per affected page]
    B --> D[Two thousand delayed pages]
    C --> E[One hundred delayed pages]
    D --> F[Same call histogram]
    E --> F
```

### What if the client limits concurrency?

The formula for at least one slow call still describes the chance of encountering a slow child when all attempts run independently. Elapsed time changes. With five worker slots, twenty equally fast calls run in four waves. A slow attempt can occupy a slot while the remaining workers drain the queue. If it starts in the fourth wave, it adds its timeout after the earlier waves have already consumed part of the request budget.

This distinction matters when someone proposes reducing concurrency. A cap can protect the dependency, yet push even a healthy page above its objective. Model the queue as well as the calls.

## 4. Reconstruct one slow interaction

The engineer chooses one affected trace and a fast trace from the same application version, region, page size and customer workflow. Both return the same twenty transfer IDs. The following excerpt uses offsets from the beginning of the slow gateway request.

```text
trace 5fd1                 start_ms   end_ms   result
gateway                          0    10000   200
  identity and ledger             0       25   ok
  lookup group                   25     9985   complete
    profile 01                   25       79   ok
    profile 02                   25       85   ok
    profile 03                   25     9985   connect_timeout
    profile 04 through 20        25       84   all complete by 84
  assemble and return          9985    10000   legal names present
```

The parent waited 9,960 ms for lookup 03. Subtracting all twenty child durations from the parent would produce an impossible negative exclusive duration. The calls overlap. Follow the branch that determines when the parent can finish and inspect the gaps before and after it.

```mermaid
sequenceDiagram
    participant L as List worker
    participant H as Healthy destination
    participant X as Retired address
    participant U as Reviewer
    L->>H: Start profile group
    L->>X: Attempt profile 03
    H-->>L: Other labels available by 85 ms
    Note over L,X: Join waits for the outstanding attempt
    L--xX: Client deadline expires
    L-->>U: Render legal names at ten seconds
```

### Step 1 — Locate the missing server span

Lookup 03 has a client span and no matching server span. That observation has several explanations. The request may have failed before reaching a server. Propagation may be broken. A collector might have dropped data. A provider may have sampled out the server span.

Compare the client’s connection-phase timings with server access records and the telemetry pipeline’s dropped-span counts. On the slow request the client acquires a pool slot in under a millisecond, resolves the destination from an existing routing table and spends almost its entire deadline establishing a connection. It never records a successful handshake.

The network team checks the approved destination inventory. The selected address belonged to a profile instance removed during the import migration. Matching attempts from the same client group show the same pattern. Healthy calls finish before the deadline through current destinations.

### Step 2 — Separate an upstream delay from downstream saturation

A request that times out connecting to a retired address may occupy a connection slot. Other requests can then wait to acquire one. Check traces from the beginning of the incident and traces near peak load. In the first group the long interval sits inside connection establishment. Later traces include both acquisition delays and connection timeouts.

This resolves an apparent disagreement between two teams. Increasing pool capacity might relieve the secondary queue temporarily. It would also permit more long-lived connection attempts. Removing the stale address and stopping unnecessary attempts directly reduces occupancy.

### Step 3 — Check how the trace was selected

A random one-percent head sample of 2,000 slow pages would retain about twenty on average. A small incident with ten slow pages could leave no useful trace. Outcome-based tail sampling can preferentially retain slow or failed traces if the collector sees the relevant spans and holds them long enough to make a decision.

Keep a representative baseline alongside diagnostic samples. A store deliberately enriched with slow traces is a poor denominator for incident prevalence. Count user interactions from unsampled metrics or another complete event stream. Protect identifiers and avoid recording payment payloads in spans.

## 5. Measure the user promise directly

For this route, the team agrees that 99.5% of eligible requests should return a usable, correct list within 400 ms. A page containing only an error banner fails even if it returns in 20 ms. A page missing an optional logo passes if all authoritative beneficiary information is visible.

A separate counter records one outcome for every accepted attempt. The gateway also records a classic Prometheus duration histogram with a bucket boundary at 0.4 seconds. In this example `usable` is a bounded label on the histogram. Every outcome, including errors and cancellations, must be observed in the denominator.

```promql
sum(rate(review_seconds_bucket{route="list",usable="yes",le="0.4"}[5m]))
/
sum(rate(review_seconds_count{route="list"}[5m]))
```

For the incident dataset 98,000 of 100,000 requests pass. The target permits 500 misses in that window if evaluated as an isolated test. Actual misses are four times that amount. A contractual monthly error budget would require the full monthly denominator and agreed exclusions.

### What does p99 tell us that this ratio misses?

The threshold ratio says how often the promise failed. It treats a 401 ms response and a ten-second stall equally. A distribution shows how severe those misses were. Keep both measurements.

```promql
histogram_quantile(
  0.99,
  sum by (le) (rate(review_seconds_bucket{route="list"}[5m]))
)
```

Use compatible bucket definitions across instances. Quantiles from grouped observations are estimates. If the tail sits in a very broad bucket, interpolation can hide a narrow spike at the timeout. Add boundaries around the intended deadline and observed failure modes. Check raw examples before claiming a precise delay.

Averaging individual instance p99 values gives each instance one vote regardless of how many requests it served. Instead aggregate suitable histogram counts and calculate the percentile for that combined population. Keep separate views for important regions and user journeys, since a global chart can conceal a regional incident.

## 6. Restore a usable page

### Remove the failing route

The profile owner removes the stale destination and verifies that old clients have refreshed their routing tables. Observe new connection attempts by destination. A successful configuration change in the control plane does not prove that a long-running client has used the new value.

The portal owner independently disables optional enrichment. A reviewer sees the verified name and account suffix in every row. The list remains eligible for approval only when all required ledger fields and authorization checks succeed. A failed authorization lookup never becomes an empty permission set interpreted as approval.

### Drain the work already launched

Stop retries for optional lookups, propagate cancellation to pending tasks and check outstanding connections. A parent that returns early while child calls run to their original deadline can show excellent page latency while silently increasing pressure on the service. Measure child completion after parent exit, queue age and active attempts.

At 400 pages per second, twenty calls per page generate 8,000 lookups per second. With 0.1% taking 9.96 seconds, those eight slow starts per second account for about 80 concurrent attempts in steady state. At a 150 ms cancellation boundary with effective cancellation they account for roughly 1.2. Neither number includes ordinary fast traffic.

### Reopen gradually

Choose a cohort that exercises fresh profiles and cold keys. A warm-cache smoke test can pass while the broken route survives. Check the share of usable responses, display completeness, downstream work, connection failures and actual approval outcomes. Expand only while both correctness and performance remain acceptable.

## 7. Put the optional work on a budget

The redesigned page has a 400 ms end-to-end objective. The server uses a shorter internal budget to leave time for transport. The ledger remains authoritative. An enrichment coordinator deduplicates repeated merchant IDs and submits a bounded batch when the remaining time permits.

```mermaid
flowchart TD
    R[Review request] --> L[Read authorized ledger rows]
    L --> V{Required data valid?}
    V -->|No| E[Stop approval and explain]
    V -->|Yes| B[Deduplicate profile IDs]
    B --> T{Time and capacity available?}
    T -->|Yes| P[Bounded profile batch]
    P --> M[Merge only completed labels]
    T -->|No| M
    M --> U[Render verified identities]
```

In an example budget, required work may consume 150 ms, optional work at most 150 ms, and rendering and transport the remaining 100 ms. The coordinator measures elapsed time on a monotonic clock. If the ledger takes 240 ms, the optional stage has at most 60 ms before the reserved final 100 ms. A separate full timeout for every child would overspend the budget.

| Technique | Expected gain | Failure to test |
|---|---|---|
| Deduplicate IDs | Repeated merchants cost one lookup each | Incorrectly combining tenant-specific labels |
| Batch lookups | Fewer connection attempts | One slow item delays an entire batch |
| Return partial enrichment | Bound the wait on optional data | A missing label accidentally changes approval logic |
| Cache display records | Fewer misses on repeated pages | A stale decorative name obscures the legal identity |
| Hedge an eligible read | A second replica may avoid a slow first attempt | Extra traffic worsens a saturated shared dependency |

A hedge launches an additional request after a delay while the original may still be running. Consider it only for a safe operation with independent destinations, available capacity, a strict extra-request budget and cancellation of losing work. In this incident a hedge routed by the same stale client could simply double the problem. The team fixes destination management and limits optional waits first.

## 8. Hands-on lab A — Move the same slow calls between pages

Run this block with Python 3. It builds a thousand pages, each containing twenty parallel lookups. Each scenario uses exactly twenty slow calls. The nearest-rank percentile selects the observation at rank \(\lceil pN\rceil\) after sorting. There are no network calls or real sleeps.

Predict which distribution crosses the page p99 boundary before running the experiment.

```python
from math import ceil
from statistics import mean

def percentile(values, q):
    return sorted(values)[ceil(q * len(values)) - 1]

def simulate(clustered, budget):
    pages, children = [], []
    missing = 0
    for page in range(1000):
        times = []
        for item in range(20):
            slow = (page == 0) if clustered else (page < 20 and item == 0)
            times.append(9960 if slow else 60)
        children.extend(times)
        missing += sum(t > budget for t in times)
        pages.append(40 + min(max(times), budget))
    print("clustered", clustered, "budget", budget,
          "call p99", percentile(children, .99),
          "page p99", percentile(pages, .99),
          "mean", mean(pages), "missing labels", missing)
    return children, pages, missing

spread, a, _ = simulate(False, 9960)
grouped, b, _ = simulate(True, 9960)
_, c, missing = simulate(False, 150)
assert sorted(spread) == sorted(grouped)
assert percentile(spread, .99) == 60
assert percentile(a, .99) == 10000
assert percentile(b, .99) == 100
assert mean(a) == 298
assert max(c) == 190 and missing == 20
assert all(t <= 400 for t in c)
print("PASS")
```

### Interpret the result

The grouped case leaves one page stalled for ten seconds. The p99 still reports 100 ms. The spread case has twenty delayed pages and a p99 of ten seconds. Both have precisely the same child-duration distribution. Retaining the parent-child relationship gives you information that a histogram of individual calls cannot preserve.

The third run returns twenty pages without one optional label each. The simulation caps the time a parent waits. It does not model physical cancellation at the transport layer. Verify that separately before using the improved page time as evidence of recovered backend capacity.

## 9. Hands-on lab B — Test the load generator

A closed test with one virtual user sends the next request when the previous request finishes. During a long stall the generator stops sending. An open test schedules arrivals independently of previous completions. The difference can make two tests of the same interruption appear unrelated.

In this model a service pauses from 1,000 ms until 3,000 ms. Outside the pause it has unlimited capacity and a 100 ms processing time. Requests arriving during the pause start processing when it ends.

```python
def finish(start):
    return (3000 if 1000 <= start < 3000 else start) + 100

closed = []
now = 0
while now < 5000:
    end = finish(now)
    closed.append(end - now)
    now = end

opened = [finish(t) - t for t in range(0, 5000, 100)]
for name, data in (("closed", closed), ("open", opened)):
    print(name, "arrivals", len(data), "over 400 ms",
          sum(value > 400 for value in data))
assert len(closed) == 30 and len(opened) == 50
assert sum(t > 400 for t in closed) == 1
assert sum(t > 400 for t in opened) == 17
print("PASS")
```

The closed user experiences one slow request and cannot send the next nineteen scheduled arrivals. The open workload observes every arrival, including the one at 2,700 ms that finishes in exactly 400 ms and therefore passes. Real systems have finite capacity, so backlog can extend beyond the original pause.

### Try three variations

1. In lab A change the budget to 40 ms. Count how many labels disappear from a healthy page. A low latency number can coexist with a useless feature.
2. Replace the maximum in lab A with a sum of the maxima of four consecutive groups of five, with the full budget. Explain why a healthy page now needs 280 ms. Update the assertions before running.
3. In lab B limit processing after the pause to one request per 100 ms. Track the next available start time. At ten arrivals per second there is no spare capacity to drain accumulated work.

## 10. Five interview questions and model answers

### 1. A dependency has a 60 ms p99. Can it cause a ten-second page p99?

Yes. A page waiting for many parallel calls is sensitive to their maximum. I would measure how often a slow child appears on a page, whether those calls cluster and whether the parent needs every result. A child percentile alone cannot establish the page distribution.

### 2. Why does a slow trace show only 10 ms of server activity?

The client can spend time in a queue, resolving an address, opening a connection or retrying before a server sees the call. I would split client timing by phase and verify propagation and sampling. An absent span is a clue that needs corroboration.

### 3. How do you prove the system meets a 400 ms promise?

I would define what counts as usable, record all eligible attempts and count the fraction that meet both criteria. I would compare the gateway result with browser outcomes, including abandonment. A threshold bucket gives a direct measure while percentiles describe the severity of misses.

### 4. Would you send every slow request to a second replica?

I would first establish whether the operation is safe to duplicate and whether failures are independent. A second attempt to a shared bottleneck consumes more capacity. For optional profile data I would prefer a bounded wait and a correct fallback.

### 5. The latency graph recovered immediately after the change. What else would you check?

I would inspect unfinished child requests, cancellation behavior, profile completeness and approval correctness. I would also replay cold-key traffic against the affected route. A parent can return quickly while its children continue consuming resources for several seconds.

## 11. Closing the incident

The reviewer now sees the same verified beneficiary details regardless of how quickly a logo arrives. The team adds a release test that sends one lookup to a deliberately slow test double and verifies the page, the downstream cancellation and the actual approval decision.

At the next review, the graph that settles the incident is a count of usable pages by the number of delayed children. It connects a technical delay to the interaction the analyst described on the first call.

**Next chapter — A Memory Leak Crashed Production Services.** The slow lookups are gone. Why does every completed request still leave a little more memory behind?

## Technical references

- [Google Research — The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
- [OpenTelemetry — Traces](https://opentelemetry.io/docs/concepts/signals/traces/)
- [OpenTelemetry — Sampling](https://opentelemetry.io/docs/concepts/sampling/)
- [Prometheus — Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [Grafana k6 — Open and closed models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)
