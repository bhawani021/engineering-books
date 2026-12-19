# Chapter 26 — The Platform Failed During a Flash Sale

*Distributed Systems Through Production Failures · Part 6 — Scalability and Performance Failures*  
**Bhawani Shanker**

At 11:59:58 UTC on Friday, 120,000 shoppers sit on a countdown page waiting for 5,000 limited-edition headphones (`hp-9000`). On Wednesday the platform passed a thirty-minute load test at 10,000 requests per second with CPU below 35% across every tier.

At 12:00:00 UTC the countdown reaches zero. Within four seconds the checkout gateway returns HTTP 503 on nine out of ten requests, the order database exhausts all 400 pooled connections, and completed orders drop to four per second.

“We tested ten thousand requests per second for half an hour on Wednesday.”

“Wednesday was half an hour of steady catalog browsing across two thousand products. Today is eighty thousand checkouts in three seconds for one database row.”

This fictional incident examines why systems that pass flat-average load tests fail under synchronized burst demand. The measurements are synthetic. The labs use deterministic simulations to reproduce Little’s Law saturation under overload and to demonstrate how a virtual waiting room with admission control preserves throughput when offered load exceeds capacity by an order of magnitude.

## 1. Every tier passed its own test

The storefront runs behind an edge gateway feeding 40 checkout API pods (250 worker threads each, or 10,000 concurrent HTTP requests), 20 inventory-and-order pods (20 database connections each, totaling 400 connections), a primary PostgreSQL instance (`max_connections = 500`, 16 vCPUs) and an external payment processor enforcing a hard 300 requests-per-second quota with 180 ms median latency.

```mermaid
flowchart TD
    S[120k Shoppers] --> E[Edge gateway]
    E --> C[Checkout API 40 pods 10k threads]
    C --> I[Inventory and Order 20 pods 400 DB conns]
    I --> DB[(Primary Postgres 1 hot SKU row)]
    I --> P[Payment provider 300 req/s limit]
```

To reserve a headphone unit, the order service runs a transaction that acquires a row-level lock (`SELECT quantity FROM sku_inventory WHERE sku_id = 'hp-9000' FOR UPDATE`), decrements the count, inserts the order row and commits. Under ordinary load that transaction holds the row lock for 5 ms, giving a single-row serialization ceiling of:

\[
\lambda_{\text{row}} = \frac{1}{0.005\ \text{s}} = 200\ \text{orders/s}.
\]

### Apply Little’s Law across every tier

Little’s Law connects average concurrency \(L\), arrival rate \(\lambda\), and average time in the system \(W\):

\[
L = \lambda W.
\]

Wednesday’s load test replayed normal Tuesday traffic: 96% cached catalog browsing (9,600 req/s in 15 ms) and 4% checkout traffic (400 req/s distributed evenly across 2,000 SKUs, or 0.2 updates per second per SKU row). The test also pointed checkout at a mock payment stub that returned in 20 ms with no rate limit. At 400 checkouts/s and 100 ms end-to-end transaction time, steady-state concurrency was \(L = 400 \times 0.10 = 40\) connections—just 10% of the 400-connection pool.

Friday at 12:00:00 UTC changed every term in the equation at once. Synchronized countdown timers turned 120,000 viewers into roughly 40,000 checkout attempts per second over the first three seconds—100× the tested checkout rate—all targeting one inventory row (`hp-9000`).

| Tier | Sustainable ceiling | Wednesday load test | Friday 12:00:00 burst | Limiting factor |
|---|---:|---:|---:|---|
| Edge & Checkout API | 10,000 concurrent | 184 concurrent | 10,000+ queued | Thread saturation after DB stalls |
| DB connection pool | 400 connections | 40 active (10%) | 400/400 blocked | Waiting on single tuple lock |
| `sku_inventory` row lock | 200 commits/s | 0.2 commits/s/SKU | 40,000 req/s on 1 SKU | Narrowest hard bottleneck |
| Payment gateway | 300 req/s | Unlimited 20 ms stub | 429 rate-limited | Secondary bottleneck & retries |

