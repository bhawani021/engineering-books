# Chapter 22 — Millions of Cache Entries Expired Simultaneously

*Distributed Systems Through Production Failures · Part 5 — Caching Failures*  
**Bhawani Shanker**

At 08:59:59, a travel marketplace serves thousands of route searches from Redis. At 09:00:00, every region starts asking the timetable database for the same edition of the morning schedule.

The database team checks the calendar. No timetable change is scheduled for nine o’clock. The Redis team reports normal connectivity. The application team finds that twenty of the first twenty sampled requests looked up different keys.

The explanation appears in a successful import log from the hour before.

```text
08:00:00 edition=weekday-42 published=2400000
08:00:00 expiry_boundary=09:00:00 result=success
```

The importer gave 2.4 million documents a common expiry. Nobody had scheduled a database load test for nine o’clock. The cache configuration did it for them.

This fictional case examines a cache avalanche, a burst of misses across a large population of keys. The incident uses illustrative timings and capacity measurements. The labs let you separate expiration times from the actual requests that follow them.

## 1. Why the importer chose a common deadline

A route search combines a timetable, current fares and seat availability. The timetable changes infrequently and can be prepared in advance. Fares and inventory come from separate systems and are revalidated during booking.

The timetable importer produces documents for combinations of carrier, origin, destination, departure date, language and passenger category. Each document includes a schedule edition and a source validation time. Search servers read those documents from Redis. An absent key leads to a query against the timetable database and a cache refill.

```mermaid
flowchart TD
    A[Approved timetable edition] --> B[Bulk importer]
    B --> R[(Redis route documents)]
    U[Route search] --> S[Search service]
    S --> R
    S -->|Missing document| D[(Timetable database)]
    D --> S
    S --> F[Current fare service]
    S --> I[Seat inventory]
```

The product contract permits timetable information for at most one hour after validation, subject to urgent cancellations. The import team validates a complete edition at 08:00. Each generated document receives the same deadline even if writing the documents to Redis takes several minutes.

This design has a genuine strength. A document written at 08:12 cannot silently become valid until 09:12. The importer preserves the original source age. The mistake was to make the last permissible moment of use the first moment at which every document needed replacement.

### Why staging looked healthy

The staging importer loaded 40,000 documents. Engineers sampled a few searches before expiry and one search afterward. The source returned the correct timetable. The test used the same search repeatedly, so it examined one refill followed by hits.

Production had 2.4 million keys, a much wider search distribution and a retailer partner that issued large groups of searches at the top of each hour. The importer and the partner shared a clock. Their schedules amplified each other.

## 2. The incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 08:00 | A new edition passes validation | Publish documents with a common 09:00 deadline |
| 08:54 | Import completes and samples pass | No scheduled refresh is running |
| 08:59 | Route lookup hit rate exceeds 99% | Keep normal traffic admission |
| 09:00 | Misses rise across many carriers and dates | Compare key diversity and client errors |
| 09:00:08 | Database read queue exceeds its normal bound | Pause partner bulk queries and cap origin traffic |
| 09:01 | Frontend begins showing incomplete searches | Label affected routes as temporarily unavailable |
| 09:04 | Import metadata reveals the common expiry | Start controlled revalidation of active routes |
| 09:18 | Popular searches recover | Reintroduce partner traffic by quota |
| 10:00 | The team observes the next boundary | Check that emergency refills have not synchronized again |

The early mitigation protects booking and current inventory. A route search that times out must not be interpreted as proof that a train or flight has no seats. The frontend distinguishes an unavailable timetable from a genuine empty schedule.

### The first capacity estimate

At 09:00, partners and shoppers request 180,000 distinct expired documents within 30 seconds. Even with perfect coalescing for repeated requests, that population would require 6,000 source reads per second if each document needs one query.

The database can safely allocate 3,000 reads per second to refresh work after preserving interactive capacity. During those 30 seconds it can rebuild 90,000 documents. The other 90,000 need a delay, a valid alternative or an explicit temporary failure.

