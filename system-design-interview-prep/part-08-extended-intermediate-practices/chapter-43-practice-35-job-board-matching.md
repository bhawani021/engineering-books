# Chapter 43 — Practice 35 — Design a Job Board & Candidate Matching Platform (LinkedIn Jobs)

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 43 of 60 · Practice 35 of 50 (Level 2 — Intermediate) · Previously: Digital Wallet & Peer-to-Peer Transfer Service · Now: Job Board & Candidate Matching Platform · Next: Product Review, Ratings & Q&A System  
> **One-sentence big idea:** Pair **Elasticsearch multi-facet search** with a **two-stage candidate matcher** (fast skill recall → relevance ranker), **idempotent 1-click apply + ATS webhooks**, and a **Percolator reverse-index** for real-time job alerts.

---

## Step 1 (R): Clarifying Requirements

A job marketplace has two distinct sides—recruiters and candidates—plus external Applicant Tracking Systems (ATS). Clarify scope right away.

**Functional requirements:**
- **Manage jobs:** Recruiters can post, edit, pause, or close job listings with skills, salary band, and remote/location tags.
- **Multi-facet job search:** Candidates filter jobs by keyword, skills, salary range, work mode (`REMOTE`, `HYBRID`, `ONSITE`), and location radius.
- **Personalized job matching:** Show a ranked **"Jobs for You"** feed matched to a candidate's skills, seniority, and target pay.
- **1-click apply & ATS delivery:** Candidates apply once with their profile; applications are forwarded reliably to the company's ATS webhook (Greenhouse, Lever, Workday).
- **Real-time "Saved Search" alerts:** Candidates save filters (e.g., *"Staff Backend, Remote, ≥ \$180K"*) and receive instant alerts when matching jobs are posted.

**Non-functional requirements:**
- **Fast search & feed:** `< 200 ms` p99 for multi-facet search and recommendations.
- **Near-real-time freshness:** Newly posted or closed jobs reflect in search within `< 5 seconds`.
- **Zero duplicate applications:** Double-clicking **Easy Apply** must never submit twice.
- **Reliable ATS delivery:** External ATS outages must never lose an application (`at-least-once` delivery with retries + DLQ).

**Out of scope:** Recruiter InMail messaging, video interviews, resume PDF OCR parsing, and sponsored ad bidding auctions.

---

## Step 2 (E): Back-of-the-Envelope Math

Keep the numbers round so every storage and indexing choice follows naturally:

- **Users & catalog:** 50 million active job seekers; 20 million currently open jobs.
- **Job writes:** 500,000 new or updated jobs/day ≈ **6 writes/sec** (peak bulk ATS sync ≈ **50 writes/sec**).
- **Search & feed reads:** 100 million searches/day ≈ **1,150 QPS** (peak Monday morning 4× ≈ **4,500 QPS**).
- **Applications:** 10 million applications/day ≈ **115 TPS** (peak ≈ **500 TPS**).
- **Saved-search alerts:** 5 million active saved-search rules across candidates.
- **Storage:** 20M open jobs × 4 KB = **80 GB** in Postgres (~200 GB in Elasticsearch with inverted indexes and replicas across ~10 shards).

**Math takeaway:** Search is read-heavy with complex multi-field filters (impossible for plain SQL `LIKE`), and running **5 million saved-search queries** every minute would melt the cluster—so we flip the problem with **reverse-matching (Percolator)**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST APIs

