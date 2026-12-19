# Chapter 41 — Practice 33 — Design a Commenting & Nested Discussion Thread System (Reddit)

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 41 of 60 · Practice 33 of 50 (Level 2 — Intermediate) · Previously: Podcast & Music Streaming Service (Spotify) · Now: Commenting & Nested Discussion Thread System · Next: Digital Wallet & Peer-to-Peer Transfer Service  
> **One-sentence big idea:** Store nested comments with a **Materialized Path** (`001.004.012`), cap initial tree depth with **"Load More Replies"** stubs, rank with **Wilson Score**, and batch votes in Redis so mega-threads with 50,000 replies still load in under 150 ms.

---

## Step 1 (R): Clarifying Requirements

Spend the first three minutes narrowing the scope so you do not accidentally design all of Reddit.

**Functional requirements:**
- **Post comments & nested replies:** Users can comment on a post or reply to any existing comment at arbitrary depth.
- **Read a nested thread:** Users open a post and see a tree of comments sorted by `Best` (quality), `Top` (net score), or `New`.
- **Lazy "Load More Replies":** Deep or wide threads return a collapsed stub (`+ 42 more replies`) that loads on demand.
- **Upvote / downvote:** Users can cast, switch, or remove a single vote per comment.
- **Soft-delete:** Deleting a comment hides its author and body (`[deleted]`) while keeping all child replies intact.

**Non-functional requirements:**
- **Fast thread loads:** `< 150 ms` p99 latency for opening a post's top comment tree.
- **Read-heavy:** Roughly 50:1 read-to-write ratio, with extreme hot posts during breaking news.
- **Eventual consistency on votes:** Seeing an updated vote count 2–5 seconds later is fine, while a user's *own* new comment should appear immediately.
- **High availability:** Comments must remain readable even if vote aggregation lags.

**Out of scope:** Full-text search across comments, real-time typing indicators, rich media transcoding, and karma fraud detection.

---

## Step 2 (E): Back-of-the-Envelope Math

Keep the math simple and round so you can speak it aloud cleanly:

- **Users:** 100 million DAU.
- **Comment writes:** 50 million comments/day ≈ **600 writes/sec** (peak 3× ≈ **1,800 writes/sec**).
- **Vote writes:** 500 million votes/day ≈ **5,800 writes/sec** (peak 3× ≈ **18,000 writes/sec**).
- **Thread reads:** 2.5 billion thread loads/day ≈ **29,000 reads/sec** (peak 3× ≈ **90,000 reads/sec**).
- **Storage:** Average comment row ≈ 1 KB (text + path + metadata). 50M/day × 1 KB = **50 GB/day** (~18 TB/year).
- **Hot thread cache:** Top 200K active posts × ~250 KB serialized top-tree JSON ≈ **50 GB RAM**, easily hosted on a small Redis cluster.

**Math takeaway:** 90K reads/sec on deeply nested trees will crush recursive SQL joins, and 18K votes/sec on viral comments will cause row-lock contention unless we **cache top trees** and **batch vote updates**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST APIs

| Method & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/posts/{post_id}/comments` | `{ parent_id?, body }` | `201 { comment_id, path, depth }` | Create top-level comment or nested reply |
| `GET /v1/posts/{post_id}/comments` | `?sort=best&depth=3&limit=20` | `200 { nodes[], more_stubs[] }` | Fetch depth-capped nested tree + lazy stubs |
| `GET /v1/comments/{comment_id}/children` | `?sort=best&cursor=...&limit=20` | `200 { nodes[], next_cursor }` | Expand a "Load More Replies" stub |
| `PUT /v1/comments/{comment_id}/vote` | `{ value: 1 \| -1 \| 0 }` | `202 { accepted: true }` | Cast, flip, or clear a user's vote |
| `DELETE /v1/comments/{comment_id}` | Auth header | `200 { status: "DELETED" }` | Soft-delete comment into `[deleted]` tombstone |

### High-Level Architecture

```mermaid
flowchart LR
    C["Client App"] --> GW["API Gateway / LB"]
    GW --> CS["Comment Write Service"]
    GW --> RS["Thread Read Service"]
    GW --> VS["Vote Service"]
    CS --> DB[("Comments DB (Sharded by post_id)")]
    CS --> K["Kafka (comment.events)"]
    VS --> RV[("Redis Vote Buffer")]
    VS --> K2["Kafka (vote.events)"]
    K2 --> VW["Vote Batch Worker"]
    VW --> DB
    RS --> RC[("Redis Thread Cache")]
    RS --> DB
    K --> CI["Cache Invalidator"]
    CI --> RC
