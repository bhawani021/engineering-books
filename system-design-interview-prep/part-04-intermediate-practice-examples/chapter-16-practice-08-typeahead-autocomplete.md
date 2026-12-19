# Chapter 16 — Practice 8 — Design Typeahead / Search Autocomplete

*System Design Interview Preparation: From Zero to Offer · Part 4 — Intermediate Practice Examples (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 16 of 60 · Practice 8 of 50 (Level 2 — Intermediate) · Previously: Notification System · Now: Typeahead / Search Autocomplete · Next: Web Crawler  
> **One-sentence big idea:** Serve autocomplete suggestions in under 50 ms from an in-memory Trie that caches pre-computed Top-K results at every node, while updating popularity asynchronously in offline batches from query logs.

---

## Step 1 (R): Clarifying Requirements

Typeahead looks tiny—just a dropdown box under a search bar—but it runs on **every single keystroke** for millions of users. Clarify scope carefully in the first three minutes.

**Functional requirements:**
- **Prefix matching:** As a user types `"sys"`, immediately return the top 5 most popular queries starting with `"sys"` (e.g., `"system design"`, `"system monitor"`).
- **Popularity ranking:** Suggestions are ranked by historical search frequency (weighted toward recent searches).
- **Freshness:** Trending searches (like a sudden sports final or breaking news) should appear within ~15–60 minutes, not strictly instantaneously.
- **Filtering:** Block offensive, unsafe, or spam queries from appearing in suggestions.

**Non-functional requirements:**
- **Blazing fast reads:** Total latency under **50 ms** (p99) so the dropdown feels instantaneous while typing.
- **High availability:** Suggestions should stay up even if a shard restarts.
- **Extreme read-to-write ratio:** Reads happen on every keystroke; updates happen asynchronously in the background.

**Out of scope:** Spell correction / fuzzy typo matching (can mention briefly as a follow-up), personalized per-user history, and multi-language tokenization details.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a Google- or Amazon-scale autocomplete bar.

- **Users:** 100 million DAU.
- **Queries per user:** 10 searches/day, averaging 15 characters typed per search.
  - Without debouncing: 100M × 10 × 15 = 15 billion requests/day ≈ **175,000 QPS** (peak 2× ≈ **350,000 QPS**).
  - With 150 ms client debouncing + browser cache: drops ~60–70% down to **~60,000–100,000 QPS** hitting our servers.
- **Query vocabulary size:** Suppose we keep the top **20 million unique English queries** (average 20 bytes each = 400 MB raw text).
- **In-memory Trie size:** Each node stores children pointers plus a cached Top-5 list of strings. Even with memory overhead (~5–10× raw size), a 20M-query Trie takes roughly **4–8 GB of RAM**—small enough to fit completely in memory on one beefy box, or easily sharded across a handful of servers for even larger global datasets!

The math gives us a golden rule: **never hit a disk database on the autocomplete read path.** Keep the entire Trie in RAM and serve lookups in microseconds.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core API

- `GET /v1/autocomplete?q=sys&limit=5`
  - Returns `200 OK`: `{ "prefix": "sys", "suggestions": ["system design", "system update", "system requirements", "systematic", "systemic"] }`
  - Response headers: `Cache-Control: public, max-age=300` so browsers and CDNs cache hot prefixes like `"a"`, `"am"`, `"wea"`.

### Core Data Structure: Trie with Pre-Computed Top-K

A plain Trie walks down `s -> y -> s`, then traverses the entire subtree below `"s-y-s"` to find the top 5 most popular words. For a short prefix like `"a"`, that subtree has millions of words—way too slow!

**The fix:** Pre-compute and store the **Top-5 suggestions directly inside every Trie node**. Now finding autocomplete results for `"sys"` takes only **3 pointer hops** (`O(L)` where `L` is prefix length, typically ≤ 50 chars), regardless of whether the Trie has 1,000 or 100 million words!

### Detailed Database & Storage Schema Design

The live read path never touches a disk database; instead, SQL and analytical stores power the **offline aggregation, safety blocklist, and shard-routing control plane**, while **Object Storage (S3)** stores immutable binary Trie snapshots loaded into RAM.

```mermaid
erDiagram
    QUERY_AGGREGATES }o--|| TRIE_SHARD_MAP : routed_to
    TRIE_SHARD_MAP ||--o{ TRIE_SNAPSHOTS : publishes
    BLOCKLIST_TERMS ||--o{ TRIE_SNAPSHOTS : filters

    QUERY_AGGREGATES {
        bigint query_id PK
        varchar lang
        varchar normalized_query
        bigint count_24h
        bigint count_7d
        double weighted_score
        timestamp updated_at
    }
    BLOCKLIST_TERMS {
        bigint rule_id PK
        varchar lang
        varchar term_pattern
        varchar reason
        boolean is_active
        timestamp created_at
    }
    TRIE_SHARD_MAP {
        varchar shard_id PK
        varchar lang
        varchar prefix_start
        varchar prefix_end
        int replica_count
        timestamp updated_at
    }
    TRIE_SNAPSHOTS {
        uuid snapshot_id PK
        varchar shard_id FK
        varchar lang
        text s3_uri
        bigint term_count
        varchar checksum_sha256
        boolean is_active
        timestamp built_at
    }
```

#### 1. Offline Aggregation & Control-Plane Tables (PostgreSQL / Analytical SQL)

```sql
-- Aggregated query popularity produced by hourly Spark/Flink jobs
CREATE TABLE query_aggregates (
    query_id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    lang              VARCHAR(16) NOT NULL DEFAULT 'en',
    normalized_query  VARCHAR(128) NOT NULL,
    count_24h         BIGINT NOT NULL DEFAULT 0,
    count_7d          BIGINT NOT NULL DEFAULT 0,
    weighted_score    DOUBLE PRECISION NOT NULL, -- e.g., 0.7 * count_24h + 0.3 * (count_7d / 7.0)
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (lang, normalized_query)
);

-- Fast range scan when building a specific prefix-range shard snapshot
CREATE INDEX idx_query_agg_lang_prefix_score
    ON query_aggregates (lang, normalized_query text_pattern_ops, weighted_score DESC);

-- Emergency blocklist applied both during offline builds AND live on query servers
CREATE TABLE blocklist_terms (
    rule_id       BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    lang          VARCHAR(16) NOT NULL DEFAULT 'en',
    term_pattern  VARCHAR(128) NOT NULL,
    reason        VARCHAR(64) NOT NULL,
    is_active     BOOLEAN NOT NULL DEFAULT TRUE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_blocklist_active ON blocklist_terms (lang) WHERE is_active = TRUE;

-- Balanced prefix-range routing table consulted by the Prefix Shard Router
CREATE TABLE trie_shard_map (
    shard_id       VARCHAR(32) PRIMARY KEY,
    lang           VARCHAR(16) NOT NULL,
    prefix_start   VARCHAR(16) NOT NULL,
    prefix_end     VARCHAR(16) NOT NULL,
    replica_count  INT NOT NULL DEFAULT 3,
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE trie_snapshots (
    snapshot_id      UUID PRIMARY KEY,
    shard_id         VARCHAR(32) NOT NULL REFERENCES trie_shard_map(shard_id),
    lang             VARCHAR(16) NOT NULL,
    s3_uri           TEXT NOT NULL,
    term_count       BIGINT NOT NULL,
    checksum_sha256  CHAR(64) NOT NULL,
    is_active        BOOLEAN NOT NULL DEFAULT FALSE,
    built_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_trie_snapshots_active
    ON trie_snapshots (shard_id, built_at DESC)
    WHERE is_active = TRUE;
```

#### 2. Object Storage, Kafka & In-Memory / Redis Layouts

| Layer | Key / Path Format | Stored Payload | Purpose & TTL / Sharding |
| :--- | :--- | :--- | :--- |
| **Kafka Log Stream** | Topic `search.completed_queries` | `{query, lang, ts, country}` | Partitioned by `hash(normalized_query)`; sampled at 10% for high-QPS apps |
| **Trie Snapshots (S3)** | `s3://ac-snapshots/{lang}/{shard_id}/{snapshot_id}/trie.bin.zst` | Compressed binary Trie + shared string table (`int32 -> query`) | Immutable versioned blobs; query servers pull & verify SHA-256 before atomic swap |
| **Edge / Redis Hot Cache** | `ac:{lang}:{prefix}` (for `len(prefix) <= 3`) | JSON array of Top-5 suggestions | `300s` TTL; absorbs >50% of traffic on hot 1–3 char prefixes |
| **Real-Time Trending Overlay** | `trending:{lang}:{prefix}` (Redis `ZSET`) | `(query, 5min_spike_score)` | `900s` TTL; merged with base Trie Top-5 to surface breaking news in ~2 min |

**Sharding & query-access justification:** Splitting `trie_shard_map` by **balanced prefix ranges** (instead of naive `a–z` alphabet buckets) keeps RAM and QPS evenly distributed across shards. Storing `int32` string-table IDs inside each `TrieNode.top_k` avoids repeating strings across ancestor nodes, keeping 20M queries inside 4–8 GB of RAM.

### High-Level Architecture

```mermaid
flowchart LR
    subgraph ReadPath["Real-Time Read Path (<50 ms)"]
        U["User Browser (Debounce 150ms)"] --> CDN["Edge CDN Cache"]
        CDN -->|Cache Miss| LB["Load Balancer"]
        LB --> TS["Trie Query Servers (In-Memory RAM)"]
    end

    subgraph WritePath["Async Offline Write Path (Zero Lock Contention)"]
        Search["Completed Searches"] --> Logs["Query Log Stream (Kafka)"]
        Logs --> Agg["MapReduce / Spark Aggregator"]
        Agg --> Filter["Safety & Profanity Filter"]
        Filter --> Builder["Trie Builder (Offline)"]
        Builder --> Snap[("Trie Snapshots (Object Storage)")]
        Snap -.->|Atomic Swap| TS
    end
```

Notice the clean split between the **Read Path** and the **Write Path**. Users never write directly to the live Trie. Instead, completed searches stream into Kafka, an offline pipeline aggregates counts every 15–60 minutes, builds a fresh immutable Trie snapshot, and pushes it to `Trie Query Servers`, which swap the pointer in RAM atomically with zero downtime.

### UML Design: Core Classes & Offline Rebuild + Online Lookup Flow

The class diagram below separates the low-latency serving objects (`PrefixShardRouter`, `TrieQueryServer`, `TopKTrie`, `BlocklistFilter`) from the offline build pipeline (`QueryLogAggregator`, `TrieSnapshotBuilder`).

```mermaid
classDiagram
    class AutocompleteAPI {
        +getSuggestions(prefix, lang, limit) List~string~
    }

    class PrefixShardRouter {
        +List~ShardRange~ shardRanges
        +route(lang, prefix) string
        +refreshShardMap()
    }

    class TrieQueryServer {
        +string shardId
        +TopKTrie activeTrie
        +lookup(prefix, limit) List~string~
        +hotSwapSnapshot(newTrie)
    }

    class TopKTrie {
        +TrieNode root
        +List~string~ stringTable
        +int maxK
        +insert(query, score)
        +autocomplete(prefix, limit) List~string~
    }

    class TrieNode {
        +Map~char,TrieNode~ children
        +List~int~ topKQueryIds
    }

    class BlocklistFilter {
        +Set~string~ blockedTerms
        +filter(suggestions) List~string~
        +reloadRules()
    }

    class TrieSnapshotBuilder {
        +buildShardTrie(aggregates, shardRange) TopKTrie
        +serializeAndUpload(trie, shardId) string
    }

    AutocompleteAPI --> PrefixShardRouter : locates shard
    AutocompleteAPI --> TrieQueryServer : queries RAM
    TrieQueryServer --> TopKTrie : atomic reference
    TrieQueryServer --> BlocklistFilter : live safety strip
    TopKTrie *-- TrieNode : owns nodes
    TrieSnapshotBuilder ..> TopKTrie : builds offline
```

The sequence diagram below illustrates both halves of the system: an **offline rebuild + zero-downtime atomic swap** followed by a **sub-50 ms online lookup**:

```mermaid
sequenceDiagram
    participant Kafka as Query Log Stream
    participant Builder as Offline Trie Builder
    participant S3 as S3 Snapshot Store
    participant Server as Trie Query Server
    participant CDN as Browser + Edge CDN
    participant User as Typing User

    Note over Kafka,Server: Phase 1: Offline Rebuild & Atomic Swap (Every 15-60 min)
    Kafka->>Builder: Batch aggregated & time-decayed query counts
    Builder->>Builder: Apply blocklist & pre-compute Top-K per node
    Builder->>S3: Upload immutable trie.bin.zst + manifest
    Server->>S3: Poll new snapshot version & verify SHA-256
    Server->>Server: Load into RAM & atomic pointer swap (live_trie = new_trie)

    Note over User,Server: Phase 2: Online Keystroke Lookup (<50 ms p99)
    User->>CDN: Types "s", "sy", "sys" (150ms debounce fires "sys")
    CDN->>Server: Cache miss -> GET /v1/autocomplete?q=sys&limit=5
    Server->>Server: Walk 3 hops (s->y->s) in live_trie + live blocklist check
    Server-->>CDN: 200 OK Top-5 (Cache-Control max-age=300)
    CDN-->>User: Render dropdown in <50 ms
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Why Pre-Computed Top-K Nodes Beat On-The-Fly Traversal

| Approach | Lookup Time | Memory Usage | Update Complexity | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **SQL `LIKE 'sys%'`** | Slow (100–500 ms) | Low | Easy | Melts DB at 100K QPS |
| **Plain Trie (DFS on read)** | Slow for short prefixes (`"a"`) | Medium | Medium | Fails <50 ms p99 SLA |
| **Trie + Cached Top-K per Node** | **O(L) (~1 ms in RAM)** | Slightly higher (stores K pointers/node) | Offline batch rebuild | **Industry standard** |

Wait: what about extra memory from storing 5 strings at every node? Store **integer IDs or pointers** to a shared string table instead of copying full text at every node, and cap maximum prefix depth at ~50 characters. Memory stays tiny while lookups stay `O(L)`.

### 2. Async Offline Aggregation (Never Write Every Keystroke!)

Why shouldn't we increment counters in the live Trie on every search?
1. **Lock contention:** Updating shared Top-K lists under 100K reads/sec causes locks and p99 latency spikes.
2. **Garbage data:** Half-typed keystrokes (`"syste"`) aren't real queries; only log **submitted searches** (or heavily sampled logs, e.g., 1 in 10 searches).
3. **Time decay:** Give today's searches higher weight than last month's (`score = 0.7 * recent + 0.3 * historical`) so stale trends fade out naturally.

### 3. Client Debouncing + Browser & CDN Caching

Most users type 5 characters per second. Sending a network request on every single character wastes bandwidth and battery.
- **Client debouncing (100–200 ms):** Wait until the user pauses typing for 150 ms before firing the API call; cancel any in-flight older request (`AbortController`).
- **Browser & CDN caching:** Short 1-to-3 letter prefixes (`"i"`, `"ip"`, `"iph"`) make up a huge share of traffic and change slowly. Setting `Cache-Control: max-age=300` lets Edge CDNs serve over 50% of requests before they ever touch our Trie servers!

### 4. Sharding the Trie by Prefix

What if your global multi-language Trie grows to 100 GB and no longer fits on one machine? Shard by prefix range—not naively 1 shard per letter (`a`..`z`), because `'s'` and `'c'` have 20× more queries than `'x'` and `'z'`!

```mermaid
flowchart TD
    Req["Query: 'system'"] --> Router["Prefix Range Router (Shard Map)"]
    Router -->|"a - c"| S1["Shard 1 (Replicas)"]
    Router -->|"d - m"| S2["Shard 2 (Replicas)"]
    Router -->|"n - sa"| S3["Shard 3 (Replicas)"]
    Router -->|"sb - z"| S4["Shard 4 (Replicas)"]
```

Use a **Shard Map Manager** that inspects historical query distribution and balances prefix ranges evenly (for example, `'a'-'c'`, `'sa'-'si'`, `'sj'-'sz'`, `'u'-'z'`). Replicate every shard across multiple nodes for read throughput and fault tolerance.

---

## Easy way to remember this

Think of a **phonebook with sticky notes on every tab**. Instead of flipping through 500 pages under "S" every time someone asks for popular "S" names, a librarian reads yesterday's call logs overnight, writes the Top 5 names on a sticky note stuck right on the "S", "Sy", and "Sys" tabs, and swaps in the updated binder every hour.

---

## Hands-On Labs

Both labs run with only the Python 3 standard library.

### Lab A: In-Memory Trie with Pre-Computed Top-K Cache & Atomic Snapshot Swap

```python
class TrieNode:
    __slots__ = ("children", "top_k")

    def __init__(self):
        self.children = {}
        self.top_k = []  # list of (query, score), sorted highest score first


class TopKTrie:
    def __init__(self, k=5):
        self.root = TrieNode()
        self.k = k

    def insert(self, query, score):
        node = self.root
        for ch in query:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
            # Maintain pre-computed Top-K list at every prefix node
            filtered = [item for item in node.top_k if item[0] != query]
            filtered.append((query, score))
            filtered.sort(key=lambda x: (-x[1], x[0]))
            node.top_k = filtered[: self.k]

    def autocomplete(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return []
            node = node.children[ch]
        return [q for q, _ in node.top_k]


class AutocompleteService:
    def __init__(self, k=3):
        self.k = k
        self.live_trie = TopKTrie(k=k)

    def rebuild_and_swap(self, aggregated_counts, blocked_words):
        new_trie = TopKTrie(k=self.k)
        for query, score in aggregated_counts.items():
            if any(bad in query for bad in blocked_words):
                continue
            new_trie.insert(query.lower(), score)
        # Atomic pointer swap: zero lock contention for readers!
        self.live_trie = new_trie

    def query(self, prefix):
        return self.live_trie.autocomplete(prefix.lower())


svc = AutocompleteService(k=3)
logs = {
    "system design": 950,
    "system monitor": 420,
    "systematic review": 310,
    "system update": 600,
    "system hack badword": 9999,
}
svc.rebuild_and_swap(logs, blocked_words={"badword"})

res = svc.query("sys")
assert res == ["system design", "system update", "system monitor"]
assert svc.query("xyz") == []
print("Lab A PASS: Pre-computed Top-3 Trie returned", res)
```

### Lab B: Client Debouncer & Prefix-Range Shard Router

```python
class Debouncer:
    def __init__(self, delay_ms=150):
        self.delay_ms = delay_ms

    def fired_queries(self, keystrokes):
        """keystrokes: list of (timestamp_ms, prefix). Fires only after quiet pause."""
        fired = []
        for i, (ts, text) in enumerate(keystrokes):
            is_last = i == len(keystrokes) - 1
            if is_last or (keystrokes[i + 1][0] - ts) >= self.delay_ms:
                fired.append(text)
        return fired


class PrefixShardRouter:
    def __init__(self, ranges):
        # ranges: sorted list of (max_prefix_inclusive, shard_id)
        self.ranges = ranges

    def route(self, prefix):
        key = prefix.lower()
        for upper_bound, shard_id in self.ranges:
            if key <= upper_bound:
                return shard_id
        return self.ranges[-1][1]


debouncer = Debouncer(delay_ms=150)
events = [(0, "s"), (50, "sy"), (100, "sys"), (300, "syst"), (340, "syste"), (390, "system")]
sent = debouncer.fired_queries(events)
# Only "sys" (followed by 200ms pause) and final "system" hit the server!
assert sent == ["sys", "system"]

router = PrefixShardRouter([("c~", "shard-1"), ("m~", "shard-2"), ("sa~", "shard-3"), ("z~", "shard-4")])
assert router.route("apple") == "shard-1"
assert router.route("sand") == "shard-3"
assert router.route("system") == "shard-4"
print("Lab B PASS: Debouncer cut 6 keystrokes to", len(sent), "& shard router balanced prefixes")
```

### 3 quick variations to try

1. **Exponential time decay:** Combine two log windows (`0.7 * today + 0.3 * last_week`) inside `rebuild_and_swap` so breaking trends rise fast.
2. **Prefix cache layer:** Wrap `AutocompleteService.query` with a tiny LRU cache for prefixes of length ≤ 3 and count cache hits.
3. **Top-K memory optimization:** Store integer query IDs inside `node.top_k` and resolve them through a shared `id_to_query` list on read.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do you make breaking news (like an earthquake) appear in autocomplete in 2 minutes instead of waiting 1 hour?**  
   Keep the hourly batch Trie as the base, and add a tiny **real-time trending overlay** fed by a 5-minute streaming window (Flink/Spark Streaming). At query time, merge the tiny trending list with the Trie's Top-5 in under 1 ms.

2. **How do you remove an illegal or offensive suggestion immediately without waiting for the next batch build?**  
   Place a lightweight **Blocklist Filter** (in-memory hash set pushed via config service) in front of the Trie Query Server. Even if a bad term exists in the current snapshot, the filter strips it out instantly until the next snapshot drops it permanently.

3. **What if the user makes a small typo, like typing `"systme"` instead of `"system"`?**  
   Generate common 1-edit-distance variants (or keep a pre-built typo-to-canonical map for top queries) on the server when the exact prefix returns too few results, and blend those fallback suggestions in.

4. **How do you support multi-language autocomplete (English, Hindi, Japanese, Arabic)?**  
   Store UTF-8 / Unicode code points as Trie edges and route requests by `(language, country)` to separate language-specific Tries. That keeps each Trie smaller, avoids mixing scripts, and surfaces locally relevant trends.

5. **Why not just use Redis Sorted Sets (`ZRANGEBYLEX`) instead of a custom in-memory Trie?**  
   Redis works well for small-to-medium apps, but `ZRANGEBYLEX` sorts alphabetically rather than by popularity score, forcing extra lookups or multiple keys per prefix. A dedicated in-memory Trie with pre-computed Top-K per node gives predictable sub-millisecond reads and tighter RAM control at huge scale.

---

## 30-second chapter cheat sheet

- **Core data structure:** In-memory **Trie** with **pre-computed Top-K** cached at every node → `O(L)` lookup (<50 ms end-to-end).
- **Write path:** Never update the live Trie per keystroke! Stream submitted searches to Kafka → offline batch aggregation + time decay + safety filter → **atomic Trie snapshot swap**.
- **Cut traffic by 60%+:** Use **150 ms client debouncing** + **Browser/CDN caching** for short prefixes.
- **Scaling memory:** Shard the Trie by balanced **prefix ranges** (using a Shard Map) rather than evenly by alphabet letter.
- **Urgent removals:** Use a live in-memory blocklist filter in front of the Trie servers.

**Next chapter — Practice 9 — Design a Web Crawler.**

---

## Technical References

- [Google Search Blog: How Google Autocomplete Works](https://blog.google/products/search/how-google-autocomplete-works-search/)
- [Trie Data Structure Overview (Wikipedia)](https://en.wikipedia.org/wiki/Trie)
- [Elasticsearch Suggesters & Completion Trie Architecture](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-suggesters.html)
- [MDN Web Docs: HTTP Caching (`Cache-Control`)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [Cloudflare Learning: What Is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)