| Method & Endpoint | Request / Params | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/jobs` | `{ company_id, title, skills[], min_sal, max_sal, mode, geo }` | `201 { job_id, status: "OPEN" }` | Publish a new job listing |
| `GET /v1/jobs/search` | `?q=backend&skills=go,k8s&min_sal=150000&mode=REMOTE` | `200 { jobs[], facets{}, next_cursor }` | Multi-facet filtered job search |
| `GET /v1/recommendations/jobs` | Auth header, `?limit=20` | `200 { ranked_jobs[] }` | Two-stage personalized candidate matching |
| `POST /v1/jobs/{job_id}/apply` | `Idempotency-Key: uuid`, `{ resume_id }` | `201 { application_id, status }` | Idempotent 1-click job application |
| `POST /v1/saved-searches` | `{ query_dsl, notify_channel }` | `201 { saved_search_id }` | Register a real-time job alert query |

### High-Level Architecture

```mermaid
flowchart LR
    C["Candidate / Recruiter"] --> GW["API Gateway"]
    GW --> JS["Job Service"]
    GW --> SS["Search & Match Service"]
    GW --> AS["Application Service"]
    JS --> PG[("Jobs & Apps DB (PG)")]
    AS --> PG
    PG --> CDC["Outbox / CDC Relay"]
    CDC --> K["Kafka (job.events / app.events)"]
    K --> IDX["ES Indexer"]
    IDX --> ES[("Elasticsearch (jobs + percolator)")]
    K --> ALW["Alert Percolator Worker"]
    ALW --> ES
    ALW --> NOTIF["Notification Service"]
    K --> ATS["ATS Webhook Worker"]
    ATS --> EXT["External ATS (Greenhouse/Lever)"]
    SS --> ES
    SS --> ML["Stage-2 Ranking Model"]
```

**Job publish flow:** `Job Service` saves the job in Postgres with an outbox event. Kafka delivers `JobPosted` to two consumers: `ES Indexer` updates the `jobs_v1` search index within seconds, and `Alert Percolator Worker` runs that single new job document against the `saved_search_percolator` index to find every matching alert instantly. **Apply flow:** `Application Service` enforces `UNIQUE (job_id, candidate_id)`, commits the application + outbox row atomically, and `ATS Webhook Worker` delivers signed webhooks with exponential backoff and circuit breaking.

### UML Design

#### Job Board Domain & Service Class Diagram

```mermaid
classDiagram
    class JobService {
        -JobRepository repo
        -OutboxPublisher outbox
        +createJob(recruiterId, spec) Job
        +closeJob(jobId) void
    }
    class SearchAndMatchService {
        -ElasticsearchClient es
        -CandidateProfileCache profiles
        -RankerClient ranker
        +searchJobs(filters, cursor) SearchResponse
        +recommendJobs(candidateId, limit) List
    }
    class ApplicationService {
        -ApplicationRepository repo
        -OutboxPublisher outbox
        +applyOneClick(idemKey, jobId, candidateId, resumeId) Application
    }
    class AlertPercolatorWorker {
        -ElasticsearchClient es
        -NotificationClient notifier
        +onJobPosted(jobDoc) void
    }
    class AtsWebhookWorker {
        -HttpClient http
        -CircuitBreaker perTenantBreaker
        -DeadLetterQueue dlq
        +deliverApplication(appEvent) void
    }
    class Job {
        +long jobId
        +long companyId
        +string title
        +List skills
        +int minSalary
        +int maxSalary
        +string workMode
        +string status
    }
    JobService --> Job : manages
    SearchAndMatchService --> Job : recalls & ranks
    AlertPercolatorWorker --> Job : reverse-matches
    ApplicationService --> AtsWebhookWorker : triggers via Kafka
```

#### Critical Path Sequence Diagram (Job Published → Search Index + Percolator Alert Fan-Out)

```mermaid
sequenceDiagram
    participant R as Recruiter
    participant JS as JobService
    participant PG as Postgres + Outbox
    participant K as Kafka
    participant IDX as ES Indexer
    participant ALW as AlertPercolatorWorker
    participant ES as Elasticsearch
    participant N as Notification Service

    R->>JS: POST /v1/jobs (Staff Go Engineer, Remote, $200k)
    JS->>PG: BEGIN TX: INSERT jobs + INSERT outbox(JobPosted) -> COMMIT
    JS-->>R: 201 Created { job_id: 771 }
    PG--)K: Publish JobPosted(771)
    par Search Indexing
        K->>IDX: Consume JobPosted(771)
        IDX->>ES: PUT /jobs_v1/_doc/771
    and Reverse-Matching Saved Searches
        K->>ALW: Consume JobPosted(771)
        ALW->>ES: POST /saved_searches/_search { percolate: { document: job_771 } }
        ES-->>ALW: Matched 142 saved_search_ids (candidate_ids)
        ALW->>N: Enqueue batched email/push alerts for 142 candidates
    end
