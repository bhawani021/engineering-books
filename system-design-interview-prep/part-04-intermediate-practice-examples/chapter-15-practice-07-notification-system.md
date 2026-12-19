# Chapter 15 — Practice 7 — Design a Notification System (Push / SMS / Email)

*System Design Interview Preparation: From Zero to Offer · Part 4 — Intermediate Practice Examples (Level 2)*  
**Bhawani Shanker**

> **Where we are:** Step 15 of 60 · Practice 7 of 50 (Level 2 — Intermediate) · Previously: Chat & Messaging System · Now: Notification System · Next: Typeahead / Search Autocomplete  
> **One-sentence big idea:** Separate urgent OTPs from bulk promos with priority queues, guard against spam using user preferences and deduplication, and deliver safely through isolated per-channel workers with provider failover and dead-letter queues.

---

## Step 1 (R): Clarifying Requirements

Every large product—banks, e-commerce apps, rideshares—needs one shared Notification Service so individual teams don't reinvent email and SMS pipelines. Start the interview by defining channels and priorities.

**Functional requirements:**
- **Multiple channels:** Support Mobile Push (iOS APNs, Android FCM), SMS (Twilio / Vonage), and Email (Amazon SES / SendGrid).
- **Priority levels:** Critical alerts (login OTP, fraud alert) vs. transactional (order shipped) vs. promotional (weekend sale).
- **User preferences & quiet hours:** Users can opt out of marketing emails, mute push alerts between 10 PM and 7 AM local time, and cap daily promos.
- **Templates & personalization:** Render reusable templates like `"Hi {{name}}, your code is {{otp}}."`
- **Delivery tracking:** Log whether each message was queued, sent, failed, or bounced.

**Non-functional requirements:**
- **Urgent low latency:** Critical OTPs should leave our servers in under 2 seconds.
- **No duplicate alerts:** Never text a customer the exact same payment alert twice because of a retry.
- **High reliability & fault isolation:** An SMS vendor outage or a 10-million-user marketing blast must never delay a login OTP.
- **Scalability:** Handle bursty campaigns smoothly without getting rate-limited by third-party providers.

**Out of scope:** In-app notification bell UI rendering, rich email drag-and-drop editors, and A/B campaign analytics dashboards.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a global platform with 100 million users.

