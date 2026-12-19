# Chapter 11 — One Microservice Brought Down the Entire Platform

*Distributed Systems Through Production Failures · Part 3 — Microservices Failures*  
**Bhawani Shanker**

At 19:14 during an evening promotion, a shopper clicks “Place order” and watches a spinner until the browser reports `503 Service Unavailable`.

Two minutes later, shoppers who are not checking out cannot load product pages, sign in or open their order history. The platform status page turns red across every storefront route.

The on-call engineer checks the core services first. Payment authorization is green. Inventory is green. Catalog search shows normal database latency and zero internal errors. The only failing box on the dependency map is a small loyalty-offers service added last quarter to display estimated points and bundle hints on the checkout screen.

How did an optional checkout hint bring down search, sign-in and ordering across the entire storefront?

This fictional incident follows an online marketplace through an evening sale. The request rates, latencies and pool sizes are illustrative. The two labs reproduce a multi-tier cascade and verify a three-state circuit breaker that stops it at the caller boundary. **An optional dependency becomes a platform-wide single point of failure whenever upstream tiers wait for it longer than their own callers will.**

## 1. Helpful at checkout, dangerous in a chain

The storefront exposes three main paths behind one shared edge gateway: product browsing through Catalog, sign-in and profiles through Account, and order placement through Checkout. Orders, payments and inventory already sit behind clean boundaries. Last quarter, the growth team added Loyalty Offers to make checkout more helpful by displaying how many reward points a cart will earn and whether adding one item unlocks free shipping.

```mermaid
flowchart TD
    B[Web and mobile clients] --> G[Edge gateway: 500 shared slots]
    G --> C[Catalog API]
    G --> A[Account API]
    G --> K[Checkout API: 6 pods x 60 workers]
    K --> O[Order service]
    K --> P[Payment service]
    K --> L[Loyalty offers service]
    L --> D[(Loyalty rules DB)]
    M[Orchestrator probes] -. "/ready" .-> K
```

Checkout calls Loyalty Offers synchronously on every cart review and order-preview request. Because the service rarely took more than 40 milliseconds during testing, the integration team left the HTTP client at its library default: an eight-second read timeout and no circuit breaker. The edge gateway waits up to twelve seconds for Checkout and enforces a global cap of 500 concurrent in-flight upstream requests across all storefront routes.

Checkout also serves its `/ready` probe on the same HTTP server pool that handles customer traffic. When all workers are busy, readiness checks wait behind customer calls. Nobody questioned that arrangement while Checkout responses finished in under 150 milliseconds.

### How one slow leaf fills three tiers

Consider steady evening traffic across the platform. Little’s Law relates average concurrency to arrival rate multiplied by mean response time: $L = \lambda W$. The table below compares normal operation against a six-second slowdown inside Loyalty Offers.

| Tier | Traffic entering tier | Healthy mean time | Healthy occupancy | Degraded mean time | Demanded occupancy | Available capacity |
|---|---:|---:|---:|---:|---:|---:|
| Loyalty offers | 80 req/s | 40 ms | 3.2 | 6,500 ms | 520 | 120 workers |
| Checkout (6 pods) | 80 req/s | 120 ms | 9.6 | 8,000 ms | 640 | 360 workers |
| Catalog and Account | 240 req/s | 50 ms | 12.0 | 50 ms | 12 | Shared at gateway |
| Edge gateway total | 320 req/s | | 24.8 | | 652 | 500 global slots |

Under normal conditions, the entire storefront uses fewer than 25 of the gateway’s 500 in-flight slots. Once Loyalty Offers slows past the eight-second checkout timeout, Checkout alone demands 640 concurrent slots to sustain 80 requests per second. That demand exceeds Checkout’s 360 workers and exceeds the gateway’s entire 500-slot budget.

Worse, Checkout’s capacity does not stay at 360 workers for long. As soon as queued requests push `/ready` past its two-second probe deadline, the orchestrator removes half the Checkout pods from service, concentrating the same traffic onto fewer surviving instances.

## 2. Four minutes from slow hints to a dark storefront