Because the narrowest bottleneck in the chain is 200 orders/s, accepting 40,000 attempts/s exceeds service capacity by 200×. All 400 database connections fill in ten milliseconds. Once queue wait time crosses the 3-second client timeout, every connection spends its time waiting for a lock on behalf of a shopper who has already timed out and clicked **Buy Now** again.

## 2. Three seconds from countdown to collapse

### Incident timeline

| Time (UTC) | Evidence | Decision |
|---|---|---|
| 11:55:00 | 120,000 active sessions on static countdown page; DB CPU 9% | Confirm pre-scaled API fleet (40 pods) |
| 12:00:00 | Countdown hits zero; checkout ingress jumps from 40 to 42,800 req/s | Watch gateway and checkout dashboards |
| 12:00:02 | All 400 DB pool slots block on `Lock:tuple` for `hp-9000` | Check Postgres lock waits and slow queries |
| 12:00:04 | Checkout p99 reaches 3,000 ms timeout; HTTP 503 hits 89.4%; goodput drops to 4 orders/s | Halt autoscaler scale-up of order pods |
| 12:00:30 | Mobile and web clients retry failed checkouts, amplifying ingress by 3.4× | Prepare emergency gateway rate limit |
| 12:04:00 | Incident lead caps checkout ingress at 180 req/s with instant `429` shedding | Measure goodput and lock-wait latency |
| 12:04:15 | Lock wait drops from 2,980 ms to 35 ms; completed orders rebound to 176/s | Keep admission cap active until stock reaches zero |
| 12:04:45 | Remaining 4,688 units sell out cleanly; regular storefront traffic recovers | Audit order counts against inventory ledger |

At 12:00:04 UTC the platform exhibits classic congestion collapse—backend utilization is maxed out while useful output approaches zero:

```text
# 12:00:04 UTC — Checkout gateway & PostgreSQL telemetry
gateway_ingress_rps=42800     gateway_active_conns=10000    http_503_pct=89.4
orders_completed_per_sec=4    # 2% of the 200/s sustainable row ceiling
pg_pool_used=400/400          pg_wait_event="Lock:tuple"    waiting_sessions=396
pg_lock_wait_p99_ms=2980      client_timeout_ms=3000
payment_http_429_pct=64.0     client_retry_multiplier=3.4x
```

### Why autoscaling made nothing better

The autoscaler detected 95% checkout thread utilization at 12:00:05 and began launching 20 more order pods. Even ignoring the 120-second container startup lag—forty times longer than the three-second collapse—adding order pods only opens more database connections (`+400` slots) fighting over the exact same `hp-9000` row lock. Scaling a stateless tier in front of a single-row bottleneck deepens the queue and lengthens lock wait times.

## 3. Mechanics and structured investigation

An unprotected queue turns excess demand into wasted work.

```mermaid
flowchart TD
    T[Synchronized countdown hits zero] --> B[40k req/s hit checkout]
    B --> L[Single row serializes at 200/s]
    L --> W[All 400 DB connections queue on tuple lock]
    W --> O[Wait exceeds 3s client timeout]
    O --> A[DB commits or rolls back abandoned requests]
    O --> R[Browsers and apps retry]
    R --> B
    A --> G[Goodput collapses to 4 orders/s]
```

### Step 1 — Find the narrowest bottleneck in the critical path

End-to-end throughput cannot exceed the slowest serial stage in the request path. Engineers map every tier’s maximum sustainable throughput and concurrency ceiling using Little’s Law:

- At a target processing time \(W = 0.22\ \text{s}\) (5 ms DB lock + 180 ms payment + 35 ms overhead) and a bottleneck throughput \(\lambda_{\max} = 200\ \text{req/s}\), the optimal number of concurrent in-flight checkouts is \(L = 200 \times 0.22 = 44\) requests.
- Holding 400 concurrent database sessions does not double throughput; it merely forces 356 sessions to wait in line while holding memory, locks and open sockets.

### Step 2 — Audit why Wednesday’s load test missed Friday’s failure

A load test only proves that the system survives the specific workload you simulated. Comparing Wednesday’s script against Friday’s traffic exposes five systematic blind spots:

