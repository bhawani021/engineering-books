# Chapter 45 — Practice 37 — Design a Video Conferencing & Live Webinar Platform (Zoom / Google Meet)

*System Design Interview Preparation: From Zero to Offer · Part 9 — Extended Advanced Practice Projects (Level 3)*  
**Bhawani Shanker**

> **Where we are:** Step 45 of 60 · Practice 37 of 50 (Level 3 — Advanced) · Previously: Product Review, Ratings & Q&A System · Now: Video Conferencing & Live Webinar Platform · Next: Live Streaming & Chat Platform  
> **One-sentence big idea:** Separate **TCP/WebSocket signaling** from **UDP/SRTP media**, route 5–100 person calls through a **Selective Forwarding Unit (SFU) with Simulcast** so servers never transcode video in real time, and bridge 10,000-viewer webinars via **Cascading SFUs + LL-HLS**.

---

## Step 1 (R): Clarifying Requirements

Real-time video fails instantly if latency crosses ~200 ms. People start talking over each other and hang up. Scope both interactive calls and large webinars in the first three minutes.

**Functional requirements:**
- **Create & join meetings:** Generate meeting links, enforce waiting rooms/passcodes, and join with audio, video, and screen sharing.
- **Interactive group calls:** Support 2 to 100 active participants with dynamic gallery/speaker views and automatic **Active-Speaker detection**.
- **Live webinars:** Support 1–10 panelists broadcasting to up to **10,000 view-only attendees** with hand-raising to promote an attendee to speaker.
- **Adaptive quality:** Smoothly downgrade video resolution on weak Wi-Fi instead of freezing audio.
- **Cloud recording & transcripts:** Record meetings to object storage and generate searchable speaker-diarized transcripts after the call.

**Non-functional requirements:**
- **Ultra-low glass-to-glass latency:** `< 150 ms` p95 for interactive calls (`< 3s` is acceptable for view-only webinar attendees).
- **Audio-first reliability:** Audio must survive 5–10% packet loss; drop video frames before dropping voice.
- **Global reach:** Terminate media on the closest regional PoP (Point of Presence) to keep round-trip time low.
- **End-to-end transport encryption:** Mandatory DTLS-SRTP encryption for all media packets.

**Out of scope:** Virtual backgrounds/AI beauty filters (client-side GPU), calendar integrations, PSTN phone dial-in, and billing plans.

---

## Step 2 (E): Back-of-the-Envelope Math

Media bandwidth dominates everything. Control-plane QPS is tiny by comparison:

- **Scale:** 20 million DAU; **2 million concurrent participants** at peak (roughly **250,000 concurrent meetings**, average 8 people/room).
- **Signaling QPS:** 250K meetings/hour starting at top-of-the-hour spikes (`:00` and `:30`) ≈ **5,000 join requests/sec** at peak. Easy for a handful of stateless API servers.
- **Media bitrate per user:**
  - Uplink with **Simulcast** (3 layers: 720p @ 1.5 Mbps + 360p @ 500 kbps + 180p @ 150 kbps + Opus audio @ 48 kbps) ≈ **2.2 Mbps** uplink per active camera.
  - Downlink per viewer (1 active speaker @ 720p + 8 gallery thumbnails @ 180p + audio) ≈ **2.8 Mbps** downlink.
- **Total cluster egress bandwidth:** 2M concurrent users × 2.8 Mbps ≈ **5.6 Tbps** globally!
- **SFU capacity:** One 64-core media server with a 25 Gbps NIC saturates around **18 Gbps usable** ≈ **6,400 concurrent streams**. At 5.6 Tbps, we need ~**350–450 SFU nodes** worldwide (with 30% headroom).
- **Cloud recording storage:** Suppose 10% of meetings record (25K concurrent × 45 min avg) at ~1.2 Mbps composite ≈ 400 MB/meeting → **~10 TB/hour** written to S3.

**Math takeaway:** Signaling is cheap; **network I/O on media servers** is the bottleneck. If a server had to decode and re-encode 2M video streams (MCU), CPU cost would be 20× higher. Forwarding encrypted UDP packets without decoding (**SFU**) is the only way unit economics work.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core REST & WebSocket Signaling APIs

