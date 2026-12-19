# Chapter 21 — Redis Failure Overwhelmed the Database

*Distributed Systems Through Production Failures · Part 5 — Caching Failures*  
**Bhawani Shanker**

At 09:30, the catalog team loses access to Redis. At 09:30:07, database connections begin to queue. At 09:30:14, an order that contains a single notebook cannot be confirmed.

The engineer responsible for catalog reads opens the fallback code. The exception handler has been there for two years. It logs the Redis failure and queries PostgreSQL. The unit test proves that a customer still receives the correct product when Redis is offline.

“How many customers did the test send?”

“One.”

Part 5 begins with a fictional retailer whose individual requests behave exactly as designed. Together they exhaust the database. The measurements are illustrative. Both labs use Python and synthetic traffic so that the failure can be studied without disconnecting a real cache.

## 1. The dependency hidden in the fallback

A marketplace product page contains a title, images, descriptive text, a current offer and inventory availability. The catalog service reads the descriptive document from Redis. A missing document triggers a database query and a cache write. The pricing and inventory services validate their own data at checkout.

Catalog and orders share a PostgreSQL cluster. Their application pools are separate, but both draw on the same CPU, storage and memory. A checkout may also need to read the authoritative product record to confirm that the item is still saleable.

```mermaid
flowchart TD
    U[Shopper] --> P[Product page]
    P --> C[Catalog service]
    C --> R[(Redis)]
    C -->|Miss or error| D[(Shared PostgreSQL)]
    D -->|Fill document| C
    U --> O[Checkout]
    O --> D
    O --> I[Inventory validation]
    O --> V[Price validation]
```

The platform uses a cache-aside read path. On an ordinary hit, the database sees no catalog query. On a miss, the application decides how to obtain the value. That decision can include a database request, a limited stale response, a static substitute or an explicit temporary failure.

In the original implementation every path except a hit reached PostgreSQL. A timeout, a connection refusal, an ordinary absence and a document that failed to decode all produced the same instruction.

### The design passed a narrow test

The unit test verified that the source of truth remains usable after a cache error. It gave no evidence about the rate at which that source could be used. The database had last been sized after the cache hit ratio improved. Savings from that improvement had become part of the capacity plan.

| Quantity at the morning peak | Value |
|---|---:|
| Catalog document lookups | 24,000 per second |
| Normal application cache hit ratio | 98% |
| Database reads from catalog | 480 per second |
| Other database work | 1,200 operations per second |
| Tested database operating ceiling at this workload mix | 4,000 operations per second |
| Reserved headroom for variability and checkout bursts | 800 operations per second |

For the arithmetic below, one catalog miss generates one database read. The team has measured the relative cost of the example workload and uses a simplified operation count. A real system with widely different query costs needs separate budgets or normalized work units.

Normal demand is 1,680 operations per second. With the entire cache inaccessible, offered demand becomes 25,200. Catalog reads alone grow by a factor of 50. Aggregate demand grows by a factor of 15.

There is enough spare capacity to make this failure look survivable on an average-day dashboard. There is nowhere near enough capacity to perform every fallback.

## 2. The first fourteen seconds

A change to a network policy prevents the catalog service from opening new Redis connections. Existing connections close as application instances rotate. The Redis nodes continue to pass management checks.

| Time (UTC) | Evidence | Operational consequence |
|---|---|---|
| 09:30:00 | Cache client connection errors rise in one deployment group | Affected requests start using PostgreSQL |
| 09:30:03 | More instances recycle their connections | The database read rate accelerates |
| 09:30:07 | Catalog pool waits exceed 300 ms | Requests hold application resources |
| 09:30:11 | Checkout commits begin missing their latency target | Payment outcomes require careful handling |
| 09:30:14 | First customer reports an uncertain order | Support receives a live order reference |
| 09:31:00 | Incident lead disables recommendations and limits catalog admission | Database queue begins draining |
| 09:33:00 | Network team restores the previous policy | Cache clients reconnect in small groups |
| 09:38:00 | Checkout latency and catalog hit rate remain stable | Optional traffic returns gradually |

