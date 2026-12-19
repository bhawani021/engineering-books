# Chapter 10 — Practice 2 — Design a Distributed Rate Limiter

*System Design Interview Preparation: From Zero to Offer · Part 3 — Starter Practice Examples (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 10 of 60 · Practice 2 of 50 (Level 1 — Starter) · Previously: Practice 1 — URL Shortener · Now: Distributed Rate Limiter · Next: Key-Value Store  
> **One-sentence big idea:** Place a lightweight Redis-backed gatekeeper at the API gateway using atomic Lua scripts so no abusive client can overwhelm downstream services.

A rate limiter acts like a club bouncer standing in front of your APIs. It checks how many requests a user, IP, or API key has made recently, lets good traffic inside, and politely turns away excess traffic with HTTP `429 Too Many Requests`. Almost every real system—Stripe, GitHub, Cloudflare—relies on one, which is why interviewers love asking it.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

Before picking an algorithm, pin down where the limiter lives and what happens when it breaks.

### Functional Requirements
1. **Enforce configurable rules:** Limit requests by `user_id`, `api_key`, or `IP` (e.g., 100 requests/minute per user, or 10 login attempts/hour per IP).
2. **Clear client feedback:** Return HTTP `429 Too Many Requests` with helpful headers (`X-RateLimit-Remaining`, `Retry-After`).
3. **Flexible rules per endpoint:** `/login` needs a much tighter limit than `/products`.
4. **Dynamic rule updates:** Operators can change limits without restarting servers.

### Non-Functional Requirements
- **Ultra-low latency:** The check runs on *every* API request, so it must add **< 5 ms** overhead.
- **Distributed accuracy:** Requests from the same user hit different gateway servers; limits must be enforced globally across the fleet.
- **High fault tolerance (fail-open vs. fail-closed):** If the rate limiter store crashes, decide whether to allow traffic through (fail-open) so normal users are not blocked.
- **Low memory footprint:** Millions of active keys must fit cheaply in RAM.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Assume a medium-large SaaS API platform handling 10 million daily active users.

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Total API Traffic (avg)** | 10M users × 50 req/day ÷ 86,400 | **~6,000 req/sec** |
| **Peak API Traffic (10x)** | 6,000 × 10 | **~60,000 req/sec** |
| **Active Keys in 1-Min Window** | ~1M active users/keys at once | **1,000,000 keys** |
| **Memory per Key (Token Bucket)** | Key (40 B) + 2 numbers (16 B) + overhead (~64 B) | **~120 bytes/key** |
| **Total Redis Memory** | 1M keys × 120 bytes | **~120 MB RAM** |
| **Redis Cluster Capacity** | 1 Redis node ≈ 100k ops/sec | **1–3 shards** |

Notice how tiny the memory footprint is! One million active rate-limit buckets take only ~120 MB of RAM. The real bottleneck is never disk storage—it is **network round-trips and atomic concurrency** under 60,000+ requests per second.

---

## Step 3 (D): APIs, Data Model & High-Level Design (Minutes 10–25)

### Where Does the Rate Limiter Live?

Put it in the **API Gateway** (middleware layer) rather than inside every microservice. That gives you one place to enforce rules, update configs, and stop DDoS floods before they touch business services.

### Rule Config Format & HTTP Response Headers

Rules live in a config store (like etcd, Consul, or DB) and are cached in memory on each API Gateway:

```json
{
  "domain": "public-api",
  "rules": [
    { "path": "/v1/login", "key": "ip", "limit": 5, "window_sec": 60 },
    { "path": "/v1/orders", "key": "user_id", "limit": 100, "window_sec": 60 }
  ]
}
```

Every response—allowed or rejected—returns standard rate-limit headers:

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1734620460
Retry-After: 18
```

### High-Level Architecture

```mermaid
flowchart LR
    Client["Client / Mobile App"] --> GW["API Gateway + Rate Limiter Middleware"]
    Config["Rule Config Service (etcd / DB)"] -.->|"Poll / Watch"| GW
    GW -->|"Atomic Lua Script"| Redis["Redis Cluster (Counters & Buckets)"]
    GW -->|"Allowed"| Svc["Backend Microservices"]
    GW -.->|"Rejected (429)"| Client
```

**Request flow:** A request hits the API Gateway. The gateway looks up the matching rule in local memory (0.01 ms), builds a Redis key like `rl:orders:user_42`, and runs a single **atomic Lua script** on Redis. If Redis returns `allowed = 1`, the gateway forwards the request to the backend. If `allowed = 0`, it immediately returns `429` with `Retry-After`.

### Detailed Database & Storage Schema Design

A distributed rate limiter splits cleanly into two storage layers: a **durable Control Plane** (PostgreSQL / etcd) for rule definitions and audit history, and an **ultra-fast Data Plane** (Redis Cluster) for live counters and token buckets.

#### Control-Plane Entity-Relationship Diagram

```mermaid
erDiagram
    TENANTS ||--o{ RATE_LIMIT_RULES : "configures"
    RATE_LIMIT_RULES ||--o{ RULE_REVISIONS : "audits"
    RATE_LIMIT_RULES ||--o{ THROTTLE_AUDIT_LOGS : "triggers"

    TENANTS {
        bigint tenant_id PK
        varchar name
        varchar billing_tier
        timestamp created_at
    }
    RATE_LIMIT_RULES {
        bigint rule_id PK
        bigint tenant_id FK
        varchar endpoint_pattern
        varchar key_type
        varchar algorithm
        int max_requests
        int window_sec
        int burst_capacity
        varchar failure_mode
        boolean is_active
        int version
        timestamp updated_at
    }
    RULE_REVISIONS {
        bigint revision_id PK
        bigint rule_id FK
        int version
        jsonb rule_snapshot
        varchar changed_by
        timestamp changed_at
    }
    THROTTLE_AUDIT_LOGS {
        bigint event_id PK
        bigint rule_id FK
        varchar subject_hash
        varchar action_taken
        timestamp occurred_at
    }
```

#### Control-Plane SQL DDL (PostgreSQL)

```sql
CREATE TABLE tenants (
    tenant_id     BIGINT PRIMARY KEY,
    name          VARCHAR(120) NOT NULL,
    billing_tier  VARCHAR(24)  NOT NULL DEFAULT 'free', -- free, pro, enterprise
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE rate_limit_rules (
    rule_id           BIGINT PRIMARY KEY,
    tenant_id         BIGINT       NOT NULL REFERENCES tenants(tenant_id),
    endpoint_pattern  VARCHAR(255) NOT NULL,               -- e.g. '/v1/login' or '/v1/orders/*'
    key_type          VARCHAR(24)  NOT NULL,               -- 'user_id', 'api_key', 'ip'
    algorithm         VARCHAR(32)  NOT NULL DEFAULT 'token_bucket',
    max_requests      INTEGER      NOT NULL CHECK (max_requests > 0),
    window_sec        INTEGER      NOT NULL CHECK (window_sec > 0),
    burst_capacity    INTEGER      NOT NULL CHECK (burst_capacity >= max_requests),
    failure_mode      VARCHAR(16)  NOT NULL DEFAULT 'fail_open', -- fail_open, fail_closed
    is_active         BOOLEAN      NOT NULL DEFAULT TRUE,
    version           INTEGER      NOT NULL DEFAULT 1,
    updated_at        TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_tenant_route_key UNIQUE (tenant_id, endpoint_pattern, key_type)
);

-- Fast incremental polling by API Gateways ("give me active rules changed since T")
CREATE INDEX idx_rules_active_sync
    ON rate_limit_rules (is_active, updated_at DESC)
    WHERE is_active = TRUE;

CREATE TABLE rule_revisions (
    revision_id    BIGINT PRIMARY KEY,
    rule_id        BIGINT       NOT NULL REFERENCES rate_limit_rules(rule_id),
    version        INTEGER      NOT NULL,
    rule_snapshot  JSONB        NOT NULL,
    changed_by     VARCHAR(120) NOT NULL,
    changed_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (rule_id, version)
);
```

#### Data-Plane Redis Key Patterns & Sharding

| Algorithm / Purpose | Redis Key Pattern | Data Type & Fields | TTL | Sharding & Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | `rl:tb:{rule_id}:{subject}` | `HASH` `{tokens: float, last_ms: int}` | `2 × (burst / refill_rate)` | Sharded by hash of full key; 1 Lua `EVALSHA` reads, refills, decrements, and sets TTL in **1 RTT** |
| **Sliding Window Counter** | `rl:swc:<rule_id>:{<subject>}:<win_id>` | `STRING` (integer counter) | `2 × window_sec` | Redis Cluster hash tag `{<subject>}` keeps current & previous window keys on the **same shard slot** so Lua can read both atomically |
| **Rule Snapshot Sync** | `rl:config:etag` | `STRING` (monotonic version) | No TTL | Gateways check 1 tiny key every 5s and only reload rules when the version bumps |

### UML Design

#### Rate Limiter Core Class Diagram

```mermaid
classDiagram
    class ApiGatewayMiddleware {
        -RuleCache ruleCache
        -RateLimiterEngine limiter
        -LocalFallbackLimiter fallback
        +handleRequest(httpReq) HttpResponse
        -attachHeaders(resp, decision) void
    }

    class RuleCache {
        -Map rulesByPattern
        -long configVersion
        +matchRule(tenantId, path) RateLimitRule
        +refreshFromControlPlane() void
    }

    class RateLimitRule {
        +long ruleId
        +string endpointPattern
        +string keyType
        +string algorithm
        +int maxRequests
        +int windowSec
        +int burstCapacity
        +string failureMode
    }

    class RateLimiterEngine {
        <<interface>>
        +evaluate(rule, subjectKey, cost) RateLimitDecision
    }

    class RedisTokenBucketLimiter {
        -RedisClusterClient redis
        -string luaScriptSha
        +evaluate(rule, subjectKey, cost) RateLimitDecision
    }

    class RedisSlidingWindowLimiter {
        -RedisClusterClient redis
        -string luaScriptSha
        +evaluate(rule, subjectKey, cost) RateLimitDecision
    }

    class LocalFallbackLimiter {
        -Map localBuckets
        +evaluateFallback(rule, subjectKey) RateLimitDecision
    }

    class RateLimitDecision {
        +bool allowed
        +int limit
        +int remaining
        +long resetEpochSec
        +int retryAfterSec
    }

    ApiGatewayMiddleware --> RuleCache : matches rule
    ApiGatewayMiddleware --> RateLimiterEngine : checks quota
    ApiGatewayMiddleware --> LocalFallbackLimiter : timeout fallback
    RuleCache "1" --> "*" RateLimitRule : caches
    RedisTokenBucketLimiter ..|> RateLimiterEngine
    RedisSlidingWindowLimiter ..|> RateLimiterEngine
    RateLimiterEngine --> RateLimitDecision : returns
```

#### Critical Path Sequence Diagram (Gateway Request Check + Redis Timeout Fallback)

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway Middleware
    participant RC as Local RuleCache
    participant R as Redis Cluster (Lua)
    participant FB as LocalFallbackLimiter
    participant BE as Backend Service

    C->>GW: POST /v1/orders (Bearer token)
    GW->>RC: matchRule(tenantId, "/v1/orders")
    RC-->>GW: RateLimitRule(limit=100/60s, fail_open)
    GW->>R: EVALSHA token_bucket_sha key=rl:tb:42:user_7 cost=1
    alt Redis Responds (< 2 ms) & Allowed
        R-->>GW: [allowed=1, remaining=87, reset=1734620460]
        GW->>BE: Forward Request
        BE-->>GW: 200 OK
        GW-->>C: 200 OK + X-RateLimit-Remaining: 87
    else Redis Responds & Quota Exceeded
        R-->>GW: [allowed=0, remaining=0, retry_after=18]
        GW-->>C: 429 Too Many Requests + Retry-After: 18
    else Redis Timeout (> 5 ms) or Cluster Error
        alt rule.failureMode == fail_closed (e.g. /v1/login)
            GW-->>C: 503 Service Unavailable (Fail-Closed)
        else rule.failureMode == fail_open
            GW->>FB: evaluateFallback(rule, "user_7")
            FB-->>GW: Decision (local safety cap)
            GW->>BE: Forward Request (if under local cap)
            BE-->>GW: 200 OK
            GW-->>C: 200 OK (degraded mode metric emitted)
        end
    end
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Comparing the 4 Core Rate-Limiting Algorithms

Interviewers almost always ask you to compare these four algorithms clearly. Know their exact edge cases!

| Algorithm | Plain-English Idea | Memory | Burst Handling | Main Weakness |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | A bucket holds up to `B` tokens and refills at `R` tokens/sec. Each request spends 1 token. | Very low (2 numbers) | Allows controlled bursts up to `B` | Tuning both bucket size and refill rate takes care |
| **Leaky Bucket** | Requests enter a fixed-size FIFO queue and drip out at a strict steady rate. | Low (queue) | Smooths bursts completely | Bursts queue up and add latency; new requests drop if queue is full |
| **Fixed Window Counter** | Divide time into fixed slots (e.g., `12:00–12:01`) and increment a counter per slot. | Tiny (1 integer) | Poor at edges | **Boundary burst bug:** 100 req at `12:00:59` + 100 req at `12:01:01` = 200 req in 2 seconds! |
| **Sliding Window Log / Counter** | **Log:** store every timestamp. **Counter:** weighted average of current + previous window. | Log: High; Counter: Very low (2 ints) | Smooth & accurate | Counter is a tiny approximation (~0.003% error in Cloudflare's tests) |

**Winning interview pick:** Recommend **Token Bucket** for most user-facing APIs (Stripe and AWS use it because real users naturally burst slightly), or **Sliding Window Counter** when you need strict per-minute caps without the fixed-window boundary spike.

### 2. Race Conditions & Why Atomic Lua Scripts Matter

Never do a naive `GET` followed by a `SET` from the API Gateway. If two concurrent requests arrive at the same millisecond for `user_42`, both read `tokens = 1`, both think they are allowed, and both write `tokens = 0`. You just leaked extra traffic.

```mermaid
sequenceDiagram
    participant G1 as Gateway 1
    participant G2 as Gateway 2
    participant R as Redis (Single-Threaded)
    Note over G1,R: BAD (Non-Atomic GET + SET)
    G1->>R: GET tokens -> 1
    G2->>R: GET tokens -> 1
    G1->>R: SET tokens 0 (Allows!)
    G2->>R: SET tokens 0 (Allows too - BUG!)
    Note over G1,R: GOOD (Atomic Lua Script)
    G1->>R: EVALSHA token_bucket_lua -> 1 (Allowed)
    G2->>R: EVALSHA token_bucket_lua -> 0 (Blocked 429)
```

Redis executes a Lua script **atomically** in its single-threaded command loop. Reading the last timestamp, computing refilled tokens, decrementing by 1, and setting a TTL all happen as one indivisible step—with **one** network round-trip instead of three.

### 3. Fail-Open vs. Fail-Closed

What if the Redis cluster goes down or times out after 5 ms?
- **Fail-Open (allow traffic):** Used for general APIs (e-commerce browse, social feeds). Blocking 100% of paying customers because Redis hiccupped is worse than temporarily letting a few heavy users through. Always add a local per-gateway fallback cap so a dead Redis never causes a total meltdown.
- **Fail-Closed (block traffic):** Used for high-risk endpoints like `/login`, password resets, or money transfers where security beats availability.

### 4. Multi-Region Synchronization Trade-Offs

Suppose your gateways run in both US-East and EU-West. You cannot wait 80 ms to talk to a single Redis across the ocean on every request.
- **Option A — Sticky routing + local Redis (Best for most):** Route a user consistently to their nearest region via GeoDNS; each region enforces the limit locally.
- **Option B — Local quota + async gossip/sync:** Each region maintains its own Redis and asynchronously syncs deltas every 500 ms (or splits the user's quota 50/50 across regions). Accepting slight eventual consistency keeps latency under 2 ms.

---

## Easy way to remember this

- **Where:** API Gateway middleware + Redis, never inside every microservice.
- **Which algorithm:** **Token Bucket** for friendly bursts; **Sliding Window Counter** to kill the fixed-window edge spike.
- **How to stay accurate:** Always wrap read-modify-write inside one **Redis Lua script** to prevent race conditions.
- **How to survive failure:** **Fail-open** with a local fallback limit for normal APIs; **fail-closed** for auth/payments.

---

## Hands-On Labs

### Lab A — Token Bucket vs. Sliding Window Counter Prototype

Run this Python 3 prototype to see both algorithms handle bursts, refills, and `Retry-After` calculations cleanly.

```python
import math
import time


class TokenBucketLimiter:
    def __init__(self, capacity: int, refill_per_sec: float):
        self.capacity = capacity
        self.refill_per_sec = refill_per_sec
        self.buckets = {}  # key -> (tokens, last_ts)

    def allow(self, key: str, now: float = None) -> tuple[bool, int, float]:
        now = now if now is not None else time.monotonic()
        tokens, last_ts = self.buckets.get(key, (float(self.capacity), now))
        elapsed = max(0.0, now - last_ts)
        tokens = min(float(self.capacity), tokens + elapsed * self.refill_per_sec)

        if tokens >= 1.0:
            tokens -= 1.0
            self.buckets[key] = (tokens, now)
            return True, int(tokens), 0.0

        self.buckets[key] = (tokens, now)
        retry_after = (1.0 - tokens) / self.refill_per_sec
        return False, 0, round(retry_after, 3)


class SlidingWindowCounterLimiter:
    def __init__(self, limit: int, window_sec: float):
        self.limit = limit
        self.window_sec = window_sec
        self.counts = {}  # (key, window_id) -> count

    def allow(self, key: str, now: float) -> tuple[bool, int]:
        win_id = int(now // self.window_sec)
        elapsed_ratio = (now % self.window_sec) / self.window_sec
        prev_count = self.counts.get((key, win_id - 1), 0)
        curr_count = self.counts.get((key, win_id), 0)

        estimated = prev_count * (1.0 - elapsed_ratio) + curr_count
        if estimated + 1 > self.limit:
            return False, 0

        self.counts[(key, win_id)] = curr_count + 1
        remaining = max(0, self.limit - math.ceil(estimated + 1))
        return True, remaining


if __name__ == "__main__":
    tb = TokenBucketLimiter(capacity=3, refill_per_sec=1.0)
    t0 = 100.0
    assert [tb.allow("u1", t0)[0] for _ in range(4)] == [True, True, True, False]
    allowed, rem, retry = tb.allow("u1", t0)
    assert not allowed and retry == 1.0
    # After 1.0 sec, 1 token refills
    assert tb.allow("u1", t0 + 1.0)[0] is True

    # Sliding Window Counter stops the classic fixed-window boundary burst
    sw = SlidingWindowCounterLimiter(limit=4, window_sec=60.0)
    for _ in range(4):
        assert sw.allow("u1", 59.0)[0] is True
    # 1 second into the next minute: prev window still has ~98.3% weight!
    assert sw.allow("u1", 60.0)[0] is False
    assert sw.allow("u1", 76.0)[0] is True  # After 25%+ elapsed, weight drops <= 3.0
    print("Lab A: TokenBucket & SlidingWindowCounter -> PASS")
```

### Lab B — Concurrency Race Condition Proof & Atomic Fix

Watch an unsynchronized check-then-update leak requests under 20 threads, then prove an atomic lock (like Redis Lua) enforces the exact limit.

```python
import threading
import time


class UnsafeLimiter:
    def __init__(self, limit: int):
        self.remaining = limit

    def allow(self) -> bool:
        if self.remaining > 0:
            time.sleep(0.002)  # Simulates network RTT between GET and SET
            self.remaining -= 1
            return True
        return False


class AtomicLimiter:
    """Mimics single-threaded Redis Lua script execution."""
    def __init__(self, limit: int):
        self.remaining = limit
        self._lock = threading.Lock()

    def allow(self) -> bool:
        with self._lock:
            if self.remaining > 0:
                self.remaining -= 1
                return True
            return False


def fire_burst(limiter, n_threads: int) -> int:
    results = []
    barrier = threading.Barrier(n_threads)

    def worker():
        barrier.wait()
        if limiter.allow():
            results.append(1)

    threads = [threading.Thread(target=worker) for _ in range(n_threads)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    return len(results)


if __name__ == "__main__":
    unsafe_allowed = fire_burst(UnsafeLimiter(limit=5), n_threads=20)
    atomic_allowed = fire_burst(AtomicLimiter(limit=5), n_threads=20)

    assert unsafe_allowed > 5, "Expected race condition leak in UnsafeLimiter"
    assert atomic_allowed == 5, f"Expected exact 5, got {atomic_allowed}"
    print(f"Lab B: unsafe_allowed={unsafe_allowed} (leaked), atomic_allowed={atomic_allowed} -> PASS")
```

### 3 Quick Interview Variations
1. **Weighted / cost-based rate limiting:** Expensive GraphQL or AI endpoints cost 10 tokens while simple `GET` calls cost 1 token—Token Bucket handles this by deducting `cost` instead of `1`.
2. **Tiered billing quotas (Free vs. Enterprise):** Pass the customer's tier from their JWT token so the gateway picks the matching rule without an extra DB lookup.
3. **Soft vs. Hard limits (Shadow mode):** Before turning on a strict limit, run it in shadow mode—log would-be `429`s to metrics without blocking users so you do not break paying integrations.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: Why use Redis instead of keeping counters in each API Gateway's local memory?**  
   **A:** Local memory breaks as soon as you run more than one gateway behind a load balancer. With 10 gateways, a limit of 100/min turns into ~1,000/min unless you use sticky sessions (which still fail when gateways scale up or restart). Shared Redis gives one global truth.

2. **Q: If every request hits Redis, won't Redis become a single point of failure or latency bottleneck?**  
   **A:** Shard Redis by key hash (`user_id` or `IP`) so traffic spreads linearly across nodes, and use pipelining/connection pooling to keep RTT under 1 ms. For ultra-high-volume keys (e.g., 10,000 req/sec per tenant), gateways can lease small local batches of 50 tokens from Redis every few milliseconds.

3. **Q: How do you stop a user from exhausting memory by attacking you from millions of spoofed IPs?**  
   **A:** Always attach a short TTL (equal to the rate-limit window) to every Redis key so idle keys expire automatically, and configure Redis with `maxmemory-policy allkeys-lru`. Also put a network-edge WAF/CDN (like Cloudflare) ahead of your gateway for L3/L4 DDoS floods.

4. **Q: What is the difference between rate limiting and throttling/load shedding?**  
   **A:** Rate limiting protects fairness per client (`user_id` or `IP`) based on rules. Load shedding protects the *server* as a whole when CPU or queue depth gets dangerously high, dropping low-priority traffic even if individual users are under their quota. Production gateways use both.

5. **Q: How should a well-behaved client react when it receives `429`?**  
   **A:** It should honor the `Retry-After` header if present, and otherwise use **exponential backoff with jitter** so thousands of blocked clients do not retry at the exact same second (the thundering herd problem).

---

## 30-second chapter cheat sheet

- **Placement:** API Gateway middleware backed by a sharded Redis cluster.
- **Best default algorithms:** **Token Bucket** (allows clean bursts) or **Sliding Window Counter** (low memory, no fixed-window edge bug).
- **Concurrency fix:** Single **Redis Lua script** makes read-refill-decrement atomic in 1 RTT.
- **HTTP contract:** Return `429 Too Many Requests` + `X-RateLimit-Remaining` + `Retry-After`.
- **Resilience:** Fail-open (+ local fallback cap) for normal APIs; fail-closed for login/payments.

**Next chapter — Practice 3 — Design a Key-Value Store (DynamoDB / Redis-style).**

---

## Technical References

1. [RFC 6585 — Additional HTTP Status Codes: 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585#section-4)
2. [Stripe Engineering — Scaling Your API with Rate Limiters](https://stripe.com/blog/rate-limiters)
3. [Cloudflare Blog — How We Built Rate Limiting Capable of Scaling to Millions of Domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
4. [Redis Documentation — Rate Limiting with Redis & Lua](https://redis.io/glossary/rate-limiting/)
