# Chapter 11 — Practice 3 — Design a Key-Value Store (DynamoDB / Redis-style)

*System Design Interview Preparation: From Zero to Offer · Part 3 — Starter Practice Examples (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 11 of 60 · Practice 3 of 50 (Level 1 — Starter) · Previously: Practice 2 — Distributed Rate Limiter · Now: Key-Value Store · Next: Distributed Unique ID Generator  
> **One-sentence big idea:** Spread keys around a consistent-hashing ring, replicate across `N` nodes with tunable `R + W > N` quorums, and store writes sequentially in an LSM-Tree for blazing speed.

Every distributed database boils down to one core building block: a fast, fault-tolerant key-value store. When an interviewer says *"Design DynamoDB or Cassandra,"* they are not testing whether you memorized a manual. They want to see if you understand how data is **partitioned, replicated, healed, and persisted on disk** when machines crash.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

A key-value store can be tuned either for strong consistency (like etcd) or high availability (like Amazon Dynamo / Cassandra). Clarify this upfront!

### Functional Requirements
1. **`put(key, value)`:** Store or update a value (up to 10 KB) for a given string key.
2. **`get(key)`:** Retrieve the value (or conflicting versions, if tunable) associated with `key`.
3. **`delete(key)`:** Remove a key (internally written as a tombstone marker).

### Non-Functional Requirements
- **High scalability:** Automatically scale to **hundreds of terabytes** across hundreds of commodity servers.
- **High availability & partition tolerance (AP with tunable consistency):** Keep accepting reads and writes even if a server or rack fails.
- **Low latency:** Single-digit millisecond (`< 10 ms`) reads and writes at p99.
- **Tunable consistency:** Let each caller pick strong consistency (`R + W > N`) or faster eventual consistency.
- **Automatic rebalancing:** Adding or removing a node should move only a tiny fraction of keys.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Let us size a cluster storing 100 billion keys across a global e-commerce platform (like Amazon's shopping cart store).

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Total Keys** | Given | **100 billion keys** |
| **Average Key + Value Size** | 50 B key + 1 KB value | **~1 KB/item** |
| **Raw Dataset Size** | 100B × 1 KB | **100 TB** |
| **Storage with Replication (`N = 3`)** | 100 TB × 3 | **300 TB** |
| **Disk Buffer (2x for compaction/WAL)** | 300 TB × 2 | **600 TB total disk** |
| **Servers Needed (4 TB NVMe each)** | 600 TB ÷ 4 TB | **~150 storage nodes** |
| **Cluster Throughput Target** | 150 nodes × 5,000 ops/sec | **~750,000 ops/sec** |

One single machine cannot hold 300 TB or survive a hardware crash. That single calculation immediately justifies **horizontal partitioning (consistent hashing)** and **3x replication** across failure domains (different racks or availability zones).

---

## Step 3 (D): APIs, Data Model & High-Level Design (Minutes 10–25)

### Client APIs

```http
PUT /v1/kv/{key}
Body: { "value": "base64_payload", "context": "vector_clock_or_version", "w": 2 }
200 OK -> { "version": "v4", "status": "committed" }

GET /v1/kv/{key}?r=2
200 OK -> { "values": [{ "value": "base64_payload", "version": "v4" }] }

DELETE /v1/kv/{key}
204 No Content
```

### Architecture: Leaderless Ring (Dynamo-Style)

Instead of one central master that could bottleneck or fail, every node is a peer. Any node can act as the **coordinator** for a client request, routing it to the `N` replica nodes responsible for that key on the hash ring.

```mermaid
flowchart LR
    Client["Client SDK"] --> Coord["Coordinator Node (Any Peer)"]
    Coord -->|"Replica 1 (Primary)"| N1["Node A (Rack 1)"]
    Coord -->|"Replica 2"| N2["Node B (Rack 2)"]
    Coord -->|"Replica 3"| N3["Node C (Rack 3)"]
    N1 -.->|"Gossip Protocol"| N2
    N2 -.->|"Gossip Protocol"| N3
    N3 -.->|"Gossip Protocol"| N1
```

**Write flow (`N = 3, W = 2`):** The client sends `PUT(k, v)` to a coordinator. The coordinator hashes `k` onto the consistent-hashing ring, finds the next 3 distinct-rack nodes (`A, B, C`), and sends the write to all three in parallel. As soon as **2 nodes** confirm the write is durable on disk, the coordinator returns `200 OK`.

**Read flow (`N = 3, R = 2`):** The coordinator asks `A, B, C` for `k` and waits for **2 replies**. If one node returns stale data, the coordinator returns the newest version to the client and asynchronously fixes the stale node (**read repair**).

### Detailed Database & Storage Schema Design

Because we are designing the **database itself**, we need schemas at two levels: (1) the **Cluster Metadata Catalog** that tracks keyspaces, nodes, and consistent-hash virtual tokens, and (2) the **On-Disk Storage Engine Layout** (WAL + SSTable + Hint Queue) inside every storage node.

#### Cluster & Storage Entity-Relationship Diagram

```mermaid
erDiagram
    KEYSPACES ||--o{ KV_RECORDS : "namespaces"
    STORAGE_NODES ||--|{ VIRTUAL_NODES : "owns tokens"
    STORAGE_NODES ||--o{ HINT_QUEUE : "buffers hints for"
    STORAGE_NODES ||--o{ SSTABLE_FILES : "persists"

    KEYSPACES {
        varchar keyspace_name PK
        int replication_factor
        int default_read_quorum
        int default_write_quorum
        varchar conflict_policy
    }
    STORAGE_NODES {
        varchar node_id PK
        varchar host_ip
        varchar rack_id
        varchar az_id
        varchar status
        bigint heartbeat_gen
    }
    VIRTUAL_NODES {
        bigint token_hash PK
        varchar node_id FK
        int vnode_index
    }
    KV_RECORDS {
        varchar keyspace_name PK
        varchar item_key PK
        varchar version_id PK
        bytea payload_value
        boolean is_tombstone
        bigint hlc_timestamp
        timestamp expires_at
    }
    HINT_QUEUE {
        bigint hint_id PK
        varchar target_node_id FK
        varchar keyspace_name
        varchar item_key
        bytea serialized_mutation
        timestamp expires_at
    }
    SSTABLE_FILES {
        bigint sstable_id PK
        varchar node_id FK
        int level_num
        varchar min_key
        varchar max_key
        bigint size_bytes
    }
```

#### Control-Plane Metadata DDL (Cluster Catalog / Local SQLite or Raft Metadata Store)

```sql
CREATE TABLE keyspaces (
    keyspace_name        VARCHAR(64) PRIMARY KEY,
    replication_factor   SMALLINT    NOT NULL DEFAULT 3 CHECK (replication_factor >= 1),
    default_read_quorum  SMALLINT    NOT NULL DEFAULT 2,
    default_write_quorum SMALLINT    NOT NULL DEFAULT 2,
    conflict_policy      VARCHAR(24) NOT NULL DEFAULT 'vector_clock' -- lww, vector_clock
);

CREATE TABLE storage_nodes (
    node_id        VARCHAR(64) PRIMARY KEY,
    host_ip        INET        NOT NULL UNIQUE,
    rack_id        VARCHAR(32) NOT NULL,
    az_id          VARCHAR(32) NOT NULL,
    status         VARCHAR(16) NOT NULL DEFAULT 'UP', -- UP, SUSPECT, DOWN, LEAVING
    heartbeat_gen  BIGINT      NOT NULL DEFAULT 0,
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE virtual_nodes (
    token_hash   BIGINT      PRIMARY KEY, -- 64-bit Murmur3 / MD5 ring position
    node_id      VARCHAR(64) NOT NULL REFERENCES storage_nodes(node_id),
    vnode_index  SMALLINT    NOT NULL,
    UNIQUE (node_id, vnode_index)
);

-- Fast ring walk & rebalance queries per physical server
CREATE INDEX idx_vnodes_node_id ON virtual_nodes (node_id, token_hash);
```

#### On-Disk LSM-Tree & NoSQL Partition Key Layout

| Storage Structure | Key / Partition Pattern | Stored Record Format | Index / Eviction Strategy | Why This Layout Works |
| :--- | :--- | :--- | :--- | :--- |
| **Ring Partitioning** | `token = murmur3_64(keyspace + ":" + key)` | Preference list of `N` distinct-rack nodes | Binary search over sorted `virtual_nodes` array (`O(log V)`) | Spreads 100B keys uniformly across 150 nodes and prevents correlated rack failures |
| **WAL (Append Log)** | Sequential `lsn` (Log Sequence Number) | `[crc32 \| lsn \| op \| key_len \| key \| val \| vclock \| ttl]` | Append-only sequential disk I/O; truncated after MemTable flush | Guarantees durability in < 1 ms without random disk seeks |
| **MemTable + SSTables** | Sort Key = `(item_key ASC, hlc_ts DESC)` | `value_bytes`, `vector_clock`, `is_tombstone`, `expires_at` | Per-SSTable **Bloom Filter** + sparse **Key-Offset Index** in RAM | Reads check MemTable -> Bloom Filter -> 1 disk seek; compaction drops expired keys & tombstones |
| **Hinted Handoff Log** | `hint:{target_node_id}:{hlc_ts}:{item_key}` | Full serialized `PUT` / `DELETE` mutation | Local FIFO log with `max_hint_window = 3h` TTL | Survives brief replica restarts without failing `W = 2` writes |

### UML Design

#### Distributed KV Store Class Diagram

```mermaid
classDiagram
    class CoordinatorNode {
        -ConsistentHashRing ring
        -RpcClient rpc
        -int defaultN
        +put(key, value, context, w) WriteAck
        +get(key, r) ReadResult
        +delete(key, context, w) WriteAck
        -triggerReadRepair(key, latest, staleNodes) void
    }

    class ConsistentHashRing {
        -List sortedTokens
        -Map tokenToNode
        -int vnodesPerNode
        +addNode(node) void
        +removeNode(nodeId) void
        +getPreferenceList(key, n) List
    }

    class StorageNode {
        +string nodeId
        +string rackId
        +string status
        -LSMStorageEngine engine
        -HintedHandoffStore hints
        +localPut(key, versionedVal) bool
        +localGet(key) VersionedValue
        +storeHint(targetNodeId, mutation) void
    }

    class LSMStorageEngine {
        -WriteAheadLog wal
        -MemTable activeMemTable
        -List sstables
        +write(key, versionedVal) void
        +read(key) VersionedValue
        +flushMemTable() SSTable
        +compact() void
    }

    class SSTable {
        +long fileId
        +int level
        -BloomFilter bloomFilter
        -SparseIndex index
        +mightContain(key) bool
        +lookup(key) VersionedValue
    }

    class VersionedValue {
        +bytes payload
        +Map vectorClock
        +bool isTombstone
        +long expiresAtMs
        +dominates(other) bool
    }

    class GossipService {
        -Map membershipTable
        +exchangeHeartbeats(peer) void
        +detectFailures() List
    }

    CoordinatorNode --> ConsistentHashRing : routes keys via
    CoordinatorNode --> StorageNode : fans out RPCs
    StorageNode *-- LSMStorageEngine : persists with
    LSMStorageEngine "1" *-- "*" SSTable : flushes to
    LSMStorageEngine --> VersionedValue : stores
    StorageNode --> GossipService : shares liveness
```

#### Critical Path Sequence Diagram (Quorum Write with Hinted Handoff + Quorum Read with Read Repair)

```mermaid
sequenceDiagram
    participant C as Client SDK
    participant Coord as Coordinator Node
    participant Ring as ConsistentHashRing
    participant NA as Node A (Rack 1)
    participant NB as Node B (Rack 2)
    participant NC as Node C (Down -> Node D Hint)

    Note over C,NC: Write Path (N=3, W=2) with Node C Temporarily Down
    C->>Coord: PUT("cart:42", v2, w=2)
    Coord->>Ring: getPreferenceList("cart:42", N=3)
    Ring-->>Coord: [Node A, Node B, Node C] (+ fallback Node D)
    par Parallel Replica Writes
        Coord->>NA: localPut("cart:42", v2)
        NA-->>Coord: ACK (WAL + MemTable)
    and
        Coord->>NB: localPut("cart:42", v2)
        NB-->>Coord: ACK (WAL + MemTable)
    and
        Coord->>NC: localPut("cart:42", v2)
        NC--xCoord: Timeout (Node C Down)
        Coord->>NC: storeHint on Node D (target=Node C, v2)
    end
    Coord-->>C: 200 OK (W=2 Quorum Met)

    Note over C,NC: Later: Node C Recovers Stale (v1) -> Quorum Read (R=2) Triggers Read Repair
    C->>Coord: GET("cart:42", r=2)
    par Parallel Replica Reads
        Coord->>NA: localGet("cart:42")
        NA-->>Coord: v2
    and
        Coord->>NC: localGet("cart:42")
        NC-->>Coord: v1 (stale)
    end
    Coord-->>C: 200 OK (v2)
    Coord--)NC: asyncReadRepair("cart:42", v2)
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Consistent Hashing + Virtual Nodes

Plain `hash(key) % N` breaks whenever you add or remove a server—almost every key moves at once. **Consistent hashing** maps both servers and keys onto a circular ring (`0` to `2^32 - 1`). A key lives on the first server clockwise from its hash.

To avoid uneven load (one node accidentally getting 60% of the ring), each physical machine gets **100–200 virtual nodes (vnodes)** scattered around the ring. When a server dies, its keys spread evenly across all surviving servers instead of overloading a single neighbor.

### 2. Tunable Consistency: Quorum Math (`R + W > N`)

With `N` replicas, `W` write acknowledgments, and `R` read responses, you can tune the exact CAP trade-off per query:

| Mode | Example (`N = 3`) | Consistency | Latency & Availability | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Balanced Quorum** | `W = 2, R = 2` (`R + W > N`) | Strong overlap guaranteed | Tolerates 1 dead node | General user profiles, balances |
| **Fast Reads** | `W = 3, R = 1` (`R + W > N`) | Strong overlap guaranteed | Ultra-fast reads; 1 dead node blocks writes | Read-heavy config/catalogs |
| **Fast Writes** | `W = 1, R = 3` (`R + W > N`) | Strong overlap guaranteed | Ultra-fast writes; slower reads | Write-heavy logs/telemetry |
| **Eventual (AP)** | `W = 1, R = 1` (`R + W <= N`) | Stale reads possible | Maximum speed & availability | Shopping carts, view counters |

### 3. Handling Failures: Sloppy Quorum, Hinted Handoff & Anti-Entropy

- **Sloppy Quorum & Hinted Handoff:** Suppose Node B is temporarily down during a `W = 2` write. Instead of failing, the coordinator writes to the next healthy node on the ring (Node D) with a **hint**: *"Hold this for Node B."* When Node B recovers, Node D hands the data back.
- **Anti-Entropy with Merkle Trees:** What if Node B was down for hours and missed hundreds of updates? Nodes compare **Merkle Trees** (hash trees of key ranges) in the background. If root hashes match, both nodes are identical in O(1) network traffic. If not, they walk down only the differing branches and sync just the mismatched keys.
- **Failure Detection (Gossip Protocol):** Every second, each node shares a small heartbeat table with 2–3 random peers. If a node's heartbeat stops increasing across multiple peers, the cluster marks it suspected/down with no central coordinator needed.

### 4. Conflict Resolution: Last-Write-Wins vs. Vector Clocks

If two clients write to the same key during a network split, two versions exist:
- **Last-Write-Wins (LWW):** Attach a timestamp and keep the higher one. Super simple (Cassandra default), but risky because server clocks drift and concurrent updates silently overwrite each other.
- **Vector Clocks:** Track a counter per node, e.g., `{A: 2, B: 1}`. If one clock dominates another (`{A: 2, B: 1}` > `{A: 1, B: 1}`), drop the older one automatically. If neither dominates (`{A: 2, B: 1}` vs `{A: 1, B: 2}`), return both siblings to the client to merge (e.g., union two shopping carts).

### 5. Inside One Storage Node: WAL + MemTable + SSTable (LSM-Tree)

How does one node handle tens of thousands of writes per second without slow random disk seeks? It uses a **Log-Structured Merge-Tree (LSM-Tree)**.

```mermaid
flowchart TD
    Write["Incoming PUT(k, v)"] --> WAL["1. Append to WAL (Sequential Disk)"]
    WAL --> Mem["2. Insert into MemTable (Sorted RAM)"]
    Mem -->|"When Full (e.g. 64 MB)"| Flush["3. Flush Immutable SSTable to Disk"]
    Flush --> Comp["4. Background Compaction (Merge & Drop Tombstones)"]
    Read["Incoming GET(k)"] --> Mem
    Read -.->|"If Miss: Check Bloom Filter"| Flush
```

1. **WAL (Write-Ahead Log):** Append every write sequentially to disk so a power cut never loses committed data.
2. **MemTable:** Keep recent writes sorted in RAM (Red-Black Tree or SkipList) for instant reads.
3. **SSTables (Sorted String Tables):** When MemTable fills up, flush it as an immutable sorted file on disk. Use **Bloom Filters** in RAM so reads skip SSTables that definitely do not contain the key.
4. **Compaction:** Periodically merge older SSTables in the background, keeping only the latest value per key and dropping deleted tombstones.

---

## Easy way to remember this

- **Partitioning:** Consistent hashing ring + virtual nodes keeps data balanced when nodes join or die.
- **Replication:** `N = 3` across racks; pick `R + W > N` whenever you need overlap for fresh reads.
- **Self-healing:** Hinted handoff handles short blips; read repair + Merkle trees heal long outages.
- **Storage engine:** WAL (durability) + MemTable (fast RAM) + SSTables + Bloom filters (LSM-Tree).

---

## Hands-On Labs

### Lab A — Consistent Hashing Ring with Virtual Nodes & Quorum KV Store

Run this Python 3 mini-cluster with consistent hashing, virtual nodes, `N=3, W=2, R=2` quorum reads/writes, and automatic read repair.

```python
import bisect
import hashlib


class ConsistentHashRing:
    def __init__(self, vnodes: int = 50):
        self.vnodes = vnodes
        self.ring = []
        self.ring_map = {}

    def _hash(self, text: str) -> int:
        return int(hashlib.md5(text.encode()).hexdigest(), 16)

    def add_node(self, node_id: str):
        for i in range(self.vnodes):
            h = self._hash(f"{node_id}#v{i}")
            bisect.insort(self.ring, h)
            self.ring_map[h] = node_id

    def get_replicas(self, key: str, n: int) -> list[str]:
        h = self._hash(key)
        idx = bisect.bisect(self.ring, h)
        replicas = []
        for offset in range(len(self.ring)):
            node = self.ring_map[self.ring[(idx + offset) % len(self.ring)]]
            if node not in replicas:
                replicas.append(node)
                if len(replicas) == n:
                    break
        return replicas


class QuorumKVStore:
    def __init__(self, node_ids: list[str], n: int = 3, w: int = 2, r: int = 2):
        self.n, self.w, self.r = n, w, r
        self.ring = ConsistentHashRing(vnodes=40)
        self.nodes = {}
        self.down = set()
        for nid in node_ids:
            self.ring.add_node(nid)
            self.nodes[nid] = {}  # key -> (version, value)

    def put(self, key: str, value: str, version: int) -> bool:
        acks = 0
        for nid in self.ring.get_replicas(key, self.n):
            if nid in self.down:
                continue
            cur = self.nodes[nid].get(key)
            if cur is None or version >= cur[0]:
                self.nodes[nid][key] = (version, value)
            acks += 1
        return acks >= self.w

    def get(self, key: str) -> tuple[int, str] | None:
        responses = [
            (nid, self.nodes[nid][key])
            for nid in self.ring.get_replicas(key, self.n)
            if nid not in self.down and key in self.nodes[nid]
        ]
        if len(responses) < self.r:
            raise RuntimeError("Quorum read failed")
        latest = max(responses, key=lambda x: x[1][0])[1]
        for nid, rec in responses:  # Read repair stale healthy replicas
            if rec[0] < latest[0]:
                self.nodes[nid][key] = latest
        return latest


if __name__ == "__main__":
    store = QuorumKVStore(["node-A", "node-B", "node-C", "node-D"], n=3, w=2, r=2)
    assert store.put("cart:42", "['book']", version=1)
    reps = store.ring.get_replicas("cart:42", 3)
    store.down.add(reps[2])  # Take down 1 replica during v2 write
    assert store.put("cart:42", "['book', 'pen']", version=2)
    store.down.remove(reps[2])  # Bring back -> quorum read + read-repair heals it
    assert store.get("cart:42") == (2, "['book', 'pen']")
    assert store.nodes[reps[2]]["cart:42"] == (2, "['book', 'pen']")
    print(f"Lab A: replicas={reps}, read-repair verified -> PASS")
```

### Lab B — LSM-Tree MemTable + SSTable Flush & Merkle Tree Anti-Entropy

Test sequential MemTable-to-SSTable flushing with tombstone deletes, plus a Merkle tree detecting a single corrupted key between two replicas.

```python
import hashlib


class MiniLSMNode:
    def __init__(self, flush_threshold: int = 3):
        self.flush_threshold = flush_threshold
        self.wal = []
        self.memtable = {}
        self.sstables = []  # newest last: list of sorted dict snapshots

    def put(self, key: str, value: str | None):
        self.wal.append((key, value))
        self.memtable[key] = value
        if len(self.memtable) >= self.flush_threshold:
            self.sstables.append(dict(sorted(self.memtable.items())))
            self.memtable.clear()

    def get(self, key: str) -> str | None:
        if key in self.memtable:
            return self.memtable[key]
        for sst in reversed(self.sstables):
            if key in sst:
                return sst[key]
        return None


def merkle_root(items: list[tuple[str, str]]) -> str:
    hashes = [hashlib.sha256(f"{k}:{v}".encode()).hexdigest() for k, v in sorted(items)]
    if not hashes:
        return ""
    while len(hashes) > 1:
        if len(hashes) % 2 == 1:
            hashes.append(hashes[-1])
        hashes = [
            hashlib.sha256((hashes[i] + hashes[i + 1]).encode()).hexdigest()
            for i in range(0, len(hashes), 2)
        ]
    return hashes[0]


if __name__ == "__main__":
    lsm = MiniLSMNode(flush_threshold=3)
    for k, v in [("k1", "v1"), ("k2", "v2"), ("k3", "v3"), ("k2", "v2-updated"), ("k1", None)]:
        lsm.put(k, v)
    assert len(lsm.sstables) == 1 and lsm.get("k2") == "v2-updated"
    assert lsm.get("k1") is None and lsm.get("k3") == "v3"

    # Merkle tree detects 1-key divergence across 1,000 keys
    replica_a = [(f"key:{i}", f"val:{i}") for i in range(1000)]
    replica_b = list(replica_a)
    assert merkle_root(replica_a) == merkle_root(replica_b)
    replica_b[777] = ("key:777", "CORRUPTED")
    assert merkle_root(replica_a) != merkle_root(replica_b)
    print("Lab B: LSM-Tree flush/tombstone & Merkle diff -> PASS")
```

### 3 Quick Interview Variations
1. **Redis-style in-memory KV store with persistence:** Keep the entire working set in RAM for sub-millisecond reads, using AOF (Append-Only File) + periodic RDB snapshots for durability.
2. **Range queries (`scan(start_key, end_key)`):** Hash partitioning breaks range scans! Switch from hash partitioning to **key-range partitioning** (like Bigtable/HBase/TiKV) so neighboring keys live on the same shard.
3. **Strong linearizability (`CP` instead of `AP`):** Replace leaderless quorums with **Raft** or **Multi-Paxos** consensus groups per shard (like etcd, Spanner, or CockroachDB).

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: If `R + W > N`, is the system strictly linearizable (strongly consistent) under all edge cases?**  
   **A:** Surprisingly, no! During a sloppy quorum or a partial write where 1 node succeeded before the coordinator crashed, two consecutive reads can briefly see new data then old data unless reads also trigger synchronous read-repair (or you use a Raft leader per partition). Mentioning this subtlety is a huge senior signal.

2. **Q: Why do deletes write a tombstone instead of erasing the key immediately?**  
   **A:** Two reasons. First, SSTables are immutable, so you cannot edit old files in place. Second, if a dead replica missed the delete, erasing the key without a tombstone would make that old replica resurrect the deleted data during anti-entropy sync!

3. **Q: What happens when a single hot partition key gets 100× more traffic than every other key?**  
   **A:** Virtual nodes fix *key-count* imbalance, not a *single hot key*. To solve a hot key, put a read cache in front of it (if read-heavy), or append a random suffix (`hot_key#0`..`hot_key#9`) to split writes across 10 shards and scatter-gather on reads.

4. **Q: How do Bloom filters speed up LSM-Tree reads?**  
   **A:** Checking 10 SSTables on disk for a key that does not exist wastes 10 disk seeks. A tiny in-memory Bloom filter per SSTable answers *"definitely not here"* with zero disk I/O, skipping almost every irrelevant file.

5. **Q: When would you pick B-Trees over LSM-Trees?**  
   **A:** Pick **B-Trees** (PostgreSQL, MySQL InnoDB) for read-heavy workloads needing predictable read latency and in-place updates. Pick **LSM-Trees** (RocksDB, Cassandra, ScyllaDB) for write-heavy workloads because sequential appends crush random disk writes.

---

## 30-second chapter cheat sheet

- **Distribution:** Consistent hashing + 100–200 virtual nodes per server.
- **Replication:** Leaderless `N = 3` across racks; tune `R` and `W` (`R + W > N` for overlap).
- **Fault handling:** Gossip protocol for membership, sloppy quorum + hinted handoff for brief outages, read repair + Merkle trees for deep sync.
- **Conflicts:** Last-Write-Wins (simple, lossy) vs. Vector Clocks (exact causal history, client merges siblings).
- **Disk engine:** LSM-Tree (`WAL -> MemTable -> immutable SSTables + Bloom Filters + Compaction`).

**Next chapter — Practice 4 — Design a Distributed Unique ID Generator (Snowflake).**

---

## Technical References

1. [Amazon Dynamo Paper (SOSP 2007) — Highly Available Key-Value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
2. [Apache Cassandra Architecture — Storage Engine & LSM-Trees](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html)
3. [RocksDB Wiki — Log-Structured Merge-Tree Overview](https://github.com/facebook/rocksdb/wiki/RocksDB-Overview)
4. [Martin Kleppmann — Designing Data-Intensive Applications (Chapter 5 & 6 Concepts)](https://dataintensive.net/)
