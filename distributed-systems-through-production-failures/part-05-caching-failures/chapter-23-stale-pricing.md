# Chapter 23 — Customers Received Stale Pricing Information

*Distributed Systems Through Production Failures · Part 5 — Caching Failures*  
**Bhawani Shanker**

At 12:00, a weekend fare drops from ₹4,800 to ₹3,900. The pricing team confirms the change in the source database. The cache invalidation worker records success. An engineer opens the route page and sees ₹3,900.

At 12:00:02, the same engineer refreshes the page. The fare is back to ₹4,800.

No one has reversed the promotion. The source still says ₹3,900. The cache contains the older price and reports nearly five minutes of life remaining.

A short-lived request that began before the promotion has returned after it. The team must establish which request wrote the value, which customers saw it and what price each customer actually accepted.

This fictional incident uses a simplified travel booking platform. The fares, policies and timings are illustrative. The two labs explore a race between publication and invalidation, then test a booking decision independently of the display cache.

## 1. Three prices that look like one

A traveler sees a number on a search card, requests a quote and confirms a booking. The same number can appear on all three screens. It has a different meaning at each step.

| Stage | Business meaning | Authority |
|---|---|---|
| Search | Indicative fare for a specified itinerary and passenger context | Cached pricing projection within a documented freshness policy |
| Quote | Offer for defined travelers, inventory, taxes and currency, with a validity window | Quote service and its recorded terms |
| Confirmation | Amount the traveler explicitly accepted for this booking | Authorized booking transaction and payment record |

The marketplace promises that an indicative price reflects an approved fare update within ten seconds. It honors a valid two-minute quote under specified conditions even when the public fare changes. A withdrawn or expired offer follows a separate decision path.

A customer who sees an old price can have a legitimate older quote. Conversely, a page that displays the latest fare can belong to a session whose accepted quote has expired. Support needs evidence at all three stages.

```mermaid
flowchart TD
    A[Pricing desk] --> D[(Fare database)]
    D --> O[Change outbox]
    O --> I[Invalidation worker]
    I --> R[(Shared fare cache)]
    U[Traveler] --> S[Route search]
    S --> R
    S -->|Cache miss| D
    U --> Q[Quote service]
    Q --> D
    Q --> B[Booking confirmation]
    B --> P[Payment authorization]
```

The original route service uses a five-minute cache lifetime to limit database reads. The change worker removes a fare key after the source update commits. Most fare changes appear within a second. The team assumes that successful deletion meets the ten-second promise.

The assumption fails because another service can replace the deleted value with an older snapshot.

## 2. The sixty milliseconds that mattered

One route has fare record 772. Revision 41 is ₹4,800. Revision 42 is ₹3,900. The publisher uses a monotonically increasing revision assigned by the authoritative pricing system for this fare identity.

| Time (UTC) | Actor | Observation |
|---|---|---|
| 11:59:59.970 | Search A | Cache miss. Read revision 41 from the source. |
| 11:59:59.980 | Search A | Pause after reading while assembling a response. |
| 12:00:00.000 | Pricing desk | Commit revision 42 and its outbox event. |
| 12:00:00.012 | Change worker | Delete the cache entry and acknowledge the event. |
| 12:00:00.021 | Search B | Read revision 42 and publish the discounted fare. |
| 12:00:00.030 | Search A | Write revision 41 with a fresh five-minute TTL. |
| 12:00:02.000 | Search C | Read revision 41 from Redis. |

The write by A arrived after the write by B. Redis performed the operations in the order it received them. That order differed from the business order assigned by the source.

```mermaid
sequenceDiagram
    participant A as Search A
    participant D as Fare database
    participant W as Change worker
    participant R as Redis
    participant B as Search B
    A->>D: Read fare
    D-->>A: Revision 41
    Note over D: Commit revision 42
    W->>R: Delete fare
    B->>D: Read fare
    D-->>B: Revision 42
    B->>R: Write revision 42
    A->>R: Late write of revision 41
    B->>R: Read again
    R-->>B: Revision 41
```

