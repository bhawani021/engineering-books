# Chapter 29 — Practice 21 — Design Pastebin / Code Snippet Service

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 29 of 60 · Practice 21 of 50 (Level 1 — Beginner) · Previously: AI / RAG Platform (Practice 20) · Now: Pastebin / Code Snippet Service · Next: Smart Parking Lot & Occupancy System  
> **One-sentence big idea:** Store tiny paste metadata in a fast database and dump the bulky code text into Object Storage (S3) behind a CDN, because reads outnumber writes 10:1 and keeping large blobs out of SQL keeps queries blazing fast.

If you already know how to design a URL shortener, Pastebin is its natural next cousin. Instead of redirecting a short key to a long URL, a short key points to a block of plain text or source code. The real interview test is knowing **not** to stuff 10 MB text blobs inside a relational database.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

### Functional Requirements
1. **Create a paste:** A user submits plain text or source code (up to 10 MB) and gets a unique short URL like `https://paste.io/k9X2mP7`.
2. **Read a paste:** Anyone with the link can view the raw text or syntax-highlighted code.
3. **Expiration (TTL):** Users can pick an expiry time (`10m`, `1h`, `1d`, `1w`, or `never`).
4. **Burn-after-reading (optional):** A paste can self-destruct right after the very first reader opens it.
5. **Visibility & syntax:** Support `public`, `unlisted`, and optional language tag (`python`, `json`, `go`).

### Non-Functional Requirements
- **Read-heavy ratio:** Roughly **10:1 reads to writes** (popular error logs and configs get shared in Slack and GitHub issues).
- **Low latency:** Read a cached paste in **< 50 ms** at p99; create a paste in **< 200 ms**.
- **High availability & durability:** Aim for **99.95% uptime**; non-expired pastes must not disappear.
- **Abuse safety:** Prevent spammers from uploading gigabytes of junk or leaking secrets endlessly.
- **Scale target:** 1 million new pastes created per day (~10 million reads/day).

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Keep the math easy to speak out loud. Use `1 day ≈ 86,400 ≈ 100,000 seconds` for quick mental checks, and refine to `86,400` where helpful.

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Write QPS (avg / peak 3x)** | 1M / 86,400 ≈ 12/s (peak × 3) | **~12 writes/s (36 peak)** |
| **Read QPS (avg / peak 3x)** | 10M / 86,400 ≈ 116/s (peak × 3) | **~116 reads/s (350 peak)** |
| **Average Paste Size** | Most snippets are 5–15 KB | **~10 KB avg (10 MB max)** |
| **Daily Blob Storage (S3)** | 1M × 10 KB | **~10 GB / day** |
| **5-Year Blob Storage (S3)** | 10 GB × 365 × 5 | **~18.25 TB** |
| **5-Year Metadata (SQL)** | 1.825B rows × 250 bytes | **~456 GB** |
| **Read Bandwidth (avg / peak)** | 116 × 10 KB (peak × 3) | **~1.2 MB/s (3.6 MB/s peak)** |
| **Short Key Space (Base62)** | `62^7 ≈ 3.5 trillion` | **7 characters** |

Look how cleanly the math splits our storage tier. Metadata is under 500 GB over 5 years—tiny for PostgreSQL—while raw text grows to ~18 TB and belongs in cheap, durable Object Storage (S3).

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### REST APIs

| Method & Endpoint | Request Payload / Params | Response | Notes |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/pastes` | `{content, language, ttl_sec, burn_after_read, visibility}` | `201 Created` `{paste_key, url, expires_at}` | Rate-limited per IP/user |
| `GET /api/v1/pastes/{key}` | Query: `?format=raw\|html` | `200 OK` `{paste_key, language, content, expires_at}` | `404` missing, `410` expired/burned |
| `DELETE /api/v1/pastes/{key}` | Header: `Authorization: Bearer <token>` | `204 No Content` | Owner or admin delete |

### High-Level Architecture

```mermaid
flowchart LR
    Client["Browser / CLI"] --> CDN["CDN Edge (Public Highlighted HTML)"]
    CDN --> GW["API Gateway + Rate Limiter"]
    GW --> PasteSvc["Paste Service (Stateless)"]
    PasteSvc --> KGS["Key Gen Service (Base62 Batches)"]
    PasteSvc --> Redis["Redis (Hot Metadata + Small Pastes + Burn Locks)"]
    PasteSvc --> SQL["PostgreSQL (Paste Metadata)"]
    PasteSvc --> S3["Object Storage / S3 (Paste Blobs)"]
    Sweeper["Expiry Sweeper Cron"] --> SQL
    Sweeper --> S3
