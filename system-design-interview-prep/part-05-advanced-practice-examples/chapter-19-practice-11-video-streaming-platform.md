# Chapter 19 — Practice 11 — Design a Video Streaming Platform (YouTube / Netflix)

*System Design Interview Preparation: From Zero to Offer · Part 5 — Advanced Practice Examples (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 19 of 60 · Practice 11 of 50 (Level 3 — Advanced) · Previously: Cloud File Storage & Sync · Now: Video Streaming Platform (YouTube / Netflix) · Next: Ride-Hailing System (Uber / Lyft)  
> **One-sentence big idea:** Accept huge uploads as resumable chunks, run a parallel DAG transcoding pipeline to convert raw footage into multi-bitrate HLS/DASH segments, and serve 95%+ of playback traffic from CDN edge and ISP appliances.

---

## Step 1 (R): Clarifying Requirements

Video platforms have two totally different halves: a **write-heavy processing pipeline** (uploading and transcoding huge raw videos) and a **massively read-heavy streaming edge** (delivering smooth playback to millions at once).

**Functional requirements:**
- **Video upload:** Creators upload raw video files (up to several GB) with title, description, and thumbnail.
- **Background transcoding:** Automatically convert raw uploads into multiple resolutions (360p, 720p, 1080p, 4K) and codecs (H.264, VP9, AV1).
- **Smooth adaptive playback:** Viewers watch videos instantly on phones, laptops, or TVs, with quality adapting live to their internet speed.
- **Video metadata & discovery:** View title, view count, comments, and basic search/browse.

**Non-functional requirements:**
- **Low startup latency:** Time-to-First-Frame (TTFF) under 1–2 seconds with minimal rebuffering.
- **Massive read-to-write ratio:** Roughly **100:1 to 200:1** reads vs. uploads.
- **High availability & durability:** Never lose an uploaded video; keep streaming working even if an origin region fails.
- **Eventual consistency is fine:** A newly uploaded video taking 1–2 minutes to appear in 4K or view counts lagging by a few seconds is completely acceptable.

**Out of scope:** Ultra-low-latency live streaming (WebRTC/LL-HLS), personalized ML recommendation ranking, and ad-insertion auctions.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a YouTube-scale service with **100 million daily active users (DAU)**.

- **Read traffic (playback):** Suppose each DAU watches **5 videos/day** = **500 million views/day** (~**5,800 video starts/sec** average, ~**15,000/sec** peak).
  - Average video watched = 5 minutes at ~5 Mbps (1080p) ≈ **180 MB per view**.
  - Total daily egress bandwidth: 500M × 180 MB = **90 PB/day** → roughly **8.3 Tbps average** (**25+ Tbps peak**)!
- **Write traffic (uploads):** Suppose 1% of DAU upload **1 video/day** = **1 million uploads/day** (~**12 uploads/sec**, peak **40/sec**).
  - Average raw upload = **500 MB** → **500 TB/day** of raw footage.
  - After transcoding into 5–6 resolutions/codecs, encoded variants add ~**1.5×–2×** storage (~**1 PB/day** total).

Look at that egress number (**25+ Tbps**): **you can never stream video from your own origin data center**. A global CDN and ISP edge caching layer is mandatory from day one.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/videos/init-upload` — Returns `video_id`, `upload_id`, and pre-signed multipart upload URLs for raw chunks.
- `POST /v1/videos/{video_id}/complete-upload` — Marks upload complete and enqueues the async transcoding DAG.
- `GET /v1/videos/{video_id}/playback` — Returns video metadata plus the CDN URL of the **Master Manifest** (`master.m3u8` for HLS or `manifest.mpd` for DASH).
- `GET https://cdn.stream.example/{video_id}/1080p/seg_0004.m4s` — Video player fetches individual 4-second video segments directly from the nearest CDN edge.

### Detailed Database & Storage Schema Design

Video streaming splits storage cleanly across three tiers so structured metadata stays fast and transactional while multi-gigabyte media blobs stay cheap and CDN-friendly:

- **Metadata DB (Sharded SQL / PostgreSQL or MySQL):** Stores `creators`, `videos`, `upload_sessions`, `transcode_jobs`, and `video_renditions`.
- **Original & Transcoded Storage (Object Storage / S3):** Stores immutable raw uploads plus transcoded 4-second video/audio segments and HLS/DASH manifests.
- **Metadata & View-Count Cache (Redis):** Caches hot video metadata, manifest URLs, and write-behind view counters so origin SQL handles tiny traffic.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    CREATORS ||--o{ VIDEOS : "uploads"
    VIDEOS ||--o| UPLOAD_SESSIONS : "ingested_via"
    VIDEOS ||--o{ TRANSCODE_JOBS : "processed_by"
    VIDEOS ||--o{ VIDEO_RENDITIONS : "has_variants"

    CREATORS {
        bigint creator_id PK
        varchar handle UK
        varchar tier
        timestamp created_at
    }

    VIDEOS {
        bigint video_id PK
        bigint creator_id FK
        varchar title
        int duration_sec
        varchar status
        varchar raw_s3_key
        varchar master_manifest_url
        bigint view_count
        timestamp created_at
        timestamp updated_at
    }

    UPLOAD_SESSIONS {
        uuid upload_id PK
        bigint video_id FK
        varchar s3_multipart_id
        int total_parts
        int uploaded_parts
        varchar status
        timestamp expires_at
    }

    TRANSCODE_JOBS {
        uuid job_id PK
        bigint video_id FK
        varchar stage
        int gop_index
        varchar target_profile
        varchar status
        smallint attempt_count
        timestamp updated_at
    }

    VIDEO_RENDITIONS {
        bigint rendition_id PK
        bigint video_id FK
        varchar resolution
        varchar codec
        int bitrate_kbps
        varchar playlist_s3_key
        bigint size_bytes
        varchar status
    }
```

#### SQL DDL (Sharded PostgreSQL by `video_id`)

```sql
CREATE TABLE videos (
    video_id            BIGINT PRIMARY KEY,          -- Snowflake ID for even hash sharding
    creator_id          BIGINT NOT NULL,
    title               VARCHAR(200) NOT NULL,
    description         TEXT,
    duration_sec        INT CHECK (duration_sec >= 0),
    status              VARCHAR(24) NOT NULL DEFAULT 'UPLOADING'
                        CHECK (status IN ('UPLOADING', 'PROCESSING', 'PARTIAL_READY', 'READY', 'FAILED')),
    raw_s3_key          VARCHAR(512) NOT NULL,
    master_manifest_url VARCHAR(512),
    view_count          BIGINT NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Creator studio dashboard: newest videos by a creator
CREATE INDEX idx_videos_creator_created
    ON videos (creator_id, created_at DESC);

-- Recovery sweeper: find stalled uploads or processing jobs
CREATE INDEX idx_videos_status_updated
    ON videos (status, updated_at)
    WHERE status IN ('UPLOADING', 'PROCESSING');

CREATE TABLE upload_sessions (
    upload_id           UUID PRIMARY KEY,
    video_id            BIGINT NOT NULL UNIQUE REFERENCES videos(video_id) ON DELETE CASCADE,
    s3_multipart_id     VARCHAR(256) NOT NULL,
    total_parts         INT NOT NULL CHECK (total_parts > 0),
    uploaded_parts      INT NOT NULL DEFAULT 0,
    parts_etag_json     JSONB NOT NULL DEFAULT '{}'::jsonb,
    status              VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
                        CHECK (status IN ('ACTIVE', 'COMPLETED', 'ABORTED')),
    expires_at          TIMESTAMPTZ NOT NULL
);

CREATE TABLE video_renditions (
    rendition_id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    video_id            BIGINT NOT NULL REFERENCES videos(video_id) ON DELETE CASCADE,
    resolution          VARCHAR(16) NOT NULL,        -- '360p', '720p', '1080p', '4K'
    codec               VARCHAR(16) NOT NULL,        -- 'h264', 'vp9', 'av1'
    bitrate_kbps        INT NOT NULL CHECK (bitrate_kbps > 0),
    playlist_s3_key     VARCHAR(512) NOT NULL,
    size_bytes          BIGINT NOT NULL DEFAULT 0,
    status              VARCHAR(16) NOT NULL DEFAULT 'READY',
    UNIQUE (video_id, resolution, codec)
);

-- Playback API loads all playable variants for a video in one index scan
CREATE INDEX idx_renditions_video_ready
    ON video_renditions (video_id, status)
    INCLUDE (resolution, codec, bitrate_kbps, playlist_s3_key);

CREATE TABLE transcode_jobs (
    job_id              UUID PRIMARY KEY,
    video_id            BIGINT NOT NULL REFERENCES videos(video_id) ON DELETE CASCADE,
    stage               VARCHAR(24) NOT NULL,        -- 'INSPECT', 'SPLIT_GOP', 'ENCODE', 'PACKAGE'
    gop_index           INT NOT NULL DEFAULT 0,
    target_profile      VARCHAR(32) NOT NULL,        -- e.g. '1080p_h264'
    status              VARCHAR(16) NOT NULL DEFAULT 'PENDING'
                        CHECK (status IN ('PENDING', 'RUNNING', 'SUCCEEDED', 'FAILED')),
    attempt_count       SMALLINT NOT NULL DEFAULT 0,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (video_id, stage, gop_index, target_profile)
);

CREATE INDEX idx_transcode_jobs_video_status
    ON transcode_jobs (video_id, status);
```

#### Object Storage (S3) & Redis Key Schemas

| Store | Key / Path Pattern | Value / Payload | TTL & Partitioning Rationale |
| :--- | :--- | :--- | :--- |
| **Raw S3 Bucket** | `s3://raw-uploads/{hash_prefix}/{video_id}/source.mp4` | Raw multipart upload binary | 4-char hash prefix avoids S3 prefix hotspots; lifecycle policy moves raw files to Glacier after 30 days. |
| **Encoded S3 + CDN** | `s3://encoded-media/{video_id}/master.m3u8` and `.../{video_id}/{codec}_{res}/seg_{0001..N}.m4s` | Immutable HLS/DASH manifests + 4s fMP4 segments | Immutable segment URLs allow `Cache-Control: public, max-age=31536000, immutable` on CDN & ISP appliances. |
| **Redis Playback Cache** | `vid:meta:{video_id}` | JSON `{title, duration_sec, status, master_manifest_url, renditions}` | TTL **15 min** (cache-aside); absorbs 99% of `GET /playback` reads before SQL. |
| **Redis View Buffer** | `vid:views:delta:{video_id}` | Atomic `INCR` integer counter | Flushed to SQL in batch every **30 seconds** to avoid row-lock contention on viral videos. |

**Sharding & indexing rationale:** Shard `videos`, `video_renditions`, and `transcode_jobs` together by `hash(video_id)` so every write during upload/transcoding and every read during playback stays local to **one shard** with zero distributed joins. The `UNIQUE (video_id, stage, gop_index, target_profile)` constraint makes GOP worker retries idempotent.

### UML Design

#### Core Domain & Service Class Diagram

```mermaid
classDiagram
    class UploadService {
        +initUpload(creatorId, meta) UploadSession
        +completeUpload(videoId, parts) void
        +abortExpiredUploads() int
    }

    class UploadSession {
        +string uploadId
        +int videoId
        +string s3MultipartId
        +int totalParts
        +string status
        +verifyAllPartsUploaded() bool
    }

    class Video {
        +int videoId
        +int creatorId
        +string title
        +int durationSec
        +string status
        +string masterManifestUrl
        +markPartialReady() void
        +markReady(manifestUrl) void
    }

    class VideoRendition {
        +string resolution
        +string codec
        +int bitrateKbps
        +string playlistS3Key
    }

    class TranscodeOrchestrator {
        +buildDag(videoId, rawKey) TranscodeDAG
        +dispatchReadyTasks(dag) void
        +onTaskComplete(jobId) void
    }

    class TranscodeWorker {
        +inspectAndSplitGops(rawKey) string[]
        +encodeGop(gopKey, profile) string
        +packageManifests(videoId) string
    }

    class ABRPlayerClient {
        +float bufferSec
        +float measuredKbps
        +loadMasterManifest(url) void
        +selectNextBitrate() VideoRendition
        +fetchSegment(segIndex) bytes
    }

    UploadService --> UploadSession : manages
    UploadService --> Video : creates
    UploadService ..> TranscodeOrchestrator : enqueues via Kafka
    Video "1" *-- "0..*" VideoRendition : contains
    TranscodeOrchestrator --> TranscodeWorker : dispatches GOP tasks
    ABRPlayerClient --> VideoRendition : selects dynamically
```

#### Critical Flow: Resumable Upload, DAG Transcoding & ABR Playback

```mermaid
sequenceDiagram
    participant C as Creator App
    participant U as Upload API & MetaDB
    participant S3 as S3 (Raw & Encoded)
    participant DAG as DAG Workers (FFmpeg)
    participant CDN as CDN Edge / ISP
    participant V as Viewer ABR Player

    C->>U: POST /v1/videos/init-upload
    U-->>C: video_id + pre-signed multipart URLs
    loop Parallel 16 MB Parts (Resumable)
        C->>S3: PUT part N (ETag returned)
    end
    C->>U: POST /v1/videos/{id}/complete-upload
    U->>S3: CompleteMultipartUpload
    U->>DAG: Enqueue VideoUploadedEvent (Kafka)
    DAG->>S3: Inspect raw file & split into 4s GOPs
    par Parallel Fan-Out Encoding
        DAG->>S3: Encode GOPs -> 360p & 720p (High Priority)
        DAG->>S3: Encode GOPs -> 1080p & 4K (Background)
    end
    DAG->>S3: Write master.m3u8 & variant playlists
    DAG->>U: UPDATE videos SET status = 'READY'
    V->>U: GET /v1/videos/{id}/playback
    U-->>V: Metadata + CDN master.m3u8 URL
    V->>CDN: GET /master.m3u8
    CDN-->>V: Bitrate ladder (360p..4K)
    V->>CDN: GET /1080p/seg_0001.m4s (fast Wi-Fi)
    Note over V: Bandwidth drops & buffer < 4s
    V->>CDN: GET /360p/seg_0002.m4s (ABR downshift)
```

### High-Level Architecture

```mermaid
flowchart LR
    Creator["Creator App"] -.->|Resumable Chunked Upload| RawS3[("Raw Video Storage (S3)")]
    Creator --> UploadAPI["Upload & Metadata API"]
    UploadAPI --> MetaDB[("Video Metadata DB")]
    UploadAPI --> MQ["Transcoding Job Queue (Kafka)"]
    MQ --> DAG["DAG Transcoding Workers (FFmpeg Cluster)"]
    RawS3 --> DAG
    DAG --> EncS3[("Encoded Segments + Manifests (S3)")]
    DAG -->|Mark Ready| MetaDB
    EncS3 --> CDN["Global CDN + ISP Open Connect Appliances"]
    Viewer["Viewer Player (HLS / DASH ABR)"] --> CDN
    Viewer --> UploadAPI
```

**End-to-end flow:** The creator uploads raw chunks directly to `Raw Video Storage` using resumable multipart URLs. Once complete, `Upload API` drops a job onto Kafka. The `DAG Transcoding Workers` split, encode, and package the video into `Encoded Segments`, update `Metadata DB` to `READY`, and viewers stream segments from the nearest `CDN` edge.

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Resumable Chunked Uploads

A 4 GB creator video over home Wi-Fi will almost certainly hit a brief network blip. Never upload it in one giant HTTP `POST`.
- Slice the file into **8–16 MB parts** on the client and upload them in parallel via **S3 Multipart Pre-Signed URLs**.
- The client tracks uploaded `part_number` + `ETag` checksums locally. If Wi-Fi drops at 73%, it simply resumes at part 74 without re-uploading a single finished megabyte.

### 2. Async DAG Transcoding Pipeline (Parallel GOP Encoding)

Encoding a 2-hour 4K movie sequentially on one server takes **hours**. Instead, model transcoding as a **Directed Acyclic Graph (DAG)** of small, parallel tasks!

1. **Inspection & Audio Split:** Verify container format, strip audio track, and run copyright/safety checks.
2. **GOP Splitting:** Slice the video at keyframe boundaries (**Groups of Pictures / GOPs**, every 2–6 seconds) so every slice decodes independently.
3. **Parallel Fan-Out Encoding:** Dispatch all slices across 100 worker machines simultaneously to encode 360p, 720p, 1080p, and 4K in minutes instead of hours!
4. **Merge & Package:** Stitch segment indexes, generate HLS/DASH manifests and preview thumbnails, and publish to Encoded S3.

```mermaid
flowchart LR
    Raw["Raw Upload (1080p / 4K)"] --> Inspect["Inspect + Split Audio & GOPs"]
    Inspect --> G1["GOP 1 (0-4s)"]
    Inspect --> G2["GOP 2 (4-8s)"]
    Inspect --> G3["GOP 3 (8-12s)"]
    Inspect --> Aud["Audio Track + Thumbnails"]
    G1 --> E1["Encode 360p / 720p / 1080p"]
    G2 --> E2["Encode 360p / 720p / 1080p"]
    G3 --> E3["Encode 360p / 720p / 1080p"]
    E1 --> Pkg["Manifest Packager (HLS .m3u8 / DASH .mpd)"]
    E2 --> Pkg
    E3 --> Pkg
    Aud --> Pkg
    Pkg --> Ready["Publish to S3 & Notify Creator"]
```

**Pro optimization:** Prioritize encoding **360p/720p first** so the video becomes watchable within seconds, while slow **4K / AV1** variants finish in the background.

### 3. Adaptive Bitrate Streaming (HLS / DASH)

Viewers switch from gigabit Wi-Fi to a shaky subway tunnel mid-video. Sending one giant `.mp4` file causes endless buffering spinners.

With **HLS (Apple)** or **MPEG-DASH**, the player first downloads a tiny **Master Manifest** listing available bitrates (e.g., 360p @ 800 kbps, 720p @ 2.5 Mbps, 1080p @ 5 Mbps, 4K @ 15 Mbps). Every 4 seconds, the client's **ABR (Adaptive Bitrate) algorithm** measures recent download throughput and current buffer length:
- **Network drops?** Instantly request `seg_0015` from the `360p` playlist so playback never stalls.
- **Network recovers?** Smoothly upgrade `seg_0016` back to `1080p`.

### 4. CDN Edge Caching vs. ISP Appliances vs. Cold Long-Tail Storage

Video traffic follows a brutal **Pareto (80/20) distribution**: the top 5% of popular videos drive **80%+ of all views**, while millions of obscure videos get 1 view per year.

| Storage / Delivery Tier | What Lives Here | Latency & Cost | Best For |
| :--- | :--- | :--- | :--- |
| **ISP Appliances (Netflix Open Connect)** | Top ~1–5% hottest titles pushed overnight during off-peak hours | Ultra-low latency; near-zero transit fees | Blockbuster shows & viral hits |
| **Commercial CDN Edge PoPs** | Popular & trending videos cached on first miss (LRU/LFU) | Low latency; moderate egress cost | Top 20% active catalog |
| **Origin Object Storage (S3 Standard / IA)** | Full catalog + cold long-tail videos | Higher latency; cheapest storage | Millions of niche / old uploads |

**Smart cost saver:** For cold long-tail videos with almost zero views, don't pre-transcode expensive AV1/4K codecs upfront—transcode only popular resolutions at upload time, and lazily transcode rare formats only if the video goes viral!

---

## Easy way to remember this

Think of a **giant restaurant kitchen paired with neighborhood delivery fridges**. When a raw recipe arrives (upload), **20 line cooks chop and cook separate slices in parallel** into small, medium, and large meal boxes (**DAG GOP transcoding**). Drivers serve hungry customers from the **corner fridge stocked with top dishes** (**CDN / ISP Open Connect**), and if traffic slows down, the customer seamlessly gets a lighter box without missing a bite (**HLS/DASH Adaptive Bitrate**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Async DAG Video Transcoding Pipeline Simulator

```python
from collections import defaultdict, deque


class TranscodeDAG:
    def __init__(self):
        self.deps = defaultdict(set)      # task -> prerequisites
        self.children = defaultdict(list) # task -> dependent tasks
        self.all_tasks = set()

    def add_edge(self, upstream, downstream):
        self.all_tasks.add(upstream)
        self.all_tasks.add(downstream)
        self.deps[downstream].add(upstream)
        self.children[upstream].append(downstream)

    def run_parallel_waves(self):
        in_degree = {t: len(self.deps[t]) for t in self.all_tasks}
        ready = deque(sorted(t for t, deg in in_degree.items() if deg == 0))
        waves = []
        done = 0

        while ready:
            wave = list(ready)  # all tasks in a wave execute in parallel!
            ready.clear()
            waves.append(wave)
            done += len(wave)
            next_ready = []
            for task in wave:
                for child in self.children[task]:
                    in_degree[child] -= 1
                    if in_degree[child] == 0:
                        next_ready.append(child)
            ready.extend(sorted(next_ready))

        assert done == len(self.all_tasks), "Cycle detected in DAG!"
        return waves


dag = TranscodeDAG()
dag.add_edge("inspect_raw", "split_gops")
dag.add_edge("inspect_raw", "extract_audio")

# 3 GOPs x 2 resolutions = 6 parallel encode tasks in one wave!
for gop in ("gop1", "gop2", "gop3"):
    for res in ("360p", "1080p"):
        encode_task = f"encode_{gop}_{res}"
        dag.add_edge("split_gops", encode_task)
        dag.add_edge(encode_task, "package_hls_manifest")

dag.add_edge("extract_audio", "package_hls_manifest")

waves = dag.run_parallel_waves()
assert waves[0] == ["inspect_raw"]
assert set(waves[1]) == {"extract_audio", "split_gops"}
assert len(waves[2]) == 6  # all 6 GOP encodes ran concurrently!
assert waves[3] == ["package_hls_manifest"]
print(f"Lab A PASS: Executed 10 DAG tasks in {len(waves)} parallel waves (max concurrency={len(waves[2])})")
```

### Lab B: Adaptive Bitrate (ABR) Player & Hot/Cold CDN Tier Router

```python
RENDITIONS = [
    ("360p", 800),    # kbps
    ("720p", 2500),
    ("1080p", 5000),
    ("4K", 15000),
]


def choose_bitrate(measured_kbps, buffer_sec):
    # Conservative safety factor (0.8x); drop aggressively if buffer < 4s
    usable = measured_kbps * (0.5 if buffer_sec < 4 else 0.8)
    chosen = RENDITIONS[0]
    for label, rate in RENDITIONS:
        if rate <= usable:
            chosen = (label, rate)
    return chosen[0]


class VideoDeliveryRouter:
    def __init__(self, isp_hot_set, cdn_cache):
        self.isp_hot_set = set(isp_hot_set)
        self.cdn_cache = set(cdn_cache)

    def serve_segment(self, video_id, seg_id):
        if video_id in self.isp_hot_set:
            return "ISP_APPLIANCE"
        if video_id in self.cdn_cache:
            return "CDN_EDGE"
        self.cdn_cache.add(video_id)  # cache on first miss
        return "ORIGIN_S3"


# Simulate ABR adapting to network drop and recovery
network_trace = [(20000, 10), (7000, 8), (1200, 2), (9000, 6)]
qualities = [choose_bitrate(bw, buf) for bw, buf in network_trace]
assert qualities == ["4K", "1080p", "360p", "1080p"]

# Simulate tiered CDN routing for hot vs. cold videos
router = VideoDeliveryRouter(isp_hot_set={"vid_viral_1"}, cdn_cache={"vid_trending_2"})
assert router.serve_segment("vid_viral_1", 1) == "ISP_APPLIANCE"
assert router.serve_segment("vid_trending_2", 1) == "CDN_EDGE"
assert router.serve_segment("vid_cold_99", 1) == "ORIGIN_S3"
assert router.serve_segment("vid_cold_99", 2) == "CDN_EDGE"  # cached after first miss!
print(f"Lab B PASS: ABR trace={qualities}; ISP/CDN/Origin routing verified")
```

### 3 quick variations to try

1. **Priority DAG scheduling:** Assign higher priority to `360p` and `720p` tasks so a "quick preview manifest" publishes before `4K` finishes.
2. **Smooth ABR anti-oscillation:** Prevent the player from jumping up more than one quality tier per segment (e.g., `360p -> 720p -> 1080p`) so quality does not flicker.
3. **LRU eviction on `cdn_cache`:** Use `collections.OrderedDict` with capacity 2 so cold videos get evicted when the CDN edge cache fills up.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How does Netflix warm up ISP Open Connect appliances without clogging daytime internet?**  
   Netflix predicts tomorrow's top regional hits using viewing trends and pushes encoded files to ISP appliances **overnight during off-peak hours (2 AM–6 AM)** when ISP transit links are nearly idle.

2. **How do you prevent copyrighted movies or illegal content from going live?**  
   Add an automated **Content Safety & Audio/Video Fingerprinting node** inside the transcoding DAG (similar to YouTube Content ID). It extracts audio/frame fingerprints, matches them against a rights-holder database, and blocks or flags violations before publishing.

3. **Why not store all encoded video segments inside a distributed database like Cassandra?**  
   Databases are optimized for small, indexed records—not gigabytes of sequential binary blobs. Object Storage (S3/GCS) is 5×–10× cheaper per terabyte, scales to exabytes effortlessly, and integrates natively with global CDNs.

4. **How do you handle a creator uploading a corrupted video or a worker crashing mid-transcode?**  
   Every DAG task is **stateless and idempotent** with a retry limit (e.g., 3 retries). If a worker dies mid-GOP, another worker retries just that 4-second GOP. If the raw file fails FFmpeg inspection with a non-retryable codec error, mark the video `FAILED` with a clear message and send it to a Dead-Letter Queue.

5. **How do you optimize storage costs for a 10-billion-video archive?**  
   Use **per-title encoding** (cartoons need much lower bitrate than fast-action sports for the same visual quality), skip expensive AV1/4K encodes for videos with tiny view counts, and move untouched raw uploads into cold archive storage (Glacier).

---

## 30-second chapter cheat sheet

- **Two distinct systems:** Write-heavy **Upload & Transcoding Pipeline** vs. massive 25+ Tbps read-heavy **Streaming Edge**.
- **Uploads:** Client splits raw files into **resumable multipart chunks** uploaded directly to Raw S3 via pre-signed URLs.
- **Transcoding:** Async **DAG pipeline** splits video into independent **GOPs**, encodes multiple bitrates in parallel, and outputs **HLS/DASH manifests**.
- **Playback:** Client **ABR algorithm** switches segment quality (360p–4K) dynamically every 2–6 seconds to prevent buffering.
- **Scale & cost:** Serve hot videos from **ISP Open Connect appliances & CDN Edge PoPs**; keep cold long-tail videos on Origin S3 and transcode expensive codecs lazily.

**Next chapter — Practice 12 — Design a Ride-Hailing System (Uber / Lyft).**

---

## Technical References

- [Netflix TechBlog: High Quality Video Encoding at Scale (Per-Title & Chunked Encoding)](https://netflixtechblog.com/high-quality-video-encoding-at-scale-d159db052746)
- [Netflix Open Connect Overview](https://openconnect.netflix.com/en/)
- [RFC 8216: HTTP Live Streaming (HLS)](https://datatracker.ietf.org/doc/html/rfc8216)
- [MPEG-DASH Overview (DASH Industry Forum)](https://dashif.org/about/)
- [Cloudflare Learning: What is Adaptive Bitrate Streaming?](https://www.cloudflare.com/learning/video/what-is-adaptive-bitrate-streaming/)