```

**Write flow:** `Comment Write Service` reads the parent's `materialized_path`, appends a zero-padded sequence segment, inserts the row into the post's shard, and emits an event to invalidate the cached tree. **Vote flow:** `Vote Service` writes the user's vote to Redis/Kafka and increments a Redis counter; `Vote Batch Worker` flushes deltas to Postgres every 2–5 seconds and recalculates `wilson_score`. **Read flow:** `Thread Read Service` serves hot posts straight from `Redis Thread Cache`; on cache miss it runs one indexed query on `(post_id, materialized_path)`, trims deep branches into `LoadMoreStub` nodes, and caches the result.

### UML Design

#### Commenting Domain & Service Class Diagram

```mermaid
classDiagram
    class CommentWriteService {
        -CommentRepository repo
        -EventBus kafka
        +createComment(postId, parentId, authorId, body) CommentNode
        +softDeleteComment(postId, commentId, actorId) void
    }
    class ThreadReadService {
        -ThreadCache cache
        -CommentRepository repo
        -RankingEngine ranker
        +getThread(postId, sort, maxDepth, limit) ThreadPage
        +loadMoreReplies(postId, parentId, cursor, limit) ThreadPage
    }
    class VoteAggregator {
        -RedisClient redis
        -CommentRepository repo
        +castVote(userId, commentId, value) void
        +flushBatchToDb(commentIds) void
    }
    class RankingEngine {
        +wilsonScore(upvotes, downvotes) float
        +hotScore(upvotes, downvotes, createdTs) float
    }
    class CommentNode {
        +long commentId
        +long parentId
        +string materializedPath
        +int depth
        +string body
        +bool isDeleted
        +int upvotes
        +int downvotes
        +List children
        +int hiddenReplyCount
    }
    CommentWriteService --> CommentNode : creates / tombstones
    ThreadReadService --> RankingEngine : sorts siblings
    ThreadReadService --> CommentNode : assembles tree
    VoteAggregator --> RankingEngine : updates score
```

#### Critical Path Sequence Diagram (Thread Read + Lazy "Load More Replies")

```mermaid
sequenceDiagram
    participant C as Client
    participant RS as ThreadReadService
    participant RC as Redis Thread Cache
    participant DB as Comments DB Shard

    C->>RS: GET /v1/posts/p99/comments?sort=best&depth=3&limit=20
    RS->>RC: GET thread:best:p99
    alt Cache Hit (95%+ for hot posts)
        RC-->>RS: Serialized top-3-depth JSON tree
        RS-->>C: 200 OK { nodes, more_stubs }
    else Cache Miss
        RS->>DB: SELECT * FROM comments WHERE post_id=p99 AND depth<=3 ORDER BY wilson_score DESC
        DB-->>RS: Flat rows for depths 0..3
        RS->>RS: Build in-memory tree + attach LoadMoreStub where child_count > shown
        RS--)RC: SETEX thread:best:p99 30s <json>
        RS-->>C: 200 OK { nodes, more_stubs }
    end
    C->>RS: GET /v1/comments/c412/children?sort=best&limit=20
    RS->>DB: SELECT * FROM comments WHERE post_id=p99 AND materialized_path LIKE '001.004.%' AND depth<=6
    DB-->>RS: Subtree rows
    RS-->>C: 200 OK { subtree_nodes, next_cursor }
