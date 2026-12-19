# Chapter 4 — Core Building Blocks Part 2: Data, Caching & Queues

*System Design Interview Preparation: From Zero to Offer · Part 1 — Start Here: How System Design Interviews Work & Core Building Blocks*  
**Bhawani Shanker**

> **Where we are:** Step 4 of 60 · Part 1 (Foundations & Building Blocks) · Previously: Core Building Blocks Part 1: Traffic & Compute · Now: Databases, indexes, sharding, caches, queues, and blob storage · Next: Scaling Reads and Writes  
> **One-sentence big idea:** Traffic boxes are easy to scale; real system design mastery comes from choosing the right storage engine, caching hot reads, and using queues to absorb write spikes safely.

---

## Why the right half of the whiteboard decides your offer

Remember our stateless app servers from Chapter 3? Scaling them is boring—you just add more machines.

**Data is where systems break.** You cannot just copy a database onto ten servers and hope everything stays in sync. Where should photos live? Should you pick PostgreSQL or DynamoDB? When do you add Redis or Kafka?

Think of your data layer like a restaurant kitchen:
- **Cache (Redis)** is the prep station right next to the chef (instant access to popular ingredients).
- **Database (SQL / NoSQL)** is the organized walk-in pantry (durable source of truth).
- **Object Storage (S3)** is the giant warehouse down the street (cheap storage for huge crates like videos).
- **Message Queue (Kafka / SQS)** is the order ticket rail (lets waiters take 50 orders during dinner rush without overwhelming the cooks).

```mermaid
flowchart LR
    App["Stateless App Servers"] --> Cache["Cache (Redis / Memcached)"]
    App --> DB["Primary DB (SQL or NoSQL)"]
    App --> Blob["Object Storage (S3 / GCS)"]
    App --> Q["Message Queue (Kafka / SQS)"]
    Q --> W["Async Workers"]
    W --> DB
```

---

## 1. SQL vs. NoSQL — Picking the Right Database

Never say *"NoSQL is faster than SQL"* in an interview—that is a myth. Pick based on **data shape, query patterns, and consistency needs**.

| Database Type | Everyday Analogy | Strengths | Real Examples & Best Use Cases |
| :--- | :--- | :--- | :--- |
| **SQL (Relational)** | Strict Excel spreadsheets linked by IDs | ACID transactions, complex joins, strong consistency | PostgreSQL, MySQL — payments, orders, bookings, user accounts |
| **Key-Value** | Giant coat-check locker (`ticket → coat`) | Microsecond lookups by single key, easy horizontal scale | Redis, DynamoDB — sessions, user preferences, carts |
| **Document** | Filing cabinet of flexible JSON folders | Schema evolves easily, nested objects stay together | MongoDB, Firestore — product catalogs, CMS, user profiles |
| **Wide-Column** | Massive append-only ledger grouped by partition key | Huge write throughput, time-series & partitioned scans | Cassandra, HBase, Bigtable — chat history, IoT logs, metrics |
| **Graph** | Red-string detective board connecting suspects | Fast multi-hop relationship queries (`friends of friends`) | Neo4j, Amazon Neptune — social graphs, fraud rings, recommendations |

**Golden interview shortcut:** Default to **PostgreSQL (SQL)** first! Switch to **NoSQL** only when you have a clear reason: massive write throughput (Cassandra), simple key-value access at huge scale (DynamoDB), flexible nested JSON (MongoDB), or deep multi-hop relationships (Graph).

---

## 2. Indexes: B-Tree vs. LSM-Tree (How Databases Stay Fast)

Without an index, finding one user in a 100-million-row table means reading every single row (full table scan). An index is like the alphabetical index at the back of a textbook.

Under the hood, almost every database uses one of two index structures:

- **B-Tree (used by PostgreSQL, MySQL):** Keeps sorted pages on disk and updates them **in place**.
  - *Analogy:* A neat paper binder where you open the right page and erase/write updates directly.
  - *Trade-off:* **Super fast reads and range queries**, slower random writes because updating disk pages in place takes extra work.