A lock around each missing key cannot close this gap. The requests are distinct. The service needs control over the distribution of work across time.

## 3. Three clocks in one cache

The incident lead asks the team to write down three times for a single route.

| Time | Meaning |
|---|---|
| 08:00:00 | Source validation established the current edition |
| 08:43:12 | The importer wrote this particular Redis key |
| 09:00:04 | The first customer requested it after the common deadline |

The assigned expiry fell at 09:00:00. The first demand for the expired value came four seconds later. An internal memory cleanup or an expiry notification may occur at another instant.

Redis can discover that a key has expired while handling an access. It also performs background expiration work. These mechanisms explain why the number of keys removed per second will not always reproduce the original deadline distribution. A key that has passed its expiry is unavailable to a normal read even if physical cleanup has yet to process it.

```mermaid
sequenceDiagram
    participant I as Importer
    participant R as Redis
    participant C as Customer
    participant D as Database
    I->>R: Store route with common deadline
    Note over R: Deadline passes
    C->>R: First lookup after expiry
    R-->>C: Missing
    C->>D: Rebuild route
    D-->>C: Current timetable
    C->>R: Store validated replacement
```

A key requested exactly once next week contributes nothing to the nine o’clock database spike. A key that thousands of customers access immediately after expiration may generate redundant refresh attempts. Expired population, distinct requested keys and total attempts are three separate measurements.

### Why an expiry notification is a poor scheduler

The team considers subscribing to expiry events and refreshing documents as Redis removes them. That would put refreshes at or beyond the last moment when the old values could be served. Notifications can arrive later than the nominal expiration, and disconnected Pub/Sub subscribers can miss events entirely.

An explicit refresh schedule gives the team control over admission, retries and completion evidence. It also lets them prioritize actively searched routes over rare routes. The schedule can be rebuilt from durable edition metadata if a worker loses state.

## 4. Investigate the distribution

### Step 1 — Separate loss of access from loss of values

Compare successful cache responses, misses, client errors and command latency. In Chapter 21 most failed requests never reached Redis. Here nearly every lookup receives a timely response. That response indicates an absent document.

Check recent Redis restarts, namespace changes, evictions, invalidation events and importer revisions. A rollout that silently changes the cache key format can also produce a sudden rise in misses across a wide population.

| Hypothesis | Evidence to seek | Observation in this incident |
|---|---|---|
| Network failure | Transport errors and missing server traffic | Connections remain healthy |
| Memory eviction | Rising eviction counters and pressure near the limit | Stable eviction counters |
| Key format change | Different key versions across client deployments | Same version before and after 09:00 |
| One very hot route | Dominant missing key in sampled traffic | Broad distribution across carriers |
| Synchronized expiry | Many unrelated documents with one deadline | Import manifest confirms a shared boundary |

### Step 2 — Recover the assigned deadlines

The importer retains a sample of validation and expiry times with the edition identifier. A histogram of those times shows a single large bucket. The operator compares the manifest with a pre-expiry sample taken from Redis.

For an existing safe diagnostic key, `PTTL` returns the remaining lifetime in milliseconds. A result of negative one indicates an existing key without an expiry. Negative two indicates a missing key. A sample taken after the event cannot recover the original deadline of a vanished key.

The team samples representative keys before future boundaries. It does not enumerate the entire keyspace on a busy server to manufacture evidence. Sampling by importer batch, carrier and popularity exposes structure that a purely random sample could miss.

### Step 3 — Find the refill multiplier

During a sample interval, 45,000 database attempts correspond to 30,000 distinct missing documents. The ratio is 1.5 attempts per distinct document. The surplus can include concurrent duplicate requests, retries after slow queries and failed writes back to Redis.

A per-key coordinator can reduce the surplus. Even if the team removes every duplicate, it still has 30,000 distinct reads to schedule. Capture both ratios before choosing between a concurrency fix and a timing fix.