At 19:10, a marketing campaign activates a new stackable coupon rule in Loyalty Offers. The rule triggers a full table scan on the promotions table, pinning database CPU at 99% and pushing query latency past six seconds.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 19:10 | Promotional rule enabled in Loyalty Offers | Watch loyalty error counter, which stays at zero |
| 19:12 | Loyalty Offers p95 rises from 40 ms to 6.5 s | Loyalty team inspects slow query log |
| 19:14 | Checkout p95 reaches 8.0 s; all 6 pods saturate workers | Page checkout on-call for elevated checkout latency |
| 19:15 | Three Checkout pods fail `/ready` probes and are evicted | Traffic shifts to three remaining pods; queue deepens |
| 19:16 | Edge gateway hits 500/500 global in-flight slots | Catalog and Account return `503` at the edge |
| 19:18 | Storefront team sees red dashboards across every route | Suspect gateway or payment outage; open incident bridge |
| 19:20 | Trace breakdown isolates `loyalty.getOffers` at 7,998 ms | Flip runtime flag to bypass Loyalty Offers in Checkout |
| 19:21 | Checkout p95 drops to 115 ms; gateway in-flight falls to 68 | Keep flag enabled and freeze Checkout rollouts |
| 19:26 | Evicted Checkout pods recover and rejoin rotation | Confirm conversion rate, browsing and sign-in recovery |

During the seven minutes of edge saturation, shoppers abandon active carts, flash-sale items sit unsold and customer support receives hundreds of duplicate-order inquiries from buyers who refreshed their browsers after receiving gateway timeouts. Even worse, engineers spent the first four minutes inspecting healthy edge servers and payment gateways because the symptoms looked platform-wide.

### What the cascade looks like in traces and logs

```text
19:16:04.112  edge-gw   route=/catalog/items/4412 status=503 reason=global_inflight_limit_reached inflight=500
19:16:04.205  checkout  trace=tr-8841 span=loyalty.getOffers duration_ms=7998 status=timeout upstream=loyalty-3
19:16:04.206  checkout  trace=tr-8841 route=/checkout/preview status=502 duration_ms=8041
19:16:05.001  orch      pod=checkout-2 probe=/ready status=timeout_2000ms action=remove_from_endpoints
```

Three lines from three different systems tell the whole story. Catalog failed at the edge before a single byte reached a Catalog server. Checkout spent 7,998 of its 8,041 milliseconds waiting on a points preview. One second later, the orchestrator removed a Checkout pod because its health check could not get a worker.

## 3. Trace the cascade back to the leaf

```mermaid
sequenceDiagram
    participant C1 as Shopper A (Checkout)
    participant C2 as Shopper B (Catalog)
    participant G as Edge gateway
    participant K as Checkout API
    participant L as Loyalty offers
    participant O as Orchestrator
    C1->>G: POST /checkout/preview
    G->>K: Forward (uses gateway slot)
    K->>L: GET /offers (8s timeout)
    Note over L: Full table scan takes 6.5s+
    O->>K: GET /ready (2s timeout)
    Note over K: All workers blocked on Loyalty
    O-->>K: Probe fails, pod removed
    C2->>G: GET /catalog/items/4412
    Note over G: 500/500 slots held by Checkout
    G-->>C2: 503 Service Unavailable
    K-->>G: Timeout after 8s
    G-->>C1: 502 Bad Gateway
```

### Step 1 — Separate symptoms at the edge from causes at the leaf

When every top-level chart turns red together, the failure rarely lives at the top of the graph. The incident lead builds a side-by-side table comparing edge metrics against each service’s internal metrics over the same two-minute window.

| Component | Edge 5xx rate | Service internal 5xx | Service p95 latency | Downstream wait share | Host CPU |
|---|---:|---:|---:|---:|---:|
| Edge gateway | 78% | 78% (admission) | 4,900 ms | 96% | 34% |
| Catalog API | 74% | 0.0% | 38 ms | 12% | 14% |
| Account API | 71% | 0.0% | 44 ms | 18% | 11% |
| Checkout API | 89% | 64% | 8,020 ms | 98% | 19% |
| Payment service | 0% | 0.0% | 95 ms | 41% | 22% |
| Loyalty offers | n/a | 2.1% | 6,640 ms | 94% (DB) | 99% (DB) |

