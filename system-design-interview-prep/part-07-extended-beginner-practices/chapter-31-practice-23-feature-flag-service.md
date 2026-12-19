# Chapter 31 — Practice 23 — Design a Feature Flag & Dynamic Config Service (LaunchDarkly)

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 31 of 60 · Practice 23 of 50 (Level 1 — Beginner) · Previously: Smart Parking Lot & Occupancy System (Practice 22) · Now: Feature Flag & Dynamic Config Service · Next: Uptime & API Health Monitoring Service  
> **One-sentence big idea:** Push tiny flag rule sets once over **Server-Sent Events (SSE)** to Edge Relays and application SDKs so every flag check evaluates **locally in memory in microseconds**—never making a network call on your hot request path.

Feature flags let teams ship code to production turned **OFF**, roll it out to 1% → 10% → 100% of users, or flip a global kill switch in under two seconds without redeploying. The biggest beginner mistake in this interview is making the app call `GET /evaluate-flag` over HTTP on every user request. If a checkout service evaluates 15 flags per request, remote HTTP evaluation would add 150 ms of latency and collapse your entire site whenever the flag service hiccups!

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

### Functional Requirements
1. **Manage flags & rules:** Engineers create boolean or multivariate flags (`string`, `json`, `number`) per environment (`dev`, `staging`, `prod`) with targeting rules (e.g., `country == "US" AND plan == "pro"`).
2. **Deterministic percentage rollouts:** Roll out a feature to `10%` of users such that the same user always sees the same experience (no flickering between refreshes).
3. **Instant kill switch:** Turning a flag OFF in the dashboard must propagate to all backend servers and client apps worldwide in **< 2 seconds**.
4. **Local SDK evaluation:** Application SDKs evaluate flags locally in memory with explicit fallback defaults if initialization fails.
5. **Audit log & approval trail:** Record who changed which flag, the exact before/after rule diff, and when it happened.

### Non-Functional Requirements
- **Sub-millisecond evaluation:** `sdk.is_enabled("new-checkout", user)` must run in **< 0.1 ms** locally with **zero network calls**.
- **Extreme read fan-out, tiny write rate:** Millions of flag evaluations/sec across customer fleets, but only a few dozen rule edits/sec.
- **High availability & fail-safe:** Even if the entire Control Plane crashes, customer apps must keep running cleanly using their last known in-memory rule snapshot (or safe default values).
- **Scale target:** 50,000 connected SDK instances (servers + edge relays), 5,000 flags per project, 100 million flag evaluations/sec locally.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Rule Edits (Write QPS)** | ~500,000 flag changes / day ÷ 86,400 | **~6 writes/sec (50 peak)** |
| **Local SDK Evaluations** | Evaluated in app RAM (zero server QPS!) | **100M+/sec (0 RPC/sec)** |
| **Connected SSE Streams** | 50,000 backend SDKs + edge proxies | **50,000 long-lived conns** |
| **Full Rule Snapshot Size** | 1,000 flags × 500 bytes (gzipped ~60 KB) | **~500 KB raw (~60 KB gz)** |
| **Single Flag Delta Push** | 1 updated rule × 500 bytes | **~500 bytes per event** |
| **Kill-Switch Fan-Out Bandwidth** | 10,000 SDKs in one env × 500 B | **~5 MB burst (trivial!)** |
| **5-Year Audit Log Storage** | 500k edits/day × 365 × 5 × 1 KB | **~912 GB** |

Look at the magic of pushing rules instead of pulling evaluations: **100 million evaluations/sec cost ZERO QPS** on our servers, and pushing a kill switch to 10,000 servers takes only 5 MB of outbound bandwidth!

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### Control Plane & Streaming APIs

