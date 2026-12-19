# Chapter 50 — A Global Payment Platform Suffered a Multi-System Outage

*Distributed Systems Through Production Failures · Part 10 — Advanced Enterprise and Fintech Failures*  
**Bhawani Shanker**

At 14:04 UTC on a Friday, packet loss hits availability zone `eu-west-1a` during the overlap of European market close and North American midday peak. Automated failover promotes the PostgreSQL standby in `eu-west-1b` after 42 seconds.

At 14:05 UTC, API gateways in `us-east-1` and `ap-southeast-1` hit 2-second upstream timeouts and fire three synchronous retries per request. Inbound traffic jumps 3.6×. An asynchronous read replica lagging by 14.8 seconds feeds stale risk entries into the fraud cache.

At 14:06 UTC, forty-seven alerts fire across six on-call rotations. Three engineers act in parallel without a shared plan: one flushes the Redis fleet, one raises database connection limits on the newly promoted primary and one initiates a global DNS shift to `us-east-1`.

Authorization success drops from 99.94% to 61.2%. Settlement queues stall. In four minutes, a single-zone network impairment becomes a global multi-system outage.

This fictional incident follows a global payment platform through a compound failure at peak volume. It examines incident command, triage order, load shedding and business continuity when technical and organizational defenses fail at the same time.

## 1. The global topology and its continuity contract

The platform authorizes live card and instant-transfer payments from three regional gateways while anchoring authoritative ledger writes to a single primary region (`eu-west-1`). Synchronous replication protects writes between `eu-west-1a` and `eu-west-1b`. An asynchronous disaster-recovery (DR) replica in `us-east-1` supports regional evacuation only after explicit lag verification.

```mermaid
flowchart TD
    E[Global DNS and edge router] --> G1[API gateway eu-west-1]
    E --> G2[API gateway us-east-1]
    E --> G3[API gateway ap-southeast-1]
    G1 --> A[Authorization and risk tier]
    G2 --> A
    G3 --> A
    A --> R[(Regional Redis risk cache)]
    A --> P[(Primary ledger eu-west-1a/1b)]
    P -->|Sync WAL| S[(Standby eu-west-1b)]
    P -->|Async WAL lag 14.8s| D[(DR replica us-east-1)]
    P --> O[Settlement outbox and workers]
    A --> X[Analytics and reporting exports]
```

### Continuity tiers and invariants

Under compound failure, availability and consistency compete. The platform defines four explicit service tiers before an incident ever begins.

| Tier | Workload | RPO target | RTO target | Overload policy |
|---|---|---:|---:|---|
| Tier 0 | Payment ledger single-writer integrity | 0 | 5 min | Never split-brain; reject unverified DR writes |
| Tier 1 | Live payment authorizations | 0 | 5 min | Protect via retry budgets and bounded fallback |
| Tier 2 | Batch settlement and clearing dispatch | 0 | 30 min | Pause during surge; resume from checkpoints |
| Tier 3 | Merchant analytics, exports, webhooks | Best effort | 4 hr | Shed first at edge and worker queues |

Two uncoordinated mitigations violated those tiers immediately. Flushing Redis forced every authorization to recompute risk scores directly against the freshly promoted primary. Initiating a cross-region DNS shift toward an asynchronous replica lagging by 14.8 seconds risked accepting split-brain ledger writes and violating Tier 0 `RPO = 0`.

## 2. Reconstruct the cascade and the command breakdown

### Incident timeline

| Time (UTC) | Observation | Decision / Action |
|---|---|---|
| 14:04 | Packet loss isolates `eu-west-1a`; primary stalls | Automated failover promotes `eu-west-1b` in 42 s |
| 14:05 | Regional gateways hit 2 s timeout; 3× retries amplify traffic 3.6× | Connection pools saturate on new primary |
| 14:06 | 47 alerts fire across DB, cache, gateway, settlement and SRE teams | Uncoordinated Redis flush, pool bump and DNS shift begin |
| 14:08 | Authorization success drops to 61.2%; p99 latency exceeds 8.4 s | Settlement workers pause on DB lock timeouts |
| 14:11 | Staff engineer declares SEV-1 and assumes Incident Commander (IC) | Freeze changes; abort DNS shift; assign Ops, Comms and Scribe |
| 14:14 | Comms posts first status update and starts regulatory clock | Ops enables Tier 3 load shedding and caps gateway retries to 10% |
| 14:18 | Primary DB CPU falls from 98% to 52%; connection wait drops to 0 | Roll back pool expansion; verify DR read-only lock held |
| 14:26 | Risk cache re-warmed under new cache epoch `v20261016-2` | Ramp Tier 1 traffic from 50% to 100% in two checked stages |
| 14:38 | Authorizations stabilize at 99.92%; ledger LSN audit confirms zero loss | Resume Tier 2 settlement workers ahead of 16:00 UTC cutoff |
| 15:12 | Tier 3 analytics re-enabled; clearing batch finishes on schedule | Close active incident; schedule blameless review within 48 hours |