Two columns resolve the mystery immediately. Catalog and Account have zero internal errors and low CPU; their 70% failure rate exists only at the gateway boundary. Checkout spends 98% of its wall-clock time waiting on a downstream call, and Loyalty Offers is the only leaf service whose latency jumped alongside a saturated database.

Notice also that Loyalty Offers reported an internal 5xx rate of only 2.1%. Most of its queries eventually returned HTTP 200—just six seconds too late for Checkout. Teams that alert only on HTTP 5xx miss slow-failure cascades until upstream pools collapse.

### Step 2 — Catch the feedback loops

Two feedback loops turned a localized slowdown into a platform outage:

- **Health-check eviction loop.** Because `/ready` shared Checkout’s worker pool, slow Loyalty calls caused readiness probes to time out. Removing three of six Checkout pods cut worker capacity from 360 to 180 while incoming traffic stayed constant, guaranteeing that the remaining pods saturated even faster.
- **Timeout inversion.** The gateway waited twelve seconds and Checkout waited eight seconds for an optional hint, while impatient shoppers refreshed their browsers after four seconds. Each refresh created a fresh request while the abandoned one continued holding a gateway slot and a Checkout worker.

### Step 3 — Audit dependency criticality

Every service in the checkout path now gets classified by whether an order can safely proceed without it.

| Dependency | Classification | Behavior if unavailable |
|---|---|---|
| Inventory reservation | Hard | Fail checkout cleanly; never oversell stock |
| Payment authorization | Hard | Fail checkout cleanly; never confirm unpaid order |
| Loyalty offers preview | Soft (optional) | Omit points estimate and bundle hint; complete checkout |

Calling a soft dependency synchronously with a long timeout and no failure boundary silently promotes it to a hard dependency—with worse behavior than an honest failure, because a slow failure holds resources across every caller in the chain.

## 4. Stop the cascade and restore checkout

### Cut the optional link first

The fastest way to break a cascade is to remove the slow leaf from the request path before touching the gateway or scaling pods. At 19:20, the incident lead toggles Checkout’s `loyalty_offers_enabled` runtime flag to `false`. Checkout stops opening outbound connections to Loyalty Offers and renders a static notice: “Reward points will appear in your account after confirmation.”

Because the bypass executes before any network call, new Checkout requests finish in roughly 115 milliseconds. In-flight calls still waiting on Loyalty finish or time out over the next eight seconds, freeing both Checkout workers and Edge Gateway slots.

### Stop the fleet from shrinking

While queues drain, the incident lead pauses automated pod eviction and freezes deployments on Checkout. Restarting saturated pods in bulk would drop remaining capacity further and force cold connection pools to reconnect simultaneously. Once surviving pods drop below 25% worker utilization, the evicted pods pass readiness checks and rejoin the load balancer smoothly.

### Verify business outcomes across the storefront

Green gateway counters are necessary but not sufficient. Over the next ten minutes, the team verifies four business signals: checkout conversion rate returns to its pre-sale baseline, Catalog and Account edge 5xx rates hold at zero, synthetic end-to-end test orders complete under 400 milliseconds, and payment reconciliation confirms no shopper was double-charged by browser refreshes during the outage.

## 5. Isolate callers with a circuit breaker

Feature flags require a human on the incident bridge. To stop the next slowdown in seconds rather than minutes, Checkout wraps its Loyalty Offers client in a **circuit breaker** paired with a tight per-call timeout and an approved fallback.

A circuit breaker tracks recent outcomes inside the caller. When the downstream service degrades, the breaker opens and short-circuits subsequent calls locally in microseconds instead of letting threads wait on timeouts. That protects two systems at once: the caller keeps its workers and gateway slots free, and the struggling downstream stops receiving traffic so its database can recover.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Error or slow-call rate reaches threshold
    Open --> HalfOpen: Cooldown elapses
    HalfOpen --> Closed: Permitted probes succeed fast
    HalfOpen --> Open: Any probe fails or runs slow
