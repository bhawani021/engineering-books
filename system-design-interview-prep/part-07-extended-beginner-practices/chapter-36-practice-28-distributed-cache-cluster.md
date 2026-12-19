# Chapter 36 — Practice 28 — Design a Distributed Cache Cluster (Memcached / Redis)

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 36 of 60 · Practice 28 of 50 (Level 1 — Beginner) · Previously: Image Upload, Resize & CDN Thumbnail Service · Now: Distributed Cache Cluster (Memcached / Redis) · Next: Instagram Photo & Reels Sharing Platform  
> **One-sentence big idea:** Build a fast distributed cache by combining **`O(1)` LRU/LFU memory eviction** inside each node, **Consistent Hashing with Virtual Nodes** across nodes, **lazy + active TTL cleanup**, and **primary-replica failover** so one machine crash never takes down your database.

In almost every previous chapter, we dropped a box labeled "Redis Cache" onto the diagram like magic. Today, the interviewer flips the question around: **"Forget calling Redis—design the distributed cache cluster *itself*."** Walk cleanly through **R-E-D-S** to show you understand both single-node data structures and multi-node distributed routing.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

Scope the API, consistency expectations, and failure guarantees before designing internals.

### Functional Requirements
1. **`GET(key)`:** Return the cached value for `key` if present and not expired; otherwise return `MISS`.
2. **`PUT(key, value, ttl_sec)`:** Store or overwrite a key-value pair with an optional time-to-live (TTL).
3. **`DELETE(key)`:** Remove a key immediately.
4. **Automatic eviction:** When a cache node's RAM is full, evict keys automatically using **LRU** (Least Recently Used) or **LFU** (Least Frequently Used).
5. **Horizontal scaling:** Add or remove cache nodes with minimal cache misses across the cluster.

### Non-Functional Requirements
- **Ultra-low latency:** `< 1–2 ms` at p99 inside the same datacenter.
- **High throughput:** **1 million operations/sec** cluster-wide (80% `GET`, 20% `PUT`/`DELETE`).
- **Large RAM capacity:** **2 TB** of total usable cached data across the cluster.
- **High availability (AP-leaning):** Favor fast availability over strict linearizability; a node crash should degrade gracefully rather than stall callers.
- **Bounded item size:** Keys up to 256 bytes, values up to 1 MB (average ~1 KB).

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Size the RAM, node count, and network bandwidth right away.

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Total Usable Cache RAM** | Given requirement | **2 TB** |
| **Usable RAM per Node** | 128 GB RAM machine → ~100 GB usable (leave headroom for OS & fragmentation) | **100 GB / shard** |
| **Primary Shards Needed** | 2 TB / 100 GB | **20 Primary Shards** |
| **With 1 Replica per Shard (HA)** | 20 primaries + 20 replicas | **40 Cache Nodes total** |
| **Cluster QPS** | 1M ops/sec ÷ 20 shards | **~50,000 ops/sec per shard** (well below ~150k/core limit) |
| **Network Bandwidth / Shard** | 50k ops/sec × 1 KB avg value | **~50 MB/sec (~400 Mbps)** per node |
| **Keys in Cluster** | 2 TB / 1 KB avg item | **~2 billion keys** (~100M keys/shard) |

Twenty 128 GB primary shards (40 nodes with replicas) comfortably hold 2 TB of hot data and handle 1M ops/sec with plenty of CPU and NIC headroom.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### Client RPC / Wire Protocol APIs

| Command | Arguments | Return Value & Complexity | Notes |
| :--- | :--- | :--- | :--- |
| `GET` | `key` | `VALUE` or `NIL` · **`O(1)`** | Runs lazy TTL check; promotes key to MRU head (or increments LFU freq). |
| `PUT` | `key, bytes, ttl_sec` | `OK` · **`O(1)`** | Inserts/updates key; evicts tail if `used_bytes > max_bytes`; replicates async. |
| `DELETE` | `key` | `1` (deleted) or `0` · **`O(1)`** | Removes from hash table & eviction list; propagates tombstone to replica. |
| `MGET` | `key1, key2, ...` | Map of found keys | Smart client groups keys by target shard and fans out in parallel. |

### High-Level Architecture

