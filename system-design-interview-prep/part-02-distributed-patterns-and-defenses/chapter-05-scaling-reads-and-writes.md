# Chapter 5 — Scaling Reads and Writes

*System Design Interview Preparation: From Zero to Offer · Part 2 — Must-Know Distributed Patterns & Interview Defenses*  
**Bhawani Shanker**

> **Where we are:** Step 5 of 60 · Part 2 (Core Patterns) · Previously: Core Building Blocks (Load Balancers, Caches, Databases, Queues) · Now: Scaling Reads and Writes · Next: Reliability, Consistency, and Trade-Offs  
> **One-sentence big idea:** Scale reads by avoiding disk work (indexes, caches, replicas, CQRS), and scale writes by splitting or deferring work (queues, batching, sharding, consistent hashing).

---

Imagine a tiny neighborhood coffee shop with one barista and one cash register. On a quiet Tuesday morning, everything feels fast and effortless. Now imagine a busload of 200 tourists walks in at once—most just want to read the menu, and 50 want to place custom orders right now.

A single database server hits the exact same wall. Most real apps start on one machine and run smoothly until traffic grows. When that happens in an interview, your job is not to panic or throw buzzwords at the board—it is to ask one calm question: **"Are we bottlenecked on reads, on writes, or on one super-popular key?"**

---

## 1. The 4 Read-Scaling Levers

Most consumer apps are read-heavy. Think of Twitter, Instagram, or Amazon: people read 10 to 100 times more often than they write. Pull these four levers in order, from cheapest to heaviest:

1. **Database Indexes (Look up, do not scan):** Without an index, the database reads every row from top to bottom like flipping every page of a textbook. A B-Tree index works like the index at the back of the book—turning a slow scan into a few hops.
2. **Caching (Skip the database):** Keep hot responses in RAM using Redis or Memcached, or at the network edge using a CDN. If 90% of reads hit the cache, your database load instantly drops by 10×.
3. **Read Replicas (Clone the reader):** Send all writes to one primary database and stream copies to several read-only replicas. Great for read scale, with one catch: **replication lag** (a replica can be milliseconds to seconds behind).
4. **CQRS (Command Query Responsibility Segregation):** Separate the write model from the read model. Writes land in a clean normalized table, while a background worker builds fast, pre-joined read views (like a search index or feed table).

| Read Lever | Best For | Effort | Main Trade-Off |
| :--- | :--- | :--- | :--- |
| **Indexes** | Slow `WHERE` / `ORDER BY` queries | Low | Slightly slower writes; extra disk/RAM |
| **Caching (Redis / CDN)** | Repeated reads of the same data | Low–Med | Stale data and cache invalidation |
| **Read Replicas** | High overall read QPS | Medium | Eventual consistency (replication lag) |
| **CQRS** | Complex dashboards, feeds, search | High | More moving parts; async sync delay |

```mermaid
flowchart LR
    C["Client Read"] --> CDN["CDN (Static / Edge)"]
    CDN -->|Cache Miss| API["API Server"]
    API --> Redis["Redis Cache (Hot Keys)"]
    Redis -->|Cache Miss| RR1["Read Replica 1"]
    Redis -->|Cache Miss| RR2["Read Replica 2"]
    Primary["Primary DB (Writes)"] -.->|Async Replication| RR1
    Primary -.->|Async Replication| RR2
```

---

## 2. The 4 Write-Scaling Levers

Read replicas do not help when your primary database is drowning in writes. Every replica still has to replay every single write! To scale writes, you either smooth them out, combine them, or split them across machines:

1. **Async Queues (Buffer the spike):** Instead of making the user wait while you write to five tables, push an event into Kafka or SQS and return `202 Accepted`. Background workers drain the queue at a steady pace your database can survive.
2. **Batching (Fewer trips, bigger trucks):** Writing 1,000 tiny rows one by one burns 1,000 network round-trips and disk flushes. Grouping them into one batch insert often increases throughput by 10× to 50×.
3. **Sharding / Partitioning (Split the data):** Divide rows across multiple primary databases using a **shard key** (for example, `user_id` or `tenant_id`). Now 8 shards can handle roughly 8× the write throughput and storage.
4. **Consistent Hashing + Virtual Nodes (Move less data when resizing):** Naive sharding uses `hash(key) % N`. When you change `N` from 4 to 5, almost 80% of keys move to a new server! **Consistent hashing** places shards on a logical ring (`0` to `2^32 - 1`), so adding a shard only moves about `1/N` of the keys. Adding **virtual nodes** (e.g., 100 points per physical shard on the ring) prevents unlucky lopsided splits.