- **LSM-Tree — Log-Structured Merge-Tree (used by Cassandra, RocksDB, ScyllaDB):** Appends all new writes into RAM (**MemTable**) and flushes them as sequential immutable files (**SSTables**) merged in the background.
  - *Analogy:* Scribbling every new note at the bottom of a notepad (super fast!) and organizing them into clean folders once an hour.
  - *Trade-off:* **Blazing-fast writes**, slightly slower reads (may check multiple SSTables, helped by **Bloom Filters**).

---

## 3. Replication & Sharding (Scaling Databases)

When one database server hits its limit, you have two main levers:

1. **Replication (Copies for Reads & High Availability):**
   - **Leader–Follower (Primary–Replica):** All writes go to the **Leader**; the Leader copies changes to **Followers**, which serve read queries.
   - *Watch out for:* **Replication lag**—a user updates their profile and refreshes 50 ms later, reading stale data from a follower.
2. **Sharding / Partitioning (Splitting Data for Writes & Storage):**
   - When writes exceed ~10k/sec or data exceeds a few TB, split rows across multiple database shards using a **Shard Key** (e.g., `user_id` or `tenant_id`).
   - *Watch out for:* **Hot shards** (putting Justin Bieber on Shard 1 melts Shard 1!) and **cross-shard joins** (avoid them by picking a shard key matching your primary query).

```mermaid
flowchart TD
    App["App Server"] -->|"Writes"| P["Leader DB (Primary)"]
    P -->|"Async Copy"| R1["Read Replica 1"]
    P -->|"Async Copy"| R2["Read Replica 2"]
    App -->|"Reads"| R1
    App -->|"Reads"| R2
```

---

## 4. Caching Patterns (Redis & Memcached)

Remember Chapter 2: RAM is ~1,000× faster than SSD! A cache keeps the hot 20% of data in RAM so 80%+ of reads never hit the database.

| Pattern | How It Works | Pros | Cons / Watch-Out |
| :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy Loading)** | App checks cache → on miss, reads DB, writes to cache, returns data. Writes update DB and **delete** cache key. | Only caches actually requested data; survives cache outage gracefully | First request is a cache miss; brief stale window possible |
| **Write-Through** | App writes to Cache, and Cache synchronously writes to DB before returning. | Cache and DB stay tightly in sync; zero stale reads | Higher write latency (2 hops); caches data nobody may ever read |
| **Write-Back (Write-Behind)** | App writes to Cache and returns immediately; Cache flushes to DB asynchronously in batches. | Ultra-fast writes; great for counters/likes/gaming | **Data loss risk** if cache crashes before flushing to DB |

**Interview default:** Reach for **Cache-Aside + TTL (expiration)** + **LRU eviction** (evict Least Recently Used keys when RAM fills up) unless the prompt demands ultra-fast write batching.

```mermaid
sequenceDiagram
    participant App as App Server
    participant C as Redis Cache
    participant DB as Database
    App->>C: "1. GET user:42"
    C-->>App: "2. Cache Miss (null)"
    App->>DB: "3. SELECT * FROM users WHERE id=42"
    DB-->>App: "4. Row data"
    App->>C: "5. SET user:42 (TTL=300s)"
    Note over App,C: "Next 10,000 reads hit Redis directly!"
```

---

## 5. Message Queues (Kafka, SQS, RabbitMQ)

**Everyday analogy:** A restaurant ticket rail. Even if 40 hungry guests walk in at 7:00 PM sharp, waiters clip tickets onto the rail and return to guests instantly. Cooks pull tickets at a steady pace without panicking.

**Why draw a Message Queue:**
1. **Decoupling:** The upload service does not wait 30 seconds for video transcoding to finish—it drops a job into a queue and returns `202 Accepted` in 20 ms.
2. **Spike buffering (Load Leveling):** Absorbs 10× traffic bursts so your database never crashes.
3. **Retries & Fan-out:** If an email worker crashes, the message stays in the queue until retried (or moved to a **Dead Letter Queue**).