| Test dimension | Wednesday synthetic test | Friday production flash sale | Blind spot created |
|---|---|---|---|
| Arrival profile | Gradual 10-minute ramp to flat 10k req/s | Synchronized step burst at 12:00:00 | Hidden queue explosion and autoscaler lag |
| Endpoint mix | 96% cached browse, 4% checkout | 98% checkout submissions | Tested CDN/Redis instead of Order DB |
| Key distribution | Uniform across 2,000 SKUs | 100% concentrated on `hp-9000` | Missed single-row lock serialization |
| External services | 20 ms unlimited payment mock | 180 ms payment API with 300 req/s cap | Missed 429s and long-held transactions |
| Generator model | Closed loop (slowed down when latency rose) | Open loop (independent human clicks + retries) | Masked unbounded queue growth under stall |

### Step 3 — Separate useful work from wasted work

Inspecting slow transaction traces from 12:00:04 reveals two compounding bugs. First, 94% of queries that finally acquired the `hp-9000` lock had already exceeded the client’s 3-second deadline—meaning the database did real locking and WAL work for shoppers who had already received a 503 error. Second, the checkout service initiated the external 180 ms payment RPC *inside* an open database transaction on an earlier retry path, stretching lock hold time by more than an order of magnitude whenever payment latency spiked.

## 4. Stabilize the sale and restore goodput

At 12:04:00 UTC the incident lead deploys an edge token-bucket admission policy at the gateway: admit at most 180 checkout requests per second (90% of the measured 200/s bottleneck ceiling) with a maximum in-flight concurrency cap of 50, and immediately reject excess requests at the edge with HTTP `429 Too Many Requests`, a `Retry-After` header and a client directive to disable automatic retries.

Within fifteen seconds:
- Active database connections drop from 400/400 to 38/400.
- Checkout latency falls from 3,000 ms timeouts to 215 ms p95.
- Completed orders jump from 4/s to 176/s—a 44× recovery in goodput achieved strictly by rejecting excess traffic early.

| Admission state | Shopper experience | Backend work consumed |
|---|---|---|
| Token granted, stock > 0 | Checkout completes in ~215 ms | Bounded DB + payment call |
| Over ingress budget (shed) | Clear busy/waiting screen, no auto-retry | Zero DB or payment load |
| Inventory counter reaches zero | Immediate “Sold Out” response at edge | Zero DB or payment load |

Operations verifies three business invariants after the remaining 4,688 units sell out at 12:04:45 UTC: total confirmed orders equal exactly 5,000 (zero overselling), zero customers were charged without a confirmed order, and non-sale storefront checkouts experienced normal conversion once the DB pool cleared.

## 5. Permanent architectural design

Surviving a scheduled flash sale requires shaping demand at the outermost boundary, removing single-row database contention and testing the exact failure shape before launch.

```mermaid
flowchart TD
    S[120k Shoppers] --> W[Edge Virtual Waiting Room]
    W -->|Sold out flag| SO[Instant Sold Out 0 DB load]
    W -->|Signed token at 450/s| G[Checkout Gateway Concurrency Cap]
    G --> R[(Sharded Redis Stock Buckets)]
    R -->|Reserved 5 min TTL| Q[Bounded Checkout Worker Pool]
    R -->|0 left| SO
    Q --> P[Payment API]
    P --> DB[(Order Ledger DB)]
```

1. **Virtual waiting room with signed admission tokens.** Buffer synchronized arrivals on a lightweight static edge tier before the countdown. At 12:00:00, assign queued shoppers a position (FIFO or randomized fair draw to neutralize bots) and mint short-lived cryptographic admission tokens at the platform’s measured sustainable checkout rate.
2. **Fast stock gating and sharded inventory buckets.** Pre-load the 5,000 units into an atomic edge/Redis stock gate split across 20 inventory buckets of 250 units each (eliminating single-row serialization). Once all buckets reach zero, flip an edge sold-out flag so the remaining 115,000 shoppers get an immediate answer without ever touching Postgres.
3. **Never hold a database lock across network I/O.** Reserve inventory with a short TTL before calling the payment provider, execute payment outside any DB transaction, and finalize the order asynchronously with idempotency keys—returning expired or failed reservations back to the stock buckets.
4. **Tiered Little’s Law budgets and deadline propagation.** Size every queue and pool explicitly from \(L = \lambda W\), propagate remaining caller deadlines downstream, and drop queued tasks whose deadline has already expired before they acquire a database connection.
5. **Realistic spike and contention load testing.** Run open-loop step-spike tests with 95% checkout mix targeting a single hot SKU against a payment test double enforcing real rate limits and tail latencies.

