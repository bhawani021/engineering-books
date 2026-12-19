# Chapter 44 — Practice 36 — Design a Product Review, Ratings & Q&A System

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 44 of 60 · Practice 36 of 50 (Level 2 — Intermediate) · Previously: Job Board & Candidate Matching Platform · Now: Product Review, Ratings & Q&A System · Next: Video Conferencing & Live Webinar Platform  
> **One-sentence big idea:** Pre-aggregate **1–5 star histograms incrementally via Kafka** so product pages load in `O(1)` without scanning 10M rows, verify purchases against Orders, filter fake reviews asynchronously, and sort **"Most Helpful"** with **Wilson Score + keyset cursors**.

---

## Step 1 (R): Clarifying Requirements

Product reviews sit on the highest-traffic page in e-commerce—the product detail page. Scope clearly in the first three minutes.

**Functional requirements:**
- **Submit & edit reviews:** Users submit a 1–5 star rating, title, text, and optional photos (max 1 review per user per product).
- **Verified-Purchase badge:** Automatically tag reviews from customers who genuinely bought and received the item.
- **Star-rating histogram:** Display average rating, total review count, and exact breakdown (`5★: 72%, 4★: 15%, ..., 1★: 4%`) on every product page.
- **Browse & sort reviews:** Filter by star rating or `Verified Only`, sort by **Most Helpful** or **Most Recent**, and paginate cleanly.
- **Helpfulness votes & Product Q&A:** Shoppers vote a review *"Helpful"* / *"Not Helpful"*, and ask or answer product questions.

**Non-functional requirements:**
- **Ultra-fast reads:** `< 80 ms` p99 for rating histograms; `< 150 ms` p99 for paginated review lists.
- **Extreme read-to-write ratio:** Roughly **200:1** reads to writes.
- **Spam & review-bomb defense:** Screen reviews for profanity, bot bursts, and fake reviews before publishing.
- **Eventual consistency on aggregates:** A new review taking 5–30 seconds to appear in the histogram after moderation is totally acceptable.

**Out of scope:** Order checkout flow, seller reputation scoring, image/video transcoding pipeline, and AI review summarization.

---

## Step 2 (E): Back-of-the-Envelope Math

Round numbers immediately reveal why pre-aggregation is mandatory:

- **Catalog & reviews:** 50 million products; 500 million existing reviews (top viral items have 1M–10M reviews!).
- **Review writes:** 1 million new/edited reviews/day ≈ **12 writes/sec** (peak Prime Day ≈ **100 writes/sec**).
- **Helpfulness votes & Q&A:** 20 million votes/day ≈ **230 writes/sec** (peak ≈ **1,000 writes/sec**).
- **Rating summary reads:** 3 billion product-page loads/day ≈ **35,000 QPS** (peak 3× ≈ **100,000 QPS**).
- **Storage:** 500M reviews × 2 KB ≈ **1 TB** total (growing ~730 GB/year). Photos live in S3 + CDN.
- **Histogram cache RAM:** 50M products × 64 bytes (`count_1..count_5`) = **3.2 GB RAM**—the entire catalog's star histograms fit inside **one Redis cluster**!

**Math takeaway:** Running `SELECT AVG(stars) FROM reviews WHERE product_id = ?` at 100,000 QPS across 10M-review products is instant death. Storing a tiny **64-byte histogram** per product turns a 10M-row scan into a **1 ms `O(1)` lookup**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST APIs

| Method & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/products/{pid}/reviews` | `{ stars: 1..5, title, body, media_ids[] }` | `202 { review_id, status: "PENDING_MODERATION" }` | Submit review (verified check + async moderation) |
| `GET /v1/products/{pid}/rating-summary` | None | `200 { avg, total, histogram: {1..5} }` | `O(1)` pre-aggregated star histogram |
| `GET /v1/products/{pid}/reviews` | `?sort=helpful&stars=5&verified=true&cursor=...` | `200 { reviews[], next_cursor }` | Filtered, keyset-paginated reviews |
| `POST /v1/reviews/{rid}/vote` | `{ helpful: true \| false }` | `200 { helpful_count, not_helpful_count }` | Cast helpfulness vote on a review |
| `POST /v1/products/{pid}/questions` | `{ body }` (`POST /v1/questions/{qid}/answers`) | `201 { question_id / answer_id }` | Submit product Q&A questions & answers |

### High-Level Architecture

```mermaid
flowchart LR
    C["Shopper Client"] --> GW["API Gateway"]
    GW --> RW["Review & Q&A Write Service"]
    GW --> RR["Review Read Service"]
    RW --> ORD["Order Verification Service"]
    RW --> DB[("Reviews & Q&A DB (Sharded by product_id)")]
    RW --> K1["Kafka (review.submitted)"]
    K1 --> MOD["Spam & Fake-Review Moderation Worker"]
    MOD --> DB
    MOD --> K2["Kafka (review.published / edited / deleted)"]
    K2 --> AGG["Histogram Aggregator Worker"]
    AGG --> DB
    AGG --> RD[("Redis Histogram + Top-Page Cache")]
    RR --> RD
    RR --> DB
