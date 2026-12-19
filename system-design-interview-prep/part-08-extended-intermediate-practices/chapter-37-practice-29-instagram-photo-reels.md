# Chapter 37 — Practice 29 — Design an Instagram Photo & Reels Sharing Platform

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 37 of 60 · Practice 29 of 50 (Level 2 — Intermediate) · Previously: Distributed Cache Cluster · Now: Instagram Photo & Reels Platform · Next: Food Delivery Platform (DoorDash / Swiggy / Zomato)  
> **One-sentence big idea:** Upload raw photos and short videos straight to object storage for async multi-resolution CDN packaging, expire Stories via TTL, batch viral likes in Redis, and split Following feeds from an Explore discovery index.

---

## Step 1 (R): Clarifying Requirements

In a 45-minute interview, narrow Instagram down to its core media, story, engagement, and discovery loops so you stay focused.

**Functional requirements:**
- **Upload Photos & Reels:** Users upload photos (up to 20 MB) or short vertical videos (Reels, up to 90 seconds) with captions and hashtags.
- **Post 24-Hour Stories:** Users share temporary photo/video Stories that vanish automatically after 24 hours and show a viewer list.
- **Like & View Counters:** Users like posts and watch Reels; counts stay fast and accurate even on viral celebrity posts.
- **Following Feed & Explore Page:** Users scroll a home feed of people they follow, plus an Explore/Hashtag page to discover trending content.

**Non-functional requirements:**
- **Fast media load:** Feed metadata under 200 ms p99; photos and first Reel video frame start playing in under 400 ms globally.
- **Read-heavy workload:** Roughly 100:1 read-to-write ratio for posts, and 500:1 view-to-upload ratio for Reels.
- **High durability & availability:** Uploaded photos and Reels are never lost once confirmed. Eventual consistency (1–3 seconds) is fine for feeds and like counts.

**Out of scope:** Direct messaging (covered in Practice 6), live video streaming, shopping checkout, and ad auction bidding.

---

## Step 2 (E): Back-of-the-Envelope Math

Keep numbers round so you can calculate them aloud on a whiteboard.

- **Users:** 500 million Daily Active Users (DAU).
- **Media uploads:** 100M photos/day + 20M Reels/day + 150M Stories/day = 270M uploads/day ≈ **3,100 uploads/sec** (peak 3× ≈ **9,300 uploads/sec**).
- **Storage per day:**
  - Photos (3 resolutions stored: thumbnail, feed, HD ≈ 2 MB total): 100M × 2 MB = **200 TB/day**.
  - Reels (transcoded bitrates ≈ 15 MB total): 20M × 15 MB = **300 TB/day**.
  - Stories (avg 3 MB, deleted after 24h): 150M × 3 MB = **450 TB active rolling storage** (never piles up year over year).
  - Permanent media grows at **~500 TB/day (~180 PB/year)** in S3/Object Storage.
- **Feed & Explore reads:** Avg user loads 15 feed/Explore pages/day → 7.5B reads/day ≈ **87,000 reads/sec** (peak ≈ **260,000 reads/sec**).
- **Likes & Reel views:** 10B likes + 40B Reel views/day ≈ **580,000 counter increments/sec** (peak ≈ **1.7M/sec**).

The math spotlights three bottlenecks right away: media bytes must bypass app servers via CDN, Stories need automatic TTL cleanup, and 1.7M/sec counter writes will crush direct SQL `UPDATE` rows.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST APIs

| Endpoint | Method | Request / Params | Response & Notes |
| :--- | :--- | :--- | :--- |
| `/v1/media/upload-url` | `POST` | `{ "media_type": "PHOTO\|REEL\|STORY", "size_bytes": ... }` | Returns `media_id` + short-lived S3 pre-signed `PUT` URL |
| `/v1/posts` | `POST` | `{ "media_id": "...", "caption": "...", "hashtags": ["travel"] }` | `201 Created`; publishes `PostCreated` event |
| `/v1/stories` | `POST` | `{ "media_id": "...", "expires_in_sec": 86400 }` | `201 Created` with `expires_at` |
| `/v1/posts/{id}/like` | `POST` | Header: `Idempotency-Key` | `202 Accepted`; updates Redis counter & dedup set |
| `/v1/feed/home` | `GET` | `?cursor={post_id}&limit=20` | Hybrid Following feed items + `next_cursor` |
| `/v1/explore` | `GET` | `?tag={hashtag}&cursor={token}&limit=30` | Ranked discovery posts/Reels from Explore index |