**Kafka vs. SQS in one sentence:** Use **SQS / RabbitMQ** for simple background task queues (send email, resize photo); use **Kafka** for high-throughput event streams where multiple consumers replay events in order (activity feeds, analytics, change logs).

---

## 6. Object / Blob Storage (Amazon S3, GCS)

**Everyday analogy:** A giant climate-controlled self-storage warehouse. You never store bicycles inside your tiny kitchen drawers—you store them in the warehouse and keep only the unit number on a sticky note.

**What it does:** Stores huge unstructured files—images, videos, PDFs, backups—with **11 nines (99.999999999%) durability** at pennies per GB.

**Classic interview rule:** **NEVER store photos or videos inside PostgreSQL!** Store the binary file in **S3**, put a **CDN** in front of S3 for fast downloads, and save only the small metadata row (`photo_id`, `user_id`, `s3_url`) in your database.

---

## Easy way to remember this

Use the **S-C-Q-B** checklist for the right side of every whiteboard ("**S**mart **C**hoices **Q**uickly **B**uild"):

- **S**torage (DB): Start with SQL (B-Tree, ACID); pick NoSQL (LSM/KV/Doc) for massive writes or simple lookups; add **Replicas** for reads and **Shards** for writes.
- **C**ache (Redis): Use **Cache-Aside + TTL** for hot read traffic.
- **Q**ueue (Kafka/SQS): Decouple slow work and smooth write spikes.
- **B**lob Storage (S3): Offload all large files (images, video, audio) out of the database.

---

## Hands-on Labs

### Lab A: Sharded Database + Cache-Aside Simulator

This script simulates 4 database shards behind a Cache-Aside layer, verifying high cache hit rates on hot keys and proving that invalidating the cache on writes prevents stale reads.

```python
class ShardedCacheSystem:
    def __init__(self, num_shards=4):
        self.shards = [{} for _ in range(num_shards)]
        self.cache = {}
        self.hits = 0
        self.misses = 0

    def _shard_id(self, key):
        return hash(key) % len(self.shards)

    def write(self, key, value):
        # Write to source of truth shard, then invalidate cache (Cache-Aside)
        self.shards[self._shard_id(key)][key] = value
        self.cache.pop(key, None)

    def read(self, key):
        if key in self.cache:
            self.hits += 1
            return self.cache[key]
        self.misses += 1
        val = self.shards[self._shard_id(key)].get(key)
        if val is not None:
            self.cache[key] = val
        return val

sys = ShardedCacheSystem(num_shards=4)
sys.write("user:1", "v1")
for _ in range(10):
    assert sys.read("user:1") == "v1"

# Update key -> must invalidate cache so next read sees "v2"
sys.write("user:1", "v2")
assert sys.read("user:1") == "v2"

hit_rate = sys.hits / (sys.hits + sys.misses)
assert hit_rate > 0.80
print(f"Cache hits: {sys.hits}, misses: {sys.misses}, hit rate: {hit_rate:.1%}")
print("PASS")
```

### Lab B: Message Queue Load-Leveling Simulator

This script compares direct database writes vs. a Message Queue buffer during a 5× traffic spike. Without a queue, requests above the DB's safe rate fail; with a queue, zero requests are dropped and workers drain the backlog smoothly.

```python
from collections import deque

def simulate_traffic(incoming_per_tick, db_capacity_per_tick, use_queue):
    queue = deque()
    dropped = 0
    processed = 0

    for batch in incoming_per_tick:
        if use_queue:
            queue.extend(range(batch))
            work = min(len(queue), db_capacity_per_tick)
            for _ in range(work):
                queue.popleft()
            processed += work
        else:
            accepted = min(batch, db_capacity_per_tick)
            processed += accepted
            dropped += max(0, batch - db_capacity_per_tick)

    # Drain remaining queued items after the spike subsides
    while queue:
        work = min(len(queue), db_capacity_per_tick)
        for _ in range(work):
            queue.popleft()
        processed += work

    return processed, dropped

# Normal traffic=10/tick, sudden 5x spike=50/tick, DB max capacity=15/tick
spike_traffic = [10, 50, 50, 10, 5, 5]
direct_ok, direct_dropped = simulate_traffic(spike_traffic, db_capacity_per_tick=15, use_queue=False)
queue_ok, queue_dropped = simulate_traffic(spike_traffic, db_capacity_per_tick=15, use_queue=True)

assert direct_dropped == 70
assert queue_dropped == 0 and queue_ok == sum(spike_traffic)
print(f"Direct DB dropped: {direct_dropped} | With Queue dropped: {queue_dropped}, total processed: {queue_ok}")
print("PASS")
```