### Step 4 — Look one expiry interval ahead

Suppose the emergency importer validates a large batch at 09:04 and assigns every replacement an identical one-hour lifetime. The original incident is now scheduled to repeat at 10:04. A recovery dashboard that ends at 09:18 misses the most useful validation point.

Record a histogram of newly written deadlines during the incident. If a single bucket dominates again, pause the refill job and correct the schedule before declaring recovery.

## 5. Spread the work without extending data validity

A common recommendation is to add a random number of seconds to each time to live. That is safe only if the resulting ages stay within the business contract.

A document validated at 08:00 with a hard deadline of 09:00 cannot be made valid until 09:15 by selecting a convenient random value. The team instead schedules work earlier and preserves the final deadline.

```mermaid
flowchart TD
    V[Source validated at 08:00] --> J[Compute refresh slot per document]
    J --> S[Schedule refresh before hard deadline]
    S --> Q{Refresh succeeds?}
    Q -->|Yes| N[Record new validation and next deadline]
    Q -->|No| R{Old document still valid?}
    R -->|Yes| B[Retry within remaining budget]
    B --> S
    R -->|No| H[Withhold expired data]
```

### Start with the useful population

The access logs show that 1.2 million documents account for nearly all recurring search traffic. The other 1.2 million include rare combinations of dates and carriers. Refreshing every document at the same frequency would spend half of the reserved budget on routes unlikely to be used.

The team selects 1.2 million documents for proactive revalidation. A ten-minute window has 600 one-second slots. Uniform placement would average 2,000 documents per second. That leaves 1,000 of the 3,000 reserved reads per second for variability, retries and demand from less common keys.

Uniform placement does not guarantee a ceiling. Requests can be correlated, source calls can take longer and different route documents can have different costs. The worker still needs an explicit rate and concurrency bound.

### Choose a window that is actually available

The original importer finishes writing documents at 08:54. A refresh design beginning at 08:45 would collide with publication and allow older writes to overwrite newer values. A schedule on a whiteboard cannot create nine missing minutes.

The redesign separates publishing from validation. The importer makes active documents available first, by 08:30, and stores a durable manifest. Workers revalidate those documents between 08:45:00 and 08:54:59. The five minutes before 09:00 remain available for retries. Older importer writes must respect the version already published.

Cold documents retain their original hard deadline. A late request can trigger an admitted on-demand load. If the available refresh budget shrinks, deprioritize cold routes before extending freshness.

### Deterministic jitter

A stable hash of the document identity and edition maps each item to a slot in the window. Two schedulers can independently calculate the same planned time. Including the edition allows the next cycle to distribute collisions differently.

This is a scheduling technique. It does not assign exclusive ownership of the refresh. If two workers both execute every slot, the source still receives twice the intended traffic. Use a partitioned work queue or a shared claim mechanism and make publication safe to repeat.

For documents that do not need proactive work, an earlier randomized physical expiry may suffice. Pick the expiry from an interval that ends at the original hard deadline. A shorter effective lifetime increases steady-state misses. Estimate that cost before applying the policy across millions of keys.

## 6. Recover the current edition

### Stop recreating the burst

Pause background crawlers and partner requests that can be deferred. Limit total database admission and protect active booking work. Group repeated requests for the same document. Route missing rare searches to a bounded queue or a clear retry response.

Preserve any validated documents that remain safe to serve. Do not extend their business validity based solely on the state of the database. A service cancellation must override a cached route even when the route would otherwise be fresh.

### Prioritize by blocked demand

Rank candidates by waiting requests, route importance, observed source cost and the time remaining before departure. Serve a representative set of carriers rather than allowing a single high-volume partner to monopolize recovery. Allocate capacity for less frequent routes with an age-based fairness rule.

