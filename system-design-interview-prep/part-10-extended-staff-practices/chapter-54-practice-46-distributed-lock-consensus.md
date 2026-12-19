# Chapter 54 — Practice 46 — Design a Distributed Lock Manager & Consensus Coordination Service (ZooKeeper / etcd)

*System Design Interview Preparation: From Zero to Offer · Part 10 — Extended Staff & Principal Practice Projects (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 54 of 60 · Practice 46 of 50 (Level 4 — Staff & Principal) · Previously: Real-Time Fraud Detection & Risk Scoring Engine · Now: Distributed Lock Manager & Consensus Coordination Service · Next: Multi-Region Active-Active Globally Distributed Database  
> **One-sentence big idea:** Guarantee mutual exclusion and zero split-brain by combining **Raft Consensus (`N/2 + 1` quorum)**, **ephemeral TTL leases**, **Watch notifications**, and **monotonic fencing tokens** verified by downstream storage.

---

## Step 1 (R): Clarifying Requirements

Systems like **etcd** (powering Kubernetes) and **ZooKeeper** (powering Kafka/HDFS) are the bedrock of distributed infrastructure. Clarify consistency guarantees before drawing a single box.

**Functional requirements:**
- **Strongly consistent small Key-Value store:** `PUT`, `GET`, `DELETE`, and atomic Compare-And-Swap (`Txn` / `CAS`) for cluster metadata, config, and service discovery.
- **Distributed Locks & Leader Election:** Mutually exclusive locks backed by **ephemeral TTL leases** that auto-release if the lock holder crashes.
- **Monotonic Fencing Tokens:** Issue a strictly increasing revision number with every lock acquisition so downstream storage can reject stale "zombie" writers.
- **Watch Notifications:** Clients subscribe to key or prefix changes (`Watch(prefix, start_rev)`) without wasteful polling.

**Non-functional requirements:**
- **Linearizability (Strong Consistency):** Every read reflects all previously completed writes; **zero Split-Brain** even during network partitions.
- **Fault tolerance:** Survive up to `f` node crashes in a `2f + 1` cluster (e.g., 5 nodes tolerate 2 failures).
- **Low latency for small payloads:** `< 15 ms` p99 for quorum writes; `< 5 ms` p99 for linearizable reads.

**Out of scope:** Storing gigabytes of user blobs/media, multi-region global active-active SQL queries (covered next in Chapter 55), and analytics.

---

## Step 2 (E): Back-of-the-Envelope Math

Coordination clusters stay intentionally small—adding more nodes actually makes quorum writes *slower*:

- **Cluster size:** **3 or 5 nodes** (5 nodes across 3–5 AZs is the production sweet spot: tolerates 2 failures—1 planned maintenance + 1 surprise crash—with quorum = `3`).
- **Write throughput:** Single Raft leader batches concurrent writes into a single sequential WAL `fsync` (~2–5 ms on NVMe) → **15,000–30,000 write ops/sec**.
- **Read throughput:** Linearizable reads (`ReadIndex` quorum heartbeat without disk write) → **100,000+ reads/sec**.
- **Dataset size:** Coordination metadata is small: 1–5 million keys × ~1 KB ≈ **2–8 GB** total (fits completely in memory-mapped BoltDB/RocksDB pages!).
- **Active Watches:** 100,000 concurrent gRPC Watch streams × ~10 KB state ≈ **1 GB RAM**.

**Math takeaway:** Because Raft serializes writes through one leader and replicates to a majority quorum, coordination services excel at **high-correctness metadata, leases, and locks**—never dump bulk application data into them.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core gRPC Coordination APIs

| gRPC RPC | Request Parameters | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `LeaseGrant` | `{ ttl_seconds }` | `{ lease_id, ttl }` | Create an ephemeral lease tied to locks |
| `LeaseKeepAlive` | Bi-directional stream `{ lease_id }` | `{ lease_id, remaining_ttl }` | Heartbeat to renew lease before expiry |
| `Txn (Atomic CAS)` | `IF create_rev(key) == 0 THEN Put(key, val, lease_id)` | `{ succeeded, header.revision }` | Acquire lock atomically & get **fencing token** (`revision`) |
| `Range (Read)` | `{ key, linearizable: true }` | `{ kvs[], header.revision }` | Linearizable read via `ReadIndex` |
| `Watch` | `{ prefix, start_revision }` | Stream of `{ type: PUT\|DELETE, kv }` | Real-time push alerts on lock release / config change |

### High-Level Architecture

```mermaid
flowchart LR
    C["App Clients (gRPC SDK)"] --> API["gRPC API Layer (Lease + Watch Hub)"]
    API --> L["Raft Leader (Node 1)"]
    L --> F1["Raft Follower (Node 2)"]
    L --> F2["Raft Follower (Node 3)"]
    L --> F3["Raft Follower (Node 4)"]
    L --> F4["Raft Follower (Node 5)"]
    L --> WAL[("Raft Append-Only WAL + Snapshots")]
    L --> MVCC[("MVCC B-Tree State Machine (BoltDB)")]
    C --> ST[("Downstream Storage (Checks Fencing Token!)")]
```

**How a lock write flows:** The client grants a lease (`LeaseGrant`), then sends an atomic `Txn` (`IF key does not exist THEN create key attached to lease_id`). Any node receiving the RPC forwards it to the **Raft Leader**. The Leader appends the command to its local WAL, sends `AppendEntries` to all 4 followers, and waits for **2 followers** to reply (`1 + 2 = 3 = N/2 + 1` quorum). Once committed, the MVCC state machine assigns a strictly increasing global `revision` (the **fencing token**) and triggers matching **Watch** subscribers.

### UML Design

#### Raft Consensus, Lease & Fenced Lock Class Diagram

```mermaid
classDiagram
    class RaftNode {
        +int nodeId
        +long currentTerm
        +string role
        +int votedFor
        +long commitIndex
        +startElection() void
        +appendEntries(term, prevIdx, entries) bool
        +readIndex() long
    }
    class RaftLog {
        -List~LogEntry~ entries
        +append(term, cmd) long
        +truncateFrom(index) void
        +compactToSnapshot(index) void
    }
    class LeaseManager {
        -Map~long, Lease~ activeLeases
        +grant(ttlSec) long
        +keepAlive(leaseId) bool
        +expireDueLeases(now) List~long~
    }
    class MVCCStore {
        -long globalRevision
        +applyTxn(casExpr, putOp) TxnResult
        +getAtRevision(key, rev) KeyValue
    }
    class WatchHub {
        -Map~string, List~Subscriber~~ watchers
        +watch(prefix, startRev) Stream
        +notify(events) void
    }
    class FencedStorage {
        -Map~string, long~ maxTokenSeen
        +write(resourceId, fencingToken, data) bool
    }
    RaftNode --> RaftLog : persists quorum log
    RaftNode --> MVCCStore : applies committed entries
    MVCCStore --> LeaseManager : attaches keys to TTL
    MVCCStore --> WatchHub : pushes revisions
    MVCCStore ..> FencedStorage : issues monotonic revision token
```

#### Critical Path Sequence Diagram (GC Pause Zombie Defeated by Monotonic Fencing Token!)

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant E as etcd / Lock Service (Raft)
    participant S as Downstream Storage Service

    A->>E: AcquireLock("/locks/job-1", lease=10s)
    E-->>A: GRANTED (fencing_token = 42)
    Note over A: Client A freezes in a 25s Stop-The-World GC Pause!
    Note over E: 10s pass -> Lease expires -> Key deleted -> Watch fires
    E--)B: WatchEvent(DELETED "/locks/job-1")
    B->>E: AcquireLock("/locks/job-1", lease=10s)
    E-->>B: GRANTED (fencing_token = 43)
    B->>S: Write(resource="job-1", token=43, data="B_state")
    S->>S: Check 43 > max_token(0) -> Accept & set max_token=43
    S-->>B: 200 OK
    Note over A: Client A wakes up, thinks it still holds the lock!
    A->>S: Write(resource="job-1", token=42, data="STALE_A_CORRUPTION")
    S->>S: Check 42 > max_token(43) -> FALSE! REJECT!
    S-->>A: 409 CONFLICT (Stale Fencing Token)