### Operational channel and telemetry snapshot

At 14:09 UTC, the incident channel showed classic multi-team thrashing alongside saturated infrastructure metrics:

```text
14:07:12Z alerts    CRITICAL pagerduty_active=47 rotations_paged=6 auth_success_pct=61.2
14:07:19Z metrics   gateway_retry_multiplier=3.62 primary_db_cpu=98.4% pg_active_conns=1800/1800
14:07:24Z metrics   redis_hit_rate=11.3% (flushed 64s ago) dr_us_east_wal_lag_sec=14.8
14:07:41Z eng-cache "Flushed Redis in eu-west-1 to clear stale risk limits."
14:07:55Z eng-db    "Raised app pool max_conns from 400 to 1800 to stop pool timeouts."
14:08:09Z eng-edge  "Starting weighted DNS shift to us-east-1 because eu-west-1 is 5xx."
14:11:02Z ic-lead   "STOP ALL CHANGES. I am IC. Abort us-east-1 DNS shift immediately."
```

Each local fix appeared sensible inside one silo and destructive across the system. Raising connection limits from 400 to 1,800 increased PostgreSQL context switching and lock contention when the database was already CPU-bound.

### Business and regulatory impact

- **Failed peak authorizations**: Twenty-two minutes of degraded authorization capacity affected high-volume retail and marketplace checkouts across three continents.
- **Near-miss ledger split-brain**: Had `us-east-1` promoted and accepted writes while 14.8 seconds behind `eu-west-1b`, reconciling diverged balances would have required halting global payments for hours.
- **Regulatory notification clock**: Major operational outages at regulated payment platforms trigger mandatory incident notifications (such as EU DORA and card-scheme major-incident reporting) within tight initial windows, making timely, accurate Comms part of compliance rather than public relations.

## 3. Establish command and isolate coupled failures

The outage persisted after the 42-second failover because retries, cache misses and uncoordinated operator actions locked the platform into a metastable overload state.

```mermaid
flowchart TD
    A[AZ packet loss in eu-west-1a] --> B[42s failover to eu-west-1b]
    B --> C[Gateway 2s timeouts]
    C --> D[3x synchronous retries]
    D --> E[3.6x request amplification]
    F[Uncoordinated Redis flush] --> G[Cache miss storm on primary DB]
    H[Pool cap raised to 1800] --> I[DB CPU and lock saturation]
    E --> I
    G --> I
    I --> C
    I --> J[47 symptom alerts across 6 teams]
```

### Step 1 — Activate Incident Command (ICS) and freeze changes

A single Incident Commander takes authority over strategy and stops parallel ad-hoc changes. Separating roles keeps technical responders off status calls and prevents the IC from getting trapped inside one terminal.

| ICS role | Owns | Explicitly does NOT do |
|---|---|---|
| Incident Commander (IC) | Triage order, go/no-go on risky actions, role delegation | SSH into hosts or edit configs directly |
| Operations Lead (Ops) | Technical execution, change freeze enforcement, verification | Draft external customer updates |
| Communications Lead (Comms) | Status page, merchant/bank updates, exec briefs, regulatory clock | Direct database or routing changes |
| Scribe | Single timestamped timeline of actions, hypotheses and metrics | Approve mitigations |

### Step 2 — Triage by invariant, not by alert count

Forty-seven alerts do not represent forty-seven root causes. The IC groups every alert into trigger, amplifier or downstream victim and fixes amplifiers before touching victims.