```

### Detailed Database & Storage Schema Design

Postgres is the **system of record** for jobs, applications, and ATS delivery state. Elasticsearch powers **multi-facet search, Stage-1 matching recall, and Percolator reverse-matching**.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    COMPANIES ||--o{ JOBS : "posts"
    JOBS ||--o{ APPLICATIONS : "receives"
    CANDIDATES ||--o{ APPLICATIONS : "submits"
    CANDIDATES ||--o{ SAVED_SEARCHES : "defines"
    APPLICATIONS ||--o{ ATS_WEBHOOK_DELIVERIES : "dispatches"

    COMPANIES {
        bigint company_id PK
        varchar name
        varchar ats_webhook_url
        varchar ats_signing_secret_ref
    }
    JOBS {
        bigint job_id PK
        bigint company_id FK
        varchar title
        text[] skills
        int min_salary_usd
        int max_salary_usd
        varchar work_mode
        varchar location_code
        varchar status
        timestamp published_at
    }
    CANDIDATES {
        bigint candidate_id PK
        text[] skills
        int years_exp
        int target_salary_usd
        varchar preferred_mode
    }
    APPLICATIONS {
        bigint application_id PK
        bigint job_id FK
        bigint candidate_id FK
        varchar idempotency_key UK
        bigint resume_id
        varchar status
        timestamp applied_at
    }
    SAVED_SEARCHES {
        bigint saved_search_id PK
        bigint candidate_id FK
        jsonb query_dsl
        varchar frequency
        boolean is_active
    }
    ATS_WEBHOOK_DELIVERIES {
        bigint delivery_id PK
        bigint application_id FK
        int attempt_count
        varchar status
        int last_http_code
        timestamp next_retry_at
    }
```

#### Relational SQL DDL (PostgreSQL)