| Write Lever | Best For | Speedup Mechanism | Main Trade-Off |
| :--- | :--- | :--- | :--- |
| **Async Queue** | Flash sales, log ingestion, emails | Smooths bursts into steady flow | Eventual processing; need retries/DLQ |
| **Batching** | Analytics, telemetry, feed writes | Amortizes network + disk `fsync` cost | Adds tiny wait window (e.g., 50–200ms) |
| **Sharding** | Sustained writes beyond 1 primary | Horizontal write + storage scale | Hard cross-shard joins and transactions |
| **Consistent Hashing** | Cache clusters & dynamic shards | Only `~1/N` keys move on resize | Needs ring metadata + virtual nodes |

### Picking a Sharding Strategy in 15 Seconds

When an interviewer asks *"How will you partition the table?"*, you have three main choices:

- **Range-based sharding** (e.g., `A–F` on Shard 1, `G–M` on Shard 2): Great for range queries (`WHERE date BETWEEN ...`), but terrible for even traffic because today's date shard takes 100% of new writes!
- **Hash-based sharding** (e.g., `hash(user_id)`): Spreads writes evenly across every shard, which prevents write hotspots, at the cost of making range scans hit every shard.
- **Directory-based sharding** (a lookup table mapping `tenant_id → shard_id`): Maximum flexibility for moving giant enterprise customers to dedicated shards, at the cost of one extra lookup (usually cached in RAM).

```mermaid
flowchart TD
    W["Write Requests (Spike)"] --> Q["Message Queue (Kafka / SQS)"]
    Q --> Worker["Batch Writer Workers"]
    Worker --> Router["Consistent Hash Ring (Virtual Nodes)"]
    Router --> S1["Shard 1 (Primary)"]
    Router --> S2["Shard 2 (Primary)"]
    Router --> S3["Shard 3 (Primary)"]
```

---

## 3. Defeating Hot Keys (The Celebrity Problem)

Sharding looks perfect on paper—until Taylor Swift posts a photo or a flash sale starts for one sneaker. Suddenly 50% of your traffic hits **one single key** (`user:taylor` or `item:sneaker_99`). Even with 100 shards, one poor machine melts down while the other 99 sit idle.

Think of a highway with 10 toll booths where every driver is forced to use Booth #3. Adding 20 more booths does nothing until you send cars to other lanes. Here are the three interview-ready fixes for hot keys:

- **Local In-Memory Cache (L1 Cache):** Cache ultra-hot keys right inside each API server's RAM for 1–5 seconds. Now 100 app servers absorb the storm instead of hammering one Redis shard.
- **Key Salting (Split the key):** Instead of storing `views:sneaker_99` on one shard, append a random suffix from `0` to `K-1` (`views:sneaker_99#0` through `#9`). Writes spread across 10 shards; reads sum the 10 buckets (or read from any random replica bucket for read-heavy keys).
- **Dedicated Isolation & Request Coalescing:** Detect hot tenants or celebrities automatically and pin them to a dedicated cache cluster. On a cache miss, use **singleflight** (request coalescing) so 1,000 simultaneous requests for the same expired key trigger only **one** database query instead of 1,000!

### Read vs. Write Hot Keys: Know the Difference

- **Read hot key** (100k people viewing one viral post): Solved cleanly with **CDN + L1 in-memory cache + read replicas of the cache key**.
- **Write hot key** (100k people liking one viral post per second): Solved with **key salting (`post:123#0..9`)** or **in-memory aggregation** (buffer increments in RAM for 1 second, then flush one `+850` update to the DB).

### What to Say When an Interviewer Probes Your Scaling Order

Never jump straight to sharding in minute 10. Walk up the ladder one rung at a time and name the exact reason for each step:

1. *"First, I'll check slow queries and add composite indexes for our top read paths."*
2. *"Next, I'll put Redis in front of hot lookups and a CDN in front of media—cutting DB reads by 90%."*
3. *"If read QPS still saturates CPU, I'll add read replicas and accept slight replication lag on non-critical reads."*
4. *"Only when a single primary hits its write ceiling or storage limit will I introduce async write queues, batching, and sharding with consistent hashing."*

That calm, four-step ladder shows real production maturity—and prevents you from painting yourself into a corner early in the interview.

> **Bonus rule of thumb:** Before adding a second database machine, check how far one good machine goes. A modern primary Postgres server on fast SSDs can comfortably serve 10,000+ indexed reads/sec and 2,000–5,000 simple writes/sec—so never claim you need 50 shards for a startup with 100k users!

```mermaid
flowchart LR
    Req["100k req/s for key:celebrity"] --> Salt["Salter (Append #0..#3)"]
    Salt --> K0["Shard A: key:celebrity#0"]
    Salt --> K1["Shard B: key:celebrity#1"]
    Salt --> K2["Shard C: key:celebrity#2"]
    Salt --> K3["Shard D: key:celebrity#3"]
```

---

## Easy way to remember this

- **Reads = "I-C-R-C"** → **I**ndex first, **C**ache hot data, **R**eplicate for volume, **C**QRS for complex views.
- **Writes = "Q-B-S-C"** → **Q**ueue spikes, **B**atch inserts, **S**hard across primaries, **C**onsistent hash with virtual nodes.
- **Hot key = "Salt it or cache it locally."** If one key breaks your shard, split the key into `K` buckets.

---

## Hands-on Lab A: Consistent Hashing + Virtual Nodes

Run this script to see why virtual nodes balance shards evenly and why adding a new shard moves far fewer keys than `hash(key) % N`.

```python
import bisect
import hashlib
from collections import Counter


def h32(text: str) -> int:
    return int(hashlib.md5(text.encode()).hexdigest()[:8], 16)


class HashRing:
    def __init__(self, nodes, vnodes=200):
        self.vnodes = vnodes
        self.ring = []
        self.owners = {}
        for node in nodes:
            self.add_node(node)

    def add_node(self, node):
        for i in range(self.vnodes):
            pos = h32(f"{node}#vn{i}")
            if pos not in self.owners:
                bisect.insort(self.ring, pos)
                self.owners[pos] = node

    def get_node(self, key: str) -> str:
        pos = h32(key)
        idx = bisect.bisect_left(self.ring, pos)
        if idx == len(self.ring):
            idx = 0
        return self.owners[self.ring[idx]]


keys = [f"user:{i}" for i in range(10000)]
nodes_4 = ["shard-1", "shard-2", "shard-3", "shard-4"]
nodes_5 = nodes_4 + ["shard-5"]

# Compare modulo hashing vs consistent hashing when scaling 4 -> 5 shards
mod_before = {k: nodes_4[h32(k) % 4] for k in keys}
mod_after = {k: nodes_5[h32(k) % 5] for k in keys}
mod_moved = sum(1 for k in keys if mod_before[k] != mod_after[k])

ring_before = HashRing(nodes_4, vnodes=200)
ring_after = HashRing(nodes_5, vnodes=200)
ch_before = {k: ring_before.get_node(k) for k in keys}
ch_after = {k: ring_after.get_node(k) for k in keys}
ch_moved = sum(1 for k in keys if ch_before[k] != ch_after[k])

counts = Counter(ch_after.values())
max_share = max(counts.values()) / len(keys)
print(f"Modulo moved: {mod_moved}/{len(keys)} | Ring moved: {ch_moved}/{len(keys)}")
print(f"Ring distribution (5 shards): {dict(counts)}")

assert mod_moved > 7000, "Modulo sharding should remap ~80% of keys"
assert 1500 < ch_moved < 2500, "Consistent hashing should remap ~20% of keys"
assert max_share < 0.25, "Virtual nodes should keep every shard near 20%"
print("PASS")
```

## Hands-on Lab B: Defeating a Hot Key with Salting

