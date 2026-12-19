# Chapter 17 — Practice 9 — Design a Web Crawler

*System Design Interview Preparation: From Zero to Offer · Part 4 — Intermediate Practice Examples (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 17 of 60 · Practice 9 of 50 (Level 2 — Intermediate) · Previously: Typeahead / Search Autocomplete · Now: Distributed Web Crawler · Next: Cloud File Storage & Sync  
> **One-sentence big idea:** Crawl billions of pages politely and without loops by splitting the URL Frontier into Priority and Politeness queues, caching DNS locally, and filtering duplicate URLs and near-duplicate pages with Bloom Filters and SimHash.

---

## Step 1 (R): Clarifying Requirements

A web crawler is a classic distributed systems problem because the open internet is messy, slow, full of duplicates, and easy to accidentally DDoS. Narrow the scope first.

**Functional requirements:**
- **Start from seed URLs:** Begin with a curated list of seed URLs (e.g., news portals, Wikipedia, top domains).
- **Discover and fetch HTML pages:** Download pages, parse out `<a href="...">` links, and add unseen links back into the crawl loop.
- **Respect website rules:** Honor `robots.txt` rules and crawl delays so we never overload a site.
- **Avoid duplicates & traps:** Skip already-visited URLs, duplicate page content, and infinite calendar/query-string traps.
- **Store crawled content:** Save cleaned HTML and metadata for downstream indexing or AI training.

**Non-functional requirements:**
- **Politeness:** Never send concurrent rapid-fire requests to the same host (treat each site gently).
- **Scalability:** Crawl billions of pages across a distributed fleet of fetchers.
- **Extensibility:** Make it easy to plug in new parsers (PDFs, images, language detectors) later.
- **Robustness:** Survive dead links, slow servers, malformed HTML, and worker crashes cleanly.

**Out of scope:** Executing heavy JavaScript via headless browsers (mention briefly as a follow-up), building the search ranking index, and crawling login-protected pages.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a search-engine-scale crawler fetching **1 billion pages per month**.

- **Crawl throughput:** 1 billion pages / (30 days × 86,400 sec) ≈ **385 pages/sec** average. Design for **2×–3× peak ≈ 1,000 pages/sec**.
- **Average page size:** ~500 KB of raw HTML per page.
  - Bandwidth: 1,000 pages/sec × 500 KB = **500 MB/sec** (~4 Gbps).
  - Monthly storage: 1B pages × 500 KB = **500 TB/month** (or ~100 TB/month compressed with gzip/zstd in Object Storage).
- **URL deduplication memory:** Suppose we track **10 billion seen URLs**. Storing raw 100-byte URLs takes 1 TB of RAM! With a **Bloom Filter** (~10 bits per URL for ~1% false positive rate), 10B URLs take only **~12.5 GB of RAM**.
- **DNS lookups:** At 1,000 pages/sec, hitting external DNS servers synchronously adds 50–150 ms per page and hits rate limits. A local DNS cache drops lookup latency to <1 ms.

The math tells us the real challenges are **politeness scheduling, DNS latency, duplicate elimination, and spider traps**—not raw CPU.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Internal Control APIs / Interfaces

A web crawler is mostly a continuous background pipeline rather than a user-facing API, plus small internal admin endpoints:
- `POST /v1/crawler/seeds` — Body: `{ "urls": ["https://example.org"], "priority": 1 }`
- `GET /v1/crawler/stats` — Returns pages/sec, frontier depth, robots-blocked count, and duplicate rate.

### Detailed Database & Storage Schema Design

A web-scale crawler combines four specialized storage layers: a **host metadata & crawl-state store** (sharded PostgreSQL / Cassandra), a **disk-backed URL Frontier** (RocksDB / Kafka), **in-memory probabilistic caches** (Bloom Filter, Local DNS, `robots.txt`), and **Object Storage (S3)** for compressed HTML payloads.

```mermaid
erDiagram
    HOSTS ||--o{ CRAWLED_URLS : hosts
    HOSTS ||--o{ URL_FRONTIER_QUEUE : throttles
    CRAWLED_URLS ||--o{ CRAWL_SNAPSHOTS : produces
    CONTENT_FINGERPRINTS ||--o{ CRAWL_SNAPSHOTS : deduplicates

    HOSTS {
        varchar host_hash PK
        varchar hostname
        int crawl_delay_ms
        text robots_rules_json
        int daily_page_budget
        timestamp next_allowed_fetch_at
        timestamp robots_expires_at
    }
    URL_FRONTIER_QUEUE {
        uuid frontier_id PK
        varchar host_hash FK
        char url_sha256
        text canonical_url
        smallint priority_tier
        timestamp lease_expires_at
        timestamp enqueued_at
    }
    CRAWLED_URLS {
        char url_sha256 PK
        varchar host_hash FK
        text canonical_url
        smallint last_http_status
        varchar etag
        bigint content_simhash
        int recrawl_interval_sec
        timestamp last_crawled_at
    }
    CONTENT_FINGERPRINTS {
        bigint simhash64 PK
        smallint band_0
        smallint band_1
        smallint band_2
        smallint band_3
        char canonical_url_sha256
        timestamp first_seen_at
    }
    CRAWL_SNAPSHOTS {
        uuid snapshot_id PK
        char url_sha256 FK
        bigint content_simhash FK
        text s3_object_key
        int compressed_bytes
        timestamp fetched_at
    }
```

#### 1. Host Politeness, URL Seen & Fingerprint Tables (Sharded SQL / Wide-Column)

```sql
-- Per-host politeness policy, robots.txt cache, and budget guardrails
CREATE TABLE hosts (
    host_hash              CHAR(16) PRIMARY KEY, -- hash(hostname) used as shard key
    hostname               VARCHAR(255) NOT NULL UNIQUE,
    crawl_delay_ms         INT NOT NULL DEFAULT 2000,
    robots_rules_json      JSONB NOT NULL DEFAULT '{}',
    daily_page_budget      INT NOT NULL DEFAULT 50000,
    next_allowed_fetch_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    robots_expires_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_hosts_next_fetch ON hosts (next_allowed_fetch_at);

-- Exact URL crawl history & adaptive re-crawl schedule (backed by RocksDB/Cassandra at 10B+ scale)
CREATE TABLE crawled_urls (
    url_sha256            CHAR(64) PRIMARY KEY,
    host_hash             CHAR(16) NOT NULL REFERENCES hosts(host_hash),
    canonical_url         TEXT NOT NULL,
    last_http_status      SMALLINT,
    etag                  VARCHAR(128),
    content_simhash       BIGINT,
    recrawl_interval_sec  INT NOT NULL DEFAULT 604800, -- 7 days default
    last_crawled_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_crawled_urls_recrawl
    ON crawled_urls (host_hash, last_crawled_at);

-- 64-bit SimHash split into four 16-bit LSH bands so Hamming distance <= 3 queries stay O(1)
CREATE TABLE content_fingerprints (
    simhash64             BIGINT PRIMARY KEY,
    band_0                SMALLINT NOT NULL,
    band_1                SMALLINT NOT NULL,
    band_2                SMALLINT NOT NULL,
    band_3                SMALLINT NOT NULL,
    canonical_url_sha256  CHAR(64) NOT NULL,
    first_seen_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_simhash_b0 ON content_fingerprints (band_0);
CREATE INDEX idx_simhash_b1 ON content_fingerprints (band_1);
CREATE INDEX idx_simhash_b2 ON content_fingerprints (band_2);
CREATE INDEX idx_simhash_b3 ON content_fingerprints (band_3);
```

#### 2. Frontier, Cache & Object Storage Key Layouts

| Storage Component | Key / Path Format | Stored Value | Sharding & TTL Strategy |
| :--- | :--- | :--- | :--- |
| **Disk-Backed Frontier** | Front: `front:{tier}` · Back: `back:{host_hash}` | Canonical URLs + lease timestamp (`30s` lease) | **Consistent-hashed by `host_hash`** across crawler shards so only 1 node hits any host |
| **URL Seen Bloom Filter** | In-memory bitset per shard (~12.5 GB total for 10B URLs) | 10 bits/URL, ~1% false-positive rate | Checkpointed to disk hourly; authoritative misses confirmed in `crawled_urls` |
| **Local DNS Cache** | `dns:{hostname}` | Resolved IPv4/IPv6 list | TTL matches DNS record (`1h–6h`); refreshed asynchronously |
| **`robots.txt` Cache** | `robots:{hostname}` | Parsed `Disallow` prefixes + `Crawl-delay` | `24h` TTL; fetched automatically on first visit to an unseen host |
| **HTML Content Store (S3)** | `s3://crawl-raw/{YYYY}/{MM}/{DD}/{host_hash}/{url_sha256}.html.zst` | Zstd-compressed HTML + HTTP headers | Append-only immutable blobs; 5× compression saves ~400 TB/month |

**Sharding & query-access justification:** Partitioning both the URL Frontier and host metadata by `host_hash` ensures that all URLs for `en.wikipedia.org` land on the **exact same crawler shard**, enforcing per-host politeness with zero distributed locks. Splitting 64-bit SimHash fingerprints into four 16-bit bands lets workers detect near-duplicate pages (Hamming distance ≤ 3) by probing just 4 tiny index buckets instead of scanning billions of rows.

### High-Level Architecture

```mermaid
flowchart LR
    Seeds["Seed URLs"] --> Frontier["URL Frontier (Priority + Politeness Queues)"]
    Frontier --> Fetcher["HTML Fetcher Workers"]
    Fetcher <--> DNS["Local DNS Cache"]
    Fetcher <--> Robots["robots.txt Cache"]
    Fetcher --> Internet(("Web Servers"))
    Fetcher --> Dedup["Content Dedup (SimHash)"]
    Dedup -->|New Content| Store[("HTML Content Store")]
    Dedup --> Parser["HTML Link Extractor"]
    Parser --> Filter["URL Filter (Trap / Ext / Rules)"]
    Filter --> Seen["URL Seen Check (Bloom Filter + DB)"]
    Seen -->|Unseen URL| Frontier
```

**End-to-end BFS loop:** Fetchers pull the next polite URL from `URL Frontier`, resolve its IP via `Local DNS Cache`, verify `robots.txt`, and download the HTML. Next, `Content Dedup` computes a SimHash fingerprint to drop duplicate pages. If new, we save the HTML, extract outgoing links, filter out bad extensions (`.zip`, `.exe`) and traps, check `URL Seen`, and feed fresh URLs back into the `URL Frontier`.

### UML Design: Core Classes & Polite Frontier Crawl Loop

The class diagram below shows how the two-stage `URLFrontier` coordinates with `HTMLFetcher`, caches (`DNSCache`, `RobotsCache`), deduplication (`ContentDeduplicator`, `URLSeenStore`), and trap filtering (`URLFilter`).

```mermaid
classDiagram
    class URLFrontier {
        +Map~int,Queue~ frontQueues
        +Map~string,Queue~ backQueues
        +MinHeap~HostSlot~ politenessHeap
        +enqueue(url, priority) bool
        +nextPoliteUrl(nowEpoch) FrontierTask
        +ackTask(taskId)
    }

    class HTMLFetcher {
        +int timeoutMs
        +int maxPageBytes
        +fetch(task) FetchResponse
    }

    class DNSCache {
        +resolve(hostname) string
        +refreshAsync(hostname)
    }

    class RobotsCache {
        +isAllowed(hostname, path) bool
        +getCrawlDelayMs(hostname) int
    }

    class ContentDeduplicator {
        +computeSimHash64(text) bigint
        +isNearDuplicate(simhash, maxHamming) bool
    }

    class HTMLLinkParser {
        +extractLinks(html, baseUrl) List~string~
    }

    class URLFilter {
        +canonicalize(url) string
        +isSpiderTrap(url) bool
        +isAllowedExtension(url) bool
    }

    class URLSeenStore {
        +mightContain(urlHash) bool
        +markSeen(urlHash, metadata)
    }

    class ContentStore {
        +putCompressedHtml(urlHash, htmlBytes) string
    }

    URLFrontier --> HTMLFetcher : leases polite task
    HTMLFetcher --> DNSCache : resolves IP
    HTMLFetcher --> RobotsCache : checks rules & delay
    HTMLFetcher --> ContentDeduplicator : fingerprints HTML
    ContentDeduplicator --> ContentStore : saves unique page
    ContentDeduplicator --> HTMLLinkParser : passes new HTML
    HTMLLinkParser --> URLFilter : normalizes & checks traps
    URLFilter --> URLSeenStore : checks Bloom Filter
    URLSeenStore --> URLFrontier : feeds unseen URLs
```

The sequence diagram below traces one full crawl cycle through the politeness frontier, DNS/robots caches, SimHash deduplication, and trap filtering:

```mermaid
sequenceDiagram
    participant Front as URL Frontier (Min-Heap)
    participant Fetch as HTML Fetcher
    participant Cache as Local DNS & robots.txt
    participant Web as Target Web Server
    participant Dedup as SimHash & S3 Store
    participant Filter as Link Parser & Bloom Filter

    Front->>Fetch: Lease next polite URL (host ready_time <= now)
    Fetch->>Cache: Resolve IP & check robots.txt Disallow/delay
    Cache-->>Fetch: IP=93.184.216.34, Allowed=true, delay=2s
    Fetch->>Web: HTTP GET (timeout 10s, max 10 MB, If-None-Match)
    Web-->>Fetch: 200 OK (HTML bytes)
    Fetch->>Dedup: Compute 64-bit SimHash & probe LSH bands
    alt Near-duplicate (Hamming distance <= 3)
        Dedup-->>Fetch: Duplicate content -> drop without storing
    else Unique page
        Dedup->>Dedup: Store zstd HTML in S3 & record SimHash
        Dedup->>Filter: Extract HTML anchor links & canonicalize URLs
        Filter->>Filter: Reject spider traps, .zip/.exe & Bloom-Filter hits
        Filter->>Front: Enqueue unseen URLs into Front Priority Queues
    end
    Fetch->>Front: Ack lease & reschedule host at now + crawl_delay
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. URL Frontier: Separating Priority from Politeness

A naive single FIFO queue breaks immediately! Suppose one Wikipedia page has 500 links to `en.wikipedia.org`. If 50 fetcher threads pull all 500 links at once, you accidentally launch a **DDoS attack** on Wikipedia.

The classic Mercator-style **Two-Stage URL Frontier** solves both importance and politeness cleanly:

```mermaid
flowchart LR
    In["New Unseen URLs"] --> Prioritizer["Prioritizer (PageRank / Freshness)"]
    Prioritizer --> F1["Front Queue 1 (High Priority)"]
    Prioritizer --> F2["Front Queue 2 (Medium Priority)"]
    Prioritizer --> F3["Front Queue 3 (Low Priority)"]
    F1 --> Selector["Biased Front Selector"]
    F2 --> Selector
    F3 --> Selector
    Selector --> Router["Host-to-Queue Router"]
    Router --> B1["Back Queue A (example.com)"]
    Router --> B2["Back Queue B (news.org)"]
    Router --> B3["Back Queue C (docs.dev)"]
    B1 --> Heap["Min-Heap (Next Allowed Fetch Time)"]
    B2 --> Heap
    B3 --> Heap
    Heap --> Workers["Fetcher Workers"]
```

- **Front Queues (Priority):** Sort URLs by importance and freshness (news sites get higher priority than archived blogs). A biased selector picks from high-priority queues more often.
- **Back Queues (Politeness):** Strictly **one host = one back queue** (or a fixed pool mapped by host). A Min-Heap tracks each back queue's `next_allowed_time` (`now + crawl_delay` from `robots.txt`, e.g., 1–5 seconds). Only one worker can fetch from a host at a time!

### 2. Local DNS Cache

Standard synchronous DNS resolvers (`getaddrinfo`) are slow and block threads. Run a dedicated **local DNS resolver & cache** (with TTLs of a few hours) inside the crawler cluster, and refresh popular host IPs asynchronously.

### 3. URL & Content Deduplication (Bloom Filters + SimHash)

Nearly **30% of the web is duplicate or near-duplicate content** (mirrors, print views, session tracking parameters like `?utm_source=x`).

| Dedup Layer | Tool | What It Catches | Memory / Speed Trade-Off |
| :--- | :--- | :--- | :--- |
| **URL Normalization** | Canonicalizer | `http://a.com/x?utm=1#top` == `http://a.com/x` | Negligible CPU; zero RAM |
| **URL Seen Check** | **Bloom Filter** + Disk KV | Exact URLs already crawled | ~12.5 GB RAM for 10B URLs; ~1% false positives (safe to skip a few pages) |
| **Content Dedup** | **SimHash** (64-bit) | Near-identical pages (same article, different ads/URLs) | Tiny 8 bytes/page; Hamming distance ≤ 3 = near-duplicate |

### 4. Spider Traps & Infinite Dynamic URLs

A **spider trap** is a website that generates infinite URLs to trap or crash crawlers—for example, a calendar widget linking endlessly to `/calendar/2026/01`, `/2026/02`, ..., `/9999/12`, or `/dir/dir/dir/dir/...`.

Defend against traps with four practical rules:
1. **Max URL length & path depth:** Reject URLs longer than 2,000 characters or deeper than 15 path segments.
2. **Repeated path-segment detector:** Drop URLs where the same folder repeats (e.g., `/a/b/a/b/a/b`).
3. **Per-host page budget:** Cap maximum pages crawled per domain per crawl cycle unless explicitly whitelisted.
4. **Max page size & strict HTTP timeouts:** Abort downloads larger than 10 MB or taking longer than 10 seconds.

---

## Easy way to remember this

Think of a **polite librarian photocopying books across a city**. She keeps a "VIP priority list" of important books (Front Queues), visits only **one desk per bookstore at a time** while obeying the store's posted rules (Back Queues + `robots.txt`), checks a fast pocket checklist so she never walks to the same address twice (Bloom Filter), and immediately skips any book whose summary looks almost identical to one she already scanned (SimHash).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Polite Two-Stage URL Frontier + Trap Filter

```python
import heapq
from collections import defaultdict, deque
from urllib.parse import urlparse


class PoliteURLFrontier:
    def __init__(self, default_delay=2.0, max_depth=5):
        self.default_delay = default_delay
        self.max_depth = max_depth
        self.front_queues = {1: deque(), 2: deque()}  # 1=high, 2=low
        self.back_queues = defaultdict(deque)         # host -> deque of URLs
        self.host_ready_heap = []                     # (ready_time, host)
        self.host_in_heap = set()
        self.seen_urls = set()

    def is_spider_trap(self, url):
        parsed = urlparse(url)
        segments = [s for s in parsed.path.split("/") if s]
        if len(url) > 200 or len(segments) > self.max_depth:
            return True
        # Catch repeating folder loops like /cal/next/cal/next
        if len(segments) >= 4 and len(set(segments)) <= len(segments) // 2:
            return True
        return False

    def add_url(self, url, priority=2):
        clean = url.split("#")[0].rstrip("/")
        if clean in self.seen_urls or self.is_spider_trap(clean):
            return False
        self.seen_urls.add(clean)
        self.front_queues[priority].append(clean)
        return True

    def _refill_back_queues(self, now):
        # Biased pull: drain high priority first, then low
        for prio in (1, 2):
            while self.front_queues[prio]:
                url = self.front_queues[prio].popleft()
                host = urlparse(url).netloc
                self.back_queues[host].append(url)
                if host not in self.host_in_heap:
                    heapq.heappush(self.host_ready_heap, (now, host))
                    self.host_in_heap.add(host)

    def next_polite_url(self, now):
        self._refill_back_queues(now)
        if not self.host_ready_heap or self.host_ready_heap[0][0] > now:
            return None  # all hosts still cooling down
        ready_at, host = heapq.heappop(self.host_ready_heap)
        url = self.back_queues[host].popleft()
        if self.back_queues[host]:
            heapq.heappush(self.host_ready_heap, (now + self.default_delay, host))
        else:
            self.host_in_heap.remove(host)
        return url


f = PoliteURLFrontier(default_delay=5.0)
assert f.add_url("https://news.org/a", priority=1) is True
assert f.add_url("https://news.org/b", priority=1) is True
assert f.add_url("https://blog.io/post", priority=2) is True
assert f.add_url("https://trap.io/cal/next/cal/next", priority=2) is False  # trap blocked!

# At t=0: news.org/a and blog.io/post can both run, but news.org/b must wait 5s!
first = f.next_polite_url(now=0.0)
second = f.next_polite_url(now=0.0)
third_too_early = f.next_polite_url(now=2.0)
third_polite = f.next_polite_url(now=5.0)

assert {first, second} == {"https://news.org/a", "https://blog.io/post"}
assert third_too_early is None
assert third_polite == "https://news.org/b"
print("Lab A PASS: Polite per-host throttling & spider-trap blocking verified")
```

### Lab B: Bloom Filter (URL Dedup) & 64-Bit SimHash (Near-Duplicate Content)

```python
import hashlib


class SimpleBloomFilter:
    def __init__(self, size_bits=2048, num_hashes=4):
        self.size = size_bits
        self.num_hashes = num_hashes
        self.bits = bytearray(size_bits)

    def _positions(self, item):
        for i in range(self.num_hashes):
            h = hashlib.sha256(f"{i}:{item}".encode()).digest()
            yield int.from_bytes(h[:4], "big") % self.size

    def add(self, item):
        for pos in self._positions(item):
            self.bits[pos] = 1

    def might_contain(self, item):
        return all(self.bits[pos] == 1 for pos in self._positions(item))


def simhash64(text):
    vec = [0] * 64
    for word in text.lower().split():
        h = int.from_bytes(hashlib.md5(word.encode()).digest()[:8], "big")
        for bit in range(64):
            vec[bit] += 1 if (h & (1 << bit)) else -1
    fingerprint = 0
    for bit in range(64):
        if vec[bit] > 0:
            fingerprint |= 1 << bit
    return fingerprint


def hamming_distance(a, b):
    return bin(a ^ b).count("1")


bf = SimpleBloomFilter()
bf.add("https://example.com/page-1")
assert bf.might_contain("https://example.com/page-1") is True
assert bf.might_contain("https://example.com/never-seen") is False

doc1 = "distributed web crawler uses priority queues politeness queues and simhash dedup"
doc2 = "distributed web crawler uses priority queues politeness queues and simhash dedup today"
doc3 = "banana chocolate cake recipe bake at 350 degrees for forty minutes"

d_near = hamming_distance(simhash64(doc1), simhash64(doc2))
d_diff = hamming_distance(simhash64(doc1), simhash64(doc3))
assert d_near < d_diff and d_near <= 10
print(f"Lab B PASS: Bloom Filter matched & SimHash distance near={d_near} vs diff={d_diff}")
```

### 3 quick variations to try

1. **Per-host `robots.txt` delay map:** Replace the fixed `default_delay` with a dictionary `host_delays[host]` parsed from each site's `Crawl-delay` directive.
2. **URL canonicalizer:** Strip tracking query params (`utm_source`, `fbclid`) and sort remaining query parameters before adding to `seen_urls`.
3. **False positive measurement:** Insert 500 URLs into `SimpleBloomFilter` and test 500 unseen URLs to measure the empirical false-positive rate.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do you crawl modern Single-Page Apps (React/Angular) where HTML is empty until JavaScript runs?**  
   Do not run headless Chrome on every page—it uses 10× more CPU and RAM. Instead, run a fast HTTP fetcher first; if a page contains minimal text and heavy JS bundles (or matches an SPA heuristic), route only that subset to a smaller **Headless Browser Rendering Pool**.

2. **How do you know how often to re-crawl a page for freshness?**  
   Track a page's change history! A breaking news homepage (`bbc.com`) changes every 5 minutes, while a 2019 blog post never changes. Assign each URL an adaptive re-crawl interval based on past change frequency and HTTP `ETag` / `If-Modified-Since` headers.

3. **How do you partition the URL Frontier across 100 crawler machines without two machines hitting the same host?**  
   Partition by **consistent hashing on the hostname** (not the full URL). Every URL belonging to `example.com` always routes to the exact same crawler shard, guaranteeing single-host politeness with zero cross-machine locks.

4. **What if a Bloom Filter gives a false positive on an important URL?**  
   A 1% false-positive rate is acceptable for most random web pages, saving terabytes of RAM. For high-value seed domains, verify Bloom Filter hits against the persistent RocksDB/Cassandra URL table before skipping them.

5. **What if a crawler worker crashes mid-fetch?**  
   Keep the URL Frontier backed by durable disk/log storage (like RocksDB or Kafka) with lease timeouts. If a worker dies without acknowledging a URL within 30 seconds, the lease expires and another worker safely retries it.

---

## 30-second chapter cheat sheet

- **Core architecture:** Continuous distributed BFS loop with a **Two-Stage URL Frontier** (**Front Queues** for priority/freshness + **Back Queues** with 1 host = 1 queue + Min-Heap for politeness).
- **Speed & etiquette:** Always respect `robots.txt`, keep a **local DNS cache**, and shard crawler nodes by **hostname**.
- **Deduplication:** Canonicalize URLs, use a **Bloom Filter** (+ disk KV) for seen URLs, and **SimHash** for near-duplicate HTML content.
- **Safety:** Block **spider traps** with max URL length, path-depth limits, repeating-segment detection, per-host caps, and strict download timeouts.
- **Freshness:** Use adaptive re-crawl intervals plus HTTP `ETag` / `If-Modified-Since`.

**Next chapter — Practice 10 — Design Cloud File Storage & Sync (Google Drive / Dropbox).**

---

## Technical References

- [Heydon & Najork: Mercator — A Scalable, Extensible Web Crawler (World Wide Web Journal)](https://www.hpl.hp.com/techreports/Compaq-DEC/SRC-TN-1999-001.pdf)
- [Manku, Jain & Sarma: Detecting Near-Duplicates for Web Crawling (SimHash, WWW 2007)](https://research.google/pubs/detecting-near-duplicates-for-web-crawling/)
- [RFC 9309: Robots Exclusion Protocol (`robots.txt`)](https://datatracker.ietf.org/doc/html/rfc9309)
- [Bloom Filter Overview (Wikipedia)](https://en.wikipedia.org/wiki/Bloom_filter)
- [Google Search Central: Googlebot Overview & Crawl Budget](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)