```sql
CREATE TABLE jobs (
    job_id         BIGINT       PRIMARY KEY,
    company_id     BIGINT       NOT NULL,
    title          VARCHAR(160) NOT NULL,
    skills         TEXT[]       NOT NULL DEFAULT '{}',
    min_salary_usd INTEGER      NOT NULL CHECK (min_salary_usd >= 0),
    max_salary_usd INTEGER      NOT NULL CHECK (max_salary_usd >= min_salary_usd),
    work_mode      VARCHAR(16)  NOT NULL CHECK (work_mode IN ('REMOTE', 'HYBRID', 'ONSITE')),
    location_code  VARCHAR(32)  NOT NULL,
    status         VARCHAR(16)  NOT NULL DEFAULT 'OPEN', -- OPEN, PAUSED, CLOSED
    published_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_jobs_company_status ON jobs (company_id, status, published_at DESC);

CREATE TABLE applications (
    application_id  BIGINT      PRIMARY KEY,
    job_id          BIGINT      NOT NULL REFERENCES jobs(job_id),
    candidate_id    BIGINT      NOT NULL,
    idempotency_key VARCHAR(64) NOT NULL UNIQUE,
    resume_id       BIGINT      NOT NULL,
    status          VARCHAR(24) NOT NULL DEFAULT 'SUBMITTED', -- SUBMITTED, DELIVERED_ATS, FAILED_ATS
    applied_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    -- Hard database guarantee: a candidate can apply to a job at most ONCE
    CONSTRAINT uq_one_application_per_job UNIQUE (job_id, candidate_id)
);

CREATE INDEX idx_apps_candidate_recent ON applications (candidate_id, applied_at DESC);

CREATE TABLE ats_webhook_deliveries (
    delivery_id    BIGINT      PRIMARY KEY,
    application_id BIGINT      NOT NULL REFERENCES applications(application_id),
    attempt_count  SMALLINT    NOT NULL DEFAULT 0,
    status         VARCHAR(16) NOT NULL DEFAULT 'PENDING', -- PENDING, DELIVERED, DLQ
    last_http_code SMALLINT    NULL,
    next_retry_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### Elasticsearch Index & Redis Key Schema

| Store & Index / Key | Fields / Structure | Sharding / TTL | Purpose |
| :--- | :--- | :--- | :--- |
| **ES `jobs_v1`** | `title` (`text`+BM25), `skills` (`keyword`), `min_salary`/`max_salary` (`integer` BKD tree), `geo` (`geo_point`), `work_mode` (`keyword`), `title_vec` (`dense_vector`) | 12 shards by `job_id`, refresh `1s` | Sub-200 ms multi-facet search, geo radius, and Stage-1 skill recall |
| **ES `saved_searches_v1`** | `saved_search_id`, `candidate_id`, `query` (`percolator` field type) + same mapped fields as `jobs_v1` | 8 shards by `saved_search_id` | Reverse-matches each newly published job against 5M saved rules in `< 50 ms` |
| **Redis `job_recs:{cid}`** | Cached top-100 ranked `job_id`s (`LIST` / JSON) | TTL `15m` | Avoids re-running Stage-2 ML ranking on every page scroll |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Multi-Facet Job Search (Elasticsearch)

When a user searches `"backend engineer" + skills:[go, kafka] + salary >= 160K + REMOTE`, Elasticsearch combines three specialized structures in one query:
- **Inverted index** matches text tokens (`title`) and exact skill tags (`keyword`) in `O(1)` term lookups.
- **BKD trees** slice numeric ranges (`max_salary >= 160000`) and geo bounding boxes (`distance <= 25 miles`).
- **Facet aggregations (`terms` + `range`)** compute sidebar counts (*Remote: 1,420 · Hybrid: 610 · \$150K+: 980*) in the same round-trip, cached in Elasticsearch's filter bitset cache.

### 2. Two-Stage Candidate-to-Job Matching

Scoring all 20 million open jobs with a neural model for every candidate is impossible in 200 ms. Split matching into **two fast stages**:

```mermaid
flowchart LR
    P["Candidate Profile (Skills, Pay, Geo)"] --> S1["Stage 1: Fast Recall (ES Skill + Mode + Salary Filter)"]
    S1 -->|"20M -> 200 candidates (<25 ms)"| S2["Stage 2: Fine Ranker (Skill Overlap + Embedding + Recency)"]
    S2 -->|"Top 20 ranked (<40 ms)"| UI["Jobs for You Feed"]
