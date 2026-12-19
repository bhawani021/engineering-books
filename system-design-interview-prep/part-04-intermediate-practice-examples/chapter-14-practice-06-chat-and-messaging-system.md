# Chapter 14 — Practice 6 — Design a Chat & Messaging System (WhatsApp / Slack)

*System Design Interview Preparation: From Zero to Offer · Part 4 — Intermediate Practice Examples (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 14 of 60 · Practice 6 of 50 (Level 2 — Intermediate) · Previously: Social Media News Feed · Now: Chat & Messaging System · Next: Notification System  
> **One-sentence big idea:** Keep persistent WebSocket connections on stateful gateways, track who is connected where in a fast Session Registry, and use per-conversation sequence cursors so every device stays in order even after going offline.

---

## Step 1 (R): Clarifying Requirements

Chat looks simple on the surface, yet real-time delivery, offline sync, and ordering quickly expose subtle bugs. Clarify the exact scope first.

**Functional requirements:**
- **1-on-1 chat:** Two users exchange text messages in real time.
- **Group chat:** Small-to-medium groups (up to 500 members) receive messages from any member.
- **Delivery receipts:** Show **Sent** (server stored it), **Delivered** (recipient's device received it), and **Read** (recipient opened the chat).
- **Online presence:** Show whether a contact is online or "last seen at ...".
- **Multi-device & offline sync:** Messages sent while a phone is in airplane mode must sync in exact order when it reconnects.

**Non-functional requirements:**
- **Low latency:** End-to-end delivery under 150 ms when both users are online.
- **Strict per-conversation ordering:** Everyone in a chat sees messages in the exact same sequence.
- **Durability:** Once a sender sees the "Sent" check mark, the message must never be lost.
- **Massive concurrent connections:** Millions of users stay connected at the same time.

**Out of scope:** Voice/video calling (WebRTC), end-to-end encryption key exchange details, and full-text search across old chats.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a WhatsApp-style service with clean, easy numbers.

- **Users:** 100 million DAU, with **20 million concurrent online connections** at peak.
- **Messages:** Average user sends 40 messages/day → 4 billion messages/day ≈ **46,000 messages/sec** (peak 3× ≈ **140,000 messages/sec**).
- **Message storage:** Average message row is ~200 bytes (ID, conversation ID, sender, text, timestamp). 4B × 200 B = **800 GB/day** (~290 TB/year).
- **WebSocket servers:** One tuned Linux box easily holds **100,000 open WebSocket connections** (~10 KB RAM per socket ≈ 1 GB RAM). For 20M concurrent users, we need **~200–250 Chat Gateway servers** (with headroom).
- **Session Registry (Redis):** 20M entries × ~100 bytes (`user_id -> gateway_host`) = **~2 GB RAM**. Easily fits in a tiny Redis cluster!

Notice the big shift from Chapter 13: regular HTTP APIs are stateless, but chat servers hold **long-lived, stateful WebSocket connections**.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core Protocol & APIs

- **WebSocket connection:** `wss://chat.example.com/ws?token={jwt}&device_id={dev}`
  - Client sends: `{ "type": "SEND_MSG", "client_msg_id": "uuid-1", "conv_id": "c42", "text": "Hi!" }`
  - Server pushes: `{ "type": "NEW_MSG", "conv_id": "c42", "seq": 108, "text": "Hi!" }`
  - Client acknowledges: `{ "type": "ACK", "conv_id": "c42", "seq": 108, "status": "DELIVERED" }`
- **REST Sync API (reconnect):** `GET /v1/conversations/{conv_id}/messages?after_seq=105&limit=50`

### Detailed Database & Storage Schema Design

Chat workloads split cleanly into three storage tiers: a **wide-column message store** (Cassandra / ScyllaDB) optimized for append-heavy per-conversation timeline reads, a **relational metadata store** (sharded PostgreSQL) for conversations and membership watermarks, and **Redis** for sub-millisecond session and presence lookups.

```mermaid
erDiagram
    USERS ||--o{ USER_DEVICES : owns
    USERS ||--o{ CONVERSATION_MEMBERS : joins
    CONVERSATIONS ||--|{ CONVERSATION_MEMBERS : contains
    CONVERSATIONS ||--o{ MESSAGES : stores
    USERS ||--o{ MESSAGES : sends

    USERS {
        bigint user_id PK
        varchar username
        varchar display_name
        timestamp created_at
    }
    USER_DEVICES {
        varchar device_id PK
        bigint user_id FK
        varchar platform
        varchar push_token
        timestamp last_active_at
    }
    CONVERSATIONS {
        bigint conversation_id PK
        varchar conv_type
        varchar title
        bigint last_seq_id
        timestamp updated_at
    }
    CONVERSATION_MEMBERS {
        bigint conversation_id PK
        bigint user_id PK
        bigint last_delivered_seq
        bigint last_read_seq
        timestamp joined_at
    }
    MESSAGES {
        bigint conversation_id PK
        int month_bucket PK
        bigint seq_id PK
        uuid message_id
        bigint sender_id FK
        uuid client_msg_id
        text body
        varchar media_url
        timestamp created_at
    }
```

#### 1. Wide-Column Message Store (Cassandra / ScyllaDB CQL)

```sql
-- Partitioned by (conversation_id, month_bucket) so active group chats never create
-- unbounded giant partitions; clustered by seq_id DESC for instant "latest 50" reads.
CREATE TABLE messages (
    conversation_id  BIGINT,
    month_bucket     INT,          -- e.g., 202612 (YYYYMM)
    seq_id           BIGINT,       -- server-assigned monotonic counter per conversation
    message_id       UUID,
    sender_id        BIGINT,
    client_msg_id    UUID,         -- idempotency token from client
    body             TEXT,
    media_url        TEXT,
    created_at       TIMESTAMP,
    PRIMARY KEY ((conversation_id, month_bucket), seq_id)
) WITH CLUSTERING ORDER BY (seq_id DESC);
```

#### 2. Relational Metadata & Watermark Receipts (Sharded PostgreSQL)

```sql
CREATE TABLE conversations (
    conversation_id  BIGINT PRIMARY KEY,
    conv_type        VARCHAR(16) NOT NULL CHECK (conv_type IN ('DIRECT', 'GROUP')),
    title            VARCHAR(120),
    last_seq_id      BIGINT NOT NULL DEFAULT 0,
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE conversation_members (
    conversation_id    BIGINT NOT NULL REFERENCES conversations(conversation_id),
    user_id            BIGINT NOT NULL,
    last_delivered_seq BIGINT NOT NULL DEFAULT 0,
    last_read_seq      BIGINT NOT NULL DEFAULT 0,
    joined_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (conversation_id, user_id)
);

-- Fast "inbox list" query: fetch all conversations for a user sorted by recent activity
CREATE INDEX idx_members_user_conv
    ON conversation_members (user_id, conversation_id);

CREATE TABLE user_devices (
    device_id       VARCHAR(64) PRIMARY KEY,
    user_id         BIGINT NOT NULL,
    platform        VARCHAR(16) NOT NULL CHECK (platform IN ('IOS', 'ANDROID', 'WEB')),
    push_token      TEXT NOT NULL,
    last_active_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_user_devices_user ON user_devices (user_id);
```

#### 3. Redis Key Layouts (Sessions, Presence & Idempotency)

| Purpose | Redis Key Pattern | Data Type & Value | TTL & Access Pattern |
| :--- | :--- | :--- | :--- |
| **Session Registry** | `session:{user_id}` | Hash: `device_id -> gateway_host` | `60s` (refreshed by 30s WebSocket heartbeats); `HGETALL` routes to all online devices |
| **Online Presence** | `presence:{user_id}` | String: `last_seen_epoch_ms` | `45s` TTL; `MGET` checks only contacts currently visible on screen |
| **Idempotency Guard** | `dedup:msg:{conv_id}:{client_msg_id}` | String: `{seq_id}` | `24h` TTL; `SET ... NX EX 86400` stops duplicate retries on flaky mobile networks |

**Sharding & query-access justification:** Partitioning `messages` by `(conversation_id, month_bucket)` guarantees that both loading the latest 50 messages and cursor catch-up (`seq_id > after_seq`) hit a **single contiguous SSTable range** on one shard. Keeping `last_delivered_seq` and `last_read_seq` on `conversation_members` means a single `UPDATE` replaces thousands of per-message status writes.

### High-Level Architecture

```mermaid
flowchart LR
    A["User A (Phone)"] <-->|WebSocket| GW1["Chat Gateway 1"]
    B["User B (Phone)"] <-->|WebSocket| GW2["Chat Gateway 2"]
    GW1 --> CS["Chat Service"]
    CS --> DB[("Message Store (Partitioned by conv_id)")]
    CS --> SR[("Session Registry (Redis)")]
    CS --> MQ["Message Bus / PubSub"]
    MQ --> GW2
    CS --> PN["Push Notification Service (Offline)"]
    GW1 --> PS["Presence Service"]
    GW2 --> PS
```

**1-on-1 message flow:** User A sends a message over their WebSocket to `Gateway 1`. `Chat Service` assigns the next `seq_id` for that conversation, writes the message durably to `Message Store`, and immediately sends a **Sent** ack back to User A. Next, `Chat Service` checks `Session Registry` to find which gateway holds User B. If User B is on `Gateway 2`, it routes the message via the internal `Message Bus` to `Gateway 2`, which pushes it down User B's WebSocket. If User B is offline, it hands the alert to `Push Notification Service`.

### UML Design: Core Classes & Delivery Lifecycle

The class diagram below captures the separation between stateful connection handling (`ChatGateway`), routing metadata (`SessionRegistry`), durable persistence (`MessageRepository`), and offline fallback (`PushNotifier`).

```mermaid
classDiagram
    class ChatGateway {
        +string gatewayId
        +Map~string,WebSocket~ activeSockets
        +onConnect(userId, deviceId, socket)
        +onDisconnect(userId, deviceId)
        +pushToDevice(deviceId, payload) bool
    }

    class SessionRegistry {
        +register(userId, deviceId, gatewayId, ttlSec)
        +unregister(userId, deviceId)
        +getActiveGateways(userId) List~DeviceSession~
    }

    class ChatService {
        +sendMessage(convId, senderId, clientMsgId, text) Message
        +syncMessages(convId, afterSeq, limit) List~Message~
        +recordReceipt(convId, userId, seqId, receiptType)
    }

    class MessageRepository {
        +nextSeqId(convId) bigint
        +saveIdempotent(msg) Message
        +fetchAfterSeq(convId, afterSeq, limit) List~Message~
        +advanceWatermark(convId, userId, seqId, receiptType)
    }

    class PresenceService {
        +heartbeat(userId, nowEpoch)
        +isOnline(userId) bool
        +batchStatus(userIds) Map~bigint,PresenceState~
    }

    class PushNotifier {
        +enqueueOfflineAlert(userId, convId, seqId, preview)
    }

    class Message {
        +bigint conversationId
        +bigint seqId
        +uuid clientMsgId
        +bigint senderId
        +string body
        +timestamp createdAt
    }

    ChatGateway --> ChatService : forwards frames
    ChatGateway --> SessionRegistry : registers socket
    ChatGateway --> PresenceService : sends heartbeats
    ChatService --> MessageRepository : persists & queries
    ChatService --> SessionRegistry : resolves recipients
    ChatService --> PushNotifier : offline fallback
    ChatService ..> Message : creates
```

The state machine below traces every transition a message takes from creation on the sender's device through idempotent persistence, live or offline delivery, and watermarked read receipts:

```mermaid
stateDiagram-v2
    [*] --> Sending : Client sends SEND_MSG with client_msg_id
    Sending --> Sending : Network timeout / retry same client_msg_id
    Sending --> Persisted_Sent : Assign seq_id & write to Message Store (ACK SENT)
    Persisted_Sent --> Routed_Online : Recipient has active gateway in Session Registry
    Persisted_Sent --> Offline_Push_Queued : Recipient offline triggers Push Notification
    Offline_Push_Queued --> Offline_Cursor_Sync : Recipient reconnects and calls GET after_seq
    Routed_Online --> Delivered : Recipient device sends ACK DELIVERED
    Offline_Cursor_Sync --> Delivered : Recipient device sends ACK DELIVERED
    Delivered --> Read : Recipient opens chat and advances last_read_seq
    Read --> [*]
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Stateful WebSocket Gateway + Session Registry

Why WebSockets instead of HTTP polling? Polling every second from 20 million phones creates 20 million wasted requests/sec. WebSockets open one full-duplex TCP connection so the server can push messages the instant they arrive.

Because each gateway holds live sockets in memory, it is **stateful**. When `Gateway 1` needs to reach User B, it asks `Session Registry` (Redis): "Where is User B?" Redis replies `gateway-2`. If a gateway crashes, all its sockets drop, clients reconnect through the Load Balancer to healthy gateways, and the Session Registry updates automatically.

### 2. 1-on-1 vs. Group Message Fan-Out

For a **1-on-1 chat**, there is only 1 recipient to look up. For a **group chat** (say 200 members), `Chat Service` writes the message **once** to `messages` under `conversation_id = group_id`, then reads the member list and fans out lightweight delivery jobs to each online member's gateway (and push notifications for offline members).

| Dimension | 1-on-1 Chat | Small Group (≤500) | Huge Channel (10K+ Slack/Telegram) |
| :--- | :--- | :--- | :--- |
| **Storage** | 1 row per message | 1 row per message | 1 row per message |
| **Delivery** | Direct gateway lookup | Fan-out to member gateways | Pub/Sub topic per channel |
| **Read Receipts** | Per-user checkmarks | Optional / capped list | Disabled (only unread count) |

### 3. Per-Conversation Ordering & Offline Cursor Sync

Wall-clock timestamps from phones cannot be trusted—one phone's clock might be 3 seconds fast! Instead, generate a **strictly increasing `seq_id` per conversation** on the server (using a single-leader shard or atomic counter per `conversation_id`).

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Chat Service + DB
    participant B as User B (Offline -> Online)
    A->>S: SEND_MSG (client_msg_id=u1)
    S-->>A: ACK: SENT (seq=11)
    A->>S: SEND_MSG (client_msg_id=u2)
    S-->>A: ACK: SENT (seq=12)
    Note over B: Reconnects with last_seen_seq=10
    B->>S: SYNC (conv_id, after_seq=10)
    S-->>B: Messages [seq=11, seq=12]
    B->>S: ACK: DELIVERED (up to seq=12)
    S-->>A: RECEIPT: DELIVERED (seq=12)
```

Every device remembers its own `last_synced_seq` per conversation. When a phone wakes up from airplane mode, it sends `GET /messages?after_seq=10` and catches up cleanly with zero gaps and zero duplicates. Also, storing `client_msg_id` makes retries **idempotent** if the sender's network drops before receiving the `SENT` ack.

### 4. Delivery Receipts (Sent / Delivered / Read)

Receipts are simply watermarks! Rather than updating a status column on 10,000 old message rows, track two numbers per member: `last_delivered_seq` and `last_read_seq`. When User B opens the chat at `seq=12`, one tiny `READ` event updates `last_read_seq = 12`, marking messages 1 through 12 as read in a single write.

### 5. Presence Heartbeats Without Flooding the Server

If 20 million users send a heartbeat every 5 seconds and broadcast "I'm online!" to 200 friends each, that's **800 million fan-out events/sec**. Never broadcast presence blindly!

Instead, use three tricks:
1. **Relaxed heartbeats:** Clients ping every 30 seconds; `Presence Service` sets a Redis key `online:{user_id}` with a 45-second TTL.
2. **Pull/Subscribe on demand:** Only fetch or subscribe to presence for contacts **currently visible on the user's screen** (the active chat list).
3. **Debounce disconnects:** Wait 10–15 seconds after a socket drops before flipping a user to "offline" so brief Wi-Fi hiccups don't cause flickering.

---

## Easy way to remember this

Think of a **hotel switchboard and numbered mailboxes**. Each WebSocket gateway is a front desk holding live phone lines to guests. The Session Registry is the room directory showing which desk connects to whom. Every chat has a numbered mail slot (`seq 1, 2, 3...`) so even if you step out for an hour, you pick up every letter in exact order when you return.

---

## Hands-On Labs

Both labs run with zero external libraries using Python 3.

### Lab A: Stateful Gateway Router, Group Fan-Out & Offline Queue

```python
from collections import defaultdict


class ChatSystem:
    def __init__(self):
        self.sessions = {}                       # user -> gateway_id
        self.gateways = defaultdict(list)        # gateway_id -> delivered events
        self.groups = defaultdict(set)           # conv_id -> set of users
        self.messages = defaultdict(list)        # conv_id -> [msg dict]
        self.seen_client_ids = set()             # idempotency guard
        self.push_notifications = []             # offline alerts

    def connect(self, user, gateway_id):
        self.sessions[user] = gateway_id

    def disconnect(self, user):
        self.sessions.pop(user, None)

    def create_chat(self, conv_id, members):
        self.groups[conv_id] = set(members)

    def send_message(self, conv_id, sender, text, client_msg_id):
        # Idempotency check so retries never duplicate messages
        if client_msg_id in self.seen_client_ids:
            return next(m for m in self.messages[conv_id] if m["client_msg_id"] == client_msg_id)

        seq = len(self.messages[conv_id]) + 1
        msg = {"conv_id": conv_id, "seq": seq, "sender": sender, "text": text, "client_msg_id": client_msg_id}
        self.messages[conv_id].append(msg)
        self.seen_client_ids.add(client_msg_id)

        # Route to every other member via their active gateway or offline push
        for member in self.groups[conv_id]:
            if member == sender:
                continue
            gw = self.sessions.get(member)
            if gw:
                self.gateways[gw].append((member, msg))
            else:
                self.push_notifications.append((member, conv_id, seq))
        return msg

    def sync_offline(self, conv_id, after_seq):
        return [m for m in self.messages[conv_id] if m["seq"] > after_seq]


chat = ChatSystem()
chat.create_chat("grp-1", ["alice", "bob", "charlie"])
chat.connect("alice", "gw-1")
chat.connect("bob", "gw-2")
# charlie is offline!

m1 = chat.send_message("grp-1", "alice", "Lunch at 1?", "cid-100")
m1_dup = chat.send_message("grp-1", "alice", "Lunch at 1?", "cid-100")  # retry
assert m1["seq"] == 1 and m1_dup["seq"] == 1
assert len(chat.messages["grp-1"]) == 1  # deduplicated
assert chat.gateways["gw-2"][0][0] == "bob"  # delivered live to Bob
assert chat.push_notifications == [("charlie", "grp-1", 1)]  # pushed to offline Charlie

# Charlie reconnects and syncs from seq 0
missed = chat.sync_offline("grp-1", after_seq=0)
assert [m["text"] for m in missed] == ["Lunch at 1?"]
print("Lab A PASS: Routed live to Bob, queued offline push + cursor sync for Charlie")
```

### Lab B: Watermark Receipts & TTL-Based Presence Tracker

```python
class PresenceAndReceipts:
    def __init__(self, ttl_sec=45):
        self.ttl = ttl_sec
        self.last_heartbeat = {}   # user -> timestamp
        self.delivered_seq = {}    # (conv, user) -> seq
        self.read_seq = {}         # (conv, user) -> seq

    def heartbeat(self, user, now):
        self.last_heartbeat[user] = now

    def is_online(self, user, now):
        ts = self.last_heartbeat.get(user)
        return ts is not None and (now - ts) <= self.ttl

    def ack(self, conv, user, seq, kind):
        store = self.delivered_seq if kind == "DELIVERED" else self.read_seq
        # Watermark only moves forward
        store[(conv, user)] = max(store.get((conv, user), 0), seq)

    def message_status(self, conv, recipient, msg_seq):
        if self.read_seq.get((conv, recipient), 0) >= msg_seq:
            return "READ"
        if self.delivered_seq.get((conv, recipient), 0) >= msg_seq:
            return "DELIVERED"
        return "SENT"


tracker = PresenceAndReceipts(ttl_sec=45)
tracker.heartbeat("bob", now=100)
assert tracker.is_online("bob", now=130) is True
assert tracker.is_online("bob", now=150) is False  # expired TTL

tracker.ack("c1", "bob", seq=5, kind="DELIVERED")
tracker.ack("c1", "bob", seq=3, kind="READ")
assert tracker.message_status("c1", "bob", 2) == "READ"
assert tracker.message_status("c1", "bob", 5) == "DELIVERED"
assert tracker.message_status("c1", "bob", 6) == "SENT"
print("Lab B PASS: Presence TTL & watermark receipts verified")
```

### 3 quick variations to try

1. **Multi-device fan-out:** Change `sessions` to map `user -> set of (device_id, gateway_id)` so a user's laptop and phone both receive every message.
2. **Typing indicators:** Add an ephemeral `TYPING` event forwarded over gateways without saving anything to the database.
3. **Grace period debounce:** Keep a user marked "online" for 10 extra seconds after an explicit disconnect in case they immediately reconnect.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do you store chat history so loading the last 50 messages is always fast?**  
   Partition the `messages` table by `conversation_id` and cluster/sort by `seq_id DESC`. Fetching the newest 50 messages becomes a single contiguous disk/index read on one shard.

2. **What happens if a Chat Gateway crashes with 100,000 open sockets?**  
   Clients detect the broken TCP connection and reconnect using **exponential backoff with jitter** (so 100,000 phones don't hammer the servers at the exact same millisecond). Once reconnected, each phone runs cursor sync (`after_seq`) to recover any missed messages.

3. **How do you support the same user logged in on both a phone and a laptop?**  
   Store a list of `(device_id, gateway_id)` entries per `user_id` in the Session Registry. When Alice sends a message from her phone, fan it out to Alice's laptop too so both devices stay in sync.

4. **How do you prevent duplicate messages when a mobile client retries on a flaky 4G network?**  
   The client generates a unique `client_msg_id` (UUID) for each message before sending. The server checks a short-lived deduplication cache (or unique index on `(conversation_id, client_msg_id)`) and returns the already-saved `seq_id` on retries.

5. **How do you handle huge media attachments like a 50 MB video in chat?**  
   Never send large binary files over the text WebSocket channel. Upload the file over HTTP to Object Storage via a pre-signed URL, then send a tiny JSON chat message containing the CDN URL and thumbnail.

---

## 30-second chapter cheat sheet

- **Connections:** Stateful **WebSocket Gateways** (~100K sockets/server) backed by a Redis **Session Registry** (`user -> gateway`).
- **Ordering & Sync:** Server-assigned **per-conversation `seq_id`** + client `after_seq` cursor sync handle offline phones and bad device clocks.
- **Idempotency:** Always include `client_msg_id` so network retries never create duplicate bubbles.
- **Receipts:** Track `last_delivered_seq` and `last_read_seq` watermarks instead of updating old rows.
- **Presence:** Use 30s heartbeats with Redis TTLs and only subscribe to contacts visible on screen.

**Next chapter — Practice 7 — Design a Notification System (Push / SMS / Email).**

---

## Technical References

- [Discord Engineering: How Discord Stores Trillions of Messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)
- [Slack Engineering: Flannel — An Application-Level Edge Cache to Make Slack Scale](https://slack.engineering/flannel-an-application-level-edge-cache-to-make-slack-scale/)
- [RFC 6455: The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [Meta Engineering: Building Mobile-First Infrastructure for Messenger](https://engineering.fb.com/2014/10/09/production-engineering/building-mobile-first-infrastructure-for-messenger/)
- [ScyllaDB Architecture: Wide-Column Partitioning & Clustering Keys](https://docs.scylladb.com/stable/getting-started/data-modeling/overview.html)