| Protocol & Endpoint | Payload / Event | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/meetings` | `{ host_id, mode: "MEETING" \| "WEBINAR", passcode }` | `201 { meeting_id, join_url }` | Create scheduled or instant meeting room |
| `POST /v1/meetings/{id}/join` | `{ user_id, region_hint }` | `200 { token, sfu_url, ice_servers[] }` | Authenticate user & assign nearest SFU + STUN/TURN |
| `WSS /v1/signal` | `sdp_offer`, `sdp_answer`, `ice_candidate` | Real-time JSON signaling messages | Negotiate WebRTC codecs, DTLS keys & NAT traversal |
| `POST /v1/meetings/{id}/recording` | `{ action: "START" \| "STOP" }` | `202 { recording_id, status }` | Spawn or stop headless Recording Bot on SFU |
| `GET /v1/meetings/{id}/artifacts` | None | `200 { mp4_url, transcript_url }` | Fetch pre-signed S3 links for replay & transcript |

### High-Level Architecture

```mermaid
flowchart LR
    subgraph Clients["Participant Clients (WebRTC)"]
        U1["Speaker A"]
        U2["Participant B"]
        W1["10K Webinar Viewers"]
    end

    subgraph ControlPlane["Control & Signaling Plane (TCP / WSS)"]
        GW["API Gateway & Auth"]
        SIG["Signaling Cluster (WSS)"]
        LB["Geo-Media Allocator"]
        DB[("PostgreSQL (Meetings & Artifacts)")]
        RD[("Redis (Room->SFU & Roster)")]
    end

    subgraph MediaPlane["Media Plane (UDP / SRTP)"]
        STUN["STUN / TURN Relay Pool"]
        SFU1["Primary SFU (US-East)"]
        SFU2["Cascaded SFU (EU-West)"]
        HLS["Webinar LL-HLS Packager + CDN"]
        REC["Headless Recording Bot"]
    end

    U1 & U2 -->|HTTPS/WSS| GW --> SIG
    SIG --> LB --> RD
    GW --> DB
    U1 & U2 <-->|UDP SRTP / ICE| STUN
    U1 & U2 <-->|UDP SRTP Simulcast| SFU1
    SFU1 <-->|Backbone Cascading| SFU2
    SFU1 --> HLS --> W1
    SFU1 --> REC --> S3[("S3 Recordings & ASR Transcripts")]
```

**Flow summary:** Clients hit `API Gateway` over HTTPS to get a signed room token, a list of `STUN/TURN` servers, and the best regional `SFU` chosen by `Geo-Media Allocator`. Next, clients open a persistent WebSocket to `Signaling Cluster` to exchange **SDP** (codec capabilities) and **ICE** (IP/port) candidates. Once the handshake completes, **all audio and video flow directly over UDP/SRTP** to the assigned SFU—bypassing the API and signaling servers completely.

### UML Design

#### Media Routing & Conferencing Class Diagram

```mermaid
classDiagram
    class SignalingServer {
        -RedisClient roomDirectory
        -MediaAllocator allocator
        +handleJoin(userId, meetingId) JoinGrant
        +relaySdpOffer(meetingId, userId, sdp) SdpAnswer
        +relayIceCandidate(meetingId, userId, candidate) void
    }
    class SFURouter {
        -string sfuId
        -Map~string, RoomSession~ rooms
        -ActiveSpeakerDetector speakerDetector
        +publishTrack(roomId, senderId, simulcastLayers) void
        +selectLayerForSubscriber(subId, availableKbps) LayerId
        +forwardRtpPacket(packet) void
    }
    class SimulcastTrack {
        +string trackId
        +string senderId
        +int lowKbps
        +int midKbps
        +int highKbps
    }
    class ActiveSpeakerDetector {
        -Map~string, float~ smoothedDb
        +onAudioLevelHeader(userId, audioDb, tsMs) void
        +getTopSpeakers(roomId, limit) List~string~
    }
    class RecordingBot {
        -S3Uploader s3
        -ASRQueue transcriptionQueue
        +attachToRoom(sfuId, roomId) void
        +finalizeAndUpload(recordingId) Artifact
    }
    SignalingServer --> SFURouter : assigns rooms & negotiates SDP
    SFURouter *-- SimulcastTrack : routes without decoding
    SFURouter --> ActiveSpeakerDetector : inspects RTP header
    SFURouter --> RecordingBot : forks encrypted media stream