| Method & Endpoint | Request / Params | Response | Notes |
| :--- | :--- | :--- | :--- |
| `PUT /api/v1/envs/{env}/flags/{key}` | `{enabled, rules, salt, default_val, expected_version}` | `200 OK` `{version, updated_at}` | Optimistic lock + writes audit log |
| `GET /sdk/v1/stream/{env}` | Headers: `Authorization: sdk-...`, `Last-Event-ID: 4821` | `200 OK` (`text/event-stream`) | Initial `put` snapshot, then `patch` diffs |
| `GET /sdk/v1/snapshot/{env}` | Header: `If-None-Match: "v4821"` | `200 OK` JSON or `304 Not Modified` | CDN-backed bootstrap / fallback polling |
| `POST /sdk/v1/events` | Batched `{flag_key, variation, count, window_ts}` | `202 Accepted` | Async usage analytics (never blocks eval) |

### High-Level Architecture

```mermaid
flowchart LR
    Admin["Dashboard / CLI"] --> ControlAPI["Control Plane API"]
    ControlAPI --> SQL["PostgreSQL (Flags, Rules, Audit Logs)"]
    ControlAPI -->|"Publish Rule Diff"| Bus["Redis Pub/Sub / Kafka"]
    ControlAPI -->|"Write Gzip Snapshot"| CDN["S3 + CDN (Bootstrap Snapshots)"]
    Bus --> EdgeRelay["Edge Streaming Servers (SSE Fan-Out)"]
    EdgeRelay -->|"SSE Patch (<2s)"| SDK["App Server SDK (In-Memory Rule Store)"]
    CDN -.->|"Cold Start / Fallback"| SDK
    SDK -.->|"Async Batched Counts"| Analytics["Analytics Ingest"]
```

**Split the system into two planes:**
1. **Control Plane (Write path):** Dashboard updates a flag in PostgreSQL inside a transaction (bumping `version` + inserting an immutable `flag_audit_logs` row), publishes the tiny delta event to the message bus, and refreshes the CDN snapshot.
2. **Delivery & Evaluation Plane (Read path):** Edge Streaming servers push the 500-byte delta over SSE to connected SDKs. Each SDK atomically swaps its in-memory rule pointer and evaluates all user checks locally in microseconds.

### UML Design

#### Core Domain, Streaming & Local Evaluator Class Diagram

```mermaid
classDiagram
    class FeatureFlag {
        +string flagKey
        +string envKey
        +long version
        +bool enabled
        +string salt
        +List~TargetingRule~ rules
        +any offVariation
        +any fallthroughVariation
    }
    class TargetingRule {
        +int priority
        +List~Clause~ clauses
        +int rolloutPercent
        +any serveVariation
        +matches(ctx) bool
    }
    class EvalContext {
        +string userId
        +string country
        +string planTier
        +Map~string, any~ attributes
    }
    class LocalEvaluator {
        -AtomicRef~Map~ rulesByKey
        +evaluate(flagKey, ctx, fallback) any
        +applyPatch(flag) void
        -bucketUser(flagKey, salt, userId) int
    }
    class StreamClient {
        -string lastEventId
        -LocalEvaluator evaluator
        +connectSSE() void
        +reconnectWithBackoff() void
    }
    class FlagControlService {
        -FlagRepository repo
        -EventPublisher bus
        +updateFlag(env, key, spec, actor) FeatureFlag
    }
    FeatureFlag "1" *-- "*" TargetingRule : ordered rules
    LocalEvaluator --> FeatureFlag : evaluates
    LocalEvaluator ..> EvalContext : reads
    StreamClient --> LocalEvaluator : updates in RAM
    FlagControlService --> FeatureFlag : versions & publishes
```

#### Kill-Switch Propagation Sequence Diagram