### Why the fresh TTL fooled the team

When Search C reads the entry, Redis reports that most of its lifetime remains. That says when the cache will discard the value. It says nothing about the revision of the underlying fare.

A fresh cache write can contain an old decision. A useful diagnostic record includes the authoritative revision, the time the source state was validated, the cache write time and the remaining lifetime. Resetting the lifetime during a retry can otherwise make stale data look increasingly healthy.

### The incident expands

By 12:01, conversion falls on promoted routes. Some users refresh until the discount appears. Others leave without reaching the quote service. A support agent finds a different problem on a return route. A promotion ended there, so the page advertises a lower price than the current quote.

The platform could miss both problems by monitoring only completed booking totals. A stale high price suppresses demand. A stale low price creates disappointment and extra quote requests. Measure the direction of the discrepancy as well as its size.

## 3. Investigate one journey end to end

### Step 1 — Reconstruct the exact pricing identity

An itinerary alone is rarely a complete cache key. The team reconstructs departure, fare class, currency, sales market, passenger category, eligible program, route version and tax treatment. A different number may be a valid result for a different request.

A diagnostic trace for Search C contains a stable, nonpersonal identity token and a source revision. The operator compares the same identity at each layer.

```text
search=sr-202 market=IN currency=INR party=adult-1 fare=772
edge=bypass application_cache=miss redis=hit
document_revision=41 source_revision=42
display_minor=480000 source_minor=390000
value_validated_at=11:59:59.970 cache_written_at=12:00:00.030
```

One rupee contains 100 paise. The trace therefore describes a ₹900 discrepancy, not a ₹90,000 discrepancy. A currency conversion or unit mismatch can produce a large apparent price change even when every cache has the newest revision.

Use approved diagnostic references instead of raw customer attributes. If eligibility affects pricing, authorization and targeting have to be verified before serving a group-specific result. Adding a field to the cache key does not authorize the caller to use that field.

### Step 2 — Trace the layers in order

| Observation | Likely area to inspect |
|---|---|
| Database primary shows 42 and the pricing read replica shows 41 | Replica delay or routing |
| Pricing response shows 42 and Redis later contains 41 | Competing or delayed writer |
| Redis shows 42 but one application process serves 41 | In-process copy or stale application response |
| Application shows 42 but the browser sees 41 | Shared HTTP cache, browser cache or client state |
| Every layer shows 42 but the customer’s amount differs | Quote terms, fees, tax rules or identity mismatch |

The team uses a restricted diagnostic route to compare one value at a time. Bypassing the shared cache for every request would risk the database overload from Chapter 21. A successful read through a diagnostic route also cannot prove what the original public request saw.

### Step 3 — Follow the change event beyond acknowledgement

The pricing transaction wrote revision 42 and an outbox row atomically. The relay published the event. The worker received it and executed its delete. Its completion log is accurate.

The next question is what happened after the delete. Cache write instrumentation identifies Search A’s revision 41 fill. A log line recording only the duration of a successful write would have hidden the cause. The event’s revision and the attempted publication revision make the race visible.

The team also inspects delayed events from earlier revisions. A late delete for revision 40 can remove revision 42 and generate needless recomputation. A late write carrying revision 40 can replace the correct price if the consumer unconditionally stores event payloads.

### Step 4 — Establish the financial impact

Join sampled impressions, issued quotes, explicit acceptance records and payment authorizations using durable journey references. Compare totals within the same customer and offer context. Calculate separate populations for stale impressions, quote changes, expired offers and actual charge discrepancies.

Suppose 10,000 qualified travelers viewed a route, 800 saw an old price, 150 of those requested a quote and 60 accepted a booking. All 60 successful authorizations equal their accepted quote. The incident still affected 800 travelers. It does not establish that 800 people were overcharged.

The team preserves any cases where the authorized amount differs from the accepted amount. Those cases follow a financial investigation with a separate owner and customer communication. Correcting the cache cannot repair a payment already processed.

## 4. Contain the damage

