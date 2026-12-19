# Chapter 35 — Practice 27 — Design an Image Upload, Resize & CDN Thumbnail Service

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 35 of 60 · Practice 27 of 50 (Level 1 — Beginner) · Previously: Live Polling & Voting System · Now: Image Upload, Resize & CDN Thumbnail Service · Next: Distributed Cache Cluster (Memcached / Redis)  
> **One-sentence big idea:** Let clients upload raw photos straight to **S3 via Pre-Signed URLs**, strip EXIF metadata and scan for safety in an async worker pipeline, store thumbnails under **content-addressed SHA-256 keys**, and serve them forever from a global **CDN**.

Every modern app—from marketplaces and food delivery to profile avatars—needs fast image uploads and crisp thumbnails on slow mobile networks. Sending a 6 MB raw camera photo into a tiny 150px avatar box wastes bandwidth and kills page speed. Let us apply **R-E-D-S** to build a secure, low-cost media pipeline from upload to edge delivery.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

Pin down file limits, output formats, privacy, and latency right away.

### Functional Requirements
1. **Upload an image:** Users upload JPEG, PNG, or HEIC images up to **10 MB**.
2. **Automatic resizing & modern formats:** Produce **3 standard sizes** (`thumb` 150px, `medium` 600px, `large` 1200px) encoded in `WebP` (and `AVIF` where supported) plus a JPEG fallback.
3. **Privacy & safety checks:** Strip sensitive EXIF metadata (GPS location, device serial) and run malware + NSFW content moderation before making images public.
4. **Global low-latency serving:** Return CDN URLs that load quickly anywhere in the world.
5. **Deduplication & deletion:** Avoid storing duplicate bytes when identical images are re-uploaded, and support user deletion.

### Non-Functional Requirements
- **Read-heavy workload:** 100:1 read-to-write ratio (5 million uploads/day vs. 500 million thumbnail views/day).
- **Fast uploads & delivery:** Upload handshake < 100 ms; thumbnail ready within **2–5 seconds**; CDN edge hits in **< 30 ms** p99.
- **High durability & availability:** **11 nines (99.999999999%)** durability on object storage; **99.99%** read availability.
- **Security isolation:** Untrusted uploads must never be served directly from a public bucket before scanning.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Quick math shows why API servers must stay out of the raw-byte path.

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Uploads / sec (avg / peak 3x)** | 5M / 86,400 ≈ 58/sec | **~60 avg / ~180 peak uploads/sec** |
| **Raw Upload Bandwidth (peak)** | 180/sec × 3 MB avg photo | **~540 MB/sec (~4.3 Gbps)** |
| **Thumbnail Views / sec (avg / peak)** | 500M / 86,400 ≈ 5,800/sec | **~6,000 avg / ~18,000 peak reads/sec** |
| **CDN Egress Bandwidth (peak)** | 18k/sec × 60 KB avg WebP | **~1.1 GB/sec (~8.8 Gbps)** |
| **Storage / Day (Original + 3 Sizes)** | 5M × (3 MB raw + 0.3 MB variants) | **~16.5 TB/day** |
| **Storage / Year (Before Dedup)** | 16.5 TB × 365 | **~6 PB/year** |
| **Metadata DB / Year** | 5M × 365 × 400 bytes/row | **~730 GB/year** |

That **540 MB/sec** peak upload stream would crush normal stateless REST API servers and double your cloud data transfer bill if proxied through them. Direct client-to-S3 **Pre-Signed URLs** bypass the API fleet completely!

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### REST APIs

