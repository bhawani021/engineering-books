# Chapter 34 — Practice 26 — Design a Live Polling & Voting System

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 34 of 60 · Practice 26 of 50 (Level 1 — Beginner) · Previously: Real-Time Gaming Leaderboard · Now: Live Polling & Voting System · Next: Image Upload, Resize & CDN Thumbnail Service  
> **One-sentence big idea:** Buffer bursty votes through **Kafka**, spread hot counts across **sharded counters**, enforce one-vote-per-user with a fast Redis guard plus a database `UNIQUE` constraint, and broadcast aggregated snapshots every 1–2 seconds over SSE.

Think about a live TV finale or a mega-streamer asking two million viewers, "Who wins tonight? Vote in the next 60 seconds!" Suddenly 500,000 votes per second slam a single poll—all trying to increment the exact same 2 to 4 option counters. Let us walk through **R-E-D-S** to build a voting system that never drops a vote, never counts a user twice, and updates every screen smoothly.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

Lock down rules around fairness, freshness, and scale before sketching.

### Functional Requirements
1. **Create a poll:** Hosts create a poll with a question, 2–10 options, `opens_at`, and `closes_at` timestamps.
2. **Cast a vote:** Authenticated users pick one option while the poll is `OPEN`.
3. **One vote per user per poll:** Repeat submissions from the same user must be rejected cleanly (no double voting).
4. **Live results stream:** Viewers watch vote totals and percentages update live on screen.
5. **Immutable close & audit trail:** Once `closes_at` passes (or the host closes it), no new votes are accepted and the final tally is frozen with an auditable record.

### Non-Functional Requirements
- **Extreme burst writes:** Absorb up to **500,000 votes/sec** during live TV or sports broadcasts.
- **Massive concurrent viewers:** Stream live results to **2 million concurrent viewers** on a single hot poll.
- **Low vote-ack latency:** `POST /votes` returns `202 Accepted` in **< 100 ms** at p99.
- **Near-real-time results:** Viewers see updated counts every **1–2 seconds** (eventual consistency during voting; exact consistency after close).
- **Zero double counting & auditability:** Every accepted vote is durably recorded and reconcilable against the final tally.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Big broadcast spikes make the math super interesting—and immediately expose the bottlenecks.

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Peak Vote Burst** | 10M voters in a 20-sec TV window | **~500,000 votes/sec** |
| **Vote Event Payload** | `poll_id` + `user_id` + `option_id` + `ts` | **~100 bytes/vote** |
| **Peak Write Bandwidth** | 500k/sec × 100 bytes | **~50 MB/sec** (easy for Kafka!) |
| **Single DB Row Limit** | `UPDATE options SET count = count + 1` | **~1,000–3,000/sec** (melts instantly!) |
| **Sharded Counter Buckets** | 500k/sec ÷ 16–32 shards per option | **~15k–30k/sec per bucket** (safe in Redis) |
| **Live Broadcast Payload** | 4 options JSON ≈ 250 bytes every 2 sec | **125 B/sec per viewer** |
| **Egress for 2M Viewers** | 2M × 125 B/sec | **~250 MB/sec (~2 Gbps)** via CDN/SSE edge |

Look at the two numbers that shape the entire architecture: a single SQL row lock dies around 2,000 writes/sec, yet **500k votes/sec is only 50 MB/sec** into Kafka. And broadcasting one 250-byte snapshot every 2 seconds instead of 500k individual events saves **1,000,000×** network bandwidth!

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### REST & Streaming APIs

