# Chapter 9 — Practice 1 — Design a URL Shortener (TinyURL / Bitly)

*System Design Interview Preparation: From Zero to Offer · Part 3 — Starter Practice Examples (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 9 of 60 · Practice 1 of 50 (Level 1 — Starter) · Previously: Part 2 — Core Building Blocks · Now: URL Shortener · Next: Distributed Rate Limiter  
> **One-sentence big idea:** Turn a long URL into a tiny Base62 key backed by a fast read-through cache, because shortening happens rarely while redirecting happens a hundred times more often.

Every system design book starts with a URL shortener for one simple reason. It is small enough to finish in 45 minutes, yet rich enough to test hashing, caching, database scaling, and HTTP semantics. Follow the **R-E-D-S** clock below and you will sound calm and senior from minute one.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

Never jump straight into drawing boxes. Spend five minutes asking sharp questions to lock down the scope.

### Functional Requirements
1. **Shorten a URL:** Given a long URL, return a short, unique alias like `https://sho.rt/aB9x2K1`.
2. **Redirect a URL:** When a user visits the short URL, redirect them to the original long URL.
3. **Custom aliases (optional):** Users may pick a custom slug like `https://sho.rt/my-book` if it is still free.
4. **Link expiration:** Links can expire after a default time (say 5 years) or a custom TTL set by the user.
5. **Basic click analytics (nice to have):** Count how many times each short link was clicked.

### Non-Functional Requirements
- **Read-heavy workload:** Expect a **100:1 read-to-write ratio**. Redirects dominate traffic.
- **High availability:** If the redirect service goes down, every shared link on the internet breaks. Aim for **99.99% uptime**.
- **Low latency:** Redirects must resolve in **< 20 ms** at p99 so users barely feel the hop.
- **Unpredictable short codes:** Competitors should not easily guess how many links you create per day by incrementing IDs.
- **Scale target:** 100 million new short URLs created per month.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Keep the numbers round so you can calculate them aloud without a calculator. Remember: 1 month ≈ 2.5 million seconds (30 × 86,400 ≈ 2.59M).

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Write QPS (avg)** | 100M / 2.5M sec | **~40 writes/sec** |
| **Write QPS (peak 3x)** | 40 × 3 | **~120 writes/sec** |
| **Read QPS (avg, 100:1)** | 40 × 100 | **~4,000 reads/sec** |
| **Read QPS (peak 3x)** | 4,000 × 3 | **~12,000 reads/sec** |
| **5-Year Total URLs** | 100M × 12 × 5 | **6 billion URLs** |
| **Storage (5 years)** | 6B × 500 bytes/row | **~3 TB** |
| **Cache Size (20% daily hot)** | 4,000 × 86,400 × 0.2 × 500 B | **~35 GB RAM** |
| **Short Code Length (Base62)** | 62^7 ≈ 3.5 trillion | **7 characters** |

Look at what this math immediately tells us. First, 7 Base62 characters (`a-z`, `A-Z`, `0-9`) give us 3.5 trillion unique codes—more than 500× what we need for 5 years. Second, 35 GB of hot links easily fits in a small Redis cluster. Third, 3 TB of data fits on a single modern sharded NoSQL or PostgreSQL setup.

---

## Step 3 (D): APIs, Data Model & High-Level Design (Minutes 10–25)

### REST APIs

```http
POST /api/v1/urls
Body: { "long_url": "https://example.com/very/long/path", "custom_alias": "launch", "expires_at": "2028-01-01T00:00:00Z" }
201 Created -> { "short_url": "https://sho.rt/launch", "short_code": "launch" }

GET /{short_code}
302 Found
Location: https://example.com/very/long/path
```

### Detailed Database & Storage Schema Design

A URL shortener looks simple, yet separating **write-path durability**, **read-path caching**, **pre-generated key leasing**, and **click analytics** keeps every tier fast and cleanly scaled.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ URLS : "creates"
    URLS ||--o{ CLICK_DAILY_AGG : "accumulates"
    KEY_BATCHES }o--|| URLS : "supplies codes for"

    USERS {
        bigint user_id PK
        varchar email UK
        varchar plan_tier
        timestamp created_at
    }
    URLS {
        varchar short_code PK
        text long_url
        bigint user_id FK
        boolean is_custom
        boolean is_active
        timestamp created_at
        timestamp expires_at
    }
    KEY_BATCHES {
        bigint batch_id PK
        bigint range_start UK
        bigint range_end
        varchar leased_by_node
        varchar status
        timestamp leased_at
    }
    CLICK_DAILY_AGG {
        varchar short_code PK
        date click_date PK
        char country_code PK
        bigint click_count
        timestamp updated_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `short_code` for `urls`)

```sql
CREATE TABLE users (
    user_id     BIGINT PRIMARY KEY,
    email       VARCHAR(255) NOT NULL UNIQUE,
    plan_tier   VARCHAR(20)  NOT NULL DEFAULT 'free',
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE urls (
    short_code  VARCHAR(16)  PRIMARY KEY,
    long_url    TEXT         NOT NULL,
    user_id     BIGINT       REFERENCES users(user_id),
    is_custom   BOOLEAN      NOT NULL DEFAULT FALSE,
    is_active   BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    expires_at  TIMESTAMPTZ  NULL,
    CONSTRAINT chk_long_url_len CHECK (char_length(long_url) BETWEEN 10 AND 4096)
);

-- Supports user dashboard: "show my most recently created links"
CREATE INDEX idx_urls_user_created
    ON urls (user_id, created_at DESC)
    WHERE user_id IS NOT NULL;

-- Partial index keeps expiry cleanup job fast without scanning permanent links
CREATE INDEX idx_urls_expires_at
    ON urls (expires_at)
    WHERE expires_at IS NOT NULL AND is_active = TRUE;

CREATE TABLE key_batches (
    batch_id        BIGINT PRIMARY KEY,
    range_start     BIGINT       NOT NULL UNIQUE,
    range_end       BIGINT       NOT NULL,
    leased_by_node  VARCHAR(64)  NULL,
    status          VARCHAR(16)  NOT NULL DEFAULT 'AVAILABLE', -- AVAILABLE, LEASED, EXHAUSTED
    leased_at       TIMESTAMPTZ  NULL
);

CREATE INDEX idx_key_batches_status
    ON key_batches (status, batch_id)
    WHERE status = 'AVAILABLE';

CREATE TABLE click_daily_agg (
    short_code    VARCHAR(16) NOT NULL REFERENCES urls(short_code),
    click_date    DATE        NOT NULL,
    country_code  CHAR(2)     NOT NULL DEFAULT 'ZZ',
    click_count   BIGINT      NOT NULL DEFAULT 0,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (short_code, click_date, country_code)
);
```

#### Redis & Sharding Key Patterns

| Store / Tier | Key / Partition Pattern | Stored Value | TTL / Eviction | Why This Pattern Wins |
| :--- | :--- | :--- | :--- | :--- |
| **Redis (Hot Redirects)** | `url:{short_code}` | JSON / Hash `{long_url, expires_at, is_active}` | `min(24h, remaining_ttl)` + `allkeys-lru` | `O(1)` lookup on the 99% read path; auto-evicts cold links |
| **Redis (Negative Cache)** | `url:miss:{short_code}` | `"1"` | `60s` | Stops bots brute-forcing random codes from hitting DB |
| **Redis (Abuse Limit)** | `rl:shorten:{user_or_ip}` | Integer counter | `60s` | Protects `POST /api/v1/urls` from spam floods |
| **Primary DB Sharding** | Shard key = `hash(short_code)` | Full `urls` row | Permanent / purged past `expires_at` | Every `GET /{short_code}` hits exactly **1 shard** with zero scatter-gather |

### High-Level Architecture

```mermaid
flowchart LR
    Client["Browser / Client"] --> LB["Load Balancer"]
    LB --> ReadSvc["Redirect Service (Stateless)"]
    LB --> WriteSvc["Shorten Service (Stateless)"]
    ReadSvc --> Cache["Redis Cluster (Hot URLs)"]
    ReadSvc --> DB["Sharded DB (urls table)"]
    WriteSvc --> KGS["ID / Key Generator"]
    WriteSvc --> DB
    ReadSvc -.-> Queue["Kafka (Click Events)"]
    Queue -.-> Analytics["Analytics Worker"]
```

**Write flow:** The client sends a `POST /api/v1/urls`. The Shorten Service validates the URL, grabs a unique 7-char key from the Key Generator, saves `(short_code, long_url)` to the database, and returns the short URL.

**Read flow:** The client requests `GET /aB9x2K1`. The Redirect Service checks Redis first. On a cache hit (~90%+ of requests), it returns HTTP `302` immediately. On a cache miss, it reads the database, populates Redis with a TTL, emits an async click event to Kafka, and redirects the user.

### UML Design

#### Core Domain & Service Class Diagram

```mermaid
classDiagram
    class UrlRecord {
        +string shortCode
        +string longUrl
        +long userId
        +bool isCustom
        +bool isActive
        +timestamp createdAt
        +timestamp expiresAt
        +isExpired(now) bool
    }

    class ShortenService {
        -UrlRepository repo
        -KeyGenService kgs
        -Set reservedSlugs
        +shorten(longUrl, customAlias, ttlSec, userId) UrlRecord
        +validateUrl(longUrl) bool
    }

    class RedirectService {
        -LocalLruCache l1Cache
        -RedisCache l2Cache
        -UrlRepository repo
        -Singleflight coalescer
        -ClickEventPublisher publisher
        +resolve(shortCode, clientMeta) RedirectResult
    }

    class KeyGenService {
        -Queue localBuffer
        -int batchSize
        +nextCode() string
        -leaseBatchFromStore() Queue
    }

    class UrlRepository {
        +insert(record) bool
        +findByCode(shortCode) UrlRecord
        +deactivateExpired(cutoff, limit) int
    }

    class ClickEventPublisher {
        +publishAsync(shortCode, ipHash, country, ts) void
    }

    ShortenService --> KeyGenService : leases codes from
    ShortenService --> UrlRepository : persists via
    RedirectService --> UrlRepository : fallback read
    RedirectService --> ClickEventPublisher : emits click
    UrlRepository "1" --> "*" UrlRecord : manages
```

#### Critical Path Sequence Diagram (`GET /{short_code}` with Cache Hit, Miss, Expiry & Negative Cache)

```mermaid
sequenceDiagram
    participant C as Browser / Client
    participant R as RedirectService
    participant L1 as Local L1 Cache
    participant L2 as Redis L2 Cluster
    participant DB as Sharded URLs DB
    participant K as Kafka (Clicks)

    C->>R: GET /aB9x2K1
    R->>L1: get("aB9x2K1")
    alt L1 Cache Hit (0.1 ms)
        L1-->>R: UrlRecord
        R--)K: publishAsync(clickEvent)
        R-->>C: 302 Found (Location: long_url)
    else L1 Cache Miss
        R->>L2: GET url:aB9x2K1
        alt L2 Cache Hit (1 ms)
            L2-->>R: UrlRecord
            R->>L1: put("aB9x2K1", record, ttl=30s)
            R--)K: publishAsync(clickEvent)
            R-->>C: 302 Found (Location: long_url)
        else Negative Cache Hit (url:miss:aB9x2K1)
            L2-->>R: MISS_MARKER
            R-->>C: 404 Not Found
        else L2 Miss (Singleflight Coalesced)
            R->>DB: SELECT * FROM urls WHERE short_code = 'aB9x2K1'
            alt Row Not Found
                DB-->>R: null
                R->>L2: SETEX url:miss:aB9x2K1 60 "1"
                R-->>C: 404 Not Found
            else Row Expired (now > expires_at)
                DB-->>R: UrlRecord (expired)
                R->>L2: DEL url:aB9x2K1
                R-->>C: 410 Gone
            else Valid Row Found
                DB-->>R: UrlRecord
                R->>L2: SETEX url:aB9x2K1 ttl record
                R->>L1: put("aB9x2K1", record, ttl=30s)
                R--)K: publishAsync(clickEvent)
                R-->>C: 302 Found (Location: long_url)
            end
        end
    end
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

This is where senior candidates separate themselves from junior ones. Let us drill into the four classic areas interviewers always probe.

### 1. How to Generate Unique 7-Char Short Codes

There are three popular ways to create short codes. Here is how they compare on the whiteboard:

| Approach | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Hash + Truncate (MD5/SHA-256)** | Hash `long_url`, take first 43 bits, encode in Base62. | Stateless; same URL can map to same code. | Collisions happen; requires DB lookup + salt retry loop on writes. |
| **Distributed ID + Base62 (Snowflake)** | Generate a 64-bit unique integer, convert to Base62. | Zero collisions; fast; no DB read before write. | IDs are sequential/predictable unless scrambled (e.g., Feistel cipher or XOR). |
| **Key Generation Service (KGS)** | Pre-generate millions of random 7-char keys offline; hand out batches of 1,000 to app servers in RAM. | Zero collisions; completely unpredictable; sub-millisecond in RAM. | Extra service to operate; lost batch on server crash wastes ~1,000 keys (acceptable). |

**Winning interview pick:** Use **KGS with batch leasing** (or Snowflake ID + bit-scrambling). Each app server asks KGS for 1,000 unused keys and keeps them in memory. Even if an app server crashes and loses 500 keys, 3.5 trillion keys means we do not care.

### 2. HTTP `301` vs. `302` Redirect Trade-Off

This question shows up in almost every URL shortener interview. Do not mix them up:

- **`301 Moved Permanently`:** The browser and CDN cache the redirect locally. Future clicks go straight to the target site and **bypass your servers**. Great for lowering server load and passing SEO link juice, but **breaks your click analytics** and makes changing/expiring a link hard.
- **`302 Found` (Temporary):** The browser asks your server on **every click**. Slightly higher load on your redirect tier (easily absorbed by Redis), but gives you **accurate click counts**, A/B routing, and instant link revocation.

**Winning interview pick:** Default to **`302`** if analytics or expiry control matter (like Bitly). Choose **`301`** only if minimizing infrastructure cost is the #1 goal and analytics are not needed.

### 3. Hot-Link Caching & Click Analytics Pipeline

Suppose a celebrity tweets one short link and 500,000 people click it in 10 seconds. Without protection, a cache miss stampede could hammer one database shard.

```mermaid
flowchart TD
    Req["GET /celeb1"] --> L1["Local In-Memory LRU (Per App Node)"]
    L1 -- "Hit (0.1 ms)" --> Resp["302 Redirect"]
    L1 -- "Miss" --> L2["Redis Cluster"]
    L2 -- "Hit (1 ms)" --> FillL1["Fill L1 (30s TTL)"] --> Resp
    L2 -- "Miss" --> SF["Singleflight Coalescer"]
    SF --> DB["DB Read Replica"]
    DB --> FillL2["Fill Redis + L1"] --> Resp
```

- **L1 + L2 cache:** Keep the top 10,000 ultra-hot keys inside each app server's local RAM for 30 seconds. That shields even Redis from hot-key overload.
- **Singleflight / request coalescing:** If 500 requests miss Redis for the same key simultaneously, let only **one** request query the DB while the other 499 wait for its result.
- **Negative caching:** Cache `"NOT_FOUND"` for 60 seconds when bots brute-force random non-existent short codes, stopping cache-penetration attacks.

### 4. Custom Aliases, Expiration & Failure Modes

- **Custom aliases:** Store them in the exact same `urls` table with a `UNIQUE` primary key constraint on `short_code`. Reserve system paths (`/api`, `/admin`, `/health`) in a denylist.
- **Expiration (Lazy + Background Sweep):** On read, if `now() > expires_at`, return `410 Gone` (or `404`) and delete from cache. A daily background job purges expired rows from the DB in small batches to reclaim disk space.
- **Failure modes:**
  - *Redis dies:* Traffic falls back to DB read replicas; rate-limit non-cached misses to protect the DB from meltdowns.
  - *KGS dies:* App servers keep serving writes from their local in-memory key buffer (1,000 keys ≈ 25 seconds at peak) while a standby KGS replica takes over.
  - *Kafka dies:* Drop or locally buffer click events. Never block a user's `302` redirect because analytics is down!

---

## Easy way to remember this

- **Write small, read huge:** 100:1 reads means Redis (plus a tiny L1 local cache) is the real star of the show.
- **7 Base62 chars = 3.5 trillion:** Enough for 6 billion URLs over 5 years with room to spare.
- **KGS beats hashing:** Pre-generated key batches eliminate collision retries and keep codes unpredictable.
- **`302` for clicks, `301` for speed:** Mention this trade-off unprompted and watch the interviewer smile.

---

## Hands-On Labs

### Lab A — Base62 URL Shortener with KGS Batching, TTL & Analytics

Run this standalone Python 3 prototype to test Base62 encoding, KGS batch allocation, custom aliases, expiration, and click counting.

```python
import time
from collections import deque

ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"


def encode_base62(num: int, min_len: int = 7) -> str:
    if num == 0:
        return ALPHABET[0] * min_len
    chars = []
    while num > 0:
        num, rem = divmod(num, 62)
        chars.append(ALPHABET[rem])
    code = "".join(reversed(chars))
    return code.rjust(min_len, ALPHABET[0])


class KeyGenService:
    """Hands out disjoint batches of scrambled Base62 keys."""
    def __init__(self, start_id: int = 10_000_000):
        self._next_id = start_id

    def lease_batch(self, size: int = 50) -> deque:
        batch = deque()
        for raw_id in range(self._next_id, self._next_id + size):
            # Simple reversible XOR scramble so codes are not trivially sequential
            scrambled = (raw_id * 2654435761) % (62**7)
            batch.append(encode_base62(scrambled, 7))
        self._next_id += size
        return batch


class URLShortener:
    RESERVED = {"api", "admin", "health"}

    def __init__(self, kgs: KeyGenService):
        self.kgs = kgs
        self.local_keys = deque()
        self.db = {}       # short_code -> (long_url, expires_at)
        self.cache = {}    # short_code -> (long_url, expires_at)
        self.clicks = {}   # short_code -> count

    def shorten(self, long_url: str, custom_alias: str = None, ttl_sec: float = None) -> str:
        expires_at = time.time() + ttl_sec if ttl_sec is not None else None
        if custom_alias:
            if custom_alias in self.RESERVED or custom_alias in self.db:
                raise ValueError(f"Alias unavailable: {custom_alias}")
            code = custom_alias
        else:
            if not self.local_keys:
                self.local_keys = self.kgs.lease_batch(50)
            code = self.local_keys.popleft()
        self.db[code] = (long_url, expires_at)
        self.clicks[code] = 0
        return code

    def resolve(self, code: str) -> tuple[int, str | None]:
        record = self.cache.get(code) or self.db.get(code)
        if record is None:
            return 404, None
        self.cache[code] = record
        long_url, expires_at = record
        if expires_at is not None and time.time() > expires_at:
            self.cache.pop(code, None)
            return 410, None
        self.clicks[code] = self.clicks.get(code, 0) + 1
        return 302, long_url


if __name__ == "__main__":
    svc = URLShortener(KeyGenService())
    c1 = svc.shorten("https://example.com/system-design-guide")
    c2 = svc.shorten("https://example.com/promo", custom_alias="launch26", ttl_sec=0.05)
    assert len(c1) == 7 and c1 != c2
    assert svc.resolve(c1) == (302, "https://example.com/system-design-guide")
    assert svc.resolve(c1) == (302, "https://example.com/system-design-guide")
    assert svc.clicks[c1] == 2
    time.sleep(0.06)
    assert svc.resolve("launch26") == (410, None)
    assert svc.resolve("doesnotexist") == (404, None)
    print(f"Lab A: code={c1}, clicks={svc.clicks[c1]} -> PASS")
```

### Lab B — Scale, Uniqueness & Cache-Penetration Stress Test

Verify zero collisions across 10,000 generated keys and test negative caching against random brute-force misses.

```python
import random

ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"


def encode_base62(num: int) -> str:
    chars = []
    while num > 0:
        num, rem = divmod(num, 62)
        chars.append(ALPHABET[rem])
    return "".join(reversed(chars)).rjust(7, "0")


def run_stress_test():
    modulus, multiplier = 62**7, 2654435761  # Coprime -> bijection (zero collisions)
    seen = {encode_base62((i * multiplier) % modulus) for i in range(1, 10_001)}
    assert len(seen) == 10_000 and all(len(c) == 7 for c in seen)

    db_hits, neg_cache = 0, set()
    bad_codes = [f"bad{i:04d}" for i in range(50)]
    for _ in range(1_000):
        probe = random.choice(bad_codes)
        if probe not in neg_cache and probe not in seen:
            db_hits += 1
            neg_cache.add(probe)

    assert db_hits <= 50, f"Expected <= 50 DB hits with negative caching, got {db_hits}"
    print(f"Lab B: 10,000 unique codes, negative-cache DB hits={db_hits}/1000 -> PASS")


if __name__ == "__main__":
    run_stress_test()
```

### 3 Quick Interview Variations
1. **Multi-region global shortener:** Give each region its own KGS key range (or datacenter ID bits) so regions never talk to each other on writes, and replicate the URL table asynchronously across regions.
2. **Preventing abuse / phishing links:** Run newly submitted URLs through a safe-browsing blocklist check synchronously (or async with immediate suspension) before redirecting users.
3. **One-time self-destructing links:** Use an atomic Redis `GETDEL` or DB `UPDATE ... SET used = true WHERE used = false` so the link works for only one click.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: Should the same long URL always return the same short code?**  
   **A:** Usually no. If two different users shorten the same article, they want separate click analytics and independent expiration dates. Plus, checking if a long URL already exists requires a secondary index on a huge `TEXT` column, slowing down writes.

2. **Q: What happens if two users try to claim the same custom alias at the exact same millisecond?**  
   **A:** Rely on the database's `PRIMARY KEY` / `UNIQUE` constraint on `short_code` (or DynamoDB `ConditionExpression: attribute_not_exists(short_code)`). The first write wins with `201 Created`; the second fails cleanly with `409 Conflict`.

3. **Q: Why not just use an auto-incrementing database ID directly in Base62?**  
   **A:** Two reasons. First, a single auto-increment counter becomes a write bottleneck across shards. Second, sequential codes (`0000001`, `0000002`) let competitors scrape every link and calculate your exact daily traffic. Scrambling the ID or using KGS fixes both.

4. **Q: How do you handle a viral link getting 100,000 requests per second to one Redis shard?**  
   **A:** Add a small local in-memory LRU cache (L1) inside every stateless redirect server with a short 30-second TTL. Even 100 app servers absorb 100,000 RPS locally while sending only ~3 requests/sec to Redis.

5. **Q: How do you make sure click analytics does not slow down redirects?**  
   **A:** Decouple it. The Redirect Service publishes a lightweight `(short_code, timestamp, country)` event asynchronously to Kafka and returns the `302` immediately. Stream consumers batch-aggregate counts every few seconds before writing to the analytics store.

---

## 30-second chapter cheat sheet

- **Workload:** 100:1 read-heavy; 40 writes/sec, 4,000 reads/sec, 3 TB over 5 years.
- **Key length:** 7 Base62 characters (`62^7 ≈ 3.5T` unique URLs).
- **ID strategy:** Key Generation Service (KGS) handing out memory batches, or scrambled Snowflake IDs—zero collision retries.
- **Redirect code:** `302 Found` for accurate analytics and expiry control; `301` only if you want browser caching and zero analytics.
- **Scaling bottleneck:** Hot keys on reads (solve with L1 local cache + Redis + singleflight + negative caching).

**Next chapter — Practice 2 — Design a Distributed Rate Limiter.**

---

## Technical References

1. [RFC 9110 — HTTP Semantics: Redirection 3xx (301 vs. 302)](https://www.rfc-editor.org/rfc/rfc9110#section-15.4)
2. [Redis Documentation — Caching Patterns and Eviction Policies](https://redis.io/docs/latest/develop/reference/eviction/)
3. [AWS DynamoDB — Conditional Writes for Unique Constraints](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate)
4. [Cloudflare Learning — What Is a URL Redirect?](https://www.cloudflare.com/learning/performance/what-is-a-url-redirect/)
