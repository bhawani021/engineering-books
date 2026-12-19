# Chapter 53 — Practice 45 — Design a Real-Time Fraud Detection & Risk Scoring Engine

*System Design Interview Preparation: From Zero to Offer · Part 10 — Extended Staff & Principal Practice Projects (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 53 of 60 · Practice 45 of 50 (Level 4 — Staff & Principal) · Previously: Stock Exchange & Low-Latency Order Matching Engine · Now: Real-Time Fraud Detection & Risk Scoring Engine · Next: Distributed Lock Manager & Consensus Coordination Service  
> **One-sentence big idea:** Score every payment inline in **under 100 ms** by pairing a sub-5 ms **Online Feature Store** (sliding-window velocity & geo checks) with a **Rules Engine + ML Ensemble**, safely evolved via **Shadow Mode** and a delayed **Chargeback Feedback Loop**.

---

## Step 1 (R): Clarifying Requirements

Fraud detection sits directly on the checkout critical path: block too little and you bleed millions in chargebacks; block too much and you turn away real paying customers (false positives).

**Functional requirements:**
- **Real-time inline scoring:** Evaluate every payment authorization request and return one of three actions: `APPROVE`, `STEP_UP_3DS` (OTP/biometric challenge), or `BLOCK`.
- **Real-time velocity & behavioral features:** Compute live sliding-window signals (transactions in last 5 min, distinct cards per device in 1 hour, geo-impossible travel speed).
- **Hybrid decisioning (Rules + ML):** Combine human-written deterministic rules (instant reaction to zero-day attacks) with ML risk scores (subtle fraud patterns).
- **Shadow-mode rule deployment:** Test new rules and ML models silently on live traffic before turning on blocking.
- **Chargeback & analyst feedback loop:** Ingest card-network chargebacks (which arrive 30–90 days later) and fraud-ops labels to retrain models and tune thresholds.

**Non-functional requirements:**
- **Strict low latency:** `< 100 ms` p99 end-to-end scoring budget (checkout waits synchronously!).
- **High availability & safe degradation:** `99.99%` availability; if ML serving times out, degrade gracefully to fast rules without halting checkout.
- **Zero training-serving skew:** Exact features used at scoring time must be logged immutably for model retraining.

**Out of scope:** Payment card network rails (Visa/Mastercard settlement), KYC document OCR, and anti-money laundering (AML) batch regulatory filings.

---

## Step 2 (E): Back-of-the-Envelope Math

Size the hot path, online feature store RAM, and decision audit log cleanly:

- **Payment traffic:** 500 million transactions/day ≈ **5,800 TPS** average; Black Friday / flash-sale peak (8×) ≈ **50,000 TPS**.
- **100 ms p99 latency budget breakdown:**
  - Network + Gateway: `10 ms`
  - Online Feature Store (parallel Redis/ScyllaDB multi-get): `15 ms`
  - Rules Engine + ML Ensemble inference (parallel): `35 ms`
  - Policy decision + async Kafka audit emit: `10 ms`
  - Safety headroom: `30 ms`
- **Online Feature Store RAM:** 200 million active cards/users/devices × ~500 bytes of sliding-window counters & last-seen geo ≈ **100 GB RAM** (sharded across a 16-node Redis Cluster or ScyllaDB cluster).
- **Audit & Feature Snapshot Log:** 500M decisions/day × ~1.5 KB (inputs + feature vector + rule hits + ML score) ≈ **750 GB/day** (~270 TB/year in Iceberg/Parquet on S3).

**Math takeaway:** You cannot run SQL `COUNT(*)` over a transaction table at 50,000 TPS. You **must** pre-aggregate sliding windows in a streaming pipeline (Flink) and serve features from RAM in `< 15 ms`.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core Scoring, Rules & Feedback APIs

| Method & Endpoint | Request Body / Headers | Response | Purpose |
| :--- | :--- | :--- | :--- |
| `POST /v1/risk/score` | `{ tx_id, card_hash, user_id, device_id, amount_cents, ip, lat, lon }` | `200 { decision, risk_score, reason_codes[], latency_ms }` | Synchronous inline payment scoring (`< 100 ms`) |
| `POST /v1/rules` | `{ rule_name, expr, action, mode: "SHADOW" \| "LIVE" }` | `201 { rule_id, version }` | Deploy a new rule safely in shadow or live mode |
| `POST /v1/feedback/chargeback` | `{ tx_id, reason_code, reported_at, is_fraud }` | `202 { status: "INGESTED" }` | Record delayed bank chargeback label |
| `GET /v1/rules/{id}/shadow-metrics` | `?window=24h` | `200 { hit_rate, est_fp_rate, blocked_usd }` | Inspect shadow rule impact before promoting |

### High-Level Architecture

```mermaid
flowchart LR
    PG["Payment Gateway"] --> RO["Risk Orchestrator (< 100ms SLA)"]
    RO --> OFS[("Online Feature Store (Redis / ScyllaDB)")]
    RO --> RE["Rules Engine (Live + Shadow)"]
    RO --> ML["ML Model Ensemble (XGBoost + NN)"]
    RO --> K["Kafka (risk.decisions & tx.events)"]
    K --> FL["Apache Flink (Sliding Windows)"]
    FL --> OFS
    K --> DL[("Feature & Decision Lake (Iceberg/S3)")]
    CB["Chargebacks & Analyst Ops"] --> DL
    DL --> TR["Offline ML Training & Model Registry"]
    TR --> ML
```

**Two coupled loops:** The **Hot Path (top)** fetches pre-computed features from Redis/ScyllaDB in parallel, runs the **Rules Engine** and **ML Ensemble** concurrently, applies the decision policy, and returns `APPROVE / STEP_UP_3DS / BLOCK` in `< 100 ms`. The **Streaming & Learning Path (bottom)** updates sliding-window counters in sub-second via **Flink**, logs the exact point-in-time feature snapshot to the Data Lake, and joins delayed chargebacks to retrain tomorrow's models.

### UML Design

#### Fraud Scoring & Shadow Evaluation Class Diagram

```mermaid
classDiagram
    class RiskOrchestrator {
        -OnlineFeatureStore featureStore
        -RulesEngine rulesEngine
        -ModelEnsemble mlEnsemble
        -DecisionPolicy policy
        +score(tx) RiskDecision
    }
    class OnlineFeatureStore {
        +fetchFeatures(cardHash, deviceId, userId) FeatureVector
        +recordEvent(tx) void
    }
    class RulesEngine {
        -List~FraudRule~ liveRules
        -List~FraudRule~ shadowRules
        +evalLive(tx, fv) List~RuleHit~
        +evalShadowAsync(tx, fv) List~RuleHit~
    }
    class ModelEnsemble {
        -List~RiskModel~ models
        +predictWithTimeout(fv, timeoutMs) float
    }
    class DecisionPolicy {
        -float stepUpThreshold
        -float blockThreshold
        +decide(mlScore, ruleHits, amountCents) Action
    }
    RiskOrchestrator --> OnlineFeatureStore : 1. parallel fetch
    RiskOrchestrator --> RulesEngine : 2a. deterministic rules
    RiskOrchestrator --> ModelEnsemble : 2b. ML probability
    RiskOrchestrator --> DecisionPolicy : 3. final action
```

#### Critical Path Sequence Diagram (Sub-100ms Inline Scoring with Fallback)

```mermaid
sequenceDiagram
    participant PG as Payment Gateway
    participant RO as Risk Orchestrator
    participant FS as Online Feature Store (Redis)
    participant RE as Rules Engine
    participant ML as ML Ensemble (25ms Cap)
    participant K as Kafka Audit & Shadow

    PG->>RO: POST /v1/risk/score (tx_991, $450, card_h, dev_7)
    RO->>FS: MGET card_vel_5m, dev_cards_1h, last_geo
    FS-->>RO: FeatureVector (8 ms)
    par Concurrent Evaluation
        RO->>RE: Eval live rules (2 ms)
        RE-->>RO: [NONE]
    and
        RO->>ML: Predict(FeatureVector)
        alt Fast Inference (99.5%)
            ML-->>RO: score = 0.64 (22 ms)
        else Timeout > 25ms (0.5%)
            ML--xRO: Timeout -> fallback to heuristic tier
        end
    end
    RO->>RO: Policy(0.64 -> STEP_UP_3DS)
    RO-->>PG: 200 { decision: "STEP_UP_3DS", score: 0.64 } (Total: 38 ms)
    RO--)K: Async publish(tx_991, exact FeatureVector, shadow_hits)
```

### Detailed Database & Storage Schema Design

We split storage into two tiers: **PostgreSQL** for versioned rules, decision audit metadata, and chargeback labels, and **Redis / ScyllaDB** for sub-5 ms online feature lookups.

#### Entity-Relationship Diagram (Control Plane & Feedback Store)

```mermaid
erDiagram
    FRAUD_RULES ||--o{ RULE_EVALUATIONS : "triggers"
    RISK_DECISIONS ||--o{ RULE_EVALUATIONS : "records"
    RISK_DECISIONS ||--o| CHARGEBACK_LABELS : "labeled_by"

    FRAUD_RULES {
        bigint rule_id PK
        varchar rule_name UK
        text expression
        varchar action
        varchar mode
        int priority
        timestamptz updated_at
    }
    RISK_DECISIONS {
        bigint decision_id PK
        varchar tx_id UK
        varchar card_hash
        varchar device_id
        bigint amount_cents
        real ml_score
        varchar final_action
        jsonb feature_snapshot
        timestamptz scored_at
    }
    RULE_EVALUATIONS {
        bigint decision_id FK
        bigint rule_id FK
        varchar eval_mode
        boolean matched
    }
    CHARGEBACK_LABELS {
        varchar tx_id PK
        varchar reason_code
        boolean is_fraud
        timestamptz reported_at
    }
```

#### Control Plane & Feedback SQL DDL (PostgreSQL)

```sql
CREATE TABLE fraud_rules (
    rule_id     BIGINT       PRIMARY KEY,
    rule_name   VARCHAR(100) NOT NULL UNIQUE,
    expression  TEXT         NOT NULL, -- e.g., "txns_5m >= 5 AND amount_cents > 20000"
    action      VARCHAR(16)  NOT NULL CHECK (action IN ('STEP_UP_3DS', 'BLOCK')),
    mode        VARCHAR(16)  NOT NULL CHECK (mode IN ('SHADOW', 'LIVE', 'DISABLED')),
    priority    INT          NOT NULL DEFAULT 100,
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE risk_decisions (
    decision_id      BIGINT      PRIMARY KEY,
    tx_id            VARCHAR(64) NOT NULL UNIQUE,
    card_hash        VARCHAR(64) NOT NULL,
    device_id        VARCHAR(64) NOT NULL,
    amount_cents     BIGINT      NOT NULL CHECK (amount_cents > 0),
    ml_score         REAL        NOT NULL CHECK (ml_score >= 0.0 AND ml_score <= 1.0),
    final_action     VARCHAR(16) NOT NULL CHECK (final_action IN ('APPROVE', 'STEP_UP_3DS', 'BLOCK')),
    feature_snapshot JSONB       NOT NULL, -- Eliminates training-serving skew!
    scored_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_decisions_card_time ON risk_decisions (card_hash, scored_at DESC);

CREATE TABLE chargeback_labels (
    tx_id       VARCHAR(64) PRIMARY KEY REFERENCES risk_decisions(tx_id),
    reason_code VARCHAR(32) NOT NULL,
    is_fraud    BOOLEAN     NOT NULL,
    reported_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### Online Feature Store Schema (Redis Cluster / ScyllaDB)

| Feature Signal | Partition Key | Data Structure / Sort Key | TTL | Latency & Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Card Velocity (5m)** | `vel:card:{card_hash}` | Redis Sorted Set (`score=ts_ms, member=tx_id`) | `10 min` | `ZCOUNT [now-300s, now]` catches rapid card testing |
| **Distinct Cards / Device (1h)** | `dev:cards:{device_id}:{hour}` | Redis `SET` or `HyperLogLog` | `2 hours` | Detects stolen-card farms rotating 10+ cards on 1 phone |
| **Last-Seen Geo Location** | `geo:card:{card_hash}` | Redis `HASH { lat, lon, ts_sec }` | `24 hours` | Computes Haversine travel speed (`> 900 km/h` = impossible) |
| **User Historical Profile** | `prof:user:{user_id}` | ScyllaDB PK `user_id` | Persistent | Avg ticket size, account age, prior chargeback count |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Sub-100ms Inline Scoring & Graceful Degradation

Because checkout blocks on our API, tail latency is everything:
- **Parallelize everything:** Fetch all Redis/ScyllaDB keys in one batched pipelined `MGET` / async scatter-gather (`< 15 ms`), then run Rules and ML models in parallel.
- **Strict timeout & smart fallback:** Cap ML model serving at `25–35 ms`. If ML times out, **never crash checkout**! Apply a **tiered fallback policy**: fail-open (`APPROVE` if fast rules pass) for small orders (`< $50`), and fail-step-up (`STEP_UP_3DS`) for large orders (`>= $50`).

### 2. Online Feature Store: Sliding Windows & Impossible Travel

Batch hourly jobs are useless against card-testing bots that fire 30 stolen cards in 45 seconds.
- **Sliding-window velocity:** Use Redis Sorted Sets (or Flink hopping windows writing to ScyllaDB) to answer *"how many transactions hit this card in the exact last 5 minutes?"* in `< 2 ms`.
- **Geo-impossible travel:** Compare `(last_lat, last_lon, last_ts)` with current `(lat, lon, now)` via the Haversine formula. If the card was used in New York 10 minutes ago and London right now (`speed > 900 km/h`), fire an instant high-risk signal.
- **Eliminating training-serving skew:** Log the exact `feature_snapshot` served during live scoring into the data lake. Train models on those exact logged snapshots rather than re-computing historical SQL approximations that subtly differ from production!

### 3. Hybrid Rules Engine + ML Model Ensemble

| Layer | Strengths | Weaknesses | When to Use |
| :--- | :--- | :--- | :--- |
| **Deterministic Rules** | Deploy in 2 minutes, 100% explainable, stops zero-day attack scripts | Brittle; fraudsters probe thresholds easily | Velocity caps, sanctions lists, known stolen BINs |
| **ML Ensemble (GBDT + Deep NN)** | Spots complex non-linear interactions across 200+ features | Takes hours/days to retrain; harder to explain | Subtle behavioral drift, account takeover scoring |

**Decision Action Policy:** Rather than a crude binary `ALLOW / BLOCK`, use a **3-tier action spectrum**:
- `score < 0.30` and no hard rules → **`APPROVE`** (frictionless checkout).
- `0.30 <= score < 0.80` → **`STEP_UP_3DS`** (push 3-D Secure OTP/biometric; shifts fraud liability to the issuing bank while saving legitimate customers!).
- `score >= 0.80` or hard rule hit → **`BLOCK`**.

### 4. Shadow-Mode Rule Deployment & Chargeback Feedback Loop

Never push a brand-new fraud rule straight to `BLOCK`—one typo (`amount > 10` instead of `amount > 10000`) can block 90% of company revenue!
- **Shadow Mode:** Every new rule runs in `mode = SHADOW` for 24–72 hours. It evaluates live traffic and logs hypothetical hits without affecting the customer. Analysts inspect its trigger volume, blocked GMV, and overlap with known fraud before promoting to `LIVE`.
- **Delayed Chargebacks & Survivorship Bias:** Chargebacks arrive **30 to 90 days** after a purchase. Wait for a label maturity window before calling a transaction "clean." Even trickier: you never get chargebacks on transactions you **blocked**, creating blind spots (**survivorship bias**). Mitigate this by routing a tiny bounded slice (e.g., `1–2%` of borderline low-value blocks) to `STEP_UP_3DS` or manual analyst review to keep measuring true false-positive rates!

---

## Easy way to remember this

Think of an **airport security checkpoint with three lanes**. A lightning-fast **watch-list & passport stamp scanner** (Online Feature Store + Rules) teams up with a **behavioral profiler** (ML Ensemble) in under a blink: green lane (**Approve**), extra ID check (**Step-Up 3DS**), or stop at the gate (**Block**)—and new scanners always run silently in **Shadow Mode** before stopping real travelers.

---

## Hands-On Labs

Both labs run with Python 3's standard library only.

### Lab A: Online Sliding-Window Feature Store + Geo-Impossible Travel + Hybrid Scorer

```python
import math
from collections import defaultdict, deque


def haversine_km(lat1, lon1, lat2, lon2):
    r = 6371.0
    p1, p2 = math.radians(lat1), math.radians(lat2)
    dp = math.radians(lat2 - lat1)
    dl = math.radians(lon2 - lon1)
    a = math.sin(dp / 2) ** 2 + math.cos(p1) * math.cos(p2) * math.sin(dl / 2) ** 2
    return 2 * r * math.atan2(math.sqrt(a), math.sqrt(1 - a))


class OnlineFeatureStore:
    def __init__(self):
        self.card_txns = defaultdict(deque)    # card -> deque of ts_sec
        self.device_cards = defaultdict(deque) # device -> deque of (ts_sec, card)
        self.last_geo = {}                     # card -> (ts_sec, lat, lon)

    def extract_and_update(self, card, device, ts, lat, lon):
        # 1. Evict expired events outside sliding windows (5m card, 1h device)
        cq = self.card_txns[card]
        while cq and cq[0] < ts - 300:
            cq.popleft()
        dq = self.device_cards[device]
        while dq and dq[0][0] < ts - 3600:
            dq.popleft()

        # 2. Compute impossible travel speed (km/h)
        speed_kmh = 0.0
        if card in self.last_geo:
            prev_ts, plat, plon = self.last_geo[card]
            dt_hours = max((ts - prev_ts) / 3600.0, 1e-6)
            speed_kmh = haversine_km(plat, plon, lat, lon) / dt_hours

        # 3. Record current transaction into sliding windows
        cq.append(ts)
        dq.append((ts, card))
        self.last_geo[card] = (ts, lat, lon)

        return {
            "txns_5m": len(cq),
            "distinct_cards_device_1h": len({c for _, c in dq}),
            "travel_speed_kmh": round(speed_kmh, 1),
        }


def score_payment(store, tx):
    fv = store.extract_and_update(tx["card"], tx["device"], tx["ts"], tx["lat"], tx["lon"])
    # Simple logistic-style ML proxy combining amount + velocity features
    z = -2.2 + 0.45 * fv["txns_5m"] + 0.6 * (fv["distinct_cards_device_1h"] - 1) + (tx["amount"] / 1000.0)
    ml_score = round(1.0 / (1.0 + math.exp(-z)), 3)

    # Hard Rules + ML Decision Policy
    if fv["travel_speed_kmh"] > 900.0 or fv["distinct_cards_device_1h"] >= 4:
        return "BLOCK", ml_score, fv
    if ml_score >= 0.80:
        return "BLOCK", ml_score, fv
    if ml_score >= 0.35:
        return "STEP_UP_3DS", ml_score, fv
    return "APPROVE", ml_score, fv


fs = OnlineFeatureStore()
# Normal NYC coffee purchase
d1, s1, _ = score_payment(fs, {"card": "c1", "device": "d1", "ts": 1000, "lat": 40.71, "lon": -74.00, "amount": 15})
assert d1 == "APPROVE"

# Same card 10 minutes later in London -> Geo-impossible travel!
d2, s2, fv2 = score_payment(fs, {"card": "c1", "device": "d2", "ts": 1600, "lat": 51.50, "lon": -0.12, "amount": 50})
assert d2 == "BLOCK" and fv2["travel_speed_kmh"] > 900

# Medium-high amount + mild velocity -> STEP_UP_3DS
d3, s3, _ = score_payment(fs, {"card": "c2", "device": "d3", "ts": 2000, "lat": 37.77, "lon": -122.41, "amount": 1800})
assert d3 == "STEP_UP_3DS"
print("Lab A PASS: Velocity, impossible travel & 3-tier decisioning verified!", (d1, d2, d3))
```

### Lab B: Shadow-Mode Rule Rollout & Delayed Chargeback Feedback Loop

```python
class ShadowRuleEvaluator:
    def __init__(self):
        self.live_decisions = {}   # tx_id -> live_action
        self.shadow_hits = set()   # tx_ids flagged by candidate shadow rule
        self.chargebacks = set()   # delayed ground-truth fraud tx_ids

    def process_live(self, tx, candidate_rule_fn):
        # Live production only blocks obvious > $5000 txns
        live_action = "BLOCK" if tx["amount"] > 5000 else "APPROVE"
        self.live_decisions[tx["tx_id"]] = live_action
        # Shadow rule runs silently—NEVER alters live_action!
        if candidate_rule_fn(tx):
            self.shadow_hits.add(tx["tx_id"])
        return live_action

    def ingest_chargeback(self, tx_id):
        self.chargebacks.add(tx_id)

    def shadow_report(self):
        tp = len(self.shadow_hits & self.chargebacks)
        fp = len(self.shadow_hits - self.chargebacks)
        fn = len(self.chargebacks - self.shadow_hits)
        precision = tp / (tp + fp) if (tp + fp) else 0.0
        recall = tp / (tp + fn) if (tp + fn) else 0.0
        return {"tp": tp, "fp": fp, "precision": round(precision, 2), "recall": round(recall, 2)}


ev = ShadowRuleEvaluator()
# Candidate rule: flag new accounts (< 3 days) spending > $300
candidate = lambda tx: tx["acct_age_days"] < 3 and tx["amount"] > 300

stream = [
    {"tx_id": "t1", "acct_age_days": 1, "amount": 450},   # Fraud
    {"tx_id": "t2", "acct_age_days": 2, "amount": 600},   # Fraud
    {"tx_id": "t3", "acct_age_days": 1, "amount": 350},   # Legit new user (FP)
    {"tx_id": "t4", "acct_age_days": 90, "amount": 500},  # Legit veteran
    {"tx_id": "t5", "acct_age_days": 10, "amount": 200},  # Fraud missed by rule (FN)
]
for tx in stream:
    assert ev.process_live(tx, candidate) == "APPROVE"  # Shadow never blocks live!

# 45 days later, bank chargebacks arrive
for fraud_tx in ("t1", "t2", "t5"):
    ev.ingest_chargeback(fraud_tx)

rep = ev.shadow_report()
assert rep == {"tp": 2, "fp": 1, "precision": 0.67, "recall": 0.67}
print("Lab B PASS: Shadow-mode evaluation & delayed chargeback metrics verified!", rep)
```

### 3 quick variations to try

1. **ML Timeout Fail-Safe:** Add a simulated `ml_latency_ms` field to `score_payment`—when `ml_latency_ms > 25`, skip ML and return `STEP_UP_3DS` if `amount >= 100` else `APPROVE`.
2. **Card-Testing Burst Test:** Send 4 distinct cards from the same `device_id` within 60 seconds in Lab A and verify the 4th triggers `BLOCK`.
3. **Rule Promotion Gate:** Automatically promote the shadow rule in Lab B only when `precision >= 0.75` and `fp_rate < 0.02`.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do you prevent training-serving skew between your offline ML training pipeline and live scoring?**  
   Log the **exact serialized `feature_snapshot`** fetched from Redis/ScyllaDB at scoring time directly into Kafka and the Data Lake. Train offline models on those logged online vectors instead of trying to reconstruct historical sliding windows with SQL queries that drift in timezone, rounding, or window boundaries.

2. **How do you solve survivorship bias (you never see chargebacks for transactions you blocked)?**  
   You can't learn whether blocked transactions were actually legitimate unless you sample them. Route a tiny, dollar-capped exploration budget (e.g., `1%` of borderline blocks under \$100) through **`STEP_UP_3DS`** or human analyst review—passing 3DS gives a strong clean signal without exposing the business to huge losses.

3. **What if your entire Redis Online Feature Store goes down during Black Friday?**  
   Never fail-closed for 100% of traffic (that takes down your company's checkout!). Immediately degrade via a **Circuit Breaker**: run stateless rules + ML models using raw request payload features (`amount`, `ip_country`, `card_bin`, `email_domain`), auto-approve low-ticket orders, and route high-ticket orders to `STEP_UP_3DS`.

4. **How do you detect organized fraud rings that use different cards, IPs, and emails on every transaction?**  
   Single-entity counters miss rings. Feed async transaction events into a **near-real-time Graph Engine** (linking shared `device_fingerprint`, `shipping_address`, `phone_hash`, and `subnet`). Compute 2-hop graph features—like *"connected to 3 previously charged-back accounts"*—and push that pre-computed risk score back into the Online Feature Store.

5. **How do you handle a sudden card-testing botnet firing 10,000 requests/sec at your scoring API?**  
   Put an edge **Rate Limiter + Bot/Device Challenge** in front of the payment endpoint to shed obvious automated traffic before it even hits the ML fleet. Inside the scoring engine, use **IP/Merchant burst velocity rules** that short-circuit before invoking expensive neural network inference.

---

## 30-second chapter cheat sheet

- **Latency budget:** Score inline in **`< 100 ms` p99** via parallel Online Feature Store lookups (`< 15 ms`) + concurrent Rules & ML (`< 35 ms`).
- **Online Feature Store:** Use **Redis / ScyllaDB** updated by **Flink** for real-time sliding-window velocity (`txns/5m`, distinct cards/device) and Haversine impossible-travel checks.
- **Decision policy:** Combine fast **Deterministic Rules** + **ML Ensemble** into 3 actions: **`APPROVE`**, **`STEP_UP_3DS`**, and **`BLOCK`**.
- **Safe rollouts:** Always deploy new rules/models in **Shadow Mode** first to measure false positives without hurting real checkout conversion.
- **Feedback loop:** Log exact **point-in-time feature snapshots** at scoring time and join delayed (30–90 day) **chargeback labels** to retrain cleanly.

**Next chapter — Practice 46 — Design a Distributed Lock Manager & Consensus Coordination Service (ZooKeeper / etcd).**

---

## Technical References

- [Stripe Engineering: How Stripe Radar Fights Fraud with Machine Learning](https://stripe.com/guides/fraud-and-risk)
- [Feast Open-Source Feature Store Architecture (Online vs. Offline Stores)](https://docs.feast.dev/getting-started/architecture-and-components/overview)
- [Apache Flink: Event-Time Sliding Windows & Stateful Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/)
- [Uber Engineering: Michelangelo — Machine Learning Platform & Real-Time Feature Serving](https://www.uber.com/blog/michelangelo-machine-learning-platform/)
- [EMVCo 3-D Secure (3DS) Specification Overview](https://www.emvco.com/emv-technologies/3d-secure/)