```

### Set thresholds that catch slow failures

The circuit breaker is configured with four explicit parameters:

1. **Per-call timeout (300 ms).** An optional hint that takes longer than 300 milliseconds is already too slow for checkout; waiting eight seconds helps nobody.
2. **Sliding window and minimum call count (last 20 calls, minimum 10).** Requiring at least 10 calls prevents a single isolated error during quiet off-peak traffic from tripping the breaker unnecessarily.
3. **Failure-rate and slow-call-rate triggers (50% error or > 250 ms latency).** Counting slow HTTP 200 responses alongside HTTP 5xx and timeouts is essential. Without slow-call detection, a service that returns `200 OK` in six seconds keeps an error-only breaker closed while still exhausting caller pools.
4. **Open wait duration (20 s) and bounded half-open probes (3 calls).** After 20 seconds of immediate fallback, the breaker transitions to half-open and admits only three probe requests while returning the fallback to everyone else. If all three probes return fast and healthy, the breaker closes; if any probe fails or runs slow, it re-opens immediately for another 20 seconds.

### Choose the right breaker triggers and fallback

| Control | What it stops | What it misses on its own |
|---|---|---|
| Error-only circuit breaker | Fast 5xx bursts and connection refusals | Slow HTTP 200 responses that hold workers until timeout |
| Slow-call + error circuit breaker | Both error spikes and latency brownouts; sheds load off struggling leaf | First wave of concurrent requests before the sliding window fills |
| Tight call timeout + fallback | Unbounded waiting on any single request | Still sends every request downstream during an outage, slowing recovery |
| Dedicated gateway route limits + isolated `/ready` | Cross-route starvation and health-check eviction loops | Does not protect Checkout itself from wasting latency on Loyalty |

The team pairs the circuit breaker with two structural guardrails at the boundaries. First, `/ready` moves to a dedicated lightweight listener that checks local process readiness without calling optional dependencies. Second, the edge gateway enforces per-route concurrency caps so Checkout can occupy at most 200 of the 500 global slots, guaranteeing Catalog and Account always keep dedicated headroom.

## 6. Hands-on lab A — Watch one slow leaf starve unrelated routes

Save the following script as `cascade_sim.py` and run `python3 cascade_sim.py`. The model simulates an edge gateway with 12 shared slots serving two checkout requests and two unrelated catalog requests per tick. Loyalty Offers is healthy for ticks 0–19 and 80–99 (1 tick), and degraded for ticks 20–79 (12 ticks).

Without a circuit breaker, Checkout waits the full 12 ticks on Loyalty Offers while holding its gateway slot open. With a circuit breaker, Checkout enforces a 2-tick timeout, counts slow calls in a sliding window, opens the breaker on degradation and serves a fast fallback.

```python
from collections import Counter, deque

def simulate(use_breaker):
    gw_running, counts, window = [], Counter(), deque(maxlen=8)
    state, open_until, half_open_left = "CLOSED", -1, 0

    for tick in range(150):
        still_running = []
        for end, route, used_loyalty, loyalty_slow in gw_running:
            if end <= tick:
                counts[route, "ok"] += 1
                if use_breaker and used_loyalty:
                    window.append(loyalty_slow)
                    if state == "HALF_OPEN":
                        if loyalty_slow:
                            state, open_until = "OPEN", tick + 15
                        elif half_open_left == 0:
                            state = "CLOSED"
                            window.clear()
                    elif state == "CLOSED" and len(window) >= 4 and sum(window) / len(window) >= 0.5:
                        state, open_until = "OPEN", tick + 15
            else:
                still_running.append((end, route, used_loyalty, loyalty_slow))
        gw_running = still_running

        if use_breaker and state == "OPEN" and tick >= open_until:
            state, half_open_left = "HALF_OPEN", 2
        if tick >= 100:
            continue

        degraded = 20 <= tick < 80
        for route in ("checkout", "checkout", "catalog", "catalog"):
            if len(gw_running) >= 12:
                counts[route, "gw_503"] += 1
                continue
            if route == "catalog":
                gw_running.append((tick + 1, "catalog", False, False))
                continue
            call_loyalty = not use_breaker or state == "CLOSED"
            if use_breaker and state == "HALF_OPEN" and half_open_left > 0:
                call_loyalty, half_open_left = True, half_open_left - 1

            if not call_loyalty:
                counts["checkout", "fallback"] += 1
                gw_running.append((tick + 1, "checkout", False, False))
            elif degraded:
                counts["loyalty", "slow_call"] += 1
                counts["checkout", "fallback"] += int(use_breaker)
                gw_running.append((tick + (2 if use_breaker else 12), "checkout", True, True))
            else:
                counts["loyalty", "ok_call"] += 1
                gw_running.append((tick + 1, "checkout", True, False))

    assert not gw_running
    for route in ("checkout", "catalog"):
        assert counts[route, "ok"] + counts[route, "gw_503"] == 200
    print(f"use_breaker={use_breaker}", dict(counts))
    return counts