```

### Detailed Database & Storage Schema Design

Coordination servers do **not** run on top of MySQL—they embed a local **Raft WAL** plus an **MVCC Key-Version Store** (like etcd's BoltDB B-Tree). Downstream storage systems store the `max_fencing_token` atomically in SQL or object metadata.

#### Entity-Relationship Diagram (Raft Log, MVCC State & Fenced Storage)

```mermaid
erDiagram
    RAFT_LOG_ENTRIES ||--o{ MVCC_REVISIONS : "commits deterministically"
    LEASES ||--o{ MVCC_REVISIONS : "auto-deletes on expiry"
    MVCC_REVISIONS ||--o{ FENCED_RESOURCES : "authorizes via mod_revision"

    RAFT_LOG_ENTRIES {
        bigint log_index PK
        bigint term
        varchar entry_type
        bytea command_bytes
        int crc32
    }
    LEASES {
        bigint lease_id PK
        int ttl_seconds
        bigint expires_at_ms
        bigint granted_rev
    }
    MVCC_REVISIONS {
        bigint main_rev PK
        bigint sub_rev PK
        varchar key_path
        bytea value_bytes
        bigint create_rev
        bigint mod_rev
        bigint lease_id FK
        boolean is_tombstone
    }
    FENCED_RESOURCES {
        varchar resource_id PK
        bigint last_fencing_token
        bytea payload
        timestamptz updated_at
    }
```

#### Embedded Raft WAL & MVCC Key-Version Layout (Inside Each etcd Node)

| Storage Structure | Key Layout / Sort Key | Value Layout | Why This Layout Works |
| :--- | :--- | :--- | :--- |
| **Raft WAL Segment** | Sequential `(log_index, term)` | `[crc32, entry_type, protobuf_cmd]` | Append-only sequential I/O gives max NVMe `fsync` speed |
| **MVCC B-Tree (`key` bucket)** | `(main_rev: 8B, sub_rev: 8B)` | `{ key, val, create_rev, mod_rev, lease_id }` | Preserves historical versions so `Watch(start_rev)` replays cleanly! |
| **In-Memory TreeIndex** | `key_path` (B-Tree in RAM) | List of `Generation[(create_rev, mod_rev)]` | Maps `"key" -> latest main_rev` in microseconds without disk scan |

#### Downstream Storage Fencing Enforcement DDL (PostgreSQL Example)

```sql
CREATE TABLE fenced_resources (
    resource_id         VARCHAR(128) PRIMARY KEY,
    last_fencing_token  BIGINT       NOT NULL DEFAULT 0,
    payload             JSONB        NOT NULL,
    updated_at          TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Every write from a lock holder MUST execute this atomic guard:
-- UPDATE fenced_resources
--    SET payload = $1, last_fencing_token = $2, updated_at = NOW()
--  WHERE resource_id = $3 AND last_fencing_token < $2;
-- If affected_rows == 0 -> Reject stale zombie client with 409 Conflict!
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Raft Consensus Explained Simply (Zero Split-Brain!)

Raft solves distributed agreement using **strictly numbered Terms** (like logical election eras) and **Majority Quorums (`N/2 + 1`)**:
- **Leader Election:** Every follower runs a randomized election timeout (e.g., `150–300 ms`). If a follower stops hearing leader heartbeats, it increments `term`, becomes a `Candidate`, votes for itself, and asks peers for votes. A node only votes once per term—and only for a candidate whose log is at least as up-to-date as its own.
- **Why Split-Brain is mathematically impossible:** Any two majorities in a 5-node cluster (`>= 3` nodes) **must overlap by at least 1 node** (`3 + 3 > 5`). That overlapping node guarantees two leaders can never be elected in the same term, and any newly elected leader is guaranteed to contain all previously committed entries!
- **Log Compaction (Snapshots):** Once the Raft WAL grows large, each node writes a point-in-time snapshot of its MVCC state machine and discards old WAL entries before `snapshot_index`.

### 2. Ephemeral Leases, Keep-Alives & Avoiding the Herd Effect

What if a client acquires a lock and its server catches fire? Without TTLs, the lock stays held forever (deadlock!).
- **Leases:** Clients attach lock keys to a **Lease ID** (e.g., 10s TTL) and stream periodic `KeepAlive` heartbeats. If the leader misses heartbeats for 10s, it proposes a `LeaseRevoke` through Raft, atomically deleting every lock key tied to that lease.
- **Defeating the Herd Effect:** If 500 workers all watch `/locks/job-1`, releasing the lock wakes all 500 at once—499 waste RPCs failing! Fix this with **Sequential Ephemeral Keys** (ZooKeeper / etcd `concurrency` recipe): each waiter creates `/locks/job-1/<my_lease_id>` ordered by `create_rev`, and **watches ONLY the single key immediately before its own**! Releasing a lock wakes exactly **1** next winner.

### 3. Monotonic Fencing Tokens (Stopping GC Pause Zombies!)

As Martin Kleppmann famously proved, **a lock lease alone is NEVER enough for safety**. A client holding a 10-second lock can pause for 20 seconds (JVM GC pause, OS swap, network packet delay). When it wakes up, its lease has already expired and Client B holds the lock—yet Client A still fires its stale write!
- **The fix:** Every lock acquisition returns etcd's globally monotonic **`mod_revision`** (e.g., `42`, then `43`). Clients must pass that **fencing token** on every write to the storage layer. Storage atomically rejects any request where `token <= last_fencing_token`. **No lock service can guarantee safety without storage-side fencing!**

### 4. Linearizable Reads (`ReadIndex`) vs. Stale Partitioned Leaders

| Read Mode | How It Works | Consistency | Latency |
| :--- | :--- | :--- | :--- |
| **Naive Local Leader Read** | Leader reads own memory directly | **UNSAFE!** (Partitioned old leader serves stale data) | `< 1 ms` |
| **`ReadIndex` (etcd default)** | Leader records `commitIndex`, sends 1 lightweight quorum heartbeat to prove it is still leader, then reads locally | **Linearizable (Strict)** | `2–5 ms` |
| **Serializable Follower Read** | Any follower reads its local MVCC store directly | Eventual (slightly stale) | `< 1 ms` |

**Key Staff insight:** Never tell an interviewer *"just read from the Raft leader for linearizability."* If the leader was silently network-partitioned from the majority 3 seconds ago, a new leader was already elected! **`ReadIndex`** (or bounded **Leader Leases** with tight clock assumptions) proves leadership with a majority quorum before serving the read without paying disk `fsync` overhead.

---

## Easy way to remember this

Think of a **royal court with a numbered wax seal**. A majority of nobles (**Quorum `N/2 + 1`**) crowns one king per era (**Raft Term**). Whoever borrows the royal key gets a **timed hourglass** (**Ephemeral Lease**) and a **strictly higher seal number** (**Fencing Token**)—so if a banished knight wakes up late with an old seal, the castle gatekeeper (**Storage**) slams the door shut!

---

## Hands-On Labs

Both labs run with Python 3's standard library only.

### Lab A: Raft Leader Election, Quorum Commit & Split-Brain Partition Safety

```python
class RaftNode:
    def __init__(self, nid):
        self.nid = nid
        self.term = 0
        self.voted_for = None
        self.role = "FOLLOWER"
        self.log = []          # list of (term, cmd)
        self.commit_index = -1

    def request_vote(self, cand_term, cand_id, cand_last_idx, cand_last_term):
        if cand_term < self.term:
            return False
        if cand_term > self.term:
            self.term, self.voted_for, self.role = cand_term, None, "FOLLOWER"
        my_last_term = self.log[-1][0] if self.log else 0
        up_to_date = (cand_last_term, cand_last_idx) >= (my_last_term, len(self.log) - 1)
        if self.voted_for in (None, cand_id) and up_to_date:
            self.voted_for = cand_id
            return True
        return False


class RaftCluster:
    def __init__(self, n=5):
        self.nodes = {i: RaftNode(i) for i in range(1, n + 1)}
        self.quorum = n // 2 + 1

    def elect(self, cand_id, reachable_ids):
        cand = self.nodes[cand_id]
        cand.term += 1
        cand.voted_for = cand_id
        cand.role = "CANDIDATE"
        votes = 1
        last_term = cand.log[-1][0] if cand.log else 0
        for pid in reachable_ids:
            if pid != cand_id and self.nodes[pid].request_vote(cand.term, cand_id, len(cand.log) - 1, last_term):
                votes += 1
        if votes >= self.quorum:
            cand.role = "LEADER"
            return True
        return False

    def propose(self, leader_id, cmd, reachable_ids):
        leader = self.nodes[leader_id]
        assert leader.role == "LEADER"
        entry = (leader.term, cmd)
        leader.log.append(entry)
        acks = 1
        for pid in reachable_ids:
            if pid != leader_id:
                peer = self.nodes[pid]
                if peer.term <= leader.term:
                    peer.term, peer.role = leader.term, "FOLLOWER"
                    peer.log = list(leader.log)  # Sync log replication
                    acks += 1
        if acks >= self.quorum:
            leader.commit_index = len(leader.log) - 1
            for pid in reachable_ids:
                self.nodes[pid].commit_index = leader.commit_index
            return True
        return False


cluster = RaftCluster(5)
all_nodes = [1, 2, 3, 4, 5]
assert cluster.elect(1, all_nodes) is True
assert cluster.propose(1, "LOCK:/jobA=client1", all_nodes) is True

# Network partition! Minority {1, 2} vs Majority {3, 4, 5}
minority, majority = [1, 2], [3, 4, 5]
# Old leader 1 tries to commit on minority -> MUST FAIL (only 2 < quorum 3)!
assert cluster.propose(1, "SPLIT_BRAIN_WRITE", minority) is False

# Majority elects Node 3 in Term 2 and commits safely!
assert cluster.elect(3, majority) is True
assert cluster.propose(3, "LOCK:/jobA=client2", majority) is True

# Partition heals: Leader 3 overwrites uncommitted minority log on Node 1 & 2!
assert cluster.propose(3, "LOCK:/jobB=client3", all_nodes) is True
assert all(n.log == cluster.nodes[3].log for n in cluster.nodes.values())
assert ("SPLIT_BRAIN_WRITE" not in [cmd for _, cmd in cluster.nodes[1].log])
print("Lab A PASS: Raft quorum prevented split-brain and healed partition cleanly!")
```

### Lab B: Ephemeral Leases, Watch Notifications & Monotonic Fencing Tokens

```python
class CoordinationService:
    def __init__(self):
        self.rev = 0
        self.leases = {}     # lease_id -> expires_at
        self.locks = {}      # key -> (owner, lease_id, fencing_token)
        self.watchers = {}   # key -> list of callbacks
        self._next_lease = 1

    def grant_lease(self, now, ttl):
        lid = self._next_lease
        self._next_lease += 1
        self.leases[lid] = now + ttl
        return lid

    def watch(self, key, cb):
        self.watchers.setdefault(key, []).append(cb)

    def acquire_lock(self, key, owner, lease_id, now):
        self.tick(now)
        if key in self.locks:
            return None  # Already held
        self.rev += 1
        self.locks[key] = (owner, lease_id, self.rev)
        return self.rev  # Monotonic fencing token!

    def tick(self, now):
        expired = [lid for lid, exp in self.leases.items() if exp <= now]
        for lid in expired:
            del self.leases[lid]
            for k, (owner, klid, _) in list(self.locks.items()):
                if klid == lid:
                    del self.locks[k]
                    for cb in self.watchers.get(k, []):
                        cb(k, "EXPIRED", owner)


class FencedStorage:
    def __init__(self):
        self.data = {}
        self.max_token = {}  # resource -> highest token accepted

    def write(self, resource, token, value):
        if token <= self.max_token.get(resource, 0):
            return False  # REJECT stale zombie write!
        self.max_token[resource] = token
        self.data[resource] = value
        return True


coord, storage = CoordinationService(), FencedStorage()
watch_events = []
coord.watch("/locks/ledger", lambda k, ev, who: watch_events.append((k, ev, who)))

# t=0: Client A acquires lock with 10s lease -> fencing token 1
lease_a = coord.grant_lease(now=0, ttl=10)
tok_a = coord.acquire_lock("/locks/ledger", "ClientA", lease_a, now=0)
assert tok_a == 1

# t=15: Client A was frozen in GC pause! Lease expired -> Watch fired -> Client B wins token 2
lease_b = coord.grant_lease(now=15, ttl=10)
tok_b = coord.acquire_lock("/locks/ledger", "ClientB", lease_b, now=15)
assert tok_b == 2 and watch_events == [("/locks/ledger", "EXPIRED", "ClientA")]

# Client B writes safely with token 2; Client A wakes up late with token 1 -> BLOCKED!
assert storage.write("ledger", tok_b, "B_SAFE_COMMIT") is True
assert storage.write("ledger", tok_a, "A_ZOMBIE_CORRUPTION") is False
assert storage.data["ledger"] == "B_SAFE_COMMIT"
print("Lab B PASS: Lease expiry, Watch alert, and Fencing Token blocked GC zombie!")
```

### 3 quick variations to try

1. **Sequential Predecessor Watch (No Herd):** Store waiter keys as `(key, rev)` and notify only the lowest remaining waiter when the current holder expires.
2. **Lease Renewal (`KeepAlive`):** Add a `keep_alive(lease_id, now, ttl)` method in Lab B and verify Client A retains the lock past `t=15` when heartbeating at `t=7`.
3. **Linearizable `ReadIndex` Check:** Add a `read_index(leader_id, reachable_ids)` method in Lab A that rejects reads on Node 1 once Node 1 is isolated in the minority partition.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **Why not just use Redis (`SET key val NX PX 10000` / Redlock) instead of etcd or ZooKeeper for distributed locks?**  
   Single-node Redis loses locks on primary failover (async replication can grant the same lock to two clients!). Even Redlock relies on synchronized wall-clock TTL assumptions across nodes and lacks monotonic fencing tokens. Use Redis only for **efficiency locks** (avoiding duplicate work); use **etcd/ZooKeeper + Fencing Tokens** for **correctness locks** where double-execution corrupts data.

2. **Why does a 5-node Raft cluster tolerate 2 failures, while a 4-node cluster only tolerates 1?**  
   Quorum is `floor(N/2) + 1`. For `N=4`, quorum is `3` (tolerates only `4 - 3 = 1` failure), yet it has more nodes that can fail than `N=3` (quorum `2`, also tolerates 1 failure)! Always deploy an **odd number** (`3` or `5`) of consensus nodes—never `4` or `6`.

3. **How does a client recover if its gRPC `Watch` stream disconnects for 3 minutes?**  
   The client remembers the last `last_seen_rev` it processed and reconnects with `Watch(prefix, start_rev = last_seen_rev + 1)`. etcd replays missed events straight from its MVCC B-Tree. If etcd already compacted past `last_seen_rev`, etcd returns `ErrCompacted(compacted_rev)` so the client fetches a fresh `Range` snapshot and resumes watching from that new revision.

4. **How do you safely change cluster membership (e.g., replacing a dead node or growing from 3 to 5 nodes) without causing split-brain?**  
   Never flip all nodes' config files simultaneously—two disjoint majorities could form! Raft uses either **single-server membership changes** (adding/removing one node at a time via a special committed Raft log entry, where old and new quorums always overlap) or **Joint Consensus** (`C_old,new` requiring a majority in *both* old and new configurations during transition).

5. **What causes an etcd cluster in production to suddenly slow down or fail leader elections?**  
   90% of real-world etcd outages come from **slow disk `fsync` latency** (> 25 ms WAL flush caused by noisy neighbors on shared cloud disks) or **DB bloat** (forgetting to run periodic MVCC compaction/defragmentation). Always put etcd's WAL on dedicated local NVMe SSDs and alert when `wal_fsync_duration_p99 > 10 ms`.

---

## 30-second chapter cheat sheet

- **Consensus core:** **Raft** (`3` or `5` nodes) uses **Terms** + **Quorum `N/2 + 1`** so overlapping majorities make split-brain mathematically impossible.
- **Liveness:** Tie every lock to an **Ephemeral TTL Lease** with streaming `KeepAlive` heartbeats so crashed holders auto-release locks.
- **Safety against GC zombies:** Pass Raft's strictly increasing **`mod_revision` as a Fencing Token** and reject `token <= last_fencing_token` inside downstream storage.
- **No polling / no herd:** Use MVCC revision-indexed **Watch** streams and sequential predecessor keys so only the next waiter wakes up.
- **Linearizable reads:** Serve reads on the leader using **`ReadIndex`** (one quorum heartbeat check, zero disk `fsync`) so partitioned old leaders never return stale state.

**Next chapter — Practice 47 — Design a Multi-Region Active-Active Globally Distributed Database (Spanner / CockroachDB).**

---

## Technical References

- [Diego Ongaro & John Ousterhout: In Search of an Understandable Consensus Algorithm (Raft Paper)](https://raft.github.io/raft.pdf)
- [Martin Kleppmann: How to Do Distributed Locking (Fencing Tokens Analysis)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [etcd Official Documentation: Architecture, MVCC & Concurrency Model](https://etcd.io/docs/latest/learning/data_model/)
- [Apache ZooKeeper: Recipes and Solutions (Locks & Avoiding Herd Effect)](https://zookeeper.apache.org/doc/current/recipes.html)
- [Google Research: The Chubby Lock Service for Loosely-Coupled Distributed Systems](https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/)