```

#### WebRTC Join & Media Handshake Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client Browser
    participant API as Meeting API + Allocator
    participant SIG as Signaling (WSS)
    participant STUN as STUN / TURN
    participant SFU as Regional SFU (UDP)

    C->>API: POST /v1/meetings/{id}/join
    API-->>C: 200 { jwt, sfu_id, stun_turn_urls }
    C->>STUN: STUN Binding Request (discover public IP:port)
    STUN-->>C: Reflexive ICE Candidate (203.0.113.5:54321)
    C->>SIG: WSS sdp_offer + ICE candidates
    SIG->>SFU: Allocate DTLS-SRTP transport & tracks
    SFU-->>SIG: sdp_answer + SFU ICE candidates
    SIG-->>C: WSS sdp_answer + SFU ICE candidates
    C<<->>SFU: DTLS Handshake over UDP (verify fingerprint & keys)
    C->>SFU: SRTP Audio + Simulcast Video (180p / 360p / 720p)
    SFU-->>C: Forwarded SRTP (720p Active Speaker + 180p Grid)
```

### Detailed Database & Storage Schema Design

Meeting metadata and recordings live in **PostgreSQL** (low QPS, ACID compliance for permissions and artifacts), while ephemeral live-call state (room-to-SFU mapping, participant rosters, SFU CPU/bandwidth load) lives in **Redis** with short TTLs.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    MEETINGS ||--o{ MEETING_PARTICIPANTS : "contains"
    MEETINGS ||--o{ RECORDING_ARTIFACTS : "produces"
    RECORDING_ARTIFACTS ||--o{ TRANSCRIPT_SEGMENTS : "transcribed into"

    MEETINGS {
        bigint meeting_id PK
        bigint host_user_id
        varchar room_code UK
        varchar mode
        varchar status
        varchar primary_sfu_region
        timestamp created_at
        timestamp ended_at
    }
    MEETING_PARTICIPANTS {
        bigint meeting_id PK
        bigint user_id PK
        varchar role
        varchar assigned_sfu_id
        timestamp joined_at
        timestamp left_at
    }
    RECORDING_ARTIFACTS {
        bigint recording_id PK
        bigint meeting_id FK
        varchar status
        text s3_media_uri
        int duration_sec
        timestamp created_at
    }
    TRANSCRIPT_SEGMENTS {
        bigint segment_id PK
        bigint recording_id FK
        bigint speaker_user_id
        int start_ms
        int end_ms
        text transcript_text
    }
```

#### Relational SQL DDL (PostgreSQL — Control Plane & Artifacts)

```sql
CREATE TABLE meetings (
    meeting_id         BIGINT       PRIMARY KEY,
    host_user_id       BIGINT       NOT NULL,
    room_code          VARCHAR(16)  NOT NULL UNIQUE,
    mode               VARCHAR(16)  NOT NULL CHECK (mode IN ('MEETING', 'WEBINAR')),
    status             VARCHAR(16)  NOT NULL DEFAULT 'SCHEDULED'
                       CHECK (status IN ('SCHEDULED', 'LIVE', 'ENDED')),
    primary_sfu_region VARCHAR(32)  NOT NULL,
    created_at         TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    ended_at           TIMESTAMPTZ  NULL
);

CREATE INDEX idx_meetings_host_created
    ON meetings (host_user_id, created_at DESC);

CREATE TABLE meeting_participants (
    meeting_id      BIGINT      NOT NULL REFERENCES meetings(meeting_id),
    user_id         BIGINT      NOT NULL,
    role            VARCHAR(16) NOT NULL CHECK (role IN ('HOST', 'PANELIST', 'ATTENDEE')),
    assigned_sfu_id VARCHAR(64) NOT NULL,
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    left_at         TIMESTAMPTZ NULL,
    PRIMARY KEY (meeting_id, user_id, joined_at)
);

CREATE TABLE recording_artifacts (
    recording_id BIGINT      PRIMARY KEY,
    meeting_id   BIGINT      NOT NULL REFERENCES meetings(meeting_id),
    status       VARCHAR(24) NOT NULL CHECK (status IN ('RECORDING', 'PROCESSING', 'READY', 'FAILED')),
    s3_media_uri TEXT        NULL,
    duration_sec INTEGER     NULL CHECK (duration_sec >= 0),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_recordings_meeting_created
    ON recording_artifacts (meeting_id, created_at DESC);

CREATE TABLE transcript_segments (
    segment_id      BIGINT  PRIMARY KEY,
    recording_id    BIGINT  NOT NULL REFERENCES recording_artifacts(recording_id),
    speaker_user_id BIGINT  NOT NULL,
    start_ms        INTEGER NOT NULL CHECK (start_ms >= 0),
    end_ms          INTEGER NOT NULL CHECK (end_ms > start_ms),
    transcript_text TEXT    NOT NULL
);

CREATE INDEX idx_transcript_recording_time
    ON transcript_segments (recording_id, start_ms ASC);
```

#### Redis Key Schema (Live Media Routing & SFU Health)

| Purpose | Redis Key Pattern | Data Type | TTL | Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| **Room → SFU Pinning** | `room:sfu:{meeting_id}` | `HASH` (`primary_sfu`, `cascaded_sfus`) | `6h` (refreshed) | Ensures all users in a region land on the same SFU atomically (`HSETNX`) |
| **SFU Load Pool** | `sfu:load:{region}` | `ZSET` (member=`sfu_id`, score=Mbps) | `15s` heartbeat | Allocator picks least-loaded healthy SFU in `O(log N)` |
| **Active Roster** | `room:roster:{meeting_id}` | `HASH` (`user_id -> role,muted,hand`) | `6h` | Fast mute/kick/hand-raise state sync across signaling nodes |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. WebRTC Signaling (SDP / ICE / STUN / TURN) vs. Media Plane over UDP

Two phones behind home Wi-Fi routers cannot simply dial each other's private IP (`192.168.1.4`). WebRTC solves this in two cleanly separated planes:
- **Signaling Plane (TCP/WSS):** Exchanges **SDP** (Session Description Protocol: supported codecs like Opus/VP9/AV1, resolutions, DTLS certificate fingerprints) and **ICE** (Interactive Connectivity Establishment) network candidates. Because signaling happens only on join/renegotiation, reliable TCP/WebSocket is ideal.
- **NAT Traversal (STUN & TURN):** A client pings a cheap **STUN** server to learn its public IP and port (works for ~80–85% of users). Strict corporate firewalls block direct UDP, so the remaining ~15–20% fall back to a **TURN** relay over UDP/443 or TLS/443.
- **Media Plane (UDP + SRTP):** Never run real-time video over TCP! TCP retries lost packets in strict order, causing **head-of-line blocking** (a 1-second freeze followed by fast-forwarded audio). Over UDP/SRTP, if one video frame from 200 ms ago is lost, we drop it and play the fresh frame instead.

### 2. P2P Mesh vs. SFU vs. MCU (and Why SFU + Simulcast Wins)

This is the single most important architecture table to draw on the whiteboard:

| Topology | How It Works | Uplink Streams / User | Server CPU Cost | Sweet Spot |
| :--- | :--- | :--- | :--- | :--- |
| **P2P Mesh** | Every user sends video directly to every other user | `N - 1` (explodes fast!) | Zero (STUN only) | 2–4 participants |
| **MCU** (Multipoint Control Unit) | Server decodes all streams, composites 1 grid video, re-encodes | `1` | **Extreme** (GPU/CPU farm) | Legacy SIP hardware, low-power phones |
| **SFU** (Selective Forwarding Unit) | Server receives streams and forwards packets untouched | `1` (or 3 Simulcast layers) | **Low** (packet copy only) | **5–100 participants (Zoom / Meet)** |

**Why Simulcast completes the SFU:** Imagine Alice has 1 Gbps fiber and Bob is on shaky 3G in a train. With an SFU alone, if Alice sends only 720p, Bob's connection chokes. With **Simulcast** (or **SVC — Scalable Video Coding**), Alice's laptop encodes three tiny-overhead streams simultaneously: **High (720p)**, **Mid (360p)**, and **Low (180p)**. Using **TWCC** (Transport-Wide Congestion Control) feedback, the SFU measures Bob's downlink capacity every second and switches Bob to Alice's `180p` layer instantly—with **zero server transcoding**!

**Scaling to 10,000-viewer Webinars:** One SFU handles ~500–1,000 subscribers per room comfortably. For a 10,000-person webinar:
1. **Cascading SFUs:** Panelists publish to the primary SFU (`US-East`), which forwards a single copy over private cloud backbone links to edge SFUs (`EU-West`, `AP-South`) for interactive Q&A attendees.
2. **LL-HLS Bridge:** Pure view-only attendees don't need 150 ms latency. One subscriber stream from the SFU feeds an **LL-HLS packager → global CDN**, effortlessly scaling to 10,000 or 1,000,000 viewers at pennies per gigabyte!

### 3. Active-Speaker Detection Without Decrypting Media

In a 50-person call, sending 49 video streams to every laptop wastes huge bandwidth and melts batteries. The SFU only forwards the **top 1–9 active speakers** (plus any user pinned on screen) and pauses video for silent off-screen tiles.

How does the SFU know who is speaking without decoding Opus audio? Every RTP audio packet carries a tiny unencrypted **RFC 6464 Audio-Level Header Extension** (1 byte, `0` to `127 dBov`). The SFU reads that single byte at wire speed, applies an exponential moving average with a **500 ms hold timer (hysteresis)** so a quick cough or keyboard click doesn't flicker the main stage, and broadcasts a lightweight `active_speaker_changed` data-channel event.

### 4. Cloud Recording & Post-Call Transcripts

Never burden the hot SFU forwarding loop with disk writes or video compositing. Instead, spawn a **Headless Recording Bot** that joins the SFU like a silent participant:
- It records raw per-speaker audio/video tracks (with exact NTP timestamps) in 10-second chunks straight to **S3**.
- When the meeting ends, an async **Media Pipeline** runs two parallel jobs: (1) FFmpeg composites the active-speaker/screen-share layout into an MP4, and (2) an **ASR (Automatic Speech Recognition)** worker transcribes each clean per-speaker audio track—giving near-100% accurate **speaker diarization** because every speaker's audio is already isolated!

---

## Easy way to remember this

Think of an **SFU like a smart postal sorting desk with three envelope sizes (S, M, L)**. Every speaker drops three copies of their postcard on the desk. The clerk never opens or rewrites a single letter—they just glance at the volume badge on the outside to spot who is talking, hand the Large postcard to folks with fast mailboxes, hand the Small postcard to folks on slow roads, and let a TV camera crew film the stage for 10,000 spectators outside.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: SFU Simulcast Layer Router & Mesh-vs-SFU Uplink Comparison

```python
class SFUSimulcastRouter:
    LAYERS = [("720p", 1500), ("360p", 500), ("180p", 150)]  # (label, kbps)

    def __init__(self):
        self.publishers = {}  # user_id -> available layers

    def publish(self, user_id):
        self.publishers[user_id] = list(self.LAYERS)

    def route_for_subscriber(self, sub_id, downlink_cap_kbps, active_speaker):
        budget = downlink_cap_kbps
        plan = {}
        # Always prioritize the active speaker first
        ordered = [active_speaker] + [u for u in self.publishers if u != active_speaker and u != sub_id]
        for sender in ordered:
            chosen = None
            for label, kbps in self.publishers[sender]:
                # Non-active tiles cap at 180p thumbnail to save bandwidth
                if sender != active_speaker and label != "180p":
                    continue
                if kbps <= budget:
                    chosen = (label, kbps)
                    budget -= kbps
                    break
            plan[sender] = chosen[0] if chosen else "AUDIO_ONLY"
        return plan


sfu = SFUSimulcastRouter()
for u in ["alice", "bob", "carol", "dave"]:
    sfu.publish(u)

fiber_plan = sfu.route_for_subscriber("bob", downlink_cap_kbps=2500, active_speaker="alice")
mobile_plan = sfu.route_for_subscriber("bob", downlink_cap_kbps=400, active_speaker="alice")

assert fiber_plan == {"alice": "720p", "carol": "180p", "dave": "180p"}
assert mobile_plan == {"alice": "180p", "carol": "180p", "dave": "AUDIO_ONLY"}

# Compare uplink cost for 20-person call: Mesh sends 19x720p vs SFU sends 1 simulcast bundle
n = 20
mesh_uplink_kbps = (n - 1) * 1500
sfu_uplink_kbps = sum(kbps for _, kbps in SFUSimulcastRouter.LAYERS)
assert sfu_uplink_kbps < mesh_uplink_kbps / 10
print(f"Lab A PASS: Fiber={fiber_plan} | Mobile={mobile_plan} | Uplink savings={mesh_uplink_kbps}->{sfu_uplink_kbps} kbps")
```

### Lab B: Active-Speaker Hysteresis Detector & Cascaded SFU Webinar Fan-Out

```python
class ActiveSpeakerDetector:
    def __init__(self, hold_ms=500, silence_threshold_db=-45.0):
        self.hold_ms = hold_ms
        self.silence_threshold_db = silence_threshold_db
        self.levels = {}
        self.current_speaker = None
        self.last_switch_ms = -10_000

    def on_rtp_audio_header(self, user_id, db_level, ts_ms):
        prev = self.levels.get(user_id, db_level)
        # Exponential moving average smooths brief clicks/coughs
        self.levels[user_id] = round(0.6 * db_level + 0.4 * prev, 2)
        loudest_user, loudest_db = max(self.levels.items(), key=lambda kv: kv[1])
        if loudest_db < self.silence_threshold_db:
            return self.current_speaker
        if self.current_speaker is None or (
            loudest_user != self.current_speaker and ts_ms - self.last_switch_ms >= self.hold_ms
        ):
            self.current_speaker = loudest_user
            self.last_switch_ms = ts_ms
        return self.current_speaker


def simulate_cascaded_sfu(total_viewers, per_sfu_cap=500, panelist_bitrate_mbps=2.0):
    edge_sfus = (total_viewers + per_sfu_cap - 1) // per_sfu_cap
    primary_egress_mbps = edge_sfus * panelist_bitrate_mbps
    naive_single_sfu_mbps = total_viewers * panelist_bitrate_mbps
    return edge_sfus, primary_egress_mbps, naive_single_sfu_mbps


det = ActiveSpeakerDetector(hold_ms=500)
assert det.on_rtp_audio_header("alice", -18.0, 1000) == "alice"
# Brief cough from Bob 200ms later is suppressed by hold timer + smoothing
assert det.on_rtp_audio_header("bob", -10.0, 1200) == "alice"
# Bob keeps speaking past hold window -> smoothly takes main stage
assert det.on_rtp_audio_header("bob", -12.0, 1600) == "bob"

edges, primary_mbps, naive_mbps = simulate_cascaded_sfu(total_viewers=10_000)
assert edges == 20 and primary_mbps == 40.0 and naive_mbps == 20_000.0
print(f"Lab B PASS: ActiveSpeaker={det.current_speaker} | 10K Webinar Primary SFU egress={primary_mbps} Mbps (vs {naive_mbps} Mbps single-SFU)")
```

### 3 quick variations to try

1. **VP9/AV1 SVC layers:** Replace the 3 independent Simulcast streams in Lab A with a single layered SVC stream (`base + spatial_1 + spatial_2`) and measure the ~25% uplink bandwidth savings.
2. **TURN cost tracker:** Tag 18% of participants as `firewall_blocked=True`, route them through a TURN relay pool, and estimate egress dollars per 1M meeting minutes.
3. **SFU failover:** Simulate an SFU node crash mid-call and verify clients reconnect to a warm standby SFU using an ICE restart within 3 seconds.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What happens if an SFU crashes in the middle of a 50-person executive meeting?**  
   Signaling detects missed heartbeats within 3–5 seconds, assigns a healthy backup SFU in Redis (`room:sfu:{id}`), and pushes a `reconnect_sfu` event over WebSocket. Clients trigger a WebRTC **ICE restart** and resume media seamlessly in ~2–4 seconds without anyone clicking "rejoin".

2. **How do you handle a call with 20 people in New York and 20 people in Tokyo?**  
   Never force Tokyo users to haul 20 individual streams across the Pacific! Place one **SFU in US-East** and one **SFU in AP-Northeast**, and connect them with a single **Cascaded SFU backbone pipe** over private cloud fiber. Each user sends media to their local SFU (`< 25 ms` RTT), and only active streams cross the ocean once.

3. **Can you do true End-to-End Encryption (E2EE) if an SFU sits in the middle?**  
   Standard WebRTC DTLS-SRTP terminates encryption at the SFU so it can inspect headers and rewrite RTP sequence numbers. For true E2EE (Zoom E2EE / Google Meet Insertable Streams), clients add a second **SFrame** encryption layer over the video/audio payload using a group key shared only among participants—leaving routing headers readable by the SFU while keeping the media opaque. Note that cloud recording must be disabled in strict E2EE mode.

4. **Why do meetings suddenly lag at 9:00 AM and 10:00 AM sharp?**  
   Classic **top-of-the-hour thundering herd**! Thousands of calendar invites fire simultaneously at `:00`. Mitigate by pre-warming stateless signaling pods 5 minutes before `:00` and `:30`, jittering non-critical telemetry calls, and caching meeting metadata in Redis before the host joins.

5. **How does screen sharing differ from webcam video?**  
   Webcam video favors smooth motion (`30 fps`, lower sharpness); screen sharing (code or spreadsheets) favors **crisp text at high resolution (`1080p`) with low frame rate (`5–15 fps`)**. Publish screen share as a dedicated WebRTC track with content-hint `"detail"` and give it highest priority in SFU bandwidth allocation.

---

## 30-second chapter cheat sheet

- **Two planes:** Keep **Signaling (SDP/ICE over WSS/TCP)** separate from **Media (UDP/SRTP)**—never run live video over TCP because of head-of-line blocking.
- **NAT traversal:** Use cheap **STUN** for ~85% of users and **TURN** relays over port 443 for strict corporate firewalls.
- **Topology winner:** **SFU + Simulcast (180p/360p/720p)** beats P2P Mesh (`O(N^2)`) and MCU (huge transcode CPU) for 5–100 participants; add **Cascading SFUs + LL-HLS** for 10,000-viewer webinars.
- **Smart optimizations:** Detect active speakers via **unencrypted RTP audio-level headers + 500 ms hysteresis**, and offload cloud recording/ASR transcripts to an async **Headless Recording Bot → S3**.

**Next chapter — Practice 38 — Design a Live Streaming & Chat Platform (Twitch / YouTube Live).**

---

## Technical References

- [WebRTC 1.0 W3C Specification: Real-Time Communication in Browsers](https://www.w3.org/TR/webrtc/)
- [RFC 6464: A Real-Time Transport Protocol (RTP) Header Extension for Client-to-Mixer Audio Level Indication](https://datatracker.ietf.org/doc/html/rfc6464)
- [RFC 8445: Interactive Connectivity Establishment (ICE) for NAT Traversal](https://datatracker.ietf.org/doc/html/rfc8445)
- [LiveKit Architecture Docs: Distributed SFU & Simulcast Routing](https://docs.livekit.io/home/get-started/architecture/)
- [IETF SFrame: Secure Frame End-to-End Media Encryption](https://datatracker.ietf.org/doc/html/rfc9605)
