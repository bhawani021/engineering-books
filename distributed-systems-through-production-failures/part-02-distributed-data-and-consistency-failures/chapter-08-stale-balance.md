# Chapter 8 — Customer Sees an Outdated Account Balance

*Distributed Systems Through Production Failures · Part 2 — Distributed Data and Consistency Failures*  
**Bhawani Shanker**

A customer adds ₹5,000 to a wallet. The confirmation screen shows ₹6,200. The home screen shows ₹1,200. Pulling down to refresh brings back ₹6,200. A second refresh drops it to ₹1,200 again.

The support engineer searches the ledger for a reversal. There is none. The transaction history contains exactly one credit. Every API request returned HTTP 200 in under 50 milliseconds.

“Can we tell which balance the customer saw first?”

The answer is in the request trace. The wallet balance never moved backward on the primary. The customer moved between different versions of the database.

This fictional incident uses PostgreSQL 17 physical replication. It separates three questions that are frequently confused during a payment incident. Did the write commit? Can this reader see it? Is the balance safe to use for a new financial decision?

## 1. The read path behind a single screen

A wallet service owns a ledger and a balance summary. Each posting changes the journal and summary in one transaction. The summary contains an integer version per wallet. Every committed mutation of that wallet increments the version, including a correction that leaves the displayed amount unchanged.

The confirmation page uses the committed result returned by the posting service. Subsequent balance requests pass through a load balancer that chooses one of two read replicas. A reporting job shares the second replica.

```mermaid
flowchart TD
    C[Wallet application] --> W[Posting service]
    W --> P[(Primary)]
    W -->|Committed amount and version| C
    C --> H[Home screen API]
    H --> R[Read load balancer]
    R --> A[(Replica A)]
    R --> B[(Replica B)]
    P -->|WAL| A
    P -->|WAL| B
    J[Reporting workload] --> B
```

The storage design supports a high volume of inexpensive reads. The load balancer tests that a connection succeeds and a simple query returns a row. It never asks whether the selected replica has applied the change the customer just made.

| Source | Wallet version | Balance | Observation |
|---|---:|---:|---|
| Primary | 418 | ₹6,200 | Top-up committed |
| Replica A | 418 | ₹6,200 | Top-up visible |
| Replica B | 417 | ₹1,200 | Still replaying earlier changes |

The version matters more than the amount. A later debit can lower a correct balance. A broken client that always displays the highest amount it has seen would conceal legitimate purchases. The correct order is the order of committed wallet versions.

### Which promise did the product make?

The product team expected a successful top-up to remain visible throughout the customer’s session. The database team had agreed that dashboard reads could be eventually consistent. Each expectation was reasonable in isolation. The two teams had never defined what should happen when a confirmation immediately precedes a dashboard read.

## 2. Reconstruct one customer session

A daily export begins on replica B at the same time as a large posting batch. Storage queue depth rises on B and replay progress falls behind incoming WAL. The daily export and the replay slowdown overlap. The team needs more than their shared start time to establish the cause.

| Time (UTC) | Request or observation | Result |
|---|---|---|
| 09:14:20.000 | Wallet W-26 starts at version 417 | ₹1,200 |
| 09:14:20.110 | Top-up commits on the primary | Version 418 |
| 09:14:20.145 | Confirmation displayed | ₹6,200 |
| 09:14:20.230 | Home API reads B | Version 417 |
| 09:14:20.720 | First manual refresh reads A | Version 418 |
| 09:14:21.150 | Second refresh reads B | Version 417 |
| 09:14:25.410 | Replica B applies the top-up | Version 418 |
| 09:15:10 | Support identifies similar complaints | Incident review begins |

The database disagreement for this customer lasts slightly more than five seconds. The customer’s concern lasts far longer. They submitted a second top-up before contacting support. Whether the second instruction is legitimate requires checking the payment identities from Chapter 6.

### Measure the impact that matters

The platform records 80,000 successful balance requests during the affected interval. Of those, 4,000 carry a known minimum wallet version from an earlier interaction. A trace review finds 240 responses below that minimum.