```

### Detailed Database & Storage Schema Design

All comments for a single post live on the **same database shard** (`shard_key = hash(post_id)`). That guarantees every subtree read, reply insert, and child count update stays local to one shard with zero cross-shard joins.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    POSTS ||--o{ COMMENTS : "contains"
    COMMENTS ||--o{ COMMENTS : "replies to (parent_id)"
    COMMENTS ||--o{ COMMENT_VOTES : "receives"

    POSTS {
        bigint post_id PK
        bigint author_id
        int comment_count
        timestamp created_at
    }
    COMMENTS {
        bigint comment_id PK
        bigint post_id FK
        bigint parent_id FK
        bigint author_id
        varchar materialized_path
        smallint depth
        text body
        boolean is_deleted
        int child_count
        int upvotes
        int downvotes
        double wilson_score
        timestamp created_at
    }
    COMMENT_VOTES {
        bigint comment_id PK
        bigint user_id PK
        smallint vote_value
        timestamp updated_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `post_id`)

```sql
CREATE TABLE comments (
    comment_id        BIGINT           PRIMARY KEY, -- 64-bit Snowflake ID
    post_id           BIGINT           NOT NULL,
    parent_id         BIGINT           NULL REFERENCES comments(comment_id),
    author_id         BIGINT           NULL,        -- NULLed out on soft-delete
    materialized_path VARCHAR(512)     NOT NULL,    -- e.g. '000001.000004.000012'
    depth             SMALLINT         NOT NULL DEFAULT 0 CHECK (depth >= 0 AND depth <= 50),
    body              TEXT             NOT NULL,
    is_deleted        BOOLEAN          NOT NULL DEFAULT FALSE,
    child_count       INTEGER          NOT NULL DEFAULT 0,
    upvotes           INTEGER          NOT NULL DEFAULT 1,
    downvotes         INTEGER          NOT NULL DEFAULT 0,
    wilson_score      DOUBLE PRECISION NOT NULL DEFAULT 0.0,
    created_at        TIMESTAMPTZ      NOT NULL DEFAULT NOW()
);

-- 1) Fast subtree fetch via prefix range scan (LIKE '000001.000004.%')
CREATE INDEX idx_comments_post_path
    ON comments (post_id, materialized_path varchar_pattern_ops);

-- 2) Fast top-level & "Load More Replies" sibling ranking
CREATE INDEX idx_comments_post_parent_rank
    ON comments (post_id, parent_id, wilson_score DESC, comment_id DESC);

-- 3) Fast initial depth-capped thread hydration
CREATE INDEX idx_comments_post_depth_rank
    ON comments (post_id, depth, wilson_score DESC);

