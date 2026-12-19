# Chapter 12 — Retries Made the Outage Worse

*Distributed Systems Through Production Failures · Part 3 — Microservices Failures*  
**Bhawani Shanker**

At 14:22, a top-of-rack network switch flaps and cuts off the payment ledger database for twelve seconds.

At 14:22:12, the switch fails over cleanly. Link counters stop climbing, routing converges and the database accepts connections again. Every network dashboard returns to green.

At 14:24, 92% of customer checkouts are still failing. The database engineer opens the query chart expecting a quiet afternoon and sees traffic running at seven times normal Friday volume—arriving in sharp, synchronized bursts every single second like a heartbeat. Shopper traffic at the edge has not changed.

How did a twelve-second network glitch turn into a twenty-minute outage after the network was already fixed?

This fictional incident follows the checkout platform from the previous chapter through an afternoon payment outage. The request rates, delays and pool sizes are illustrative. The two labs simulate a self-sustaining retry storm and measure collision waves under different backoff strategies. **Retries turn a brief dip into a self-sustaining outage whenever every layer retries in lockstep without a shared budget.**

## 1. Three polite clients, one drowned service

After isolating optional checkout hints in the previous quarter, three separate engineering teams hardened their own hops on the payment path against brief network blips. Each team picked a retry count that looked modest in isolation and shipped it independently.

```mermaid
flowchart TD
    M[Mobile and web clients: up to 3 attempts] --> G[Edge gateway: up to 3 attempts]
    G --> K[Checkout service: up to 4 attempts]
    K --> P[Payment service: 450 req/s capacity]
    P --> D[(Payment ledger DB)]
```

The mobile app retries `5xx` responses and timeouts twice with a fixed 1,000 ms pause. The edge gateway retries `502`, `503` and `504` responses twice with a fixed 500 ms pause. Checkout retries any HTTP error or socket timeout three times with a fixed 1,000 ms pause. None of the three layers propagates a retry count or checks the remaining request deadline.

During ordinary trading, 200 shoppers per second submit payment requests. Payment Service is provisioned for 450 requests per second—more than double peak load—and keeps average latency near 45 milliseconds.

### Multiply the attempts across tiers

Retries do not add across a call chain. They multiply.

| Tier | Configured retries | Attempts per incoming call | Cumulative worst-case per click | Timeout-bounded attempts per click |
|---|---:|---:|---:|---:|
| Mobile / web client | 2 | 3 | 3 | 3 |
| Edge gateway | 2 | 3 | 9 | 6 |
| Checkout service | 3 | 4 | 36 | 9 |

Even when outer client timeouts cut off the theoretical 36-attempt worst case around nine attempts, 200 shoppers per second still produce roughly 1,800 payment requests per second—four times the service’s 450 req/s ceiling. The system has two stable states at the exact same customer traffic: a healthy state at 200 req/s, and a collapsed overload state where failed requests generate enough retries to keep every future second overloaded.

## 2. The glitch that ended at 14:22 and the outage that ran until 14:43

The trigger lasts twelve seconds. The recovery takes twenty-one minutes.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 14:22:00 | Top-of-rack switch link flaps; Payment DB unreachable | Network team confirms automated failover in progress |
| 14:22:02 | Payment returns `503`; Checkout, Gateway and clients begin retrying | Automated retry timers align on 500 ms and 1,000 ms intervals |
| 14:22:12 | Switch failover completes; Payment DB is reachable again | Expect error rates to clear within seconds |
| 14:22:15 | Payment ingress spikes to 1,520 req/s in 1 s waves; DB pool saturates | Page payments and checkout on-call engineers |
| 14:26:00 | On-call doubles Payment Service pods from 8 to 16 | DB connection contention worsens; error rate stays near 90% |
| 14:31:00 | Engineer compares edge checkouts (210/s) with Payment calls (1,580/s) | Inspect retry headers and error codes in Payment logs |
| 14:35:00 | Incident lead disables retries at Edge Gateway and Checkout | Shed 50% of excess checkout load at edge for two minutes |
| 14:37:00 | Payment ingress drops to 215 req/s; p95 latency falls from 3.2 s to 48 ms | Confirm DB pool wait time returns to zero |
| 14:43:00 | Edge load shedding lifted; storefront checkout fully restored | Begin reconciliation for timed-out payment attempts |

