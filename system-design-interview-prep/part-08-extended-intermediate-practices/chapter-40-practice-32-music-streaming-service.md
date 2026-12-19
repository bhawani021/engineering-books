# Chapter 40 — Practice 32 — Design a Podcast & Music Streaming Service (Spotify)

*System Design Interview Preparation: From Zero to Offer · Part 8 — Extended Intermediate Practice Projects (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 40 of 60 · Practice 32 of 50 (Level 2 — Intermediate) · Previously: Hotel & Vacation Rental Booking System · Now: Podcast & Music Streaming Service (Spotify) · Next: Commenting & Nested Discussion Thread System (Reddit)  
> **One-sentence big idea:** Stream pre-encoded audio chunks from CDN edges for instant playback, gate offline downloads with expiring DRM keys, sync playlists via revision logs, and funnel play events through Kafka for exact royalty accounting and "Wrapped" analytics.

---

## Step 1 (R): Clarifying Requirements

Audio streaming looks simpler than 4K video in file size, but it introduces strict **instant-start latency**, **DRM offline licensing**, **cross-device sync**, and **exact financial royalty tracking**.

**Functional requirements:**
- **Stream audio tracks & podcasts:** Play songs (3–5 min) and podcasts (30–90 min) with adaptive quality (`96 / 160 / 320 kbps`) and smooth seeking.
- **Offline encrypted downloads:** Premium subscribers download playlists/episodes to play on airplanes, with DRM protection and license expiry if their subscription lapses.
- **Playlists & Library sync:** Create/edit playlists, like songs, and keep playback/library synced across phone, laptop, and smart speaker.
- **Royalty accounting & "Wrapped" stats:** Accurately count every qualified stream (≥30 seconds played) to pay artists/labels and build year-end personalized summaries.

**Non-functional requirements:**
- **Instant playback start:** Time-to-first-audio (TTFA) under **150 ms** on warm networks—pressing Play must feel local.
- **High availability:** Playback and cached libraries must keep working even if backend analytics or search have hiccups.
- **Zero lost royalty events:** Play-event ingestion must be durable and deduplicated so artists are never underpaid or double-paid.

**Out of scope:** Live radio/audio rooms, music recommendation ML training internals, and record-label contract negotiation portals.

---

## Step 2 (E): Back-of-the-Envelope Math

Audio files are much smaller than video—which unlocks massive CDN caching advantages!

- **Catalog size:** 100M songs (avg 4 min) + 20M podcast episodes (avg 45 min).
  - Songs at 3 bitrates (96 + 160 + 320 kbps ≈ ~17 MB total per song): 100M × 17 MB = **~1.7 PB**.
  - Podcasts (mono 96/128 kbps ≈ ~40 MB total per episode): 20M × 40 MB = **~800 TB**.
  - **Total master audio storage:** **~2.5 PB** in Object Storage (easily affordable, and the top 5% hot tracks fit right inside CDN edge SSDs!).
- **Traffic:** 250M DAU streaming an average of 20 tracks/day = **5 billion streams/day** ≈ **58,000 track starts/sec** (peak 3× ≈ **175,000 starts/sec**).
- **Bandwidth:** Average 160 kbps (20 KB/s) × 20M concurrent listeners at peak = **400 GB/s (~3.2 Tbps)** — served almost entirely by CDN POPs.
- **Play-event ingestion:** 5B play events/day × 300 bytes = **1.5 TB/day** (~550 TB/year raw logs) flowing through Kafka into a columnar warehouse.

The math highlights the key architectural win: **CDN edges absorb 95%+ of the 3.2 Tbps audio bandwidth**, leaving our backend focused on fast metadata, DRM licenses, playlist sync, and durable play-event pipelines.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST & Sync APIs

| Endpoint | Method | Request / Params | Response & Notes |
| :--- | :--- | :--- | :--- |
| `/v1/tracks/{id}/stream` | `GET` | `?quality=160&format=ogg` | Returns short-lived CDN chunk manifest URL + encryption key ID |
| `/v1/drm/license` | `POST` | `{ "track_ids": [...], "device_id", "mode": "OFFLINE\|STREAM" }` | Signed DRM content key + `expires_at` (30d offline) |
| `/v1/playlists/{id}/ops` | `POST` | `{ "base_rev": 14, "op": "ADD_TRACK", "track_id": "t9" }` | Applies delta op; returns `new_rev: 15` |
| `/v1/library/sync` | `GET` | `?since_rev=12` | Returns only delta changes since `rev 12` for fast device sync |
| `/v1/events/plays` | `POST` | Batched `[{ "play_session_id", "track_id", "ms_played", "ts" }]` | `202 Accepted`; enqueues to Kafka (works after offline reconnect too) |

### High-Level Architecture

```mermaid
flowchart LR
    C["Mobile / Desktop Client"] --> CDN["Global Audio CDN (OGG / AAC Chunks)"]
    C --> GW["API Gateway"]
    GW --> STR["Streaming & Manifest Service"]
    GW --> DRM["DRM License Service"]
    GW --> LIB["Playlist & Library Sync Service"]
    GW --> ING["Play-Event Ingestion API"]

    U["Label / Podcaster Upload"] --> ENC["Audio Ingestion & Transcoder"]
    ENC --> S3[("Object Storage (Encrypted Audio Chunks)")]
    S3 --> CDN

    STR --> MC[("Redis Track Metadata Cache")]
    DRM --> SUB[("Subscription & Device DB")]
    LIB --> PDB[("Sharded PostgreSQL (Playlists & Revs)")]
    LIB --> WS["Sync Push Gateway (WebSocket)"]

    ING --> K["Kafka (play-events topic)"]
    K --> FLK["Flink Stream Dedup & Royalty Filter"]
    FLK --> ROY[("Royalty Ledger DB")]
    FLK --> DW[("ClickHouse / BigQuery (Wrapped Analytics)")]
```

### UML Design

#### Core Audio, DRM & Analytics Class Diagram

```mermaid
classDiagram
    class StreamingService {
        -TrackMetadataCache trackCache
        -CDNSigner cdnSigner
        +getStreamManifest(userId, trackId, quality) StreamManifest
    }

    class DRMLicenseService {
        -SubscriptionRepo subRepo
        -DeviceRegistry deviceRepo
        -KeyVault kms
        +issueLicense(userId, deviceId, trackId, offline) DRMLicense
        +validateDeviceQuota(userId, deviceId) bool
    }

    class PlaylistSyncService {
        -PlaylistRepo playlistRepo
        -SyncNotifier pushGateway
        +applyOperation(playlistId, baseRev, op) int
        +fetchDelta(playlistId, sinceRev) List
    }

    class PlayEventProcessor {
        -DedupStore seenSessions
        -RoyaltyLedger royaltyDb
        -AnalyticsWarehouse warehouse
        +processPlayEvent(event) bool
    }

    class DRMLicense {
        +string licenseId
        +string encryptedKey
        +string deviceId
        +timestamp expiresAt
        +bool isValid(now, deviceId) bool
    }

    StreamingService --> DRMLicenseService : references keyId
    DRMLicenseService --> DRMLicense : issues signed token
```

#### Instant Playback Start & Offline DRM Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client App
    participant STR as StreamingService
    participant DRM as DRMLicenseService
    participant CDN as Edge CDN
    participant ING as Play-Event API -> Kafka

    C->>STR: GET /v1/tracks/t42/stream?quality=160
    STR-->>C: 200 OK { cdn_base_url, init_chunk_url, key_id }
    par Fetch First 15s Audio Chunk & DRM Key
        C->>CDN: GET /audio/t42/160kbps/chunk_000.ogg (Byte Range 0..300KB)
        CDN-->>C: 206 Partial Content (Edge HIT in 25ms)
    and
        C->>DRM: POST /v1/drm/license { track_id: t42, device_id: d1 }
        DRM-->>C: 200 OK { content_key, expires_at }
    end
    C->>C: Decrypt & play audio (<150ms TTFA)
    Note over C: Listener passes 30-second threshold
    C->>ING: POST /v1/events/plays { session_id: s99, track_id: t42, ms_played: 184000 }
    ING-->>C: 202 Accepted
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    ARTISTS ||--o{ TRACKS : "owns"
    TRACKS ||--o{ AUDIO_CHUNKS : "encoded in bitrates"
    USERS ||--o{ PLAYLISTS : "creates"
    PLAYLISTS ||--o{ PLAYLIST_ITEMS : "orders"
    PLAYLISTS ||--o{ PLAYLIST_REV_LOG : "syncs deltas"
    USERS ||--o{ USER_DEVICES : "registers for DRM"

    ARTISTS {
        bigint artist_id PK
        varchar name
        varchar royalty_account_id
    }
    TRACKS {
        bigint track_id PK
        bigint artist_id FK
        varchar title
        int duration_ms
        varchar drm_key_id
    }
    AUDIO_CHUNKS {
        bigint track_id PK
        smallint bitrate_kbps PK
        varchar codec
        varchar s3_manifest_key
    }
    PLAYLISTS {
        bigint playlist_id PK
        bigint owner_id FK
        varchar title
        bigint current_rev
    }
    PLAYLIST_ITEMS {
        bigint playlist_id PK
        int position PK
        bigint track_id FK
        timestamp added_at
    }
    PLAYLIST_REV_LOG {
        bigint playlist_id PK
        bigint rev PK
        varchar op_type
        bigint track_id
        timestamp created_at
    }
    USER_DEVICES {
        bigint user_id PK
        varchar device_id PK
        timestamp last_license_refresh
    }
```

#### Relational SQL DDL (PostgreSQL — Playlists, Sync & DRM Devices)

```sql
CREATE TABLE playlists (
    playlist_id  BIGINT       PRIMARY KEY,
    owner_id     BIGINT       NOT NULL,
    title        VARCHAR(120) NOT NULL,
    current_rev  BIGINT       NOT NULL DEFAULT 0,
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE playlist_items (
    playlist_id  BIGINT       NOT NULL REFERENCES playlists(playlist_id),
    position     INTEGER      NOT NULL CHECK (position >= 0),
    track_id     BIGINT       NOT NULL,
    added_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (playlist_id, position)
);

-- Revision log powers lightweight delta sync across phone, web, and speakers
CREATE TABLE playlist_rev_log (
    playlist_id  BIGINT       NOT NULL REFERENCES playlists(playlist_id),
    rev          BIGINT       NOT NULL,
    op_type      VARCHAR(16)  NOT NULL CHECK (op_type IN ('ADD', 'REMOVE', 'REORDER')),
    track_id     BIGINT       NOT NULL,
    payload_json JSONB        NOT NULL DEFAULT '{}'::jsonb,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (playlist_id, rev)
);

CREATE TABLE user_devices (
    user_id               BIGINT      NOT NULL,
    device_id             VARCHAR(64) NOT NULL,
    is_offline_authorized BOOLEAN     NOT NULL DEFAULT TRUE,
    last_online_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, device_id)
);
```

#### Object Storage, CDN & Analytics Schemas

| Store | Partition / Key Schema | Format / Columns | Sharding & Retention Rationale |
| :--- | :--- | :--- | :--- |
| **S3 / CDN Audio Chunks** | `/audio/{track_id}/{codec}_{kbps}/seg_{000..N}.enc` | AES-128 encrypted OGG Vorbis / AAC 10-second chunks | Immutable keys (`max-age=1y`); top 5% tracks stay hot in CDN RAM/SSD |
| **Kafka `play-events`** | Partition key: `user_id` | `{play_session_id, user_id, track_id, artist_id, ms_played, played_at}` | Preserves per-user order; 7-day retention for stream replay |
| **ClickHouse `play_facts`** | Partition by `toYYYYMM(played_at)`; `ORDER BY (user_id, played_at)` | `user_id, track_id, artist_id, ms_played, is_billable` | Columnar scan builds 250M users' "Wrapped" stats in minutes |
| **Redis Session Dedup** | `play:dedup:{play_session_id}` | `STRING` `"1"` | TTL `7d`; blocks duplicate royalty payouts from offline mobile retries |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Audio Chunking (`OGG`/`AAC`) & Sub-150 ms CDN Playback

Never download a whole 8 MB MP3 before playing. During upload, `Audio Transcoder` encodes every track into **3 adaptive bitrates** (`96 kbps` mobile saver, `160 kbps` normal, `320 kbps` premium) in **OGG Vorbis** (Android/desktop) and **AAC** (iOS/Safari), slicing each file into ~10-second encrypted chunks (or byte-range addressed files).

How do we achieve **<150 ms Time-to-First-Audio**?
1. **CDN Edge Caching:** Because audio files are small (~3–5 MB), CDN POPs cache millions of popular songs right next to listeners (95%+ hit rate).
2. **Next-Track Pre-Fetching:** When the current song reaches 80% completion, the client quietly pre-fetches the **first 15-second chunk** and DRM key of the next queued song into local RAM. When the song switches (or the user taps Next), audio starts in **0 ms**.
3. **Adaptive Bitrate Downgrade:** If a commuter enters a subway tunnel and chunk download slows down, the player seamlessly requests the next 10-second chunk from the `96 kbps` track instead of stalling.

### 2. DRM-Protected Encrypted Offline Downloads

Premium users expect music to work on flights, yet record labels forbid plain `.mp3` files sitting on the phone's file system.

- **Encryption at Rest:** Downloaded audio chunks are stored encrypted with AES-128 using a per-track content key managed via hardware-backed DRM (Widevine on Android, FairPlay on iOS). Copying the file off the phone yields unreadable noise.
- **Expiring Offline Licenses:** When a user downloads an album, `DRMLicenseService` checks two things: (1) active Premium subscription, and (2) registered offline device count ≤ 5. It then issues a **signed offline license token** bound to `device_id` with `expires_at = NOW() + 30 days`.
- **Periodic Online Check-In:** The app verifies the local license signature and monotonic device clock (defending against users rolling back their phone date). If the device stays offline >30 days or the user cancels Premium, the license expires and offline playback locks until re-authenticated.

### 3. Playlist & Library Metadata Sync Across Devices

Suppose you add 3 songs on your laptop while your phone is offline in airplane mode. Downloading an entire 5,000-song playlist on every open wastes data and battery.

Use **Revision-Based Delta Sync**:
- Every playlist carries a monotonically increasing `current_rev` integer.
- Each edit appends a small row to `playlist_rev_log` (`rev=15: ADD track_99 at pos 4`) and bumps `current_rev`.
- When your phone wakes up holding `rev=12`, it calls `GET /v1/library/sync?since_rev=12`, downloads only ops 13–15, and updates its local SQLite cache in milliseconds. Active devices also receive a lightweight WebSocket ping (`"playlist 42 moved to rev 15"`) for instant sync.

### 4. Play-Event Ingestion for Royalty Accounting & "Wrapped" Analytics

Streaming platforms owe money to artists based on **qualified plays** (industry standard: **≥30 seconds** of playback). Counting plays accurately is a real financial pipeline:

| Concern | Failure Mode | Production Defense |
| :--- | :--- | :--- |
| **Offline plays** | User plays 40 songs on a flight with no internet | Client buffers signed play events in local SQLite and batch-uploads on reconnect |
| **Duplicate retries** | Flaky mobile network sends the same play event 3 times | Client assigns a UUID `play_session_id`; Flink/Redis deduplicates before writing to `Royalty Ledger` |
| **Bot streaming farms** | Fake accounts loop a 31-second track 10,000 times/day | Flink flags anomalous velocity (>24h audio/day per user) into a fraud quarantine before payout |
| **"Wrapped" at year-end** | Querying 1.8 trillion raw rows on Dec 1 melts the DB | Pre-aggregate daily/monthly rollups `(user_id, artist_id, month, total_ms, play_count)` in ClickHouse so year-end Wrapped reads only 12 compact monthly summaries per user! |

---

## Easy way to remember this

Think of Spotify as a **neighborhood vinyl shop with smart lockers and a cash register**. Popular records sit right at the front counter in small numbered slices (CDN audio chunks); offline rentals live in a locked briefcase whose padlock expires after 30 days (DRM license); your personal playlist notebook syncs by mailing only the newly written lines (revision log); and every 30-second listen drops one deduplicated receipt into the cash register (Kafka → Royalty Ledger & Wrapped warehouse).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Adaptive Bitrate Chunk Fetcher & DRM Offline License Validator

```python
import hashlib
import hmac


class AudioStreamAndDRM:
    def __init__(self, secret_key=b"super-secret-drm-signing-key", max_devices=3):
        self.secret_key = secret_key
        self.max_devices = max_devices
        self.user_devices = {}   # user_id -> set(device_id)
        self.premium_users = set()

    def pick_bitrate(self, bandwidth_kbps, is_premium):
        if bandwidth_kbps >= 500 and is_premium:
            return 320
        if bandwidth_kbps >= 250:
            return 160
        return 96

    def _sign(self, user_id, device_id, track_id, expires_at):
        msg = f"{user_id}:{device_id}:{track_id}:{expires_at}".encode()
        return hmac.new(self.secret_key, msg, hashlib.sha256).hexdigest()

    def issue_offline_license(self, user_id, device_id, track_id, now_sec, ttl_sec=30 * 86400):
        if user_id not in self.premium_users:
            return None, "PREMIUM_REQUIRED"
        devs = self.user_devices.setdefault(user_id, set())
        if device_id not in devs and len(devs) >= self.max_devices:
            return None, "DEVICE_LIMIT_EXCEEDED"
        devs.add(device_id)
        exp = now_sec + ttl_sec
        return {
            "user_id": user_id, "device_id": device_id, "track_id": track_id,
            "expires_at": exp, "sig": self._sign(user_id, device_id, track_id, exp)
        }, "OK"

    def can_play_offline(self, lic, device_id, now_sec):
        if lic["device_id"] != device_id:
            return False, "WRONG_DEVICE"
        if now_sec > lic["expires_at"]:
            return False, "LICENSE_EXPIRED"
        expected = self._sign(lic["user_id"], lic["device_id"], lic["track_id"], lic["expires_at"])
        if not hmac.compare_digest(lic["sig"], expected):
            return False, "TAMPERED_LICENSE"
        return True, "PLAY_ALLOWED"


svc = AudioStreamAndDRM(max_devices=2)
svc.premium_users.add("u1")
assert svc.pick_bitrate(600, True) == 320
assert svc.pick_bitrate(180, True) == 96  # Drops smoothly in subway tunnel

lic, status = svc.issue_offline_license("u1", "phone_1", "track_42", now_sec=1000, ttl_sec=300)
assert status == "OK"
assert svc.can_play_offline(lic, "phone_1", now_sec=1200) == (True, "PLAY_ALLOWED")
assert svc.can_play_offline(lic, "stolen_laptop", now_sec=1200) == (False, "WRONG_DEVICE")
assert svc.can_play_offline(lic, "phone_1", now_sec=1500) == (False, "LICENSE_EXPIRED")

# Enforce max_devices=2
assert svc.issue_offline_license("u1", "tablet_2", "track_42", now_sec=1000)[1] == "OK"
assert svc.issue_offline_license("u1", "laptop_3", "track_42", now_sec=1000)[1] == "DEVICE_LIMIT_EXCEEDED"
print("Lab A PASS: Adaptive bitrate (320->96 kbps) & DRM offline license checks verified!")
```

### Lab B: Play-Event Royalty Deduplicator & "Wrapped" Aggregator

```python
from collections import defaultdict


class RoyaltyAndWrappedPipeline:
    BILLABLE_MS = 30_000  # 30-second royalty threshold

    def __init__(self):
        self.seen_sessions = set()
        self.artist_royalty_plays = defaultdict(int)          # artist_id -> billable plays
        self.user_artist_ms = defaultdict(lambda: defaultdict(int))  # user -> artist -> total_ms

    def ingest(self, event):
        sid = event["play_session_id"]
        if sid in self.seen_sessions:
            return "DUPLICATE_IGNORED"
        self.seen_sessions.add(sid)

        ms = event["ms_played"]
        self.user_artist_ms[event["user_id"]][event["artist_id"]] += ms
        if ms >= self.BILLABLE_MS:
            self.artist_royalty_plays[event["artist_id"]] += 1
            return "BILLABLE_RECORDED"
        return "SKIPPED_UNDER_30S"

    def wrapped_top_artists(self, user_id, k=2):
        stats = self.user_artist_ms[user_id]
        return sorted(stats.items(), key=lambda x: x[1], reverse=True)[:k]


pipe = RoyaltyAndWrappedPipeline()
events = [
    {"play_session_id": "s1", "user_id": "u1", "artist_id": "art_A", "ms_played": 180_000},
    {"play_session_id": "s1", "user_id": "u1", "artist_id": "art_A", "ms_played": 180_000},  # Retry dup!
    {"play_session_id": "s2", "user_id": "u1", "artist_id": "art_A", "ms_played": 12_000},   # Quick skip (<30s)
    {"play_session_id": "s3", "user_id": "u1", "artist_id": "art_B", "ms_played": 210_000},
    {"play_session_id": "s4", "user_id": "u1", "artist_id": "art_B", "ms_played": 195_000},
]

statuses = [pipe.ingest(e) for e in events]
assert statuses == [
    "BILLABLE_RECORDED", "DUPLICATE_IGNORED", "SKIPPED_UNDER_30S",
    "BILLABLE_RECORDED", "BILLABLE_RECORDED",
]
assert pipe.artist_royalty_plays["art_A"] == 1
assert pipe.artist_royalty_plays["art_B"] == 2
assert pipe.wrapped_top_artists("u1", k=2) == [("art_B", 405_000), ("art_A", 192_000)]
print("Lab B PASS: Royalties =", dict(pipe.artist_royalty_plays), "| Wrapped Top =", pipe.wrapped_top_artists("u1"))
```

### 3 quick variations to try

1. **Playlist delta sync:** Add a small `PlaylistSync` class that records `(rev, op, track_id)` and lets a client holding `rev=2` pull only ops `> 2`.
2. **Pre-fetch cache hit simulator:** Add a next-track pre-fetch buffer in Lab A that marks chunk `0` of the next track as `0 ms` latency while cold tracks cost `35 ms`.
3. **Fraud velocity guard:** In Lab B, track `total_ms` per user per day and reject billable royalties if a user claims >24 hours (`86_400_000 ms`) of listening in one day.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How does "Spotify Connect" hand off playback seamlessly from your phone to your living-room speaker?**  
   Keep a lightweight per-user playback state object in Redis (`playback:{user_id}` storing `track_id`, `position_ms`, `is_playing`, `active_device_id`, `updated_at`) synced over WebSockets. When you pick the speaker, the server pushes the state to the speaker, which seeks directly to the exact millisecond byte-range chunk.

2. **How do podcasts differ architecturally from music tracks?**  
   Podcasts are long (45–90 min), mostly spoken mono audio (smaller bitrates like 96 kbps work great), often dynamically insert mid-roll ads via Server-Side Ad Insertion (SSAI), and require saving per-user resume timestamps (`resume_ms`) across devices.

3. **What if a user plays an offline track for 45 seconds, then turns off their phone's clock back by 2 weeks to bypass the 30-day DRM expiry?**  
   Use the operating system's monotonic uptime counter (`CLOCK_MONOTONIC`) plus a persisted "last seen wall-clock timestamp" inside secure enclave storage. If the wall clock jumps backward relative to the last seen timestamp, immediately invalidate the offline license until an online check-in succeeds.

4. **How do you handle a sudden global release (e.g., Taylor Swift dropping an album at midnight to 30M simultaneous listeners)?**  
   Pre-warm the encrypted audio chunks onto top-tier CDN POPs *before* midnight (locked behind a release timestamp in the `StreamingService` manifest). At 12:00:00 AM, flip the track's `release_at` gate; 30M clients hit pre-warmed CDN RAM with zero origin storm.

5. **Why not calculate "Wrapped" stats live with a SQL query over raw play events?**  
   5 billion events/day × 365 days = **1.8 trillion rows/year**. Scanning raw rows for 250M users would cost millions in compute. Maintaining incremental daily/monthly rollups in a columnar store (ClickHouse / BigQuery) turns Wrapped into a fast batch job that writes ready-to-serve JSON cards into a key-value store.

---

## 30-second chapter cheat sheet

- **Instant audio playback (<150 ms):** Slice `OGG`/`AAC` tracks into 10s multi-bitrate chunks, cache at CDN edges (95%+ hit rate), and pre-fetch the next track's first chunk.
- **Offline DRM:** Store AES-128 encrypted chunks on device; gate playback with device-bound, signed 30-day licenses (max device quota + monotonic clock check).
- **Cross-device sync:** Use per-playlist revision logs (`playlist_rev_log`) for compact delta sync + WebSockets for live state handoff.
- **Royalties & Wrapped:** Ingest buffered play events via Kafka, deduplicate by `play_session_id`, pay royalties only on `ms_played >= 30,000`, and pre-aggregate monthly rollups for Wrapped.

**Next chapter — Practice 33 — Design a Commenting & Nested Discussion Thread System (Reddit).**

---

## Technical References

- [Spotify Engineering Blog: Architecture, Audio Delivery & Data Pipelines](https://engineering.atspotify.com/)
- [Apache Kafka & Apache Flink Stream Processing Documentation](https://nightlies.apache.org/flink/flink-docs-stable/)
- [ClickHouse Columnar Storage & Materialized Rollups](https://clickhouse.com/docs/en/guides/developer/cascading-materialized-views)
- [MPEG-DASH & HLS Adaptive Bitrate Streaming Overview (Cloudflare)](https://www.cloudflare.com/learning/video/what-is-adaptive-bitrate-streaming/)
- [Google Widevine DRM Architecture Overview](https://www.widevine.com/solutions/widevine-drm)