| Endpoint | Protocol | Request / Params | Response & Notes |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/polls` | REST | `{ "question", "options": [...], "closes_at" }` | `201 Created` `{ "poll_id", "status": "OPEN" }` |
| `POST /api/v1/polls/{poll_id}/votes` | REST | `{ "option_id" }` + Auth JWT (`user_id`) | `202 Accepted` (or `409 Conflict` duplicate, `403` closed) |
| `GET /api/v1/polls/{poll_id}/stream` | **SSE** | `Accept: text/event-stream` | Pushes `{ total, options: [{id, count, pct}], as_of }` every 1–2s |
| `POST /api/v1/polls/{poll_id}/close` | REST | Host auth token | `200 OK` marks poll `CLOSED`, triggers exact final reconciliation |
| `GET /api/v1/polls/{poll_id}/results` | REST | None | `200 OK` immutable final tally once `FINALIZED` |

### High-Level Architecture

```mermaid
flowchart LR
    Voter["Voter App"] --> GW["API Gateway / Vote Edge"]
    GW --> Dedup["Redis Fast Guard (SETNX / Bloom)"]
    GW --> Kafka["Kafka (votes topic, partitioned by user_id)"]
    Kafka --> Workers["Vote Consumers (Batch Workers)"]
    Workers --> DB["Sharded PostgreSQL (votes ledger)"]
    Workers --> Counters["Redis Sharded Counters (K buckets/option)"]
    Agg["Snapshot Aggregator (Every 1-2s)"] --> Counters
    Agg --> PubSub["Redis Pub/Sub / Kafka Fan-Out"]
    PubSub --> SSE["SSE Edge Servers (2M Viewers)"]
    SSE --> Viewer["Live Viewers"]
```

**Vote write path:** The Vote Edge checks poll status (`OPEN` and `now < closes_at`) from local cached poll metadata, runs a fast Redis check (`SET poll:{id}:u:{uid} 1 NX EX 86400`), and publishes the vote to Kafka partitioned by `hash(poll_id, user_id)`. Returning `202 Accepted` decouples voters from database write latency.

**Count & live stream path:** Consumer workers batch-insert rows into the append-only `votes` table (`ON CONFLICT DO NOTHING` as the ironclad source of truth) and increment a random counter shard `poll:{id}:opt:{o}:shard:{0..K-1}` in Redis. Every 1–2 seconds, a lightweight Snapshot Aggregator sums the `K` shards per option and pushes one tiny JSON frame to SSE edge nodes.

### UML Design

#### Core Class Diagram

```mermaid
classDiagram
    class VoteGateway {
        -PollMetaCache pollCache
        -DuplicateGuard redisGuard
        -KafkaProducer producer
        +castVote(pollId, userId, optionId, now) VoteAck
    }
    class DuplicateGuard {
        +tryClaimVote(pollId, userId) bool
    }
    class VoteConsumerWorker {
        -VoteLedgerRepo ledgerRepo
        -ShardedCounterStore counterStore
        +processBatch(events) BatchResult
    }
    class ShardedCounterStore {
        -int numShards
        +incrementRandomShard(pollId, optionId, delta) void
        +sumOptionCounts(pollId, optionIds) Map~int, long~
    }
    class LiveBroadcastHub {
        -ShardedCounterStore counterStore
        +publishSnapshot(pollId) TallySnapshot
    }
    class PollState {
        <<enumeration>>
        DRAFT
        OPEN
        CLOSED
        FINALIZED
    }
    VoteGateway --> DuplicateGuard : fast reject
    VoteConsumerWorker --> ShardedCounterStore : batch INCRBY
    LiveBroadcastHub --> ShardedCounterStore : sums K shards
    VoteGateway ..> PollState : enforces OPEN