The network change did not erase the cache. The team initially cannot tell whether the data is still there. That ambiguity matters. Restoring connectivity to a populated cache and rebuilding an empty cache require different decisions.

### What the business sees

A shopper who cannot load a product description may leave. A shopper who submitted payment and received no order confirmation may place the order again. Customer support separates these cases immediately.

The storefront disables optional comparisons and recommendations. The checkout page preserves the customer’s order reference. A separate status operation reconciles the original request before the platform accepts another payment instruction. That route receives a protected share of capacity.

The team also distinguishes a missing catalog document from a withdrawn product. A cache error should never produce a permanent “product deleted” response that downstream systems will cache.

## 3. Measure the requests that disappeared

The Redis dashboard shows a hit ratio near 98%. The application dashboard shows that fewer than 10% of requests returned a cached document. One engineer suspects the application counter is broken.

Consider a burst of 10,000 requests. Only 500 reach Redis. Of those, 490 find a value and 10 miss. The other 9,500 fail before the server executes the lookup.

| Observation point | Successful hits | Denominator | Apparent hit ratio |
|---|---:|---:|---:|
| Redis lookups received | 490 | 500 | 98% |
| Application requests attempting a lookup | 490 | 10,000 | 4.9% |

Both dashboards can be correct. Their denominators answer different questions. Server counters describe the work the server received. The application needs to know how often a request avoided a database read.

```mermaid
flowchart TD
    A[10000 attempted lookups] --> B[500 arrive at Redis]
    A --> C[9500 transport failures]
    B --> D[490 hits]
    B --> E[10 misses]
    E --> F[9510 offered database reads]
    C --> F
```

### Step 1 — Separate outcomes before calculating a ratio

Instrument each logical lookup with one final cache outcome. Count attempts separately if the client retries. These example counters describe one measurement interval.

```text
cache_lookup_total{result="hit"}                 490
cache_lookup_total{result="miss"}                 10
cache_lookup_total{result="connect_error"}      9200
cache_lookup_total{result="deadline"}            300
origin_request_total{cause="cache_unavailable"} 9500
origin_request_total{cause="cache_miss"}           10
```

A timeout can occur after Redis has executed a command. The example assumes the failed requests never reached it. Production reconciliation between application and server counters must allow for retries, late replies, multi-key operations and other clients sharing the instance.

### Step 2 — Check reachability from the failing path

Use an authorized diagnostic session in the same network context as the catalog process. Compare name resolution, connection establishment, transport authentication and a harmless read against a known diagnostic key. A successful ping from a management network answers only a narrow question about that route.

Collect the application binary version, client settings, policy revision and deployment zone. If the first failures follow a rollout boundary, compare new and old instances. Preserve a healthy cohort long enough to distinguish a client regression from a common server failure.

### Step 3 — Inspect the cache without adding a new load problem

When access is available, compare lightweight server statistics across the same time interval. An operator with the appropriate read permissions can inspect the following sections through an approved Redis client.

```text
INFO stats
INFO clients
INFO memory
INFO replication
```

Look for a change in received command rate, new connections, rejected connections, evictions and role state. Compare deltas rather than lifetime totals. A drop in command traffic paired with client connection failures points toward an access problem. A surge in evictions with stable connectivity suggests a capacity or policy problem.

The cache team avoids scanning every key or dumping the entire cache during the incident. A targeted sample of known safe keys is enough to distinguish several hypotheses.

### Step 4 — Prove the database is a victim

Trace one catalog request through the Redis client, pool acquisition and database query. A sample might show a 40 ms cache deadline, 640 ms waiting for a database connection and 18 ms executing SQL. The same database query normally takes 6 ms.

The query has become slower, but its increase accounts for only a small part of the customer delay. Compare the normalized query’s call rate, rows per call and execution plan. If the shape is stable and calls rise fiftyfold, changing the query alone will not explain the failed handoff.