```mermaid
sequenceDiagram
    participant Eng as On-Call Engineer
    participant API as Control Plane API
    participant DB as PostgreSQL
    participant Bus as Redis/Kafka Bus
    participant Edge as Edge SSE Server
    participant SDK as Customer App SDK

    Eng->>API: PUT /flags/new-checkout {enabled: false, expected_version: 14}
    API->>DB: BEGIN; UPDATE flags SET enabled=false, version=15 WHERE version=14; INSERT audit_logs; COMMIT
    DB-->>API: version=15
    API->>Bus: PUBLISH env:prod {op:"patch", key:"new-checkout", version:15, enabled:false}
    API-->>Eng: 200 OK (version 15)
    Bus->>Edge: Deliver patch event (10 ms)
    Edge->>SDK: SSE event: patch (id: 15, data: {...}) (80 ms)
    SDK->>SDK: Atomic swap rules["new-checkout"] -> enabled=false
    Note over SDK: Next user call returns false in 0.02 ms (< 2s total end-to-end!)
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    ENVIRONMENTS ||--o{ FEATURE_FLAGS : "scopes"
    FEATURE_FLAGS ||--o{ FLAG_AUDIT_LOGS : "records history"
    ENVIRONMENTS ||--o{ SDK_KEYS : "authenticates"

    ENVIRONMENTS {
        bigint env_id PK
        varchar project_slug
        varchar env_key UK
        bigint stream_seq
    }
    FEATURE_FLAGS {
        bigint env_id PK
        varchar flag_key PK
        bigint version
        boolean enabled
        varchar salt
        jsonb rules_json
        jsonb off_variation
        jsonb default_variation
        timestamp updated_at
    }
    FLAG_AUDIT_LOGS {
        bigint audit_id PK
        bigint env_id FK
        varchar flag_key
        bigint from_version
        bigint to_version
        varchar actor_email
        jsonb diff_json
        timestamp created_at
    }
    SDK_KEYS {
        varchar key_hash PK
        bigint env_id FK
        varchar mode
        boolean revoked
    }
```

#### Relational SQL DDL (PostgreSQL — Strongly Consistent Control Plane)

```sql
CREATE TABLE environments (
    env_id       BIGINT PRIMARY KEY,
    project_slug VARCHAR(64) NOT NULL,
    env_key      VARCHAR(64) NOT NULL,
    stream_seq   BIGINT      NOT NULL DEFAULT 0,
    UNIQUE (project_slug, env_key)
);

CREATE TABLE feature_flags (
    env_id            BIGINT       NOT NULL REFERENCES environments(env_id),
    flag_key          VARCHAR(128) NOT NULL,
    version           BIGINT       NOT NULL DEFAULT 1,
    enabled           BOOLEAN      NOT NULL DEFAULT FALSE,
    salt              VARCHAR(64)  NOT NULL,
    rules_json        JSONB        NOT NULL DEFAULT '[]'::jsonb,
    off_variation     JSONB        NOT NULL,
    default_variation JSONB        NOT NULL,
    updated_at        TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (env_id, flag_key)
);

-- Fast bootstrap snapshot query sorted by key
CREATE INDEX idx_flags_env_updated
    ON feature_flags (env_id, updated_at DESC);

CREATE TABLE flag_audit_logs (
    audit_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    env_id       BIGINT       NOT NULL REFERENCES environments(env_id),
    flag_key     VARCHAR(128) NOT NULL,
    from_version BIGINT       NOT NULL,
    to_version   BIGINT       NOT NULL,
    actor_email  VARCHAR(255) NOT NULL,
    diff_json    JSONB        NOT NULL,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Powers compliance & incident rollback timeline ("what changed in prod in last hour?")
CREATE INDEX idx_audit_env_time
    ON flag_audit_logs (env_id, created_at DESC);
```

#### Redis, SSE & CDN Storage Key Schemas

| Store / Tier | Key / Channel Pattern | Stored Value | TTL / Retention | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Redis Stream (Delta Log)** | `flagstream:{env_id}` | Ordered patch entries `{seq, flag_key, payload}` | `MAXLEN ~ 5000` | Lets reconnecting SDKs resume via `Last-Event-ID` without full snapshot |
| **S3 + CDN (Snapshot)** | `/snapshots/{env_id}/latest.json.gz` | Full gzipped env rule set + ETag | `max-age=5, stale-while-revalidate=60` | Absorbs cold-start storms (e.g., 10,000 pods deploying together) |
| **SDK In-Memory Store** | `Map<flag_key, CompiledRule>` | Immutable rule object per flag | Permanent until patched | Lock-free reads in `< 0.05 ms` |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Deterministic Percentage Rollouts (No Flickering!)
Never use `random.random() < 0.10`! A random coin flip makes a user see the new checkout page on one click and the old page on refresh. Instead, compute a **deterministic bucket**:
```text
bucket = sha256(f"{flag_key}:{salt}:{user_id}")_int % 100
serve_new = (bucket < rollout_percent)
```
Why include **`flag_key + salt`**? If you only hash `user_id`, the exact same 10% of users become guinea pigs for *every* experimental feature at your company! Adding `flag_key + salt` decorrelates cohorts across flags while guaranteeing monotonicity: bumping a flag from `10%` to `25%` keeps every original `0–9` user inside the rollout and smoothly adds `10–24`.