Doubling the stateless Payment pods at 14:26 made the outage worse, not better. Each new pod opened its own database connection pool, increasing lock and connection contention on the ledger database while doing nothing to reduce incoming retry traffic. Meanwhile, an older mobile build that omitted idempotency keys on retries created duplicate authorization attempts that finance had to audit after recovery.

### Synchronized waves in the payment logs

```text
14:28:01.004  payment  order=O-9182 attempt=2 status=503 wait_pool_ms=1498
14:28:01.007  payment  order=O-9182 attempt=3 status=503 wait_pool_ms=1501
14:28:01.011  payment  order=O-9195 attempt=2 status=422 reason=insufficient_funds
14:28:02.006  payment  order=O-9182 attempt=4 status=503 wait_pool_ms=1499
14:28:02.012  payment  order=O-9195 attempt=3 status=422 reason=insufficient_funds
```

Two defects jump out of five log lines. First, timestamps cluster tightly right after `.000` of every second: callers that failed together wait the same fixed interval and strike together on the next second boundary. Second, `order=O-9195` failed with `422 insufficient_funds`—a deterministic business rejection that will never succeed on retry—yet Checkout’s broad error filter retried it three more times anyway.

## 3. Why recovery failed after the network healed

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Edge gateway
    participant K as Checkout
    participant P as Payment service
    C->>G: POST /pay (t=0.0s)
    G->>K: Forward
    K->>P: Attempt 1 (switch down)
    P-->>K: 503
    Note over K: Fixed 1.0s wait
    K->>P: Attempt 2 (t=1.0s, pool saturated)
    P-->>K: 503
    K-->>G: 503 after retries
    Note over G: Fixed 0.5s wait
    G->>K: Gateway retry (triggers 4 more Checkout attempts)
    Note over C: Client times out and retries entire chain
```

### Step 1 — Measure the amplification ratio

When a downstream stays overloaded after its underlying fault clears, compare ingress traffic at the customer edge against request volume arriving at the struggling tier.

| Metric | Healthy (14:20) | During storm (14:28) |
|---|---:|---:|
| Edge checkout submissions | 205 req/s | 210 req/s |
| Payment Service received calls | 205 req/s | 1,580 req/s |
| Amplification ratio | 1.0x | 7.5x |
| Share of traffic that are retries | 0.1% | 86.7% |
| Payment DB pool wait p95 | 2 ms | 1,500 ms |
| Checkout success rate | 99.8% | 8.4% |

Customer demand barely moved (+2.4%). Nearly 87% of the traffic drowning Payment Service was self-inflicted. This is a **metastable failure**: a transient trigger pushed the system past a tipping point, and internal retry feedback kept it trapped in the failed state even after the trigger vanished.

### Step 2 — Inspect the timing shape

Fixed delays keep cohorts of failed callers locked in step. Surprisingly, switching from a fixed 1,000 ms delay to deterministic exponential backoff (`500 ms`, `1,000 ms`, `2,000 ms`, `4,000 ms`) does not break that synchronization. Every request that failed during the same 100-millisecond switch flap still waits `500 ms` together, fails together, waits `1,000 ms` together and strikes the database in the exact same instant. Exponential backoff stretches the gap *between* waves; only **jitter** breaks up the wave itself.

### Step 3 — Audit what is being retried

Not every error should trigger a retry. The team classifies every failure returned by Payment Service into three explicit categories.

| Response or failure | Retry automatically? | Required handling |
|---|---|---|
| `400`, `401`, `403`, `404`, `422` | Never | Return error immediately; retrying deterministic rejections wastes capacity |
| `429`, `503` with `Retry-After` | Only within retry budget | Honor server `Retry-After` delay when within the caller’s remaining deadline |
| `500`, `502`, `504`, reset or read timeout | Only if idempotent | Attach a stable `Idempotency-Key`; server may have committed before the timeout |

Retrying a non-idempotent charge after a read timeout risks double-charging the customer. Retrying `422 insufficient_funds` wastes scarce database connections during an outage for an outcome that cannot change.

## 4. Break the self-sustaining loop

### Cut amplification before adding servers

At 14:35, the incident lead flips runtime flags to disable retries in both Edge Gateway and Checkout. Within seconds, Payment Service ingress falls from 1,580 req/s toward the natural user rate of 210 req/s. Adding more application instances while amplification remained active had only widened the funnel into an already saturated database.

### Drain the backlog with temporary load shedding

Because browsers and mobile apps still had active retry loops, the gateway temporarily sheds 50% of incoming checkout attempts with `503 Service Unavailable` and a `Retry-After: 10` header for two minutes. Dropping offered load well below capacity lets the database connection pool drain to zero queue depth. Once latency stabilizes below 60 milliseconds, the team lifts load shedding smoothly without triggering a new wave.

### Reconcile ambiguous attempts

After recovery, the payments team compares Payment Service ledger records against Checkout order states for the 14:22–14:37 window. Orders sent with a stable `Idempotency-Key` deduplicated cleanly at the ledger. The team identifies 14 duplicate authorizations from the legacy mobile build, voids the duplicates automatically and blocks that client version from retrying payments without a key.

## 5. Design bounded, decorrelated retries

Permanent protection requires four rules working together: retry in one place, spread attempts with exponential backoff and jitter, cap fleet-wide retry volume with a retry budget and enforce the end-to-end deadline.

```mermaid
flowchart TD
    E[Downstream error or timeout] --> R{Retryable and idempotent?}
    R -->|No| F[Return error immediately]
    R -->|Yes| D{Enough request deadline left?}
    D -->|No| F
    D -->|Yes| B{Retry budget token available?}
    B -->|No| F
    B -->|Yes| J[Sleep capped exponential backoff + full jitter]
    J --> S[Send retry with same Idempotency-Key]