```

- **Stage 1 (Candidate Generation / Recall):** Query Elasticsearch with the candidate's top skills (`should` clauses, minimum 2 matches), open status, work mode, and salary overlap. This narrows **20,000,000 jobs → ~200 strong candidates** in `< 25 ms`.
- **Stage 2 (Fine Ranking):** Score those 200 jobs using weighted features: **skill Jaccard/overlap**, **salary fit**, **profile-to-job embedding cosine similarity**, **application likelihood**, and **freshness decay** (newer jobs get a boost because recruiters reply faster).

### 3. Idempotent 1-Click Applications & Reliable ATS Webhook Delivery

When a candidate clicks **Easy Apply**, two failures happen constantly in production: (1) shaky mobile networks retry the `POST`, and (2) an employer's third-party ATS endpoint returns `503` or times out for 30 minutes.
- **Zero duplicates:** Enforce both `UNIQUE (idempotency_key)` and `UNIQUE (job_id, candidate_id)` in Postgres. Retries return the existing `200/201` receipt cleanly.
- **Reliable ATS webhooks:** Never call the employer's ATS synchronously inside the candidate's HTTP request! Commit the application + outbox event in Postgres first (instant `< 80 ms` UX). `ATS Webhook Worker` consumes from Kafka, signs the payload with **HMAC-SHA256** (`X-Signature` header) plus `application_id` for ATS-side dedup, and retries with **exponential backoff + jitter** (`1m → 5m → 30m → 2h`).
- **Per-tenant circuit breaker:** If one company's Workday endpoint goes down, trip only *that company's* breaker and park its events in a retry topic so it never clogs webhook threads for healthy employers.

### 4. Real-Time "Saved Search" Alerts via Reverse-Matching (Percolator Pattern)

| Approach | How It Works | Cost at 5M Alerts & 500K New Jobs/Day | Verdict |
| :--- | :--- | :--- | :--- |
| **Polling / Cron Queries** | Run all 5M saved searches every 5 minutes | `5M × 288 = 1.44 billion` ES queries/day! | Melts cluster |
| **Percolator (Reverse-Match)** | Store the 5M *queries* as documents; run each new *job* against them once | **500K percolate calls/day (~6 QPS!)** | **2,800× cheaper & real-time** |

When a user saves *"Go + Remote + ≥ \$180K"*, we store that filter query in the `saved_searches_v1` **Percolator index**. When a new job arrives, Elasticsearch inspects the job's terms (`go`, `remote`, `200000`), looks up only the stored queries whose indexed terms match, and returns the exact list of `candidate_id`s to notify in under 50 ms!

---

## Easy way to remember this

Think of a **smart recruitment agency**: search uses a **color-coded filing cabinet** (Elasticsearch facets), matching uses a **quick shortlist followed by a deep interview** (2-stage recall → rank), applying drops a **certified courier envelope** (idempotent DB + async ATS retries), and job alerts flip the mailbox upside down—**every new job card finds the subscribers waiting for it** (Percolator).

---

## Hands-On Labs

Both labs use only Python 3's standard library.

### Lab A: Two-Stage Candidate-to-Job Matcher (Inverted Skill Recall → Weighted Ranker)

```python
import math
from collections import defaultdict


def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb) if na and nb else 0.0


class TwoStageJobMatcher:
    def __init__(self):
        self.jobs = {}
        self.skill_index = defaultdict(set)  # inverted index: skill -> {job_ids}

    def index_job(self, job):
        self.jobs[job["id"]] = job
        for s in job["skills"]:
            self.skill_index[s.lower()].add(job["id"])

    def recommend(self, candidate, top_k=2):
        # Stage 1: Fast Recall via inverted skill index + mode/salary filter
        candidate_skills = {s.lower() for s in candidate["skills"]}
        recalled_ids = set()
        for s in candidate_skills:
            recalled_ids.update(self.skill_index.get(s, set()))

        filtered = [
            self.jobs[jid] for jid in recalled_ids
            if self.jobs[jid]["mode"] == candidate["mode"]
            and self.jobs[jid]["max_sal"] >= candidate["target_sal"]
        ]

        # Stage 2: Fine Ranking (skill overlap + embedding cosine + recency)
        scored = []
        for job in filtered:
            js = {s.lower() for s in job["skills"]}
            overlap = len(candidate_skills & js) / len(candidate_skills | js)
            emb_sim = cosine(candidate["vec"], job["vec"])
            recency = 1.0 / (1.0 + job["age_days"] * 0.1)
            score = 0.45 * overlap + 0.40 * emb_sim + 0.15 * recency
            scored.append((round(score, 4), job["id"], job["title"]))

        scored.sort(reverse=True)
        return scored[:top_k]