The incident lead pauses promotion rollout for affected routes and disables the old fill path. A price correction pushed while old application instances can republish revision 41 would have a short life.

The search service temporarily suppresses the numeric fare for uncertain entries and offers a live quote within a measured capacity allowance. Unaffected routes continue normally. The live quote budget protects reservations and previously issued offers.

```mermaid
flowchart TD
    A[Selected itinerary] --> B{Valid existing quote?}
    B -->|Yes| C[Show recorded offer terms]
    B -->|No| D{Validated display available?}
    D -->|Yes| E[Show indicative price]
    D -->|No| F[Offer bounded price check]
    E --> G[Issue current quote]
    F --> G
    C --> H[Confirm accepted terms]
    G --> H
    H --> I[Authorize recorded amount]
```

### Repair the active keys

1. Identify affected fare identities and their latest authorized revisions. Include all valid representations, such as supported currencies and public sales markets.
2. Stop writers that lack the revision guard. Check background jobs, older deployments and local copies as well as the main search service.
3. Publish or invalidate the affected entries through the guarded path. Preserve evidence for the incident review before overwriting samples.
4. Probe the ordinary public route from multiple serving locations. Check source revision and actual rendered amount and verify that the confirmed quote is visible before payment.
5. Reopen promotion traffic in cohorts. Monitor rejected old writes, overdue invalidations, live quote capacity and mismatch reports.

The team avoids a global cache flush. The discrepancy is limited to a set of fare revisions. A flush would widen the recovery load and allow other slow writers to repeat the race.

## 5. A cache that remembers what it has learned

The redesign gives each fare identity a minimum acceptable revision. Call this the revision floor. A change event for 42 advances the floor to at least 42. Publication of 41 after that point is rejected even if the materialized value is absent.

A normal cache hit must also respect the floor. If the service advances the floor first and removes a stale value in a later command, a reader can observe the old value in between. Make the transition atomic within the cache or read a single coherent state.

| Existing floor | Current value | Incoming operation | Result |
|---:|---|---|---|
| 41 | 41 | Observe change 42 | Advance floor to 42 and remove 41 |
| 42 | Missing | Attempt to fill 41 | Reject and leave the value absent |
| 42 | Missing | Fill 42 | Publish 42 |
| 42 | 42 | Observe delayed change 40 | Keep 42 |
| 42 | 42 | Read approved revision 43 | Publish 43 and advance the floor |
| 43 | 43 | Different amount under revision 43 | Reject and investigate conflicting source data |

For an atomic update in Redis, an implementation can use a short server-side script over colocated keys or optimistic transactions with a conditional retry. In Redis Cluster, related keys used by one atomic operation must satisfy the cluster’s key placement constraints. A single record can hold the version metadata and value with separate logical validity fields.

Do not assign the version using an application host’s wall clock. Clock skew can make an older update appear newer. Use a source-defined order for that identity. If the amount depends on multiple independent inputs, a fare revision alone may be insufficient. The source can issue a projection revision covering tax rules, exchange rates and eligibility, or validate a dependency version set.

### The floor has a lifetime too

Suppose a cache entry is evicted after the system has observed revision 42. A late writer holding revision 41 finds an empty cache. If eviction removed the only copy of the floor, even an atomic comparison against the current value allows the stale publication.

An implementation can reconstruct the floor from authoritative state before repopulating a missing record, or use a durable revision directory with controlled rebuilds. An alternative is to store immutable documents under versioned keys and obtain the current version from a trusted pointer. The pointer itself needs a freshness and recovery policy.

The platform also discards work older than a bounded fill lifetime. Retaining a floor longer than the maximum lifetime of every old writer can reduce exposure. That argument depends on actually bounding queued retries, suspended workers and replay jobs. A forgotten overnight job can invalidate it.

### An unseen update is a separate problem

The revision floor helps only after the cache learns about the new revision. If the outbox relay stalls, the cache can continue to serve 41 while the source already holds 42. The team monitors event age and samples displayed revisions against an independent source.