```

### Retry at one layer only

Edge Gateway stops retrying Checkout entirely. Checkout becomes the single owner of payment retries, because Checkout understands the business contract, generates the `Idempotency-Key` and knows the remaining request deadline. Mobile clients only show an explicit “Try again” prompt for ambiguous payment outcomes, reusing the same order idempotency key so a shopper clicking twice cannot double-charge.

### Add full or decorrelated jitter to exponential backoff

Given base delay $b$, maximum cap $M$ and zero-indexed retry attempt $n$, three common schedules behave very differently under synchronized failure:

- **Deterministic exponential:** $d = \min(M, b \cdot 2^n)$. Increases total wait time, yet synchronized callers still collide in identical spikes.
- **Full jitter:** $d = \text{random}(0, \min(M, b \cdot 2^n))$. Spreads each retry uniformly across the interval, cutting peak instantaneous arrival rate sharply while reducing average wait time.
- **Decorrelated jitter:** $d = \min(M, \text{random}(b, 3 \cdot d_{\text{prev}}))$. Lets each client’s delay wander independently of the shared attempt index, flattening spikes further at the cost of a wider tail duration.

### Enforce a client-side retry budget

Even with full jitter, if 100% of calls fail and every caller retries twice, total traffic still triples. A **retry budget** caps retries as a small fraction of normal traffic—typically 10% to 20%—using a token bucket inside each caller instance.

Each normal request deposits `0.1` tokens into the bucket up to a small burst ceiling (such as 10 tokens). Each retry withdraws `1.0` token. During rare isolated blips, the bucket has plenty of tokens and retries mask the error transparently. During a real outage, the bucket empties within seconds and callers fail fast, capping total amplification at roughly 1.1x instead of 3x or 10x.

### Honor server backpressure and request deadlines

When Payment Service is shedding load, it returns `503 Service Unavailable` or `429 Too Many Requests` with an explicit `Retry-After` delay—or a custom header signaling that the caller should not retry at all. Checkout parses that hint and compares it against the remaining end-to-end deadline propagated from the edge gateway.

If a shopper’s request has 600 milliseconds remaining and the computed backoff (or `Retry-After` value) is 900 milliseconds, Checkout skips the sleep and returns an immediate failure. Waiting past the caller’s deadline only generates orphaned work for a user who has already disconnected.

### Compare retry controls

| Control | Peak spike height | Total load during outage | What it misses on its own |
|---|---|---|---|
| Fixed-delay retries | Very high (synchronized) | Multiplies by attempts per tier | Causes thundering herds and metastable collapse |
| Deterministic exponential backoff | Still very high (synchronized) | Still multiplies by attempts | Does not break up cohorts that failed together |
| Exponential backoff + full jitter | Low (spread across window) | Still multiplies by attempts | Can still overwhelm a downed service at 3x normal load |
| Single-layer + full jitter + 10% retry budget | Low | Capped near 1.1x normal load | Still needs idempotency keys and deadline propagation |

## 6. Hands-on lab A — Reproduce a metastable retry storm and stop it with a budget

Save the following script as `retry_storm.py` and run `python3 retry_storm.py`. Payment Service has healthy capacity `20` requests per tick and normal customer traffic is `12` fresh checkouts per tick (60% utilization). A five-tick switch outage drops capacity to `0` from tick 10 to tick 14, then restores full capacity (`20`) at tick 15.

In `naive` mode, nested retries across gateway and checkout cause each failed attempt (up to attempt 3) to spawn two immediate next-tick attempts with no budget. In `budgeted` mode, only one layer retries using capped exponential backoff with jitter and a 10% token-bucket retry budget.

```python
from collections import Counter, defaultdict
import random