Across all balance requests the observed violation count is 0.3%. Among the requests for which the team can evaluate the promise it is 6%. The remaining 76,000 requests lack evidence either way. Reporting 99.7% consistency would silently count every unmeasured request as good.

Track the proportion of requests with a usable minimum version, the fraction that violate it, the fallback rate and the time between a committed posting and visibility on each read path. Support can then distinguish a short replay delay from a lasting inconsistency.

## 3. Rule out four other causes

The symptom “I see the old balance” can begin outside the database. Investigate one wallet through the complete path before changing replication settings.

### Step 1 — Verify the write and the definition of balance

Compare the operation ID against the authoritative journal. Check whether the confirmation reported a pending authorization, a booked balance or an available balance after holds. A pending ₹5,000 deposit can legitimately appear in transaction history without changing spendable funds.

In this incident the confirmation and home page both refer to available funds. The ledger and summary share one transaction. There are no holds, reversals or other wallet movements during the interval.

```sql
SELECT wallet_id, available_minor, version, currency
FROM wallet_balance
WHERE wallet_id = $1;
```

Run approved, bounded diagnostic reads through a fresh transaction on each relevant server. Capture server identity alongside the returned version. Avoid recording raw account identifiers in broadly accessible metrics.

### Step 2 — Compare response generation with response display

A client can send two overlapping refreshes. An earlier request can finish later and overwrite a fresher value on the screen. In that case the server may have served valid reads at the times they started. Compare request start, response completion and the sequence in which the application applied results.

```text
trace=home-1 node=B required=418 served=417 cache=miss
trace=home-2 node=A required=418 served=418 cache=miss
trace=home-3 node=B required=418 served=417 cache=miss
```

The first home request started after the confirmation. It already returned an old version at the server. Fixing the client’s response ordering is useful but cannot explain away that first failure.

### Step 3 — Check every cache and projection

Compare the value returned by the API with a direct read on the selected backend. Include browser state, gateway caches, service caches and materialized views. A freshly replicated database can sit behind a stale account-summary cache.

A cache miss at the gateway tells you nothing about a second cache inside the service. In a trace, record the source of the response and the version the source supplied. A cache entry with no version cannot prove that it meets a versioned read contract.

### Step 4 — Inspect snapshot age

A long-running Repeatable Read transaction can continue to observe an older snapshot after its server has applied newer data. A service that leaves an open transaction attached to a pooled connection can therefore produce stale reads on a healthy primary.

Check transaction start times and isolation settings. Repeat the lookup in a fresh transaction. A comparison of two different nodes using two long-lived snapshots can mislead an otherwise careful investigation.

## 4. Locate the delay in physical replication

PostgreSQL records changes in WAL. A standby must receive the relevant records and replay them before a fresh snapshot can see the committed version. Durability and visibility are different milestones.

```mermaid
sequenceDiagram
    participant P as Primary
    participant A as Replica A
    participant B as Replica B
    participant H as Home API
    P->>P: Commit wallet version 418
    P->>A: Send WAL
    P->>B: Send WAL
    B->>B: Flush WAL to disk
    A->>A: Replay through commit
    H->>B: Read wallet
    B-->>H: Version 417
    H->>A: Read wallet
    A-->>H: Version 418
    B->>B: Replay through commit
```

### Compare sender feedback

On the primary, inspect the directly attached standbys. Record the sample time and whether feedback is current.

```sql
SELECT clock_timestamp() AS sampled_at, application_name,
       state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn,
       pg_wal_lsn_diff(sent_lsn, write_lsn) AS sent_to_write_bytes,
       pg_wal_lsn_diff(flush_lsn, replay_lsn) AS flush_to_apply_bytes,
       replay_lag
FROM pg_stat_replication
ORDER BY application_name;
```

The positions reflect the last feedback received. A growing gap between sending and remote writing suggests examining the network, receiver and feedback path. A large flush-to-apply gap suggests inspecting recovery progress and resource contention. Sampling delays and disconnections can obscure both.