### 2. SSE Streaming vs. Polling & Relay Proxy for Massive Fleets
- **Why SSE over WebSockets?** Rule updates are **one-way** (server → SDK). SSE runs over plain HTTP/2, sails cleanly through corporate firewalls and load balancers, and supports built-in automatic reconnect with `Last-Event-ID`!
- **Edge Relay Proxy (for 100,000+ pods):** Enterprise customers deploy a stateless **Relay Proxy** inside their own VPC. The Relay opens **1 SSE stream** to our cloud and fans out locally to 5,000 microservices over LAN—cutting WAN connections by 5,000× and giving local resilience.
- **Cold-start storm protection:** When a Kubernetes deployment spins up 2,000 pods simultaneously, SDKs fetch their initial bootstrap snapshot from the **CDN** (cached JSON with ETag), then attach to SSE for incremental patches from that `stream_seq`.

### 3. Client-Side (Browser/Mobile) Security & Safe Defaults
- **Never ship server targeting rules to browsers!** A targeting rule like `if email in ["vip@acme.com"]` leaks customer emails if sent to mobile apps. For client SDKs, evaluate rules on the Edge server for that single `user_id` and stream back **only that user's resolved boolean values** (`{"new-checkout": true}`).
- **Safe fallbacks:** Every `evaluate(key, ctx, default=False)` call takes a hardcoded fallback default. If a flag key is deleted, malformed, or the app starts completely offline, the SDK returns `default` without ever throwing an exception.

### Key Architectural Trade-Offs

| Decision | Option A | Option B | Interview Winner & Why |
| :--- | :--- | :--- | :--- |
| **Evaluation Location** | Remote RPC per check | Local in-memory SDK evaluation | **Local SDK** — 0.05 ms latency and survives Control Plane outages |
| **Update Delivery** | 30s HTTP polling | SSE push + CDN snapshot bootstrap | **SSE + CDN** — `< 2s` kill switch without polling spam |
| **Server vs. Browser SDK** | Same full-ruleset stream | Server gets full rules; Browser gets pre-evaluated map | **Split model** — prevents leaking private targeting rules to clients |
| **Rule Concurrency** | Last-write-wins overwrite | Optimistic lock (`expected_version`) | **Optimistic lock** — stops two engineers silently overwriting each other's kill switch |

### Failure Modes & Mitigations
- **Edge SSE server crashes:** SDK reconnects automatically with exponential backoff + jitter, sends `Last-Event-ID`, and replays only missed deltas from Redis Streams (or fetches CDN snapshot if too far behind).
- **Control Plane DB down:** Existing apps feel **zero impact**—they keep evaluating their last in-memory snapshot indefinitely.
- **Bad targeting regex / corrupt rule:** Validate rule schemas strictly on `PUT` in the Control Plane; SDKs reject any rule with a lower `version` than already loaded.

---

## Easy way to remember this

- **Zero RPCs on the hot path:** Push rules once, evaluate locally in RAM millions of times per second.
- **`hash(flag_key + salt + user_id) % 100`:** Sticky per user, monotonic as rollout grows, independent across flags.
- **SSE for speed, CDN for boot:** SSE delivers `< 2s` kill switches; CDN absorbs 2,000-pod deploy storms.
- **Never leak rules to browsers:** Stream full rules to backend servers, but pre-evaluated flags to mobile/web clients.

---

## Hands-On Labs

### Lab A — Local Flag Evaluator with Deterministic Rollout, Rules & Kill Switch