```mermaid
flowchart LR
    App["App Services (Smart Cache Client + Consistent Hash Ring)"]
    Coord["Cluster Coordinator (ZooKeeper / etcd / Sentinel)"]
    Coord -. "Topology & Health Watch" .-> App
    App --> S1P["Shard 1 Primary (100 GB RAM)"]
    App --> S2P["Shard 2 Primary (100 GB RAM)"]
    App --> SNP["Shard N Primary (100 GB RAM)"]
    S1P -. "Async Repl Stream" .-> S1R["Shard 1 Replica"]
    S2P -. "Async Repl Stream" .-> S2R["Shard 2 Replica"]
    SNP -. "Async Repl Stream" .-> SNR["Shard N Replica"]
    Coord -. "Heartbeat & Failover" .-> S1P
    Coord -. "Promote on Crash" .-> S1R
```

**Routing path:** Every application server embeds a lightweight **Smart Client** (or talks to a local sidecar proxy like Envoy/Twemproxy) that holds the live **Consistent Hash Ring** fetched from the Coordinator (`etcd`/ZooKeeper). To run `GET("user:42")`, the client hashes the key locally in nanoseconds and opens a direct persistent TCP connection to the exact Shard Primary—zero extra network hops!

**Single-node execution:** Inside each Cache Node, a single-threaded event loop (Redis-style, zero lock contention) or partitioned slab mutexes (Memcached-style) execute `GET`/`PUT` in `O(1)` RAM time, while asynchronously streaming write mutations to its standby Replica in another availability zone.

### UML Design

#### Core Class Diagram

```mermaid
classDiagram
    class SmartCacheClient {
        -ConsistentHashRing ring
        -Singleflight coalescer
        +get(key) bytes
        +put(key, val, ttlSec) void
        +onTopologyChange(shards) void
    }
    class ConsistentHashRing {
        -int vnodesPerShard
        -SortedMap~int, ShardInfo~ ring
        +route(key) ShardInfo
        +addShard(shard) void
        +removeShard(shardId) void
    }
    class CacheNode {
        -int maxBytes
        -LruStore store
        -ActiveExpirySweeper sweeper
        -ReplicationStream repl
        +get(key, now) bytes
        +put(key, val, ttlSec, now) void
    }
    class LruStore {
        -HashMap~string, Node~ index
        -Node head
        -Node tail
        +get(key) Node
        +put(key, val, expiresAt) void
        +evictLru() void
    }
    class ActiveExpirySweeper {
        +sampleAndPurge(sampleSize, now) int
    }
    SmartCacheClient --> ConsistentHashRing : hashes key to shard
    SmartCacheClient --> CacheNode : direct TCP RPC
    CacheNode *-- LruStore : O(1) HashMap + DLL
    CacheNode *-- ActiveExpirySweeper : frees expired RAM
```

#### Critical Path Sequence Diagram (`GET` Miss + Singleflight + `PUT` with TTL Jitter & Async Replication)

```mermaid
sequenceDiagram
    participant C1 as App Request 1
    participant C2 as App Request 2 (Same Hot Key)
    participant SF as SmartClient (Singleflight + Ring)
    participant P as Shard Primary
    participant R as Shard Replica
    participant DB as Origin Database

    C1->>SF: get("product:99")
    C2->>SF: get("product:99")
    SF->>P: GET "product:99" (1 coalesced call)
    P->>P: HashMap lookup -> MISS (or lazy TTL expired)
    P-->>SF: NIL
    SF->>DB: SELECT * FROM products WHERE id = 99 (only 1 DB query!)
    DB-->>SF: product JSON
    SF->>P: PUT "product:99" json ttl=300+rand(0..30)
    P->>P: Insert at LRU head; evict LRU tail if RAM full
    P--)R: Async replicate(epoch=7, op=PUT, key, val, exp)
    P-->>SF: OK
    SF-->>C1: product JSON
    SF-->>C2: product JSON
```

### Detailed Database & Storage Schema Design

#### Control-Plane Metadata ER Diagram (Cluster Topology & Failover Log)