| Observed symptom | Classification | Containment order |
|---|---|---|
| `eu-west-1a` packet loss | Root trigger | Already isolated by synchronous failover to `eu-west-1b` |
| 3.6× gateway retry storm | Primary amplifier | 1st — Cut retry budget to 10% and disable blind retries |
| Tier 3 analytics sharing primary DB | Secondary amplifier | 2nd — Shed 100% of Tier 3 traffic at gateway and workers |
| Pool expansion to 1,800 conns | Operator amplifier | 3rd — Revert pool cap to 400 to restore DB throughput |
| Cross-region DNS shift to lagging DR | Tier 0 invariant threat | Immediate abort — Confirm DR stays `read_only` |
| Cold Redis cache & settlement lag | Downstream victims | 4th — Re-warm cache by epoch, then resume settlement |

### Step 3 — Break the retry and saturation loop

Metastable congestion cannot clear by waiting; even after `eu-west-1b` is healthy, retry queues keep it pinned at 98% CPU. Ops drops Tier 3 traffic, clamps retry budgets to 10% of active requests, trips circuit breakers on non-essential fraud-enrichment calls with a bounded low-value fallback rule and restores connection pool caps to 400. Within four minutes, primary CPU falls to 52% and transaction latency recovers.

### Step 4 — Verify RPO and ledger integrity before ramping traffic

Before lifting load limits, the database lead checks replication positions and read-only enforcement on both regions to prove that Tier 0 `RPO = 0` still holds:

```sql
-- Run on newly promoted primary (eu-west-1b)
SELECT application_name,
       sync_state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes,
       EXTRACT(EPOCH FROM replay_lag) AS replay_lag_sec
FROM pg_stat_replication;

-- Run on async DR replica (us-east-1) to verify zero rogue writes
SELECT pg_is_in_recovery() AS strictly_read_only,
       current_setting('default_transaction_read_only') AS ro_guard,
       pg_last_xact_replay_timestamp() AS last_replayed_at;
```

The query output confirms two critical invariants: zero committed transactions were lost during the synchronous `eu-west-1a` to `eu-west-1b` promotion, and `us-east-1` remained in recovery (`pg_is_in_recovery() = true`) throughout the aborted DNS shift, recording zero diverged writes.

Next, Ops verifies outbox sequence continuity (`max(outbox_seq)` vs last acknowledged settlement cursor) so Tier 2 batch workers can resume cleanly without missing or duplicating ledger movements.

## 4. Stabilize, recover in stages, and communicate

The operations team applies an emergency gateway and continuity policy to lock down overload controls during recovery:

```yaml
traffic_control:
  retry_budget:
    max_retry_ratio: 0.10
    min_retry_concurrency: 5
    disable_sync_retries_on_status: [429, 503]
  priority_shedding:
    tier_0_ledger: admit_always
    tier_1_auth: admit_if_primary_cpu_below_80
    tier_2_settlement: pause_above_75_resume_from_checkpoint
    tier_3_analytics: shed_100_percent
  failover_guard:
    dr_us_east_read_only_lock: true
    require_ic_approval_for_rpo_gt_zero: true
```

Recovery then proceeds in strict tier order rather than flipping everything back on at once:

1. **Tier 0**: Verify single-writer ledger authority in `eu-west-1b` and confirm `us-east-1` read-only lock.
2. **Cache epoch reset**: Bump the Redis key prefix (`v20261016-2`) so no stale pre-failover risk entry can be served, and rate-limit cache population so re-warming does not re-spike the database.
3. **Tier 1**: Ramp authorization admission to 50%, verify p99 latency under 180 ms and error rate under 0.1%, then ramp to 100%.
4. **Tier 2**: Restart settlement workers using deterministic chunked checkpoints (Chapter 49) and verify projected completion against the 16:00 UTC clearing cutoff.
5. **Tier 3**: Re-enable analytics and reporting exports only after Tier 1 and Tier 2 hold steady for 15 minutes.

Throughout recovery, Comms publishes factual updates on a fixed cadence rather than waiting for full root-cause certainty:

| Audience | Cadence | Required content |
|---|---|---|
| Merchants & status page | Every 15 min | Affected flows, protected invariants (no lost funds), next update time |
| Sponsor banks & card networks | At declaration & recovery | Settlement cutoff impact, expected file arrival window |
| Executive & legal counsel | At declaration & +30 min | Customer impact scope, regulatory reporting clock status |
| Internal incident channel | On every tier transition | Verified metrics before lifting each load-shedding gate |