```python
import hashlib


class LocalFlagSDK:
    def __init__(self):
        self.flags = {}

    def apply_patch(self, flag: dict):
        cur = self.flags.get(flag["key"])
        if cur is None or flag["version"] > cur["version"]:
            self.flags[flag["key"]] = flag

    @staticmethod
    def _bucket(flag_key: str, salt: str, user_id: str) -> int:
        digest = hashlib.sha256(f"{flag_key}:{salt}:{user_id}".encode()).hexdigest()
        return int(digest[:8], 16) % 100

    def evaluate(self, flag_key: str, ctx: dict, default=False):
        flag = self.flags.get(flag_key)
        if not flag:
            return default
        if not flag["enabled"]:
            return flag["off_variation"]
        for rule in flag.get("rules", []):
            if all(ctx.get(k) == v for k, v in rule["when"].items()):
                return rule["serve"]
        pct = flag.get("rollout_pct", 0)
        if self._bucket(flag_key, flag["salt"], ctx["user_id"]) < pct:
            return flag["on_variation"]
        return flag["off_variation"]


if __name__ == "__main__":
    sdk = LocalFlagSDK()
    sdk.apply_patch({
        "key": "new-checkout", "version": 1, "enabled": True, "salt": "s91",
        "on_variation": True, "off_variation": False, "rollout_pct": 20,
        "rules": [{"when": {"plan": "enterprise", "country": "US"}, "serve": True}],
    })
    # Rule override always wins for US enterprise
    assert sdk.evaluate("new-checkout", {"user_id": "u1", "plan": "enterprise", "country": "US"}) is True
    # Deterministic & monotonic check across 10,000 users
    cohort_20 = {u for u in range(10_000) if sdk.evaluate("new-checkout", {"user_id": f"u{u}"})}
    assert 1800 <= len(cohort_20) <= 2200
    sdk.apply_patch({**sdk.flags["new-checkout"], "version": 2, "rollout_pct": 40})
    cohort_40 = {u for u in range(10_000) if sdk.evaluate("new-checkout", {"user_id": f"u{u}"})}
    assert cohort_20.issubset(cohort_40), "Monotonic rollout violated!"
    # Kill switch overrides everything immediately
    sdk.apply_patch({**sdk.flags["new-checkout"], "version": 3, "enabled": False})
    assert sdk.evaluate("new-checkout", {"user_id": "u1", "plan": "enterprise", "country": "US"}) is False
    assert sdk.evaluate("missing-flag", {"user_id": "u1"}, default="safe_v1") == "safe_v1"
    print(f"Lab A: 20%={len(cohort_20)} subset of 40%={len(cohort_40)}, kill-switch instant -> PASS")
```

### Lab B — SSE Delta Resume (`Last-Event-ID`) & Optimistic Locking Audit Log

```python
class ControlPlaneAndStream:
    def __init__(self):
        self.flags = {}
        self.stream_log = []  # list of (seq, patch_dict)
        self.audit_log = []

    def update_flag(self, key: str, enabled: bool, expected_ver: int, actor: str) -> int:
        cur = self.flags.get(key, {"version": 0, "enabled": False})
        if cur["version"] != expected_ver:
            raise ValueError(f"409 Conflict: expected v{expected_ver}, actual v{cur['version']}")
        new_ver = cur["version"] + 1
        patch = {"key": key, "version": new_ver, "enabled": enabled}
        self.flags[key] = patch
        seq = len(self.stream_log) + 1
        self.stream_log.append((seq, patch))
        self.audit_log.append({"key": key, "from": cur["version"], "to": new_ver, "actor": actor})
        return seq

    def resume_stream(self, last_event_id: int) -> list[tuple[int, dict]]:
        return [(seq, p) for seq, p in self.stream_log if seq > last_event_id]


if __name__ == "__main__":
    cp = ControlPlaneAndStream()
    s1 = cp.update_flag("ai-search", True, expected_ver=0, actor="alice@co.io")
    s2 = cp.update_flag("dark-mode", True, expected_ver=0, actor="bob@co.io")
    try:
        cp.update_flag("ai-search", False, expected_ver=0, actor="stale@co.io")
        assert False, "Should have raised 409 conflict"
    except ValueError:
        pass
    s3 = cp.update_flag("ai-search", False, expected_ver=1, actor="oncall@co.io")
    missed = cp.resume_stream(last_event_id=s1)
    assert [seq for seq, _ in missed] == [s2, s3]
    assert len(cp.audit_log) == 3 and cp.audit_log[-1]["actor"] == "oncall@co.io"
    print(f"Lab B: optimistic lock blocked stale write, SSE resumed {len(missed)} missed patches -> PASS")
```