CREATE TABLE comment_votes (
    comment_id  BIGINT      NOT NULL REFERENCES comments(comment_id),
    user_id     BIGINT      NOT NULL,
    vote_value  SMALLINT    NOT NULL CHECK (vote_value IN (-1, 1)),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (comment_id, user_id)
);
```

#### Redis Key Schema (Hot Trees & Vote Write Buffering)

| Purpose | Redis Key Pattern | Data Type | TTL | Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| **Hot Thread Tree** | `thread:{sort}:{post_id}` | `STRING` (gzip JSON) | `30s` | Serves 95%+ of breaking-news thread reads in ~2 ms without touching Postgres |
| **Vote Delta Buffer** | `vote_delta:{post_id}` | `HASH` (`{cid}:up`, `{cid}:down`) | `5m` | Absorbs 18K votes/sec in RAM; worker flushes summed deltas every 2–5s |
| **User Vote Dedupe** | `user_vote:{user_id}:{cid}` | `STRING` (`1` or `-1`) | `24h` | Instant check when flipping upvote→downvote (`up -1, down +1`) |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Storing & Fetching Nested Trees: Adjacency List vs. Materialized Path vs. Closure Table

| Pattern | How It Works | Fetch Full Subtree | Insert Reply | Storage Overhead | Best Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Adjacency List** | Store only `parent_id` | Slow recursive CTE (`O(depth)` hops) | `O(1)` single row | Lowest | Shallow threads (1–2 levels, e.g., YouTube) |
| **Materialized Path** | Store `001.004.012` path string | **1 indexed prefix scan** (`LIKE '001.004.%'`) | `O(1)` concat parent path | Low (~100 B/row) | **Reddit-style deep threads** (best balance) |
| **Closure Table** | Extra table storing every `(ancestor, descendant)` pair | 1 indexed JOIN on `ancestor_id` | `O(depth)` extra rows per reply | High (`O(N × depth)`) | Org charts that frequently move subtrees |

**Why Materialized Path wins here:** Comments are **never reparented** once posted. Appending a fixed-width base-36 or zero-padded segment (`000001.000004`) takes one simple write, gives you `depth` for free, and lets you fetch any entire subtree in a **single B-Tree range scan**.

### 2. "Load More Replies" Lazy Pagination

A mega-thread can hold 50,000 comments. Returning all 50,000 in one HTTP payload would blow up mobile memory and bandwidth. Instead, cap the initial tree response using two rules:
- **Depth cap (`max_depth = 3`):** Render roots (`depth 0`) down to grandchildren (`depth 3`).
- **Breadth cap (`max_children = 5`):** Show the top 5 ranked replies per parent.

Whenever a comment has `child_count > shown_children`, attach a lightweight `LoadMoreStub { parent_id, hidden_count, next_cursor }`. When the user taps **"+ 18 more replies"**, the client calls `GET /v1/comments/{parent_id}/children` to fetch just that branch.

### 3. Reddit Hot vs. Wilson Score Ranking

Sorting purely by `upvotes - downvotes` lets early comments dominate forever. Sorting by `upvotes / total_votes` puts a brand-new comment with **1 upvote / 0 downvotes (100%)** above a great comment with **98 upvotes / 2 downvotes (98%)**.

Reddit solves this with the **Wilson Score Lower Bound** (for `Best` sort)—the lower bound of a 95% confidence interval for the true upvote ratio:

$$
\text{Wilson}(u, d) = \frac{\hat{p} + \frac{z^2}{2n} - z\sqrt{\frac{\hat{p}(1-\hat{p}) + z^2/(4n)}{n}}}{1 + \frac{z^2}{n}}
$$

where $n = u + d$, $\hat{p} = u / n$, and $z = 1.96$. With $1$ upvote and $0$ down, Wilson gives only `0.207` (high uncertainty). With $98$ up and $2$ down, it gives `0.930` (high confidence). For time-decaying `Hot` feeds, Reddit uses a logarithmic vote score plus a linear time bonus (`log10(max(|score|, 1)) + sign * seconds / 45000`).

### 4. Soft-Delete Tombstones (`[deleted]`)

If a user deletes a comment that has 40 nested replies underneath it, running `DELETE FROM comments` would either break foreign keys or wipe out 40 innocent people's replies! Instead, run an `UPDATE`: set `is_deleted = TRUE`, `author_id = NULL`, and `body = '[deleted]'`. Because `comment_id`, `parent_id`, and `materialized_path` stay untouched, every child reply stays anchored in the tree.

### 5. Vote Batching to Eliminate Hot-Row Locks

When 5,000 users upvote the top comment in 1 second, executing 5,000 direct `UPDATE comments SET upvotes = upvotes + 1` statements serializes on one Postgres row lock and stalls the shard. Instead, write vote deltas to Redis (`HINCRBY vote_delta:{post_id} {cid}:up 1`) and log the durable `(comment_id, user_id, vote)` event to Kafka. A background worker flushes summed deltas every 2–5 seconds (`SET upvotes = upvotes + 482, wilson_score = ...`) in **one single SQL update** per hot comment.

---

## Easy way to remember this

Think of a **library book's Dewey Decimal code** (`001.004.012`). Every reply inherits its parent's shelf address and adds one number, so grabbing a whole conversation branch is just pulling one shelf section—and if someone tears out page 4 (`[deleted]`), pages `4.1` and `4.2` still sit safely right behind it.

---

## Hands-On Labs

Both labs use only the Python 3 standard library. Run them to see Materialized Path trees, lazy stubs, soft-deletes, Wilson ranking, and vote batching in action.

### Lab A: Materialized Path Tree, Depth-Capped "Load More" Stubs & Soft-Delete Tombstones

```python
from collections import defaultdict