def run(mode):
    rng = random.Random(42)
    cap = 20
    new_per_tick = 12
    pending = defaultdict(list)
    counts = Counter()
    tokens = 5.0
    max_tokens = 10.0

    for tick in range(80):
        for _ in range(new_per_tick):
            pending[tick].append((1, False))

        batch = pending.pop(tick, [])
        offered = len(batch)
        effective_cap = 0 if 10 <= tick < 15 else cap

        rng.shuffle(batch)
        succeeded = batch[:effective_cap]
        failed = batch[effective_cap:]

        if tick >= 20:
            counts["post_offered"] += offered
            counts["post_ok"] += len(succeeded)
            counts["post_fail"] += len(failed)

        for _, is_retry in succeeded:
            counts["total_ok"] += 1
            if mode == "budgeted" and not is_retry:
                tokens = min(max_tokens, tokens + 0.1)

        for attempt, _ in failed:
            counts["total_fail"] += 1
            if mode == "naive":
                if attempt < 4:
                    pending[tick + 1].append((attempt + 1, True))
                    pending[tick + 1].append((attempt + 1, True))
                    counts["retries_sent"] += 2
            else:
                if attempt < 3 and tokens >= 1.0:
                    tokens -= 1.0
                    delay = rng.randint(1, min(8, 2 ** attempt))
                    pending[tick + delay].append((attempt + 1, True))
                    counts["retries_sent"] += 1

    post_rate = counts["post_ok"] / counts["post_offered"]
    print(f"mode={mode:8s} post_offered={counts['post_offered']} "
          f"post_ok={counts['post_ok']} post_fail={counts['post_fail']} "
          f"retries={counts['retries_sent']} post_ok_rate={post_rate:.2f}")
    return counts, post_rate

naive, naive_rate = run("naive")
budgeted, budgeted_rate = run("budgeted")
assert naive["post_fail"] > 500 and naive_rate < 0.65
assert budgeted["post_fail"] == 0 and budgeted_rate == 1.0
assert budgeted["retries_sent"] < naive["retries_sent"] // 10
print("PASS")
```

### Interpret the recovery gap

In the `naive` run, the five-tick blip ends at tick 15, yet across ticks 20–79 the service remains permanently trapped in overload. Only a small fraction of offered requests succeed because every overflow failure generates more retries than the service’s spare headroom can absorb.

In the `budgeted` run, the token bucket spends its modest reserve during the blip and then stops amplifying load. As soon as capacity returns at tick 15, offered traffic stays well under `20` per tick and the service achieves a 100% post-recovery success rate with zero manual intervention.

## 7. Hands-on lab B — Measure collision waves with and without jitter

Save this second script as `backoff_jitter.py` and run `python3 backoff_jitter.py`. It models 200 clients failing simultaneously at `t = 0` and performing up to four retries with `base_ms = 500` and `cap_ms = 8000`. Arrivals are counted in 100-millisecond server capacity buckets.

```python
from collections import Counter
import random

