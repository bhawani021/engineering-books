# Chapter 57 — Practice 49 — Design a Real-Time Recommendation & Personalization Engine (TikTok / Netflix)

*System Design Interview Preparation: From Zero to Offer · Part 10 — Extended Staff & Principal Practice Projects (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 57 of 60 · Practice 49 of 50 (Level 4 — Staff & Principal) · Previously: Distributed CI/CD & Artifact Build Platform · Now: Real-Time Recommendation & Personalization Engine · Next: Enterprise Multi-Agent AI Orchestration & Evaluation Platform  
> **One-sentence big idea:** Narrow **100 million items down to 20** in under 150 ms using a **4-stage funnel** (parallel ANN + CF candidate generation → online feature hydration → multi-task GPU ranking → diversity & Bloom-filter re-ranking), while streaming live clicks through **Kafka + Flink** to refresh user vectors within seconds.

---

## Step 1 (R): Clarifying Requirements

Recommendation engines power the home feed of TikTok, YouTube, and Netflix. The real interview challenge is balancing **ML ranking quality** with **brutal sub-200 ms latency** at massive scale.

**Functional requirements:**
- **Personalized feed serving:** Return an ordered batch of 20 tailored videos/shows whenever a user opens the app or scrolls.
- **Real-time interest adaptation:** Reflect recent swipes, watch completion, likes, and fast skips within **5 seconds**—not tomorrow's batch job.
- **Zero repeats & diversity:** Never recommend already-watched items, and prevent five back-to-back videos from the same creator or narrow topic.
- **Cold-start handling:** Deliver a great feed for brand-new users (zero history) and give brand-new uploads fair initial exposure to discover viral hits.
- **Training data capture:** Log exact serving-time features and user outcomes (`impression`, `watch_ms`, `like`, `skip`) for offline model retraining without leakage.

**Non-functional requirements:**
- **Ultra-low latency:** `< 150 ms` p99 end-to-end feed generation (strict per-stage latency budgets!).
- **High throughput & graceful degradation:** Sustain **200,000 feed QPS**; if the GPU ranker slows down, fall back cleanly to lightweight candidate scores instead of returning an empty feed.
- **Safety & policy compliance:** Enforce hard Trust & Safety filters (age-gating, region copyright, muted creators) before any item reaches the client.

**Out of scope:** Video upload/transcoding, CDN delivery, ad-auction bidding mechanics, and deep neural network backpropagation math.

---

## Step 2 (E): Back-of-the-Envelope Math

Running a heavy neural ranker on every item in the catalog is mathematically impossible. Let the numbers prove why a funnel is mandatory:

- **Scale:** **500 million DAU**; **100 million active items** (with 500K new items uploaded daily).
- **Feed request QPS:** Each user fetches 10 feed batches/day = `5B requests/day` ≈ **60,000 QPS average**, **180,000 QPS peak**.
- **Interaction event QPS:** 500M users × 100 swipes/views/day = `50B events/day` ≈ **600,000 events/sec average**, **1.5M events/sec peak** into Kafka!
- **Why a funnel is mandatory:** Scoring 100M items × 180K QPS is `1.8 × 10^13` inferences/sec (impossible!). Narrowing via **Stage 1 ANN** (`100M → 1,000` candidates) reduces GPU heavy-ranker load by **100,000×**—only `1,000 items × 180K QPS` = `180M` batched GPU inferences/sec across a regional inference fleet.
- **Online Feature Store & Vector RAM:**
  - 100M item embeddings × 128 floats × 2 bytes (`fp16`) ≈ **25.6 GB** (fits easily in RAM across an HNSW/IVF-PQ ANN cluster!).
  - 500M user seen-item Bloom filters × 2 KB/user ≈ **1 TB RAM** across a sharded Redis cluster.

**Math takeaway:** You get both **100M-item coverage** and **< 150 ms latency** only by splitting work into fast, coarse filters up front and spending GPU cycles exclusively on the top ~500–1,000 candidates.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST & Streaming APIs

| Method & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/feed/recommend` | `{ user_id, session_id, page_size: 20, ctx }` | `200 { request_id, items[], cursor }` | Serve 4-stage ranked feed |
| `POST /v1/events/interact` | `{ request_id, user_id, item_id, watch_ms, action }` | `202 Accepted` | Ingest real-time swipe/watch/like signals |
| `POST /internal/items/index` | `{ item_id, creator_id, embedding[], meta }` | `200 { indexed: true }` | Publish new item to ANN & Feature Store |
| `GET /internal/features/batch` | `{ user_id, item_ids[] }` | `200 { user_vec, item_feats{} }` | Low-latency online feature hydration |

### High-Level Architecture

```mermaid
flowchart LR
    U["Mobile / TV Client"] --> ORCH["Feed Orchestrator (< 150 ms SLA)"]
    ORCH --> CG["Stage 1: Parallel Candidate Gen (Two-Tower ANN + CF + Trending + Bandit)"]
    CG -->|"~1,000 IDs (< 30 ms)"| FH["Stage 2: Online Feature Hydration"]
    FH -->|"Redis / RocksDB (< 15 ms)"| FS[("Online Feature Store + Seen Bloom Filter")]
    FH -->|"Feature Matrix"| RK["Stage 3: Heavy Multi-Task Ranker (GPU / Triton < 60 ms)"]
    RK -->|"Scored Top 200"| RR["Stage 4: Re-Ranker (Diversity, Freshness, Policy < 20 ms)"]
    RR -->|"Top 20 + request_id"| U
    RR -.->|"Async Point-in-Time Features"| K1["Kafka (impressions & interactions)"]
    U -->|"Swipe / Watch / Skip"| K1
    K1 --> FL["Flink Real-Time Stream Aggregator"]
    FL -->|"2-5s Session Vector Update"| FS
    K1 --> LAKE[("Iceberg / Parquet Offline Training Store")]
    LAKE --> TRAIN["Offline Two-Tower & Ranker Training"]
    TRAIN -->|"Model & ANN Push"| CG
    TRAIN --> RK
```

**Serving flow:** `Feed Orchestrator` fans out in parallel to 4 candidate generators (Two-Tower ANN vector search, Item-to-Item CF, Regional Trending, and Cold-Start Bandit Explorer) to gather ~1,000 IDs. It drops already-watched items via the user's **Bloom/Cuckoo filter**, hydrates real-time user and item features from `Online Feature Store`, scores candidates in one batched GPU call on `Heavy Multi-Task Ranker`, and applies diversity, freshness, and safety rules in `Re-Ranker`. **Real-time loop:** Every swipe and watch event hits Kafka; Flink updates the user's rolling session vector in Redis within 2–5 seconds while logging point-in-time snapshots to the data lake for offline retraining.

### UML Design

#### 4-Stage Recommendation Funnel Class Diagram

```mermaid
classDiagram
    class FeedOrchestrator {
        -List~CandidateRetriever~ retrievers
        -OnlineFeatureStore featureStore
        -HeavyRankerClient ranker
        -ReRankerPipeline reRanker
        +getFeed(userId, ctx, limit) FeedResponse
    }
    class CandidateRetriever {
        <<interface>>
        +retrieve(userVec, ctx, topK) List~long~
    }
    class TwoTowerAnnRetriever {
        -VectorIndexClient hnsw
        +retrieve(userVec, ctx, topK) List~long~
    }
    class ColdStartBanditRetriever {
        -BanditStateStore betaParams
        +retrieve(userVec, ctx, topK) List~long~
    }
    class OnlineFeatureStore {
        -RedisCluster redis
        +getUserFeatures(userId) UserFeatureVec
        +batchGetItemFeatures(itemIds) Map~long, ItemFeatureVec~
        +filterUnseen(userId, itemIds) List~long~
    }
    class HeavyRankerClient {
        -TritonGrpcPool gpuPool
        +scoreBatch(userFeat, itemFeats) List~MultiTaskScore~
    }
    class ReRankerPipeline {
        -PolicyFilter safety
        +diversifyAndFinalize(scored, limit) List~FeedItem~
    }
    FeedOrchestrator --> CandidateRetriever : Stage 1 parallel fan-out
    CandidateRetriever <|.. TwoTowerAnnRetriever
    CandidateRetriever <|.. ColdStartBanditRetriever
    FeedOrchestrator --> OnlineFeatureStore : Stage 2 hydrate & dedup
    FeedOrchestrator --> HeavyRankerClient : Stage 3 GPU scoring
    FeedOrchestrator --> ReRankerPipeline : Stage 4 diversity & safety
```

#### Real-Time Serving & 5-Second Interest Adaptation Sequence

```mermaid
sequenceDiagram
    participant App as Client App
    participant Orch as Feed Orchestrator
    participant ANN as Vector ANN + Bandit
    participant FS as Online Feature Store
    participant GPU as Heavy Ranker (Triton)
    participant K as Kafka + Flink

    App->>Orch: POST /v1/feed/recommend (user_42)
    Orch->>FS: Get user_42 real-time vector & seen Bloom filter
    Orch->>ANN: Parallel Top-K search (user_vec, geo, explore)
    ANN-->>Orch: ~1,000 candidate item_ids (25 ms)
    Orch->>FS: Drop seen items + batch hydrate 600 item features (15 ms)
    Orch->>GPU: Batched inference [P(click), E[watch], P(like), P(skip)] (55 ms)
    GPU-->>Orch: Ranked scores
    Orch-->>App: Top 20 diverse items + request_id (Total ~120 ms)
    App->>K: User watches cooking video 100% + likes
    K->>FS: Flink updates user_42 short-term session vector (< 5 s)
```

### Detailed Database & Storage Schema Design

Recommendations combine **relational catalog metadata** (PostgreSQL/MySQL), **append-only training logs** (Parquet/Iceberg partitioned by date), and **ultra-fast online serving stores** (Vector ANN + Redis Feature Store).

#### Entity-Relationship Diagram

```mermaid
erDiagram
    CREATORS ||--o{ ITEMS_CATALOG : "publishes"
    ITEMS_CATALOG ||--o{ COLD_START_BANDIT_STATS : "tracked in"
    USER_PROFILES ||--o{ IMPRESSION_FEATURE_LOGS : "generates"
    ITEMS_CATALOG ||--o{ IMPRESSION_FEATURE_LOGS : "shown in"

    CREATORS {
        bigint creator_id PK
        varchar handle
        varchar trust_tier
        timestamp created_at
    }
    ITEMS_CATALOG {
        bigint item_id PK
        bigint creator_id FK
        varchar primary_topic
        int duration_sec
        varchar region_mask
        varchar safety_status
        timestamp published_at
    }
    USER_PROFILES {
        bigint user_id PK
        varchar home_region
        varchar language
        jsonb onboarding_topics
        timestamp created_at
    }
    COLD_START_BANDIT_STATS {
        bigint item_id PK
        int alpha_successes
        int beta_failures
        int test_impressions
        timestamp updated_at
    }
    IMPRESSION_FEATURE_LOGS {
        varchar request_id PK
        bigint item_id PK
        bigint user_id
        jsonb served_features_snapshot
        int watch_time_ms
        boolean liked
        boolean fast_skipped
        date event_date
    }
```

#### SQL DDL (Catalog, Bandit State & Partitioned Training Logs)

```sql
CREATE TABLE items_catalog (
    item_id        BIGINT       PRIMARY KEY,
    creator_id     BIGINT       NOT NULL,
    primary_topic  VARCHAR(64)  NOT NULL,
    duration_sec   INTEGER      NOT NULL CHECK (duration_sec > 0),
    region_mask    VARCHAR(64)  NOT NULL DEFAULT 'GLOBAL',
    safety_status  VARCHAR(20)  NOT NULL DEFAULT 'PENDING', -- PENDING, SAFE, RESTRICTED
    published_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Powers fast lookup of safe, fresh items for cold-start exploration pools
CREATE INDEX idx_items_fresh_safe
    ON items_catalog (primary_topic, published_at DESC)
    WHERE safety_status = 'SAFE';

CREATE TABLE cold_start_bandit_stats (
    item_id          BIGINT      PRIMARY KEY REFERENCES items_catalog(item_id),
    alpha_successes  INTEGER     NOT NULL DEFAULT 1 CHECK (alpha_successes >= 1),
    beta_failures    INTEGER     NOT NULL DEFAULT 1 CHECK (beta_failures >= 1),
    test_impressions INTEGER     NOT NULL DEFAULT 0,
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Offline training log (Iceberg / partitioned Postgres warehouse)
CREATE TABLE impression_feature_logs (
    request_id               VARCHAR(64) NOT NULL,
    item_id                  BIGINT      NOT NULL,
    user_id                  BIGINT      NOT NULL,
    served_features_snapshot JSONB       NOT NULL, -- Point-in-time features (zero skew!)
    watch_time_ms            INTEGER     NOT NULL DEFAULT 0,
    liked                    BOOLEAN     NOT NULL DEFAULT FALSE,
    fast_skipped             BOOLEAN     NOT NULL DEFAULT FALSE,
    event_date               DATE        NOT NULL,
    PRIMARY KEY (event_date, request_id, item_id)
) PARTITION BY RANGE (event_date);
```

#### Online Serving Stores (Vector DB, Redis Feature Store & Kafka)

| Store | Key / Index Layout | Partitioning & TTL | Purpose |
| :--- | :--- | :--- | :--- |
| **Vector DB (HNSW / IVF-PQ)** | `item_embeddings_v42` (`128-d fp16` cosine) | Sharded by `item_id % 32` | Stage 1 Two-Tower ANN lookup (`100M → 500` in `< 20 ms`) |
| **Redis User Features** | `uf:{user_id}` (`HASH`: `long_vec`, `sess_vec`, `top_tags`) | Hash-sharded by `user_id`; `sess_vec` TTL `24h` | Updated every 2–5 s by Flink on live clicks/skips |
| **Redis Item Features** | `if:{item_id}` (`HASH`: `ctr_1h`, `avg_watch_1h`, `creator_id`) | Sharded + L1 local cache (`30s` TTL) | Absorbs hot-item viral read storms in Stage 2 |
| **Redis Seen Filter** | `seen:{user_id}` (Counting Bloom / Cuckoo Filter) | Sharded by `user_id`; rolling 30-day windows | Filters already-watched items in `O(1)` (`~2 KB/user`) |
| **Kafka Interactions** | Topic `rec.interactions` (key = `user_id`) | 256 partitions; 7-day retention | Preserves per-user event order for Flink session updates |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. The Classic 4-Stage Recommendation Funnel

Each stage trades off **recall breadth** for **model sophistication** inside a strict 150 ms budget:
- **Stage 1 — Candidate Generation (`< 30 ms`, 100M → ~1,000):** Run 4 lightweight retrievers in parallel so no single algorithm creates a filter bubble:
  1. **Two-Tower Neural ANN:** Encode user features into a `128-d` vector (`User Tower`) and query an HNSW index of pre-computed `Item Tower` vectors via dot-product / cosine similarity.
  2. **Item-to-Item Collaborative Filtering (Swing / Co-visitation):** Fetch neighbors of the last 5 items the user liked.
  3. **Trending & Geo Popularity:** Pull top viral items in the user's country/language.
  4. **Explore / Cold-Start Bandit:** Reserve 10% of candidate slots for fresh uploads.
- **Stage 2 — Feature Hydration (`< 15 ms`, ~1,000 → ~600):** Drop already-seen items via `seen:{user_id}` Bloom filter (remember: Bloom filters have tiny false positives—skipping 0.1% unseen videos is totally harmless—and **zero** false negatives, so repeats never slip through!). Then MGET real-time item stats (`ctr_1h`, `completion_rate_1h`) from Redis.
- **Stage 3 — Heavy Ranking Model (`< 60 ms`, ~600 → ~200):** Send a single batched tensor to GPU inference servers (NVIDIA Triton) running a **Multi-Task Neural Network (MMoE / DLRM)** that predicts multiple goals simultaneously:
  $$\text{Score} = w_1 \cdot P(\text{click}) + w_2 \cdot E[\text{watch\_ratio}] + w_3 \cdot P(\text{like}) + w_4 \cdot P(\text{share}) - w_5 \cdot P(\text{fast\_skip})$$
  Multi-task scoring stops clickbait! A video with high `P(click)` but terrible `E[watch_ratio]` and high `P(fast_skip)` gets pushed right to the bottom.
- **Stage 4 — Re-Ranking & Policy (`< 20 ms`, ~200 → 20):** Pure score sorting causes repetitive feeds (5 guitar videos in a row). Apply **sliding-window diversity** (max 1 item per creator per page, max 2 consecutive items of the same topic, or Maximal Marginal Relevance), boost fresh breaking content, and enforce final Trust & Safety rules.

### 2. Real-Time User-Interest Updates (The "3-Swipe Magic")

Batch nightly retraining is way too slow for short-form video: if a user suddenly searches or watches two full woodworking videos, the very next scroll should adapt.
- Split user state into two vectors: a **Long-Term Profile Vector** (updated daily from 90 days of history) and a **Short-Term Session Vector** (updated in **2–5 seconds** via Kafka → Flink).
- When a user finishes a video (`watch_ratio > 0.85`) or likes it, Flink computes an **exponentially weighted moving average (EWMA)** nudging `sess_vec` toward that item's embedding; if the user fast-skips in `< 1.5 s`, Flink applies a gentle **negative update** pushing `sess_vec` away!
- Stage 1 queries ANN with both vectors (e.g., 60% short-term + 40% long-term), making the feed feel uncannily responsive.

### 3. Solving Cold-Start & Explore/Exploit Bandits

- **New Users (User Cold-Start):** Start with geo + device + language + onboarding topic priors from the Trending retriever. Because the **Short-Term Session Vector** updates in under 5 seconds, just 3–5 swipes completely warm up a brand-new user!
- **New Items (Item Cold-Start):** New uploads have zero clicks, so Collaborative Filtering ignores them forever (rich-get-richer bias). Fix this in two steps:
  1. **Multimodal content embeddings:** At upload time, extract video/audio/caption embeddings so the Two-Tower index matches new uploads by content immediately.
  2. **Thompson Sampling Bandit traffic slice:** Give every safe new video a guaranteed initial exploration budget (e.g., 500 impressions). Track successes (`alpha`: full watches/likes) and failures (`beta`: fast skips) in `cold_start_bandit_stats`. On each request, sample from `Beta(alpha, beta)`—uncertain new items naturally get sampled; winners quickly graduate to mainstream viral traffic, while duds stop receiving impressions automatically!

### 4. Preventing Training-Serving Skew & Graceful Degradation

- **Point-in-time feature logging:** Never reconstruct training features by joining yesterday's click with *today's* `ctr_1h` (data leakage!). Log the exact `served_features_snapshot` asynchronously from Stage 4 to Kafka so offline models train on the exact numbers seen online.
- **Degraded fallback ladder:** Wrap Stage 3 GPU Ranker in a strict **75 ms timeout + circuit breaker**. If GPUs saturate during a Super Bowl spike, silently skip Stage 3 and pass Stage 1's lightweight Two-Tower scores straight to Stage 4 Re-Ranking—users still get a relevant, diverse feed with `< 80 ms` latency!

---

## Easy way to remember this

Think of a **Michelin-star restaurant chef serving dinner in 10 minutes**. Four helpers sprint to the market for 1,000 fresh ingredients (**Stage 1 Candidate Gen**), throw out anything you ate yesterday (**Bloom Filter**), hand the chef flavor notes (**Stage 2 Features**), the chef scores the best 200 dishes (**Stage 3 GPU Ranker**), and the waiter arranges a balanced 5-course plate so you don't get three soups in a row (**Stage 4 Re-Ranker**)—while adjusting dessert the instant you smile at the appetizer (**5-second Flink session update**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: 4-Stage Recommendation Funnel (ANN Cosine → Seen Filter → Multi-Task Ranker → Diversity Re-Ranker)

```python
import math


def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a)) or 1.0
    nb = math.sqrt(sum(y * y for y in b)) or 1.0
    return dot / (na * nb)


class FourStageRecommender:
    def __init__(self, items):
        self.items = items  # item_id -> {vec, creator, topic, p_click, watch_ratio, p_skip}

    def recommend(self, user_vec, seen_ids, limit=3):
        # Stage 1: Candidate Generation (Top-6 by Two-Tower cosine similarity)
        cands = sorted(self.items.keys(), key=lambda i: cosine(user_vec, self.items[i]["vec"]), reverse=True)[:6]
        # Stage 2: Seen-item filter + feature hydration
        unseen = [i for i in cands if i not in seen_ids]
        # Stage 3: Heavy Multi-Task Ranker (rewards watch_ratio, penalizes clickbait fast_skip)
        scored = []
        for i in unseen:
            it = self.items[i]
            sim = cosine(user_vec, it["vec"])
            score = 0.4 * sim + 0.3 * it["p_click"] + 0.6 * it["watch_ratio"] - 0.8 * it["p_skip"]
            scored.append((score, i))
        scored.sort(reverse=True)
        # Stage 4: Re-Ranker (max 1 item per creator for diversity)
        final, used_creators = [], set()
        for score, i in scored:
            creator = self.items[i]["creator"]
            if creator in used_creators:
                continue
            final.append((i, round(score, 3)))
            used_creators.add(creator)
            if len(final) == limit:
                break
        return final


catalog = {
    "v1": {"vec": [1.0, 0.0], "creator": "c1", "topic": "cook", "p_click": 0.9, "watch_ratio": 0.1, "p_skip": 0.85},  # Clickbait!
    "v2": {"vec": [0.95, 0.1], "creator": "c2", "topic": "cook", "p_click": 0.7, "watch_ratio": 0.9, "p_skip": 0.05}, # Great #1
    "v3": {"vec": [0.90, 0.1], "creator": "c2", "topic": "cook", "p_click": 0.7, "watch_ratio": 0.88, "p_skip": 0.05},# Same creator c2!
    "v4": {"vec": [0.80, 0.2], "creator": "c3", "topic": "bake", "p_click": 0.6, "watch_ratio": 0.85, "p_skip": 0.10},# Great #2
    "v5": {"vec": [0.98, 0.0], "creator": "c4", "topic": "cook", "p_click": 0.8, "watch_ratio": 0.95, "p_skip": 0.02},# Already seen!
    "v6": {"vec": [0.60, 0.5], "creator": "c5", "topic": "tech", "p_click": 0.5, "watch_ratio": 0.70, "p_skip": 0.15},# Great #3
}
rec = FourStageRecommender(catalog)
feed = rec.recommend(user_vec=[1.0, 0.0], seen_ids={"v5"}, limit=3)
ids = [item_id for item_id, _ in feed]
assert "v5" not in ids          # Seen item filtered
assert "v3" not in ids          # Duplicate creator c2 diversified out
assert ids == ["v2", "v4", "v6"]  # Clickbait v1 demoted below quality videos!
print("Lab A PASS: 4-stage funnel filtered seen, demoted clickbait & enforced creator diversity =", feed)
```

### Lab B: Real-Time Session Vector Adaptation & Thompson-Sampling Cold-Start Bandit

```python
import random


def update_session_vector(sess_vec, item_vec, watch_ratio, lr=0.3):
    # Positive nudge on full watch (>0.7), gentle negative push on fast skip (<0.2)
    direction = 1.0 if watch_ratio >= 0.7 else (-0.5 if watch_ratio <= 0.2 else 0.0)
    return [round(u + lr * direction * (v - u), 4) if direction > 0 else round(u - lr * abs(direction) * v, 4)
            for u, v in zip(sess_vec, item_vec)]


class ColdStartBandit:
    def __init__(self, item_ids, seed=42):
        self.rng = random.Random(seed)
        self.stats = {i: [1, 1] for i in item_ids}  # [alpha_success, beta_failure]

    def pick_item(self):
        return max(self.stats, key=lambda i: self.rng.betavariate(*self.stats[i]))

    def record_outcome(self, item_id, engaged: bool):
        self.stats[item_id][0 if engaged else 1] += 1


# 1. Verify live session vector adapts from sports [1,0] toward cooking [0,1] in 3 watches
u_vec = [1.0, 0.0]
for _ in range(3):
    u_vec = update_session_vector(u_vec, [0.0, 1.0], watch_ratio=0.95)
assert u_vec[1] > u_vec[0], f"Expected shift to cooking axis, got {u_vec}"

# 2. Verify Thompson Sampling discovers hidden viral new video ("new_hit": 70% engage vs "new_dud": 10%)
true_ctr = {"new_hit": 0.70, "new_mid": 0.30, "new_dud": 0.10}
bandit = ColdStartBandit(list(true_ctr.keys()), seed=7)
sim_rng = random.Random(99)
picks = {k: 0 for k in true_ctr}
for _ in range(300):
    chosen = bandit.pick_item()
    picks[chosen] += 1
    bandit.record_outcome(chosen, sim_rng.random() < true_ctr[chosen])

assert picks["new_hit"] > 180 and picks["new_dud"] < 50
print("Lab B PASS: Live session shifted to", u_vec, "| Bandit traffic allocation =", picks)
```

### 3 quick variations to try

1. **Topic sliding-window diversity:** Extend Stage 4 in Lab A so no two consecutive items share the same `topic`, not just the same `creator`.
2. **Time-decay freshness boost:** Add `age_hours` to each catalog item and multiply final ranker scores by `exp(-0.02 * age_hours)` so breaking news surfaces fast.
3. **Graceful GPU timeout fallback:** Simulate a Stage 3 timeout in Lab A and verify the orchestrator cleanly falls back to Stage 1 cosine scores + Stage 4 diversity.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **A user's `seen` history grows to 100,000 watched videos over 3 years. How do you avoid bloating Redis RAM?**  
   Keep a rolling set of **weekly/monthly Bloom filters** (`seen:{uid}:{YYYYMM}`) covering the last 90–180 days (~2 KB per active user) and expire old buckets automatically. For ultra-heavy users, store compact Roaring Bitmaps or cap retention to the most recent 50K items since users rarely mind re-seeing a 2-year-old clip.

2. **How do you handle a celebrity uploading a video that suddenly gets fetched by 200,000 QPS in Stage 2 Feature Hydration?**  
   Hot-item feature keys (`if:{item_id}`) get slammed on a single Redis shard. Put a **short-TTL in-process L1 cache (`10–30 s`)** inside every `Feed Orchestrator` / `Feature Hydration` pod—turning 200K Redis reads/sec on one hot key into ~50 reads/sec while keeping 1-hour CTR metrics fresh enough!

3. **How do you safely launch a new Heavy Ranker model without accidentally tanking user retention?**  
   Follow a 3-step rollout: (1) **Offline replay** on logged `impression_feature_logs` (AUC, NDCG), (2) **Online shadow traffic** verifying `< 60 ms` p99 GPU latency and score distribution sanity, and (3) **User-bucketed A/B experiment** (1% → 10% → 50% → 100%) tracking guardrail metrics like daily active minutes, fast-skip rate, and creator diversity.

4. **Why not merge Candidate Generation and Heavy Ranking into one giant vector search model?**  
   Two-Tower ANN requires the user vector and item vector to be computed **independently** (inner product only), so it cannot model rich **user × item cross-features** (e.g., *"user watched 3 videos from this exact creator in the last hour"*). Keeping Two-Tower for Stage 1 speed and a cross-feature neural ranker for Stage 3 gives the best of both worlds.

5. **Your offline model shows +4% AUC, but online watch-time drops by 2% during the A/B test. What went wrong?**  
   Two classic culprits: **training-serving skew** (a feature computed differently offline vs. in Flink, caught by comparing logged serving snapshots against offline pipelines) or **position/selection bias** (the model overfit to clickbait thumbnails that get clicks at position #1 but trigger instant fast-skips).

---

## 30-second chapter cheat sheet

- **4-Stage Funnel (`< 150 ms`):** **Stage 1** parallel candidate gen (Two-Tower ANN + CF + Trending + Bandit: `100M → 1,000`) → **Stage 2** Redis feature hydration + Bloom seen filter → **Stage 3** batched GPU multi-task ranker → **Stage 4** diversity, freshness & safety re-ranker.
- **5-second personalization:** Stream swipe/watch/skip events through **Kafka + Flink** to update the user's **short-term session vector** in Redis within seconds.
- **Cold-start solved:** Warm new users with geo/topic priors + fast session updates; warm new items with **multimodal content embeddings** + a **Thompson-Sampling Bandit** exploration slice.
- **Zero skew & resilience:** Log **point-in-time served features** for offline training, L1-cache hot item features, and fall back to Stage 1 scores if GPU rankers time out.

**Next chapter — Practice 50 — Design an Enterprise Multi-Agent AI Orchestration & Evaluation Platform.**

---

## Technical References

- [YouTube Deep Neural Networks for Recommendations (Covington et al., RecSys '16)](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/)
- [ByteDance Monolith: Real-Time Recommendation System with Collisionless Embedding Table (RecSys '22)](https://arxiv.org/abs/2209.07663)
- [Feast / Tecton Architecture: Online vs. Offline Feature Stores & Point-in-Time Joins](https://docs.feast.dev/getting-started/architecture)
- [HNSW: Efficient and Robust Approximate Nearest Neighbor Search (Malkov & Yashunin)](https://arxiv.org/abs/1603.09320)
- [NVIDIA Triton Inference Server: Dynamic Batching for Low-Latency Ranking](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/model_configuration.html)