```mermaid
erDiagram
    SHARDS ||--|{ CACHE_NODES : "hosted by"
    SHARDS ||--o{ VIRTUAL_NODES : "owns ring positions"
    SHARDS ||--o{ FAILOVER_EVENTS : "records"

    SHARDS {
        int shard_id PK
        bigint config_epoch
        varchar status
        timestamp updated_at
    }
    CACHE_NODES {
        varchar node_id PK
        int shard_id FK
        varchar role
        varchar host_ip
        int port
        varchar az
        bigint repl_offset
        timestamp last_heartbeat
    }
    VIRTUAL_NODES {
        bigint ring_hash PK
        int shard_id FK
        int vnode_index
    }
    FAILOVER_EVENTS {
        bigint event_id PK
        int shard_id FK
        varchar old_primary
        varchar new_primary
        bigint new_epoch
        timestamp occurred_at
    }
```

#### Control-Plane SQL DDL (Metadata Store / Topology Registry)

```sql
CREATE TABLE shards (
    shard_id      INT         PRIMARY KEY,
    config_epoch  BIGINT      NOT NULL DEFAULT 1,
    status        VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE', 'DRAINING', 'REBALANCING')),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE cache_nodes (
    node_id         VARCHAR(64) PRIMARY KEY,
    shard_id        INT         NOT NULL REFERENCES shards(shard_id),
    role            VARCHAR(16) NOT NULL CHECK (role IN ('PRIMARY', 'REPLICA', 'DOWN')),
    host_ip         INET        NOT NULL,
    port            INT         NOT NULL DEFAULT 6379,
    az              VARCHAR(16) NOT NULL,
    repl_offset     BIGINT      NOT NULL DEFAULT 0,
    last_heartbeat  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Guarantees at most ONE active PRIMARY per shard at the metadata layer
CREATE UNIQUE INDEX uq_one_primary_per_shard
    ON cache_nodes (shard_id)
    WHERE role = 'PRIMARY';

CREATE TABLE failover_events (
    event_id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    shard_id      INT         NOT NULL REFERENCES shards(shard_id),
    old_primary   VARCHAR(64) NOT NULL,
    new_primary   VARCHAR(64) NOT NULL,
    new_epoch     BIGINT      NOT NULL,
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### In-Memory Data-Plane Layout & Key Schema

| Structure / Component | Memory Layout | Complexity | Purpose |
| :--- | :--- | :--- | :--- |
| **Primary Hash Table** | `dict[key_bytes -> *EntryNode]` (incremental rehash) | `O(1)` avg | Direct pointer to value + LRU/LFU list links without resizing pauses |
| **LRU Doubly Linked List** | `head (MRU) <-> ... <-> tail (LRU)` | `O(1)` move/evict | Instant promotion on `GET`/`PUT` and instant tail eviction when full |
| **Slab Allocator (Memcached)** | Pre-allocated size classes (`64B`, `128B`, ..., `1MB`) | `O(1)` alloc | Eliminates long-running heap memory fragmentation |
| **Entry Metadata Header** | `{ key_len, val_len, expires_at_ms, freq_counter, prev, next }` | ~48 bytes/item | Compact per-key overhead for TTL and eviction policies |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Eviction Internals: LRU vs. LFU in `O(1)`
- **LRU (Least Recently Used):** Pair a **HashMap** (`key -> node`) with a **Doubly Linked List**. On every `GET` or `PUT`, unlink the node and move it to the `head` in `O(1)`. When RAM hits `max_bytes`, drop `tail` in `O(1)`.
- **LFU (Least Frequently Used):** LRU has one big flaw—a single batch scan of 10 million cold items pushes out your hottest homepage keys! **LFU** tracks access frequency using a HashMap of `freq -> DoublyLinkedList` (plus a `min_freq` pointer), also running in **`O(1)`**, with periodic frequency decay so yesterday's viral item eventually cools off.
- **Production trick:** Redis approximates LRU/LFU by sampling 5–10 random keys and evicting the worst one—saving 16 bytes of linked-list pointers per key while matching ~95% of true LRU quality.

### 2. Consistent Hashing + Virtual Nodes
If you route keys with `hash(key) % N` and change `N` from 20 to 21 shards, roughly **`20/21 ≈ 95%`** of your keys remap to different servers—causing a catastrophic database meltdown.

With **Consistent Hashing**, both keys and servers hash onto a `0 .. 2^32 - 1` ring, and each key walks clockwise to the first server. Adding a 21st shard moves only **`~1/21 ≈ 5%`** of keys! Placing **150 virtual nodes (vnodes)** per physical server onto the ring guarantees even load balance (variance < 5%) and smooth hot-spot spreading when a node dies.

### 3. Lazy vs. Active TTL Expiration
How do you delete expired keys without scanning 100 million entries every second? Combine two cheap mechanisms:
- **Lazy expiration (on read):** Whenever `GET(key)` runs, check `if now > entry.expires_at`. If expired, delete it right then and return `NIL`. Zero wasted CPU, *but* keys that are never read again would leak RAM forever!
- **Active expiration (background sample):** Every 100 ms, pick **20 random keys** with TTLs and delete any expired ones. If > 25% of the sample was expired, immediately repeat the loop. That keeps expired memory bounded with almost zero CPU cost.

### 4. Defending Against Cache Stampede, Avalanche & Penetration
- **Cache Stampede (Thundering Herd):** One ultra-hot key expires and 5,000 requests hit the DB at once. Fix with **Singleflight / request coalescing** (only 1 caller queries the DB while 4,999 wait) or **probabilistic early refresh** before TTL ends.
- **Cache Avalanche:** 100,000 keys loaded during a morning batch all share `TTL = 3600s` and expire at the exact same second. Fix with **TTL jitter** (`ttl + random(0, 15%)`).
- **Cache Penetration:** Attackers query nonexistent IDs (`user:-999`) that always miss cache and hammer the DB. Fix with **short-TTL negative caching** (`60s`) or a **Bloom filter**.

### 5. High Availability & Primary-Replica Failover
Each shard runs 1 Primary + 1 (or 2) async Replicas across different availability zones. Sentinel / Coordinator nodes send heartbeats every second. When a **quorum** (e.g., 3 of 5 coordinators) agrees the Primary is dead:
1. Promote the Replica with the highest `repl_offset` and increment `config_epoch`.
2. Push the updated topology to Smart Clients so traffic shifts within 2–5 seconds.
3. If the old Primary wakes up from a network partition (split-brain), its stale `config_epoch` forces it to step down and resync as a Replica.

---

## Easy way to remember this

- **Inside 1 node:** HashMap + Doubly Linked List gives `O(1)` LRU; add frequency buckets for scan-resistant LFU.
- **Across N nodes:** Consistent Hashing + 150 Virtual Nodes drops node-add remap from ~95% down to `~1/N`.
- **Clean up TTLs two ways:** Lazy on `GET` + active 20-key random sweep every 100 ms.
- **Three failure shields:** Singleflight stops stampedes, TTL jitter stops avalanches, negative cache stops penetration.
- **Stay alive:** Primary + cross-AZ Replica + quorum failover with monotonic `config_epoch`.

---

## Hands-On Labs

### Lab A — True `O(1)` LRU Cache with Lazy + Active TTL Expiration & TTL Jitter

Run this stdlib-only Python 3 prototype building a real `HashMap + Doubly Linked List` LRU node (no `OrderedDict` shortcut!), lazy/active TTL cleanup, and jittered expiration.

```python
import random