def simulate(strategy, clients=200, max_retries=4, base_ms=500, cap_ms=8000):
    rng = random.Random(7)
    buckets = Counter()
    max_t = 0.0
    for _ in range(clients):
        t = 0.0
        prev_delay = base_ms
        for attempt in range(max_retries):
            exp_cap = min(cap_ms, base_ms * (2 ** attempt))
            if strategy == "fixed":
                delay = base_ms
            elif strategy == "exp_no_jitter":
                delay = exp_cap
            elif strategy == "full_jitter":
                delay = rng.uniform(0, exp_cap)
            elif strategy == "decorrelated":
                delay = min(cap_ms, rng.uniform(base_ms, prev_delay * 3))
            else:
                raise ValueError(strategy)
            prev_delay = delay
            t += delay
            buckets[int(t // 100)] += 1
            max_t = max(max_t, t)
    peak = max(buckets.values())
    print(f"{strategy:14s} peak_per_100ms={peak:3d} "
          f"total_retries={sum(buckets.values())} span_ms={int(max_t)}")
    return peak, buckets

fixed_peak, _ = simulate("fixed")
exp_peak, _ = simulate("exp_no_jitter")
full_peak, _ = simulate("full_jitter")
decorr_peak, _ = simulate("decorrelated")

assert fixed_peak == 200
assert exp_peak == 200
assert full_peak < exp_peak // 2
assert decorr_peak < exp_peak // 2
print("PASS")
```

Notice the crucial result: `exp_no_jitter` stretches the total span from 2,000 ms to 7,500 ms, yet its peak bucket is still `200`—identical to fixed-delay retries. Adding `full_jitter` slashes the peak arrival rate by more than three times while finishing sooner on average. `decorrelated` pushes the peak lower still, at the trade-off of a longer overall span that must remain bounded by the caller’s deadline.

### Try three variations

1. **Shrink `base_ms` to match the bucket size.** Change `base_ms` from `500` to `100` in `backoff_jitter.py` and run it again. Observe how `full_jitter` can spike *above* 200 in the first bucket because all attempt-0 retries plus part of attempt-1 land inside the same 100 ms window. Explain why `base_ms` must exceed the server’s contention window.
2. **Test equal jitter.** Add a fifth strategy `equal_jitter` using `exp_cap / 2 + rng.uniform(0, exp_cap / 2)`. Compare its peak per 100 ms and total span against `full_jitter`.
3. **Add a single-tick outage without amplification.** In `retry_storm.py`, change `naive` to spawn only 1 retry per failure (single-layer) while keeping `new_per_tick = 12` and `cap = 20`, then raise `new_per_tick` to `16`. Find the utilization threshold where even single-layer unbudgeted retries fail to recover.

## 8. Five interview questions and model answers

### 1. The database recovered ten minutes ago, yet error rates are still near 90%. What would you check first?

I would compare customer request volume at the edge against request volume arriving at the overloaded tier to measure the amplification ratio. If downstream traffic is several times higher than ingress traffic and retries dominate the logs, the system is trapped in a metastable retry storm. I would disable intermediate retries and briefly shed load to let queues drain before scaling pods.

### 2. Does exponential backoff without jitter prevent a thundering herd?

No. When hundreds of clients fail during the same brief outage, deterministic exponential backoff makes every client wait the exact same `500 ms`, `1,000 ms` and `2,000 ms` intervals. It puts more quiet time between spikes, but each spike still arrives simultaneously. I would always combine exponential backoff with full or decorrelated jitter.

### 3. Both the API gateway and the checkout service have retry policies. Is that safer than retrying in one place?

No—independent retry policies multiply rather than add. Three attempts at the gateway multiplied by four attempts in checkout turn one user click into twelve downstream calls, easily overwhelming a service that only had a brief blip. I would retry at a single layer that owns the idempotency contract and propagate the remaining request deadline.

### 4. How does a retry budget work, and how is it different from a per-request retry limit?

A per-request limit (such as “max 2 retries”) still triples total traffic if every request is failing at once. A retry budget tracks retries across the caller instance—for example, allowing retries equal to at most 10% of normal traffic via a token bucket. I would use a retry budget alongside a small per-request cap so rare blips succeed while major outages fail fast.

### 5. A payment authorization call times out after two seconds. Should the caller retry it automatically?

Only if the request carries a stable idempotency key enforced atomically by the payment ledger and enough request deadline remains. A client timeout is ambiguous: the payment service may have committed the charge just before the response was lost. Without server-side idempotency, an automatic retry risks double-charging the customer.

## 9. Closing the incident

At the next game day, the team drops network traffic to the payment ledger for twelve seconds under full peak load. Checkout’s retry budget caps amplification at 1.1x normal traffic, full jitter flattens the brief retry wave, and payment latency returns to 45 milliseconds less than three seconds after the link restores.

Taming automatic retries stopped services from amplifying errors into storms. It did not protect a shared server when a downstream dependency stopped failing fast and simply grew slow. In the next incident, one sluggish lookup quietly occupies every worker thread until unrelated requests never even start.

**Next chapter — A Slow Dependency Exhausted All Application Threads.** A slow merchant directory stalls a shared worker pool so even unrelated receipt downloads time out at the gateway.

## Technical references

- [AWS Architecture Blog — Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [AWS Builders' Library — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Envoy Proxy — Circuit breaking and retry budgets](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)
- [RFC 9110 — HTTP Semantics: Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods)