The source team validates whether a single query can fetch a batch of adjacent route documents. With a bounded result size, batching can reduce per-query overhead. It can also produce large responses and long transactions. Compare rows, bytes and service time per useful document before changing the admission unit from documents to queries.

### Publish only the newest approved state

A refill reads edition 42. During the read, the carrier publishes edition 43 and withdraws a departure. If the slow edition 42 write wins afterward, the service has traded an availability failure for an accuracy failure.

Use an atomic version-aware publication rule or immutable versioned documents with a controlled current-edition pointer. Check withdrawal state independently where required. Chapter 23 follows this race through a pricing workflow.

```mermaid
flowchart TD
    A[Edition manifest] --> H[Hot route selection]
    H --> W[Scheduled work by time slot]
    C[Cold route demand] --> B[Shared origin budget]
    W --> B
    B --> D[(Timetable database)]
    D --> V[Check edition and validity]
    V --> R[(Redis documents)]
    R --> P[Route search]
    M[Deadline and refill histograms] --> W
```

### Confirm recovery beyond the next boundary

The release gate covers a full refresh interval. The team measures unserved searches, valid stale responses, distinct origin reads, database latency and the largest scheduled slot. It also compares a sample of recovered itineraries with current cancellations.

A flat database chart can be misleading if the application is quietly refusing too many searches. Plot useful search completions beside protected origin traffic.

## 7. Hands-on lab A — Give a population of keys different schedules

Run the following as `expiry_windows.py` with Python 3. It assigns 120,000 synthetic documents to a 60-second window. This scaled experiment keeps the same average of 2,000 refreshes per second as 1.2 million documents over ten minutes.

The clock uses seconds since validation. The scaled refresh window starts at second 2,700 and ends before 2,760. Every old document has a hard deadline of 3,600. The hash is used only to distribute work.

```python
from collections import Counter
from hashlib import blake2b

COUNT = 120000
START = 2700
WIDTH = 60
DEADLINE = 3600

def slot(key, edition):
    raw = f"{edition}/{key}".encode()
    value = int.from_bytes(blake2b(raw, digest_size=8).digest(), "big")
    return START + value % WIDTH

fixed = Counter({DEADLINE: COUNT})
spread = Counter(slot(i, 42) for i in range(COUNT))

def drain(buckets, capacity, stop):
    waiting = completed = peak = 0
    for second in range(START, stop):
        waiting += buckets[second]
        done = min(waiting, capacity)
        waiting -= done
        completed += done
        peak = max(peak, waiting)
    return completed, waiting, peak

print("fixed peak", max(fixed.values()))
print("spread slots", len(spread), "peak", max(spread.values()))
print("before deadline", drain(spread, 3000, DEADLINE))
assert sum(spread.values()) == COUNT
assert min(spread) >= START and max(spread) < DEADLINE
assert max(spread.values()) < 3000
assert drain(spread, 3000, DEADLINE) == (COUNT, 0, 0)
assert drain(fixed, 3000, DEADLINE)[0] == 0
assert drain(fixed, 3000, DEADLINE + 1)[1] == 117000
assert slot(12, 42) == slot(12, 42)
print("PASS")
```

### What the model establishes

The fixed policy schedules no work before the deadline. When all 120,000 requests arrive together, a worker that can process 3,000 in a second leaves 117,000 pending. A distributed schedule can finish before the deadline with the same worker budget.

The assertion about the largest slot applies to this deterministic sample. It is not a statistical guarantee for future populations. The model also assumes a refresh succeeds immediately and produces a newly validated value. It cannot justify extending an old value when the source fails.

### Try three variations

1. Halve the window and keep the same number of documents. Replace the peak assertion with a measurement. Compare peak backlog with the time available to drain it.
2. Make the worker unavailable during the first 20 seconds. Retain the pending work and calculate the additional time needed to catch up.
3. Put all documents from the same carrier into one slot by using only the carrier ID as the key. Observe how a seemingly random hash preserves correlation when its inputs lack diversity.