```

#### Critical Path Sequence Diagram (500k/sec Burst Vote + 1s SSE Snapshot)

```mermaid
sequenceDiagram
    participant V as Voter
    participant GW as VoteGateway
    participant R as Redis (Guard + Shards)
    participant K as Kafka (votes)
    participant W as Batch Worker
    participant DB as PostgreSQL (votes)
    participant SSE as SSE Hub -> Viewers

    V->>GW: POST /polls/p9/votes (user=u42, opt=2)
    GW->>R: SET poll:p9:u:u42 1 NX EX 86400
    alt Already Voted
        R-->>GW: nil
        GW-->>V: 409 Conflict (Already Voted)
    else First Attempt
        R-->>GW: OK
        GW->>K: Produce(key="p9:u42", payload={p9, u42, opt=2, ts})
        GW-->>V: 202 Accepted
    end

    K->>W: Pull batch of 500 votes
    W->>DB: INSERT INTO votes (...) ON CONFLICT (poll_id, user_id) DO NOTHING RETURNING option_id
    DB-->>W: 499 newly inserted votes
    W->>R: Pipeline INCRBY poll:p9:opt:2:shard:{rand(0..15)} +delta

    loop Every 1-2 seconds
        SSE->>R: MGET poll:p9:opt:*:shard:0..15
        R-->>SSE: Shard counts -> Sum per option
        SSE-->>V: SSE event: tally {opt1: 48%, opt2: 52%}
    end
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    POLLS ||--|{ POLL_OPTIONS : "offers"
    POLLS ||--o{ VOTES : "records"
    POLL_OPTIONS ||--o{ VOTES : "receives"
    POLLS ||--o{ POLL_FINAL_TALLIES : "freezes"

    POLLS {
        uuid poll_id PK
        bigint host_id
        text question
        varchar status
        timestamp opens_at
        timestamp closes_at
        timestamp finalized_at
    }
    POLL_OPTIONS {
        uuid poll_id PK
        smallint option_id PK
        varchar label
    }
    VOTES {
        uuid poll_id PK
        bigint user_id PK
        smallint option_id FK
        timestamp voted_at
        varchar receipt_hash
    }
    POLL_FINAL_TALLIES {
        uuid poll_id PK
        smallint option_id PK
        bigint final_count
        varchar audit_checksum
        timestamp finalized_at
    }
```

#### PostgreSQL DDL (Sharded by `hash(poll_id, user_id)` for `votes`)

```sql
CREATE TABLE polls (
    poll_id       UUID         PRIMARY KEY,
    host_id       BIGINT       NOT NULL,
    question      TEXT         NOT NULL,
    status        VARCHAR(16)  NOT NULL CHECK (status IN ('DRAFT', 'OPEN', 'CLOSED', 'FINALIZED')),
    opens_at      TIMESTAMPTZ  NOT NULL,
    closes_at     TIMESTAMPTZ  NOT NULL,
    finalized_at  TIMESTAMPTZ  NULL,
    CONSTRAINT chk_poll_window CHECK (closes_at > opens_at)
);

CREATE TABLE poll_options (
    poll_id       UUID         NOT NULL REFERENCES polls(poll_id),
    option_id     SMALLINT     NOT NULL,
    label         VARCHAR(120) NOT NULL,
    PRIMARY KEY (poll_id, option_id)
);

-- Source of truth: composite PK guarantees 1 vote per user per poll forever
CREATE TABLE votes (
    poll_id       UUID         NOT NULL,
    user_id       BIGINT       NOT NULL,
    option_id     SMALLINT     NOT NULL,
    voted_at      TIMESTAMPTZ  NOT NULL,
    receipt_hash  CHAR(64)     NOT NULL,
    PRIMARY KEY (poll_id, user_id)
);

-- Speeds up exact reconciliation query when a poll closes
CREATE INDEX idx_votes_poll_option
    ON votes (poll_id, option_id);

CREATE TABLE poll_final_tallies (
    poll_id        UUID        NOT NULL REFERENCES polls(poll_id),
    option_id      SMALLINT    NOT NULL,
    final_count    BIGINT      NOT NULL CHECK (final_count >= 0),
    audit_checksum CHAR(64)    NOT NULL,
    finalized_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (poll_id, option_id)
);
```

#### Redis & Kafka Key / Partition Schema

| Store | Key / Partition Pattern | Stored Value | TTL / Retention | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Redis (Fast Dedup)** | `poll:{poll_id}:u:{user_id}` | `"1"` (`SET NX`) | `poll_duration + 1h` | Rejects 99.9% of double-tap / bot retries in < 1 ms |
| **Redis (Sharded Count)** | `poll:{poll_id}:opt:{opt_id}:s:{0..15}` | Integer counter | `poll_duration + 24h` | Splits 500k/sec across 16 shards across Redis Cluster slots |
| **Kafka (`votes` topic)** | Partition key = `{poll_id}:{user_id}` | Protobuf/JSON vote | `7 days` | Serializes retries from the same user on one partition |
| **Redis Pub/Sub** | Channel `poll:live:{poll_id}` | 250-byte JSON tally | Ephemeral | Broadcasts 1–2s snapshots to all SSE edge servers |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Two-Layer Double-Vote Prevention
Checking only Redis is unsafe because Redis can evict keys or fail over during a storm. Checking only PostgreSQL on the hot path melts the database at 500k/sec. Combining **both** solves both problems:
- **Layer 1 (Fast Guard — Redis):** `SET poll:{id}:u:{uid} 1 NX EX 86400` stops accidental double-clicks and retry bots at the edge in 1 ms.
- **Layer 2 (Source of Truth — DB `UNIQUE`):** Even if Redis loses a key during failover, the consumer worker inserts into `votes` with `PRIMARY KEY (poll_id, user_id)` and `ON CONFLICT DO NOTHING`. Only rows actually inserted by the database increment the Redis sharded counter!

### 2. Absorbing 500k Votes/Sec with Kafka + Sharded Counters
Why does a single counter fail? Even Redis handles ~80k–100k increments/sec on a single hot key (one CPU core on one shard). If 400,000 viewers vote for Option A in the same second, that single key saturates one Redis node.

**The fix:**
1. **Kafka absorbs the spike:** 64+ Kafka partitions easily ingest 500k events/sec at 50 MB/sec and buffer them safely on disk.
2. **Batching in consumers:** Workers group 500 votes at a time, collapsing 500 single `+1` calls into one `INCRBY +312` for Option A and `+188` for Option B.
3. **Sharded counters (`K = 16` buckets):** Each worker picks a random bucket `0..15` (`poll:{id}:opt:{o}:s:{k}`), distributing writes evenly across the entire Redis Cluster. Readers simply `MGET` all 16 buckets and sum them.

### 3. Live SSE vs. WebSockets & 1–2 Second Snapshot Cadence
Viewers only *receive* tallies—they do not send chat messages over the stream. **Server-Sent Events (SSE)** over HTTP/2 is simpler than WebSockets, traverses corporate firewalls cleanly, and auto-reconnects out of the box.

Crucially, **never push every individual vote** to 2 million viewers (that would be 1 trillion messages/sec!). Push one **aggregated snapshot every 1–2 seconds**. The human eye cannot read numbers changing 500,000 times a second anyway, and CDN/edge fan-out delivers 1 message/sec to 2 million browsers effortlessly.

### 4. Audit Trail & Close-Poll Immutability
Live Redis counters are fast approximations (an edge timeout or consumer retry could briefly lag by 1 second). When `now() >= closes_at`:
1. The Vote Gateway immediately flips `status` to `CLOSED` and rejects new votes with `403 Forbidden` based on **server-side UTC time** (never trust the client clock).
2. Workers drain the remaining Kafka messages stamped with `voted_at <= closes_at`.
3. A finalizer job runs an exact `SELECT option_id, COUNT(*) FROM votes WHERE poll_id = $1 GROUP BY option_id`, computes a SHA-256 `audit_checksum` over sorted `(user_id, option_id)` receipts, writes immutable rows to `poll_final_tallies`, and sets `status = FINALIZED`.

---

## Easy way to remember this

- **Two locks against double-voting:** Redis `SET NX` for speed at the edge, SQL `PRIMARY KEY (poll_id, user_id)` for absolute truth.
- **Kafka + Batch + `K` Shards:** Buffers 500k/sec bursts and turns one hot key into `K` cool keys.
- **Aggregate before you broadcast:** Push 1 tiny SSE snapshot every 1–2 seconds—never push raw vote events to millions of viewers.
- **Freeze & reconcile on close:** Server clock cuts off voting, Kafka drains, SQL computes the exact immutable final tally.

---

## Hands-On Labs

### Lab A — Double-Vote Guard, Close-Poll Immutability & Audit Trail

Run this Python 3 prototype to test two-layer deduplication, server-side poll close enforcement, and exact final audit reconciliation.

```python
import hashlib
from collections import Counter


class LivePollEngine:
    def __init__(self, poll_id: str, options: list[str], closes_at: int):
        self.poll_id = poll_id
        self.options = set(options)
        self.closes_at = closes_at
        self.status = "OPEN"
        self.redis_guard = set()      # Fast edge dedup cache
        self.db_votes = {}            # (poll_id, user_id) -> (option_id, ts, receipt)
        self.final_tally = None

    def cast_vote(self, user_id: str, option_id: str, server_ts: int) -> tuple[int, str]:
        if self.status != "OPEN" or server_ts > self.closes_at:
            self.status = "CLOSED"
            return 403, "POLL_CLOSED"
        if option_id not in self.options:
            return 400, "INVALID_OPTION"
        if user_id in self.redis_guard:
            return 409, "DUPLICATE_FAST_GUARD"
        self.redis_guard.add(user_id)

        # Simulate durable DB write with UNIQUE(poll_id, user_id)
        pk = (self.poll_id, user_id)
        if pk in self.db_votes:
            return 409, "DUPLICATE_DB_CONSTRAINT"
        receipt = hashlib.sha256(f"{self.poll_id}:{user_id}:{option_id}:{server_ts}".encode()).hexdigest()
        self.db_votes[pk] = (option_id, server_ts, receipt)
        return 202, receipt[:12]

    def finalize(self) -> dict:
        self.status = "FINALIZED"
        counts = Counter(opt for opt, _, _ in self.db_votes.values())
        audit_blob = "|".join(f"{u}:{v[0]}" for (_, u), v in sorted(self.db_votes.items()))
        checksum = hashlib.sha256(audit_blob.encode()).hexdigest()
        self.final_tally = {"counts": dict(counts), "checksum": checksum}
        return self.final_tally


if __name__ == "__main__":
    poll = LivePollEngine("poll-tv-1", ["A", "B"], closes_at=100)
    assert poll.cast_vote("u1", "A", server_ts=50)[0] == 202
    assert poll.cast_vote("u1", "B", server_ts=51) == (409, "DUPLICATE_FAST_GUARD")
    # Simulate Redis flush: DB UNIQUE constraint still blocks u1!
    poll.redis_guard.clear()
    assert poll.cast_vote("u1", "B", server_ts=52) == (409, "DUPLICATE_DB_CONSTRAINT")
    assert poll.cast_vote("u2", "B", server_ts=99)[0] == 202
    assert poll.cast_vote("u3", "A", server_ts=101) == (403, "POLL_CLOSED")
    final = poll.finalize()
    assert final["counts"] == {"A": 1, "B": 1}
    print(f"Lab A: final={final['counts']}, checksum={final['checksum'][:12]} -> PASS")
```

### Lab B — Sharded Counters & 1-Second SSE Snapshot Aggregator Stress Test

Simulate 20,000 burst votes across `K = 16` counter shards per option and verify exact totals, shard balance, and snapshot broadcast compression.

```python
import random
from collections import defaultdict


class ShardedCounterCluster:
    def __init__(self, num_shards: int = 16):
        self.num_shards = num_shards
        self.shards = defaultdict(int)   # (poll_id, option_id, shard_idx) -> count
        self.rng = random.Random(7)

    def incr_batch(self, poll_id: str, option_deltas: dict[str, int]) -> None:
        for opt, delta in option_deltas.items():
            shard = self.rng.randrange(self.num_shards)
            self.shards[(poll_id, opt, shard)] += delta

    def snapshot(self, poll_id: str, options: list[str]) -> dict[str, int]:
        return {
            opt: sum(self.shards[(poll_id, opt, s)] for s in range(self.num_shards))
            for opt in options
        }


if __name__ == "__main__":
    cluster = ShardedCounterCluster(num_shards=16)
    rng = random.Random(99)
    raw_votes = [rng.choices(["optA", "optB", "optC"], weights=[60, 30, 10])[0] for _ in range(20_000)]

    # Workers consume Kafka in batches of 200 votes (100 batches instead of 20,000 single writes)
    batches_processed = 0
    for i in range(0, len(raw_votes), 200):
        batch = raw_votes[i:i + 200]
        deltas = {}
        for opt in batch:
            deltas[opt] = deltas.get(opt, 0) + 1
        cluster.incr_batch("tv-finale", deltas)
        batches_processed += 1

    snap = cluster.snapshot("tv-finale", ["optA", "optB", "optC"])
    assert sum(snap.values()) == 20_000
    assert snap["optA"] == raw_votes.count("optA")
    optA_shards = [cluster.shards[("tv-finale", "optA", s)] for s in range(16)]
    assert max(optA_shards) < snap["optA"] * 0.25, f"Hot shard detected: {optA_shards}"
    print(f"Lab B: 20k votes in {batches_processed} batches, snap={snap}, max_shard={max(optA_shards)} -> PASS")
```

### 3 Quick Interview Variations
1. **Allowing users to change their vote before poll close:** Change `INSERT ... ON CONFLICT DO NOTHING` to `ON CONFLICT (poll_id, user_id) DO UPDATE`, capture the `old_option_id`, and emit `-1` to the old option shard and `+1` to the new option shard.
2. **Anonymous / unauthenticated polls (no login):** Replace `user_id` with a signed device cookie + IP rate limit + CAPTCHA challenge on suspicious bursts, accepting "best-effort" rather than cryptographic uniqueness.
3. **Ranked-choice voting (pick 1st, 2nd, 3rd):** Store the ordered array `choices SMALLINT[]` in `votes` and compute instant-runoff rounds asynchronously on the poll's closed snapshot.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: If a vote gets `202 Accepted` at the edge, what if the Kafka consumer hasn't persisted it yet when the user refreshes?**  
   **A:** Return the user's own vote in local app state (or store `poll:{id}:u:{uid} -> option_id` in Redis with a short TTL) so the UI immediately highlights their pick ("read-your-own-writes") while the global tally catches up in the next 1–2s snapshot.

2. **Q: Why partition the Kafka `votes` topic by `(poll_id, user_id)` instead of `poll_id`?**  
   **A:** Partitioning by `poll_id` alone would send all 500k votes/sec of a hot TV poll into **one single Kafka partition**, creating a giant bottleneck. Partitioning by `(poll_id, user_id)` spreads one hot poll across all 64+ partitions while still keeping retries from the same user ordered on the same partition.

3. **Q: How do you stop bot farms from stuffing a live TV poll?**  
   **A:** Require verified accounts (phone/OAuth), enforce per-IP and per-ASN token-bucket rate limits at the CDN/API Gateway, and score anomalous spikes asynchronously in a fraud pipeline before finalizing the official tally.

4. **Q: Why use SSE instead of polling `GET /results` every 2 seconds from 2 million browsers?**  
   **A:** Polling actually works too if fronted by a **CDN with a 2-second `s-maxage=2` cache**! Compare both aloud: CDN-cached 2s HTTP polling is the cheapest way to handle 10M+ passive viewers, while SSE avoids repeated HTTP headers and pushes updates smoothly when counts actually change.

5. **Q: What happens if a vote arrives 50 ms before `closes_at`, sits in Kafka for 500 ms, and reaches the worker after `closes_at`?**  
   **A:** Stamp every vote with the **Vote Gateway's trusted server timestamp** when it is accepted. The consumer checks `event.voted_at <= poll.closes_at` rather than worker wall-clock time, and the finalizer waits for Kafka consumer lag to hit zero before locking `poll_final_tallies`.

---

## 30-second chapter cheat sheet

- **Bottleneck:** Single DB row lock collapses at ~2k/sec, whereas live TV polls spike to **500k votes/sec**.
- **Write pipeline:** Vote Edge (`SET NX` fast guard) → Kafka partitioned by `(poll_id, user_id)` → Batch workers → SQL `UNIQUE(poll_id, user_id)` + Redis `K`-sharded counters.
- **Live broadcast:** Aggregate the `K` shards every **1–2 seconds** and fan out one tiny JSON frame over SSE (or CDN-cached 2s polling).
- **Fairness & audit:** Server-side `closes_at` cutoff, drain Kafka lag, run exact SQL `GROUP BY` reconciliation, freeze immutable `poll_final_tallies` with a SHA-256 checksum.

**Next chapter — Practice 27 — Design an Image Upload, Resize & CDN Thumbnail Service.**

---

## Technical References

1. [Apache Kafka Documentation — Partitioning & High-Throughput Ingestion](https://kafka.apache.org/documentation/#intro_concepts_and_terms)
2. [MDN Web Docs — Using Server-Sent Events (SSE)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
3. [Redis Documentation — `SET` with `NX` and `EX` Atomic Locks](https://redis.io/docs/latest/commands/set/)
4. [Google Cloud Architecture — Distributed Counters Pattern](https://firebase.google.com/docs/firestore/solutions/counters)