The ten-second display contract therefore needs an independent bound. For this route, an entry older than ten seconds since authoritative validation requires revalidation or a reduced response. A five-minute physical storage lifetime still permits reuse of the document after a successful lightweight revision check. It cannot authorize five minutes of unchecked display.

The team budgets time for the entire response path. A server that validates at second nine and a downstream cache that adds another ten seconds would violate the original promise. Each layer uses the remaining age budget and accounts for transport uncertainty.

```mermaid
flowchart TD
    D[(Authoritative fare revision)] --> O[Change stream]
    O --> G[Atomic revision guard]
    S[Search loader] --> G
    G --> R[(Revision floor and document)]
    R --> T{Within display age and scope?}
    T -->|Yes| C[Display price]
    T -->|No| V[Revalidate or withhold]
    D --> V
    Q[Quote service] --> D
    Q --> P[Record customer acceptance]
```

## 6. Keep the quote boundary independent

The booking service records a quote identifier, customer scope, exact itinerary, total price, currency, included charges, expiry and applicable terms. A confirmation carries the quote reference and the amount presented for acceptance. The service verifies that the caller is entitled to use the quote, the requested trip still matches and the quote remains eligible.

The amount sent to the processor comes from the validated quote. A number supplied by the browser is evidence of what the customer saw, subject to validation. It cannot replace the trusted record.

If a quote expires or a change falls outside its terms, the customer receives an updated offer and must confirm it. The transaction that consumes an eligible quote must protect against two concurrent confirmations. A stable booking operation key and a durable state transition prevent repeated clicks from creating two independent charges.

### HTTP caching deserves its own review

A shared HTTP cache can continue returning an old response after Redis has been corrected. Check the request target, relevant headers, freshness directives, age and variation rules. A response that depends on a personalized discount should not be placed in a public cache under a generic route key.

For an itinerary with a public fare and a private concession, the team separates the public document from the private eligibility calculation. The personalized quote response uses an explicit policy that prevents storage where required. An HTTP cache policy cannot by itself invalidate copies stored by application code or repair an existing mobile screen.

## 7. Hands-on lab A — Enumerate the stale publications

Save this experiment as `fare_race.py` and run `python3 fare_race.py`. There are four operations. A fill reads the current source and later writes its snapshot. A pricing change commits and later invalidates the cache. The only guaranteed relationships are that the read precedes the write and that the commit precedes the invalidation.

```python
from itertools import permutations

def execute(order, guarded):
    source = floor = 41
    cache = snapshot = None
    for action in order:
        if action == "read":
            snapshot = source
        elif action == "commit":
            source = 42
        elif action == "invalidate":
            if guarded:
                floor = max(floor, 42)
                if cache is not None and cache < floor:
                    cache = None
            else:
                cache = None
        elif action == "fill":
            if not guarded or snapshot >= floor:
                cache = snapshot
                floor = max(floor, snapshot)
    return cache

orders = [order for order in permutations(
    ("read", "fill", "commit", "invalidate"))
    if order.index("read") < order.index("fill")
    and order.index("commit") < order.index("invalidate")]

bad = [order for order in orders if execute(order, False) == 41]
print("possible schedules", len(orders))
print("stale after all steps", bad)
assert len(orders) == 6
assert bad == [("read", "commit", "invalidate", "fill")]
assert all(execute(order, True) in (None, 42) for order in orders)
print("PASS")
```

The race does not require a second search to publish revision 42. The invalidation can occur while the key is already missing. A subsequent delayed fill still needs something to compare against. That is why the lab retains a floor even when the stored value is empty.

One failing schedule among six possible schedules does not predict a production probability. A slow dependency between read and fill can increase overlap. A delayed invalidation can make the final cache look correct while customers have already observed a stale value.

### Try three variations

1. Add an eviction action between invalidation and fill that clears both the floor and the value. Show which assumption the guarded implementation relied on.
2. Insert a customer read after each action. Record how long a stale value is observable before invalidation. Compare that interval with the display promise.
3. Deliver the same invalidation twice and then an older revision. Ensure the floor never decreases and a valid newer document survives.