| Mechanism | What it protects | Failure mode to test |
|---|---|---|
| Virtual waiting room | Protects entire origin from synchronized spikes | Token replay, clock skew and bot hoarding |
| Edge token-bucket shedding | Preserves goodput under unexpected overload | Shedding legitimate payment callbacks on the same route |
| Sharded inventory buckets | Removes single-row DB lock contention | Fragmented last units when 19 buckets are empty and 1 has stock |
| Reservation TTL outside DB lock | Keeps DB locks under 5 ms regardless of payment lag | Payment succeeds right as reservation TTL expires |
| Open-loop spike load test | Exposes queue collapse and retry storms pre-launch | Testing with mocked unlimited external APIs |

## 6. Hands-on lab A — Little’s Law saturation and congestion collapse

Save this script as `flash_sale_collapse.py` and run it with Python 3. It simulates a 10-second window (in 10 ms ticks) of a checkout backend with a hard 200 req/s bottleneck (2 completions per tick) and a 1,000 ms client timeout. During the first 5 seconds, a flash sale offers 2,000 req/s (10× capacity), and timed-out clients retry once. Compare an unprotected FIFO queue against a Little’s Law bounded queue (`max_queue = 60`, keeping wait time well under 1,000 ms).

```python
from collections import deque

def simulate(admission_limit: int | None):
    cap_per_tick = 2          # 200 req/s across 10 ms ticks
    timeout_ticks = 100       # 1,000 ms client timeout
    queue = deque()           # stores (arrival_tick, retries_left)
    pending_retries = []      # (retry_tick, retries_left)
    useful_orders = 0
    wasted_db_work = 0
    shed_at_edge = 0

    for tick in range(1000):  # 10 seconds total
        # New flash-sale burst: 20 arrivals/tick (2,000 req/s) for first 5s
        arrivals = [(tick, 1)] * (20 if tick < 500 else 0)
        due_retries = [r for r in pending_retries if r[0] == tick]
        pending_retries = [r for r in pending_retries if r[0] > tick]
        for _, retries_left in due_retries:
            arrivals.append((tick, retries_left))

        for req in arrivals:
            if admission_limit is not None and len(queue) >= admission_limit:
                shed_at_edge += 1
            else:
                queue.append(req)

        # Process up to cap_per_tick from FIFO queue
        for _ in range(min(cap_per_tick, len(queue))):
            arrived, retries_left = queue.popleft()
            wait = tick - arrived
            if wait <= timeout_ticks:
                useful_orders += 1
            else:
                # DB did the work, but caller already timed out
                wasted_db_work += 1
                if retries_left > 0 and tick < 950:
                    pending_retries.append((tick + 5, retries_left - 1))

    return useful_orders, wasted_db_work, shed_at_edge

unprotected = simulate(admission_limit=None)
bounded = simulate(admission_limit=60)  # L = 200 req/s * 0.30 s budget

print("unprotected -> useful:", unprotected[0], "wasted_db:", unprotected[1], "shed:", unprotected[2])
print("bounded(60) -> useful:", bounded[0], "wasted_db:", bounded[1], "shed:", bounded[2])

assert unprotected[0] < 300            # Congestion collapse: <15% of capacity
assert unprotected[1] > 1_700          # >85% of DB work wasted on dead requests
assert bounded[0] >= 1_000             # Full 200 req/s sustained during 5s burst
assert bounded[1] == 0                 # Zero wasted DB transactions
print("PASS")
```

### Interpret the result