## 5. Permanent architectural and operational controls

```mermaid
flowchart TD
    A[SLO burn and Tier 0 invariant alerts] --> B[ICS activation: IC, Ops, Comms, Scribe]
    B --> C[Automatic Tier 3 shedding and 10% retry budget]
    C --> D[Hard DR read-only gate enforcing RPO = 0]
    D --> E[Staged recovery: Tier 0 -> Tier 1 -> Tier 2 -> Tier 3]
    E --> F[Blameless review and compound-failure game days]
```

### Control 1 — Symptom-suppressed, SLO-based alerting

Replace 47 overlapping pod, cache and pool alarms with grouped SLO burn-rate pages tied to customer impact and Tier 0 invariants. Route secondary component metrics to the incident dashboard rather than paging six teams into conflicting fixes.

### Control 2 — Adaptive retry budgets and tiered load shedding

Enforce retry budgets (at most 10% additional traffic) with jittered backoff at every hop, never multiplicative `3 × 3` retries across layers. Tag every RPC with a priority tier (`0` through `3`) so gateways and connection pools shed Tier 3 work automatically before Tier 1 authorizations feel backpressure.

### Control 3 — Hard RPO/RTO failover gates

Keep asynchronous cross-region DR standbys strictly read-only at the database and routing layers. Require explicit IC approval and measured WAL lag inspection before any promotion that risks `RPO > 0`. Automate safe in-region synchronous failover; gate unsafe cross-region failover.

### Control 4 — Rehearsed ICS rotations and communication playbooks

Maintain dedicated on-call rotations for Incident Commander and Communications Lead separate from domain engineers. Pre-draft status-page templates, partner advisories and regulatory notification checklists so Comms starts immediately at SEV-1 declaration.

### Control 5 — Blameless post-incident review and compound game days

Run a blameless post-incident review within 48 hours focused on system triggers, missing guardrails and coordination friction rather than individual fault. Validate every action item in quarterly compound-failure game days that combine an AZ impairment, a cold cache and peak synthetic load—not sanitized single-node failover demos.

## 6. Hands-on lab A — Simulate retry storms vs tiered load shedding

Save this script as `cascade_control.py` and run it with Python 3. It simulates a 16-tick payment workload experiencing a 3-tick primary database degradation (ticks 3–5). In Scenario 1, unbounded 3× retries and unprioritized Tier 3 analytics trap the recovered database in metastable overload. In Scenario 2, shedding Tier 3 traffic and enforcing a 10% retry budget lets Tier 1 authorizations recover immediately.

```python
def simulate(shed_tier3: bool, retry_budget: float, max_retries_per_req: int):
    # Each tick: 70 Tier-1 auths + 40 Tier-3 analytics; healthy DB capacity = 120 req/tick
    tier1_base = 70
    tier3_base = 40
    retry_queue = 0
    results = []

    for tick in range(1, 17):
        db_capacity = 45 if 3 <= tick <= 5 else 120
        stressed = db_capacity < 100 or retry_queue > 20

        tier3_in = 0 if (shed_tier3 and stressed) else tier3_base
        if retry_budget is not None:
            allowed_retries = min(retry_queue, int((tier1_base + tier3_in) * retry_budget))
        else:
            allowed_retries = retry_queue

        dropped_retries = retry_queue - allowed_retries
        total_demand = tier1_base + tier3_in + allowed_retries

        # Under severe overload (>180 demand), lock contention cuts effective DB capacity
        effective_cap = int(db_capacity * 0.65) if total_demand > 180 else db_capacity

        if shed_tier3:
            # Strict priority: Tier 1 first, then retries, then Tier 3
            t1_ok = min(tier1_base, effective_cap)
            rem = effective_cap - t1_ok
            ret_ok = min(allowed_retries, rem)
            rem -= ret_ok
            t3_ok = min(tier3_in, rem)
        else:
            # Proportional contention across all requests
            ratio = min(1.0, effective_cap / max(1, total_demand))
            t1_ok = int(tier1_base * ratio)
            ret_ok = int(allowed_retries * ratio)
            t3_ok = int(tier3_in * ratio)

        t1_failed = tier1_base - t1_ok
        t3_failed = tier3_in - t3_ok
        ret_failed = allowed_retries - ret_ok

        # Failed requests schedule retries for the next tick
        new_retries = (t1_failed + t3_failed) * max_retries_per_req + ret_failed
        retry_queue = min(600, new_retries) if retry_budget is None else min(100, t1_failed)
        results.append((tick, t1_ok, tier1_base, total_demand, effective_cap, dropped_retries))
    return results


uncontrolled = simulate(shed_tier3=False, retry_budget=None, max_retries_per_req=3)
controlled = simulate(shed_tier3=True, retry_budget=0.10, max_retries_per_req=1)

# After DB heals (ticks 7..16), uncontrolled remains trapped in metastable congestion
post_uncontrolled_t1 = sum(r[1] for r in uncontrolled[6:])
post_controlled_t1 = sum(r[1] for r in controlled[6:])
post_expected_t1 = 70 * 10

assert post_uncontrolled_t1 < post_expected_t1 * 0.50
assert post_controlled_t1 == post_expected_t1
print("post-recovery Tier-1 ok (uncontrolled):", post_uncontrolled_t1, "/", post_expected_t1)
print("post-recovery Tier-1 ok (controlled):  ", post_controlled_t1, "/", post_expected_t1)
print("PASS")
```