class CommentTreeStore:
    def __init__(self):
        self.comments = {}        # cid -> dict
        self.child_seq = defaultdict(int)
        self._next_id = 1

    def add_comment(self, post_id, author, body, parent_id=None):
        cid = self._next_id
        self._next_id += 1
        self.child_seq[parent_id] += 1
        seg = f"{self.child_seq[parent_id]:03d}"

        if parent_id is None:
            path, depth = seg, 0
        else:
            parent = self.comments[parent_id]
            path = f"{parent['path']}.{seg}"
            depth = parent["depth"] + 1
            parent["child_count"] += 1

        node = {
            "id": cid, "post_id": post_id, "parent_id": parent_id,
            "author": author, "body": body, "path": path,
            "depth": depth, "child_count": 0, "is_deleted": False,
        }
        self.comments[cid] = node
        return node

    def soft_delete(self, cid):
        node = self.comments[cid]
        node["is_deleted"] = True
        node["author"] = "[deleted]"
        node["body"] = "[deleted]"

    def fetch_subtree(self, post_id, prefix_path="", max_depth=2):
        # Single materialized-path prefix scan with depth cap
        rows = [
            c for c in self.comments.values()
            if c["post_id"] == post_id
            and (not prefix_path or c["path"].startswith(prefix_path + "."))
            and c["depth"] <= max_depth
        ]
        rows.sort(key=lambda c: c["path"])
        stubs = [
            {"parent_id": c["id"], "hidden_replies": c["child_count"]}
            for c in rows if c["depth"] == max_depth and c["child_count"] > 0
        ]
        return rows, stubs


store = CommentTreeStore()
c1 = store.add_comment("p1", "alice", "Great post!")
c2 = store.add_comment("p1", "bob", "Agreed!", parent_id=c1["id"])
c3 = store.add_comment("p1", "carol", "Me too!", parent_id=c2["id"])
c4 = store.add_comment("p1", "dave", "Deep reply", parent_id=c3["id"])

assert c3["path"] == "001.001.001" and c4["depth"] == 3
store.soft_delete(c2["id"])  # Tombstone Bob without breaking Carol/Dave

visible, stubs = store.fetch_subtree("p1", max_depth=2)
assert [c["body"] for c in visible] == ["Great post!", "[deleted]", "Me too!"]
assert stubs == [{"parent_id": c3["id"], "hidden_replies": 1}]
print("Lab A PASS: Path =", c4["path"], "| Tombstone preserved child | Stubs =", stubs)
```

### Lab B: Wilson Score Ranking & Batched Vote Buffer Flusher

```python
import math
from collections import defaultdict


def wilson_score(up, down, z=1.96):
    n = up + down
    if n == 0:
        return 0.0
    p = up / n
    denom = 1 + (z * z) / n
    center = p + (z * z) / (2 * n)
    margin = z * math.sqrt((p * (1 - p) + (z * z) / (4 * n)) / n)
    return (center - margin) / denom


class BatchedVoteEngine:
    def __init__(self):
        self.db_counts = defaultdict(lambda: [0, 0])  # cid -> [up, down]
        self.user_votes = {}                          # (user, cid) -> 1 | -1
        self.redis_deltas = defaultdict(lambda: [0, 0])
        self.db_writes = 0

    def vote(self, user, cid, new_val):
        old_val = self.user_votes.get((user, cid), 0)
        if old_val == new_val:
            return
        if old_val == 1:
            self.redis_deltas[cid][0] -= 1
        elif old_val == -1:
            self.redis_deltas[cid][1] -= 1
        if new_val == 1:
            self.redis_deltas[cid][0] += 1
        elif new_val == -1:
            self.redis_deltas[cid][1] += 1
        self.user_votes[(user, cid)] = new_val

    def flush(self):
        for cid, (du, dd) in list(self.redis_deltas.items()):
            if du or dd:
                self.db_counts[cid][0] += du
                self.db_counts[cid][1] += dd
                self.db_writes += 1
        self.redis_deltas.clear()

    def rank_comments(self, cids):
        return sorted(
            cids,
            key=lambda c: wilson_score(*self.db_counts[c]),
            reverse=True,
        )


eng = BatchedVoteEngine()
eng.vote("u0", "c_lucky", 1)  # 1 up / 0 down (100% raw ratio)
for i in range(100):
    eng.vote(f"u{i}", "c_solid", 1 if i < 95 else -1)  # 95 up / 5 down
eng.vote("u0", "c_solid", -1)  # u0 flips upvote -> downvote (94 up / 6 down)
eng.flush()