## 8. Hands-on lab B — Distinguish expiry from demand

The next experiment gives 10,000 documents one deadline. Only 200 keys receive a request in the first minute. A partner then requests a separate group of 5,000 keys together. A third group receives no traffic.

```python
from collections import Counter

expiry = {key: 3600 for key in range(10000)}
requests = [(3600 + i % 60, i) for i in range(200)]
requests += [(3660, key) for key in range(200, 5200)]
requests += [(3660, 201)] * 1000

def first_misses(deadlines, arrivals):
    loaded = set()
    work = Counter()
    for now, key in sorted(arrivals):
        if now >= deadlines[key] and key not in loaded:
            loaded.add(key)
            work[now] += 1
    return work

work = first_misses(expiry, requests)
print("assigned expirations", len(expiry))
print("distinct reloads", sum(work.values()), "peak", max(work.values()))
assert sum(work.values()) == 5200
assert sum(work[t] for t in range(3600, 3660)) == 200
assert work[3660] == 5000

# All deadlines move earlier, but nobody refreshes before demand.
early = {k: 3000 + k % 600 for k in expiry}
assert first_misses(early, requests) == work
print("PASS")
```

The last assertion is the surprise. The deadlines now span ten minutes. The partner still requests 5,000 expired documents at the same instant. Expiry jitter by itself changes nothing when every first request occurs after the entire expiry window.

The set of loaded keys models a perfect one-time rebuild with immediate availability. A slower origin would allow overlapping requests for the same key unless the platform coordinates them. Add a three-second load time and count attempted reads with and without a shared in-flight registry.

For the partner workload the team can arrange proactive refresh, stagger the partner’s requests, offer a bulk snapshot or impose a contractually agreed rate. Which intervention works depends on who controls the arrival time.

## 9. Five interview questions and model answers

### 1. How would you distinguish a cache avalanche from a stampede?

I would measure distinct missing keys, attempts per key and their distribution over time. Many independent misses around one boundary suggest a population problem. Many simultaneous attempts for one item suggest duplicate loading. Both can happen at once.

### 2. Can adding random seconds to every TTL violate the business requirement?

Yes. A maximum permitted age is a hard boundary. I would move refresh work earlier, preserve the original validation timestamp and calculate any physical expiration against the remaining validity. New validity requires an actual source check.

### 3. Why can Redis expiry metrics peak after the nominal deadline?

A key can be discovered during access or background expiration. Cleanup and notification timing need not match the assigned deadline. I would inspect the write-time deadline histogram and compare it with actual first misses.

### 4. Why did the partner burst survive randomized expiry times?

The partner began requesting keys after every randomized deadline had already passed. The application still had to rebuild all of them together. I would change the request schedule or finish bounded proactive refresh before the batch arrives.

### 5. How would you size a refresh window?

I would estimate the number and cost of useful documents and divide by the safe refresh rate to get a lower bound. Then I would allow for failed work, variability and publication delay. I would verify the largest observed slot and the remaining retry interval before each hard deadline.

## 10. Closing the incident

The importer now publishes a second artifact with each edition. It shows the planned refresh distribution, the largest slot and the documents likely to miss their hard deadline under the current budget.

At the next top-of-hour partner search, Redis remains busy and database traffic stays within bounds. A sample itinerary is checked against its carrier. The timetable is current. The displayed price, however, belongs to an earlier promotion.

**Next chapter — Customers Received Stale Pricing Information.**

## Technical references

- [Redis — EXPIRE and expiration behavior](https://redis.io/docs/latest/commands/expire/)
- [Redis — PTTL and remaining lifetime](https://redis.io/docs/latest/commands/pttl/)
- [Redis — SET expiration options](https://redis.io/docs/latest/commands/set/)
- [Redis — Keyspace notification timing and delivery](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)
- [Amazon Builders’ Library — Cache expiration and refresh strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