## 4. Turn a capacity calculation into a policy

The tested operating ceiling is 4,000 operations per second. Reserve 800 for uncertainty and 1,200 for noncatalog work. This leaves 2,000 catalog origin reads per second across the entire service.

At 24,000 lookups, at least 22,000 must avoid the database. That is approximately 91.7%. They can be fresh cache hits, acceptable local copies, reduced responses or explicit rejections. The platform cannot promise freshly generated full documents for all 24,000 requests under these conditions.

The margin changes quickly.

| Fraction of lookups served without a database call | Catalog database demand | Total including other work |
|---|---:|---:|
| 98% | 480/s | 1,680/s |
| 95% | 1,200/s | 2,400/s |
| 92% | 1,920/s | 3,120/s |
| 90% | 2,400/s | 3,600/s |
| 80% | 4,800/s | 6,000/s |
| 0% | 24,000/s | 25,200/s |

At 90%, the database can still appear healthy during a quiet minute. The service has already consumed half of the 800-operation reserve. Waiting for the database to fail before activating protection leaves almost no time to recover.

### Rate and concurrency protect different resources

At an average of 10 ms per database lookup, 2,000 requests per second need about 20 concurrent queries in a stable system. If the average grows to 200 ms, the same input rate requires approximately 400. A rate limit alone cannot guarantee a bound on occupied connections.

The team combines an origin rate budget with a concurrency ceiling and a deadline for waiting. If either limit is unavailable, the request follows the product’s degradation policy. The service releases database capacity before performing optional cache writes.

A concurrency ceiling alone also has a weakness. Twenty slots returning results in one millisecond can pass 20,000 operations per second. That can exceed a sustainable read budget even while the pool appears empty.

### Divide the budget carefully

A developer proposes setting each catalog instance to 2,000 requests per second. Thirty instances could then admit 60,000. Another proposal divides 2,000 evenly among the current 30 instances. That works only while the fleet size and traffic distribution stay close to the assumed values.

A practical design allocates short-lived per-instance shares from a service budget, reserves capacity for uneven demand and defines conservative local behavior when allocation fails. The mechanism should remain available during a Redis incident. Storing the only emergency admission counter in the inaccessible cache would defeat the design.

## 5. Restore service without a second outage

### Decide what the user may see

The product owner and engineering team agree on a field-level policy before increasing fallback traffic.

| Data or operation | Behavior during cache loss | Hard boundary |
|---|---|---|
| General product description | Serve an approved recent local copy | Expire it at the agreed maximum age |
| Optional recommendations | Hide the component | Avoid extra database work |
| Current price | Use authoritative quote service or mark price unavailable | Require confirmation before purchase |
| Inventory reservation | Use the authoritative reservation transaction | Never infer availability from an old display |
| Account-specific entitlement | Verify authorization using an approved source | Suppress restricted data if verification fails |
| Payment status | Reserve capacity for original order lookup | Preserve the operation ID across retries |

The local copy includes the tenant, locale, document version and retrieval time. A product under urgent withdrawal needs an independent suppression mechanism. If the team cannot enforce a withdrawal or access restriction, a stale document may be unsafe even if it is only seconds old.

```mermaid
flowchart TD
    A[Read catalog document] --> B{Fresh value available?}
    B -->|Yes| C[Display approved fields]
    B -->|No| D{Local copy within policy?}
    D -->|Yes| E[Display reduced document]
    D -->|No| F{Origin budget available?}
    F -->|Yes| G[Bounded database read]
    F -->|No| H[Temporary unavailability]
    G --> C
```

### Contain the fallback

Stop optional callers, reduce retry attempts and open the cache circuit for paths showing sustained connectivity failures. An open circuit avoids repeated connection delays. It must lead to the bounded decision above. A breaker that directs every request to PostgreSQL accelerates the overload.

Keep a small number of controlled probes. Use randomized probe times across instances and record both the connection result and a representative lookup. A server that accepts connections but cannot serve the document workload is only partly recovered.