| Endpoint | Caller | Request / Params | Response & Notes |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/images/upload-url` | Client | `{ "content_type": "image/jpeg", "size_bytes": 2400000, "sha256": "..." }` | `200 OK` `{ "image_id", "upload_url", "expires_in": 300 }` (or `200` instant dedup hit!) |
| `PUT <upload_url>` | Client → S3 | Binary image bytes + signed headers | `200 OK` directly from S3 Staging Bucket |
| `GET /api/v1/images/{image_id}` | Client | None | `200 OK` `{ "status": "PUBLISHED", "variants": { "thumb": "https://cdn.../..." } }` |
| `GET /img/{p}/{sha256}_{size}.{fmt}` | Browser → CDN | `Accept: image/avif,image/webp,*/*` | `200 OK` binary image with `Cache-Control: public, max-age=31536000, immutable` |
| `DELETE /api/v1/images/{image_id}` | Owner | Auth token | `202 Accepted` soft-deletes asset & queues ref-count GC |

### High-Level Architecture

```mermaid
flowchart LR
    Client["Mobile / Web Client"] --> API["Upload API Service"]
    API --> PG["PostgreSQL (Image Metadata)"]
    Client -- "1. Direct PUT (Pre-Signed URL)" --> Staging["S3 Staging Bucket (Private)"]
    Staging -- "2. S3 ObjectCreated Event" --> Queue["SQS / Kafka (image-ingest)"]
    Queue --> Scan["Safety & EXIF Worker (ClamAV + NSFW ML)"]
    Scan -- "Clean" --> Resize["Resize Worker (libvips -> WebP/AVIF)"]
    Scan -- "Blocked" --> Quarantine["S3 Quarantine Bucket"]
    Resize --> PublicS3["S3 Public Assets Bucket"]
    Resize --> PG
    Viewer["Global Users"] --> CDN["CloudFront / Cloudflare CDN"]
    CDN -- "Origin Fetch on Miss" --> PublicS3
```

**Upload & processing flow:** The client asks the Upload API for a short-lived Pre-Signed URL. If the client supplies a `sha256` that already exists and is `PUBLISHED`, we skip the upload entirely (instant deduplication!). Otherwise, the client `PUT`s raw bytes straight into the private **S3 Staging Bucket**, which fires an event into SQS/Kafka.

**Scan, resize & serve flow:** The Safety Worker validates magic bytes (not just file extension), checks for viruses/NSFW content, and strips EXIF GPS data. Next, the Resize Worker uses fast native `libvips` to create `thumb`, `medium`, and `large` WebP/AVIF variants, uploads them to the Public S3 Bucket under content-addressed keys, and marks the asset `PUBLISHED`. All user reads hit the CDN edge directly.

### UML Design

#### Core Class Diagram

```mermaid
classDiagram
    class UploadApiService {
        -PresignedUrlSigner signer
        -ImageAssetRepo repo
        +requestUpload(userId, mime, sizeBytes, sha256) UploadTicket
        +getAssetStatus(imageId) ImageAssetDto
    }
    class PresignedUrlSigner {
        +signPutUrl(bucket, key, mime, maxBytes, ttlSec) string
    }
    class SafetyScannerWorker {
        +verifyMagicBytes(blob) bool
        +scanMalwareAndNsfw(blob) ScanVerdict
        +stripExifMetadata(blob) bytes
    }
    class ImageResizeWorker {
        -List~int~ widths
        +generateVariants(cleanBlob, sha256) List~ImageVariant~
    }
    class ImageAsset {
        +uuid imageId
        +long ownerId
        +string sha256
        +string status
        +timestamp createdAt
    }
    class ImageVariant {
        +string sha256
        +string sizeLabel
        +string format
        +int widthPx
        +string s3Key
    }
    UploadApiService --> PresignedUrlSigner : signs 5m PUT URL
    SafetyScannerWorker --> ImageResizeWorker : forwards clean bytes
    ImageAsset "1" --> "*" ImageVariant : referenced by sha256
```

#### Critical Path Sequence Diagram (Pre-Signed Upload → Safety Scan → Resize → CDN)

```mermaid
sequenceDiagram
    participant C as Client
    participant API as UploadApiService
    participant DB as PostgreSQL
    participant S3S as S3 Staging (Private)
    participant Q as SQS / Kafka
    participant W as Scan + Resize Workers
    participant S3P as S3 Public + CDN

    C->>API: POST /images/upload-url (jpeg, 2.4MB)
    API->>DB: INSERT image_assets (status='PENDING')
    API-->>C: 200 OK (pre-signed PUT URL, ttl=300s)
    C->>S3S: PUT /staging/{image_id} (2.4MB raw photo)
    S3S-->>C: 200 OK
    S3S--)Q: ObjectCreated event
    Q->>W: Consume {image_id, staging_key}
    W->>S3S: Download raw bytes
    W->>W: Check magic bytes, ClamAV + NSFW ML, strip EXIF, compute SHA-256
    alt Unsafe or Invalid File
        W->>DB: UPDATE image_assets SET status='QUARANTINED'
    else Clean Image
        W->>W: libvips resize -> thumb(150), medium(600), large(1200) in WebP/AVIF
        W->>S3P: PUT /img/{sha[:2]}/{sha}_{size}.webp (immutable Cache-Control)
        W->>DB: INSERT image_variants + UPDATE status='PUBLISHED'
        W->>S3S: DELETE staging object
    end
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ IMAGE_ASSETS : "uploads"
    CONTENT_BLOBS ||--o{ IMAGE_ASSETS : "deduplicates"
    CONTENT_BLOBS ||--|{ IMAGE_VARIANTS : "materializes"
    IMAGE_ASSETS ||--o{ MODERATION_SCANS : "audited by"

    USERS {
        bigint user_id PK
        varchar plan_tier
    }
    CONTENT_BLOBS {
        char sha256 PK
        varchar mime_type
        int orig_width
        int orig_height
        bigint orig_bytes
        int ref_count
        timestamp created_at
    }
    IMAGE_ASSETS {
        uuid image_id PK
        bigint owner_id FK
        char sha256 FK
        varchar status
        timestamp created_at
        timestamp deleted_at
    }
    IMAGE_VARIANTS {
        char sha256 PK
        varchar size_label PK
        varchar format PK
        int width_px
        int height_px
        int size_bytes
        varchar s3_key
    }
    MODERATION_SCANS {
        bigint scan_id PK
        uuid image_id FK
        varchar verdict
        real nsfw_score
        timestamp scanned_at
    }
```

#### PostgreSQL DDL (Metadata, Deduplication & Moderation Audit)

```sql
CREATE TABLE content_blobs (
    sha256       CHAR(64)    PRIMARY KEY,
    mime_type    VARCHAR(32) NOT NULL,
    orig_width   INT         NOT NULL CHECK (orig_width > 0),
    orig_height  INT         NOT NULL CHECK (orig_height > 0),
    orig_bytes   BIGINT      NOT NULL CHECK (orig_bytes <= 10485760),
    ref_count    INT         NOT NULL DEFAULT 1 CHECK (ref_count >= 0),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE image_assets (
    image_id     UUID        PRIMARY KEY,
    owner_id     BIGINT      NOT NULL,
    sha256       CHAR(64)    NULL REFERENCES content_blobs(sha256),
    status       VARCHAR(16) NOT NULL CHECK (status IN ('PENDING', 'SCANNING', 'PUBLISHED', 'QUARANTINED', 'DELETED')),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at   TIMESTAMPTZ NULL
);

CREATE INDEX idx_image_assets_owner_created
    ON image_assets (owner_id, created_at DESC)
    WHERE deleted_at IS NULL;

CREATE TABLE image_variants (
    sha256       CHAR(64)    NOT NULL REFERENCES content_blobs(sha256),
    size_label   VARCHAR(16) NOT NULL CHECK (size_label IN ('thumb', 'medium', 'large', 'orig')),
    format       VARCHAR(8)  NOT NULL CHECK (format IN ('webp', 'avif', 'jpeg')),
    width_px     INT         NOT NULL,
    height_px    INT         NOT NULL,
    size_bytes   INT         NOT NULL,
    s3_key       VARCHAR(255) NOT NULL,
    PRIMARY KEY (sha256, size_label, format)
);

CREATE TABLE moderation_scans (
    scan_id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    image_id     UUID        NOT NULL REFERENCES image_assets(image_id),
    verdict      VARCHAR(16) NOT NULL CHECK (verdict IN ('CLEAN', 'NSFW', 'MALWARE', 'INVALID')),
    nsfw_score   REAL        NOT NULL CHECK (nsfw_score BETWEEN 0.0 AND 1.0),
    scanned_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### S3 Bucket & CDN Key Schema

| Bucket / Layer | Key Pattern | Headers / Lifecycle | Why This Pattern Wins |
| :--- | :--- | :--- | :--- |
| **S3 Staging (Private)** | `staging/{image_id}` | Private ACL; 24h auto-expire rule | Never publicly readable; auto-cleans abandoned uploads |
| **S3 Public (Origin)** | `img/{sha256[0:2]}/{sha256}_{size}.{fmt}` | `Cache-Control: public, max-age=31536000, immutable` | Content-addressed = zero cache invalidation ever needed; 2-char prefix spreads S3 partitions |
| **CDN Edge (CloudFront)** | Same path + `Vary: Accept` (if auto-format) | 30–365 day edge TTL | 98%+ cache hit rate; origin sees almost zero read traffic |
| **S3 Quarantine** | `quarantine/{image_id}` | Restricted IAM; 30-day review TTL | Preserves evidence for abuse review without exposing bytes |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Direct Client-to-S3 Uploads via Pre-Signed URLs
If a mobile client uploads a 5 MB photo through your Node/Java API server, that server ties up a thread, buffers bytes in memory, and pays twice for network ingress/egress. With a **Pre-Signed URL**, the API server cryptographically signs a 5-minute S3 `PUT` policy locking down:
- Exact destination bucket and key (`staging/{image_id}`).
- Exact `Content-Type` (`image/jpeg` or `image/png`).
- Strict `Content-Length-Range` (`1 KB` to `10 MB`).

The client streams straight into S3's massive multi-terabit front door, while your API servers stay tiny and cheap.

### 2. Async Resize Workers vs. On-the-Fly CDN Edge Resizing
This is the classic trade-off every interviewer loves to hear you compare clearly:

| Approach | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Eager Async Workers (Pre-Generate)** | Worker generates `thumb`, `medium`, `large` in WebP/AVIF right after upload and saves to S3. | Instant first-byte CDN miss; zero CPU spike on viral traffic; easy to cap worker concurrency. | Pays storage for sizes that may never be viewed; adding a 4th size requires backfilling. |
| **On-the-Fly / Lazy Resize (CDN + Lambda@Edge)** | Store only the clean original; resize on first CDN miss and cache the result at the edge + S3. | Zero wasted storage for unused sizes; adding new sizes (`400px`) is instant via URL parameter. | Higher first-view latency (~200–400 ms); must sign resize URLs to prevent **resize-bomb DoS** (`?w=101`, `?w=102`, ...). |

**Winning interview pick:** Use a **hybrid**! Eagerly pre-generate the 3 core sizes (`150`, `600`, `1200` in WebP/AVIF) asynchronously for instant feed display, and allow signed on-the-fly resizing only for rare custom aspect ratios.

### 3. EXIF Stripping & Virus / NSFW Safety Pipeline
Raw smartphone photos silently embed **EXIF GPS latitude/longitude**, timestamps, and camera serial numbers—a major privacy leak if published raw! Additionally, attackers upload polyglot files (a `.jpg` hiding JavaScript or a decompression bomb—a tiny 50 KB PNG that expands to 10 GB of RAM!).
- **Strict isolation:** Land uploads in a **private staging bucket** first.
- **Defense in depth:** Check magic bytes, enforce max pixel dimensions (`<= 12,000 × 12,000`) *before* decoding, re-encode with `libvips` (which naturally strips EXIF/malicious chunks and fixes EXIF orientation), and run ClamAV + an NSFW classifier before flipping `status = PUBLISHED`.

### 4. Content-Addressed Deduplication & Immutable CDN Cache Busting
Never serve images at mutable URLs like `/avatars/user_42.webp`. If User 42 changes their avatar, you would have to purge hundreds of global CDN edge POPs (slow and expensive).

Instead, compute the **SHA-256 hash** of the stripped image bytes and bake it into the URL: `/img/ab/ab92f0..._thumb.webp`.
- **Zero cache invalidation:** Updating an avatar produces a brand-new SHA-256 URL; old URLs stay safely cached with `Cache-Control: public, max-age=31536000, immutable`.
- **Automatic deduplication:** If 10,000 users upload the same meme, we store the original and its 3 variants **once** in `content_blobs`, incrementing `ref_count`. When a user deletes their asset, decrement `ref_count` and only delete S3 objects when `ref_count == 0`.

---

## Easy way to remember this

- **Keep raw bytes off API servers:** Pre-Signed URLs send megabytes straight to a private S3 Staging Bucket.
- **Stage → Scan → Strip → Resize → Publish:** Never serve unverified user uploads directly from a public bucket.
- **Hybrid resizing wins:** Pre-generate the 3 hot WebP/AVIF sizes eagerly; sign any rare on-the-fly resize URLs.
- **Hash the bytes into the URL:** Content-addressed SHA-256 keys give you free deduplication and permanent CDN immutability with zero cache purges.

---

## Hands-On Labs

### Lab A — Pre-Signed Upload, EXIF Strip, Safety Scan & SHA-256 Deduplication

Run this Python 3 prototype to simulate signed upload validation, EXIF stripping, malware/NSFW quarantine, and content-addressed deduplication with reference counting.

```python
import hashlib
import hmac
import time


class ImagePipeline:
    SECRET = b"super-secret-signing-key"

    def __init__(self):
        self.staging = {}         # image_id -> raw_bytes
        self.public_s3 = {}       # s3_key -> variant_bytes
        self.blobs = {}           # sha256 -> ref_count
        self.assets = {}          # image_id -> {"status", "sha256"}

    def issue_presigned(self, image_id: str, max_bytes: int = 10_000_000) -> dict:
        exp = int(time.time()) + 300
        sig = hmac.new(self.SECRET, f"{image_id}:{max_bytes}:{exp}".encode(), hashlib.sha256).hexdigest()
        self.assets[image_id] = {"status": "PENDING", "sha256": None}
        return {"image_id": image_id, "max_bytes": max_bytes, "exp": exp, "sig": sig}

    def upload_to_staging(self, ticket: dict, raw_bytes: bytes) -> None:
        expected = hmac.new(
            self.SECRET, f"{ticket['image_id']}:{ticket['max_bytes']}:{ticket['exp']}".encode(), hashlib.sha256
        ).hexdigest()
        assert hmac.compare_digest(expected, ticket["sig"]), "Invalid signature"
        assert len(raw_bytes) <= ticket["max_bytes"], "Payload too large"
        self.staging[ticket["image_id"]] = raw_bytes

    def process_worker(self, image_id: str) -> str:
        raw = self.staging.pop(image_id)
        if b"MALWARE" in raw or b"NSFW" in raw:
            self.assets[image_id]["status"] = "QUARANTINED"
            return "QUARANTINED"
        # Strip simulated EXIF block: [EXIF:...]
        clean = raw.split(b"|EXIF:")[0]
        sha = hashlib.sha256(clean).hexdigest()
        if sha in self.blobs:
            self.blobs[sha] += 1  # Content-addressed deduplication hit!
        else:
            self.blobs[sha] = 1
            for size in ("thumb", "medium", "large"):
                self.public_s3[f"img/{sha[:2]}/{sha}_{size}.webp"] = clean + f":{size}".encode()
        self.assets[image_id] = {"status": "PUBLISHED", "sha256": sha}
        return "PUBLISHED"


if __name__ == "__main__":
    pipe = ImagePipeline()
    t1 = pipe.issue_presigned("img-1")
    pipe.upload_to_staging(t1, b"JPEG_PIXELS_CAT|EXIF:GPS=37.77,-122.41")
    assert pipe.process_worker("img-1") == "PUBLISHED"

    # Second upload has identical pixels but different EXIF GPS -> deduplicates after EXIF strip!
    t2 = pipe.issue_presigned("img-2")
    pipe.upload_to_staging(t2, b"JPEG_PIXELS_CAT|EXIF:GPS=40.71,-74.00")
    assert pipe.process_worker("img-2") == "PUBLISHED"
    assert pipe.assets["img-1"]["sha256"] == pipe.assets["img-2"]["sha256"]
    assert pipe.blobs[pipe.assets["img-1"]["sha256"]] == 2
    assert len(pipe.public_s3) == 3  # Only 3 variants stored once!

    t3 = pipe.issue_presigned("img-3")
    pipe.upload_to_staging(t3, b"JPEG_PIXELS_BAD_MALWARE")
    assert pipe.process_worker("img-3") == "QUARANTINED"
    print(f"Lab A: dedup_refs=2, public_objects={len(pipe.public_s3)}, bad=QUARANTINED -> PASS")
```

### Lab B — Eager vs. Lazy Thumbnail Generation & CDN Edge Cache Simulator

Compare eager pre-generation against lazy on-the-fly CDN edge caching across 1,000 uploaded images with a Zipf-like popularity distribution (80% of traffic hits 20% of images).

```python
import random


def simulate_pipeline(num_images: int = 1_000, num_views: int = 20_000):
    rng = random.Random(123)
    sizes = ("thumb", "medium", "large")
    hot_imgs = [f"img-{i}" for i in range(int(num_images * 0.2))]
    cold_imgs = [f"img-{i}" for i in range(int(num_images * 0.2), num_images)]

    # Eager: pre-generate all 3 sizes for every uploaded image
    eager_stored = num_images * len(sizes)

    # Lazy: generate only on first CDN miss, then cache forever (immutable key)
    cdn_cache = set()
    origin_resizes = 0
    cdn_hits = 0
    for _ in range(num_views):
        img = rng.choice(hot_imgs) if rng.random() < 0.85 else rng.choice(cold_imgs)
        sz = rng.choices(sizes, weights=[65, 25, 10])[0]
        key = f"{img}_{sz}.webp"
        if key in cdn_cache:
            cdn_hits += 1
        else:
            origin_resizes += 1
            cdn_cache.add(key)

    hit_rate = cdn_hits / num_views
    assert hit_rate > 0.85, f"Expected high CDN hit rate, got {hit_rate:.2%}"
    assert origin_resizes < eager_stored, "Lazy should materialize fewer unused variants"
    print(
        f"Lab B: eager_variants={eager_stored}, lazy_variants={origin_resizes}, "
        f"cdn_hit_rate={hit_rate:.1%} -> PASS"
    )


if __name__ == "__main__":
    simulate_pipeline()
```

### 3 Quick Interview Variations
1. **Private images (medical scans / paid content):** Keep the S3 bucket private and serve thumbnails through CloudFront **Signed URLs / Signed Cookies** that expire in 15 minutes.
2. **Smart face-centered cropping:** Run a lightweight face-detection bounding box model during the Resize Worker step so square `150×150` avatars never chop off a person's forehead.
3. **Progressive perceived loading:** Generate a tiny ~300-byte blurred **BlurHash / LQIP** string in the metadata API response so the mobile app renders a smooth color preview before the WebP bytes arrive.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: What prevents a malicious user from uploading a 5 GB video using your Pre-Signed URL?**  
   **A:** Lock `content-length-range` (e.g., `1024` to `10485760` bytes) and `Content-Type` inside the S3 Pre-Signed POST policy itself. S3 enforces the policy at the edge and immediately rejects oversized uploads before the body finishes.

2. **Q: How do you protect an on-the-fly resize endpoint from a DDoS attack requesting `?w=101`, `?w=102`, `?w=103`?**  
   **A:** Never allow arbitrary user-supplied dimensions! Whitelist only a fixed set of allowed presets (`thumb=150`, `medium=600`, `large=1200`) or require an HMAC signature computed by your backend over the resize parameters.

3. **Q: Why use `libvips` instead of ImageMagick in your Resize Workers?**  
   **A:** `libvips` uses a streaming pipeline that decodes and resizes tiles incrementally—using **5×–10× less RAM** and running **4× faster** than ImageMagick, which loads full uncompressed pixel buffers into memory and is much easier to OOM with decompression bombs.

4. **Q: A user uploads a photo and wants to see it on their screen right away—before the 3-second async resize finishes. How do you handle UX?**  
   **A:** The client shows a local preview from device memory immediately while polling (or listening via SSE) for `status = PUBLISHED`. Once the worker finishes (typically 1–2s), the app swaps in the permanent CDN URL seamlessly.

5. **Q: How does content-addressed deduplication work if two users upload the same image and one of them deletes it?**  
   **A:** Never delete the S3 blob directly on a user's `DELETE` call. Each user owns their own `image_assets` row pointing to a shared `content_blobs(sha256)` row with a `ref_count`. Deleting one asset marks it `DELETED` and decrements `ref_count`; an async garbage collector purges the S3 objects only when `ref_count` hits `0`.

---

## 30-second chapter cheat sheet

- **Upload path:** Client gets a 5-minute **Pre-Signed URL** from the API and streams raw bytes straight to a private **S3 Staging Bucket** (zero API bandwidth bloat).
- **Safety & privacy:** Verify magic bytes + pixel bounds, strip EXIF GPS data, run ClamAV + NSFW ML before publishing.
- **Resizing:** Async `libvips` workers eagerly create `thumb` (150px), `medium` (600px), `large` (1200px) in `WebP`/`AVIF`.
- **Caching & dedup:** Content-addressed SHA-256 keys (`img/{p}/{sha}_{size}.webp`) give `ref_count` deduplication and `Cache-Control: immutable` with zero CDN purges.

**Next chapter — Practice 28 — Design a Distributed Cache Cluster (Memcached / Redis).**

---

## Technical References

1. [AWS S3 Documentation — Uploading Objects with Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
2. [Cloudflare Docs — Image Optimization & Modern Formats (WebP / AVIF)](https://developers.cloudflare.com/images/)
3. [libvips Documentation — Why libvips Is Fast & Low-Memory](https://www.libvips.org/API/current/How-it-works.html)
4. [MDN Web Docs — HTTP Caching & `Cache-Control: immutable`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)
