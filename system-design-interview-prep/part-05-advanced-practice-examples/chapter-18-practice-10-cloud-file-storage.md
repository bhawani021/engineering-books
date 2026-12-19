# Chapter 18 — Practice 10 — Design Cloud File Storage & Sync (Google Drive / Dropbox)

*System Design Interview Preparation: From Zero to Offer · Part 5 — Advanced Practice Examples (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 18 of 60 · Practice 10 of 50 (Level 3 — Advanced) · Previously: Distributed Web Crawler · Now: Cloud File Storage & Sync · Next: Video Streaming Platform (YouTube / Netflix)  
> **One-sentence big idea:** Split every file into 4 MB SHA-256 content-addressed chunks stored directly in Object Storage via pre-signed URLs, track folder structure and versions in an ACID Metadata DB, and sync only changed chunks across devices with conflict forking.

---

## Step 1 (R): Clarifying Requirements

Cloud file storage looks simple on the surface—upload a file, download a file—until you deal with a 5 GB video edited on a flaky Wi-Fi connection across three laptops. Clarify scope upfront.

**Functional requirements:**
- **Upload & download files:** Support small documents and large multi-gigabyte files cleanly.
- **Automatic multi-device sync:** When Alice edits a file on her laptop, her phone and tablet receive the update within seconds.
- **Delta sync & deduplication:** Changing one paragraph in a 100 MB slide deck must not re-upload all 100 MB.
- **Offline edits & conflict handling:** Users can edit files on a plane; when reconnected, no user's work is silently overwritten.
- **File versioning & sharing:** Users can view or restore older revisions and share folders with teammates.

**Non-functional requirements:**
- **High durability:** Zero lost files (11 nines—99.999999999%—via replicated Object Storage).
- **Strong consistency for metadata:** Folder trees, filenames, and version pointers must never look half-updated.
- **Low bandwidth usage:** Compress and deduplicate blocks before sending them over the wire.
- **High availability & resumable transfers:** Interrupted uploads must resume from the last finished chunk.

**Out of scope:** Real-time character-by-character collaborative editing inside Google Docs (that uses OT/CRDTs), full-text search inside PDFs, and antivirus scanning internals.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a service with **50 million daily active users (DAU)** and **500 million total users**.

- **Write traffic (file edits/uploads):** Suppose each DAU uploads or edits **2 files/day** on average → **100 million uploads/day**.
  - Average write QPS: 100M / 86,400 ≈ **1,160 uploads/sec** (Peak ~**3,500/sec**).
- **Storage volume:** Suppose average file size is **5 MB** (after deduplication and compression).
  - Daily new storage: 100M × 5 MB = **500 TB/day** (~180 PB/year).
- **Chunk count:** Splitting files into **4 MB chunks** means a 100 MB file becomes **25 chunks**. Each chunk has a 32-byte SHA-256 hash.
- **Metadata size:** Storing 100 billion file/chunk metadata rows at ~500 bytes each takes ~**50 TB**—easily sharded across a relational Metadata DB cluster.

The math proves two critical design choices immediately: **never push file bytes through your application servers**, and **never store raw blobs inside SQL**.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core REST + Sync APIs

- `POST /v1/files/upload-plan` — Client sends `{ "path": "/docs/report.pdf", "parent_rev": 4, "chunk_hashes": ["sha256_a", "sha256_b"] }`. Server replies with which hashes already exist and **pre-signed S3 upload URLs** for missing chunks.
- `POST /v1/files/commit` — Client commits `{ "file_id", "parent_rev": 4, "chunk_hashes": [...] }` after S3 uploads succeed. Server atomically creates revision `5`.
- `GET /v1/sync/changes?cursor=rev_9821` — Long-poll or WebSocket stream returning all file metadata changes since the device's last cursor.
- `POST /v1/files/download-plan` — Given a `file_id` and `rev`, returns pre-signed S3/CDN download URLs for chunks the client does not already have locally.

### Detailed Database & Storage Schema Design

Split **Metadata** (strict ACID relational DB like PostgreSQL/MySQL, sharded by `namespace_id`) from **Block Storage** (immutable 4 MB chunks in Amazon S3 / GCS) and **Redis** (short-lived upload plans, hot folder caches, and sync pub/sub notifications).

```mermaid
erDiagram
    NAMESPACES ||--o{ FILES : contains
    NAMESPACES ||--o{ SYNC_JOURNAL : logs
    NAMESPACES ||--o{ DEVICES : synced_by
    FILES ||--|{ FILE_VERSIONS : tracks
    FILE_VERSIONS ||--|{ VERSION_CHUNKS : composed_of
    CHUNKS ||--o{ VERSION_CHUNKS : referenced_by

    NAMESPACES {
        bigint namespace_id PK
        bigint owner_user_id
        bigint latest_journal_seq
        timestamp created_at
    }
    FILES {
        uuid file_id PK
        bigint namespace_id FK
        uuid parent_folder_id
        varchar name
        boolean is_folder
        int latest_rev
        boolean is_deleted
        timestamp updated_at
    }
    FILE_VERSIONS {
        uuid file_id PK
        int rev PK
        bigint size_bytes
        varchar author_device_id
        char content_sha256
        timestamp created_at
    }
    CHUNKS {
        char chunk_hash PK
        text s3_key
        int compressed_bytes
        int raw_bytes
        bigint ref_count
        timestamp created_at
    }
    VERSION_CHUNKS {
        uuid file_id PK
        int rev PK
        int chunk_index PK
        char chunk_hash FK
    }
    SYNC_JOURNAL {
        bigint namespace_id PK
        bigint seq_id PK
        uuid file_id FK
        int rev
        varchar op_type
        timestamp created_at
    }
    DEVICES {
        varchar device_id PK
        bigint namespace_id FK
        bigint last_synced_seq
        timestamp last_seen_at
    }
```

#### 1. Sharded ACID Metadata Schema (PostgreSQL — Sharded by `namespace_id`)

```sql
CREATE TABLE namespaces (
    namespace_id        BIGINT PRIMARY KEY,
    owner_user_id       BIGINT NOT NULL,
    latest_journal_seq  BIGINT NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE files (
    file_id           UUID PRIMARY KEY,
    namespace_id      BIGINT NOT NULL REFERENCES namespaces(namespace_id),
    parent_folder_id  UUID,
    name              VARCHAR(255) NOT NULL,
    is_folder         BOOLEAN NOT NULL DEFAULT FALSE,
    latest_rev        INT NOT NULL DEFAULT 0,   -- optimistic concurrency lock column
    is_deleted        BOOLEAN NOT NULL DEFAULT FALSE,
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Enforce unique active filenames inside every folder while allowing soft-deleted Trash entries
CREATE UNIQUE INDEX idx_files_active_path
    ON files (namespace_id, parent_folder_id, name)
    WHERE is_deleted = FALSE;

CREATE TABLE file_versions (
    file_id           UUID NOT NULL REFERENCES files(file_id),
    rev               INT NOT NULL,
    size_bytes        BIGINT NOT NULL,
    author_device_id  VARCHAR(64) NOT NULL,
    content_sha256    CHAR(64) NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (file_id, rev)
);

-- Content-addressed block catalog (scoped per org/workspace or globally with convergent encryption)
CREATE TABLE chunks (
    chunk_hash        CHAR(64) PRIMARY KEY,
    s3_key            TEXT NOT NULL,
    compressed_bytes  INT NOT NULL,
    raw_bytes         INT NOT NULL,
    ref_count         BIGINT NOT NULL DEFAULT 1,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Ordered mapping from a file revision to its 4 MB chunk sequence
CREATE TABLE version_chunks (
    file_id      UUID NOT NULL,
    rev          INT NOT NULL,
    chunk_index  INT NOT NULL,
    chunk_hash   CHAR(64) NOT NULL REFERENCES chunks(chunk_hash),
    PRIMARY KEY (file_id, rev, chunk_index),
    FOREIGN KEY (file_id, rev) REFERENCES file_versions(file_id, rev)
);

-- Monotonic per-namespace changelog powering cursor-based multi-device sync
CREATE TABLE sync_journal (
    namespace_id  BIGINT NOT NULL REFERENCES namespaces(namespace_id),
    seq_id        BIGINT NOT NULL,
    file_id       UUID NOT NULL,
    rev           INT NOT NULL,
    op_type       VARCHAR(16) NOT NULL CHECK (op_type IN ('UPSERT', 'DELETE', 'RENAME', 'FORK')),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (namespace_id, seq_id)
);

CREATE INDEX idx_sync_journal_cursor ON sync_journal (namespace_id, seq_id ASC);
```

#### 2. Object Storage (S3) & Redis Key Layouts

| Storage Tier | Key / Path Format | Stored Value | Sharding & TTL Strategy |
| :--- | :--- | :--- | :--- |
| **Object Storage (S3)** | `s3://cloud-blocks/{sha256[0:2]}/{sha256[2:4]}/{sha256}.blk.zst` | Immutable compressed 4 MB chunk bytes | 2-level hex prefix spreads keys evenly across S3 partitions; lifecycle rules archive cold chunks to Glacier |
| **Upload Plan Cache (Redis)** | `upload_plan:{plan_id}` | JSON `{file_id, parent_rev, expected_hashes}` | `15m` TTL matching pre-signed S3 PUT URL expiration |
| **Hot Folder Cache (Redis)** | `folder:{namespace_id}:{folder_id}` | Serialized child file list | `300s` TTL; invalidated on every committed `sync_journal` event |
| **Sync Pub/Sub (Redis/Kafka)** | Channel `sync:ns:{namespace_id}` | Lightweight `{seq_id, file_id, rev}` wakeup | Fans out to Long-Poll / WebSocket gateways holding other devices |

**Sharding & query-access justification:** Co-locating `namespaces`, `files`, `file_versions`, `version_chunks`, and `sync_journal` on the **same SQL shard keyed by `namespace_id`** lets `/commit` verify `latest_rev == parent_rev`, insert the new revision, and append the `sync_journal` row inside **one single-shard ACID transaction**—zero distributed two-phase commit overhead!

### High-Level Architecture

```mermaid
flowchart LR
    Client["Desktop / Mobile Sync Client (Watcher + Chunker)"] --> LB["API Gateway / LB"]
    LB --> MetaAPI["Metadata & Block Service"]
    MetaAPI --> MetaDB[("Metadata DB (Sharded ACID SQL)")]
    MetaAPI --> Cache[("Redis Metadata Cache")]
    Client -.->|Direct Pre-Signed Upload / Download| S3[("Object Storage / S3 (4 MB Chunks)")]
    MetaAPI --> Queue["Change Event Queue (Kafka)"]
    Queue --> Notif["Sync Notification Service (Long-Poll / WS)"]
    Notif -.->|Push Sync Trigger| OtherDev["Other User Devices"]
```

**End-to-end flow:** The client's local file watcher detects a save, splits the file into 4 MB chunks, hashes each chunk with SHA-256, and asks `Metadata & Block Service` which chunks are missing. The client uploads only the missing chunks **directly to S3** via pre-signed URLs, then calls `/commit`. The Metadata DB records the new version in one ACID transaction and publishes an event so `Sync Notification Service` wakes up all other devices.

### UML Design: Core Classes & Delta-Sync + Conflict Forking Flow

The class diagram below shows how the local sync agent (`SyncClient`, `FileChunker`) separates heavy chunk transfers (`BlockStorageGateway` / S3) from atomic metadata versioning (`MetadataService`, `MetadataRepository`) and real-time wakeups (`SyncNotificationService`).

```mermaid
classDiagram
    class SyncClient {
        +string deviceId
        +bigint lastSyncedSeq
        +onLocalFileSaved(path)
        +syncDownstreamChanges()
        +resolveConflictByFork(path, localChunks)
    }

    class FileChunker {
        +int chunkSizeBytes
        +splitAndHash(fileBytes) List~ChunkSlice~
        +compress(chunkBytes) bytes
    }

    class MetadataService {
        +createUploadPlan(nsId, path, parentRev, hashes) UploadPlan
        +commitVersion(nsId, fileId, parentRev, hashes, deviceId) CommitResult
        +pollChanges(nsId, afterSeq, limit) List~JournalEntry~
        +createDownloadPlan(fileId, rev, localHashes) DownloadPlan
    }

    class BlockStorageGateway {
        +signPutUrl(chunkHash, ttlSec) string
        +signGetUrl(chunkHash, ttlSec) string
        +verifyObjectExists(chunkHash) bool
    }

    class MetadataRepository {
        +findExistingChunks(hashes) Set~string~
        +commitAtomic(fileId, parentRev, newChunks) CommitResult
        +appendJournal(nsId, fileId, rev, opType) bigint
    }

    class SyncNotificationService {
        +publishChange(nsId, seqId, fileId, rev)
        +notifyOnlineDevices(nsId, seqId)
    }

    SyncClient --> FileChunker : chunks & hashes files
    SyncClient --> MetadataService : control-plane JSON
    SyncClient ..> BlockStorageGateway : direct S3 pre-signed PUT/GET
    MetadataService --> BlockStorageGateway : signs URLs
    MetadataService --> MetadataRepository : single-shard ACID Tx
    MetadataService --> SyncNotificationService : wakes other devices
```

The sequence diagram below traces **offline edits, chunked delta-sync, optimistic-lock conflict detection, and safe conflict forking** when Alice and Bob both modify `report.pdf` starting from `rev=4`:

```mermaid
sequenceDiagram
    participant Alice as Alice-Laptop (rev=4)
    participant Bob as Bob-Phone (Offline rev=4)
    participant API as Metadata Service + SQL
    participant S3 as Object Storage (S3)
    participant Notif as Sync Notification Service

    Note over Alice,Bob: Both edited chunk #2 of report.pdf while Bob was offline
    Alice->>API: POST /upload-plan (parent_rev=4, hashes=[h1, h2_alice, h3])
    API-->>Alice: Missing=[h2_alice] + pre-signed PUT URL
    Alice->>S3: PUT h2_alice directly (delta sync: 4 MB only)
    Alice->>API: POST /commit (parent_rev=4, hashes=[h1, h2_alice, h3])
    API->>API: ACID Tx: latest_rev==4 -> update to rev=5, journal seq=9822
    API-->>Alice: 200 OK (rev=5)
    API->>Notif: Publish ns change (seq=9822)

    Note over Bob: Bob reconnects and attempts to commit his offline edit
    Bob->>API: POST /upload-plan (parent_rev=4, hashes=[h1, h2_bob, h3])
    API-->>Bob: Missing=[h2_bob] + pre-signed PUT URL
    Bob->>S3: PUT h2_bob directly
    Bob->>API: POST /commit (parent_rev=4, hashes=[h1, h2_bob, h3])
    API-->>Bob: 409 Conflict (server latest_rev=5)
    Bob->>API: GET /sync/changes?cursor=9821 & download h2_alice from S3
    Bob->>API: POST /commit fork "report (Bob-Phone conflicted copy).pdf" (rev=1)
    API-->>Bob: 200 OK (forked cleanly, journal seq=9823 -> zero work lost)
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. 4 MB Chunking, SHA-256 Deduplication & Delta Sync

Never upload a whole file when one chunk changes. On the client:
1. Split the file into **4 MB blocks** (small enough for fast retries and delta sync, large enough to keep metadata overhead tiny).
2. Compute a **SHA-256 hash** of each block and compress it (e.g., zstd/gzip).
3. Ask the server: *"Which of these hashes do you already have?"*
4. Upload **only the missing chunks** (Delta Sync). If Bob uploads the exact same 200 MB company PDF that Alice uploaded yesterday, **zero bytes** leave Bob's laptop—all chunk hashes already exist in S3 (**content-addressed deduplication**)!

### 2. Pre-Signed S3 Upload URLs (Control Plane vs. Data Plane)

If file bytes flowed through your API servers, uploading 500 TB/day would saturate web server NICs and RAM. Instead, separate the **Control Plane** (tiny JSON metadata calls) from the **Data Plane** (heavy bytes flowing directly between client and S3):

```mermaid
sequenceDiagram
    participant C as Sync Client
    participant API as Metadata Service
    participant DB as ACID Metadata DB
    participant S3 as Object Storage (S3)
    C->>API: POST /upload-plan (path, parent_rev=4, hashes=[h1, h2, h3])
    API->>DB: Check existing chunk hashes
    DB-->>API: h1, h3 exist; h2 is missing
    API-->>C: Missing=[h2] + Pre-signed S3 PUT URL for h2 (TTL 15m)
    C->>S3: PUT chunk h2 directly over HTTPS
    S3-->>C: 200 OK (ETag verified)
    C->>API: POST /commit (parent_rev=4, hashes=[h1, h2, h3])
    API->>DB: ACID Tx: verify latest_rev==4, insert rev=5, append sync_journal
    DB-->>API: Committed rev=5
    API-->>C: 200 OK (rev=5)
```

### 3. Chunking Strategy Trade-Offs

| Approach | How It Splits Files | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Whole-file upload** | No splitting | Dead simple | Tiny 1-byte edit re-uploads 500 MB; hard to resume |
| **Fixed-size chunks (4 MB)** | Cut every 4,194,304 bytes | Simple, fast, resumes cleanly, great for appends/in-place edits | Inserting 1 byte at offset 0 shifts every downstream boundary |
| **Content-Defined Chunking (Rabin / FastCDC)** | Rolling hash finds natural cut points | Handles byte insertions near start of file with ~95% dedup | Higher client CPU; variable chunk sizes |

**Interview tip:** Start with **fixed 4 MB chunks** (fast to explain and covers 90% of cases), then mention **Content-Defined Chunking (CDC)** as the pro-level upgrade for files with front insertions.

### 4. Offline Edits, Conflict Resolution & Sync Notifications

Suppose Alice and Bob both go offline with `report.pdf` at `rev = 4`. Both edit it and reconnect:
- **Alice commits first** with `parent_rev = 4`. The Metadata DB runs `UPDATE files SET latest_rev = 5 WHERE file_id = ? AND latest_rev = 4` (optimistic locking). It succeeds!
- **Bob commits second** with `parent_rev = 4`. The DB sees `latest_rev` is already `5` and returns `409 Conflict`.
- **Conflict Forking (Never lose data):** Bob's client does **not** overwrite Alice's file. Instead, it downloads `rev = 5` as `report.pdf` and saves Bob's local copy as `report (Bob's conflicted copy).pdf`, letting humans merge it safely.

For **sync notifications**, avoid aggressive client polling (which wastes battery and QPS). Use **Long Polling** (Dropbox's classic choice—works through strict corporate firewalls) or **WebSockets** to send a lightweight *"namespace changed, fetch from cursor 9821"* ping.

---

## Easy way to remember this

Think of a **LEGO instruction booklet stored in a shared warehouse**. Instead of mailing a whole assembled LEGO castle every time you swap one red brick, you keep one copy of each unique brick shape in the warehouse (**S3 content-addressed chunks**) and only mail the tiny instruction sheet listing brick IDs (**Metadata DB**). When two people change the castle offline, you keep both castles side-by-side instead of smashing one (**conflict forking**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: 4 MB-Style Chunking, SHA-256 Deduplication & Delta Sync

```python
import hashlib


class CloudBlockStorage:
    def __init__(self, chunk_size=16):  # 16 bytes simulates 4 MB chunks
        self.chunk_size = chunk_size
        self.s3_blocks = {}             # sha256 -> bytes
        self.bytes_uploaded = 0

    def chunk_file(self, data: bytes):
        chunks = []
        for i in range(0, len(data), self.chunk_size):
            part = data[i : i + self.chunk_size]
            h = hashlib.sha256(part).hexdigest()[:12]
            chunks.append((h, part))
        return chunks

    def upload_plan(self, hashes):
        # Return only hashes missing from S3 (dedup + delta sync)
        return [h for h in hashes if h not in self.s3_blocks]

    def upload_file(self, data: bytes):
        chunks = self.chunk_file(data)
        hashes = [h for h, _ in chunks]
        missing = set(self.upload_plan(hashes))
        uploaded_now = 0
        for h, part in chunks:
            if h in missing and h not in self.s3_blocks:
                self.s3_blocks[h] = part
                self.bytes_uploaded += len(part)
                uploaded_now += len(part)
        return hashes, uploaded_now

    def download_file(self, hashes):
        return b"".join(self.s3_blocks[h] for h in hashes)


store = CloudBlockStorage(chunk_size=16)

# 1. Alice uploads a 64-byte file (4 chunks)
v1_data = b"AAAAAAAAAAAAAAAA" + b"BBBBBBBBBBBBBBBB" + b"CCCCCCCCCCCCCCCC" + b"DDDDDDDDDDDDDDDD"
v1_hashes, up1 = store.upload_file(v1_data)
assert up1 == 64

# 2. Bob uploads the exact same file -> 0 bytes uploaded (global dedup!)
bob_hashes, up_bob = store.upload_file(v1_data)
assert bob_hashes == v1_hashes and up_bob == 0

# 3. Alice edits ONLY chunk 2 -> Delta Sync uploads just 16 bytes!
v2_data = b"AAAAAAAAAAAAAAAA" + b"XXXX_EDITED_XXXX" + b"CCCCCCCCCCCCCCCC" + b"DDDDDDDDDDDDDDDD"
v2_hashes, up2 = store.upload_file(v2_data)
assert up2 == 16
assert store.download_file(v1_hashes) == v1_data  # old version intact
assert store.download_file(v2_hashes) == v2_data  # new version intact
print(f"Lab A PASS: Dedup={up_bob}B, DeltaSync={up2}B out of {len(v2_data)}B")
```

### Lab B: Optimistic Versioning, Conflict Forking & Device Sync Cursor

```python
class MetadataSyncService:
    def __init__(self):
        self.files = {}    # path -> {"rev": int, "content": str}
        self.journal = []  # [(seq, path, rev)]

    def commit(self, path, parent_rev, content, device_name):
        current = self.files.get(path)
        if current is None:
            if parent_rev != 0:
                return "CONFLICT", None
            self.files[path] = {"rev": 1, "content": content}
            self.journal.append((len(self.journal) + 1, path, 1))
            return "OK", path

        if current["rev"] != parent_rev:
            # Never silently overwrite: fork a conflicted copy!
            stem, dot, ext = path.partition(".")
            fork_path = f"{stem} ({device_name} conflicted copy){dot}{ext}"
            self.files[fork_path] = {"rev": 1, "content": content}
            self.journal.append((len(self.journal) + 1, fork_path, 1))
            return "FORKED", fork_path

        new_rev = current["rev"] + 1
        self.files[path] = {"rev": new_rev, "content": content}
        self.journal.append((len(self.journal) + 1, path, new_rev))
        return "OK", path

    def poll_changes(self, since_seq):
        return [entry for entry in self.journal if entry[0] > since_seq]


svc = MetadataSyncService()
assert svc.commit("notes.txt", 0, "v1", "Alice-Laptop") == ("OK", "notes.txt")

# Alice and Bob both start from rev=1 while offline
s1, p1 = svc.commit("notes.txt", 1, "Alice edit", "Alice-Laptop")
s2, p2 = svc.commit("notes.txt", 1, "Bob offline edit", "Bob-Phone")

assert (s1, p1) == ("OK", "notes.txt")
assert (s2, p2) == ("FORKED", "notes (Bob-Phone conflicted copy).txt")
assert svc.files["notes.txt"]["content"] == "Alice edit"
assert svc.files[p2]["content"] == "Bob offline edit"

# Alice's tablet polls from seq=1 and receives both rev=2 and the forked file
changes = svc.poll_changes(since_seq=1)
assert len(changes) == 2
print(f"Lab B PASS: Conflict forked cleanly -> '{p2}'; tablet received {len(changes)} sync events")
```

### 3 quick variations to try

1. **Client-side compression:** Wrap chunk bytes with `zlib.compress()` before storing in `s3_blocks` and measure how much storage you save on text files.
2. **Garbage collection via reference counting:** Track `ref_count` per chunk hash; delete a chunk from `s3_blocks` only when no live file version references it.
3. **Rolling content-defined chunking:** Trigger a chunk boundary whenever `sum(window) % 16 == 0`, then insert 3 bytes at the start of a file and verify that trailing chunks still deduplicate.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **Isn't cross-user SHA-256 deduplication a security/privacy leak?**  
   Yes! If an attacker guesses a sensitive file and notices "0 bytes uploaded," they learn someone else already stored that exact file (a side-channel attack). Also, encrypting each user's chunks with their own unique key breaks global dedup. In production, scope dedup to the **same user or organization workspace**, or use convergent encryption carefully where trade-offs allow.

2. **How do you handle a failed upload halfway through a 10 GB file (2,500 chunks)?**  
   Because every chunk is independent and idempotent, the client keeps a local SQLite journal of completed chunk hashes. On reconnect, it calls `/upload-plan` again—the server confirms the first 1,400 chunks are already in S3 and returns pre-signed URLs only for the remaining 1,100 chunks.

3. **What happens to cold files that haven't been touched in 2 years?**  
   Use **Object Storage lifecycle tiers** (e.g., S3 Standard → S3 Infrequent Access → S3 Glacier). Keep metadata hot in SQL so folders browse instantly, while automatically archiving untouched cold chunks to cut storage costs by 60–80%.

4. **How do you prevent a single user syncing 100,000 tiny files in a `node_modules` folder from overwhelming the Metadata DB?**  
   Batch metadata operations! Instead of 100,000 individual HTTP requests, the sync client debounces filesystem events over a 1–2 second window and sends batch `/upload-plan` and `/commit` calls (e.g., 100 files per request), plus bundles tiny files under 4 KB into a single pack object.

5. **How do you safely delete chunks when a user deletes a file?**  
   Never delete chunks synchronously during `DELETE /file`—another version or shared user might still reference them. Mark the file `is_deleted = true` (supporting 30-day Trash recovery), then run an offline **Mark-and-Sweep Garbage Collector** that removes unreferenced chunks safely after the retention window.

---

## 30-second chapter cheat sheet

- **Core split:** **ACID Metadata DB** (folder tree, versions, chunk list, sync journal) + **Object Storage / S3** (immutable 4 MB chunks).
- **Control vs. Data Plane:** Clients upload and download bytes **directly to/from S3** via short-lived **pre-signed URLs**.
- **Efficiency:** Split files into **4 MB chunks**, compress, hash with **SHA-256** for deduplication, and upload only changed blocks (**Delta Sync**).
- **Offline conflicts:** Enforce optimistic concurrency (`parent_rev`) and **fork conflicted copies** so zero user work is ever lost.
- **Sync wakeups:** Push lightweight cursor alerts via **Long Polling** or **WebSockets** instead of wasteful constant polling.

**Next chapter — Practice 11 — Design a Video Streaming Platform (YouTube / Netflix).**

---

## Technical References

- [Dropbox Tech Blog: Inside the Magic Pocket Storage System](https://dropbox.tech/infrastructure/inside-the-magic-pocket)
- [Amazon S3 Documentation: Uploading Objects Using Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Muthitacharoen, Chen & Mazières: A Low-Bandwidth Network File System (Content-Defined Chunking, SOSP 2001)](https://pdos.csail.mit.edu/papers/lbfs:sosp01/lbfs.pdf)
- [Google Cloud Architecture: Best Practices for Object Storage & Chunked Uploads](https://cloud.google.com/storage/docs/uploads-downloads)
- [Dropbox Tech Blog: Syncing Files with Nucleus Sync Engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine)