### Interpret the output

In the uncontrolled run, a 3-tick database dip triggers 3× retries that push demand above 180 requests per tick, triggering lock-contention collapse (`effective_cap` drops to 65%) that keeps the database overloaded long after tick 5 ends. Under priority shedding and a 10% retry budget, Tier 1 authorizations recover to 700/700 (100%) immediately after the impairment clears.

### Try three variations

1. Keep `shed_tier3=True` but disable the retry budget (`retry_budget=None`, `max_retries_per_req=3`). Does Tier 1 alone still trigger metastable overload?
2. Reduce healthy `db_capacity` from 120 to 90 so normal headroom is thinner, and observe how quickly contention triggers without shedding.
3. Add a 2-tick cache-flush penalty at tick 6 that temporarily cuts `db_capacity` to 70, illustrating why flushing Redis during recovery prolongs the outage.

## 7. Hands-on lab B — Enforce RPO/RTO failover gates and recovery order

During a regional outage, rushing failover to a lagging DR replica or restoring services out of tier order can turn an availability incident into data corruption. Save this script as `continuity_gate.py` and run it with Python 3.

```python
from dataclasses import dataclass


@dataclass
class Replica:
    name: str
    region: str
    sync_mode: str
    wal_lag_sec: float
    estimated_rto_sec: int
    read_only_locked: bool


def evaluate_failover(candidate: Replica, max_rpo_sec: float, max_rto_sec: int, ic_override: bool):
    if candidate.wal_lag_sec > max_rpo_sec and not ic_override:
        return "BLOCKED_RPO_VIOLATION"
    if candidate.estimated_rto_sec > max_rto_sec:
        return "BLOCKED_RTO_EXCEEDED"
    if not candidate.read_only_locked:
        return "BLOCKED_UNLOCKED_SPLIT_BRAIN_RISK"
    return "APPROVED"


def verify_recovery_sequence(steps: list[str]) -> bool:
    required_order = ["tier_0_ledger", "tier_1_auth", "tier_2_settlement", "tier_3_analytics"]
    return steps == required_order


in_region_standby = Replica("eu-west-1b", "eu-west-1", "sync", 0.0, 42, True)
async_dr_replica = Replica("us-east-1a", "us-east-1", "async", 14.8, 180, True)
unlocked_dr = Replica("us-east-1b", "us-east-1", "async", 0.0, 180, False)

assert evaluate_failover(in_region_standby, max_rpo_sec=0.0, max_rto_sec=300, ic_override=False) == "APPROVED"
assert evaluate_failover(async_dr_replica, max_rpo_sec=0.0, max_rto_sec=300, ic_override=False) == "BLOCKED_RPO_VIOLATION"
assert evaluate_failover(async_dr_replica, max_rpo_sec=0.0, max_rto_sec=300, ic_override=True) == "APPROVED"
assert evaluate_failover(unlocked_dr, max_rpo_sec=0.0, max_rto_sec=300, ic_override=False) == "BLOCKED_UNLOCKED_SPLIT_BRAIN_RISK"

assert verify_recovery_sequence(["tier_0_ledger", "tier_1_auth", "tier_2_settlement", "tier_3_analytics"])
assert not verify_recovery_sequence(["tier_1_auth", "tier_0_ledger", "tier_2_settlement", "tier_3_analytics"])
print("PASS")
```