matcher = TwoStageJobMatcher()
matcher.index_job({"id": "j1", "title": "Go Distributed Systems", "skills": ["go", "kafka", "sql"], "mode": "REMOTE", "max_sal": 210_000, "age_days": 1, "vec": [0.9, 0.8, 0.1]})
matcher.index_job({"id": "j2", "title": "Frontend React Eng", "skills": ["react", "css"], "mode": "REMOTE", "max_sal": 190_000, "age_days": 0, "vec": [0.1, 0.1, 0.9]})
matcher.index_job({"id": "j3", "title": "Backend Go (Onsite)", "skills": ["go", "kafka"], "mode": "ONSITE", "max_sal": 220_000, "age_days": 0, "vec": [0.9, 0.9, 0.0]})
matcher.index_job({"id": "j4", "title": "Older Go API Role", "skills": ["go", "sql"], "mode": "REMOTE", "max_sal": 185_000, "age_days": 14, "vec": [0.7, 0.5, 0.2]})

alice = {"skills": ["go", "kafka", "sql"], "mode": "REMOTE", "target_sal": 180_000, "vec": [0.9, 0.85, 0.1]}
top = matcher.recommend(alice, top_k=2)
assert [jid for _, jid, _ in top] == ["j1", "j4"]
print("Lab A PASS: Two-stage top matches =", top)
```

### Lab B: Percolator Reverse-Matching Alerts + Idempotent 1-Click Apply & ATS Retries

```python
from collections import defaultdict


class PercolatorAlertEngine:
    def __init__(self):
        self.rules = {}                      # rule_id -> rule dict
        self.skill_to_rules = defaultdict(set)  # reverse index: skill -> rule_ids

    def register_saved_search(self, rule_id, candidate_id, req_skills, mode, min_sal):
        rule = {
            "candidate_id": candidate_id,
            "skills": {s.lower() for s in req_skills},
            "mode": mode, "min_sal": min_sal,
        }
        self.rules[rule_id] = rule
        for s in rule["skills"]:
            self.skill_to_rules[s].add(rule_id)

    def percolate_new_job(self, job):
        job_skills = {s.lower() for s in job["skills"]}
        candidate_rules = set()
        for s in job_skills:
            candidate_rules.update(self.skill_to_rules.get(s, set()))

        matched_users = []
        for rid in candidate_rules:
            r = self.rules[rid]
            if r["skills"].issubset(job_skills) and r["mode"] == job["mode"] and job["max_sal"] >= r["min_sal"]:
                matched_users.append(r["candidate_id"])
        return sorted(matched_users)


class ApplicationAndAtsDispatcher:
    def __init__(self):
        self.apps = {}           # (job_id, candidate_id) -> app dict
        self.queue = []          # pending ATS webhook jobs
        self.delivered = []

    def apply_one_click(self, job_id, candidate_id):
        key = (job_id, candidate_id)
        if key in self.apps:
            return self.apps[key], False  # Idempotent duplicate!
        app = {"app_id": f"app_{len(self.apps)+1}", "job_id": job_id, "cand": candidate_id, "attempts": 0}
        self.apps[key] = app
        self.queue.append(app)
        return app, True

    def flush_webhooks(self, flaky_until_attempt=2):
        while self.queue:
            app = self.queue.pop(0)
            app["attempts"] += 1
            if app["attempts"] < flaky_until_attempt:
                self.queue.append(app)  # Backoff retry
            else:
                self.delivered.append(app["app_id"])


perc = PercolatorAlertEngine()
perc.register_saved_search("r1", "u_alice", ["go", "kafka"], "REMOTE", 180_000)
perc.register_saved_search("r2", "u_bob", ["go"], "REMOTE", 250_000)      # Salary too high
perc.register_saved_search("r3", "u_carol", ["python"], "REMOTE", 150_000)

alerts = perc.percolate_new_job({"skills": ["go", "kafka", "postgres"], "mode": "REMOTE", "max_sal": 200_000})
assert alerts == ["u_alice"]

disp = ApplicationAndAtsDispatcher()
a1, created1 = disp.apply_one_click("j1", "u_alice")
a2, created2 = disp.apply_one_click("j1", "u_alice")  # Double-click retry
assert created1 is True and created2 is False and a1["app_id"] == a2["app_id"]