assert eng.db_writes == 2  # 102 votes compressed into 2 DB writes!
assert eng.db_counts["c_solid"] == [94, 6]
ranked = eng.rank_comments(["c_lucky", "c_solid"])
assert ranked == ["c_solid", "c_lucky"]
print(
    f"Lab B PASS: 102 votes -> {eng.db_writes} DB writes | "
    f"Wilson solid={wilson_score(94, 6):.3f} > lucky={wilson_score(1, 0):.3f}"
)
```

### 3 quick variations to try

1. **Base-36 compact paths:** Encode each path segment in 3-char base-36 (`001`..`zzz`, up to 46,655 siblings per parent) to keep `materialized_path` short.
2. **Thread depth guard:** Reject replies deeper than `depth = 50` (or clamp display indentation on mobile while preserving `parent_id`).
3. **Hot sort toggle:** Add Reddit's time-decay `hot_score(up, down, created_ts)` to Lab B and compare how a 10-minute-old comment outranks a 2-day-old comment.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a comment path gets too long for a `VARCHAR(512)` column?**  
   With 4-character base-36 segments (`0001.0002...`), 512 bytes supports over 100 levels of nesting. You can also enforce a practical product depth limit (e.g., 50 levels) or switch to PostgreSQL's native `ltree` / `BYTEA` encoding.

2. **How do you prevent a viral post (e.g., an AMA with 100K replies) from overloading a single DB shard?**  
   Keep read traffic off the shard with a 30-second Redis cache of the top depth-3 tree plus request coalescing (singleflight) on cache misses. Route cold/deep "Load More" queries to read replicas of that shard.

3. **If votes are batched every 3 seconds, won't the user be confused if they refresh and don't see their upvote?**  
   Store the user's own recent votes in `user_vote:{user_id}:{cid}` in Redis (or optimistic UI state on the client). On read, merge the user's vote state so their orange arrow always reflects their action immediately (read-your-own-writes).

4. **How do you show a user's brand-new reply immediately if the thread tree is cached in Redis for 30 seconds?**  
   Two simple ways: either return the created comment from `POST` and insert it directly into the client's local tree, or attach a short-lived user-scoped pending list in Redis that merges into the cached tree for that author.

5. **Why not store the entire comment tree as one JSON document in MongoDB?**  
   MongoDB documents cap at 16 MB, and concurrent replies to a popular post create massive write contention on a single document. Relational rows sharded by `post_id` with `materialized_path` allow high-concurrency independent inserts and clean partial subtree reads.

---

## 30-second chapter cheat sheet

- **Tree storage:** Use **Materialized Path** (`001.004.012`) sharded by `post_id`—one B-Tree prefix scan fetches any subtree, with `O(1)` inserts.
- **Mega-threads:** Cap initial response at `depth ≤ 3` and top-K siblings; emit lightweight **"Load More Replies"** stubs for lazy expansion.
- **Ranking:** Use **Wilson Score Lower Bound** (`Best`) so `95/100` beats `1/1`, and pre-compute it on vote flush.
- **Deletions:** Always use **soft-delete tombstones** (`[deleted]`) so child replies never orphan.
- **Vote spikes:** Buffer votes in **Redis Hashes** and batch-flush deltas to Postgres every 2–5 seconds to eliminate hot-row locks.

**Next chapter — Practice 34 — Design a Digital Wallet & Peer-to-Peer Transfer Service (Venmo / PayPal).**

---

## Technical References

- [Evan Miller: How Not To Sort By Average Rating (Wilson Score Interval)](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html)
- [PostgreSQL Documentation: `ltree` Hierarchical Tree-Like Data Type](https://www.postgresql.org/docs/current/ltree.html)
- [Amir Salihefendic: How Reddit Ranking Algorithms Work](https://medium.com/hacking-and-gonzo/how-reddit-ranking-algorithms-work-ef111e33d0d9)
- [Redis Documentation: Hashes & Atomic Counters (`HINCRBY`)](https://redis.io/docs/latest/commands/hincrby/)
- [Bill Karwin: Models for Hierarchical Data in SQL (Adjacency List, Path Enumeration, Closure Table)](https://www.slideshare.net/billkarwin/models-for-hierarchical-data)