On B itself, compare its local positions and check whether recovery has been deliberately paused.

```sql
SELECT pg_is_in_recovery() AS recovering,
       pg_last_wal_receive_lsn() AS received,
       pg_last_wal_replay_lsn() AS replayed,
       pg_last_xact_replay_timestamp() AS last_transaction;

-- Run on a confirmed standby.
SELECT pg_get_wal_replay_pause_state();
```

The last replayed transaction timestamp reflects activity from the source. If the primary was idle all night, an old value can be normal. A received position equal to the replay position only says that the standby has applied the observed stream to that point. Confirm it is still connected and receiving new WAL.

### Estimate the time to catch up

Suppose B has 240 MiB of locally durable WAL awaiting replay. Incoming WAL continues at 18 MiB per second. After reducing reporting activity, B replays 30 MiB per second.

The backlog shrinks by 12 MiB per second. The estimated catch-up time is 20 seconds. Dividing 240 by 30 would predict eight seconds because it assumes no incoming work. If replay falls to 18 MiB per second, the standby can remain permanently behind even while it makes progress.

This estimate concerns WAL volume. It says little about the number of wallet changes affected or the exact location of W-26’s commit. Compare several samples and watch the slope.

### Establish why B fell behind

In the incident, B’s receive position advances normally while its replay position slows. The storage queue rises during the export. Recovery is running, and the logs show no intentional pause. Pausing the export reduces device read pressure and restores replay throughput. The team reproduces the effect on a representative copy before assigning the export a separate resource budget.

Hot standby query conflicts can also delay recovery or cause query cancellation. Inspect recovery conflict statistics and logs. An increase in cancellations describes a different mechanism from general storage contention. Changing standby delay settings without identifying the cause can trade report reliability for a larger freshness problem.

## 5. Choose a consistency contract per operation

### Eventual consistency

A monthly analytics widget can often display the last completed reporting snapshot. State its cutoff so a reader can interpret it. If no new writes occur and replication continues successfully, the copies converge. Eventual convergence alone provides no maximum waiting time.

### Read your writes

After a customer observes a successful posting at version 418, subsequent reads in the promised scope must return at least version 418. The application can carry that minimum version in server-side session state or a protected token bound to the authenticated user and wallet.

This guarantee does not promise visibility of all other people’s later writes. If a second device has already posted version 419, a read of 418 can satisfy the first device’s read-your-writes requirement and still be behind the newest state.

### Monotonic reads

Suppose the customer sees version 422 produced by another channel. The next refresh should not fall back to version 418. Raise the session floor to the highest committed version the customer has observed. Concurrent responses can arrive out of order, so the display layer must also refuse an older version after a newer one.

### Authoritative decisions

When the customer attempts to spend ₹6,000, a previous screen response cannot authorize the debit. Another transaction may have changed the available balance since that read. Enforce the spending rule atomically at the owner of the balance.

```sql
UPDATE wallet_balance
SET available_minor = available_minor - $2,
    version = version + 1
WHERE wallet_id = $1 AND $2 > 0
  AND available_minor >= $2
RETURNING available_minor, version;
```

The example omits the journal and operation claim. A real posting includes them in the same transaction. A zero-row result needs explicit handling for a missing account or insufficient funds. An unknown commit outcome requires the reconciliation process from Chapter 5.

## 6. Restore service and protect the primary

Remove B from freshness-sensitive routing once traces show it serving old versions. Continue approved historical reads if they cannot interfere with recovery. Pause the competing report, monitor replay and verify a known posting through a new connection.

Before directing every balance read to the primary, estimate the additional load. If the API normally handles 6,000 reads per second and the primary has measured headroom for 800, an all-primary fallback could turn a stale screen into a write outage.

| Request class | Temporary behavior |
|---|---|
| New financial decision | Retain the authoritative posting path |
| Recent successful top-up | Return a version-qualified value or a pending status |
| Passive home refresh | Use a healthy eligible replica within budget |
| Historical report | Defer or display a clearly dated snapshot |