```

**Write & moderation flow:** `Review Write Service` checks `Order Verification Service` for a `DELIVERED` order to stamp `is_verified_purchase`, saves the review as `PENDING_MODERATION` in Postgres, and emits `review.submitted`. `Moderation Worker` runs fast rules + ML spam scoring; approved reviews flip to `PUBLISHED` and emit `review.published`. `Histogram Aggregator Worker` increments `count_{stars}` atomically in Postgres and updates Redis. **Read flow:** `Review Read Service` serves 99% of rating summaries straight from Redis in `< 5 ms` and uses composite keyset cursors for review pagination.

### UML Design

#### Reviews & Q&A Domain Class Diagram

```mermaid
classDiagram
    class ReviewWriteService {
        -OrderVerificationClient orderClient
        -ReviewRepository repo
        -EventPublisher kafka
        +submitReview(userId, productId, stars, body) Review
        +editReview(userId, reviewId, newStars, newBody) Review
    }
    class ModerationWorker {
        -SpamRuleEngine rules
        -FakeReviewClassifier mlModel
        -ReviewRepository repo
        +onReviewSubmitted(event) ModerationDecision
    }
    class HistogramAggregator {
        -HistogramRepository histRepo
        -RedisClient redis
        +applyDelta(eventId, productId, oldStars, newStars) void
    }
    class ReviewReadService {
        -RedisClient redis
        -ReviewRepository repo
        +getRatingSummary(productId) RatingHistogram
        +listReviews(productId, sort, filters, cursor) ReviewPage
    }
    class RatingHistogram {
        +long productId
        +int count1
        +int count2
        +int count3
        +int count4
        +int count5
        +averageStars() float
        +totalReviews() int
    }
    ReviewWriteService --> ModerationWorker : triggers via Kafka
    ModerationWorker --> HistogramAggregator : emits delta on publish
    HistogramAggregator --> RatingHistogram : updates incrementally
    ReviewReadService --> RatingHistogram : reads O(1)
```

#### Review Moderation Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> PENDING_MODERATION : User submits review
    PENDING_MODERATION --> PUBLISHED : Passes rules & ML spam check
    PENDING_MODERATION --> QUARANTINED : Uncertain score / velocity spike
    PENDING_MODERATION --> REJECTED : Confirmed spam or profanity
    QUARANTINED --> PUBLISHED : Human moderator approves
    QUARANTINED --> REJECTED : Human moderator rejects
    PUBLISHED --> PENDING_MODERATION : User edits text/stars
    PUBLISHED --> DELETED : User or admin deletes (decrement histogram)
```

### Detailed Database & Storage Schema Design