The continuity gate blocks automatic failover to `us-east-1a` because 14.8 seconds of WAL lag violates `RPO = 0`, while approving the synchronous in-region standby in `eu-west-1b`. It also rejects any target that lacks a read-only lock against premature split-brain writes.

Extend `evaluate_failover` to check whether the old primary’s fencing lease has expired before returning `APPROVED`, modeling how STONITH or epoch fencing prevents dual primaries during network partitions.

## 8. Five interview questions and model answers

### 1. Forty-seven alerts fire across six teams and engineers are making conflicting changes. What do you do first?

I would declare an incident, establish Incident Command with explicit IC, Operations, Communications and Scribe roles, and issue an immediate change freeze. Then I would triage by customer-facing invariants and amplifiers rather than alert volume, stopping any action—such as an unverified cross-region failover—that threatens ledger integrity.

### 2. Why did the outage continue even after the 42-second primary failover succeeded?

The brief failover triggered timeouts that set off 3× synchronous retries, a Redis flush and a connection-pool expansion. Together they pushed the newly promoted primary into metastable congestion where retry traffic and lock contention consumed capacity faster than requests could finish. I would break the loop first with retry budgets, Tier 3 load shedding and bounded pools.

### 3. Your primary region is degraded and the async DR replica in another region lags by 15 seconds. Should you fail over immediately?

Not automatically. For a payment ledger with `RPO = 0`, promoting a lagging async replica risks losing committed transactions or creating split-brain writes if the old primary accepts traffic. I would exhaust in-region synchronous recovery and load shedding first, and escalate an explicit `RPO > 0` business decision to the IC and executive sponsor only if the primary region is unrecoverable.

### 4. Why should the Incident Commander avoid debugging production terminals directly?

Debugging pulls the IC into tunnel vision on one subsystem while the rest of the outage evolves unchecked. I would delegate technical execution to the Operations Lead and domain engineers so the IC stays focused on triage order, risk boundaries, communication cadence and cross-team coordination.

### 5. What makes a post-incident review actually improve resilience for the next outage?

A blameless review maps the exact timeline of technical triggers and organizational friction without punishing operators for reasonable local decisions. I would convert findings into concrete architectural controls—such as retry budgets, read-only DR gates and priority shedding—and verify them in compound-failure game days rather than leaving them as unverified wiki pages.

## 9. Closing the incident and the book

At the next quarterly game day during Friday load testing, the platform injects packet loss into `eu-west-1a` and flushes a regional cache cluster simultaneously. The alert router pages one Incident Commander instead of six rotations. Tier 3 analytics sheds within ten seconds, retry budgets hold traffic flat, `us-east-1` stays locked read-only and authorizations recover in under a minute without a single lost ledger entry.

Across fifty chapters—from database locks, replication lag, microservice cascades, Kafka consumer stalls and cache stampedes to Kubernetes evictions, DNS misconfigurations, alert fatigue, reconciliation breaks, migrations and multi-system outages—one pattern repeats. Distributed systems rarely fail because of a single dramatic bug. They fail at the seams between assumptions: between a local transaction and an external bank, between a cached view and its source of truth, between one service’s retry loop and another’s capacity limit, and between automated failover and human coordination.

The craft of operating reliable systems is the same at every layer. State the invariant that must never break. Separate observed evidence from assumption. Contain the blast radius before hunting for elegance. Measure recovery with control totals and real boundaries rather than green progress bars. Then turn every hard-won lesson into a guardrail and a drill.

Reliability is never the absence of failure. It is the repeatable discipline of bounding failure, protecting what matters most and bringing both the system and the team back to a known good state.

## Technical references

- [Google SRE Book — Managing Incidents (Incident Command System)](https://sre.google/sre-book/managing-incidents/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book — Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [AWS Builders’ Library — Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [AWS Builders’ Library — Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- [PostgreSQL 17 — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/17/warm-standby.html)
