# Chapter 49 — Practice 41 — Design a Distributed Message Broker & Event Streaming Platform (Kafka)

*System Design Interview Preparation: From Zero to Offer · Part 9 — Extended Advanced Practice Projects (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 49 of 60 · Practice 41 of 50 (Level 3 — Advanced) · Previously: Real-Time Ad Click Aggregation & Billing Pipeline · Now: Distributed Message Broker & Event Streaming Platform (Kafka) · Next: Search Engine & Page Ranking System (Google Search)  
> **One-sentence big idea:** Store events in **append-only segmented commit logs** with **sparse `.index` files** and **Zero-Copy (`sendfile`)** reads, scale via **partitions and consumer groups**, and guarantee durability with **ISR, `acks=all`, High Watermark, and KRaft quorum metadata**.

---

## Step 1 (R): Clarifying Requirements

In most system design interviews you *use* Kafka as a box. Here, you must design **Kafka itself**—a distributed, durable, high-throughput event streaming platform.

**Functional requirements:**
- **Topic & partition management:** Create topics split into `P` ordered partitions with configurable replication factor `RF` (default `3`).
- **Publish (Produce):** Producers append keyed or unkeyed messages to a topic with strict **per-partition ordering** and configurable durability (`acks=0`, `acks=1`, `acks=all`).
- **Subscribe (Consume) & Consumer Groups:** Support both **pub/sub** (independent consumer groups each read all events) and **work queues** (consumers inside one group split partitions so each partition is read by at most one consumer).
- **Offset tracking & replay:** Consumers commit offsets and can rewind to any past offset or timestamp to replay history.
- **Retention & compaction:** Retain logs by time (e.g., 7 days), by size, or via **log compaction** (keep the latest value for every key).

**Non-functional requirements:**
- **Massive throughput:** Sustain **1,000,000+ messages/sec** (~1 GB/sec write ingress) and **3× read fan-out** (~3 GB/sec egress).
- **Low latency:** `< 10 ms` p99 publish latency with batching enabled.
- **Zero acknowledged data loss:** Survive broker crashes without losing any message acknowledged under `acks=all`.
- **High availability & elastic scaling:** Automatically elect new partition leaders within seconds and rebalance consumers smoothly.

**Out of scope:** Stream-processing DSLs (Kafka Streams / Flink), Schema Registry governance UI, and active-active cross-region replication (MirrorMaker).

---

## Step 2 (E): Back-of-the-Envelope Math

Simple hardware math explains why Kafka uses sequential disk logs instead of random B-Trees:

- **Write ingress:** 1,000,000 messages/sec × 1 KB average payload = **1 GB/sec** raw ingress (~400 MB/sec with LZ4 batch compression).
- **Replication write amplification:** With `RF = 3` (1 leader + 2 followers), cluster disk writes = 1 GB/sec × 3 = **3 GB/sec** (~260 TB/day).
- **7-day retention storage:** 260 TB/day × 7 ≈ **1.8 PB** raw (or ~720 TB compressed)—too large for RAM, so logs must live on disk and offload old segments to object storage.
- **Read egress:** 3 independent consumer groups reading live traffic = 3 × 1 GB/sec = **3 GB/sec** egress (mostly served straight from the OS **Page Cache**!).
- **Disk & broker sizing:** Random disk I/O manages ~100–5,000 IOPS, whereas **sequential disk I/O** sustains **600 MB/s–2 GB/s** per NVMe drive. At ~150 MB/s sustained per broker (leaving headroom for catch-up reads), we need **~25–30 brokers** hosting ~100–300 partitions for hot topics.

**Math takeaway:** Sequential disk appends plus OS Page Cache + `sendfile` zero-copy let cheap disks match memory speed—without blowing up JVM garbage collection.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core Binary Wire Protocol (TCP RPCs)

Kafka uses a compact binary protocol over persistent TCP connections (not HTTP/JSON) to minimize CPU and serialization overhead.

| RPC Request | Key Payload Fields | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `ProduceRequest` | `topic, partition, acks, record_batch_bytes` | `{ base_offset, error_code, throttle_ms }` | Append compressed batch of messages to partition leader |
| `FetchRequest` | `topic, partition, fetch_offset, max_bytes, min_bytes` | `{ high_watermark, record_batch_bytes }` | Pull batch from offset (used by both consumers & follower replicas!) |
| `MetadataRequest` | `topics[]` | `{ brokers[], topic_partition_leaders[] }` | Discover partition leaders and cluster topology |
| `JoinGroup / SyncGroup` | `group_id, member_id, protocol_type, assignments` | `{ generation_id, leader_id, assigned_partitions[] }` | Coordinate consumer group membership & partition rebalance |
| `OffsetCommit / Fetch` | `group_id, topic, partition, committed_offset` | `{ committed_offset, error_code }` | Persist or read a group's last processed offset |

### High-Level Architecture

```mermaid
flowchart LR
    P["Producers (Batch + Partitioner)"] -->|"ProduceRequest (acks=all)"| B1["Broker 1 (P0 Leader, P1 Follower)"]
    P --> B2["Broker 2 (P1 Leader, P0 Follower)"]
    B1 <-->|"Internal Fetch (ISR Sync)"| B2
    B1 <-->|"Internal Fetch (ISR Sync)"| B3["Broker 3 (P0, P1 Follower)"]
    B1 --> LOG1[("OS Page Cache + Segmented .log / .index")]
    B2 --> LOG2[("OS Page Cache + Segmented .log / .index")]
    LOG1 -.->|"Offload Sealed Segments"| S3[("Tiered Object Storage (S3)")]
    B1 -->|"Zero-Copy sendfile()"| CG1["Consumer Group A (Billing)"]
    B2 -->|"Zero-Copy sendfile()"| CG1
    B1 -->|"Zero-Copy sendfile()"| CG2["Consumer Group B (Analytics)"]
    KR["KRaft Controller Quorum (3-5 Raft Nodes)"] -.->|"__cluster_metadata Watch"| B1
    KR -.->|"Leader Election & ISR Updates"| B2
    KR -.-> B3
```

**Data plane vs. control plane:** Producers hash `message.key` (e.g., `murmur2(key) % num_partitions`) and send batches directly to the partition's **Leader Broker**. Followers continuously issue internal `FetchRequest` calls to copy the leader's log. Consumers pull batches from the leader (or closest follower) using **Zero-Copy `sendfile`**. Meanwhile, a dedicated **KRaft Controller Quorum** manages topic layouts, broker heartbeats, and leader elections via an internal Raft log.

### UML Design

#### Broker & Partition Log Class Diagram

```mermaid
classDiagram
    class BrokerNode {
        +int brokerId
        -Map~TopicPartition, PartitionLog~ partitions
        -GroupCoordinator coordinator
        +handleProduce(req) ProduceResponse
        +handleFetch(req) FetchResponse
    }
    class PartitionLog {
        +String topic
        +int partitionId
        +long logEndOffset
        +long highWatermark
        -List~LogSegment~ segments
        +appendBatch(records) long
        +readFromOffset(offset, maxBytes) ByteSlice
    }
    class LogSegment {
        +long baseOffset
        +File logFile
        +File sparseIndexFile
        +File timeIndexFile
        +append(record) long
        +lookupPhysicalPosition(offset) long
    }
    class ISRReplicationManager {
        +int leaderBrokerId
        +Set~int~ inSyncReplicas
        +int minInSyncReplicas
        +recordFollowerFetch(brokerId, leo) void
        +advanceHighWatermark() long
    }
    class KRaftController {
        +int activeControllerId
        -RaftLog clusterMetadataLog
        +electNewLeader(topicPartition) int
        +updateISR(topicPartition, newIsr) void
    }
    BrokerNode "1" *-- "*" PartitionLog : hosts
    PartitionLog "1" *-- "*" LogSegment : rolls every 1 GB
    PartitionLog "1" --> "1" ISRReplicationManager : tracks durability
    KRaftController ..> BrokerNode : pushes metadata deltas
```

#### `Produce(acks=all)` & High Watermark Sequence Diagram

```mermaid
sequenceDiagram
    participant Prod as Producer
    participant Lead as Partition Leader (B1)
    participant F1 as Follower 1 (B2)
    participant F2 as Follower 2 (B3)
    participant Cons as Consumer

    Prod->>Lead: ProduceBatch(offset=100..104, acks=all)
    Lead->>Lead: Append to local .log (LEO = 105, HW = 100)
    par Follower Replication
        F1->>Lead: Fetch(from=100)
        Lead-->>F1: Records 100..104
        F1->>F1: Append locally (LEO = 105)
        F1->>Lead: Fetch(from=105) [proves F1 has <=104]
    and
        F2->>Lead: Fetch(from=100)
        Lead-->>F2: Records 100..104
        F2->>F2: Append locally (LEO = 105)
        F2->>Lead: Fetch(from=105) [proves F2 has <=104]
    end
    Lead->>Lead: All ISR reached 105 -> Advance HW = 105
    Lead-->>Prod: Ack(base_offset=100, OK)
    Cons->>Lead: Fetch(from=100)
    Lead-->>Cons: Zero-Copy sendfile(100..104, up to HW=105)
```

### Detailed Database & Storage Schema Design

Kafka does **not** use an external relational DB for messages—its core database is an **on-disk segmented commit log**, paired with two compacted internal metadata logs (`__cluster_metadata` and `__consumer_offsets`).

#### Cluster Metadata Entity-Relationship Diagram

```mermaid
erDiagram
    TOPICS ||--o{ PARTITIONS : "divided into"
    BROKERS ||--o{ PARTITIONS : "leads / replicates"
    PARTITIONS ||--o{ LOG_SEGMENTS : "stored as"
    CONSUMER_GROUPS ||--o{ CONSUMER_OFFSETS : "commits"
    PARTITIONS ||--o{ CONSUMER_OFFSETS : "tracked per"

    TOPICS {
        uuid topic_id PK
        varchar topic_name UK
        int partition_count
        smallint replication_factor
        varchar cleanup_policy
        bigint retention_ms
    }
    PARTITIONS {
        uuid topic_id PK
        int partition_id PK
        int leader_broker_id FK
        int leader_epoch
        jsonb replicas
        jsonb isr
    }
    BROKERS {
        int broker_id PK
        varchar host_port
        varchar rack_id
        varchar status
        timestamp last_heartbeat
    }
    LOG_SEGMENTS {
        bigint base_offset PK
        varchar log_file_path
        bigint size_bytes
        bigint max_timestamp_ms
        boolean is_sealed
        varchar tiered_s3_uri
    }
    CONSUMER_GROUPS {
        varchar group_id PK
        int coordinator_broker_id
        int generation_id
        varchar state
    }
    CONSUMER_OFFSETS {
        varchar group_id PK
        varchar topic_name PK
        int partition_id PK
        bigint committed_offset
        timestamp updated_at
    }
```

#### On-Disk Partition Segment & Sparse Index Layout

Each partition directory (e.g., `/data/orders-0/`) holds rolling **1 GB** segment triplets named by their 20-digit `base_offset`:

```text
/data/orders-0/
├── 00000000000000000000.log        # Append-only compressed RecordBatches (sequential bytes)
├── 00000000000000000000.index      # Sparse offset index: [4B relative_offset | 4B file_byte_pos]
├── 00000000000000000000.timeindex  # Sparse time index:   [8B timestamp_ms    | 4B relative_offset]
├── 00000000000001048576.log        # Next active 1 GB segment
└── leader-epoch-checkpoint         # Maps (leader_epoch -> start_offset) to truncate divergent logs
```

- **Why sparse `.index` works:** Instead of indexing every single message (which would waste gigabytes of RAM), Kafka appends **one 8-byte entry every 4 KB** (`log.index.interval.bytes`). To read offset `1,052,310`: (1) binary-search segment filenames (`O(log S)`), (2) binary-search the memory-mapped `.index` (`O(log I)`) to find the nearest byte offset `<= 1,052,310`, and (3) scan at most 4 KB sequentially in `.log`.

#### Control-Plane Metadata & Offset Schema (Logical SQL View of Compacted Logs)

In production, Kafka persists these inside compacted Raft/Kafka topics (`__cluster_metadata` and `__consumer_offsets`, sharded by `abs(hash(group_id)) % 50` partitions). Here is the exact equivalent relational schema and constraints:

```sql
CREATE TABLE cluster_partitions (
    topic_id         UUID        NOT NULL,
    partition_id     INTEGER     NOT NULL CHECK (partition_id >= 0),
    leader_broker_id INTEGER     NOT NULL,
    leader_epoch     INTEGER     NOT NULL DEFAULT 0,
    replicas         INTEGER[]   NOT NULL,
    isr              INTEGER[]   NOT NULL,
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (topic_id, partition_id),
    CONSTRAINT chk_isr_subset_replicas CHECK (isr <@ replicas)
);

-- Fast broker-failure failover lookup: find all partitions led by a crashed broker
CREATE INDEX idx_partitions_leader_broker
    ON cluster_partitions (leader_broker_id, topic_id, partition_id);

CREATE TABLE consumer_offsets (
    group_id         VARCHAR(128) NOT NULL,
    topic_name       VARCHAR(249) NOT NULL,
    partition_id     INTEGER      NOT NULL,
    committed_offset BIGINT       NOT NULL CHECK (committed_offset >= 0),
    metadata         VARCHAR(256) NULL,
    updated_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (group_id, topic_name, partition_id)
);

-- Powers Group Coordinator offset recovery per consumer group
CREATE INDEX idx_consumer_offsets_group_updated
    ON consumer_offsets (group_id, updated_at DESC);
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Segmented Commit Log, Page Cache & Zero-Copy (`sendfile`)

In a traditional server, sending bytes from disk to a network socket requires **4 copies and 4 context switches**: Disk → OS Kernel Page Cache → User-Space App Buffer → Kernel Socket Buffer → NIC.

Kafka uses the Linux **`sendfile()`** system call (**Zero-Copy**): the OS DMA engine transfers bytes directly from the **Kernel Page Cache → NIC buffer** (only 2 copies, zero user-space copies, zero JVM heap allocation!). Because consumers mostly read recent data that producers just wrote, the bytes are *already warm* in the Page Cache—meaning disk reads hit **0%** on live traffic. Rolling into fixed 1 GB segments also makes deleting expired 7-day-old data an instant `O(1)` `unlink()` file delete instead of expensive row deletes.

### 2. Partitions & Consumer Group Rebalancing

A partition is the unit of both **ordering** and **parallelism**:
- **Ordering:** Messages with the same key (`order_id`) hash to the same partition and stay strictly ordered.
- **Parallelism ceiling:** Inside one consumer group, a partition can be assigned to **only one consumer** at a time. Adding a 13th consumer to a 12-partition topic leaves that consumer idle!
- **Cooperative Sticky Rebalancing:** Classic *"Eager"* rebalances caused a stop-the-world pause where every consumer dropped all partitions whenever one node restarted. Modern **Cooperative Sticky** rebalancing only revokes the minimal subset of partitions that actually need to move, keeping the rest of the group processing continuously.

### 3. ISR, `acks=all`, `min.insync.replicas` & High Watermark

How do we guarantee zero data loss without waiting for slow or dead replicas?
- **ISR (In-Sync Replicas):** The set of followers that have caught up with the leader within `replica.lag.time.max.ms` (e.g., 30 seconds). Slow followers are kicked out of the ISR so they don't stall the cluster.
- **`acks=all` + `min.insync.replicas=2` (with `RF=3`):** A write succeeds only after **every replica currently in the ISR** persists the batch, *and* at least 2 replicas are alive in the ISR. If 2 brokers crash leaving only 1 replica, the leader refuses new writes (`NotEnoughReplicasException`) instead of silently risking data loss!
- **High Watermark (HW):** The lowest offset replicated to *all* ISR members. Consumers can **never** read beyond `HW`. If the leader crashes before a follower copies offset `105`, the new leader uses its **Leader Epoch** to truncate uncommitted offsets above `HW`, preventing split-brain dirty reads.

### 4. KRaft Controller Quorum, Log Compaction & Tiered Storage

- **KRaft (No More ZooKeeper):** Older Kafka depended on ZooKeeper, creating split-brain metadata bugs and capping clusters at ~200K partitions because a controller restart had to reload everything from ZK. **KRaft** embeds a Raft quorum right inside Kafka controllers, storing all topic/ISR changes in an append-only `__cluster_metadata` log that brokers tail asynchronously—cutting failover time from minutes to milliseconds.
- **Log Compaction:** For changelog topics (like user profiles or `__consumer_offsets`), a background cleaner scans sealed segments and keeps only the **latest record per key** (plus tombstone `null` values for deletes).
- **Tiered Storage (KIP-405):** Once a 1 GB segment is sealed, brokers upload it asynchronously to cheap **S3 / GCS** while keeping only the latest 24 hours on fast local NVMe. Replaying 30 days of history fetches directly from S3 without impacting live NVMe writes or slow broker disk recovery.

---

## Easy way to remember this

Think of Kafka as a **row of numbered shipping-ledger binders** (partitions). Clerks only write new lines at the bottom of the open binder (**append-only**), drop a sticky tab every 10 pages (**sparse `.index`**), photocopy pages straight from the desk to trucks without retyping (**Zero-Copy**), and only stamp a line *"Final"* (**High Watermark**) once at least two backup binders hold the exact same line (**ISR + `acks=all`**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Segmented Commit Log, Sparse `.index` Binary Search & Log Compaction

```python
import bisect


class LogSegment:
    def __init__(self, base_offset, max_records=4, index_interval=2):
        self.base_offset = base_offset
        self.max_records = max_records
        self.index_interval = index_interval
        self.records = []       # [(offset, key, value)]
        self.sparse_index = []  # [(offset, list_position)]

    def is_full(self):
        return len(self.records) >= self.max_records

    def append(self, offset, key, value):
        pos = len(self.records)
        if pos % self.index_interval == 0:
            self.sparse_index.append((offset, pos))
        self.records.append((offset, key, value))

    def read_from(self, target_offset, limit=10):
        # Binary-search sparse index, then tiny sequential scan
        idx_offsets = [entry[0] for entry in self.sparse_index]
        i = bisect.bisect_right(idx_offsets, target_offset) - 1
        start_pos = self.sparse_index[max(0, i)][1]
        out = []
        for off, k, v in self.records[start_pos:]:
            if off >= target_offset:
                out.append((off, k, v))
                if len(out) >= limit:
                    break
        return out


class PartitionCommitLog:
    def __init__(self, max_seg_records=4):
        self.max_seg_records = max_seg_records
        self.next_offset = 0
        self.segments = [LogSegment(0, max_seg_records)]

    def append(self, key, value):
        if self.segments[-1].is_full():
            self.segments.append(LogSegment(self.next_offset, self.max_seg_records))
        off = self.next_offset
        self.segments[-1].append(off, key, value)
        self.next_offset += 1
        return off

    def read(self, offset, limit=5):
        bases = [s.base_offset for s in self.segments]
        seg_idx = max(0, bisect.bisect_right(bases, offset) - 1)
        results = []
        while seg_idx < len(self.segments) and len(results) < limit:
            results.extend(self.segments[seg_idx].read_from(offset, limit - len(results)))
            seg_idx += 1
        return results

    def compact_sealed_segments(self):
        """Keep only the latest value for each key across all sealed (non-active) segments."""
        latest_offset = {}
        sealed = self.segments[:-1]
        for seg in sealed:
            for off, k, v in seg.records:
                latest_offset[k] = off
        compacted = []
        for seg in sealed:
            for off, k, v in seg.records:
                if latest_offset[k] == off and v is not None:  # Drop stale keys & tombstones
                    compacted.append((off, k, v))
        return compacted


log = PartitionCommitLog(max_seg_records=4)
events = [("u1", "v1"), ("u2", "v1"), ("u1", "v2"), ("u3", "v1"),
          ("u2", None), ("u1", "v3"), ("u4", "v1"), ("u4", "v2"), ("u5", "active")]
for k, v in events:
    log.append(k, v)

assert len(log.segments) == 3
assert log.read(5, limit=3) == [(5, "u1", "v3"), (6, "u4", "v1"), (7, "u4", "v2")]
compacted = log.compact_sealed_segments()
assert compacted == [(3, "u3", "v1"), (5, "u1", "v3"), (7, "u4", "v2")]  # u2 tombstone dropped!
print("Lab A PASS: Segments =", len(log.segments), "| Compacted sealed =", compacted)
```

### Lab B: ISR Replication, `acks=all` + `min.insync.replicas`, High Watermark & Partition Assigner

```python
class PartitionReplicaGroup:
    def __init__(self, leader_id, replicas, min_isr=2):
        self.leader_id = leader_id
        self.replicas = list(replicas)
        self.isr = set(replicas)
        self.min_isr = min_isr
        self.logs = {b: [] for b in replicas}
        self.high_watermark = 0

    def produce(self, msg, acks="all"):
        if acks == "all" and len(self.isr) < self.min_isr:
            return None, "NotEnoughReplicasException"
        offset = len(self.logs[self.leader_id])
        self.logs[self.leader_id].append(msg)
        if acks == "1":
            return offset, "OK_LEADER_ONLY"
        return offset, "PENDING_ISR_SYNC"

    def follower_fetch(self, broker_id):
        if broker_id not in self.isr:
            return
        leader_log = self.logs[self.leader_id]
        f_log = self.logs[broker_id]
        f_log.extend(leader_log[len(f_log):])
        self.high_watermark = min(len(self.logs[b]) for b in self.isr)

    def drop_slow_follower(self, broker_id):
        self.isr.discard(broker_id)
        if self.isr:
            self.high_watermark = min(len(self.logs[b]) for b in self.isr)

    def consumer_fetch(self, offset):
        # Consumers NEVER read uncommitted records past High Watermark!
        return self.logs[self.leader_id][offset:self.high_watermark]


def assign_sticky_partitions(num_partitions, consumers):
    assignment = {c: [] for c in sorted(consumers)}
    for p in range(num_partitions):
        owner = sorted(consumers)[p % len(consumers)]
        assignment[owner].append(p)
    return assignment


pg = PartitionReplicaGroup(leader_id=1, replicas=[1, 2, 3], min_isr=2)
off0, st0 = pg.produce("order:100", acks="all")
assert off0 == 0 and st0 == "PENDING_ISR_SYNC"
assert pg.consumer_fetch(0) == []  # Not yet committed to all ISR -> HW still 0!

pg.follower_fetch(2)
pg.follower_fetch(3)
assert pg.high_watermark == 1 and pg.consumer_fetch(0) == ["order:100"]

pg.drop_slow_follower(3)  # ISR={1,2} still >= min_isr(2)
off1, _ = pg.produce("order:101", acks="all")
pg.follower_fetch(2)
assert pg.high_watermark == 2 and pg.consumer_fetch(1) == ["order:101"]

pg.drop_slow_follower(2)  # ISR={1} < min_isr(2) -> refuse writes to prevent data loss!
off2, err = pg.produce("order:102", acks="all")
assert off2 is None and err == "NotEnoughReplicasException"

rebalanced = assign_sticky_partitions(6, ["c1", "c2", "c3"])
assert rebalanced == {"c1": [0, 3], "c2": [1, 4], "c3": [2, 5]}
print("Lab B PASS: HW =", pg.high_watermark, "| ISR guard =", err, "| Group =", rebalanced)
```

### 3 quick variations to try

1. **Leader Epoch truncation:** Simulate a leader crash after writing offset `5` locally (HW still `4`), elect follower `2` at `epoch=2`, and have crashed broker `1` truncate offset `5` when it rejoins.
2. **Timestamp seek (`.timeindex`):** Add `(timestamp_ms, offset)` entries to `LogSegment` and implement `offset_for_time(ts)` so consumers can rewind to *"30 minutes ago"*.
3. **Producer idempotency (`PID + seq`):** Track `(producer_id, last_seq)` on the leader so retried batches with a duplicate sequence number are ignored without creating duplicate records.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How does Kafka deliver exactly-once semantics (EOS) if a producer retries after a network timeout?**  
   Enable **Idempotent Producers** (`enable.idempotence=true`): each producer gets a unique `ProducerID (PID)` and stamps every batch with a monotonically increasing `sequence_number`. The partition leader tracks the last 5 sequence numbers per `PID` and silently deduplicates retries. For atomic multi-partition writes (consume-transform-produce), add a **Transaction Coordinator** with two-phase commit markers (`COMMIT`/`ABORT`) so `read_committed` consumers skip aborted messages.

2. **What happens if one hot key (e.g., a mega-merchant `merchant_id=1`) overloads a single partition?**  
   Hashing strictly by `merchant_id` pins all its traffic to one partition—creating a hot broker and lagging consumer. Fix it with **salted keys** (`merchant_id + "#" + rand(0..9)`) when strict global ordering for that merchant isn't required, or dedicate an isolated topic for top-1% whale tenants so they cannot starve normal tenants.

3. **Why does Kafka let consumers pull messages instead of having brokers push them?**  
   A **pull model** lets each consumer control its own pace—a fast analytics worker and a slow database writer can read the same partition without the broker tracking per-consumer backpressure or crashing slow consumers. Pull also allows consumers to batch aggressively (`fetch.min.bytes` + `fetch.max.wait.ms`), maximizing throughput.

4. **Can you reduce the number of partitions in an existing topic? What happens when you increase them?**  
   You **cannot** shrink partition count in place without creating a new topic. You *can* increase partitions, but `hash(key) % P` immediately changes—meaning future events for `user_42` land on a different partition than older events, temporarily breaking key ordering until old events drain. Always over-provision partitions thoughtfully up front.

5. **How do you handle "poison pill" messages that crash a consumer over and over?**  
   Never block a partition forever on one bad JSON payload. Catch deserialization/processing errors after `N` fast retries, publish the failed record plus error headers to a **Dead Letter Queue (DLQ)** topic, commit the offset to unblock healthy messages, and alert on-call engineers to inspect and replay the DLQ.

---

## 30-second chapter cheat sheet

- **Storage engine:** **Append-only segmented commit logs** (1 GB `.log` + sparse `.index` + `.timeindex`) turn random I/O into sequential writes and `O(1)` segment deletes.
- **Speed secret:** **OS Page Cache + Zero-Copy (`sendfile`)** transfer bytes straight from kernel memory to the NIC with zero user-space copying.
- **Scale & ordering:** **Partitions** give strict per-key ordering and parallelism; **Consumer Groups** assign at most one consumer per partition using **Cooperative Sticky** rebalancing.
- **Zero data loss:** Combine **`RF=3`**, **`acks=all`**, **`min.insync.replicas=2`**, **High Watermark** read boundaries, and **KRaft** Raft-backed metadata quorum.

**Next chapter — Practice 42 — Design a Search Engine & Page Ranking System (Google Search).**

---

## Technical References

- [Apache Kafka Documentation: Design & Implementation (Log, Zero-Copy, Replication)](https://kafka.apache.org/documentation/#design)
- [KIP-500: Replace ZooKeeper with a Self-Managed Metadata Quorum (KRaft)](https://cwiki.apache.org/confluence/display/KAFKA/KIP-500%3A+Replace+ZooKeeper+with+a+Self-Managed+Metadata+Quorum)
- [Jay Kreps: The Log — What Every Software Engineer Should Know About Real-Time Data's Unifying Abstraction](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)
- [Linux Manual Page: `sendfile(2)` — Transfer Data Between File Descriptors](https://man7.org/linux/man-pages/man2/sendfile.2.html)
- [KIP-405: Kafka Tiered Storage](https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage)