no_cb = simulate(False)
with_cb = simulate(True)
assert no_cb["catalog", "gw_503"] > 50 and no_cb["checkout", "gw_503"] > 50
assert with_cb["catalog", "ok"] == 200 and with_cb["catalog", "gw_503"] == 0
assert with_cb["checkout", "ok"] == 200 and with_cb["checkout", "fallback"] > 100
assert with_cb["loyalty", "slow_call"] < no_cb["loyalty", "slow_call"] // 3
print("PASS")
```

### Interpret the cascade

In the unprotected run, Catalog loses more than half of its 200 requests to `gw_503` even though Catalog never calls Loyalty Offers and finishes in a single tick. Checkout calls sit open for 12 ticks, occupying all 12 gateway slots until unrelated traffic cannot enter the platform.

In the protected run, both Catalog and Checkout complete all 200 requests with zero `503` responses. Equally important, slow calls reaching Loyalty Offers drop by roughly 80%, because an open breaker only probes Loyalty every 15 ticks instead of hammering it continuously. Notice also that `ok_call` is slightly below 80 after tick 80: the breaker finishes its current open cooldown before probing and returning to `CLOSED`, trading a few extra fallbacks for a controlled recovery.

## 7. Hands-on lab B — Build and verify a three-state circuit breaker

Save this separate script as `circuit_breaker.py` and run `python3 circuit_breaker.py`. It uses an explicit virtual timestamp instead of wall-clock sleeps so every state transition is deterministic and runs instantly.

```python
from collections import deque

class CircuitBreaker:
    def __init__(self, window_size=6, min_calls=4, fail_rate=0.5,
                 slow_ms=300, open_sec=20, half_open_probes=2):
        self.window = deque(maxlen=window_size)
        self.min_calls, self.fail_rate = min_calls, fail_rate
        self.slow_ms, self.open_sec = slow_ms, open_sec
        self.half_open_probes = half_open_probes
        self.state, self.opened_at = "CLOSED", None
        self.probes_left, self.probes_ok = 0, 0

    def allow(self, now):
        if self.state == "CLOSED":
            return True
        if self.state == "OPEN":
            if now - self.opened_at < self.open_sec:
                return False
            self.state, self.probes_left, self.probes_ok = "HALF_OPEN", self.half_open_probes, 0
        if self.probes_left > 0:
            self.probes_left -= 1
            return True
        return False

    def record(self, now, ok, latency_ms):
        if self.state == "OPEN":
            return
        bad = (not ok) or (latency_ms > self.slow_ms)
        if self.state == "HALF_OPEN":
            if bad:
                self.state, self.opened_at = "OPEN", now
            else:
                self.probes_ok += 1
                if self.probes_ok == self.half_open_probes:
                    self.state = "CLOSED"
                    self.window.clear()
            return
        self.window.append(bad)
        if len(self.window) >= self.min_calls and sum(self.window) / len(self.window) >= self.fail_rate:
            self.state, self.opened_at = "OPEN", now

cb = CircuitBreaker()
downstream_calls = 0

def call_loyalty(now, ok, latency_ms):
    global downstream_calls
    if not cb.allow(now):
        return "fallback"
    downstream_calls += 1
    cb.record(now, ok, latency_ms)
    return "offers" if ok and latency_ms <= cb.slow_ms else "fallback"

assert call_loyalty(1, False, 50) == "fallback" and call_loyalty(2, False, 50) == "fallback"
assert cb.state == "CLOSED"  # below min_calls

assert call_loyalty(3, True, 900) == "fallback" and call_loyalty(4, True, 850) == "fallback"
assert cb.state == "OPEN"    # slow HTTP 200s tripped the breaker
calls_at_open = downstream_calls

for t in range(5, 24):
    assert call_loyalty(t, True, 40) == "fallback"
assert downstream_calls == calls_at_open  # zero downstream traffic while open