### High-Level Architecture

```mermaid
flowchart LR
    C["Mobile Client"] --> CDN["Global CDN (Photos / HLS Reels)"]
    C --> GW["API Gateway & Rate Limiter"]
    GW --> UP["Upload & Post Service"]
    GW --> ST["Story Service"]
    GW --> EN["Engagement Service"]
    GW --> FD["Feed & Explore Service"]

    UP --> S3[("Object Storage (Raw + Renditions)")]
    S3 --> MQ["Kafka Event Bus"]
    MQ --> MP["Media Pipeline (Resize + Transcode)"]
    MP --> S3
    S3 --> CDN

    UP --> DB[("Sharded SQL (Posts / Users)")]
    ST --> DDB[("Stories NoSQL (24h TTL)")]
    EN --> RC[("Redis Counters & Dedup")]
    RC --> CF["Counter Flusher Workers"]
    CF --> DB

    MQ --> FW["Fan-out Workers"]
    FW --> FC[("Redis Feed Cache")]
    MQ --> IX["Explore Indexer"]
    IX --> ES[("Elasticsearch (Hashtags / Discovery)")]
    FD --> FC
    FD --> ES
```

Clients never stream multi-megabyte videos through API servers. They request a pre-signed URL, upload directly to Object Storage, and trigger async resize/transcode jobs that publish CDN-ready URLs.

### UML Design

#### Core Service & Domain Class Diagram

```mermaid
classDiagram
    class UploadService {
        -ObjectStoreSigner signer
        -MediaRepository mediaRepo
        +createUploadUrl(userId, type, size) UploadGrant
        +confirmPost(userId, mediaId, caption, tags) Post
    }

    class MediaPipelineWorker {
        -ImageResizer resizer
        -VideoTranscoder transcoder
        -CDNPublisher cdn
        +processRawMedia(mediaId) List
    }

    class StoryService {
        -StoryTTLStore storyStore
        -RedisClient viewCache
        +publishStory(userId, mediaId) Story
        +getActiveStories(authorIds) List
        +recordView(storyId, viewerId) void
    }

    class EngagementService {
        -RedisCounterCluster counters
        -KafkaProducer events
        +likePost(userId, postId) bool
        +recordReelView(userId, postId) void
    }

    class ExploreService {
        -SearchIndex esIndex
        -RankingModel ranker
        +searchHashtag(tag, cursor, limit) List
        +getExploreFeed(userId, cursor) List
    }

    UploadService --> MediaPipelineWorker : triggers via Kafka
    EngagementService --> UploadService : updates post counts async
    ExploreService --> UploadService : hydrates post metadata
```