- **Daily volume:**
  - Push notifications: **200 million/day** (~2,300/sec average; **15,000/sec** during a breaking event or flash sale).
  - Emails: **50 million/day** (~580/sec average; **5,000/sec** burst).
  - SMS: **10 million/day** (~115/sec average; **1,000/sec** burst — SMS is expensive, so it's mostly OTPs and high-value alerts).
- **Total peak throughput:** ~**21,000 notifications/sec**.
- **Notification log storage:** ~500 bytes per delivery record. 260M/day × 500 B = **130 GB/day** (~47 TB/year). Move logs older than 30 days to cold object storage.
- **Deduplication cache (Redis):** Store `idempotency_key` (64 bytes) for 24 hours. 260M keys × 64 B ≈ **16.6 GB RAM** (fits easily in a small Redis cluster with 24-hour TTL).

The key insight from the math: third-party vendors (Twilio, APNs, SES) are **external, slow, and rate-limited**. Our API must accept requests quickly and hand off actual delivery to asynchronous queues and worker pools.

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/notifications`
  - Headers: `Idempotency-Key: order-9981-shipped`
  - Body: `{ "user_id": "u42", "type": "ORDER_SHIPPED", "priority": "HIGH", "channels": ["PUSH", "EMAIL"], "template_id": "tpl_ship", "params": { "order_id": "9981" } }`
  - Returns: `202 Accepted` with `notification_id`.
- `PUT /v1/users/{user_id}/preferences` — Updates opt-ins, quiet hours (`22:00–07:00`), and timezone.

### Detailed Database & Storage Schema Design

The notification platform separates **user profile & preference data** (read-heavy, hash-sharded relational DB), **time-partitioned delivery audit logs** (write-heavy append store archived to object storage after 30 days), and **Redis** for sub-millisecond deduplication, rate caps, and quiet-hours scheduling.

```mermaid
erDiagram
    USER_CONTACTS ||--o{ DEVICE_TOKENS : registers
    USER_CONTACTS ||--|| USER_PREFERENCES : configures
    USER_CONTACTS ||--o{ NOTIFICATION_LOGS : receives
    NOTIFICATION_TEMPLATES ||--o{ NOTIFICATION_LOGS : renders
    NOTIFICATION_LOGS ||--o| DEAD_LETTER_EVENTS : escalates_to

    USER_CONTACTS {
        bigint user_id PK
        varchar email
        varchar phone_e164
        varchar timezone
        timestamp updated_at
    }
    DEVICE_TOKENS {
        bigint token_id PK
        bigint user_id FK
        varchar platform
        text device_token
        boolean is_active
        timestamp last_verified_at
    }
    USER_PREFERENCES {
        bigint user_id PK
        jsonb channel_opt_in
        smallint quiet_start_hour
        smallint quiet_end_hour
        smallint daily_promo_cap
    }
    NOTIFICATION_TEMPLATES {
        varchar template_id PK
        varchar channel
        varchar locale
        text subject_tpl
        text body_tpl
        int version
    }
    NOTIFICATION_LOGS {
        uuid notification_id PK
        varchar idempotency_key
        bigint user_id FK
        varchar template_id FK
        varchar channel
        varchar priority
        varchar status
        varchar provider
        smallint attempts
        timestamp created_at
    }
    DEAD_LETTER_EVENTS {
        uuid dlq_id PK
        uuid notification_id FK
        varchar failure_reason
        jsonb raw_payload
        timestamp failed_at
    }
```

#### 1. User Contacts, Preferences & Templates (Sharded PostgreSQL)

```sql
CREATE TABLE user_contacts (
    user_id     BIGINT PRIMARY KEY,
    email       VARCHAR(320),
    phone_e164  VARCHAR(20),
    timezone    VARCHAR(64) NOT NULL DEFAULT 'UTC',
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE device_tokens (
    token_id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id          BIGINT NOT NULL REFERENCES user_contacts(user_id),
    platform         VARCHAR(16) NOT NULL CHECK (platform IN ('APNS', 'FCM')),
    device_token     TEXT NOT NULL UNIQUE,
    is_active        BOOLEAN NOT NULL DEFAULT TRUE,
    last_verified_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Fast lookup of only valid push tokens when dispatching a Push job
CREATE INDEX idx_active_device_tokens
    ON device_tokens (user_id)
    WHERE is_active = TRUE;

CREATE TABLE user_preferences (
    user_id           BIGINT PRIMARY KEY REFERENCES user_contacts(user_id),
    channel_opt_in    JSONB NOT NULL DEFAULT '{"PUSH":true,"EMAIL":true,"SMS":true}',
    quiet_start_hour  SMALLINT NOT NULL DEFAULT 22,
    quiet_end_hour    SMALLINT NOT NULL DEFAULT 7,
    daily_promo_cap   SMALLINT NOT NULL DEFAULT 3
);

CREATE TABLE notification_templates (
    template_id  VARCHAR(64) NOT NULL,
    channel      VARCHAR(16) NOT NULL,
    locale       VARCHAR(16) NOT NULL DEFAULT 'en-US',
    subject_tpl  TEXT,
    body_tpl     TEXT NOT NULL,
    version      INT NOT NULL DEFAULT 1,
    PRIMARY KEY (template_id, channel, locale)
);
```

#### 2. Delivery Audit Logs & DLQ Metadata (Time-Partitioned PostgreSQL)

```sql
CREATE TABLE notification_logs (
    notification_id  UUID NOT NULL,
    idempotency_key  VARCHAR(128) NOT NULL,
    user_id          BIGINT NOT NULL,
    template_id      VARCHAR(64) NOT NULL,
    channel          VARCHAR(16) NOT NULL CHECK (channel IN ('PUSH', 'SMS', 'EMAIL')),
    priority         VARCHAR(16) NOT NULL CHECK (priority IN ('CRITICAL', 'HIGH', 'LOW')),
    status           VARCHAR(24) NOT NULL CHECK (status IN ('QUEUED', 'DEFERRED', 'SENT', 'RETRYING', 'SUPPRESSED', 'FAILED_DLQ')),
    provider         VARCHAR(32),
    attempts         SMALLINT NOT NULL DEFAULT 0,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (notification_id, created_at)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_notif_logs_user_time
    ON notification_logs (user_id, created_at DESC);

CREATE UNIQUE INDEX idx_notif_logs_idemp_channel
    ON notification_logs (idempotency_key, channel, created_at);

CREATE TABLE dead_letter_events (
    dlq_id           UUID PRIMARY KEY,
    notification_id  UUID NOT NULL,
    failure_reason   VARCHAR(64) NOT NULL,
    raw_payload      JSONB NOT NULL,
    failed_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### 3. Redis & Queue Key Layouts

| Component | Key / Topic Pattern | Structure & Value | TTL / Partitioning Strategy |
| :--- | :--- | :--- | :--- |
| **Idempotency Dedup** | `notif:dedup:{idempotency_key}` | String: `{notification_id}` (`SET ... NX EX 86400`) | `24h` TTL; prevents duplicate alerts on upstream retries |
| **Daily Promo Cap** | `notif:cap:{user_id}:{YYYYMMDD}` | Counter (`INCR`) | `24h` TTL; drops promo if counter exceeds `daily_promo_cap` |
| **Quiet-Hours Scheduler** | `notif:delayed` | Sorted Set (`ZSET`), score = `wake_epoch_sec` | Polled every 10s by scheduler to release deferred jobs at 7 AM local |
| **Provider Rate Limiter** | `rl:provider:{vendor}` | Token bucket hash (`tokens`, `last_refill`) | Prevents `429 Too Many Requests` from Twilio/APNs/SES |
| **Priority Queues** | `q.{channel}.{priority}` (e.g., `q.sms.critical`, `q.email.low`) | Kafka / SQS isolated topics | Partitioned by `user_id` so one user's messages stay ordered |

**Sharding & retention justification:** Hash-sharding `user_contacts`, `device_tokens`, and `user_preferences` by `user_id` keeps every preference + contact read on a single shard. Range-partitioning `notification_logs` by day lets ops drop or archive partitions older than 30 days to S3 Parquet in milliseconds without expensive `DELETE` scans.

### High-Level Architecture

```mermaid
flowchart LR
    S["Upstream Services (Auth, Orders, Promo)"] --> API["Notification API"]
    API --> DEDUP[("Dedup Cache (Redis)")]
    API --> PREF["Preference & Quiet-Hours Check"]
    PREF --> PDB[("User Prefs & Contacts DB")]
    PREF --> Q1["High-Priority Queue (OTP)"]
    PREF --> Q2["Low-Priority Queue (Promo)"]
    Q1 --> W_PUSH["Push Workers (APNs / FCM)"]
    Q1 --> W_SMS["SMS Workers (Twilio / Vonage)"]
    Q2 --> W_EMAIL["Email Workers (SES / SendGrid)"]
    W_PUSH --> LOG[("Notification Logs DB")]
    W_SMS --> DLQ["Dead-Letter Queue (DLQ)"]
    W_EMAIL --> DLQ
```

**End-to-end flow:** An upstream service calls `POST /v1/notifications` with an `Idempotency-Key`. `Notification API` checks `Dedup Cache` to drop duplicates, verifies user opt-ins and quiet hours, renders the message, and pushes a lightweight job into the matching **Priority + Channel Queue**. Independent worker pools pull jobs, respect vendor rate limits, call APNs/FCM/Twilio/SES, and record the final status in `Notification Logs DB`.

### UML Design: Core Classes & Provider Failover / DLQ Flow

The class diagram below shows how the intake gateway delegates deduplication, preference checks, and templating before channel workers execute vendor calls behind a circuit breaker and rate limiter.

```mermaid
classDiagram
    class NotificationAPI {
        +submit(request, idempotencyKey) AcceptedResponse
        +updatePreferences(userId, prefs)
    }

    class Deduplicator {
        +claimKey(idempotencyKey, ttlSec) bool
    }

    class PreferenceEngine {
        +evaluate(userId, category, priority, nowUtc) RouteDecision
        +isQuietHours(localHour, startHour, endHour) bool
    }

    class TemplateRenderer {
        +render(templateId, channel, locale, params) RenderedMessage
    }

    class PriorityQueueRouter {
        +enqueue(channel, priority, job)
        +scheduleDeferred(job, deliverAtEpoch)
    }

    class ChannelWorker {
        +string channel
        +int maxAttempts
        +processJob(job) DeliveryResult
        +moveToDLQ(job, reason)
    }

    class CircuitBreaker {
        +string state
        +int failureCount
        +allowRequest() bool
        +recordSuccess()
        +recordFailure()
    }

    class ProviderAdapter {
        <<interface>>
        +string providerName
        +send(renderedMsg, targetAddress) ProviderStatus
    }

    NotificationAPI --> Deduplicator : checks idempotency
    NotificationAPI --> PreferenceEngine : checks opt-in & quiet hours
    NotificationAPI --> TemplateRenderer : builds payload
    NotificationAPI --> PriorityQueueRouter : dispatches job
    ChannelWorker --> CircuitBreaker : guards vendor calls
    ChannelWorker --> ProviderAdapter : calls primary / backup
```

The sequence diagram below walks through a critical SMS delivery where the primary vendor suffers an outage, triggering automatic failover, retry exhaustion handling, and DLQ escalation:

```mermaid
sequenceDiagram
    participant Up as Upstream Service
    participant API as Notification API
    participant Redis as Redis (Dedup & Caps)
    participant Q as Priority Queue (sms.critical)
    participant W as SMS Channel Worker
    participant P1 as Primary (Twilio)
    participant P2 as Secondary (Vonage)
    participant DLQ as DLQ & Logs DB

    Up->>API: POST /v1/notifications (Idempotency-Key=otp-881)
    API->>Redis: SET notif:dedup:otp-881 NX EX 86400
    Redis-->>API: OK (first time seen)
    API->>Q: Enqueue CRITICAL SMS job
    API-->>Up: 202 Accepted (notification_id)
    Q->>W: Consume SMS job (attempt 1)
    W->>P1: Send SMS
    P1-->>W: 503 Service Unavailable
    Note over W: Primary circuit breaker trips -> failover immediately
    W->>P2: Send SMS (backup vendor)
    alt Secondary succeeds
        P2-->>W: 200 OK (provider_msg_id)
        W->>DLQ: Update notification_logs status = SENT
    else Secondary also fails & retries exhausted
        P2-->>W: 504 Timeout
        W->>DLQ: Insert dead_letter_events & status = FAILED_DLQ
    end
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Priority Queues (Preventing Head-of-Line Blocking)

Imagine Marketing kicks off a 10-million-user "Black Friday Sale" blast at 9:00 AM. If OTP login codes share the exact same Kafka topic or SQS queue as marketing emails, your users wait 20 minutes to log in—and leave your app!

Always separate queues by **both priority and channel** (e.g., `sms-critical`, `sms-bulk`, `push-critical`, `push-bulk`). Dedicate reserved worker capacity to critical queues so a promotional tsunami can never starve urgent traffic.

### 2. User Preferences, Rate Caps & Quiet Hours

Before enqueueing, check three rules in order:
1. **Hard override for legal/security:** Critical OTPs and fraud alerts bypass opt-outs and quiet hours.
2. **Opt-out & frequency cap:** If a user unsubscribed from promos or already received 3 promos today, drop the message cleanly and log `SUPPRESSED`.
3. **Quiet hours (timezone-aware):** If it is 2:00 AM in the user's local timezone and the message is non-urgent, place it in a **Delayed Schedule Queue** set to fire at 7:00 AM local time instead of waking them up.

### 3. Deduplication (Never Double-Send Alerts)

Distributed systems use **at-least-once delivery**, which means a network timeout can cause the Orders Service (or a worker) to retry the same request twice. Require every caller to send a deterministic `Idempotency-Key` (like `payment-551-receipt`). Use an atomic Redis `SET key 1 NX EX 86400` before enqueueing: if the key already exists, return `200 OK` immediately without sending a second alert.

### 4. Per-Channel Workers, Provider Failover & Dead-Letter Queues

Third-party providers go down or throttle you regularly. Each channel worker wraps external providers behind a **Circuit Breaker** and a **Token Bucket Rate Limiter**.

```mermaid
flowchart TD
    Job["Worker Pulls SMS Job"] --> RL["Check Provider Rate Limit"]
    RL --> Primary["Try Primary Provider (Twilio)"]
    Primary -->|200 OK| Done["Mark SENT in Logs DB"]
    Primary -->|5xx / Timeout| CB{"Primary Circuit Open?"}
    CB -->|Yes| Backup["Failover to Secondary (Vonage)"]
    CB -->|No| Retry{"Attempts < Max?"}
    Backup -->|200 OK| Done
    Backup -->|Fail| Retry
    Retry -->|Yes| Backoff["Re-enqueue with Exponential Backoff + Jitter"]
    Retry -->|No| DLQ["Move to Dead-Letter Queue + Alert On-Call"]
```

| Failure Type | Example | Right Action |
| :--- | :--- | :--- |
| **Transient (Retryable)** | Vendor `503`, HTTP timeout, `429 Rate Limited` | Retry with exponential backoff + jitter, or failover to backup vendor |
| **Permanent (Non-Retryable)** | Invalid phone number, unregistered APNs token, hard email bounce | Do **not** retry; mark token invalid in DB so we stop wasting calls |
| **Poison / Exhausted Retries** | Fails 5 times across both providers | Route to **Dead-Letter Queue (DLQ)** for inspection and manual replay |

---

## Easy way to remember this

Think of a **hospital emergency room vs. routine mailroom**. Heart attacks (OTPs) walk straight into the red express lane and never wait behind junk mail (promos). At the front desk, a nurse checks your chart (preferences, quiet hours, and whether you were already treated today), and if one ambulance company is stuck in traffic, dispatch immediately calls the backup provider.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Priority Router with Deduplication & Quiet-Hours Deferral

```python
import heapq


class NotificationRouter:
    PRIORITY_RANK = {"CRITICAL": 0, "HIGH": 1, "LOW": 2}

    def __init__(self):
        self.dedup_keys = set()
        self.prefs = {}          # user -> {"promo_opt_in": bool, "quiet": (start, end)}
        self.ready_queue = []    # min-heap: (priority_rank, seq, job)
        self.deferred_queue = [] # jobs waiting for quiet hours to end
        self._seq = 0

    def set_preferences(self, user, promo_opt_in=True, quiet=(22, 7)):
        self.prefs[user] = {"promo_opt_in": promo_opt_in, "quiet": quiet}

    def _in_quiet_hours(self, hour, quiet):
        start, end = quiet
        return hour >= start or hour < end if start > end else start <= hour < end

    def submit(self, idemp_key, user, priority, category, msg, local_hour):
        if idemp_key in self.dedup_keys:
            return "DUPLICATE_DROPPED"
        self.dedup_keys.add(idemp_key)

        pref = self.prefs.get(user, {"promo_opt_in": True, "quiet": (22, 7)})
        if category == "PROMO" and not pref["promo_opt_in"]:
            return "OPTED_OUT"

        job = {"key": idemp_key, "user": user, "priority": priority, "msg": msg}
        if priority != "CRITICAL" and self._in_quiet_hours(local_hour, pref["quiet"]):
            self.deferred_queue.append(job)
            return "DEFERRED_QUIET_HOURS"

        self._seq += 1
        heapq.heappush(self.ready_queue, (self.PRIORITY_RANK[priority], self._seq, job))
        return "QUEUED"

    def pop_next(self):
        return heapq.heappop(self.ready_queue)[2] if self.ready_queue else None


router = NotificationRouter()
router.set_preferences("u1", promo_opt_in=True, quiet=(22, 7))
router.set_preferences("u2", promo_opt_in=False, quiet=(22, 7))

assert router.submit("k1", "u1", "LOW", "PROMO", "20% off!", local_hour=14) == "QUEUED"
assert router.submit("k1", "u1", "LOW", "PROMO", "20% off!", local_hour=14) == "DUPLICATE_DROPPED"
assert router.submit("k2", "u2", "LOW", "PROMO", "20% off!", local_hour=14) == "OPTED_OUT"
assert router.submit("k3", "u1", "HIGH", "ORDER", "Delivered", local_hour=2) == "DEFERRED_QUIET_HOURS"
assert router.submit("k4", "u1", "CRITICAL", "OTP", "Code 9921", local_hour=2) == "QUEUED"

# Even though promo arrived first, CRITICAL OTP is popped first!
first = router.pop_next()
second = router.pop_next()
assert first["msg"] == "Code 9921" and second["msg"] == "20% off!"
assert len(router.deferred_queue) == 1
print("Lab A PASS: Priority, dedup, opt-out, and quiet hours all verified")
```

### Lab B: Provider Failover, Retries & Dead-Letter Queue (DLQ)

```python
class ChannelWorker:
    def __init__(self, primary_fn, secondary_fn, max_attempts=3):
        self.primary = primary_fn
        self.secondary = secondary_fn
        self.max_attempts = max_attempts
        self.sent_log = []
        self.dlq = []

    def process(self, job):
        for attempt in range(1, self.max_attempts + 1):
            # Try primary first; if it fails, immediately try backup provider
            for name, provider in [("primary", self.primary), ("secondary", self.secondary)]:
                status = provider(job)
                if status == "OK":
                    self.sent_log.append((job["id"], name, attempt))
                    return "SENT"
                if status == "PERMANENT_ERROR":
                    self.dlq.append((job["id"], "PERMANENT_ERROR"))
                    return "DROPPED_PERMANENT"
        self.dlq.append((job["id"], "RETRIES_EXHAUSTED"))
        return "MOVED_TO_DLQ"


# Primary is down (503); secondary works for valid numbers, rejects bad numbers
primary_down = lambda job: "TRANSIENT_503"
def secondary_provider(job):
    if job["phone"] == "invalid":
        return "PERMANENT_ERROR"
    return "OK" if job["phone"].startswith("+1") else "TRANSIENT_503"

worker = ChannelWorker(primary_down, secondary_provider, max_attempts=2)
assert worker.process({"id": "n1", "phone": "+15550101"}) == "SENT"
assert worker.process({"id": "n2", "phone": "invalid"}) == "DROPPED_PERMANENT"
assert worker.process({"id": "n3", "phone": "+4499999"}) == "MOVED_TO_DLQ"

assert worker.sent_log == [("n1", "secondary", 1)]
assert worker.dlq == [("n2", "PERMANENT_ERROR"), ("n3", "RETRIES_EXHAUSTED")]
print("Lab B PASS: Failover sent n1, dropped bad token n2, DLQ'd n3")
```

### 3 quick variations to try

1. **Circuit breaker state:** Add a failure counter to `primary` so after 3 consecutive errors, the worker skips `primary` for 60 seconds instead of paying timeout latency on every job.
2. **Daily promo frequency cap:** Track `daily_count[(user, date)]` in `NotificationRouter` and suppress promotions after 3 per day.
3. **Exponential backoff schedule:** Record retry timestamps (`now + 2**attempt`) and move failed jobs to a retry queue rather than looping synchronously.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if a user deletes the app and their APNs/FCM push token becomes invalid?**  
   APNs and FCM return a specific error code (like `Unregistered` or `410 Gone`). The Push Worker catches this non-retryable error and asynchronously deletes that stale device token from `user_contact_info` so we never waste quota calling it again.

2. **How do you prevent a single noisy upstream service from flooding the Notification System?**  
   Assign each caller service an API key with a per-tenant rate limit (token bucket) at the Notification API Gateway. If the Promo team accidentally triggers an infinite loop, only their tenant gets `429 Too Many Requests`, while Auth OTPs remain untouched.

3. **How do you handle a marketing campaign targeting 20 million users without crashing the DB?**  
   Never pass 20 million user IDs in one API call. Store the campaign rule, run a batch **Audience Segmentation Job** that streams user IDs in chunks of 1,000 into the low-priority bulk queue, and pace workers to stay below vendor throughput limits.

4. **What if the SMS provider accepted our message (`200 OK`), but the carrier dropped it downstream?**  
   Integrate **provider delivery webhooks** (callbacks from Twilio/SES). When Twilio reports `UNDELIVERED` 10 seconds later, update `notification_logs` and optionally trigger a fallback channel (e.g., send the OTP via voice call or email).

5. **How do you ensure a notification is not sent twice if a worker crashes right after calling Twilio but before updating the DB?**  
   True "exactly-once" across external APIs is impossible, so aim for **idempotent at-least-once**: pass our `notification_id` as Twilio's or SES's deduplication header if supported, keep the window between external call and ack tiny, and accept that rare duplicate OTPs are safer than dropped OTPs.

---

## 30-second chapter cheat sheet

- **Core design:** Decouple intake (`202 Accepted`) from slow external vendors using **priority + per-channel queues**.
- **No head-of-line blocking:** Isolate `CRITICAL` (OTP/fraud) queues and workers from `LOW` (marketing) traffic.
- **Spam protection:** Check **Idempotency-Key** (Redis dedup), opt-outs, daily caps, and timezone-aware **quiet hours** before sending.
- **Resilience:** Wrap APNs/FCM/Twilio/SES behind **rate limiters**, **circuit breakers**, **secondary vendor failover**, exponential backoff, and a **Dead-Letter Queue (DLQ)**.
- **Permanent vs. transient errors:** Retry `503`/`429`; immediately prune invalid push tokens and bounced emails.

**Next chapter — Practice 8 — Design Typeahead / Search Autocomplete.**

---

## Technical References

- [Airbnb Engineering: Building a Multi-Channel Notification Platform](https://medium.com/airbnb-engineering)
- [Apple Push Notification service (APNs) Best Practices](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns)
- [Firebase Cloud Messaging (FCM) Architecture Overview](https://firebase.google.com/docs/cloud-messaging/fcm-architecture)
- [Amazon SQS Dead-Letter Queues Documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Twilio Messaging Rate Limits & Best Practices](https://www.twilio.com/docs/usage/webhooks/messaging-webhooks)