### 3 Quick Practice Ideas
1. For an **E-commerce Checkout** system, list which tables belong in **SQL** (orders, payments), **Redis** (cart/session), **S3** (product images), and **Kafka/SQS** (order confirmation emails).
2. Explain why **Cache-Aside** deletes the cached key on a write instead of overwriting it directly (hint: think about two concurrent writes racing!).
3. Pick a shard key for a **Messaging App** (`user_id` vs. `conversation_id`) and name one trade-off of each choice.

---

## 5 Realistic Interview Follow-Up Q&As

**Q1: What happens if my Redis cache crashes completely?**  
If traffic suddenly hits the database all at once ("cache stampede" / thundering herd), the DB can die too. Prevent this with **Redis replication**, **request coalescing** (single-flight locks so only one request queries the DB per missing key), and **jittered TTLs** so keys do not expire at the exact same second.

**Q2: When should I choose B-Tree (Postgres) over LSM-Tree (Cassandra)?**  
Choose **B-Tree** when reads, transactions, or complex queries dominate. Choose **LSM-Tree** when massive sustained write throughput dominates (e.g., logging billions of IoT sensor events or chat messages per day).

**Q3: If a message queue worker crashes halfway through processing a job, what happens?**  
Because the worker did not send an **acknowledgment (ACK)**, the queue re-delivers the message to another worker. That means your workers MUST be **idempotent** (processing the same message twice produces the same result, e.g., using an idempotency key so a customer is not charged twice).

**Q4: Why do we delete the cache key on write instead of updating it in Cache-Aside?**  
If two updates run concurrently (Write A then Write B), network delays could update the DB as `A → B` but update the cache as `B → A`, leaving stale data stuck in cache until TTL expires. Deleting the key is simpler and safer.

**Q5: How do clients upload a 2 GB video to S3 without choking our app servers?**  
Use **Pre-Signed URLs**! The app server authenticates the user and returns a temporary signed S3 upload link. The user's browser uploads the 2 GB file **directly to S3**, bypassing your app servers completely.

---

## 30-second chapter cheat sheet

- **SQL vs. NoSQL:** Default to **SQL (ACID)**; move to Key-Value, Document, Wide-Column, or Graph only when scale or access patterns clearly demand it.
- **B-Tree vs. LSM-Tree:** B-Tree = fast reads/updates in place; LSM-Tree = blazing-fast sequential writes.
- **Replication vs. Sharding:** Replicas scale **reads** and availability; Sharding scales **writes** and storage (watch out for hot shards).
- **Caching:** **Cache-Aside + TTL + LRU** is your go-to; **Write-Through** keeps cache fresh at higher write latency; **Write-Back** batches writes with crash-loss risk.
- **Queues (SQS/Kafka):** Decouple slow jobs and absorb spikes; always make consumers **idempotent**.
- **Object Storage (S3):** Store all blobs (images/videos) in S3 + CDN via Pre-Signed URLs; keep only small metadata in the DB.

**Next chapter — Scaling Reads and Writes.**

---

## Technical References

1. PostgreSQL Documentation — *B-Tree Indexes & Storage Internals*: https://www.postgresql.org/docs/current/btree.html
2. Redis Documentation — *Caching Patterns & Eviction Policies*: https://redis.io/docs/latest/develop/use/patterns/
3. Apache Kafka Documentation — *Introduction & Core Concepts*: https://kafka.apache.org/documentation/
4. Amazon S3 Documentation — *Uploading Objects with Presigned URLs*: https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html
5. Apache Cassandra Documentation — *LSM-Tree Storage Engine Architecture*: https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html