### Reconnect and check the data

After the network rollback, restore a small cohort of cache connections. Read known documents, compare their source versions and inspect memory and eviction behavior. Confirm that the correct environment and tenant namespace are in use.

The incident team finds most documents intact. It does not flush the cache. Invalidating all keys would manufacture the very cold-start event the team is trying to avoid.

If the cache were empty, rebuild popular safe documents through a separately limited worker. Charge those reads to the same origin budget as customer requests. Prefer demand-based warming over scanning the entire product catalog. Stop warming when customer error rates or database contention rise.

### Reopen by observable conditions

The catalog lead restores the full response only after checkout latency, active origin queries, client cache success and oldest pending order age return to agreed bounds. The team then enables recommendations for one traffic segment and observes the effect through a complete refresh cycle.

## 6. Give the cache an explicit failure contract

The redesign keeps a small bounded local document cache for approved content. Each value records when it was validated. A soft refresh age allows background refresh. A hard maximum age ends eligibility regardless of cache health. A successful read from an old copy never renews the age by itself.

```mermaid
flowchart TD
    P[Catalog request] --> L[Local document store]
    L --> S[Shared Redis cache]
    S --> A[Origin admission controller]
    L -->|Cache circuit open| A
    A -->|Permitted| R[Catalog read pool]
    R --> D[(PostgreSQL)]
    A -->|Denied| G[Reduced response or temporary failure]
    C[Checkout] --> W[Protected checkout pool]
    W --> D
    M[Client and origin measurements] --> A
```

Local copies reduce the impact of a remote outage but introduce per-process memory use and version skew. A fleet restart removes them all. The team therefore tests a complete cache outage with both warm and empty application processes.

The new design also limits concurrent reloads of the same document. One worker fetches the data and shares the result with equivalent callers. That solves duplicate work for one key. A million distinct missing products still need a global origin budget. Chapter 24 examines the coordination mechanism in detail.

## 7. Hands-on lab A — Watch the database queue grow

Save the following block as `cache_outage.py` and run `python3 cache_outage.py`. The simulation uses one-second intervals, deterministic demand and a single queue. It tracks completed work, delayed work and catalog requests diverted at admission.

An unlimited queue is deliberately unrealistic. In production, pool limits, client deadlines and request abandonment would eventually change the numbers. The experiment makes the hidden work visible.

```python
def run(protected):
    capacity = 4000
    other = 1200
    catalog_budget = 2000
    queue = diverted = completed = offered = 0
    rows = []
    for second in range(30):
        # Five seconds warm, five without Redis, then full cache recovery.
        catalog = 24000 if 5 <= second < 10 else 480
        admitted = min(catalog, catalog_budget) if protected else catalog
        diverted += catalog - admitted
        offered += catalog + other
        queue += admitted + other
        done = min(queue, capacity)
        queue -= done
        completed += done
        assert offered == completed + diverted + queue
        rows.append((second, admitted, done, queue, diverted))
    return rows

open_path = run(False)
bounded = run(True)
for second in (4, 5, 9, 10, 19, 29):
    print("unbounded", open_path[second])
    print("protected", bounded[second])

assert open_path[9][3] == 106000
assert open_path[-1][3] == 59600
assert max(row[3] for row in bounded) == 0
assert bounded[-1][4] == 110000
print("PASS")
```

### Read the evidence

Each tuple contains the second, admitted catalog requests, completed database operations, queued work and cumulative diverted requests. In the unprotected run, five seconds of cache failure add 106,000 operations to the queue. After recovery the spare drain capacity is 2,320 per second. Twenty seconds later, 59,600 operations remain.

It would take approximately 45.7 seconds after cache restoration to clear the original backlog at that constant rate. The database can remain overloaded long after the Redis incident ends.

The protected run diverts 110,000 catalog requests. It deliberately admits less than the raw database ceiling. Some diverted requests can receive approved local content. Others must fail visibly. Counting them all as successful requests would conceal the trade-off.