When a fresh balance is unavailable, preserve the last verified value with its timestamp where the product permits. Explicitly indicate that an update is pending. Never display a fabricated zero or silently downgrade the consistency guarantee.

### Reintroduce B gradually

Wait for several samples showing current feedback, sufficient replay throughput and successful version-qualified probes. Route a small share of eligible reads to B. Compare served versions and primary fallback rate across both normal traffic and another reporting interval.

A single probe at the end of a quiet minute establishes that one request succeeded. It says little about the next posting burst.

## 7. Route using evidence of freshness

```mermaid
flowchart TD
    A[Read wallet with version floor] --> B[Select eligible replica]
    B --> C{Returned version meets floor?}
    C -->|Yes| D[Return value and raise floor]
    C -->|No| E{Time and fallback capacity remain?}
    E -->|Yes| F[Read owner in fresh transaction]
    F --> G{Version meets floor?}
    G -->|Yes| D
    G -->|No| H[Report pending and investigate]
    E -->|No| H
```

A wallet version is useful because it follows the business object. A cache, a replicated database and a projection can all report the version they actually incorporated. For a composite dashboard tracking multiple wallets, a single maximum across account versions is meaningless. Carry a floor for each relevant object or use a deliberately coordinated snapshot.

### An alternative using WAL positions

A PostgreSQL-specific design can capture a conservative WAL position on the same primary after a durable commit and wait for an eligible standby to replay through that position before starting a fresh read. Using a position fetched before COMMIT can omit the commit record. A later sample may include unrelated writes and make the reader wait longer than necessary.

```mermaid
flowchart TD
    A[Commit on established primary] --> B[Capture durable WAL position]
    B --> C[Attach cluster history and position]
    C --> D{Compatible standby history?}
    D -->|No| E[Resolve against current owner]
    D -->|Yes| F{Replay reached required position?}
    F -->|No| G[Wait within a bounded budget]
    G --> H{Budget remaining?}
    H -->|Yes| F
    H -->|No| E
    F -->|Yes| I[Start fresh snapshot on same standby]
```

Compare positions only on verified compatible histories. A failover that loses acknowledged work can leave an old token impossible to satisfy. Do not reset that token to zero and silently accept an earlier state. Reconcile the original operation.

Synchronous replication with `remote_apply` can delay acknowledgement until the required standby has replayed a commit. A different replica may still lag. A stale service cache may still answer. Route according to the actual guarantee and account for the additional write latency and availability cost.

## 8. Hands-on lab A — Make a balance move backward

Save this program as `wallet_reads.py` and run it with Python 3. The model uses a fixed timeline. A later legitimate purchase reduces the amount while increasing the version.

```python
history = {417: 1200, 418: 6200, 419: 5400}
# Each row is (selected replica version, current primary version).
reads = [(417, 418), (418, 418), (417, 418), (419, 419), (418, 419)]

def session(policy):
    floor = 418
    versions = []
    fallbacks = 0
    for replica, primary in reads:
        required = {"eventual": 0, "own": 418, "monotonic": floor}[policy]
        served = replica
        if served < required:
            served = primary
            fallbacks += 1
        assert served >= required
        versions.append(served)
        floor = max(floor, served)
    print(policy, versions, [history[v] for v in versions], fallbacks)
    return versions

assert session("eventual") == [417, 418, 417, 419, 418]
assert session("own") == [418, 418, 418, 419, 418]
assert session("monotonic") == [418, 418, 418, 419, 419]
print("PASS")
```

The read-your-writes policy meets the original floor throughout the exercise. It still returns an older version after the customer sees 419. The monotonic policy preserves the newly observed version and therefore shows ₹5,400 at the end. A highest-balance rule would incorrectly show ₹6,200.

This toy primary always satisfies the floor. Add a case where a failover leaves the primary at 417. The assertion should fail. Replace the assertion with an explicit unresolved result in a production design.

## 9. Hands-on lab B — Bound the fallback

