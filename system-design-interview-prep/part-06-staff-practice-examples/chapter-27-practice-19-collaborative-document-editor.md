# Chapter 27 — Practice 19 — Design a Collaborative Document Editor (Google Docs)

*System Design Interview Preparation: From Zero to Offer · Part 6 — Staff-Level Practice Examples (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 27 of 60 · Practice 19 of 50 (Level 4 — Staff) · Previously: Real-Time Metrics & Monitoring System · Now: Collaborative Document Editor · Next: AI / RAG Chat & Search Platform at Scale  
> **One-sentence big idea:** Let 100 people edit the same paragraph simultaneously without clobbering each other's text by routing each document to a WebSocket room, reconciling concurrent keystrokes with Operational Transformation (OT) or CRDTs, and persisting an append-only Operation Log plus periodic Snapshots.

---

## Step 1 (R): Clarifying Requirements

Real-time collaborative editing is one of the most respected Staff-level prompts because it tests **state convergence**. Unlike simple chat (where messages just append to the bottom), two users typing in the *middle* of the same sentence simultaneously shift every character index after them!

**Functional requirements:**
- **Simultaneous real-time editing:** Multiple users (up to ~100 concurrent editors per doc) edit the same document and see each other's keystrokes in < 200 ms.
- **Live presence & cursors:** Show colored cursors and selections for active collaborators.
- **Offline edits & seamless reconnect:** A user typing on a flight merges their changes cleanly when Wi-Fi returns without wiping teammates' work.
- **Version history & undo:** View past revisions, restore earlier snapshots, and undo *your own* edits without undoing a teammate's typing.

**Non-functional requirements:**
- **Strong Eventual Consistency (Convergence):** Even if edits arrive over the network in different orders, every user MUST end up with the **exact same text**.
- **Zero-lag local typing:** Your own keystrokes appear instantly (< 16 ms) via optimistic local application—never wait for a server round-trip to show a typed letter.
- **Low broadcast latency:** Remote keystrokes propagate to peers in **< 200 ms**.
- **High durability:** Never lose typed work even if a collaboration server crashes mid-sentence.

**Out of scope:** Spreadsheet formula graphs, complex image/video embedding, comments/suggestions UI, and rich enterprise folder permissions (assume standard ACL checks).

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a global collaborative editor with **50 million daily active users (DAU)** and **10 million concurrently open documents** at peak.

- **Keystroke / edit throughput:** Suppose 5 million users are actively typing at peak at ~2 operations/sec (batched every ~150 ms) ≈ **10 million edit ops/sec** globally!
- **Per-document load:** Even a busy doc with 50 simultaneous editors generates ~100 ops/sec. Broadcasting 100 tiny JSON/protobuf ops (~100 bytes each) to 50 WebSocket sockets is only **500 KB/sec**—trivial for one server!
- **WebSocket connections:** 10M open connections. If one Collaboration Server holds **50,000 WebSockets** (~1–2 GB RAM for socket buffers + active doc states), we need only **~200–300 stateful WebSocket servers** globally!
- **Storage growth:** 50M users × 2,000 edits/day = **100 billion ops/day**. Storing raw 50-byte ops = **5 TB/day** (~1.8 PB/year raw, or ~300 TB/year after batching keystrokes and compacting old ops into periodic gzipped snapshots).

The math shows why architecture matters: **individual documents are small, so pinning all editors of `doc_123` to the same stateful room server keeps conflict resolution super fast in RAM!**

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs & Real-Time Protocol

- `GET /v1/docs/{doc_id}` — Returns the latest **Document Snapshot** (`rev = 1400`) + any tail operations (`rev 1401..1412`) + a WebSocket endpoint URL for this document's assigned server.
- **WebSocket (`wss://collab.docs.io/ws/{doc_id}`):**
  - Client → Server: `{ "type": "op", "base_rev": 1412, "client_op_id": "u1_88", "op": { "kind": "insert", "pos": 4, "char": "X" } }`
  - Server → Clients: `{ "type": "ack_broadcast", "rev": 1413, "op": ... }`
  - Ephemeral Presence: `{ "type": "cursor", "user_id": "u1", "pos": 5 }` *(never saved to disk!)*

### Detailed Database & Storage Schema Design

Collaborative editing separates **strongly consistent document metadata** (PostgreSQL), **high-throughput append-only edit history** (Cassandra / ScyllaDB / Spanner), **compressed point-in-time snapshots** (S3), and **ephemeral room/cursor state** (Redis):

- **Operation Log (Append-only — Cassandra / DynamoDB / Spanner):** `(doc_id, rev)` PK, `user_id`, `client_op_id` (for idempotency), `op_payload`, `timestamp`.
- **Document Snapshots (Object Storage S3 + Metadata DB):** `(doc_id, snapshot_rev)` PK, compressed full document blob (saved every e.g. 200 ops or 5 minutes).
- **Room Registry (ZooKeeper / etcd / Redis):** Maps active `doc_id` → assigned `collab_server_id` (consistent hashing with failover).

#### Entity-Relationship Diagram

```mermaid
erDiagram
    DOCUMENTS {
        uuid doc_id PK
        varchar owner_id
        varchar title
        varchar sync_engine
        bigint head_rev
        bigint latest_snapshot_rev
        timestamptz created_at
        timestamptz updated_at
    }
    DOC_PERMISSIONS {
        uuid doc_id PK
        varchar principal_id PK
        varchar role
        timestamptz granted_at
    }
    OPERATION_LOG {
        uuid doc_id PK
        int rev_bucket PK
        bigint rev PK
        varchar client_op_id UK
        varchar user_id
        varchar op_type
        blob op_payload
        timestamptz committed_at
    }
    DOC_SNAPSHOTS {
        uuid doc_id PK
        bigint snapshot_rev PK
        varchar s3_uri
        int byte_size
        char content_sha256
        timestamptz created_at
    }
    COLLAB_ROOMS {
        uuid doc_id PK
        varchar assigned_server_id
        int active_editor_count
        bigint lease_expires_at
    }

    DOCUMENTS ||--|{ DOC_PERMISSIONS : "controls ACL"
    DOCUMENTS ||--o{ OPERATION_LOG : "appends sequential ops"
    DOCUMENTS ||--o{ DOC_SNAPSHOTS : "checkpoints every 200 ops"
    DOCUMENTS ||--o| COLLAB_ROOMS : "pinned to sticky room"
```

#### Concrete SQL DDL (PostgreSQL — Documents, ACLs & Snapshot Index)

```sql
-- 1. Document Metadata & Revision Pointers
CREATE TABLE documents (
    doc_id              UUID PRIMARY KEY,
    owner_id            VARCHAR(64) NOT NULL,
    title               VARCHAR(255) NOT NULL,
    sync_engine         VARCHAR(8) NOT NULL DEFAULT 'OT' CHECK (sync_engine IN ('OT', 'CRDT')),
    head_rev            BIGINT NOT NULL DEFAULT 0 CHECK (head_rev >= 0),
    latest_snapshot_rev BIGINT NOT NULL DEFAULT 0,
    is_deleted          BOOLEAN NOT NULL DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Fine-Grained Collaborator ACLs (Checked on WebSocket Upgrade)
CREATE TABLE doc_permissions (
    doc_id       UUID NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    principal_id VARCHAR(64) NOT NULL,     -- user_id or group_id
    role         VARCHAR(16) NOT NULL CHECK (role IN ('OWNER','EDITOR','COMMENTER','VIEWER')),
    granted_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (doc_id, principal_id)
);

CREATE INDEX idx_doc_permissions_principal ON doc_permissions (principal_id, role);

-- 3. Point-in-Time Snapshot Catalog (Actual compressed text/CRDT blobs live in S3)
CREATE TABLE doc_snapshots (
    doc_id         UUID NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    snapshot_rev   BIGINT NOT NULL CHECK (snapshot_rev >= 0),
    s3_uri         TEXT NOT NULL,          -- s3://docs-snaps/{doc_id}/rev_{snapshot_rev}.zst
    byte_size      INT NOT NULL,
    content_sha256 CHAR(64) NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (doc_id, snapshot_rev)
);

CREATE INDEX idx_doc_snapshots_latest ON doc_snapshots (doc_id, snapshot_rev DESC);
```

#### Wide-Column Operation Log (Cassandra / ScyllaDB CQL) & Redis Ephemeral Schemas

```sql
-- Append-Only Operation Log: bucketed every 10,000 revisions to prevent giant partitions
CREATE TABLE operation_log (
    doc_id        UUID,
    rev_bucket    INT,          -- rev / 10000 (keeps each partition < 10 MB)
    rev           BIGINT,       -- monotonically assigned by Room Server (or CRDT Lamport seq)
    client_op_id  TEXT,         -- deduplicates retried ops over flaky WebSockets
    user_id       TEXT,
    op_type       TEXT,         -- INSERT, DELETE, FORMAT, CRDT_UPDATE
    op_payload    BLOB,         -- compact protobuf / Yjs binary update
    committed_at  TIMESTAMP,
    PRIMARY KEY ((doc_id, rev_bucket), rev)
) WITH CLUSTERING ORDER BY (rev ASC);
```

- **Redis Ephemeral Presence & Room Affinity (Never persisted to Operation Log):**
  - `room:owner:{doc_id}` → `collab-srv-07` (with 15s heartbeat lease TTL, renewed by owner server).
  - `room:presence:{doc_id}` → Hash `{ user_id -> { cursor_pos, selection_end, color, ts } }` (30s idle expiry).
  - `pubsub:doc:{doc_id}` → Redis Pub/Sub channel fanning out committed ops to Read-Only Viewer servers for 10,000+ viewer company memos.
- **Sharding & Retention:** Shard `documents` and `operation_log` by `doc_id`. Retain full `doc_snapshots` indefinitely for Version History, while compacting raw `operation_log` entries older than 90 days into coarser hourly revision deltas (retaining S3 archive for enterprise compliance).

### High-Level Architecture

```mermaid
flowchart LR
    A["Alice (Browser + Local State)"] <-->|WebSocket| GW["API Gateway / Sticky Router"]
    B["Bob (Browser + Local State)"] <-->|WebSocket| GW
    GW -->|Consistent Hash on doc_id| Room["Collab Server (Doc Room + OT/CRDT Engine)"]
    Room <--> Reg["Room Registry (etcd / Redis)"]
    Room -->|Append Ops| OpLog[("Operation Log Store")]
    Room -->|Async Every N Ops| Snap["Snapshot Worker"]
    Snap --> S3[("Snapshot Store (S3)")]
```

**End-to-end flow:** Alice and Bob both open `doc_42`. The `Sticky Router` hashes `doc_42` so both WebSockets land on the **same Collaboration Server** (avoiding cross-server hops for every keystroke). When Alice types, her browser renders the letter immediately and sends the op over WebSocket. The `Collab Server` sequences and reconciles the op, appends it durably to the `Operation Log`, and broadcasts it to Bob in < 100 ms. A background `Snapshot Worker` compacts every 200 ops into `S3` so future readers load fast.

### UML Design (Domain Model & Real-Time Edit Sync Flow)

#### Domain & Service Class Diagram

```mermaid
classDiagram
    class StickyRouter {
        +resolveRoomServer(docId) ServerEndpoint
        +upgradeWebSocket(docId, userToken) WSConnection
    }
    class DocumentRoomServer {
        +UUID docId
        +long headRev
        +Set activeConnections
        +loadFromSnapshotAndTail(docId) void
        +handleClientOp(conn, op) AckBroadcast
        +broadcastPresence(conn, cursor) void
    }
    class OTEngine {
        +transform(incomingOp, committedOp) EditOperation
        +apply(docText, op) String
    }
    class SequenceCRDTEngine {
        +localInsertAfter(afterId, char) CRDTNode
        +mergeRemoteOp(node) void
        +garbageCollectTombstones(frontier) int
    }
    class EditOperation {
        +String clientOpId
        +long baseRev
        +String userId
        +String kind
        +int position
        +String payload
    }
    class OperationLogStore {
        +append(docId, rev, op) void
        +readTail(docId, fromRev) EditOperation[]
    }
    class SnapshotWorker {
        +checkpointIfDue(docId, headRev) DocumentSnapshot
        +restoreRevision(docId, targetRev) String
    }
    class PresenceManager {
        +updateCursor(docId, userId, pos) void
        +evictStaleCursors(ttlSec) void
    }

    StickyRouter --> DocumentRoomServer : hashes doc_id
    DocumentRoomServer --> OTEngine : transforms stale ops
    DocumentRoomServer --> SequenceCRDTEngine : merges CRDT updates
    DocumentRoomServer --> EditOperation : sequences
    DocumentRoomServer --> OperationLogStore : appends durably
    DocumentRoomServer --> PresenceManager : ephemeral RAM cursors
    SnapshotWorker ..> OperationLogStore : compacts every 200 ops
```

#### Critical Sequence: Concurrent OT Edit Reconciliation, Durable OpLog & Snapshot Checkpointing

```mermaid
sequenceDiagram
    participant A as Alice (Browser)
    participant B as Bob (Browser)
    participant Room as CollabRoomServer (doc_42)
    participant OT as OTEngine
    participant Log as OperationLogStore
    participant Snap as SnapshotWorker / S3

    Note over A,B: Both clients start at rev=10 ("CAT") and type concurrently
    B->>B: Optimistic render "A CAT" (< 16 ms)
    A->>A: Optimistic render "CATS" (< 16 ms)

    B->>Room: WS op {client_op_id: b1, base_rev: 10, insert("A ", pos=0)}
    A->>Room: WS op {client_op_id: a1, base_rev: 10, insert("S", pos=3)}

    Room->>OT: Apply Bob's op at base_rev=10 (no intervening ops)
    Room->>Log: Append (doc_42, rev=11, b1: insert "A " @ 0)
    Room-->>B: ACK rev=11 (b1)
    Room-->>A: Broadcast rev=11 (insert "A " @ 0)

    Room->>OT: Transform Alice's stale op (base_rev=10, pos=3) against rev=11
    OT-->>Room: Transformed op -> insert("S", pos=5)
    Room->>Log: Append (doc_42, rev=12, a1: insert "S" @ 5)
    Room-->>A: ACK rev=12 (a1, transformed pos=5)
    Room-->>B: Broadcast rev=12 (insert "S" @ 5)

    Note over A,B: Both Alice and Bob deterministically converge to "A CATS"

    opt Every 200 ops or 5 min idle
        Room--)Snap: Async checkpoint trigger (doc_42, rev=200)
        Snap->>Snap: Compress doc state (zstd) -> PUT S3 + record doc_snapshots
    end
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Why Naive Last-Write-Wins (LWW) Destroys Edits

Suppose a document holds `"CAT"`. At the exact same moment:
- Alice inserts `"S"` at the end → `"CATS"`.
- Bob inserts `"A "` at the start → `"A CAT"`.

If both send the full document string and the server uses **Last-Write-Wins**, whichever request arrives 5 milliseconds later **silently deletes the other person's entire edit!** Even sending character positions (`insert("S", pos=3)`) breaks without conflict resolution: once Bob inserts `"A "` (2 chars) at index 0, Alice's index `3` lands in the middle of the word (`"A CSAT"`) instead of `"A CATS"`!

### 2. Operational Transformation (OT) vs. CRDTs Explained Simply

There are two proven ways to guarantee **Strong Eventual Consistency** without losing a single keystroke:

```mermaid
flowchart LR
    subgraph OT["Operational Transformation (Google Docs)"]
        A1["Alice: ins('S', pos=3) @ rev 1"] --> Srv["Central Server (Transforms Index!)"]
        B1["Bob: ins('A ', pos=0) @ rev 1"] --> Srv
        Srv --> Res1["Apply Bob -> Shift Alice pos 3+2=5 -> 'A CATS'"]
    end
    subgraph CRDT["CRDT (Yjs / Automerge / Figma)"]
        A2["Alice: ins('S', after ID 'T')"] --> Peer["Commutative Merge (Order Doesn't Matter!)"]
        B2["Bob: ins('A ', after ID 'START')"] --> Peer
        Peer --> Res2["Every Peer Independently Converges -> 'A CATS'"]
    end
```

- **How OT works (Google Docs):** Operations use integer positions (`pos=3`). A **central server** picks a single global order (`rev 2 = Bob`, `rev 3 = Alice`). Because Alice's edit was based on `rev 1` (stale!), the server **transforms** Alice's position against Bob's edit (`pos = 3 + len("A ") = 5`) before applying and broadcasting!
- **How CRDTs work (Yjs / Automerge / Figma):** Abandon fragile integer array indexes! Give every character a **globally unique, immutable ID** (e.g., `(logical_clock, client_id)`) or fractional position between neighbors. Alice says *"insert `'S'` right after character `'T'`"*. Even if Bob inserts 100 characters at the start while Alice is offline on an airplane, `'S'` still knows it belongs right after `'T'`! Merging operations in *any* order mathematically produces the exact same string.

| Dimension | Operational Transformation (OT) | CRDT (RGA / Yjs / Fractional Index) |
| :--- | :--- | :--- |
| **Needs central server?** | **Yes** (single authority orders and transforms ops). | **No** (works peer-to-peer, multi-region, and offline-first!). |
| **Memory & metadata overhead** | **Very low** (plain text + tiny `(pos, char)` ops). | **Higher** (stores unique IDs + tombstones for deleted chars, though modern Yjs compresses runs heavily). |
| **Implementation complexity** | Easy with 1 central server (Google Docs Jupiter model); notoriously hard peer-to-peer. | Clean mathematical proofs (`commutativity + idempotency`), easier offline merge. |
| **Best fit** | Cloud-first central docs (Google Docs, Etherpad). | Local-first / long offline editing / multi-region / whiteboards (Figma, Notion, Linear, Yjs). |

### 3. WebSocket Rooms, Sticky Routing & Failover

- **Active room affinity:** Consistent hashing routes every collaborator of `doc_42` to `Collab-Server-7`, which holds `doc_42`'s active revision state in RAM for sub-millisecond OT/CRDT processing.
- **Hot read-only docs (10,000 viewers on a company memo):** Don't cram 10,000 WebSockets onto one server! Keep editors (≤ 100) on the primary room server, and fan out read-only updates via **Redis Pub/Sub** to a fleet of Read-Only Fanout WebSocket servers.
- **Server crash failover:** If `Collab-Server-7` dies, clients reconnect with exponential backoff; the router hashes `doc_42` to `Collab-Server-8`, which loads the latest S3 Snapshot + replays tail ops from the `Operation Log` in < 100 ms and resumes!

### 4. Periodic Snapshots + Operation Log (Fast Loads & Version History)

Replaying 500,000 keystrokes from day one every time someone opens a 50-page design doc would take 30 seconds. Instead:
- Save a full compressed **Snapshot** every `N` ops (e.g., 200 ops) or every 5 minutes of idle time.
- Opening a doc downloads **1 Snapshot + at most 199 tiny tail ops** (< 50 ms!).
- **Version History ("Time Travel")** simply loads the nearest earlier snapshot and replays the immutable Operation Log up to the chosen timestamp.

---

## Easy way to remember this

Think of **two chefs editing a recipe on a whiteboard at the same time**. **Last-Write-Wins** is each chef erasing the whole board and rewriting their own version—disaster! **OT (Google Docs)** is having a **head chef standing at the board** who hears both shouts and adjusts line numbers (*"Bob added two ingredients at the top, so Alice's step moves from line 3 to line 5"*). **CRDT (Yjs/Figma)** is writing every word on a **numbered magnet clipped to the magnet before it**—even if Alice works offline in another kitchen, her magnets snap into the exact right spot when she walks back in.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Operational Transformation (OT) Server — Concurrent Insert Convergence

```python
def transform_insert(op_a, op_b):
    """Transform insert op_a (pos, text, client) against already-applied insert op_b."""
    pos_a, txt_a, cid_a = op_a
    pos_b, txt_b, cid_b = op_b
    # If op_b inserted before op_a (or at same pos with smaller client_id tie-breaker), shift op_a right!
    if pos_b < pos_a or (pos_b == pos_a and cid_b < cid_a):
        pos_a += len(txt_b)
    return (pos_a, txt_a, cid_a)


class OTDocServer:
    def __init__(self, initial_text):
        self.text = initial_text
        self.history = []  # list of committed ops at rev 1, 2, ...

    @property
    def rev(self):
        return len(self.history)

    def apply_client_op(self, base_rev, pos, text, client_id):
        op = (pos, text, client_id)
        # Transform incoming op against every op committed since base_rev!
        for committed_op in self.history[base_rev:]:
            op = transform_insert(op, committed_op)
        final_pos, final_text, _ = op
        self.text = self.text[:final_pos] + final_text + self.text[final_pos:]
        self.history.append(op)
        return self.rev, op


srv = OTDocServer("CAT")
assert srv.rev == 0

# Both Alice and Bob type concurrently against rev 0 ("CAT"):
# Bob inserts "A " at pos=0; Alice inserts "S" at pos=3 (end of "CAT")
rev1, op1 = srv.apply_client_op(base_rev=0, pos=0, text="A ", client_id="bob")
rev2, op2 = srv.apply_client_op(base_rev=0, pos=3, text="S", client_id="alice")

assert rev1 == 1 and rev2 == 2
assert op2[0] == 5            # Alice's stale pos=3 was cleanly transformed to pos=5!
assert srv.text == "A CATS"   # Zero lost edits!

# Concurrent same-index tie-break at pos=0 on rev 2:
srv.apply_client_op(base_rev=2, pos=0, text="[B]", client_id="bob")
srv.apply_client_op(base_rev=2, pos=0, text="[A]", client_id="alice")
assert srv.text == "[A][B]A CATS"
print(f"Lab A PASS: OT transformed stale concurrent edits cleanly -> '{srv.text}'")
```

### Lab B: Minimal RGA-Style Sequence CRDT (Offline Commutative Merge — No Central Server!)

```python
class SequenceCRDT:
    """Simplified RGA (Replicated Growable Array) CRDT using unique (clock, site_id) IDs."""

    def __init__(self, site_id):
        self.site_id = site_id
        self.clock = 0
        # Each node: {"id": (clk, site), "char": c, "after": parent_id, "deleted": False}
        self.nodes = [{"id": (0, ""), "char": "", "after": None, "deleted": False}]
        self.seen_ids = {(0, "")}

    def local_insert_after(self, after_id, char):
        self.clock += 1
        op = {"id": (self.clock, self.site_id), "char": char, "after": after_id, "deleted": False}
        self.apply_remote(op)
        return op

    def apply_remote(self, op):
        if op["id"] in self.seen_ids:
            return  # idempotent!
        self.seen_ids.add(op["id"])
        self.clock = max(self.clock, op["id"][0])

        # Find parent index, then skip any concurrent siblings with a LARGER id (deterministic order!)
        idx = next(i for i, n in enumerate(self.nodes) if n["id"] == op["after"]) + 1
        while idx < len(self.nodes) and self.nodes[idx]["id"] > op["id"]:
            idx += 1
        self.nodes.insert(idx, dict(op))

    def text(self):
        return "".join(n["char"] for n in self.nodes if not n["deleted"])


# Start two replicas synced with "HI"
alice = SequenceCRDT("alice")
bob = SequenceCRDT("bob")
op_h = alice.local_insert_after((0, ""), "H")
op_i = alice.local_insert_after(op_h["id"], "I")
bob.apply_remote(op_h)
bob.apply_remote(op_i)
assert alice.text() == bob.text() == "HI"

# Network partitions! Both type concurrently offline right after "H" and at the end:
a_op1 = alice.local_insert_after(op_i["id"], "!")   # Alice makes "HI!"
b_op1 = bob.local_insert_after(op_h["id"], "E")     # Bob makes "HEI"
b_op2 = bob.local_insert_after(op_i["id"], "?")     # Bob makes "HEI?"

# Reconnect & deliver ops in COMPLETELY OPPOSITE orders (plus a duplicate!):
alice.apply_remote(b_op2)
alice.apply_remote(b_op1)
alice.apply_remote(b_op1)  # duplicate op ignored!
bob.apply_remote(a_op1)

assert alice.text() == bob.text()
assert len(alice.text()) == 5 and alice.text().startswith("HEI")
print(f"Lab B PASS: CRDT replicas converged independently after offline partition -> '{alice.text()}'")
```

### 3 quick variations to try

1. **Delete operations in OT:** Add `delete(pos, length)` to Lab A's `transform()` function—notice what happens when two users delete overlapping ranges at the same time!
2. **Tombstones & garbage collection in CRDT:** Add `local_delete(node_id)` in Lab B (setting `deleted = True` instead of popping the node so late-arriving inserts referencing that parent still work).
3. **Snapshot + tail replay:** Add a `save_snapshot()` and `load_from_snapshot(snap, tail_ops)` pair to `OTDocServer` and verify fast recovery after a simulated server crash.

---

## 5 Tough Staff-Level Interviewer Follow-Up Q&As

1. **In a collaborative doc, how does `Ctrl+Z` (Undo) work when Alice types `"hello"`, Bob types `"world"`, and Alice hits Undo?**  
   Never pop the global `history[-1]`! That would undo *Bob's* typing. Maintain a **per-user local Undo stack** storing Alice's own inverse operations (`delete("hello")`). When Alice hits Undo, transform her inverse operation forward against all intervening operations (Bob's `"world"`) using OT (or tombstone her character IDs in a CRDT) so *only* Alice's text disappears!

2. **How do you handle rich text formatting (Bold, Italic, Headings) when Alice bolds characters 0–10 while Bob inserts 5 characters at position 4?**  
   In OT (like Quill Delta / Google Docs), represent formatting as attributes attached to character ranges and transform range boundaries just like positions (so Bob's inserted text inside 0–10 automatically inherits Bold!). In CRDTs (like Peritext / Yjs), attach formatting start/end marks to the unique **character IDs** rather than numeric indexes, so concurrent insertions expand the bold span naturally.

3. **CRDT tombstones keep deleted characters around forever—what if someone pastes and deletes a 10 MB chapter 50 times?**  
   Two techniques keep CRDTs tiny in production: (a) **Run-length encoding (Yjs `Item` blocks)** merges contiguous typed characters into a single metadata struct instead of 1 struct per keystroke, shrinking overhead by 20×; and (b) **Tombstone garbage collection** periodically checkpoints a clean snapshot once all connected clients have acknowledged past a causal frontier (or falls back to full resync for ancient offline clients).

4. **What happens if a client is offline for 2 hours, edits 500 lines, and reconnects?**  
   In OT, transforming 500 local ops against 2,000 server ops (`O(N × M)`) can briefly freeze the browser tab unless ops are composed/squashed first—and if the document diverged too far, Google Docs prompts a conflict merge or saves a copy. In CRDTs, merging 500 offline ops is fast and linear (`O(N + M)`), making CRDTs the clear winner for local-first and offline-heavy apps.

5. **How do you keep WebSocket cursor/presence updates from overwhelming the Operation Log database?**  
   Treat **presence** (cursor position, text selection, "Alice is typing") as **strictly ephemeral**! Never write cursor moves to the Operation Log or S3 Snapshots. Throttle cursor updates to ~100 ms on the client, keep them purely in RAM inside the active Room Server (or Redis Pub/Sub with a 30-second TTL), and transform cursor positions locally as text shifts.

---

## 30-second chapter cheat sheet

- **Why LWW fails:** Overwriting full documents or raw string positions silently destroys concurrent edits.
- **Two convergence engines:** **OT (Google Docs)** uses a central server to transform stale integer positions; **CRDTs (Yjs/Figma)** assign every character a unique ID so out-of-order and offline merges converge automatically.
- **Real-time architecture:** Pin all editors of `doc_id` to the same stateful **WebSocket Room Server** via consistent hashing; fan out 10,000+ read-only viewers via Redis Pub/Sub.
- **Storage & fast load:** Persist an append-only **Operation Log** + periodic **Snapshots** (every ~200 ops) in S3 for < 50 ms load times and full Version History.
- **Staff polish:** Keep cursors **ephemeral** (never on disk), make **Undo per-user** (transformed forward), and use **run-length encoding + tombstone GC** for CRDTs.

**Next chapter — Practice 20 — Design an AI / RAG Chat & Search Platform at Scale.**

---

## Technical References

- [Nichols et al. (Xerox PARC): High-Latency, Low-Bandwidth Windowing in the Jupiter Collaboration System (OT Foundation)](https://dl.acm.org/doi/10.1145/215585.215706)
- [Google Workspace Engineering: How Google Docs Uses Operational Transformation](https://drive.googleblog.com/2010/09/whats-different-about-new-google-docs.html)
- [Martin Kleppmann et al.: Local-First Software & CRDTs (Ink & Switch)](https://www.inkandswitch.com/local-first/)
- [Figma Engineering: How Figma's Multiplayer Technology Works](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)
- [Yjs Documentation: High-Performance CRDT Internals (YATA Algorithm)](https://docs.yjs.dev/)