#### Photo / Reel Upload & Transcoding Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Mobile Client
    participant UP as UploadService
    participant S3 as Object Storage (S3)
    participant K as Kafka
    participant MP as Media Pipeline
    participant DB as Posts DB

    C->>UP: POST /v1/media/upload-url (REEL, 18MB)
    UP-->>C: 200 OK { media_id, presigned_put_url }
    C->>S3: HTTP PUT raw_uploads/{media_id}.mp4
    S3-->>C: 200 OK (ETag)
    C->>UP: POST /v1/posts { media_id, caption, hashtags }
    UP->>DB: INSERT post (status='PROCESSING')
    UP->>K: Publish MediaUploaded(media_id, post_id)
    UP-->>C: 202 Accepted { post_id, status: "PROCESSING" }

    K->>MP: Consume MediaUploaded
    MP->>S3: Fetch raw file, encode 480p/720p/1080p HLS + poster WebP
    MP->>S3: PUT renditions/{media_id}/master.m3u8
    MP->>DB: UPDATE posts SET status='READY', cdn_manifest_url=...
    MP->>K: Publish PostReady(post_id) for Feed Fan-out & Explore Index
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ POSTS : "creates"
    POSTS ||--o{ MEDIA_RENDITIONS : "has sizes/bitrates"
    POSTS ||--o{ POST_LIKES : "receives"
    POSTS ||--o{ POST_HASHTAGS : "tagged with"

    USERS {
        bigint user_id PK
        varchar username UK
        int follower_count
        boolean is_celebrity
        timestamp created_at
    }
    POSTS {
        bigint post_id PK
        bigint author_id FK
        varchar post_type
        text caption
        varchar status
        bigint like_count
        bigint view_count
        timestamp created_at
    }
    MEDIA_RENDITIONS {
        bigint rendition_id PK
        bigint post_id FK
        varchar profile
        varchar cdn_url
        int width
        int height
    }
    POST_LIKES {
        bigint post_id PK
        bigint user_id PK
        timestamp created_at
    }
    POST_HASHTAGS {
        varchar tag PK
        bigint post_id PK
        double trend_score
        timestamp created_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `author_id` / `post_id`)

```sql
CREATE TABLE posts (
    post_id       BIGINT       PRIMARY KEY, -- Time-sortable Snowflake ID
    author_id     BIGINT       NOT NULL,
    post_type     VARCHAR(16)  NOT NULL CHECK (post_type IN ('PHOTO', 'CAROUSEL', 'REEL')),
    caption       TEXT         NOT NULL DEFAULT '',
    status        VARCHAR(16)  NOT NULL DEFAULT 'PROCESSING'
                               CHECK (status IN ('PROCESSING', 'READY', 'DELETED')),
    like_count    BIGINT       NOT NULL DEFAULT 0 CHECK (like_count >= 0),
    view_count    BIGINT       NOT NULL DEFAULT 0 CHECK (view_count >= 0),
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Powers profile grid & celebrity pull-on-read with cursor pagination
CREATE INDEX idx_posts_author_ready_desc
    ON posts (author_id, post_id DESC)
    WHERE status = 'READY';

CREATE TABLE media_renditions (
    rendition_id  BIGINT       PRIMARY KEY,
    post_id       BIGINT       NOT NULL REFERENCES posts(post_id),
    profile       VARCHAR(24)  NOT NULL, -- thumb_320, feed_1080_webp, hls_720p
    cdn_url       VARCHAR(512) NOT NULL,
    width         INTEGER      NOT NULL,
    height        INTEGER      NOT NULL,
    UNIQUE (post_id, profile)
);

CREATE TABLE post_likes (
    post_id       BIGINT       NOT NULL,
    user_id       BIGINT       NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (post_id, user_id) -- Enforces idempotent one-like-per-user
);
```

#### NoSQL, Redis & Object Storage Key Schemas

| Store | Key / Partition Pattern | Sort Key / Structure | TTL & Sharding Rationale |
| :--- | :--- | :--- | :--- |
| **Stories (DynamoDB / Cassandra)** | PK: `author_id` | SK: `created_at#story_id` | **Native TTL = `created_at + 86400s`**; auto-deletes expired Stories with zero cron scans |
| **S3 Stories Bucket** | `stories/{yyyy-mm-dd}/{story_id}.mp4` | Object blob | **S3 Lifecycle Rule: expire after 1 day** so 450 TB/day never accumulates |
| **Redis Sharded Counter** | `cnt:like:{post_id}:{0..15}` | `INT` (`INCRBY`) | 16 shards per viral post spread write load across Redis slots; flushed every 5s to SQL |
| **Redis Feed Cache** | `feed:home:{user_id}` | `ZSET` (`post_id`, score=`ts`) | Cap 500 items, TTL `30d`; sharded by `hash(user_id)` |
| **Elasticsearch Explore** | Index: `explore_posts_v1` | Doc: `post_id`, `hashtags[]`, `embedding`, `engagement_velocity` | Sharded by `post_id`; supports instant `#hashtag` + trending queries |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Photo & Reels Multi-Resolution CDN Pipeline

Phones upload huge 4K HEIC images and 50 Mbps raw videos. Never serve raw uploads to viewers—slow networks will stall and bandwidth bills will explode.

As soon as raw media lands in S3, `Media Pipeline` workers create a **rendition ladder**:
- **Photos:** 320px thumbnail (profile grid), 1080px WebP/AVIF (main feed), and progressive JPEG fallback.
- **Reels:** Split video into 2-second HLS/DASH segments at 480p, 720p, and 1080p plus a static WebP poster frame so the first frame paints instantly.

All rendition URLs are immutable (content-hashed filenames like `v1_98a4f.webp`) with `Cache-Control: public, max-age=31536000`. That yields a **95%+ CDN edge hit rate**.

### 2. Stories 24-Hour TTL Storage

Stories behave completely differently from permanent posts: they are write-heavy, short-lived, and read as a ring at the top of the app.

- **Metadata:** Store in DynamoDB/Cassandra partitioned by `author_id` with an explicit `expires_at` epoch attribute and database **TTL enabled**. Queries always filter `WHERE expires_at > NOW()` so a brief TTL deletion lag never leaks expired Stories.
- **Active Story Ring:** Maintain a lightweight Redis key `story:active:{author_id}` (TTL = 24h) storing the latest `story_id`. Opening the app checks your followed friends' keys in one Redis `MGET` pipeline to paint the colored ring.
- **Viewer List:** Store viewers in a Redis `ZSET` (`story:views:{story_id}`, TTL 24h) so the author sees who watched in real time.

### 3. Like & View Counter Batching (Surviving Viral Hot Rows)

If a celebrity posts a photo that gets 50,000 likes per second, running `UPDATE posts SET like_count = like_count + 1 WHERE post_id = 42` locks that single SQL row 50,000 times per second. The database connection pool fills up and crashes.

Instead, **decouple writes from SQL**:
1. Check/insert `(post_id, user_id)` in a deduplication layer (Redis `SET` / write-behind Kafka consumer to `post_likes`) so double-taps never double-count.
2. Increment a **sharded Redis counter**: pick random shard `k = rand(0..15)` and run `INCR cnt:like:{post_id}:{k}` (plus mark `post_id` in a `dirty_posts` set).
3. Every 5 seconds, a **Counter Flusher Worker** atomically `GETSET`s the delta from Redis (resetting the delta to 0) and issues **one batched SQL update**: `UPDATE posts SET like_count = like_count + 14820 WHERE post_id = 42`.

| Approach | Viral Throughput | Exactness | SQL Row Lock Load |
| :--- | :--- | :--- | :--- |
| **Direct SQL `UPDATE`** | ~500 writes/sec/row | Strict | Fatal bottleneck |
| **Single Redis `INCR` + Flush** | ~50K writes/sec/key | ~5s eventual | Tiny (1 update / 5s) |
| **Sharded Redis (16 keys) + Flush** | **500K+ writes/sec/post** | ~5s eventual | Tiny (1 update / 5s) |

### 4. Hybrid Following Feed + Explore / Hashtag Discovery

The **Home Following Feed** reuses the hybrid push/pull model from Practice 5: normal accounts (<10K followers) fan out on write into followers' Redis `ZSET`s, while celebrities pull on read.

The **Explore & Hashtag Page** cannot use a follow graph—it shows content from strangers. It runs a two-stage pipeline:
1. **Candidate Retrieval (Elasticsearch + Vector Index):** Index every public post by `#hashtags`, visual/text tags, and topic clusters. Keep a fast sliding-window **engagement velocity** score (`(likes + 3*saves + 0.1*views) / age_hours^1.5`).
2. **Personalized Ranking:** Fetch top 200 candidates matching the user's interest profile (accounts they recently liked or saved), filter already-seen posts using a per-user Bloom filter, and rank the top 30.

---

## Easy way to remember this

Think of Instagram as a **photo print shop, a disappearing whiteboard, a stadium clicker, and a magazine rack**. Raw photos go straight to the print shop (S3 + async CDN pipeline); Stories live on a whiteboard erased automatically every 24 hours (TTL); viral likes are tallied by 16 gate clickers who report totals every 5 seconds (sharded Redis batching); and Explore is a curated magazine rack organized by hashtags and trending heat.

---

## Hands-On Labs

Both labs use only the Python 3 standard library. Run them locally to verify counter batching, 24-hour Story TTL, and hashtag Explore ranking.

### Lab A: Sharded Like/View Counter Batcher (Avoiding Hot SQL Rows)

```python
import random
from collections import defaultdict


class ViralCounterSystem:
    def __init__(self, num_shards=8):
        self.num_shards = num_shards
        self.redis_deltas = defaultdict(int)   # (post_id, shard) -> delta
        self.liked_dedup = set()               # (post_id, user_id)
        self.dirty_posts = set()
        self.sql_db_counts = defaultdict(int)  # post_id -> durable like_count
        self.sql_update_ops = 0

    def like_post(self, user_id, post_id):
        if (post_id, user_id) in self.liked_dedup:
            return False  # Idempotent: ignore duplicate tap
        self.liked_dedup.add((post_id, user_id))
        shard = random.randrange(self.num_shards)
        self.redis_deltas[(post_id, shard)] += 1
        self.dirty_posts.add(post_id)
        return True

    def flush_to_sql(self):
        for post_id in list(self.dirty_posts):
            total_delta = 0
            for s in range(self.num_shards):
                key = (post_id, s)
                delta = self.redis_deltas.pop(key, 0)
                total_delta += delta
            if total_delta > 0:
                self.sql_db_counts[post_id] += total_delta
                self.sql_update_ops += 1
            self.dirty_posts.discard(post_id)


random.seed(42)
counter = ViralCounterSystem(num_shards=8)
for uid in range(1, 501):
    assert counter.like_post(uid, post_id=999) is True
assert counter.like_post(1, post_id=999) is False  # Duplicate like blocked

counter.flush_to_sql()
assert counter.sql_db_counts[999] == 500
assert counter.sql_update_ops == 1  # 500 viral likes collapsed into 1 SQL write!
print("Lab A PASS: 500 likes batched into", counter.sql_update_ops, "SQL write; total =", counter.sql_db_counts[999])
```

### Lab B: 24-Hour TTL Stories Store & Hashtag Explore Discovery

```python
from collections import defaultdict


class StoriesAndExplore:
    def __init__(self, ttl_sec=86400):
        self.ttl_sec = ttl_sec
        self.stories = defaultdict(list)       # author -> [{id, created_at, expires_at}]
        self.hashtag_index = defaultdict(list) # tag -> [{post_id, likes, views, age_hr}]

    def post_story(self, author, story_id, now_sec):
        self.stories[author].append({
            "id": story_id, "created_at": now_sec, "expires_at": now_sec + self.ttl_sec
        })

    def get_active_stories(self, author, now_sec):
        # Always enforce expiry check on read even before background TTL cleanup runs
        active = [s for s in self.stories[author] if s["expires_at"] > now_sec]
        self.stories[author] = active
        return active

    def index_post(self, post_id, hashtags, likes, views, age_hr):
        for tag in hashtags:
            self.hashtag_index[tag.lower()].append({
                "post_id": post_id, "likes": likes, "views": views, "age_hr": max(age_hr, 0.5)
            })

    def explore_by_hashtag(self, tag, limit=2):
        candidates = self.hashtag_index[tag.lower()]
        ranked = sorted(
            candidates,
            key=lambda p: (p["likes"] + 0.1 * p["views"]) / (p["age_hr"] ** 1.5),
            reverse=True,
        )
        return [p["post_id"] for p in ranked[:limit]]


sys = StoriesAndExplore(ttl_sec=86400)
sys.post_story("alice", "s1", now_sec=1000)
sys.post_story("alice", "s2", now_sec=50000)
assert [s["id"] for s in sys.get_active_stories("alice", now_sec=90000)] == ["s2"]  # s1 expired!

sys.index_post("p_old", ["travel"], likes=2000, views=10000, age_hr=48)
sys.index_post("p_viral", ["travel"], likes=900, views=8000, age_hr=1)
sys.index_post("p_mid", ["travel"], likes=300, views=2000, age_hr=2)
top = sys.explore_by_hashtag("travel", limit=2)
assert top == ["p_viral", "p_mid"]
print("Lab B PASS: Active stories = ['s2']; Top #travel Explore =", top)
```

### 3 quick variations to try

1. **Unlike support:** Extend Lab A with `unlike_post(user_id, post_id)` that decrements a shard (allowing negative deltas) and removes `(post_id, user_id)` from `liked_dedup`.
2. **Seen-post Bloom filter:** Add a `seen_posts` set per user in Lab B so `explore_by_hashtag` skips posts the user already viewed.
3. **Story viewer list:** Add `record_story_view(story_id, viewer_id)` in Lab B and return the count and unique viewer list only if the story has not expired.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a user likes a post, refreshes immediately, and doesn't see their own like?**  
   Return optimistic UI state on the client, and on read check the user's own `liked` flag directly from Redis (read-your-own-writes) while displaying `sql_like_count + pending_redis_delta` for the count.

2. **How do Reels start playing in under 400 ms while users swipe rapidly?**  
   Pre-fetch the first 2-second HLS segment of the next 2–3 Reels in the swipe queue from the nearest CDN edge POP, starting at a lower bitrate (480p) and ramping up to 1080p once the buffer fills.

3. **How do you prevent duplicate photo uploads when a flaky mobile network retries?**  
   Generate a client-side `idempotency_key` (or SHA-256 content hash) per upload attempt. `UploadService` checks this key in Redis/DB and returns the existing `post_id` instead of creating a duplicate post.

4. **What if a celebrity posts a Story watched by 20 million people—won't the Story viewer list blow up Redis?**  
   Cap the detailed viewer list for mega-accounts (e.g., store the first 10,000 viewers in a `ZSET`) and use a **HyperLogLog** (`PFADD`) for the total view count, which uses only 12 KB of RAM even at 50 million views.

5. **How do you protect users from inappropriate or copyrighted uploads?**  
   Run automated ML moderation and perceptual-hash (PhotoDNA / audio fingerprint) checks inside the async `Media Pipeline` before flipping `posts.status` from `PROCESSING` to `READY`.

---

## 30-second chapter cheat sheet

- **Media upload & delivery:** Pre-signed S3 URLs bypass app servers; async workers build WebP/HLS renditions cached at the CDN edge.
- **24-hour Stories:** Store metadata with native NoSQL TTL + S3 1-day lifecycle rule; always filter `expires_at > NOW()` on read.
- **Viral counters:** Never run direct SQL `UPDATE` per like; shard increments in Redis and flush batched deltas every few seconds.
- **Discovery:** Use Hybrid Push/Pull for Following feeds and Elasticsearch + velocity ranking for Explore/Hashtags.

**Next chapter — Practice 30 — Design a Food Delivery Platform (DoorDash / Swiggy / Zomato).**

---

## Technical References

- [Instagram Engineering: Sharding & IDs at Instagram](https://instagram-engineering.com/sharding-ids-at-instagram-1cf5a71e5a5c)
- [Meta Engineering: Scaling Memcache & TAO for Social Workloads](https://engineering.fb.com/)
- [AWS S3 Pre-Signed URLs & Lifecycle Expiration Rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Amazon DynamoDB Time to Live (TTL) Architecture](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
- [Redis HyperLogLog & High-Throughput Counter Patterns](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/)