```

**Write path:** The Paste Service validates size (`<= 10 MB`), leases a 7-char Base62 key from KGS, writes the content blob to S3 under `pastes/{yyyy}/{mm}/{key}.txt`, and commits the metadata row in PostgreSQL. **Read path:** Public non-burn pastes are served directly from the CDN or Redis; cache misses check metadata in PostgreSQL and fetch the blob from S3.

### UML Design

#### Core Domain & Service Class Diagram

```mermaid
classDiagram
    class PasteMetadata {
        +string pasteKey
        +string objectKey
        +string language
        +int sizeBytes
        +string visibility
        +bool burnAfterRead
        +bool isBurned
        +timestamp createdAt
        +timestamp expiresAt
        +isExpired(now) bool
    }
    class PasteService {
        -KeyGenService kgs
        -MetadataRepo metaRepo
        -BlobStore blobStore
        -CacheClient cache
        +createPaste(req) PasteMetadata
        +getPaste(key) PasteResponse
        +deletePaste(key, actorId) void
    }
    class KeyGenService {
        -Queue localKeys
        +nextKey() string
        -leaseBatch(size) Queue
    }
    class BlobStore {
        +putObject(objectKey, bytes) void
        +getObject(objectKey) bytes
        +deleteObject(objectKey) void
    }
    class ExpirySweeper {
        -MetadataRepo metaRepo
        -BlobStore blobStore
        +sweepExpiredBatch(limit) int
    }
    PasteService --> KeyGenService : leases keys
    PasteService --> BlobStore : stores text
    PasteService --> PasteMetadata : reads/writes
    ExpirySweeper --> BlobStore : deletes blobs