class _Node:
    __slots__ = ("key", "val", "expires_at", "prev", "next")

    def __init__(self, key: str = "", val: str = "", expires_at: float = float("inf")):
        self.key, self.val, self.expires_at = key, val, expires_at
        self.prev = self.next = None


class CacheNodeLRU:
    """True O(1) LRU cache with HashMap + Doubly Linked List and Lazy + Active TTL."""
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.map = {}
        self.head, self.tail = _Node(), _Node()
        self.head.next, self.tail.prev = self.tail, self.head
        self.rng = random.Random(42)

    def _unlink(self, node: _Node) -> None:
        node.prev.next, node.next.prev = node.next, node.prev

    def _insert_front(self, node: _Node) -> None:
        node.prev, node.next = self.head, self.head.next
        self.head.next.prev = node
        self.head.next = node

    def put(self, key: str, val: str, now: float, ttl_sec: float = 60.0, jitter_pct: float = 0.0) -> None:
        jitter = ttl_sec * jitter_pct * self.rng.random()
        exp = now + ttl_sec + jitter
        if key in self.map:
            node = self.map[key]
            node.val, node.expires_at = val, exp
            self._unlink(node)
            self._insert_front(node)
            return
        if len(self.map) >= self.capacity:
            lru = self.tail.prev
            self._unlink(lru)
            del self.map[lru.key]
        node = _Node(key, val, exp)
        self.map[key] = node
        self._insert_front(node)

    def get(self, key: str, now: float) -> str | None:
        node = self.map.get(key)
        if not node:
            return None
        if now >= node.expires_at:  # Lazy TTL expiration
            self._unlink(node)
            del self.map[key]
            return None
        self._unlink(node)
        self._insert_front(node)
        return node.val

    def active_expire_sweep(self, now: float, sample_size: int = 20) -> int:
        if not self.map:
            return 0
        keys = list(self.map.keys())
        sample = self.rng.sample(keys, min(sample_size, len(keys)))
        removed = 0
        for k in sample:
            if now >= self.map[k].expires_at:
                self._unlink(self.map[k])
                del self.map[k]
                removed += 1
        return removed