assert cb.allow(24) is True and cb.state == "HALF_OPEN"
assert cb.allow(24) is True and cb.allow(24) is False  # only 2 probes admitted
cb.record(24, False, 1200)
assert cb.state == "OPEN"

assert call_loyalty(44, True, 35) == "offers" and cb.state == "HALF_OPEN"
assert call_loyalty(45, True, 40) == "offers" and cb.state == "CLOSED"
print("downstream_calls", downstream_calls, "final_state", cb.state)
print("PASS")
```

The test verifies five behaviors that frequently break in hand-rolled wrappers: quiet traffic below `min_calls` stays closed, slow `200` responses trip the breaker just like errors, an open breaker emits zero downstream calls, half-open mode caps concurrent probes strictly, and a failed probe immediately resets the cooldown window.

### Try three variations

1. **Ignore slow calls.** Change `bad = not ok` in `CircuitBreaker.record` and feed ten `200 OK` responses at 900 milliseconds. Observe that the breaker remains `CLOSED` while every caller pays the full timeout.
2. **Add a per-route gateway cap without a breaker.** In `cascade_sim.py`, limit `checkout` to at most 6 of the 12 gateway slots while keeping `use_breaker=False`. Verify that Catalog is protected while Checkout still suffers heavy `503`s and Loyalty still takes full load.
3. **Simulate 20 checkout pods probing together.** If 20 independent pods all open their breakers at `t=4` with the same fixed 20-second cooldown and `half_open_probes=3`, how many probes hit Loyalty at `t=24`? Add small random jitter to `open_sec` so pods do not probe in lockstep.

## 8. Five interview questions and model answers

### 1. A non-critical loyalty service slowed down and suddenly product search and login began returning 503. How can that happen?

I would trace shared resources upstream of the slow service. Even when search and login never call loyalty, they often share an API gateway, thread pool, connection pool or orchestrator node with checkout. When checkout holds those shared slots open waiting on loyalty, unrelated routes hit admission limits and fail at the edge.

### 2. Our circuit breaker only counts HTTP 5xx errors, yet a slow dependency still caused an outage. Why?

A degraded dependency often stops returning fast errors and instead returns HTTP 200 after several seconds. An error-only breaker treats those slow successes as healthy and stays closed while caller threads pile up. I would combine a strict per-call timeout with a slow-call-rate trigger in the breaker’s sliding window.

### 3. Should a Kubernetes readiness or liveness probe verify downstream microservices?

No. I would keep liveness strictly about whether the local process is wedged, and keep readiness focused on whether the instance can accept traffic—never on optional downstream dependencies. If every pod fails readiness when one downstream slows down, the orchestrator evicts healthy pods and amplifies the overload on the survivors.

### 4. How does half-open state protect recovery, and what goes wrong at high instance counts?

Half-open state lets a small number of probe requests test whether the downstream has recovered before sending full traffic back. Across dozens of caller instances that tripped at the same second, identical open durations can still create a synchronized probe wave. I would add jitter to the open cooldown and keep per-instance probe counts small.

### 5. What can a circuit breaker not prevent on its own?

A circuit breaker needs a minimum sample of slow or failing calls before it opens, so a sudden burst can still saturate a shared pool before the breaker trips. I would pair it with tight timeouts, per-dependency concurrency limits (bulkheads) and explicit product-approved fallbacks—and never invent a silent fallback for a hard dependency like payment authorization.

## 9. Closing the incident

At the next game day, the team injects a six-second delay into Loyalty Offers during peak simulated traffic. Within three seconds, Checkout’s circuit breaker trips to `OPEN`, shoppers see the static points notice, checkout latency stays under 130 milliseconds and Catalog shows zero errors.

Isolating the optional loyalty service stopped one slow leaf from taking down the storefront. The team then turns its attention to transient errors on the payment path, where every service in the call chain had already been configured to try again automatically after a brief failure.

**Next chapter — Retries Made the Outage Worse.** A twelve-second network blip clears on its own, yet automatic retries across three tiers keep the payment service pinned under seven times its normal load.

## Technical references

- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Martin Fowler — Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Resilience4j — CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker)
- [AWS Builders' Library — Avoiding fallback in distributed systems](https://aws.amazon.com/builders-library/avoiding-fallback-in-distributed-systems/)
- [Kubernetes — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
