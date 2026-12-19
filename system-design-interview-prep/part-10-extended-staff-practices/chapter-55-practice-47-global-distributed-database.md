# Chapter 55 — Practice 47 — Design a Multi-Region Active-Active Globally Distributed Database (Spanner / CockroachDB)

*System Design Interview Preparation: From Zero to Offer · Part 10 — Extended Staff & Principal Practice Projects (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 55 of 60 · Practice 47 of 50 (Level 4 — Staff & Principal) · Previously: Distributed Lock Manager & Consensus Coordination Service · Now: Multi-Region Active-Active Globally Distributed Database · Next: Distributed CI/CD & Artifact Build Platform  
> **One-sentence big idea:** Scale strong SQL globally by slicing the sorted keyspace into **64 MB Multi-Raft Ranges**, committing cross-range transactions via **2PC on top of Raft**, and ordering global MVCC snapshots with **TrueTime (`commit-wait`) or Hybrid Logical Clocks (HLC)**.

---

## Step 1 (R): Clarifying Requirements

A globally distributed relational database (like **Google Spanner** or **CockroachDB**) gives developers the "holy grail": familiar SQL with horizontal scale, multi-region active-active writes, and strong consistency.

**Functional requirements:**
- **Global SQL + ACID transactions:** Standard SQL tables, secondary indexes, and multi-row/multi-shard ACID transactions from any region (`us-east`, `eu-west`, `ap-south`).
- **Automatic range sharding & rebalancing:** Seamlessly split hot or large shards without manual resharding or downtime.
- **External Consistency / Serializable Isolation:** If Transaction 2 starts after Transaction 1 commits (even on opposite sides of the planet), Transaction 2 **must** see Transaction 1's writes.
- **Regional data pinning & low-latency local reads:** Pin EU user rows strictly to EU servers (GDPR compliance) and serve fast local reads without cross-ocean RTTs.

**Non-functional requirements:**
- **Survive a full region outage:** `RPO = 0` (zero committed data loss) and `< 10 s` automatic failover (`RTO`) when an entire cloud region goes dark.
- **Predictable latency:** Local follower reads `< 10 ms`; local-region quorum writes `< 20 ms`; cross-region global quorum writes `~80–150 ms` (bounded by the speed of light!).
- **Massive scale:** Petabytes of storage and millions of QPS across hundreds of commodity nodes.

**Out of scope:** Columnar OLAP data warehousing (BigQuery/Snowflake), full-text Lucene search, and vector embeddings.

---

## Step 2 (E): Back-of-the-Envelope Math

Speed of light across oceans dictates our entire architecture—put real WAN numbers on the whiteboard:

- **Logical dataset:** 100 TB across global tables × 3–5 replicas = **300–500 TB physical storage**.
- **Range count (64 MB per Range):** `100 TB / 64 MB` ≈ **1.6 million independent Raft groups (Ranges)** spread across ~500 nodes (~3,200 ranges/node).
- **Cross-region speed-of-light RTTs:**
  - Same region (multi-AZ): `1–2 ms`
  - US-East ↔ US-West: `~65 ms`
  - US-East ↔ EU-West: `~80 ms`
  - EU-West ↔ AP-South: `~130 ms`
- **Throughput target:** **500K write TPS** + **5M read QPS** globally (each range is tiny, so writes scale linearly as you add nodes!).

**Math takeaway:** A single Raft cluster (Chapter 54) tops out at ~20K TPS. Splitting the database into **millions of 64 MB Multi-Raft Ranges** gives both linear horizontal scale *and* strict per-range consensus!

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core SQL Client & Internal Storage RPC APIs

| Layer / RPC | Parameters / SQL Example | Response | Purpose |
| :--- | :--- | :--- | :--- |
| **SQL Wire (PG/Spanner)** | `BEGIN; UPDATE ...; COMMIT;` | `COMMIT OK (commit_ts)` | Active-active distributed ACID SQL transaction |
| **Follower Read SQL** | `SELECT * FROM catalog AS OF SYSTEM TIME '-5s'` | Historical MVCC rows (`< 5 ms`) | Lock-free read from nearest local replica |
| **Internal `BatchRequest`** | `{ txn_id, hlc_ts, ops: [PutIntent, Get] }` | `{ values[], updated_hlc }` | Shipped by Coordinator to each Range Leaseholder |
| **Internal `EndTxn (2PC)`** | `{ txn_id, status: COMMITTED, lock_spans[] }` | `{ commit_ts }` | Atomically flips transaction record via Raft |
| **Internal `AdminSplit`** | `{ range_id, split_key }` | `{ left_range_id, right_range_id }` | Splits a > 64 MB or hot range online |

### High-Level Architecture

```mermaid
flowchart LR
    C["Global SQL Clients (US / EU / APAC)"] --> GW["Regional SQL Gateway & Txn Coordinator"]
    GW --> MC["Range Meta Cache (Meta1 -> Meta2)"]
    GW --> R1["Region US-East Nodes (Range A Leaseholder + Range B Follower)"]
    GW --> R2["Region EU-West Nodes (Range B Leaseholder + Range A Follower)"]
    GW --> R3["Region US-West Nodes (Range A & B Followers)"]
    R1 <-->|Multi-Raft + HLC/TrueTime| R2
    R2 <-->|Multi-Raft + HLC/TrueTime| R3
    R1 <-->|Multi-Raft + HLC/TrueTime| R3
    R1 --> KV[("Local Pebble/RocksDB MVCC Engine")]
```

**How every node is symmetric (Active-Active):** Any client connects to the nearest **Regional SQL Gateway**, which acts as its **Transaction Coordinator**. The Coordinator translates SQL rows into sorted KV keys, looks up which **64 MB Range** owns each key via a 2-level metadata tree (`Meta1 -> Meta2`), and routes reads/writes to each Range's **Leaseholder** (usually co-located with the Raft Leader). Every storage node runs **thousands of Multi-Raft state machines** backed by one local LSM-tree (**RocksDB / Pebble**).

### UML Design

#### Multi-Raft, MVCC & Distributed Transaction Class Diagram

```mermaid
classDiagram
    class TxnCoordinator {
        -RangeCache metaCache
        -Clock clock
        +beginTxn() TxnRecord
        +writeIntent(key, val) void
        +commitParallel2PC(txn) Timestamp
    }
    class RangeGroup {
        +long rangeId
        +bytes startKey
        +bytes endKey
        +int leaseholderNodeId
        +replicateRaft(batch) bool
        +splitAt(midKey) RangeGroup
    }
    class MVCCEngine {
        -SortedKV store
        +putIntent(key, val, txnId, ts) void
        +resolveIntent(key, txnId, commitTs) void
        +getAt(key, readTs) Value
    }
    class HybridLogicalClock {
        -long wallMs
        -int logical
        +now() HLC
        +update(remoteHlc) HLC
    }
    class TxnRecord {
        +uuid txnId
        +string status
        +HLC commitTs
        +List~bytes~ writtenKeys
    }
    TxnCoordinator --> RangeGroup : routes by sorted key
    TxnCoordinator --> HybridLogicalClock : stamps causal time
    TxnCoordinator --> TxnRecord : commits atomically
    RangeGroup --> MVCCEngine : persists versioned keys
```

#### Critical Path Sequence Diagram (Cross-Range 2PC on Top of Raft with Write Intents)

```mermaid
sequenceDiagram
    participant C as SQL Client (EU)
    participant Coord as Txn Coordinator (EU)
    participant RA as Range A Raft Group (Debit Alice)
    participant RB as Range B Raft Group (Credit Bob)
    participant RT as Txn Record Raft Group

    C->>Coord: BEGIN; Debit Alice $50; Credit Bob $50; COMMIT
    par Phase 1: Stage Write Intents (Parallel Raft Quorums)
        Coord->>RA: PutIntent(Alice=-$50, txn=T1, ts=100)
        Coord->>RB: PutIntent(Bob=+$50, txn=T1, ts=100)
        Coord->>RT: Write TxnRecord(T1, STAGING, keys=[Alice,Bob])
    end
    RA-->>Coord: Intent Replicated (Raft Quorum OK)
    RB-->>Coord: Intent Replicated (Raft Quorum OK)
    Note over Coord: Parallel Commit: once all intents + STAGING ack, T1 is committed!
    Coord->>Coord: TrueTime commit-wait (if Spanner) OR HLC finalize
    Coord-->>C: COMMIT OK (1 WAN RTT total!)
    par Phase 2 (Async): Resolve Intents to Final MVCC Values
        Coord--)RT: Mark T1 = COMMITTED (ts=100)
        Coord--)RA: Convert Alice intent -> permanent MVCC @ ts=100
        Coord--)RB: Convert Bob intent -> permanent MVCC @ ts=100
    end
```

### Detailed Database & Storage Schema Design

Relational SQL tables compile down into a single globally sorted **MVCC Key-Value space** stored inside RocksDB/Pebble.

#### Entity-Relationship Diagram (Range Metadata, Transactions & MVCC Storage)

```mermaid
erDiagram
    RANGE_DESCRIPTORS ||--o{ MVCC_VERSIONS : "owns [start_key, end_key)"
    TXN_RECORDS ||--o{ WRITE_INTENTS : "governs atomicity of"
    RANGE_DESCRIPTORS ||--o{ ZONE_CONFIGS : "places replicas via"

    RANGE_DESCRIPTORS {
        bigint range_id PK
        bytea start_key
        bytea end_key
        int leaseholder_id
        int_array replica_nodes
        bigint closed_ts
    }
    TXN_RECORDS {
        uuid txn_id PK
        varchar status
        bigint commit_hlc_wall
        int commit_hlc_logical
        bytea_array lock_spans
    }
    MVCC_VERSIONS {
        bytea encoded_key PK
        bigint mvcc_ts PK
        bytea value_bytes
        boolean is_deleted
    }
    WRITE_INTENTS {
        bytea encoded_key PK
        uuid txn_id FK
        bigint provisional_ts
        bytea provisional_val
    }
    ZONE_CONFIGS {
        varchar table_region PK
        varchar home_region
        varchar_array allowed_regions
        int num_replicas
    }
```

#### Multi-Region SQL DDL (CockroachDB / Spanner Regional-by-Row Pinning)

```sql
-- Pin each user's row to their home region for GDPR compliance & fast local writes!
CREATE TABLE global_accounts (
    account_id     UUID          NOT NULL DEFAULT gen_random_uuid(), -- Avoids monotonic hotspot!
    home_region    VARCHAR(16)   NOT NULL,                           -- 'us-east', 'eu-west', 'ap-south'
    balance_cents  BIGINT        NOT NULL CHECK (balance_cents >= 0),
    email          VARCHAR(255)  NOT NULL,
    updated_at     TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    PRIMARY KEY (home_region, account_id)
) LOCALITY REGIONAL BY ROW AS home_region;

-- Secondary index also partitioned by region so lookups stay local
CREATE INDEX idx_accounts_email_regional ON global_accounts (home_region, email);

-- Enforce GDPR residency: EU rows NEVER replicate outside EU zones
-- ALTER PARTITION "eu-west" OF TABLE global_accounts
--   CONFIGURE ZONE USING constraints = '[+region=eu-west]', num_replicas = 3;
```

#### Sorted MVCC Key-Version Encoding (Inside RocksDB / Pebble)

| Key Prefix / Sort Key | Value Stored | How It Powers Scale & MVCC |
| :--- | :--- | :--- |
| `/TableID/IndexID/{region}/{uuid}/{ts_desc}` | Row columns (encoded bytes) | Sorting `ts` **descending** means the latest committed version is always the first seek! |
| `/TableID/IndexID/{region}/{uuid}/INTENT` | `{ txn_id, provisional_val }` | Readers hitting an intent check `TXN_RECORDS(txn_id)` to see if committed or pending |
| `/System/Meta2/{end_key}` | `{ range_id, replicas[], leaseholder }` | B-Tree routing table cached by every SQL Gateway to locate the exact 64 MB range |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Multi-Raft Range Sharding & Auto-Splitting

Why slice data into **64 MB contiguous Ranges** instead of hashing into fixed shards?
- **Range scans stay fast:** Ordered SQL queries (`BETWEEN`, `ORDER BY`) hit contiguous keys inside one or two ranges.
- **Elastic scaling:** When a range grows past 64 MB (or sees a QPS spike), the Leaseholder automatically runs an online **Range Split** at the midpoint key—creating two independent Raft groups and moving one replica set to a quieter node.
- **Pro tip on Primary Keys:** Never use sequential `AUTO_INCREMENT` integers in a range-sharded DB! All new inserts land on the single rightmost range (massive hotspot). Always prefix with `region` or use random **UUIDs / hash-sharded keys** to spread writes evenly across all ranges.

### 2. Cross-Range Distributed Transactions: 2PC on Top of Raft & Parallel Commits

Classic **Two-Phase Commit (2PC)** has a famous flaw: if the Coordinator crashes after Phase 1, every participant holds locks forever!
- **Why 2PC *on top of Raft* fixes it:** Every participant is a **fault-tolerant Raft group**, and the **Transaction Record (`TXN_RECORDS`)** itself lives in a **Raft group**. Even if the stateless SQL Gateway crashes mid-commit, any other node inspects `TXN_RECORDS(txn_id)` (which is durably `COMMITTED` or `ABORTED`) and cleans up remaining **Write Intents**!
- **CockroachDB Parallel Commits (2× faster!):** Classic 2PC needs **2 sequential WAN RTTs** (write intents → wait → mark `COMMITTED` → wait). With Parallel Commits, the coordinator writes a `STAGING` transaction record listing all written keys **in parallel** with the Write Intents. The moment all intents and `STAGING` succeed, the transaction is **mathematically committed in 1 WAN RTT**—marking `COMMITTED` and resolving intents happen asynchronously after replying to the client!

### 3. External Consistency & MVCC: TrueTime (`commit-wait`) vs. Hybrid Logical Clocks (HLC)

When servers sit in New York and Frankfurt, their wall clocks drift apart. How do we assign global MVCC timestamps so Transaction 2 *always* sees Transaction 1?

| Clock Mechanism | Hardware Needed | How It Orders Global Transactions | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Google Spanner TrueTime** | GPS receivers + Atomic clocks in every datacenter | Exposes bounded interval `[earliest, latest]` with uncertainty $\epsilon \le 7\text{ ms}$; leader sleeps **`commit-wait` ($2\epsilon$)** before replying so any future txn gets a strictly higher timestamp! | **Strict External Consistency** + lock-free global snapshot reads; requires custom hardware |
| **CockroachDB HLC** | Commodity NTP servers (`max_offset ~250 ms`) | Packs `(physical_wall_ms, logical_counter)` and advances clocks on every RPC; if a reader encounters a key inside `[read_ts, read_ts + max_offset]`, it triggers a **read-refresh / retry** | Runs on any cloud/on-prem; rare read restarts under high contention instead of waiting on every write |

### 4. Follower Reads & Regional Table Pinning

Waiting 80 ms for a transatlantic leader read kills user experience on read-heavy pages (product catalogs, profiles).
- **Follower Reads (`AS OF SYSTEM TIME '-5s'`):** Every Raft Leaseholder periodically broadcasts a **Closed Timestamp**—a promise that *"I will never accept any new write with a timestamp $\le T_{\text{closed}}$."* Any local follower in Tokyo or London can serve historical MVCC reads at $T \le T_{\text{closed}}$ with **zero WAN RTT (`< 5 ms`)** and 100% snapshot consistency!
- **Regional Table Pinning (`REGIONAL BY ROW`):** By placing the **Leaseholder and 2 of 3 voting replicas** inside a user's home region (e.g., 3 AZs in `eu-west`), both reads *and* quorum writes complete locally in `< 15 ms` while complying with strict GDPR residency laws.

---

## Easy way to remember this

Think of a **global library chain sharing one master catalog**. Every bookshelf is a **64 MB Raft team** (**Multi-Raft**); moving books between shelves leaves **sticky notes** (**Write Intents**) until the central **checkout slip** flips to `COMMITTED` (**2PC over Raft**); and every slip is stamped with an **atomic/synced clock** (**TrueTime / HLC**) so readers in Tokyo can read yesterday's shelf copy instantly (**Follower Reads**) without calling New York!

---

## Hands-On Labs

Both labs use Python 3's standard library only.

### Lab A: Multi-Raft Range Auto-Splitting & Lock-Free MVCC Follower Reads

```python
class MVCCRange:
    def __init__(self, range_id, start_key, end_key):
        self.range_id = range_id
        self.start_key = start_key  # inclusive
        self.end_key = end_key      # exclusive (None = +inf)
        self.versions = {}          # key -> list of (ts, val) sorted desc
        self.closed_ts = 0          # Follower reads <= closed_ts need zero WAN RTT!

    def put(self, key, val, ts):
        assert ts > self.closed_ts, "Cannot write at or below closed_ts!"
        self.versions.setdefault(key, []).insert(0, (ts, val))

    def read_at(self, key, read_ts):
        for ts, val in self.versions.get(key, []):
            if ts <= read_ts:
                return val
        return None


class MultiRaftStore:
    def __init__(self, max_keys_per_range=3):
        self.max_keys = max_keys_per_range
        self.ranges = [MVCCRange(1, "", None)]
        self.next_id = 2

    def _find_range(self, key):
        for r in self.ranges:
            if key >= r.start_key and (r.end_key is None or key < r.end_key):
                return r
        raise ValueError("Key out of range")

    def put(self, key, val, ts):
        r = self._find_range(key)
        r.put(key, val, ts)
        if len(r.versions) > self.max_keys:
            self._split(r)

    def _split(self, r):
        keys = sorted(r.versions.keys())
        mid = keys[len(keys) // 2]
        right = MVCCRange(self.next_id, mid, r.end_key)
        self.next_id += 1
        right.closed_ts = r.closed_ts
        for k in keys[len(keys) // 2:]:
            right.versions[k] = r.versions.pop(k)
        r.end_key = mid
        self.ranges.insert(self.ranges.index(r) + 1, right)

    def follower_read(self, key, as_of_ts):
        r = self._find_range(key)
        assert as_of_ts <= r.closed_ts, "Timestamp not yet closed on follower!"
        return r.read_at(key, as_of_ts)


db = MultiRaftStore(max_keys_per_range=2)
for k, v in [("acct:a", 100), ("acct:b", 200), ("acct:c", 300), ("acct:d", 400)]:
    db.put(k, v, ts=10)
assert len(db.ranges) >= 2  # Auto-split triggered!

# Advance closed_ts to 10, then perform newer write at ts=20
for r in db.ranges:
    r.closed_ts = 10
db.put("acct:a", 999, ts=20)

# Follower read at ts=10 returns consistent historical snapshot (100), latest is 999!
assert db.follower_read("acct:a", as_of_ts=10) == 100
assert db._find_range("acct:a").read_at("acct:a", read_ts=20) == 999
print("Lab A PASS: Multi-Raft auto-split & MVCC follower reads verified! Ranges =", len(db.ranges))
```

### Lab B: Hybrid Logical Clock (HLC) + Cross-Range 2PC with Write Intents

```python
class HybridLogicalClock:
    def __init__(self, skew_ms=0):
        self.skew_ms = skew_ms
        self.wall = 0
        self.logical = 0

    def _phys(self, real_ms):
        return real_ms + self.skew_ms

    def now(self, real_ms):
        pt = self._phys(real_ms)
        if pt > self.wall:
            self.wall, self.logical = pt, 0
        else:
            self.logical += 1
        return (self.wall, self.logical)

    def update(self, remote_hlc, real_ms):
        r_wall, r_log = remote_hlc
        pt = self._phys(real_ms)
        new_wall = max(self.wall, r_wall, pt)
        if new_wall == self.wall == r_wall:
            self.logical = max(self.logical, r_log) + 1
        elif new_wall == self.wall:
            self.logical += 1
        elif new_wall == r_wall:
            self.logical = r_log + 1
        else:
            self.logical = 0
        self.wall = new_wall
        return (self.wall, self.logical)


class CrossRange2PC:
    def __init__(self):
        self.committed = {"us:alice": 500, "eu:bob": 100}
        self.intents = {}      # key -> (txn_id, new_val)
        self.txn_records = {}  # txn_id -> "STAGING" | "COMMITTED" | "ABORTED"

    def run_transfer(self, txn_id, writes):
        # Phase 1: Stage Write Intents across ranges (fail if locked by another txn!)
        for k in writes:
            if k in self.intents and self.intents[k][0] != txn_id:
                self.abort(txn_id)
                return False
        for k, v in writes.items():
            self.intents[k] = (txn_id, v)
        self.txn_records[txn_id] = "COMMITTED"  # Atomic Raft commit of TxnRecord!
        # Phase 2 (Async): Resolve intents into permanent MVCC state
        for k, v in writes.items():
            self.committed[k] = v
            self.intents.pop(k, None)
        return True

    def abort(self, txn_id):
        self.txn_records[txn_id] = "ABORTED"
        for k in [k for k, (tid, _) in self.intents.items() if tid == txn_id]:
            del self.intents[k]


# Verify HLC causal ordering despite +50ms clock skew between US and EU nodes
us_clk = HybridLogicalClock(skew_ms=50)
eu_clk = HybridLogicalClock(skew_ms=-10)
ts1 = us_clk.now(real_ms=1000)         # (1050, 0)
ts2 = eu_clk.update(ts1, real_ms=1005) # EU physical is only 995, yet HLC guarantees ts2 > ts1!
assert ts2 > ts1

# Verify atomic cross-range 2PC commit & write-intent conflict abort
db2 = CrossRange2PC()
db2.intents["eu:bob"] = ("other_txn", 999)  # Simulate active conflicting write intent
assert db2.run_transfer("txn_1", {"us:alice": 400, "eu:bob": 200}) is False
assert db2.txn_records["txn_1"] == "ABORTED" and db2.committed["us:alice"] == 500

db2.intents.clear()
assert db2.run_transfer("txn_2", {"us:alice": 400, "eu:bob": 200}) is True
assert db2.committed == {"us:alice": 400, "eu:bob": 200}
print("Lab B PASS: HLC causal ordering & Cross-Range 2PC intents verified!", (ts1, ts2))
```

### 3 quick variations to try

1. **Spanner `commit-wait` Simulation:** Add an `epsilon_ms = 7` interval to `HybridLogicalClock` and verify that waiting `2 * epsilon_ms` guarantees real-time external consistency even without passing messages between clients.
2. **Range Merge:** Implement `_merge()` in Lab A so two tiny adjacent ranges automatically combine when their total keys drop below threshold.
3. **Intent Resolution on Read:** Add a `read(key)` method in Lab B that checks `self.intents[key]`—if `txn_records[tid] == "COMMITTED"`, return the intent value immediately even before Phase 2 cleanup finishes!

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **Why do auto-incrementing primary keys (`SERIAL`) destroy write throughput in Spanner and CockroachDB?**  
   Because ranges are sorted lexicographically by primary key, every new `INSERT` (`id=1001, 1002, 1003...`) lands on the **exact same rightmost 64 MB range**—turning a 500-node cluster into a 1-node bottleneck! Fix it with **UUID v4**, bit-reversed sequences, or **hash-sharded indexes** (`shard_bucket = hash(id) % 16`).

2. **What happens in CockroachDB if a server's NTP clock drifts by 5 seconds (exceeding `max_offset = 250 ms`)?**  
   To protect external consistency and prevent silent causal anomalies, a node whose clock offset diverges beyond `max_offset` from peer gossip **intentionally self-terminates (crashes itself)**! The remaining Raft quorum stays healthy and serves traffic without corruption.

3. **How does Spanner execute global read-only transactions across 5 continents without taking ANY locks?**  
   Thanks to **TrueTime + MVCC**, a read-only transaction simply picks a safe snapshot timestamp `s = TrueTime.now().latest` (or slightly in the past). Every range replica that has caught up past `s` serves the exact MVCC version `<= s` locally **without acquiring locks or blocking concurrent writers**.

4. **How do you balance surviving a full region outage (`SURVIVE REGION FAILURE`) against fast local writes?**  
   Surviving 1 full region outage requires placing voting replicas across **at least 3 regions** (e.g., `us-east`, `us-central`, `us-west`), so every write pays 1 cross-region WAN RTT (`~30–60 ms`) to reach 2-of-3 quorum. For latency-sensitive non-critical tables, relax to `SURVIVE ZONE FAILURE` (3 AZs inside 1 region → `< 5 ms` writes) and reserve 3-region quorums for core ledger/account tables.

5. **How do you satisfy GDPR data residency ("EU data must stay in EU") in a global active-active database?**  
   Use **`REGIONAL BY ROW`** locality where every row includes a `region` column in its primary key prefix (`(eu-west, user_id)`). Zone configs constrain all voting replicas and Leaseholders for `eu-west` ranges strictly to EU datacenters—EU data never crosses the Atlantic, while global metadata tables remain readable everywhere.

---

## 30-second chapter cheat sheet

- **Horizontal scaling:** Slice the ordered SQL keyspace into **64 MB Ranges**, each an independent **Multi-Raft group** with automatic online splitting and rebalancing.
- **Distributed transactions:** Run **2PC on top of Raft** using **Write Intents** and a Raft-replicated `TXN_RECORDS` table—plus **Parallel Commits** to cut latency from 2 WAN RTTs down to **1 WAN RTT**.
- **Global time & MVCC:** **Spanner TrueTime** uses GPS/atomic clocks + `commit-wait` ($2\epsilon$); **CockroachDB** uses commodity NTP + **Hybrid Logical Clocks (HLC)** + uncertainty read-refreshes.
- **Fast reads & GDPR:** Serve `< 5 ms` local **Follower Reads** using **Closed Timestamps** (`AS OF SYSTEM TIME`), and pin rows with **`REGIONAL BY ROW`** zone configs.
- **Hotspot killer:** Never use monotonic `AUTO_INCREMENT` PKs—use **UUIDs** or **region-prefixed / hash-sharded keys**.

**Next chapter — Practice 48 — Design a Distributed CI/CD & Artifact Build Platform (GitHub Actions).**

---

## Technical References

- [Google Research (OSDI 2012): Spanner — Google's Globally-Distributed Database](https://research.google/pubs/spanner-googles-globally-distributed-database/)
- [Google Cloud Architecture: Spanner TrueTime and External Consistency](https://cloud.google.com/spanner/docs/true-time-external-consistency)
- [Cockroach Labs (SIGMOD 2020): CockroachDB — The Resilient Geo-Distributed SQL Database](https://dl.acm.org/doi/10.1145/3318464.3386134)
- [Cockroach Labs Engineering: Parallel Commits — 1-RTT Distributed Transactions](https://www.cockroachlabs.com/blog/parallel-commits/)
- [Sandeep Kulkarni et al.: Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases (HLC Paper)](https://cse.buffalo.edu/tech-reports/2014-04.pdf)