### Try three variations

1. Reduce normal hit rate to 90% by changing the normal catalog demand to 2,400. Determine whether the queue drains and how often the protected service diverts requests during normal operation.
2. Add a warm-up job that requests 1,500 reads each second after recovery. Compare charging it to the existing budget with bypassing admission.
3. Give checkout requests a separate queue and priority within each tick. Measure the longest catalog delay and the effect on accepted work. Explain what database resources the model still treats as shared.

## 8. Hands-on lab B — Test the stale-data boundary

A product team authorizes a maximum age of 120 seconds for public descriptions. Sensitive documents are never eligible for this fallback. The following small policy test also blocks a cross-tenant read and rejects timestamps from the future.

```python
def choose(document, tenant, now, origin_permit, withdrawn):
    if withdrawn:
        return "hidden"
    if document is not None:
        owner, public, validated_at = document
        age = now - validated_at
        if owner == tenant and public and 0 <= age <= 120:
            return "limited"
    return "origin" if origin_permit else "unavailable"

doc = ("store-a", True, 1000)
assert choose(doc, "store-a", 1120, False, False) == "limited"
assert choose(doc, "store-a", 1121, False, False) == "unavailable"
assert choose(doc, "store-b", 1010, False, False) == "unavailable"
assert choose(doc, "store-a", 999, False, False) == "unavailable"
assert choose(doc, "store-a", 1010, True, True) == "hidden"
private = ("store-a", False, 1000)
assert choose(private, "store-a", 1010, True, False) == "origin"
assert choose(None, "store-a", 1010, False, False) == "unavailable"
print("PASS")
```

The function assumes the withdrawal decision is trustworthy and available. The origin path still needs authorization. Extend the model with an unknown withdrawal state and decide which product categories must be withheld. Include locale, customer segment and content version in the eligibility checks where they affect visibility.

The important test is the one at 121 seconds. If repeated fallback reads reset the stored time, the document never reaches that boundary. An intended two-minute exception becomes indefinite staleness.

## 9. Five interview questions and model answers

### 1. The cache is optional. Why did its loss cause a database outage?

The application could reconstruct one response, but the origin could not support every lookup at peak traffic. I would quantify the change in offered load, reserve capacity for critical work and decide what happens to requests beyond that budget.

### 2. The Redis hit rate is excellent while database traffic rises. What would you check?

I would compare the server’s received lookups with application attempts, including connect errors, timeouts and circuit bypasses. Requests that fail before reaching Redis can disappear from the server’s hit-rate denominator.

### 3. Why use both an origin rate limit and a concurrency limit?

The rate limit bounds work started per interval. The concurrency limit protects occupied resources when calls slow down. I would include a short queue deadline and prevent application autoscaling from multiplying a supposedly global allowance.

### 4. Would you serve stale product data during this incident?

Only fields explicitly approved for that audience and age. I would check tenant, authorization, withdrawal state and the original validation time. Pricing, inventory and order confirmation follow their own authoritative paths.

### 5. How would you prove the fallback is safe before release?

I would run controlled traffic with Redis unreachable, slow and empty. I would include freshly restarted application instances, measure diverted responses alongside checkout completion and verify that reconnecting and warming the cache cannot overwhelm the database a second time.

## 10. Closing the incident

The original unit test remains in the suite. It still proves that the source can reconstruct a correct document. A second test now sends the full arrival rate and checks how many requests the system safely refuses or reduces.

The next morning, Redis is completely reachable. The database experiences another surge at precisely the top of the hour. This time the requests reach the cache and receive valid answers. The answers all say the keys are missing.

**Next chapter — Millions of Cache Entries Expired Simultaneously.**

## Technical references

- [Redis — INFO server statistics](https://redis.io/docs/latest/commands/info/)
- [Redis — Key eviction and memory policy](https://redis.io/docs/latest/develop/reference/eviction/)
- [Amazon Builders’ Library — Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)