Run this script to watch a celebrity key overload one shard—and see how 16-bucket key salting smooths out the spike across all 4 shards.

```python
import hashlib
from collections import Counter


def shard_for(key: str, num_shards: int = 4) -> str:
    idx = int(hashlib.md5(key.encode()).hexdigest()[:8], 16) % num_shards
    return f"shard-{idx}"


# 10,000 requests: 50% hit one celebrity key, 50% are normal users
traffic = ["user:celebrity"] * 5000 + [f"user:{i}" for i in range(5000)]

unsalted_load = Counter(shard_for(k) for k in traffic)

salted_load = Counter()
salt_buckets = 16
for i, k in enumerate(traffic):
    routed_key = f"{k}#{i % salt_buckets}" if k == "user:celebrity" else k
    salted_load[shard_for(routed_key)] += 1

max_unsalted = max(unsalted_load.values()) / len(traffic)
max_salted = max(salted_load.values()) / len(traffic)
print(f"Unsalted max shard share: {max_unsalted:.1%} -> {dict(unsalted_load)}")
print(f"Salted   max shard share: {max_salted:.1%} -> {dict(salted_load)}")

assert max_unsalted > 0.55, "Unsalted hot key should overwhelm one shard"
assert max_salted < 0.35, "Salting should spread the hot key evenly"
print("PASS")
```

**Three practice ideas:**
1. Change `vnodes=200` to `vnodes=1` in Lab A and observe how lopsided the shard distribution becomes.
2. Add a `remove_node()` method to `HashRing` and verify that only keys from the removed shard relocate.
3. Extend Lab B so a hot-key detector automatically enables salting only when a single key exceeds 5% of recent traffic.

---

## 5 Realistic Interview Q&As

**Q1: Should I shard my database right away if I expect 10,000 reads per second?**  
**A:** No! Sharding adds cross-shard join headaches, rebalancing work, and operational complexity. For 10,000 reads/sec, proper indexes, a Redis cache, and 1–2 read replicas are much simpler and easier to maintain. Only shard when a single primary can no longer fit your data or handle your write QPS.

**Q2: How do I pick a good shard key?**  
**A:** Look for high cardinality (many unique values), even traffic distribution, and alignment with your most common queries. For a chat or e-commerce app, `user_id` or `order_id` is usually far better than `country` or `created_date`, which create hot shards.

**Q3: What breaks once you shard a relational database?**  
**A:** Three things hurt immediately: cross-shard `JOIN`s become slow, cross-shard ACID transactions become hard, and auto-increment IDs collide across shards. You solve those with denormalization, Saga/outbox patterns, and distributed ID generators like Snowflake IDs.

**Q4: Why do we need virtual nodes in consistent hashing?**  
**A:** With only 4 or 5 physical points on a ring, random hashing can easily give one server 45% of the ring and another just 8%. Giving each server 100–200 virtual positions averages out the gaps so every shard owns roughly an equal slice.

**Q5: If I salt a hot key into 10 buckets, what is the downside?**  
**A:** Reads become slightly more work if it is a counter (you must read and sum all 10 buckets, or aggregate them periodically in the background). That is why you only salt keys that are truly hot, not every key in the system.

---

## 30-second chapter cheat sheet

- **Read bottlenecks:** Index → Cache (CDN/Redis) → Read Replicas → CQRS.
- **Write bottlenecks:** Async Queue → Batching → Sharding → Consistent Hashing + Virtual Nodes.
- **Never shard first:** Exhaust vertical scaling, indexes, caching, and replicas before splitting primaries.
- **Consistent hashing:** Moving from `N` to `N+1` shards moves `~1/N` keys instead of almost everything.
- **Hot keys / celebrities:** Defeat with short-TTL local L1 caches, key salting (`key#0..K`), or isolated clusters.

**Next chapter — Reliability, Consistency, and Trade-Offs.**

---

## Technical References

1. [Amazon Dynamo Paper (Consistent Hashing & Virtual Nodes)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
2. [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html)
3. [AWS Builders' Library — Caching Challenges and Strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
4. [PostgreSQL Documentation — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
5. [Redis Documentation — Scaling with Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