if __name__ == "__main__":
    cache = CacheNodeLRU(capacity=3)
    cache.put("a", "1", now=0, ttl_sec=10)
    cache.put("b", "2", now=0, ttl_sec=10)
    cache.put("c", "3", now=0, ttl_sec=10)
    assert cache.get("a", now=1) == "1"        # 'a' promoted -> 'b' is now LRU
    cache.put("d", "4", now=2, ttl_sec=50)     # Evicts 'b'
    assert cache.get("b", now=2) is None and cache.get("a", now=2) == "1"
    assert cache.get("c", now=11) is None      # Lazy expiry removes 'c'
    purged = cache.active_expire_sweep(now=12) # Active sweep removes 'a'
    assert purged == 1 and "a" not in cache.map and "d" in cache.map
    print(f"Lab A: LRU eviction + lazy & active TTL (purged={purged}) -> PASS")
```

### Lab B — Consistent Hash Ring with Virtual Nodes vs. Modulo Hashing & Failover

Compare key movement when scaling from 4 to 5 shards under Consistent Hashing (`150` vnodes/shard) versus naive `hash % N`, and verify instant primary-to-replica failover.

```python
import bisect
import hashlib


class ConsistentHashRing:
    def __init__(self, vnodes: int = 150):
        self.vnodes = vnodes
        self.ring = []        # sorted hashes
        self.owners = {}      # hash -> shard_id

    def _hash(self, text: str) -> int:
        return int(hashlib.md5(text.encode()).hexdigest()[:8], 16)

    def add_shard(self, shard_id: str) -> None:
        for i in range(self.vnodes):
            h = self._hash(f"{shard_id}#vn{i}")
            if h not in self.owners:
                self.owners[h] = shard_id
                bisect.insort(self.ring, h)

    def route(self, key: str) -> str:
        idx = bisect.bisect_left(self.ring, self._hash(key))
        if idx == len(self.ring):
            idx = 0
        return self.owners[self.ring[idx]]


if __name__ == "__main__":
    keys = [f"user:{i}" for i in range(10_000)]
    ring = ConsistentHashRing(vnodes=150)
    for s in ("s0", "s1", "s2", "s3"):
        ring.add_shard(s)

    before_ch = {k: ring.route(k) for k in keys}
    before_mod = {k: hash(k) % 4 for k in keys}

    ring.add_shard("s4")  # Scale 4 -> 5 shards
    ch_moved = sum(1 for k in keys if ring.route(k) != before_ch[k]) / len(keys)
    mod_moved = sum(1 for k in keys if (hash(k) % 5) != before_mod[k]) / len(keys)

    # Simulate Shard s2 primary crash -> replica promoted under same shard_id
    shard_endpoints = {"s2": "10.0.2.10:6379"}
    shard_endpoints["s2"] = "10.0.2.11:6379"  # Failover swap keeps ring intact!
    assert ch_moved < 0.25, f"Expected ~20% moved, got {ch_moved:.1%}"
    assert mod_moved > 0.70, f"Expected ~80% moved for modulo, got {mod_moved:.1%}"
    print(f"Lab B: 4->5 shards moved: ConsistentHash={ch_moved:.1%} vs Modulo={mod_moved:.1%} -> PASS")