Without admission control, the backend executes 2,000 database transactions at 100% utilization yet delivers fewer than 300 useful orders—over 85% of its lock capacity is burned on shoppers who already timed out. Sizing the queue by Little’s Law (`60` slots for a 300 ms max wait at 200 req/s) rejects excess traffic cheaply at the edge, eliminates wasted database work entirely, and delivers more than four times as many successful orders during the burst.

### Try three variations

1. Raise `admission_limit` from `60` to `250` (a 1.25-second queue). Observe the exact cliff where queue wait crosses the 1-second timeout and useful goodput collapses.
2. Add a deadline check *inside* the worker (`if tick - arrived > timeout_ticks: continue` without consuming a DB slot) and compare how fast the queue drains once the burst ends at `t = 5 s`.
3. Increase `retries_left` from `1` to `3` in the unprotected run and watch how retries keep the database saturated long after the initial burst stops.

## 7. Hands-on lab B — Virtual waiting room with stock-aware fast rejection

Save this script as `waiting_room.py` and run it with Python 3. It simulates 20,000 shoppers clicking **Buy Now** over a 2-second countdown burst for 500 headphones, backed by a checkout service sustaining 200 req/s (`2` tokens per 10 ms tick). Five percent of payment attempts fail and release their reserved unit back to stock. Once confirmed sales reach 500, the waiting room closes instantly with zero additional database calls.

```python
from collections import deque

def run_flash_sale(total_shoppers: int = 20_000, initial_stock: int = 500):
    waiting_room = deque()
    available_stock = initial_stock
    reserved_in_flight = []  # (finish_tick, will_succeed)
    confirmed_sales = 0
    payment_failures = 0
    sold_out_at_edge = 0
    db_checkout_calls = 0
    peak_in_flight = 0
    tokens_per_tick = 2      # 200 req/s sustainable checkout rate

    for tick in range(500):  # up to 5 seconds
        # 20,000 shoppers arrive across first 200 ticks (2 seconds)
        if tick < 200:
            batch = total_shoppers // 200
            if confirmed_sales == initial_stock:
                sold_out_at_edge += batch
            else:
                for i in range(batch):
                    waiting_room.append(tick * batch + i)

        # Complete payments finishing on this tick (200 ms = 20 ticks later)
        still_running = []
        for finish_tick, ok in reserved_in_flight:
            if finish_tick == tick:
                if ok:
                    confirmed_sales += 1
                else:
                    payment_failures += 1
                    available_stock += 1  # Return unit on failed payment
            else:
                still_running.append((finish_tick, ok))
        reserved_in_flight = still_running

        # Close waiting room immediately when all units are confirmed sold
        if confirmed_sales == initial_stock and waiting_room:
            sold_out_at_edge += len(waiting_room)
            waiting_room.clear()

        # Issue up to tokens_per_tick admissions while stock remains
        issued = 0
        while issued < tokens_per_tick and waiting_room and available_stock > 0:
            shopper_id = waiting_room.popleft()
            available_stock -= 1
            db_checkout_calls += 1
            # Deterministic 5% payment failure rate
            ok = (shopper_id % 20) != 0
            reserved_in_flight.append((tick + 20, ok))
            issued += 1

        peak_in_flight = max(peak_in_flight, len(reserved_in_flight))

    return {
        "confirmed": confirmed_sales,
        "failed_payments": payment_failures,
        "sold_out_edge": sold_out_at_edge,
        "db_calls": db_checkout_calls,
        "peak_in_flight": peak_in_flight,
    }

result = run_flash_sale()
print(result)

assert result["confirmed"] == 500                          # Exact stock sold, zero oversell
assert result["db_calls"] < 550                            # <3% of shoppers ever touch DB
assert result["peak_in_flight"] <= 42                      # Matches Little's Law (200 * 0.2s)
assert (result["confirmed"] + result["failed_payments"]
        + result["sold_out_edge"]) == 20_000               # Every shopper gets an outcome
print("PASS")
```

### Interpret the result

All 500 units sell without a single oversell, peak backend concurrency stays pinned at 40 in-flight transactions (matching Little’s Law: \(200\ \text{req/s} \times 0.20\ \text{s} = 40\)), and fewer than 550 checkout calls ever reach the database—protecting the origin from more than 97% of the synchronized burst while giving all 20,000 shoppers a clean outcome.

