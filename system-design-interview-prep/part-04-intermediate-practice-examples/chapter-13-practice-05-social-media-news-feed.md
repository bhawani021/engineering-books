# Chapter 13 — Practice 5 — Design a Social Media News Feed (X / Instagram)

*System Design Interview Preparation: From Zero to Offer · Part 4 — Intermediate Practice Examples (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 13 of 60 · Practice 5 of 50 (Level 2 — Intermediate) · Previously: Distributed Unique ID Generator · Now: Social Media News Feed · Next: Chat & Messaging System  
> **One-sentence big idea:** Pre-build feeds in Redis when normal users post, pull on demand for celebrities, and paginate with cursors so every home timeline loads in milliseconds.

---

## Step 1 (R): Clarifying Requirements

In an interview, never jump straight into drawing boxes. Spend the first three minutes asking simple questions to narrow the problem down.

**Functional requirements:**
- **Publish a post:** A user can post short text, images, or video links.
- **Follow / unfollow users:** A user builds a social graph by following other accounts.
- **Read home feed:** A user sees a merged stream of recent posts from everyone they follow, newest or highest-ranked first.
- **Paginate smoothly:** A user can scroll down to load older posts without seeing duplicates or skipped items.

**Non-functional requirements:**
- **Ultra-fast reads:** Opening the home feed should take under 200 ms at p99.
- **Read-heavy workload:** People scroll far more than they post (roughly 100:1 read-to-write ratio).
- **Eventual consistency is fine:** If a friend's post takes 2 seconds to appear in your feed, nobody notices.
- **High availability:** The feed must stay up even if a cache node or worker fails.

**Out of scope for this 45-minute interview:** Direct messaging, ad auctions, full-text search, and live video streaming.

---

## Step 2 (E): Back-of-the-Envelope Math

Keep the numbers round so you can calculate them aloud without a calculator.

- **Users:** 200 million Daily Active Users (DAU).
- **Writes (posts):** Average user posts 0.5 times/day → 100 million posts/day ≈ **1,150 writes/sec** (peak 3× ≈ **3,500 writes/sec**).
- **Reads (feed loads):** Average user opens or refreshes their feed 10 times/day → 2 billion reads/day ≈ **23,000 reads/sec** (peak 3× ≈ **70,000 reads/sec**).
- **Average follows:** 200 accounts per user. Celebrities can have 50 million followers.
- **Post metadata size:** ~500 bytes (post ID, author ID, text, timestamp, media URL). 100M posts/day × 500 B = **50 GB/day** (~18 TB/year). Media files live in object storage + CDN, not the database.
- **Feed cache memory:** Store the latest 500 post IDs (8 bytes each) per active user in Redis. 200M users × 500 × 8 B = **800 GB of RAM**, easily sharded across ~16–20 Redis nodes.

The math tells us the key bottleneck immediately: reads are huge, and a naive database `JOIN` across 200 followed users at 70,000 QPS will melt any SQL server.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/posts` — Body: `{ "text": "...", "media_ids": ["m1"] }`. Returns `201 Created` with `post_id` and `created_at`.
- `POST /v1/users/{target_id}/follow` — Adds a directed edge `follower_id -> target_id`.
- `GET /v1/feed?cursor={last_post_id}&limit=20` — Returns 20 posts plus `next_cursor`.

### Detailed Database & Storage Schema Design

A news feed combines three distinct access patterns: **social graph traversals** (`follows`), **high-volume content lookups** (`posts` + `media_assets`), and **sub-millisecond timeline reads** (Redis `ZSET`s). Designing exact indexes and Redis keys for each pattern is what keeps p99 latency under 200 ms.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ POSTS : "authors"
    USERS ||--o{ FOLLOWS : "follows (as follower)"
    USERS ||--o{ FOLLOWS : "followed by (as followee)"
    POSTS ||--o{ MEDIA_ASSETS : "attaches"
    POSTS ||--o| POST_ENGAGEMENT : "tracks counters"

    USERS {
        bigint user_id PK
        varchar handle UK
        varchar display_name
        int follower_count
        boolean is_celebrity
        timestamp last_active_at
        timestamp created_at
    }
    FOLLOWS {
        bigint follower_id PK
        bigint followee_id PK
        timestamp created_at
    }
    POSTS {
        bigint post_id PK
        bigint author_id FK
        text body_text
        varchar visibility
        timestamp created_at
        timestamp deleted_at
    }
    MEDIA_ASSETS {
        bigint media_id PK
        bigint post_id FK
        varchar media_type
        varchar cdn_url
        smallint sort_order
    }
    POST_ENGAGEMENT {
        bigint post_id PK
        bigint like_count
        bigint reply_count
        bigint repost_count
        timestamp updated_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `user_id` / `post_id`)

```sql
CREATE TABLE users (
    user_id         BIGINT       PRIMARY KEY, -- Snowflake ID
    handle          VARCHAR(32)  NOT NULL UNIQUE,
    display_name    VARCHAR(80)  NOT NULL,
    follower_count  INTEGER      NOT NULL DEFAULT 0,
    is_celebrity    BOOLEAN      NOT NULL DEFAULT FALSE, -- Flipped true at >= 10,000 followers
    last_active_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE follows (
    follower_id  BIGINT      NOT NULL REFERENCES users(user_id),
    followee_id  BIGINT      NOT NULL REFERENCES users(user_id),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id),
    CONSTRAINT chk_no_self_follow CHECK (follower_id <> followee_id)
);

-- Critical reverse index: Fan-out Workers query "all followers of author X" quickly
CREATE INDEX idx_follows_followee_created
    ON follows (followee_id, created_at DESC);

CREATE TABLE posts (
    post_id     BIGINT      PRIMARY KEY, -- Time-sortable 64-bit Snowflake ID
    author_id   BIGINT      NOT NULL REFERENCES users(user_id),
    body_text   TEXT        NOT NULL CHECK (char_length(body_text) <= 2000),
    visibility  VARCHAR(16) NOT NULL DEFAULT 'PUBLIC', -- PUBLIC, FOLLOWERS_ONLY
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at  TIMESTAMPTZ NULL
);

-- Powers celebrity pull-on-read & user profile timelines with cursor pagination (post_id < cursor)
CREATE INDEX idx_posts_author_active_desc
    ON posts (author_id, post_id DESC)
    WHERE deleted_at IS NULL;

CREATE TABLE media_assets (
    media_id    BIGINT       PRIMARY KEY,
    post_id     BIGINT       NOT NULL REFERENCES posts(post_id),
    media_type  VARCHAR(16)  NOT NULL, -- IMAGE, VIDEO, GIF
    cdn_url     VARCHAR(512) NOT NULL,
    sort_order  SMALLINT     NOT NULL DEFAULT 0
);

CREATE INDEX idx_media_post_order
    ON media_assets (post_id, sort_order ASC);

CREATE TABLE post_engagement (
    post_id       BIGINT      PRIMARY KEY REFERENCES posts(post_id),
    like_count    BIGINT      NOT NULL DEFAULT 0,
    reply_count   BIGINT      NOT NULL DEFAULT 0,
    repost_count  BIGINT      NOT NULL DEFAULT 0,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### Redis Feed & Hydration Key Patterns (Sharded by `hash(user_id)` / `hash(post_id)`)

| Purpose | Redis Key Pattern | Data Structure | Cap / TTL | Why This Key Supports Top Queries |
| :--- | :--- | :--- | :--- | :--- |
| **Push Home Feed** | `feed:{user_id}` | `ZSET` (member=`post_id`, score=`post_id`) | Cap at 500 (`ZREMRANGEBYRANK`); TTL `30d` | `ZREVRANGEBYSCORE` gives `O(log N)` cursor pagination with zero duplicates |
| **Celebrity Outbox** | `celeb_posts:{author_id}` | `ZSET` (member=`post_id`, score=`post_id`) | Cap at 200; TTL `7d` | Written **once** per celebrity post; merged on read so 50M followers never cause a write storm |
| **User's Followed Celebrities** | `user:celebs:{user_id}` | `SET` of celebrity `author_id`s | TTL `1h` | Lets `FeedService` know which celebrity outboxes to pull without querying the Follows DB |
| **Post Hydration Cache** | `post:{post_id}` | `HASH` / JSON (`author_id`, `body_text`, `cdn_urls`, `deleted`) | TTL `24h` + `allkeys-lru` | Batched `MGET` hydrates 100 candidate IDs in ~2 ms; soft-deleted posts filtered cleanly |

### High-Level Architecture

```mermaid
flowchart LR
    C["Client App"] --> LB["Load Balancer / API Gateway"]
    LB --> PS["Post Service"]
    LB --> FS["Feed Service"]
    PS --> PDB[("Posts DB")]
    PS --> MQ["Message Queue (Kafka)"]
    MQ --> FW["Fan-out Workers"]
    FW --> GDB[("Follows Graph DB")]
    FW --> RC[("Redis Feed Cache")]
    FS --> RC
    FS --> RS["Ranking Service"]
    FS --> PC[("Post & User Cache")]
    C --> CDN["Media CDN (Images/Video)"]
```

**Write flow:** A user submits a post. `Post Service` writes it to `Posts DB`, uploads media via pre-signed URLs to Object Storage (served by `Media CDN`), and drops a `PostCreated` event into Kafka. `Fan-out Workers` read that event, look up followers, and push the `post_id` into each follower's Redis feed list.

**Read flow:** A user opens the app. `Feed Service` reads the top 50–100 `post_id`s from Redis, merges any recent celebrity posts, hydrates full text and author details from `Post & User Cache`, runs a lightweight `Ranking Service`, and returns the top 20 items.

### UML Design

#### News Feed Domain & Service Class Diagram

```mermaid
classDiagram
    class PostService {
        -PostRepository postRepo
        -SnowflakeIdClient idGen
        -EventPublisher kafka
        +publishPost(authorId, text, mediaIds) Post
        +softDeletePost(postId, authorId) void
    }

    class FanoutWorker {
        -FollowGraphRepository followRepo
        -UserProfileCache userCache
        -FeedCache feedCache
        -int celebrityThreshold
        +onPostCreated(event) void
        -pushToFollowers(authorId, postId) void
    }

    class FeedService {
        -FeedCache feedCache
        -PostHydrationCache postCache
        -PostRepository postRepo
        -RankingService ranker
        +getHomeFeed(userId, cursorPostId, limit) FeedPage
    }

    class RankingService {
        +scoreAndRank(userId, posts, limit) List
    }

    class FeedCache {
        +pushToUserFeed(userId, postId, maxLen) void
        +appendCelebrityOutbox(authorId, postId) void
        +fetchPushCandidates(userId, cursor, count) List
        +fetchCelebrityCandidates(celebIds, cursor, count) List
    }

    class Post {
        +long postId
        +long authorId
        +string bodyText
        +List mediaUrls
        +bool isDeleted
        +timestamp createdAt
    }

    class FeedPage {
        +List items
        +long nextCursor
        +bool hasMore
    }

    PostService --> Post : creates
    FanoutWorker --> FeedCache : writes timelines
    FeedService --> FeedCache : reads push + celeb IDs
    FeedService --> RankingService : ranks candidates
    FeedService --> FeedPage : returns
    FeedPage "1" --> "*" Post : contains
```

#### Critical Path Sequence Diagram (Hybrid Feed Read with Cursor Pagination & Cache-Miss Hydration)

```mermaid
sequenceDiagram
    participant C as Mobile / Web Client
    participant FS as FeedService
    participant RC as Redis Feed Cache
    participant PC as Post & User Cache
    participant DB as Posts DB (Read Replica)
    participant RS as RankingService

    C->>FS: GET /v1/feed?cursor=98100&limit=20
    par Fetch Push Feed & Celebrity List
        FS->>RC: ZREVRANGEBYSCORE feed:u42 (98100 -inf LIMIT 0 80
        RC-->>FS: pushPostIds (80 IDs)
    and
        FS->>RC: SMEMBERS user:celebs:u42
        RC-->>FS: [celeb_1, celeb_2]
    end

    opt User Follows Celebrities
        FS->>RC: Pipeline ZREVRANGEBYSCORE celeb_posts:{id} (98100 -inf LIMIT 0 20
        RC-->>FS: celebPostIds
    end

    FS->>FS: Merge & Deduplicate Candidate IDs (~100 IDs)
    FS->>PC: MGET post:{id1} ... post:{id100}
    PC-->>FS: 95 Cache Hits + 5 Cache Misses

    opt Hydrate Missed Posts from DB
        FS->>DB: SELECT * FROM posts WHERE post_id IN (5 missed IDs) AND deleted_at IS NULL
        DB-->>FS: 4 Active Posts (1 deleted skipped)
        FS--)PC: Async backfill MSET post:{id} (TTL 24h)
    end

    FS->>RS: scoreAndRank(u42, hydratedPosts, limit=20)
    RS-->>FS: Top 20 Ranked Posts
    FS-->>C: 200 OK { items: [...20 posts...], next_cursor: lowest_post_id }
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Fan-out on Write vs. Fan-out on Read vs. Hybrid Celebrity Model

This is the heart of the news feed interview.

- **Fan-out on Write (Push):** When Alice posts, workers immediately push `post_id` into every follower's Redis feed. Reading a feed is an `O(1)` cache lookup. The catch: if a celebrity with 50 million followers posts, pushing 50 million writes clogs the queue and creates a massive "hotkey" storm.
- **Fan-out on Read (Pull):** When Bob opens his feed, the server queries the latest posts of all 200 people Bob follows and merges them on the fly. Writes are instant, even for celebrities. The catch: every read fans out to hundreds of authors, hurting p99 latency.
- **Hybrid Celebrity Model (Best of Both):** Set a follower threshold, say **10,000 followers**. Normal users use **Push** (fan-out on write). Celebrities use **Pull** (fan-out on read): their posts stay in a small `celeb_posts:{author_id}` cache, and `Feed Service` merges the few celebrities you follow at read time.

| Strategy | Read Latency | Write Cost | Celebrity Hotkey Risk | Best Used For |
| :--- | :--- | :--- | :--- | :--- |
| **Fan-out on Write (Push)** | Very fast (~20 ms) | High for big accounts | Severe (50M writes) | Normal users (<10K followers) |
| **Fan-out on Read (Pull)** | Slower (~200–500 ms) | Very low (1 write) | None | Celebrities (≥10K followers) |
| **Hybrid Model** | Fast (~50 ms) | Controlled | Eliminated | Production X / Instagram feeds |

### 2. Hybrid Read Merge & Ranking Pipeline

```mermaid
flowchart TD
    Req["GET /v1/feed?cursor=..."] --> PushCache["Read Push Feed from Redis ZSET"]
    Req --> CelebList["Look up Celebrities User Follows"]
    CelebList --> PullCache["Fetch Recent Posts per Celebrity"]
    PushCache --> Merge["Merge & Deduplicate Candidate IDs"]
    PullCache --> Merge
    Merge --> Hydrate["Batch-Hydrate Posts & Authors from Cache"]
    Hydrate --> Rank["Score Candidates (Recency + Affinity + Engagement)"]
    Rank --> Page["Slice Top 20 + Build next_cursor"]
```

### 3. Redis Feed Cache & Cursor Pagination (Why `OFFSET` Fails)

Never paginate a live feed with SQL `OFFSET 20 LIMIT 20`. Imagine you read posts 1–20. While you read, 3 new posts arrive at the top. When you ask for `OFFSET 20`, posts 18, 19, and 20 shift down and appear **again as duplicates**. Even worse, `OFFSET 10000` forces the database to scan and discard 10,000 rows.

Instead, use **cursor-based pagination** with time-sortable Snowflake IDs. The client sends `?cursor=last_seen_post_id&limit=20`. Redis executes `ZREVRANGEBYSCORE feed:{user_id} (cursor -inf LIMIT 0 20`. New posts arriving at the top never shift your cursor, and lookups stay `O(log N)`.

### 4. Ranking Pipeline & Media CDN

Pure chronological feeds are easy to build, but modern platforms rank posts to keep users engaged. `Feed Service` grabs ~100 candidate IDs, hydrates metadata in one batched `MGET`, and passes them to `Ranking Service`. A simple first-pass score combines recency decay, author affinity (how often you like their posts), and engagement velocity (likes/replies per minute).

Keep heavy images and videos completely out of the feed API payload. The feed JSON only returns lightweight CDN URLs (e.g., `https://cdn.example.com/img/987.webp`), so clients fetch media directly from edge POPs close to the user.

---

## Easy way to remember this

Think of a **morning newspaper vs. a breaking-news board**. Regular neighborhood writers (normal users) get their articles pre-printed and dropped right onto your doorstep (Redis push cache) before you wake up. When the President speaks (a celebrity), we do not print 50 million extra flyers—instead, you glance up at the town square board (pull on read) and combine it with your doorstep paper.

---

## Hands-On Labs

Both labs use only the Python 3 standard library. Run them locally to prove every core idea works.

### Lab A: Hybrid Fan-Out (Push + Celebrity Pull) Simulator

```python
from collections import defaultdict
import time


class HybridNewsFeed:
    def __init__(self, celebrity_threshold=3):
        self.threshold = celebrity_threshold
        self.followers = defaultdict(set)      # author -> set of followers
        self.following = defaultdict(set)      # user -> set of authors
        self.push_feeds = defaultdict(list)    # user -> [(ts, post_id)]
        self.celeb_posts = defaultdict(list)   # celeb -> [(ts, post_id)]
        self.posts = {}                        # post_id -> dict
        self._seq = 0

    def follow(self, follower, author):
        self.followers[author].add(follower)
        self.following[follower].add(author)

    def is_celebrity(self, author):
        return len(self.followers[author]) >= self.threshold

    def publish(self, author, text):
        self._seq += 1
        post_id = self._seq
        ts = self._seq * 10  # deterministic monotonic timestamp
        self.posts[post_id] = {"id": post_id, "author": author, "text": text, "ts": ts}

        if self.is_celebrity(author):
            # Fan-out on READ: store once in celebrity's own timeline
            self.celeb_posts[author].append((ts, post_id))
            return "PULL"
        else:
            # Fan-out on WRITE: push to every follower's feed cache
            for f in self.followers[author]:
                self.push_feeds[f].append((ts, post_id))
            return "PUSH"

    def get_feed(self, user, limit=5):
        candidates = list(self.push_feeds[user])
        for author in self.following[user]:
            if self.is_celebrity(author):
                candidates.extend(self.celeb_posts[author][-limit:])
        # Sort newest first and deduplicate
        candidates.sort(key=lambda x: x[0], reverse=True)
        seen, result = set(), []
        for _, pid in candidates:
            if pid not in seen:
                seen.add(pid)
                result.append(self.posts[pid])
            if len(result) == limit:
                break
        return result


feed = HybridNewsFeed(celebrity_threshold=3)
for u in ["u1", "u2", "u3", "u4"]:
    feed.follow(u, "taylor_celeb")
feed.follow("u1", "bob_friend")

assert feed.publish("bob_friend", "Coffee time!") == "PUSH"
assert feed.publish("taylor_celeb", "New album out!") == "PULL"
assert len(feed.push_feeds["u1"]) == 1  # only Bob was pushed
assert len(feed.celeb_posts["taylor_celeb"]) == 1  # celebrity stored once

u1_feed = feed.get_feed("u1", limit=5)
assert [p["author"] for p in u1_feed] == ["taylor_celeb", "bob_friend"]
print("Lab A PASS: Hybrid push/pull merged feed =", [p["text"] for p in u1_feed])
```

### Lab B: Cursor Pagination vs. Broken `OFFSET` Pagination

```python
class FeedTimeline:
    def __init__(self):
        self.items = []  # newest first: [{"id": int, "text": str}]

    def add_post(self, post_id, text):
        self.items.insert(0, {"id": post_id, "text": text})

    def page_by_offset(self, offset, limit):
        return self.items[offset : offset + limit]

    def page_by_cursor(self, cursor_id, limit):
        if cursor_id is None:
            return self.items[:limit]
        return [item for item in self.items if item["id"] < cursor_id][:limit]


timeline = FeedTimeline()
for i in range(1, 7):
    timeline.add_post(i, f"Post #{i}")  # Timeline: [6, 5, 4, 3, 2, 1]

# User loads page 1 (limit=2) -> gets [6, 5]
p1_offset = timeline.page_by_offset(0, 2)
p1_cursor = timeline.page_by_cursor(None, 2)
assert [x["id"] for x in p1_offset] == [6, 5]
assert [x["id"] for x in p1_cursor] == [6, 5]

# While user reads page 1, a new post #7 arrives!
timeline.add_post(7, "Post #7 (breaking)")  # Timeline: [7, 6, 5, 4, 3, 2, 1]

# Page 2 with OFFSET shifts and duplicates Post #5!
p2_offset = timeline.page_by_offset(2, 2)
assert [x["id"] for x in p2_offset] == [5, 4]  # Duplicate #5!

# Page 2 with CURSOR stays exact: [4, 3]
last_cursor = p1_cursor[-1]["id"]
p2_cursor = timeline.page_by_cursor(last_cursor, 2)
assert [x["id"] for x in p2_cursor] == [4, 3]
print("Lab B PASS: Cursor avoided duplicate post #5 ->", [x["id"] for x in p2_cursor])
```

### 3 quick variations to try

1. **Feed cache trimming:** Cap `push_feeds[f]` at 500 items so inactive users never blow up Redis RAM.
2. **Inactive user skip:** Track `last_active_ts` per user and skip fan-out writes for users inactive for >30 days (fall back to pull if they return).
3. **Recency + likes ranking:** Add a `likes` counter to each post and sort by `likes * 2 + ts` instead of raw timestamp.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a normal user goes viral overnight and crosses 10,000 followers?**  
   Keep an `is_celebrity` flag cached on the user profile. Once their follower count crosses the threshold, flip the flag; new posts automatically switch to the pull path while old pushed IDs naturally age out.

2. **What happens when someone unfollows a user?**  
   Remove the edge in `Follows DB`. On read, filter out posts from unfollowed authors (or lazily delete them from the user's Redis `ZSET` asynchronously) so unfollows look instant without heavy write amplification.

3. **How do we handle a user who has been offline for 6 months and suddenly opens the app?**  
   Don't waste RAM caching feeds for dormant accounts. Evict their Redis key after 30 days of inactivity; when they log back in, generate their first page via fan-out on read and re-warm the cache.

4. **What if a user deletes a post that was already fanned out to 5,000 Redis lists?**  
   Don't try to hunt down 5,000 Redis keys synchronously. Mark the post as `deleted` in `Posts DB` and `Post Cache`; during hydration on read, silently skip any post marked deleted.

5. **How do you shard the Redis feed cache without hot partitions?**  
   Shard Redis by `user_id` using consistent hashing. Since every user reads only their own `feed:{user_id}` key, reads spread evenly across shards, and celebrity fan-out never hammers a single cache shard.

---

## 30-second chapter cheat sheet

- **Core bottleneck:** 100:1 read-to-write ratio + celebrity fan-out spikes.
- **Winning architecture:** **Hybrid Fan-out** (Push into Redis `ZSET` for normal users; Pull on read and merge for celebrities).
- **Pagination:** Always use **cursor pagination** with time-sortable IDs—never `OFFSET`.
- **Hydration & Ranking:** Store only lightweight `post_id`s in the feed cache; batch-hydrate post text and user profiles on read, rank top candidates, and serve media via CDN.
- **Memory hygiene:** Cap each user's Redis feed at ~500 IDs and skip fan-out for inactive users.

**Next chapter — Practice 6 — Design a Chat & Messaging System (WhatsApp / Slack).**

---

## Technical References

- [Twitter's Real-Time Delivery Architecture (InfoQ / Raffi Krikorian)](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/)
- [Meta Engineering: TAO — Facebook's Distributed Data Store for the Social Graph](https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson)
- [Redis Sorted Sets Documentation](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
- [Twitter Snowflake ID Specification](https://github.com/twitter-archive/snowflake/tree/snowflake-2010)
- [Use The Index, Luke: Why OFFSET Pagination Is Slow](https://use-the-index-luke.com/no-offset)
