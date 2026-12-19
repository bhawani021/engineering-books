# Chapter 46 — Practice 38 — Design a Live Streaming & Chat Platform (Twitch / YouTube Live)

*System Design Interview Preparation: From Zero to Offer · Part 9 — Extended Advanced Practice Projects (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 46 of 60 · Practice 38 of 50 (Level 3 — Advanced) · Previously: Video Conferencing & Live Webinar Platform · Now: Live Streaming & Chat Platform · Next: Distributed Log Aggregation & Search Platform  
> **One-sentence big idea:** Separate **1-to-1,000,000 video delivery** (RTMP/SRT ingest → real-time transcoding → **Low-Latency HLS** over CDN with Origin Shield) from **ultra-high-volume live chat** (hierarchical pub/sub fan-out, slow-mode/shadow-ban filters, and priority load shedding).

---

## Step 1 (R): Clarifying Requirements

Live streaming is **one broadcaster talking to a million viewers**, plus a firehose chat room reacting in real time. Unlike Zoom (where 20 people talk back and forth in `< 150 ms`), a **2–4 second video delay** is totally fine here—which unlocks massive CDN scaling!

**Functional requirements:**
- **Go live:** Broadcasters stream from OBS/mobile using a secret stream key over **RTMP** or **SRT**.
- **Adaptive live playback:** Viewers watch at `1080p60`, `720p`, `480p`, `360p`, or `160p` with automatic bitrate switching.
- **Real-time live chat:** Viewers send text messages, emotes, and paid highlighted messages (SuperChats/Bits) in the channel's chat room.
- **Chat moderation:** Streamers and moderators enable **slow mode**, delete messages, timeout users, or **shadow-ban** trolls.
- **Live viewer counter & VOD replay:** Show approximate live viewer count and save the broadcast for on-demand replay.

**Non-functional requirements:**
- **Low live latency:** **2–4 seconds** glass-to-glass video lag (so streamer can react to chat naturally); `< 500 ms` chat delivery p95.
- **Mega-event scale:** Single viral channel supports **1,000,000 concurrent viewers** and **50,000 chat messages/sec**.
- **Graceful degradation:** If chat melts during a world-cup goal, video playback **never** stutters, and paid/moderator messages survive even if normal emote spam is dropped.

**Out of scope:** Video recommendations/home feed, ad insertion (SSAI), creator payouts, and DMCA audio fingerprinting.

---

## Step 2 (E): Back-of-the-Envelope Math

Calculate **video egress** and **chat fan-out** separately—they stress completely different parts of the system:

- **Platform scale:** **100,000 concurrent live channels**; **10 million concurrent viewers** platform-wide; single hottest mega-channel = **1,000,000 concurrent viewers**.
- **Video ingest:** 100K channels × 6 Mbps average source stream = **600 Gbps** total ingest.
- **Video CDN egress:** 10M concurrent viewers × 3.5 Mbps average bitrate = **35 Tbps** global CDN bandwidth! (1M mega-channel alone = **3.5 Tbps**).
- **Transcoding compute:** 100K channels × 5 output renditions (`1080p` down to `160p`). Using hardware GPU/ASIC encoders (e.g., ~20 channels/node) requires **~5,000 transcoding nodes** (or fewer by transcoding only top 10% channels and passing source-only for tiny 2-viewer streams!).
- **Mega-channel chat fan-out math:**
  - Suppose 1M viewers send **10,000 messages/sec** (burst 50K/sec).
  - Naive broadcast: `10,000 msgs/sec × 1,000,000 viewers = 10 BILLION message deliveries/sec`!
  - Even at 100 bytes/msg, that is **1 TB/sec (8 Tbps)** of chat traffic—impossible without **batching + hierarchical fan-out + rate shedding**.

**Math takeaway:** Serving 35 Tbps of video directly from origin servers is impossible—**CDN edge caching via LL-HLS** is mandatory. And delivering 10B chat frames/sec naively melts every NIC—you **must** cap visible chat rate per viewer (~20–30 msgs/sec readable by human eyes!), batch frames, and use a **2-tier pub/sub tree**.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core Video & Live Chat APIs

| Protocol & Endpoint | Request / Payload | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/channels/{cid}/stream-key` | `{ rotate: true }` | `200 { ingest_url, stream_key }` | Issue/rotate secret broadcaster ingest key |
| `RTMP / SRT ingest://edge/live/{key}` | Continuous H.264/HEVC + AAC stream | Persistent ingest session | Push raw live video from OBS / mobile |
| `GET /v1/live/{cid}/master.m3u8` | Optional `?_HLS_msn=42&_HLS_part=3` | `200` LL-HLS manifest / partial segment | Fetch adaptive playlist & 300ms chunks via CDN |
| `WSS /v1/chat/{cid}` | `{ type: "SEND", text, tier: "FREE"\|"PAID" }` | Batched chat frame stream (`100ms` ticks) | Send and receive live channel chat |
| `POST /v1/chat/{cid}/moderate` | `{ target_user_id, action: "SHADOW_BAN"\|"SLOW_MODE", sec }` | `200 { applied: true }` | Apply slow-mode, timeout, or shadow-ban |

### High-Level Architecture

```mermaid
flowchart LR
    OBS["Broadcaster (OBS / Mobile)"] -->|RTMP / SRT| ING["Edge Ingest PoP"]
    ING -->|Validate Key| AUTH["Channel & Stream Service"]
    ING --> TR["Real-Time GPU Transcoder Pool"]
    TR --> PKG["LL-HLS Packager (300ms Parts)"]
    TR --> VOD[("S3 VOD Archive")]
    PKG --> SHIELD["Origin Shield Cache"]
    SHIELD --> CDN["Global CDN Edge PoPs"]
    CDN -->|HTTPS LL-HLS| V["1M Concurrent Viewers"]

    V <-->|WebSocket| WS["Edge Chat WS Gateways"]
    WS --> CHIN["Chat Ingest, Slow-Mode & Mod Filter"]
    CHIN --> RD[("Redis (SlowMode / ShadowBan / HLL)")]
    CHIN --> SCY[("ScyllaDB (7-Day Chat History)")]
    CHIN --> BROK["Regional Pub/Sub Chat Brokers"]
    BROK -->|Batched 100ms Frames| WS
```

**Video path:** Broadcaster pushes RTMP/SRT to the nearest `Edge Ingest PoP`, which validates the stream key and forwards to a regional `GPU Transcoder Pool`. The transcoder emits GOP-aligned renditions to the `LL-HLS Packager`, which creates 2-second segments sliced into **300 ms partial chunks**. `Origin Shield` coalesces CDN edge misses so the packager only serves a few requests even when 1M viewers watch at once.

**Chat path:** Viewers connect to regional `Edge Chat WS Gateways`. Outbound messages go to `Chat Ingest`, which checks Redis for slow-mode cooldowns and shadow-bans, runs AutoMod filters, persists asynchronously to `ScyllaDB`, and publishes into a **2-tier Regional Pub/Sub tree** that fans batched frames back to gateways.

### UML Design

#### Live Streaming & Chat Class Diagram

```mermaid
classDiagram
    class IngestServer {
        -StreamAuthClient auth
        -TranscoderRouter router
        +acceptRtmpOrSrt(streamKey, mediaStream) SessionId
        +emitHeartbeat(sessionId, bitrateKbps) void
    }
    class LLHLSPackager {
        -int partDurationMs
        -Map~string, Playlist~ manifests
        +appendPartialSegment(channelId, msn, partIdx, bytes) void
        +serveBlockingPlaylist(channelId, waitMsn, waitPart) string
    }
    class OriginShield {
        -LRUCache segmentCache
        -Map~string, Future~ inFlightRequests
        +fetchCoalesced(objectKey) bytes
    }
    class ChatModerationService {
        -RedisClient redis
        -AutoModEngine automod
        +evaluateMessage(channelId, userId, msg, tier) ModDecision
    }
    class HierarchicalChatBroker {
        -int maxMsgsPerTick
        -Map~string, List~Gateway~~ roomSubscribers
        +publish(channelId, msg, priority) void
        +flushBatchedTick(channelId) List~ChatMessage~
    }
    IngestServer --> LLHLSPackager : feeds transcoded renditions
    OriginShield --> LLHLSPackager : collapses CDN misses
    ChatModerationService --> HierarchicalChatBroker : forwards clean messages
```

#### LL-HLS Playback & Shadow-Banned Chat Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Broadcaster
    participant PKG as Transcoder + LL-HLS
    participant SH as Origin Shield + CDN
    participant V as Viewer (Normal)
    participant T as Troll (Shadow-Banned)
    participant CHAT as Chat Mod + Broker

    B->>PKG: Push SRT video frames
    PKG->>PKG: Emit Part 42.3 (300ms) & Preload Hint 42.4
    V->>SH: GET playlist.m3u8?_HLS_msn=42&_HLS_part=4 (Blocking)
    SH->>PKG: Single coalesced origin request for 1M viewers
    PKG-->>SH: Return playlist as soon as Part 42.4 finishes
    SH-->>V: 200 Playlist + Part 42.4 (2.4s live latency!)
    T->>CHAT: WS SEND "spam link!"
    CHAT->>CHAT: User in shadowban:{cid} set
    CHAT-->>T: Echo message ONLY back to Troll (looks posted!)
    Note over CHAT,V: Never broadcast to other 999,999 viewers
```

### Detailed Database & Storage Schema Design

Use **PostgreSQL** for channel/stream metadata and moderation rules, **ScyllaDB/Cassandra** for write-heavy time-ordered chat replay logs, and **Redis** for sub-millisecond slow-mode, shadow-ban checks, and HyperLogLog viewer counts.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    CHANNELS ||--o{ STREAM_SESSIONS : "broadcasts"
    CHANNELS ||--o{ CHANNEL_BANS : "enforces"
    CHANNELS ||--o{ CHAT_MESSAGES : "contains"

    CHANNELS {
        bigint channel_id PK
        bigint owner_user_id UK
        varchar stream_key_hash
        boolean is_live
        int slow_mode_sec
        timestamp updated_at
    }
    STREAM_SESSIONS {
        bigint session_id PK
        bigint channel_id FK
        varchar ingest_pop
        varchar status
        int peak_viewers
        text vod_s3_prefix
        timestamp started_at
        timestamp ended_at
    }
    CHANNEL_BANS {
        bigint channel_id PK
        bigint target_user_id PK
        varchar ban_type
        timestamp expires_at
        bigint moderator_id
    }
    CHAT_MESSAGES {
        bigint channel_id PK
        int time_bucket_5m PK
        bigint message_id CK
        bigint user_id
        varchar priority_tier
        text body
    }
```

#### Relational SQL DDL (PostgreSQL — Channel & Moderation State)

```sql
CREATE TABLE channels (
    channel_id      BIGINT      PRIMARY KEY,
    owner_user_id   BIGINT      NOT NULL UNIQUE,
    stream_key_hash CHAR(64)    NOT NULL UNIQUE, -- SHA-256 hash; never store plaintext keys!
    is_live         BOOLEAN     NOT NULL DEFAULT FALSE,
    slow_mode_sec   INTEGER     NOT NULL DEFAULT 0 CHECK (slow_mode_sec >= 0),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE stream_sessions (
    session_id    BIGINT      PRIMARY KEY,
    channel_id    BIGINT      NOT NULL REFERENCES channels(channel_id),
    ingest_pop    VARCHAR(32) NOT NULL,
    status        VARCHAR(16) NOT NULL CHECK (status IN ('LIVE', 'ENDED', 'VOD_READY')),
    peak_viewers  INTEGER     NOT NULL DEFAULT 0,
    vod_s3_prefix TEXT        NULL,
    started_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ended_at      TIMESTAMPTZ NULL
);

CREATE INDEX idx_sessions_channel_started
    ON stream_sessions (channel_id, started_at DESC);

CREATE TABLE channel_bans (
    channel_id     BIGINT      NOT NULL REFERENCES channels(channel_id),
    target_user_id BIGINT      NOT NULL,
    ban_type       VARCHAR(16) NOT NULL CHECK (ban_type IN ('TIMEOUT', 'BAN', 'SHADOW_BAN')),
    expires_at     TIMESTAMPTZ NULL, -- NULL = permanent
    moderator_id   BIGINT      NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (channel_id, target_user_id)
);
```

#### Wide-Column CQL (ScyllaDB — High-Write Chat History for VOD Replay)

```sql
-- Partitioned by (channel_id, 5-min bucket) so a viral 1M-viewer stream
-- never creates an unbounded hot partition; auto-expires after 7 days.
CREATE TABLE chat_messages (
    channel_id     BIGINT,
    time_bucket_5m INT,
    message_id     BIGINT, -- Snowflake ID (time-ordered)
    user_id        BIGINT,
    priority_tier  TEXT,   -- 'STREAMER' | 'MOD' | 'PAID' | 'NORMAL'
    body           TEXT,
    PRIMARY KEY ((channel_id, time_bucket_5m), message_id)
) WITH CLUSTERING ORDER BY (message_id DESC)
  AND default_time_to_live = 604800;
```

#### Redis Key Schema (Live Chat Guards & Telemetry)

| Purpose | Redis Key Pattern | Data Type | TTL | Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| **Slow-Mode Guard** | `slow:{channel_id}:{user_id}` | `STRING` (`"1"`) | `slow_mode_sec` | Atomic `SET key 1 EX N NX` enforces exact per-user cooldown in `< 1 ms` |
| **Shadow-Ban Set** | `shadowban:{channel_id}` | `SET` (`user_id`) | `24h` | `SISMEMBER` hides troll messages silently without alerting them |
| **Live Viewer Count** | `viewers:hll:{channel_id}:{min}` | `HyperLogLog` | `5m` | Estimates 1M unique viewers with `< 1%` error using only **12 KB** RAM! |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Ingest (RTMP vs. SRT) & Real-Time Multi-Bitrate Transcoding

Broadcasters push video from home Wi-Fi or 5G mobile networks:
- **RTMP (over TCP):** Universal industry default supported by every OBS setup, but TCP stalls on packet loss.
- **SRT (Secure Reliable Transport over UDP):** Modern upgrade with built-in AES encryption and selective **ARQ packet recovery** inside a tiny 120 ms jitter buffer—far cleaner on unstable mobile links.
- **GOP-Aligned Transcoding:** The transcoder decodes the incoming feed once and encodes 5 renditions (`1080p60` to `160p`) in parallel on GPU/ASICs, forcing an **I-frame (keyframe) every 2.0 seconds** at identical timestamps across all renditions so viewers can switch quality mid-stream without glitches.
- **Cost optimization:** Don't burn GPUs on 80,000 tiny streams with 1–2 viewers! Pass through their original stream untouched (`Source Only`), and spin up full 5-tier transcoding only for partners or channels crossing 50+ viewers.

### 2. Low-Latency HLS (LL-HLS) & Origin Shield Fan-Out to 1M Viewers

Classic HLS slices video into 6-second `.ts` files and buffers 3 segments on the client—causing **18–30 seconds of lag** (the streamer reads chat half a minute late!). **LL-HLS** cuts latency to **2–4 seconds** while staying 100% HTTP/CDN-cacheable:
1. **Partial Segments (`EXT-X-PART`):** Publish tiny **200–500 ms CMAF chunks** as soon as they finish encoding, without waiting for the full 2-second segment.
2. **Blocking Playlist Reloads:** Clients ask the CDN for the *next* future chunk (`?_HLS_msn=42&_HLS_part=4`). The server holds the HTTP/2 connection open for ~200 ms and replies the instant that chunk is ready—eliminating polling delay.
3. **Preload Hints (`EXT-X-PRELOAD-HINT`):** Tells the player the exact URL of the upcoming chunk so it pipelines the request immediately.
4. **Origin Shield (Request Coalescing):** When 500 CDN edge PoPs request Part `42.4` at the exact same millisecond, the **Origin Shield** merges all 500 cache misses into **1 single request** to the packager and fans the response back out.

### 3. Ultra-High-Volume Live Chat: Hierarchical Pub/Sub Fan-Out

A single channel with 1,000,000 viewers cannot live on one WebSocket server (each server holds ~50K–100K open TCP sockets, so one mega-channel spans **10–20 edge gateways** across multiple regions).
- **2-Tier Pub/Sub Tree:** Instead of every ingest worker pushing directly to 1M sockets, `Chat Ingest` publishes to a **Channel Hub Broker**, which fans out to **Regional Brokers**, which fan out to **Edge WS Gateways**.
- **100 ms Micro-Batching:** Edge gateways never send 500 tiny WebSocket frames per second per user. They buffer messages for `100 ms`, pack them into one compressed JSON/Protobuf array, and send 10 frames/sec—cutting syscall and TCP header overhead by **50×**!

### 4. Slow-Mode, Shadow-Banning & Graceful Load Shedding

When 50,000 people spam `"GG!"` per second, human eyes cannot read more than ~20–30 messages/sec anyway. Protect the platform with three layers:
- **Slow-Mode:** Enforce `SET slow:{cid}:{uid} 1 EX {sec} NX` in Redis (bypassed for moderators and VIPs).
- **Shadow-Ban:** If a user is in `shadowban:{cid}`, return `200 OK` and echo the message *only* on their own socket—never publishing to the broker. Trolls think they are chatting normally instead of creating 10 new burner accounts!
- **Priority Load Shedding:** Give every message a priority tier: `P0 = Streamer/Mod`, `P1 = Paid SuperChat`, `P2 = Subscriber`, `P3 = Normal Viewer`. Each 100 ms flush tick enforces a hard room cap (e.g., max 25 messages/sec visible per viewer): always deliver `P0` and `P1` 100% faithfully, and **probabilistically drop `P3` emote spam** when the channel queue exceeds threshold.

---

## Easy way to remember this

Think of a **stadium concert with a jumbotron and a megaphone**. The band feeds one camera into a giant broadcast truck (**Transcoder + LL-HLS CDN**) that puts the show on 1,000,000 TVs with only a 3-second delay. Meanwhile, the crowd's cheers (**Live Chat**) pass through bouncers who enforce slow-mode, hand trolls fake unplugged microphones (**Shadow-Ban**), and make sure VIP announcements always cut through the roar (**Priority Load Shedding**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: LL-HLS Partial-Segment Playlist & Origin-Shield Request Coalescer

```python
class LLHLSPackager:
    def __init__(self):
        self.parts = {}  # (msn, part) -> bytes
        self.origin_fetches = 0

    def publish_part(self, msn, part, payload):
        self.parts[(msn, part)] = payload

    def build_playlist(self, msn, latest_part):
        lines = ["#EXTM3U", "#EXT-X-VERSION:7", "#EXT-X-PART-INF:PART-TARGET=0.300"]
        for p in range(latest_part + 1):
            lines.append(f'#EXT-X-PART:DURATION=0.300,URI="seg_{msn}_p{p}.m4s"')
        lines.append(f'#EXT-X-PRELOAD-HINT:TYPE=PART,URI="seg_{msn}_p{latest_part + 1}.m4s"')
        return "\n".join(lines)

    def fetch_origin(self, key):
        self.origin_fetches += 1
        return self.parts[key]


class OriginShield:
    def __init__(self, packager):
        self.packager = packager
        self.cache = {}

    def get_batch_from_cdn_edges(self, edge_requests):
        # Coalesce identical concurrent CDN edge misses into 1 origin fetch
        results = []
        for key in edge_requests:
            if key not in self.cache:
                self.cache[key] = self.packager.fetch_origin(key)
            results.append(self.cache[key])
        return results


pkg = LLHLSPackager()
pkg.publish_part(42, 0, b"chunk-42-0")
pkg.publish_part(42, 1, b"chunk-42-1")
playlist = pkg.build_playlist(msn=42, latest_part=1)
assert '#EXT-X-PRELOAD-HINT:TYPE=PART,URI="seg_42_p2.m4s"' in playlist

shield = OriginShield(pkg)
# 500 global CDN edge PoPs miss simultaneously on the same 300ms part
responses = shield.get_batch_from_cdn_edges([(42, 1)] * 500)
assert len(responses) == 500 and pkg.origin_fetches == 1
print("Lab A PASS: LL-HLS playlist ready | 500 CDN edge misses coalesced into", pkg.origin_fetches, "origin fetch")
```

### Lab B: High-Volume Live Chat Router (Slow-Mode, Shadow-Ban & Priority Load Shedding)

```python
PRIORITY_RANK = {"STREAMER": 0, "MOD": 0, "PAID": 1, "SUB": 2, "NORMAL": 3}


class LiveChatRoom:
    def __init__(self, slow_mode_sec=5, max_broadcast_per_tick=3):
        self.slow_mode_sec = slow_mode_sec
        self.max_broadcast_per_tick = max_broadcast_per_tick
        self.last_sent_ts = {}
        self.shadow_banned = set()
        self.pending_tick = []

    def submit(self, user_id, tier, text, now_sec):
        # 1. Slow-mode check (mods & streamer exempt)
        if tier not in ("STREAMER", "MOD"):
            last = self.last_sent_ts.get(user_id, -999)
            if now_sec - last < self.slow_mode_sec:
                return "RATE_LIMITED"
            self.last_sent_ts[user_id] = now_sec

        # 2. Shadow-ban check: fake success to sender, never fan out
        if user_id in self.shadow_banned:
            return "ECHO_SENDER_ONLY"

        self.pending_tick.append({"user": user_id, "tier": tier, "text": text})
        return "QUEUED"

    def flush_tick(self):
        # 3. Priority load shedding: preserve P0/P1 messages, shed low-priority overflow
        self.pending_tick.sort(key=lambda m: PRIORITY_RANK[m["tier"]])
        delivered = self.pending_tick[: self.max_broadcast_per_tick]
        dropped = len(self.pending_tick) - len(delivered)
        self.pending_tick.clear()
        return delivered, dropped


room = LiveChatRoom(slow_mode_sec=5, max_broadcast_per_tick=3)
room.shadow_banned.add("troll_9")

assert room.submit("u1", "NORMAL", "GG!", 10) == "QUEUED"
assert room.submit("u1", "NORMAL", "GG again!", 12) == "RATE_LIMITED"  # Blocked by 5s slow mode
assert room.submit("troll_9", "NORMAL", "bad link", 10) == "ECHO_SENDER_ONLY"
assert room.submit("u2", "NORMAL", "lets go", 10) == "QUEUED"
assert room.submit("u3", "NORMAL", "pog", 10) == "QUEUED"
assert room.submit("vip_1", "PAID", "SuperChat $50!", 10) == "QUEUED"
assert room.submit("mod_1", "MOD", "Welcome everyone!", 10) == "QUEUED"

delivered, dropped = room.flush_tick()
tiers = [m["tier"] for m in delivered]
assert tiers == ["MOD", "PAID", "NORMAL"] and dropped == 2
print("Lab B PASS: Delivered priority tiers =", tiers, "| Gracefully shed =", dropped, "normal msgs")
```

### 3 quick variations to try

1. **Auto-bitrate ladder selector:** Build a simple client ABR loop that drops from `1080p` → `480p` whenever two consecutive 300 ms chunks take `> 350 ms` to download.
2. **HyperLogLog viewer counter:** Track unique active viewer IDs across 10 edge gateways with an approximate sketch and compare RAM usage against storing a raw `set` of 1M IDs.
3. **Sub-room sharding for 1M viewers:** Split a mega-channel into 20 visual chat shards (`chat_shard = user_id % 20`) so every viewer sees a lively, readable 25-msg/sec conversation while streamer/mod messages still broadcast to all 20 shards.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **Why use LL-HLS over WebRTC for 1,000,000 viewers?**  
   WebRTC requires stateful UDP media servers (SFUs) for every connection—costing thousands of specialized servers at 1M viewers. LL-HLS rides on standard HTTP/2 **CDN edge caches**, cutting cost by 5–10× while still achieving a crisp 2–4 second latency. Reserve WebRTC for ultra-low-latency auctions or interactive co-streaming.

2. **How do you prevent someone from stealing a streamer's RTMP stream key?**  
   Never store plaintext keys—store only a **SHA-256 hash** in Postgres, transmit ingest over **RTMPS (TLS)** or encrypted **SRT**, provide instant 1-click key rotation, and allow broadcasters to bind ingest to an IP allowlist or OAuth-signed short-lived ingest tokens.

3. **What if the single Transcoder node handling a 1M-viewer esports final crashes?**  
   For top-tier channels, run **Active-Active Dual Ingest + Dual Transcoding** in two availability zones! The `LL-HLS Packager` publishes both primary and backup rendition URLs inside `master.m3u8`; if primary segments return 404/5xx, players seamlessly fail over to the backup rendition with zero blackout.

4. **How do you keep the live viewer count accurate without hammering the database?**  
   Each viewer sends a lightweight heartbeat every 30 seconds (or edge WS gateways aggregate connected sockets per channel locally every 10 seconds). Gateways push counts into a **Redis HyperLogLog** or summed counter per channel, and clients read the cached number every 15 seconds—exactness to the single digit isn't needed!

5. **How do you show synchronized chat messages when someone watches the VOD replay the next day?**  
   Record `offset_ms = message_ts - stream_started_at` alongside each chat row in `ScyllaDB` (or export closed 5-minute chat buckets to S3 JSON chunks on stream end). During VOD playback, the video player pre-fetches the next 60-second chat chunk from CDN just like subtitles.

---

## 30-second chapter cheat sheet

- **Decouple video & chat:** Video is **1-to-1M HTTP CDN fan-out**; chat is **N-to-1M stateful WebSocket fan-out**—never let chat overload affect video playback.
- **Low-latency video:** Ingest via **RTMP/SRT** → GPU **GOP-aligned transcoding** → **LL-HLS** (300 ms `EXT-X-PART` + blocking reloads + preload hints) + **Origin Shield** request coalescing = **2–4s latency** at 35 Tbps scale.
- **Survive 50K msgs/sec chat:** Use a **2-tier hierarchical pub/sub tree**, **100 ms micro-batching**, Redis **slow-mode/shadow-ban** filters, and **priority load shedding** (always keep Streamer/Mod/Paid messages, shed excess emote spam).

**Next chapter — Practice 39 — Design a Distributed Log Aggregation & Search Platform (ELK / Splunk).**

---

## Technical References

- [Apple Developer: Enabling Low-Latency HTTP Live Streaming (LL-HLS)](https://developer.apple.com/documentation/http-live-streaming/enabling-low-latency-http-live-streaming-hls)
- [SRT Alliance: Secure Reliable Transport Technical Overview](https://www.srtalliance.org/srt-protocol-technical-overview/)
- [Twitch Engineering: Live Video Transcoding & Distribution at Scale](https://blog.twitch.tv/en/tags/engineering/)
- [Cloudflare Docs: Tiered Cache & Origin Shield Request Collapsing](https://developers.cloudflare.com/cache/how-to/tiered-cache/)
- [Redis Documentation: HyperLogLog Probabilistic Counting](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/)