## 8. Hands-on lab B — Confirm the price the traveler accepted

In the next model the customer has a valid quote for ₹3,900. The indicative fare changes to ₹4,100 before checkout. The contract permits the quoted fare until its exclusive expiry boundary. The function makes a decision only. It has no access to a payment processor.

```python
quote = {
    "owner": "traveler-7", "trip": "route-772", "currency": "INR",
    "amount": 390000, "expires": 120, "withdrawn": False
}

def decide(q, owner, trip, currency, accepted, now):
    if (owner, trip, currency) != (q["owner"], q["trip"], q["currency"]):
        return "wrong scope", None
    if q["withdrawn"] or now >= q["expires"]:
        return "quote unavailable", None
    if accepted != q["amount"]:
        return "confirm again", None
    return "eligible", q["amount"]

scope = ("traveler-7", "route-772", "INR")
assert decide(quote, *scope, 390000, 119) == ("eligible", 390000)
assert decide(quote, *scope, 410000, 119) == ("confirm again", None)
assert decide(quote, *scope, 390000, 120) == ("quote unavailable", None)
assert decide(quote, "another", *scope[1:], 390000, 10)[1] is None
assert decide(dict(quote, withdrawn=True), *scope, 390000, 10)[1] is None
print("PASS")
```

Notice that the current display fare is absent from the decision inputs. The service is checking an already recorded offer under the specified policy. A different contract could require a new quote after any source update. Encode that choice explicitly and test both the customer communication and the resulting amount.

Extend the experiment with a consumed-quote registry. Simulate two confirmations with the same booking ID, followed by one with a different booking ID. Decide which call can return the original receipt and which needs a conflict response. A production implementation must make the check and claim atomic.

## 9. Five interview questions and model answers

### 1. We delete the cache after the database commit. How can the old value return?

A reader can obtain the old snapshot before the commit and finish its cache write after the deletion. I would reconstruct the read, commit, invalidation and fill order. A retained revision floor can reject that delayed publication.

### 2. Does a short TTL guarantee that the displayed fare is current?

A TTL limits a stored copy’s lifetime from the cache’s perspective. A delayed writer can store an old snapshot with a fresh TTL. I would carry the source validation time across layers and enforce a maximum age or revalidate before use.

### 3. Would a revision check alone solve every stale price?

It prevents certain regressions once the newer revision is known. An event that has yet to arrive, a lost floor, a stale upstream replica or an incomplete pricing identity can still produce an incorrect amount. I would add independent freshness checks and a trusted quote boundary.

### 4. A shopper saw a higher amount than another shopper. Is that evidence of a cache defect?

I would compare the exact itinerary, time, taxes, currency, passenger category, promotion eligibility and quote terms. If those match, I would compare revisions and capture which layer served each response before drawing a conclusion.

### 5. How do you distinguish a display problem from a payment incident?

I would join the displayed amount, issued quote, customer acceptance and processor authorization for each affected journey. A discrepancy between the authorized and accepted amounts needs separate financial reconciliation even after the display has been repaired.

## 10. Closing the incident

The pricing team keeps the trace in which revision 42 appeared and then vanished. Release tests now pause a reader after the source lookup, publish a new promotion and resume the old reader. The old write must fail even when the intervening invalidation found no key.

The following week a popular promotional page expires during a live event. Every request asks for the correct revision. Thousands of them decide independently to rebuild it.

**Next chapter — Thousands of Requests Rebuilt the Same Cache Entry.**

## Technical references

- [Redis — Atomic execution of server-side scripts](https://redis.io/docs/latest/develop/programmability/eval-intro/)
- [Redis — Watching keys for conditional transactions](https://redis.io/docs/latest/commands/watch/)
- [Redis — Cluster key placement and hash tags](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [RFC 9111 — HTTP caching, freshness and shared caches](https://www.rfc-editor.org/rfc/rfc9111)
- [RFC 9110 — HTTP semantics and validators](https://www.rfc-editor.org/rfc/rfc9110)