### Try three variations

1. Increase payment processing time from 20 ticks (`200 ms`) to 80 ticks (`800 ms`) without changing `tokens_per_tick`. Check `peak_in_flight` and verify it scales linearly with latency exactly as Little’s Law predicts (`160`).
2. Add a second shopper tier that skips the waiting room and hits `db_checkout_calls` directly. Verify how unprotected backdoor endpoints defeat edge admission control.
3. Change the waiting room from FIFO (`popleft`) to a seeded random draw at `t = 0` and verify fairness when thousands of bots arrive in the first millisecond.

## 8. Five interview questions and model answers

### 1. Our load test ran at 10,000 req/s for 30 minutes with 35% CPU. Why did the platform crash at 12:00:00 during the flash sale?

A flat-average test measures a different failure regime than a synchronized flash sale. I would compare five dimensions between the test and production: arrival shape (steady ramp vs step burst), endpoint mix (cached reads vs writes), key skew (thousands of SKUs vs one hot row), mocked external rate limits and open- versus closed-loop load generation. Passing a browsing test says almost nothing about single-row checkout contention.

### 2. How do you use Little’s Law to size connection pools and admission limits across tiers?

I would first measure the narrowest sustainable throughput \(\lambda_{\max}\) and healthy end-to-end processing time \(W\) under realistic contention, then compute optimal concurrency \(L = \lambda_{\max} W\). I would size concurrency caps and queues just above \(L\) to absorb minor jitter while shedding excess traffic at the edge before queue wait time approaches the client timeout.

### 3. Why did adding more checkout application pods make the flash sale worse instead of better?

When the bottleneck is a single-row lock in Postgres or a fixed external payment quota, horizontal scaling of stateless API pods adds zero throughput. Instead, each new pod opens more database connections and queues more work in front of the same lock, driving up lock-wait latency, memory overhead and timeout-induced retries. I would throttle ingress at the bottleneck ceiling instead of scaling stateless tiers blindly.

### 4. When should you shed load with HTTP 429 versus place shoppers into a virtual waiting room?

I would use instant load shedding (`429`) for machine-to-machine APIs, unexpected traffic spikes and degraded dependencies where callers should back off or fail fast. For scheduled high-demand consumer launches where shoppers will otherwise hammer refresh, I would place a lightweight virtual waiting room at the edge to absorb the burst, pace admissions to backend capacity and return an instant sold-out message once inventory hits zero.

### 5. How do you prevent overselling 5,000 items without turning a single database row lock into a 200 req/s bottleneck?

I would split the inventory across `N` sharded buckets (for example, 20 buckets of 250 units) or gate reservations through an atomic in-memory/Redis counter with a short reservation TTL, routing callers away from empty buckets. I would never hold a database row lock across a payment network call, and I would enforce final order uniqueness and stock accounting with idempotent writes and reconciliation.

## 9. Closing the incident

At the next month’s product drop, 140,000 shoppers queue in the edge waiting room. Signed admission tokens feed the checkout tier at 450 requests per second across twenty sharded inventory buckets, peak database pool usage stays below 110 of 400 connections, and all 5,000 units sell out in twelve seconds with zero 503 errors and no impact on ordinary shoppers.

The platform now handles extreme volume bursts cleanly. A week later, however, a quiet corporate treasury portal with plenty of spare capacity starts drawing complaints during an ordinary morning.

**Next chapter — API Latency Increased from 100 ms to 10 Seconds.** Median API latency is 100 ms and storage p99 stays under 80 ms—yet one in every fifty list pages leaves a reviewer staring at a spinner for ten seconds.

## Technical references

- [Amazon Builders’ Library — Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [AWS Solutions — Virtual Waiting Room on AWS](https://aws.amazon.com/solutions/implementations/virtual-waiting-room-on-aws/)
- [Grafana k6 — Load Testing Types (Spike, Stress and Soak)](https://grafana.com/docs/k6/latest/testing-guides/test-types/)