```

#### Critical Path Sequence Diagram (Burn-After-Reading Atomic Read)

```mermaid
sequenceDiagram
    participant U as Reader
    participant S as PasteService
    participant R as Redis
    participant DB as PostgreSQL
    participant S3 as Object Storage

    U->>S: GET /api/v1/pastes/k9X2mP7
    S->>DB: UPDATE pastes SET is_burned=TRUE WHERE paste_key='k9X2mP7' AND is_burned=FALSE AND (expires_at IS NULL OR expires_at > NOW()) RETURNING object_key, language
    alt 1 Row Updated (First Reader Wins)
        DB-->>S: object_key, language
        S->>S3: GetObject(object_key)
        S3-->>S: raw text bytes
        S->>R: DEL paste:meta:k9X2mP7
        S--)S3: Async DeleteObject(object_key)
        S-->>U: 200 OK (paste content, Cache-Control: no-store)
    else 0 Rows Updated (Already Burned or Expired)
        DB-->>S: empty
        S-->>U: 410 Gone
    end
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ PASTES : "owns"
    PASTES ||--o{ PASTE_REPORTS : "flagged by"

    USERS {
        bigint user_id PK
        varchar email UK
        varchar tier
        timestamp created_at
    }
    PASTES {
        varchar paste_key PK
        bigint user_id FK
        varchar object_key UK
        varchar language
        int size_bytes
        varchar visibility
        boolean burn_after_read
        boolean is_burned
        boolean is_deleted
        timestamp created_at
        timestamp expires_at
    }
    PASTE_REPORTS {
        bigint report_id PK
        varchar paste_key FK
        varchar reason
        varchar status
        timestamp created_at
    }
```

#### Relational SQL DDL (PostgreSQL — Sharded by `paste_key`)

```sql
CREATE TABLE users (
    user_id    BIGINT PRIMARY KEY,
    email      VARCHAR(255) NOT NULL UNIQUE,
    tier       VARCHAR(16)  NOT NULL DEFAULT 'free',
    created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE pastes (
    paste_key       VARCHAR(16)  PRIMARY KEY,
    user_id         BIGINT       NULL REFERENCES users(user_id),
    object_key      VARCHAR(128) NOT NULL UNIQUE,
    language        VARCHAR(32)  NOT NULL DEFAULT 'plaintext',
    size_bytes      INT          NOT NULL CHECK (size_bytes BETWEEN 1 AND 10485760),
    visibility      VARCHAR(16)  NOT NULL DEFAULT 'unlisted' CHECK (visibility IN ('public', 'unlisted')),
    burn_after_read BOOLEAN      NOT NULL DEFAULT FALSE,
    is_burned       BOOLEAN      NOT NULL DEFAULT FALSE,
    is_deleted      BOOLEAN      NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ  NULL
);

-- Fast user history page ("my recent pastes")
CREATE INDEX idx_pastes_user_created
    ON pastes (user_id, created_at DESC)
    WHERE user_id IS NOT NULL AND is_deleted = FALSE;

-- Partial index so the background sweeper only touches expiring active pastes
CREATE INDEX idx_pastes_expiring
    ON pastes (expires_at)
    WHERE expires_at IS NOT NULL AND is_deleted = FALSE;

CREATE TABLE paste_reports (
    report_id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    paste_key   VARCHAR(16) NOT NULL REFERENCES pastes(paste_key),
    reason      VARCHAR(64) NOT NULL,
    status      VARCHAR(16) NOT NULL DEFAULT 'OPEN',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### Redis & Object Storage (S3) Key Schemas

| Store / Tier | Key / Partition Pattern | Value / Format | TTL / Policy | Sharding Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **S3 Blob Store** | `pastes/{yyyy}/{mm}/{paste_key}.txt.gz` | Gzip-compressed UTF-8 text | Lifecycle rule + sweeper delete | Date prefix avoids hot S3 partitions; gzip cuts storage ~70% |
| **Redis (Metadata)** | `paste:meta:{paste_key}` | Hash `{object_key, lang, expires_at, burn}` | `min(1h, remaining_ttl)` + LRU | Avoids SQL hits on hot snippets |
| **Redis (Small Body)** | `paste:body:{paste_key}` | Raw text (only if `size <= 16 KB` & non-burn) | `15m` + `allkeys-lru` | Serves 80% of tiny snippets in 1 ms without touching S3 |
| **Redis (Rate Limit)** | `rl:paste:create:{ip_or_user}` | Token bucket counter | `60s` | Stops spam bots flooding S3 and KGS |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Separating Small Metadata (SQL) from Large Text (S3)
Putting 5 MB blobs inside PostgreSQL bloats buffer pools, slows down backups, and makes replication lag spike. Keep SQL rows under 300 bytes (`paste_key`, `object_key`, `expires_at`, flags) and write the gzipped text blob to S3. Write to S3 **first**, then insert metadata into SQL—if SQL fails, an orphan S3 object is harmlessly cleaned up later, whereas an SQL row pointing to a missing S3 blob causes broken `500` errors.

### 2. Base62 Keys via KGS, TTL Expiry & Burn-After-Reading
- **Base62 KGS:** Pre-generate scrambled 7-char keys in batches of 1,000 per server. Codes stay short, collision-free, and impossible to scrape sequentially.
- **Lazy + Background Expiry:** On every read, check `expires_at` first; if expired, immediately return `410 Gone` and evict cache. A background **Expiry Sweeper** queries `idx_pastes_expiring` in batches of 500 rows, deletes the S3 objects, and marks `is_deleted = TRUE`.
- **Atomic Burn-After-Reading:** Never read-then-update in two queries, or two concurrent readers will both see a secret! Use a single atomic conditional SQL `UPDATE ... WHERE is_burned = FALSE RETURNING object_key`, bypass CDN/Redis completely, and return `Cache-Control: no-store`.

### 3. Syntax-Highlighting CDN Cache & Abuse Prevention
- **CDN + Client Highlighting:** Render syntax highlighting in the browser (e.g., Prism/Highlight.js) or cache pre-rendered HTML at the CDN edge with `Cache-Control: public, max-age=3600` for non-burn public pastes. Since pastes are **immutable**, CDN invalidation is only needed on manual delete or DMCA takedown.
- **Abuse & Rate Limiting:** Enforce sliding-window rate limits per IP (`10 pastes/min` anonymous, `60/min` authenticated), scan public pastes asynchronously for leaked API keys/malware, and block oversized payloads at the API Gateway before they hit app memory.

### Key Architectural Trade-Offs

| Decision | Option A | Option B | Interview Winner & Why |
| :--- | :--- | :--- | :--- |
| **Blob Storage** | Store text in SQL `TEXT` column | Metadata in SQL + blobs in S3 | **SQL + S3** — keeps DB RAM hot and storage 10× cheaper |
| **Write Order** | DB insert first, then S3 upload | S3 upload first, then DB insert | **S3 first** — never exposes dangling metadata pointing to missing blobs |
| **Syntax Highlighting** | Server-side render on every read | Client-side JS or CDN-cached HTML | **Client JS / CDN HTML** — saves CPU and lets CDN absorb viral pastes |
| **Burn-After-Read** | App-level `GET` then `DELETE` | Single atomic `UPDATE ... RETURNING` | **Atomic DB update** — guarantees strictly one reader wins a race |

### Failure Modes & Mitigations
- **S3 regional hiccup:** Retry writes with exponential backoff; serve hot small pastes (`<= 16 KB`) from Redis and public pastes from CDN edge.
- **Sweeper falls behind:** Users still never see expired pastes because reads enforce `expires_at` lazily; sweeper simply catches up during off-peak hours.
- **Viral paste traffic spike:** CDN absorbs 95%+ of public reads; Redis L2 + local L1 cache absorb unlisted hot pastes.

---

## Easy way to remember this

- **Tiny rows in SQL, big text in S3:** Never let 10 MB blobs pollute your database RAM.
- **Upload S3 first, commit SQL second:** Orphan files are cheap; broken links ruin trust.
- **Two-part expiry:** Lazy check on read protects correctness; background sweeper reclaims disk space.
- **One atomic SQL `UPDATE` for burn-after-read:** No double-reads, no CDN caching (`no-store`).

---

## Hands-On Labs

### Lab A — Pastebin Engine with S3/Metadata Split, Compression & Atomic Burn-After-Read

```python
import gzip
import threading
import time

ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"


def base62(num: int) -> str:
    chars = []
    while num > 0:
        num, rem = divmod(num, 62)
        chars.append(ALPHABET[rem])
    return "".join(reversed(chars)).rjust(7, "0")


class MiniPastebin:
    def __init__(self):
        self._seq = 100_000
        self._lock = threading.Lock()
        self.meta_db = {}   # paste_key -> metadata dict
        self.s3_blobs = {}  # object_key -> gzipped bytes

    def create_paste(self, text: str, ttl_sec: float = None, burn_after_read: bool = False) -> str:
        with self._lock:
            self._seq += 1
            key = base62((self._seq * 2654435761) % (62**7))
        obj_key = f"pastes/2026/12/{key}.txt.gz"
        # Step 1: Write compressed blob to S3 first
        self.s3_blobs[obj_key] = gzip.compress(text.encode("utf-8"))
        # Step 2: Commit small metadata row to SQL
        expires_at = time.time() + ttl_sec if ttl_sec is not None else None
        self.meta_db[key] = {
            "object_key": obj_key,
            "size_bytes": len(text.encode("utf-8")),
            "burn_after_read": burn_after_read,
            "is_burned": False,
            "expires_at": expires_at,
        }
        return key

    def read_paste(self, key: str) -> tuple[int, str | None]:
        with self._lock:  # Simulates atomic SQL row lock
            meta = self.meta_db.get(key)
            if not meta:
                return 404, None
            if meta["expires_at"] is not None and time.time() > meta["expires_at"]:
                return 410, None
            if meta["burn_after_read"]:
                if meta["is_burned"]:
                    return 410, None
                meta["is_burned"] = True
            obj_key = meta["object_key"]
            blob = self.s3_blobs.get(obj_key)
            if meta["burn_after_read"]:
                self.s3_blobs.pop(obj_key, None)
        return 200, gzip.decompress(blob).decode("utf-8")


if __name__ == "__main__":
    pb = MiniPastebin()
    k_normal = pb.create_paste("print('hello pastebin')\n" * 100, ttl_sec=0.05)
    assert len(pb.s3_blobs[pb.meta_db[k_normal]["object_key"]]) < pb.meta_db[k_normal]["size_bytes"]
    assert pb.read_paste(k_normal)[0] == 200
    time.sleep(0.06)
    assert pb.read_paste(k_normal) == (410, None)

    k_secret = pb.create_paste("TOP_SECRET_TOKEN=xyz", burn_after_read=True)
    results = []
    threads = [threading.Thread(target=lambda: results.append(pb.read_paste(k_secret))) for _ in range(10)]
    for t in threads: t.start()
    for t in threads: t.join()
    assert sum(1 for status, _ in results if status == 200) == 1
    assert sum(1 for status, _ in results if status == 410) == 9
    print(f"Lab A: key={k_normal}, concurrent burn-after-read winners=1/10 -> PASS")
```

### Lab B — Background Expiry Sweeper & Abuse Rate Limiter

```python
import time


class SlidingWindowLimiter:
    def __init__(self, max_reqs: int, window_sec: float):
        self.max_reqs = max_reqs
        self.window_sec = window_sec
        self.hits = {}

    def allow(self, ip: str, now: float) -> bool:
        bucket = [t for t in self.hits.get(ip, []) if now - t < self.window_sec]
        if len(bucket) >= self.max_reqs:
            self.hits[ip] = bucket
            return False
        bucket.append(now)
        self.hits[ip] = bucket
        return True


def sweep_expired(meta_db: dict, s3_blobs: dict, now: float, batch_limit: int = 50) -> int:
    expired = [k for k, m in meta_db.items() if m["expires_at"] and m["expires_at"] <= now][:batch_limit]
    for k in expired:
        s3_blobs.pop(meta_db[k]["object_key"], None)
        del meta_db[k]
    return len(expired)


if __name__ == "__main__":
    limiter = SlidingWindowLimiter(max_reqs=5, window_sec=60.0)
    allowed = [limiter.allow("203.0.113.10", 1000.0 + i) for i in range(8)]
    assert allowed == [True, True, True, True, True, False, False, False]

    meta = {f"k{i}": {"object_key": f"s3/{i}", "expires_at": 900.0 if i < 30 else 2000.0} for i in range(50)}
    blobs = {f"s3/{i}": b"data" for i in range(50)}
    purged = sweep_expired(meta, blobs, now=1000.0, batch_limit=20)
    assert purged == 20 and len(blobs) == 30
    purged2 = sweep_expired(meta, blobs, now=1000.0, batch_limit=20)
    assert purged2 == 10 and len(blobs) == 20
    print(f"Lab B: rate_limit=5/8 allowed, sweeper purged={purged + purged2} expired blobs -> PASS")
```

### 3 Quick Interview Variations
1. **Editable pastes with version history:** Make each edit write a new immutable S3 object (`{key}/v2.txt.gz`) and bump `current_version` in a `paste_versions` table.
2. **Password-protected private pastes:** Derive an encryption key client-side from the passphrase (or store a salted Argon2 hash server-side) and never put the paste on the public CDN.
3. **Full-text search across public pastes:** Publish newly created public paste events to Kafka and index the text asynchronously in Elasticsearch/OpenSearch.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: Why not store small pastes inline in PostgreSQL and only put large pastes in S3?**  
   **A:** You actually *can* do that hybrid optimization (e.g., inline if `< 4 KB`, S3 otherwise), or keep a single clean S3 path and cache `< 16 KB` bodies in Redis. Keeping one storage path simplifies the codebase, while Redis gives you the same sub-millisecond read latency for small snippets.
2. **Q: What if a user uploads a 10 MB file and crashes the API server's memory?**  
   **A:** Enforce a strict `Content-Length` cap at the API Gateway and **stream** the request body directly into S3 (or issue a pre-signed S3 upload URL for payloads `> 1 MB`) instead of buffering entire blobs in RAM.
3. **Q: What if two users paste the exact same 5 MB log file—should we deduplicate?**  
   **A:** Usually skip deduplication at first because independent expiry/delete makes reference counting tricky. If storage cost becomes huge, hash the blob (`SHA-256`) as the S3 key and use a reference-counted GC job before deleting shared blobs.
4. **Q: How do you stop a burn-after-read link from being accidentally burned by Slack's link preview bot?**  
   **A:** Return an HTML landing page with a *"Click to reveal secret paste"* button on `GET /{key}`, and only trigger the atomic burn on an explicit `POST /api/v1/pastes/{key}/reveal`. Link unfurlers only send `GET` and never click buttons!
5. **Q: How do you handle orphan S3 objects if PostgreSQL fails right after S3 upload?**  
   **A:** Either schedule a lightweight daily reconciliation job that compares unreferenced S3 keys older than 24 hours, or rely on S3 object tagging (upload with tag `state=pending` + 24h lifecycle expiry, then remove the tag after DB commit).

---

## 30-second chapter cheat sheet

- **Core split:** Tiny metadata in PostgreSQL (~456 GB / 5 yrs) + compressed text blobs in S3 (~18 TB / 5 yrs).
- **Write order:** Lease 7-char Base62 key from KGS → upload gzipped blob to S3 → commit metadata row to SQL.
- **Read speed:** CDN caches public highlighted pages; Redis caches hot metadata and small (`<= 16 KB`) bodies.
- **Expiry & burn:** Lazy TTL check on read + batched background sweeper; single atomic `UPDATE ... RETURNING` for burn-after-read with `Cache-Control: no-store`.
- **Abuse defense:** Gateway payload cap, per-IP sliding-window rate limits, and async secret/malware scanning.

**Next chapter — Practice 22 — Design a Smart Parking Lot & Occupancy System.**

---

## Technical References

1. [Amazon S3 — Best Practices Design Patterns: Optimizing Performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
2. [PostgreSQL Documentation — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
3. [MDN Web Docs — HTTP Cache-Control Directives (`no-store`, `public`)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)
4. [RFC 9110 — HTTP Status Codes (`410 Gone` vs. `404 Not Found`)](https://www.rfc-editor.org/rfc/rfc9110#section-15.5.11)