Shard all review, histogram, and Q&A tables by **`product_id`** so every product's summary, paginated reviews, and Q&A stay on one shard with zero cross-shard queries.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    PRODUCT_RATING_SUMMARY ||--o{ REVIEWS : "summarizes"
    REVIEWS ||--o{ REVIEW_VOTES : "rated helpful by"
    PRODUCT_RATING_SUMMARY ||--o{ PRODUCT_QUESTIONS : "has Q&A"
    PRODUCT_QUESTIONS ||--o{ PRODUCT_ANSWERS : "answered by"

    PRODUCT_RATING_SUMMARY {
        bigint product_id PK
        int count_1
        int count_2
        int count_3
        int count_4
        int count_5
        int verified_count
        timestamp updated_at
    }
    REVIEWS {
        bigint review_id PK
        bigint product_id FK
        bigint user_id
        smallint stars
        varchar title
        text body
        boolean is_verified_purchase
        bigint order_item_id
        varchar status
        int helpful_count
        int not_helpful_count
        double wilson_score
        timestamp created_at
    }
    REVIEW_VOTES {
        bigint review_id PK
        bigint user_id PK
        boolean is_helpful
        timestamp created_at
    }
    PRODUCT_QUESTIONS {
        bigint question_id PK
        bigint product_id FK
        bigint user_id
        text body
        int answer_count
        timestamp created_at
    }
    PRODUCT_ANSWERS {
        bigint answer_id PK
        bigint question_id FK
        bigint user_id
        boolean is_seller_answer
        text body
        int upvote_count
        timestamp created_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `product_id`)

```sql
CREATE TABLE product_rating_summary (
    product_id     BIGINT      PRIMARY KEY,
    count_1        INTEGER     NOT NULL DEFAULT 0 CHECK (count_1 >= 0),
    count_2        INTEGER     NOT NULL DEFAULT 0 CHECK (count_2 >= 0),
    count_3        INTEGER     NOT NULL DEFAULT 0 CHECK (count_3 >= 0),
    count_4        INTEGER     NOT NULL DEFAULT 0 CHECK (count_4 >= 0),
    count_5        INTEGER     NOT NULL DEFAULT 0 CHECK (count_5 >= 0),
    verified_count INTEGER     NOT NULL DEFAULT 0 CHECK (verified_count >= 0),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reviews (
    review_id            BIGINT           PRIMARY KEY,
    product_id           BIGINT           NOT NULL,
    user_id              BIGINT           NOT NULL,
    stars                SMALLINT         NOT NULL CHECK (stars BETWEEN 1 AND 5),
    title                VARCHAR(160)     NOT NULL,
    body                 TEXT             NOT NULL,
    is_verified_purchase BOOLEAN          NOT NULL DEFAULT FALSE,
    order_item_id        BIGINT           NULL, -- Immutable proof of verified order
    status               VARCHAR(24)      NOT NULL DEFAULT 'PENDING_MODERATION',
    helpful_count        INTEGER          NOT NULL DEFAULT 0,
    not_helpful_count    INTEGER          NOT NULL DEFAULT 0,
    wilson_score         DOUBLE PRECISION NOT NULL DEFAULT 0.0,
    created_at           TIMESTAMPTZ      NOT NULL DEFAULT NOW(),
    -- Prevents duplicate review spamming by the same user on one product
    CONSTRAINT uq_one_review_per_user_product UNIQUE (product_id, user_id)
);

-- Powers "Most Helpful" keyset cursor pagination with zero OFFSET scans
CREATE INDEX idx_reviews_prod_helpful_cursor
    ON reviews (product_id, wilson_score DESC, review_id DESC)
    WHERE status = 'PUBLISHED';

-- Powers "Most Recent" & star-filtered browsing
CREATE INDEX idx_reviews_prod_stars_recent
    ON reviews (product_id, stars, review_id DESC)
    WHERE status = 'PUBLISHED';

CREATE TABLE review_votes (
    review_id  BIGINT      NOT NULL REFERENCES reviews(review_id),
    user_id    BIGINT      NOT NULL,
    is_helpful BOOLEAN     NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (review_id, user_id)
);

CREATE TABLE product_questions (
    question_id  BIGINT      PRIMARY KEY,
    product_id   BIGINT      NOT NULL,
    user_id      BIGINT      NOT NULL,
    body         TEXT        NOT NULL,
    answer_count INTEGER     NOT NULL DEFAULT 0,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE product_answers (
    answer_id        BIGINT      PRIMARY KEY,
    question_id      BIGINT      NOT NULL REFERENCES product_questions(question_id),
    user_id          BIGINT      NOT NULL,
    is_seller_answer BOOLEAN     NOT NULL DEFAULT FALSE,
    body             TEXT        NOT NULL,
    upvote_count     INTEGER     NOT NULL DEFAULT 0,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### Redis Key Schema (O(1) Histograms & Hot Review Pages)

| Purpose | Redis Key Pattern | Data Type | TTL | Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| **Star Histogram** | `rating_hist:{product_id}` | `HASH` (`c1..c5`, `ver`) | `24h` | Serves 100K QPS product-page star badges in `< 1 ms`; only 3.2 GB for 50M products |
| **Top Reviews Page 1** | `reviews:p1:{pid}:{sort}` | `STRING` (JSON top 10) | `60s` | Absorbs 90%+ of shopper reads (most users only read page 1!) |
| **Burst Fraud Counter** | `rev_burst:{product_id}` | `STRING` (1-hr counter) | `1h` | Detects sudden review-bombing spikes and triggers auto-quarantine |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Pre-Aggregated Star-Rating Histograms (No `AVG(*)` Scans!)

Never compute `SELECT AVG(stars), COUNT(*) FROM reviews WHERE product_id = ?` on the read path. Even with an index, scanning 10 million rows on a viral product takes seconds.

Instead, maintain `count_1..count_5` in `product_rating_summary` incrementally via Kafka:
- **On `PUBLISHED` (`5★`):** `SET count_5 = count_5 + 1`.
- **On `EDITED` (`2★ → 4★`):** `SET count_2 = count_2 - 1, count_4 = count_4 + 1` in one atomic update.
- **On `DELETED` (`5★`):** `SET count_5 = count_5 - 1`.
- **Idempotency & Drift Protection:** Track processed `event_id`s so Kafka replays never double-count, and run a weekly low-priority batch reconciliation job to guarantee 100% exact totals. On read, compute `avg = (1*c1 + 2*c2 + 3*c3 + 4*c4 + 5*c5) / total` in nanoseconds!

### 2. Verified-Purchase Checks

Shoppers trust **"Verified Purchase"** badges far more than anonymous reviews. When a user submits a review:
- `Review Write Service` calls an internal `Order Verification Service` (backed by a read-optimized index on `(user_id, product_id, status='DELIVERED')`, or a replicated order-item ledger).
- If a delivered order exists, stamp `is_verified_purchase = TRUE` and store the immutable `order_item_id` on the review. That way, even if old order records are archived years later, the badge stays permanently verifiable.
- **Degraded mode:** If the Order service is briefly unreachable, save the review as `PENDING_MODERATION` and verify asynchronously inside the worker before publishing—never fail the customer's submission!

### 3. Async Spam & Fake-Review Moderation Pipeline

Fake reviews and coordinated 1-star review bombs destroy marketplace trust. Keep heavy moderation **off the synchronous write path** using a 3-layer async Kafka pipeline:
1. **Fast deterministic rules (`< 5 ms`):** Block banned URLs, profanity, duplicate copy-pasted text hashes, and brand-new unverified accounts.
2. **Velocity / review-bomb detector:** If a product suddenly gets 50× its normal hourly unverified review rate (`rev_burst:{product_id}`), automatically shift incoming reviews to `QUARANTINED` (or temporarily restrict to `Verified Purchase` only).
3. **ML fake-review classifier:** Scores reviewer graph signals (burst IP clusters, review-farm co-occurrence) into three buckets: **Auto-Publish** (`score < 0.2`), **Human Queue** (`0.2–0.8`), or **Auto-Reject** (`> 0.8`).

### 4. Sorting by "Most Helpful" (Wilson Lower Bound) & Keyset Cursor Pagination

Sorting by `helpful_count - not_helpful_count` favors old reviews from 2019 forever; sorting by raw percentage `helpful / total` puts a `1 helpful / 0 unhelpful` (100%) review above a detailed `190 / 200` (95%) review.

Use the **Wilson Score Lower Bound** (95% confidence) stored in `wilson_score`—recomputed whenever helpfulness votes flush. To paginate cleanly with zero duplicate rows and zero `OFFSET` scans, use a **composite keyset cursor** `(last_wilson_score, last_review_id)`:

```sql
SELECT review_id, stars, title, body, wilson_score
FROM reviews
WHERE product_id = $1 AND status = 'PUBLISHED'
  AND (wilson_score, review_id) < ($2, $3)
ORDER BY wilson_score DESC, review_id DESC
LIMIT 20;
```

Because `review_id` breaks any tie in `wilson_score`, the composite index `idx_reviews_prod_helpful_cursor` jumps straight to the exact row in `O(log N)`.

---

## Easy way to remember this

Think of **5 labeled coin jars on a store counter** (`1★` through `5★`). Instead of emptying and recounting a million receipts every time a customer walks in, a clerk drops one coin in the right jar whenever a vetted review passes inspection—and pins the most genuinely helpful reviews to the top of the board.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Incremental Star-Rating Histogram Aggregator (Publish, Edit, Delete & Idempotent Dedup)

```python
from collections import defaultdict


class StarHistogramAggregator:
    def __init__(self):
        # product_id -> {1:0, 2:0, 3:0, 4:0, 5:0}
        self.hist = defaultdict(lambda: {s: 0 for s in range(1, 6)})
        self.processed_events = set()

    def apply_event(self, event_id, product_id, action, old_stars=None, new_stars=None):
        if event_id in self.processed_events:
            return False  # Idempotent Kafka replay guard!
        h = self.hist[product_id]
        if action == "PUBLISH":
            h[new_stars] += 1
        elif action == "EDIT":
            h[old_stars] -= 1
            h[new_stars] += 1
        elif action == "DELETE":
            h[old_stars] -= 1
        self.processed_events.add(event_id)
        return True

    def get_summary(self, product_id):
        h = self.hist[product_id]
        total = sum(h.values())
        avg = round(sum(s * c for s, c in h.items()) / total, 2) if total else 0.0
        return {"total": total, "avg": avg, "histogram": dict(h)}


agg = StarHistogramAggregator()
agg.apply_event("e1", "sku_99", "PUBLISH", new_stars=5)
agg.apply_event("e1", "sku_99", "PUBLISH", new_stars=5)  # Duplicate Kafka replay!
agg.apply_event("e2", "sku_99", "PUBLISH", new_stars=2)
agg.apply_event("e3", "sku_99", "PUBLISH", new_stars=5)
agg.apply_event("e4", "sku_99", "EDIT", old_stars=2, new_stars=4)   # Customer updates 2* -> 4*
agg.apply_event("e5", "sku_99", "DELETE", old_stars=5)              # One 5* deleted

summary = agg.get_summary("sku_99")
assert summary == {"total": 2, "avg": 4.5, "histogram": {1: 0, 2: 0, 3: 0, 4: 1, 5: 1}}
print("Lab A PASS: Incremental O(1) histogram =", summary)
```

### Lab B: Async Spam/Velocity Moderation Pipeline & Wilson Keyset Cursor Paginator

```python
import math
from collections import defaultdict


def wilson_lower_bound(pos, neg, z=1.96):
    n = pos + neg
    if n == 0:
        return 0.0
    p = pos / n
    num = p + (z * z) / (2 * n) - z * math.sqrt((p * (1 - p) + (z * z) / (4 * n)) / n)
    return round(num / (1 + (z * z) / n), 6)


class ReviewModerationAndReader:
    def __init__(self, burst_limit=2):
        self.burst_limit = burst_limit
        self.unverified_burst = defaultdict(int)
        self.published = []

    def moderate(self, review):
        text = review["body"].lower()
        if "http://" in text or "free money" in text:
            return "REJECTED"
        if not review["verified"]:
            self.unverified_burst[review["pid"]] += 1
            if self.unverified_burst[review["pid"]] > self.burst_limit:
                return "QUARANTINED"
        review["wilson"] = wilson_lower_bound(review["up"], review["down"])
        self.published.append(review)
        return "PUBLISHED"

    def page_most_helpful(self, pid, cursor=None, limit=2):
        rows = [r for r in self.published if r["pid"] == pid]
        rows.sort(key=lambda r: (r["wilson"], r["id"]), reverse=True)
        if cursor is not None:
            rows = [r for r in rows if (r["wilson"], r["id"]) < cursor]
        page = rows[:limit]
        next_cursor = (page[-1]["wilson"], page[-1]["id"]) if len(rows) > limit else None
        return page, next_cursor


svc = ReviewModerationAndReader(burst_limit=1)
assert svc.moderate({"id": 1, "pid": "p1", "verified": True,  "body": "Great build!", "up": 95, "down": 5}) == "PUBLISHED"
assert svc.moderate({"id": 2, "pid": "p1", "verified": True,  "body": "Nice item",    "up": 1,  "down": 0}) == "PUBLISHED"
assert svc.moderate({"id": 3, "pid": "p1", "verified": False, "body": "Okay",         "up": 20, "down": 2}) == "PUBLISHED"
assert svc.moderate({"id": 4, "pid": "p1", "verified": False, "body": "Review bomb!", "up": 0,  "down": 0}) == "QUARANTINED"
assert svc.moderate({"id": 5, "pid": "p1", "verified": False, "body": "Click http://spam", "up": 0, "down": 0}) == "REJECTED"

p1, cur = svc.page_most_helpful("p1", cursor=None, limit=2)
p2, cur2 = svc.page_most_helpful("p1", cursor=cur, limit=2)
assert [r["id"] for r in p1] == [1, 3]  # 95/100 beats 20/22 beats 1/1!
assert [r["id"] for r in p2] == [2] and cur2 is None
print("Lab B PASS: Moderation filtered spam/bomb | Keyset pages =", [r["id"] for r in p1], [r["id"] for r in p2])
```

### 3 quick variations to try

1. **Weighted verified-purchase average:** Compute a second histogram using only `is_verified_purchase = True` reviews and compare the average during a fake-review attack.
2. **Product variant roll-up:** Link child SKUs (`Red Shirt M`, `Blue Shirt L`) to a `parent_product_id` so all color/size variants share one aggregated rating histogram.
3. **Q&A seller-answer pinning:** Sort `product_answers` by `(is_seller_answer DESC, upvote_count DESC)` so official brand replies always appear at the top.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a shopper buys a red shirt (SKU A) and a blue shirt (SKU B)—should their reviews share the same rating summary?**  
   Yes! Group variants under a canonical `parent_product_id` (called an ASIN family at Amazon). Store both `parent_product_id` and `sku_id` on each review so the product page shows the unified histogram while letting shoppers filter *"Show reviews for Blue / Large only"*.

2. **How do you show a user their own review right after submitting if moderation takes 15 seconds?**  
   Return `202 Accepted` with `status: "PENDING_MODERATION"` and show the user a private banner (*"Thanks! Your review is being verified and will appear shortly"*) fetched from their own user-scoped pending list—without exposing unmoderated text to other shoppers.

3. **If a Kafka consumer crashes mid-batch, could `count_5` drift from the true review count?**  
   Record processed `event_id`s inside the same Postgres transaction as the `product_rating_summary` update (idempotent consumer pattern). In addition, run an automated nightly/weekly reconciliation job on read replicas to fix any rare drift.

4. **How do you stop a coordinated botnet from downvoting a negative review into oblivion?**  
   Enforce one helpfulness vote per `(review_id, user_id)`, rate-limit votes per IP/account, require an account age or purchase history to cast `"Not Helpful"` votes, and discount suspicious burst votes in the async Wilson score recalculation.

5. **How do you support full-text search inside a product's 50,000 reviews (e.g., searching *"battery life"*)?**  
   Mirror `PUBLISHED` reviews from Kafka into an **Elasticsearch index** partitioned by `product_id`. Product pages still read histograms and standard sorts from Redis/Postgres, while keyword search inside reviews routes to Elasticsearch.

---

## 30-second chapter cheat sheet

- **O(1) ratings:** Never run `AVG(*)` on 10M rows—pre-aggregate **`count_1..count_5` histograms** incrementally via Kafka and cache all 50M products in ~3.2 GB of Redis.
- **Trust & authenticity:** Stamp **`is_verified_purchase` + `order_item_id`** against the Orders service, and enforce `UNIQUE (product_id, user_id)` to block duplicate reviews.
- **Anti-spam:** Route every submission through an **async Kafka moderation pipeline** (fast rules + burst velocity quarantine + ML fake-review classifier) before publishing.
- **Smart ranking & scrolling:** Rank **"Most Helpful"** with **Wilson Lower Bound** and paginate with composite **`(wilson_score, review_id)` keyset cursors**—zero `OFFSET` scans, zero duplicates.

**Next chapter — Practice 37 — Design a Video Conferencing & Live Webinar Platform (Zoom / Google Meet).**

---

## Technical References

- [Evan Miller: How Not To Sort By Average Rating (Wilson Score)](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html)
- [Use The Index, Luke: Keyset Pagination (The Seek Method)](https://use-the-index-luke.com/no-offset)
- [PostgreSQL Documentation: Partial & Multi-Column Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [Apache Kafka Documentation: Event-Driven Stream Processing](https://kafka.apache.org/documentation/streams/)
- [Redis Documentation: Hashes for Compact Object Storage](https://redis.io/docs/latest/develop/data-types/hashes/)