disp.flush_webhooks(flaky_until_attempt=3)
assert disp.delivered == ["app_1"] and a1["attempts"] == 3
print("Lab B PASS: Percolator matched", alerts, "| Idempotent apply delivered after 3 ATS attempts")
```

### 3 quick variations to try

1. **Digest frequency batching:** Group Percolator matches into `INSTANT` (push immediately) vs. `DAILY_DIGEST` (append to a Redis set and send one 8 AM email).
2. **Closed-job filtering:** Add a `status` check so paused/closed jobs are removed from Elasticsearch within seconds and rejected at `apply_one_click`.
3. **ATS circuit breaker:** Track consecutive failures per `company_id`; after 5 failures, skip immediate retries and route to a delayed retry queue for 10 minutes.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a candidate applies to a job 2 seconds after the recruiter closed it, while Elasticsearch still showed it as open?**  
   Elasticsearch is eventually consistent, but `Application Service` checks `SELECT status FROM jobs WHERE job_id = ?` on the **Postgres primary** before inserting the application. If `status != 'OPEN'`, return `409 Conflict ("Job is no longer accepting applications")`.

2. **How do you prevent notification spam if 500 matching jobs are bulk-uploaded by an employer at once?**  
   Add a per-candidate alert rate limiter (e.g., max 3 instant pushes/day per saved search) and coalesce bursts into a single grouped notification (*"14 new Remote Go roles match your saved search"*).

3. **Why use Elasticsearch Percolator instead of a custom in-memory rule engine?**  
   Percolator reuses the exact same query DSL, text analyzers, synonym dictionaries, numeric BKD trees, and geo-distance math as forward search—so a candidate's saved-search alert always matches the exact same jobs they saw in live search.

4. **How do you handle a candidate who has 100 skills listed on their profile during Stage-1 recall?**  
   Weight skills by recency and endorsement strength (e.g., top 15 core skills) so generic keywords like `"Communication"` or `"Excel"` don't explode Stage-1 recall into millions of irrelevant jobs.

5. **What if an employer's ATS webhook succeeds on their server, times out before replying, and our worker retries?**  
   Include a deterministic `application_id` and `X-Idempotency-Key` header in every webhook payload (following the Standard Webhooks spec) so the ATS safely deduplicates retries on its side.

---

## 30-second chapter cheat sheet

- **Multi-facet search:** Index jobs in **Elasticsearch** (`text` + `keyword` + numeric BKD salary ranges + `geo_point`), synced from Postgres via **Outbox/CDC → Kafka** in `< 5s`.
- **Candidate matching:** Always use a **Two-Stage pipeline**—Stage-1 fast inverted skill/mode recall (`20M → 200`) followed by Stage-2 fine ranking (overlap + embeddings + freshness).
- **1-click apply:** Guarantee zero duplicates with `UNIQUE (job_id, candidate_id)` + `Idempotency-Key`; decouple flaky third-party ATS calls via **Kafka + HMAC webhooks + backoff + per-tenant circuit breaker**.
- **Real-time job alerts:** Never poll 5M saved searches—use **reverse-matching (Elasticsearch Percolator)** so each new job matches subscribers in one `< 50 ms` call.

**Next chapter — Practice 36 — Design a Product Review, Ratings & Q&A System.**

---

## Technical References

- [Elasticsearch Documentation: Percolate Query (Reverse Search)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-percolate-query.html)
- [Elasticsearch Documentation: Bucket & Metric Aggregations](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations.html)
- [LinkedIn Engineering: Galene — LinkedIn's Search Architecture](https://engineering.linkedin.com/search/did-you-mean-galene)
- [Standard Webhooks Specification (HMAC Signing & Idempotency)](https://www.standardwebhooks.com/)
- [Stripe Documentation: Handling Webhook Retries & Failures](https://docs.stripe.com/webhooks)