### 3 Quick Interview Variations
1. **A/B experimentation & metrics attribution:** Emit `(user_id, flag_key, variation, ts)` exposure events to Kafka and join them offline with conversion events in your data warehouse.
2. **Stale flag cleanup / tech debt:** Track `last_evaluated_at` per flag from SDK analytics; auto-open Jira/GitHub PR reminders when a flag stays at `100%` for 30+ days.
3. **Flag prerequisites / dependencies:** Allow Flag B to evaluate only if Flag A returns `True`, checking for dependency cycles (DAG validation) in the Control Plane on save.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: Why hash `flag_key + salt + user_id` instead of just `user_id % 100`?**  
   **A:** Hashing `user_id` alone puts the exact same users in the first 5% of *every* beta feature, skewing experiments and hurting their experience. Mixing in `flag_key + salt` assigns each user an independent random bucket per flag while keeping their bucket sticky across refreshes.
2. **Q: What happens when 5,000 Kubernetes pods boot up at the exact same second during a deploy?**  
   **A:** Instead of letting 5,000 pods hammer PostgreSQL, SDKs fetch their initial flag snapshot from a CDN-cached gzipped JSON file (100% cache hit), then open an SSE stream with `Last-Event-ID` to catch any tiny patches published after that snapshot.
3. **Q: How do you prevent a bad flag edit from taking down production?**  
   **A:** Combine three guardrails: optimistic locking (`expected_version`), mandatory two-person approval for `prod` flags, and an immutable `flag_audit_logs` table enabling one-click rollback to `version - 1`.
4. **Q: What if an SDK loses its SSE connection for 2 hours and the Redis Stream buffer evicted old events?**  
   **A:** When the Edge SSE server sees a `Last-Event-ID` older than the oldest retained Redis Stream entry, it simply sends a full `put` snapshot event (resetting the SDK's map cleanly) and resumes incremental `patch` events from the latest sequence number.
5. **Q: How do you avoid leaking private targeting rules to web browsers and mobile apps?**  
   **A:** Never send raw rules to untrusted clients. Mobile/web SDKs send their user context once to an Edge Evaluator endpoint (over HTTPS/SSE), which runs the rules server-side and returns only the final evaluated map (`{"promo_banner": "variant_b"}`) for that specific user.

---

## 30-second chapter cheat sheet

- **Golden rule:** Evaluate flags **locally in SDK RAM** (`< 0.1 ms`, zero network RPCs on hot paths).
- **Split planes:** PostgreSQL + audit log in Control Plane; Redis Streams + Edge SSE servers + CDN snapshots in Delivery Plane.
- **Sticky rollouts:** `sha256(flag_key + salt + user_id) % 100 < pct` gives stickiness, monotonicity, and cross-flag independence.
- **Global kill switch:** Single `PUT` writes DB + audit row and fans out a 500-byte SSE patch worldwide in `< 2s`.
- **Resilience & security:** Hardcoded fallback defaults survive total outages; browsers only receive pre-evaluated values, never raw rules.

**Next chapter — Practice 24 — Design an Uptime & API Health Monitoring Service (Pingdom).**

---

## Technical References

1. [LaunchDarkly Architecture — Streaming Updates & Edge Relay Proxy](https://docs.launchdarkly.com/home/relay-proxy)
2. [MDN Web Docs — Server-Sent Events (`EventSource` & `Last-Event-ID`)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
3. [Martin Fowler — Feature Toggles (aka Feature Flags)](https://martinfowler.com/articles/feature-toggles.html)
4. [OpenFeature Specification — Vendor-Neutral Feature Flagging SDK Standard](https://openfeature.dev/specification/)