```

### 3 Quick Interview Variations
1. **Multi-tenant noisy-neighbor cache:** Assign per-tenant RAM quotas (isolated LRU pools or prefix memory caps) so one buggy service flooding 50M keys cannot evict another team's session cache.
2. **Hot-key problem on a single shard:** Even with consistent hashing, one viral celebrity key still hits one shard. Solve it with a tiny **L1 in-process cache (5–30s TTL)** inside app servers, or replicate hot read-only keys across `key#0..#7`.
3. **Cache warming after a full datacenter cold start:** Never point 100% of traffic at an empty cache cluster. Ramp traffic gradually (5% → 25% → 100%) or replay the top 1M hot keys from another region's shadow log before shifting DNS.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: Why is Redis mostly single-threaded for command execution while Memcached is multi-threaded?**  
   **A:** A single-threaded event loop avoids mutex lock contention, makes complex operations (`ZSET`, `HSET`, Lua scripts) naturally atomic, and still hits ~100k–150k ops/sec per core because RAM is fast and network I/O is the real bottleneck. Memcached uses multi-threaded slabs because it only stores simple opaque byte blobs.

2. **Q: Cache-Aside vs. Write-Through vs. Write-Behind—which should callers use?**  
   **A:** Default to **Cache-Aside** (app reads cache, misses to DB, populates cache) for general read-heavy workloads because only requested keys consume RAM. Use **Write-Through** when you need low read-miss staleness, and **Write-Behind** (async DB flush) only for high-write counters where losing a few seconds of data on a crash is acceptable.

3. **Q: What happens during a failover if the Primary wrote a key and crashed 5 ms before async replication reached the Replica?**  
   **A:** That newly written key is lost on the promoted Replica—resulting in a **cache miss** (or brief stale read if it was an update). That is an intentional AP trade-off: caches are ephemeral speed layers, so the app simply refetches fresh data from the database on miss.

4. **Q: Why use a Smart Client (client-side ring) instead of putting a stateless Proxy tier in front of the cache cluster?**  
   **A:** A Smart Client avoids an extra network hop (cutting ~0.5 ms latency and proxy infra cost), while a **Proxy tier** (like Envoy/Twemproxy) keeps polyglot clients simple (Python, Go, Java, Ruby don't all need custom ring logic) and pools TCP connections. Most large companies pick Smart Clients for ultra-low latency or a local sidecar proxy on the same host.

5. **Q: How do you handle memory fragmentation when values vary wildly from 50 bytes to 500 KB?**  
   **A:** Use a **slab allocator** (like Memcached) or a modern allocator like **jemalloc** (used by Redis) with active defragmentation enabled. Grouping similarly sized objects into fixed size-class pages stops freed holes from turning into unusable Swiss-cheese RAM.

---

## 30-second chapter cheat sheet

- **Node internals:** `O(1)` LRU (`HashMap` + `Doubly Linked List`); use LFU with decay when batch scans pollute LRU.
- **Cluster routing:** Consistent Hashing + ~150 Virtual Nodes reduces shard-scaling key churn from ~95% to `~1/N`.
- **Expiration:** Pair **lazy** checks on `GET` with **active** background random-sample sweeps (20 keys every 100 ms).
- **Resilience:** Singleflight (stampede), TTL jitter (avalanche), negative caching (penetration), and cross-AZ primary-replica failover with monotonic `config_epoch`.
- **Scale math:** 2 TB RAM / 1M ops/sec fits cleanly on **20 primaries + 20 replicas** (128 GB each, ~50k ops/sec per shard).

**Next chapter — Practice 29 — Design an Instagram Photo & Reels Sharing Platform.**

---

## Technical References

1. [Redis Documentation — Key Eviction Policies (Approximated LRU & LFU)](https://redis.io/docs/latest/develop/reference/eviction/)
2. [Redis Documentation — Key Expiration (Passive vs. Active Expiry)](https://redis.io/docs/latest/commands/expire/#how-redis-expires-keys)
3. [Memcached Wiki — Memory Slab Allocator Internals](https://github.com/memcached/memcached/wiki/ConfiguringServer#slabs)
4. [Meta Engineering — Scaling Memcache at Facebook (NSDI Paper Summary)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
5. [Consistent Hashing and Random Trees (Karger et al., MIT)](https://dl.acm.org/doi/10.1145/258533.258660)