The next program models one second of traffic. Each recent writer needs a fresh read. The primary can absorb only a limited number of additional requests. Save as `fallback_budget.py` and run with Python 3.

```python
from collections import Counter

def route(total, sensitive, stale_sensitive, budget):
    assert 0 <= stale_sensitive <= sensitive <= total
    result = Counter()
    for request in range(total):
        needs_floor = request < sensitive
        replica_behind = request < stale_sensitive
        if needs_floor and replica_behind:
            if budget > 0:
                budget -= 1
                result["owner"] += 1
            else:
                result["pending"] += 1
        else:
            result["replica"] += 1
    assert sum(result.values()) == total
    return result

normal = route(6000, 600, 90, 800)
burst = route(6000, 1800, 1200, 800)
assert normal == {"owner": 90, "replica": 5910}
assert burst == {"owner": 800, "pending": 400, "replica": 4800}
print(normal, burst)
print("PASS")
```

The budget is shared across the modeled fleet. An allowance of 800 per instance across ten instances would offer 8,000 fallback requests per second. Capacity planning must include deployment overlap and scaling. A count budget also needs a concurrency limit because slow operations can accumulate across seconds.

### Try three variations

1. Generate two overlapping responses for versions 418 and 419. Deliver 419 first. Verify that the interface retains 419 even when the older response arrives last.
2. Add an account-specific floor for a second wallet at version 7. Demonstrate why applying wallet W-26’s version 419 to every account would cause unnecessary fallback.
3. Simulate a replica that applies 30 MiB per second while receiving 35 MiB per second. Calculate the additional backlog after two minutes. Decide when the service should stop sending fresh reads there.

## 10. Five interview questions and model answers

### 1. A customer sees an old balance after a successful top-up. What do you inspect first?

I would verify the authoritative posting and balance definition, then trace the version served by each page. I would compare client response ordering, cache entries, snapshot age and the selected replica’s replay progress.

### 2. Would reading from the primary for five seconds after every write solve this?

It can reduce stale reads when replication usually catches up quickly. A fixed interval fails during longer delays and adds unnecessary owner load during healthy periods. I would prefer a version floor with a bounded fallback.

### 3. Does synchronous replication make every read current?

A synchronous policy can require a specific level of progress on designated standbys. A flush acknowledgement alone does not prove replay. Even a replay requirement may cover only some replicas. I would check the actual reader, its snapshot and any cache in front of it.

### 4. Why can a newer balance be lower?

A later debit may have consumed funds. I would compare committed account versions and ledger entries. Using the maximum amount seen would expose stale purchasing power.

### 5. Should every request fall back to the primary during replica lag?

I would reserve owner capacity for posting and critical reads. I would route eligible traffic to healthy replicas, enforce a fleet-wide fallback budget and surface pending status when the required freshness cannot be met safely.

## 11. Closing the incident

The next top-up test records the version returned by the confirmation page. The test then alternates between replicas while one is deliberately delayed. It succeeds only if the application keeps its version promise or explicitly reports that a fresh value is unavailable.

The customer’s original complaint was accurate. The ledger had never lost the money, but the platform had shown a sequence of balances that no single history could explain.

**Next chapter — Two Customers Purchased the Last Available Product.** Both shoppers see an accurate stock count. The failure occurs when the system tries to honor both decisions.

## Technical references

- [PostgreSQL 17 — Streaming and synchronous replication](https://www.postgresql.org/docs/17/warm-standby.html)
- [PostgreSQL 17 — Hot standby and query conflicts](https://www.postgresql.org/docs/17/hot-standby.html)
- [PostgreSQL 17 — WAL positions and recovery functions](https://www.postgresql.org/docs/17/functions-admin.html)
- [PostgreSQL 17 — Monitoring replication](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL 17 — Transaction snapshots and isolation](https://www.postgresql.org/docs/17/transaction-iso.html)
- [PostgreSQL 17 — Synchronous commit behavior](https://www.postgresql.org/docs/17/runtime-config-wal.html)
