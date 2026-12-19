# Chapter 38 — Network Partition Created Conflicting Leaders

*Distributed Systems Through Production Failures · Part 8 — Networking and Configuration Failures*  
**Bhawani Shanker**

At 04:19, the treasury reconciliation job flags an impossible state. Payout batch `B-8841` has two bank acknowledgement receipts, issued two seconds apart, for the same \$64,500 transfer.

The on-call engineer checks the coordinator dashboard. Node `coord-b` in `az-b` shows an active leader lease for epoch 42, acquired at 04:17:15. She opens the logs on `coord-a` in `az-a`. At 04:17:19, `coord-a` logged `dispatch_accepted batch=B-8841 epoch=41`.

Both coordinators believed they were the sole leader. Both reached the bank settlement gateway.

**Two coordinators each believe they are entitled to dispatch the same work. What can the resource receiving the command do about it?**

This fictional incident follows a payout dispatch system through a split-brain failure caused by an asymmetric partition and a garbage-collection pause. The timings, dollar figures and cluster counts are illustrative. The two labs model quorum intersection and fencing-token validation directly.

## 1. The payout coordinator path

Every morning a commerce platform groups approved merchant payouts into batches and dispatches wire instructions to an external settlement gateway. Only one coordinator should claim and submit pending batches at a time so each batch is transmitted once.

Three consensus nodes (`etcd-1`, `etcd-2`, `etcd-3`) across three availability zones manage a leader lease with a 15-second TTL. Two stateless coordinators (`coord-a` in `az-a`, `coord-b` in `az-b`) compete for that lease. Whichever node acquires the lease polls the payout ledger and sends wire commands to the settlement gateway.

```mermaid
flowchart TD
    CA[coord-a in az-a] -->|Heartbeat and lease| E[(3-node consensus cluster)]
    CB[coord-b in az-b] -->|Heartbeat and lease| E
    CA -->|Dispatch wire| G[Settlement gateway]
    CB -->|Dispatch wire| G
    CA --> L[(Payout ledger)]
    CB --> L
```

The platform team previously ran a four-node coordinator cluster across two zones (`az-a` and `az-b`) using a peer heartbeat protocol. When an inter-zone link dropped, each side saw two nodes. Under strict majority quorum ($\lfloor 4/2 \rfloor + 1 = 3$), neither half could elect a leader and payouts stalled. During a rushed remediation, an engineer had considered lowering the required quorum to 2—which would have allowed both halves to elect leaders simultaneously.

The team wisely replaced the custom peer protocol with a three-node consensus cluster across three zones. Because any two majorities of three nodes intersect in at least one node ($2 + 2 > 3$), the consensus cluster itself cannot grant two active leases for the same slot.

### Why consensus alone did not prevent dual leaders

Consensus guarantees that the **lock service** agrees on one lease holder at a time. It does not guarantee that a former holder stops executing instructions against a **different** downstream system.

| Cluster layout | Strict quorum | Fault tolerance | Risk on zone partition |
|---|---:|---:|---|
| 3 nodes across 3 AZs | 2 | 1 node or 1 AZ | Minority AZ loses lease; majority elects cleanly |
| 4 nodes across 2 AZs (strict) | 3 | 1 node, 0 AZs | 2–2 split halts both halves; zero leaders |
| 4 nodes across 2 AZs (relaxed to 2) | 2 | Unsafe | 2–2 split creates two independent quorums and two leaders |
| 5 nodes across 3 AZs | 3 | 2 nodes or 1 AZ | Survives one AZ outage plus one rolling restart |

Even with a sound 3-node quorum, a coordinator can act on a stale belief of leadership whenever two conditions align: a local execution pause or clock skew outlasts the lease TTL, and the network path to the downstream resource stays open while the path to the consensus cluster fails.

## 2. The asymmetric partition and the duplicate wires

At 04:16:58, `coord-a` holds lease epoch 41, set to expire at 04:17:15 unless renewed. Two faults strike back to back. First, a top-of-rack switch ACL reload in `az-a` drops traffic from `coord-a` to the consensus subnet while leaving its route to the settlement gateway intact. Second, `coord-a` enters a 19-second stop-the-world GC pause right after reading batch `B-8841` from the ledger and before transmitting the HTTP request.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 04:16:58 | `coord-a` checks local lease expiry (17s remaining) and reads `B-8841` | Proceeds toward dispatch before GC pause begins |
| 04:17:00 | Switch ACL reload drops `coord-a` packets to consensus peers | `coord-a` cannot renew lease; gateway route stays up |
| 04:17:15 | Consensus cluster expires epoch 41; `coord-b` wins epoch 42 | `coord-b` begins scanning undispatched batches |
| 04:17:17 | `coord-b` dispatches `B-8841` and 13 more batches under epoch 42 | Gateway accepts requests and returns wire receipts |
| 04:17:19 | `coord-a` resumes from GC pause and flushes queued wire calls | Gateway accepts duplicate dispatches with no epoch check |
| 04:19:12 | Reconciliation job detects duplicate receipts for 14 batches | Page treasury and payments on-call |
| 04:22:05 | On-call halts outbound dispatchers and inspects lease epochs | Preserve gateway logs and block further submissions |
| 04:28:40 | Bank ops places recall holds on duplicate unconfirmed wires | Begin per-batch reconciliation |

### The log evidence

```text
04:17:15.012 node=etcd-2 event=lease_expired holder=coord-a epoch=41
04:17:15.048 node=etcd-2 event=lease_granted holder=coord-b epoch=42 ttl=15s
04:17:17.204 node=coord-b event=dispatch_sent batch=B-8841 epoch=42 gateway_id=gw-99104
04:17:19.118 node=coord-a event=gc_pause_end duration_ms=19140
04:17:19.145 node=coord-a event=dispatch_sent batch=B-8841 epoch=41 gateway_id=gw-99118
04:17:20.402 node=coord-a event=lease_renew_failed epoch=41 err=context_deadline_exceeded
```

Notice the timestamp of `lease_renew_failed`: `coord-a` discovered it had lost leadership **one second after** the duplicate wire succeeded. Checking `now < lease_expiry` before calling the gateway would not have saved it either. The check ran at 04:16:58, before the GC pause delayed the outbound socket write until 04:17:19.

### Business impact

Fourteen merchant batches totaling \$418,200 were submitted twice before operators stopped the fleet. Six duplicate transfers were recalled before clearing cutoff; eight settled and required manual clawback adjustments across merchant accounts. None of the three consensus nodes ever crashed or violated Raft safety.

## 3. Investigate the split-brain boundary

### Step 1 — Separate quorum failure from client-side stale leadership

Check the consensus cluster's committed log first. Confirm whether the lock service ever issued overlapping leases for the same lock key, or whether leases were strictly sequential.

```mermaid
sequenceDiagram
    participant CA as coord-a (epoch 41)
    participant E as Consensus cluster
    participant CB as coord-b (epoch 42)
    participant G as Settlement gateway
    CA->>E: Acquire lease (epoch 41)
    Note over CA: GC pause (19s) + partition from E
    E-->>E: Lease 41 expires at 04:17:15
    CB->>E: Acquire lease (epoch 42)
    CB->>G: Dispatch B-8841 (no token check)
    G-->>CB: 200 OK (gw-99104)
    Note over CA: Wakes at 04:17:19
    CA->>G: Dispatch B-8841 (stale epoch 41)
    G-->>CA: 200 OK (gw-99118)
```

If two leases overlapped inside the consensus store, investigate quorum configuration (such as an even-node non-intersecting threshold or manual force-promotion). Here, `etcd-2` expired epoch 41 cleanly at `04:17:15.012` before granting epoch 42 at `04:17:15.048`. The lock service worked as designed; the failure occurred at the unguarded downstream resource.

### Step 2 — Map the asymmetric network path

Operators often assume a partitioned node is isolated from everything. In production, a route leak, security-group edit, or rack switch rule frequently severs peer-to-peer or control-plane traffic while leaving the data plane open.

| Path | `coord-a` status (04:17:00–04:17:25) | `coord-b` status | Diagnostic command |
|---|---|---|---|
| Coordinator to consensus cluster | Dropped (100% packet loss) | Healthy (1.4 ms RTT) | `nc -vz` / TCP SYN probe per peer |
| Coordinator to payout ledger | Healthy | Healthy | Ledger audit log by client IP |
| Coordinator to settlement gateway | Healthy | Healthy | Gateway access log by source IP |
| Local JVM / process scheduling | 19.1s STW GC pause | Normal (< 12 ms) | GC log timestamps and monotonic drift |

### Step 3 — Audit the resource's acceptance contract

Also inspect how coordinators compute remaining lease time. `coord-a` used wall-clock time (`System.currentTimeMillis()`) rather than a monotonic clock (`System.nanoTime()`), leaving it vulnerable to backward NTP steps that make an expired lease appear valid. Yet even a monotonic clock cannot close the gap between checking the timer and the network packet arriving at the gateway.

Inspect what the payout ledger and settlement gateway require before executing a state-changing command. In this system, the gateway accepted any authenticated POST with a fresh HTTP request ID generated by the caller. Because `coord-a` and `coord-b` each generated their own UUID per HTTP call, the gateway treated the two submissions of `B-8841` as unrelated payments.

Two missing properties turned a stale leader into financial loss:
1. The resource never validated a **monotonically increasing fencing token** issued by the consensus store.
2. The wire command lacked a **deterministic business idempotency key** derived from the batch identity (`payout:B-8841:v1`).

## 4. Stabilize and recover safely

### Step 1 — Freeze dispatch without destroying evidence

Pause both coordinators through an explicit dispatch feature switch or revoke outbound gateway credentials at the proxy. Do not immediately kill `coord-a` before capturing its GC logs, active thread dump and network routing table; those artifacts prove why the stale write happened.

### Step 2 — Reconcile against the external source of truth

Query the bank gateway's authoritative receipt log for every batch touched between 04:16:00 and 04:23:00. Group receipts by business batch ID (`B-8841`, etc.) rather than HTTP request ID. Mark single-receipt batches as settled, issue bank recalls for unconfirmed duplicates and log settled duplicates in a dedicated recovery ledger.

### Step 3 — Verify network symmetry and lease hygiene before resuming

Correct the `az-a` switch ACL and verify bidirectional reachability across all consensus peers. Confirm only one coordinator can hold the active lease before re-enabling outbound dispatch on a single canary batch.

## 5. Enforce fencing at the resource boundary

A coordinator can never prove it is *still* the leader at the exact instant its packet arrives at a remote server. The **resource receiving the command** must enforce exclusivity using a monotonically increasing **fencing token** (such as the consensus lease revision or Raft term/index).

```mermaid
flowchart TD
    E[(Consensus cluster)] -->|Issues monotonic token 42| CB[coord-b]
    E -. Expired token 41 .-> CA[coord-a]
    CB -->|Write batch + token 42| R[(Fenced ledger / gateway)]
    CA -->|Stale write + token 41| R
    R -->|Compare token >= highest_seen| D{41 >= 42?}
    D -->|No| X[Reject 409 Stale Fencing Token]
    D -->|Yes| OK[Atomically update highest_seen and commit]
```

Every time the consensus cluster grants a leader lease, it returns a strictly increasing integer token (41, 42, 43...). The coordinator attaches that token to every ledger mutation and gateway submission.

The resource stores `highest_seen_token` durably alongside the protected state and checks it atomically inside the same transaction:
- If `incoming_token < highest_seen_token`, reject the request immediately as stale (`409 Conflict`).
- If `incoming_token > highest_seen_token`, advance `highest_seen_token` to `incoming_token` and apply the write.
- Pair fencing with a **business idempotency key** (`batch_id`) so even a retry from the *same* leader token cannot transmit the same wire twice.

```sql
BEGIN;
-- Advance the resource fence atomically; 0 rows updated means stale leader
UPDATE payout_fence
   SET highest_token = $incoming_token
 WHERE scope = 'wire_dispatch'
   AND $incoming_token >= highest_token;

-- Only if the fence update affected 1 row, claim the batch idempotently
INSERT INTO dispatched_batches (batch_id, fencing_token, dispatched_at)
VALUES ($batch_id, $incoming_token, NOW())
ON CONFLICT (batch_id) DO NOTHING;
COMMIT;
```

If the `UPDATE` affects zero rows, the transaction aborts and the coordinator never issues the outbound bank call. If the `INSERT` hits a conflict on `batch_id`, the batch was already claimed under the current or an earlier epoch and must not be re-transmitted.

| Layer | Control | What it prevents |
|---|---|---|
| Consensus cluster | Odd node count (3 or 5) across 3 failure domains | Non-intersecting quorums and zone-split stalls |
| Coordinator process | Monotonic clock checks + bounded GC + self-fencing margin | Common-case stale work (defense in depth only) |
| Payout ledger | Atomic `WHERE fencing_token >= highest_seen` check | Conflicting state updates from a deposed leader |
| Settlement gateway | Deterministic idempotency key (`batch_id`) + epoch header | Duplicate external side effects |

Note a subtle edge case: what if `coord-a` (token 41) reaches the gateway *before* `coord-b` (token 42) has sent its first write? Then the gateway has not yet seen 42, so 41 is accepted—and when `coord-b` arrives with token 42 for the same `batch_id`, the **idempotency key** prevents a second transfer while advancing `highest_seen_token` to 42, sealing off every later command from `coord-a`.

## 6. Hands-on Lab A — Prove quorum intersection across cluster sizes

Save the following script as `quorum_split_brain.py` and run `python3 quorum_split_brain.py`. It models 3-node, 4-node and 5-node clusters partitioned across two zones, testing whether two partitions can elect leaders simultaneously.

```python
from itertools import combinations

def electable_partitions(nodes, quorum, splits):
    """Return partitions that meet or exceed the configured quorum."""
    return [part for part in splits if len(part) >= quorum]

def check_intersection(n, quorum):
    """Verify every pair of quorums shares at least one voter."""
    nodes = set(range(n))
    quorums = [set(c) for c in combinations(nodes, quorum)]
    return all(q1 & q2 for q1 in quorums for q2 in quorums)

# 3 nodes across 3 AZs: AZ1={0}, AZ2={1}, AZ3={2}. Partition isolates AZ1.
p3 = electable_partitions(3, quorum=2, splits=[{0}, {1, 2}])
assert check_intersection(3, 2) is True
assert len(p3) == 1 and p3[0] == {1, 2}

# 4 nodes across 2 AZs: AZ1={0,1}, AZ2={2,3}. Inter-AZ partition splits 2-2.
p4_strict = electable_partitions(4, quorum=3, splits=[{0, 1}, {2, 3}])
assert check_intersection(4, 3) is True
assert len(p4_strict) == 0  # Safe, but loses availability completely

# Dangerous fix: lowering 4-node quorum to 2 breaks quorum intersection!
p4_broken = electable_partitions(4, quorum=2, splits=[{0, 1}, {2, 3}])
assert check_intersection(4, 2) is False
assert len(p4_broken) == 2  # Split brain: two independent leaders

# 5 nodes across 3 AZs: AZ1={0,1}, AZ2={2,3}, AZ3={4}. Any 1 AZ lost still elects.
p5_az1_lost = electable_partitions(5, quorum=3, splits=[{0, 1}, {2, 3, 4}])
p5_az3_lost = electable_partitions(5, quorum=3, splits=[{4}, {0, 1, 2, 3}])
assert check_intersection(5, 3) is True
assert len(p5_az1_lost) == 1 and len(p5_az3_lost) == 1

print("3-node (q=2) leaders on AZ split:", len(p3))
print("4-node (q=3) leaders on 2-2 split:", len(p4_strict))
print("4-node (q=2) leaders on 2-2 split:", len(p4_broken), "(SPLIT BRAIN)")
print("5-node (q=3) leaders on AZ1 loss:", len(p5_az1_lost))
print("PASS")
```

### Read the results

The 4-node cluster with `quorum=3` has the exact same fault tolerance as a 3-node cluster (1 node) while introducing a 2–2 tie that halts availability during a zone split. Lowering the threshold to 2 breaks the intersection invariant ($2 + 2 \not> 4$) and permits two concurrent leaders. Adding a fifth voter in a third failure domain restores both safety and single-zone survivability.

### Try three variations

1. **Asymmetric partition.** Model 3 nodes where node 0 cannot reach node 1, node 1 cannot reach node 0, and node 2 reaches both. Trace why node 2 can break ties without creating dual leaders.
2. **Weighted tie-breaker.** Give a witness node in a third zone weight 1 alongside two zones of 2 nodes each (total weight 5, quorum 3). Verify intersection holds for every 1-zone outage.
3. **Rolling restart during AZ loss.** Remove one node in `AZ2` from the 5-node cluster while `AZ1` is partitioned. Confirm `q=3` stalls when only 2 nodes remain reachable.

## 7. Hands-on Lab B — Stop a paused leader with fencing tokens

Save the following script as `fencing_tokens.py` and run `python3 fencing_tokens.py`. It replays the 04:17 incident against an unfenced gateway and a fenced, idempotent gateway.

```python
from dataclasses import dataclass, field

@dataclass
class LeaseAuthority:
    token: int = 40
    holder: str | None = None
    expires_at: int = 0

    def acquire(self, node, now, ttl=15):
        if self.holder is None or now >= self.expires_at or self.holder == node:
            if self.holder != node:
                self.token += 1
                self.holder = node
            self.expires_at = now + ttl
            return self.token
        return None

@dataclass
class Gateway:
    enforce_fencing: bool
    highest_token: int = 0
    seen_batches: set = field(default_factory=set)
    dispatches: list = field(default_factory=list)
    rejected: list = field(default_factory=list)

    def dispatch(self, batch_id, token, sender):
        if self.enforce_fencing:
            if token < self.highest_token:
                self.rejected.append((batch_id, token, sender, "stale_token"))
                return False
            self.highest_token = max(self.highest_token, token)
            if batch_id in self.seen_batches:
                self.rejected.append((batch_id, token, sender, "duplicate_batch"))
                return False
        self.seen_batches.add(batch_id)
        self.dispatches.append((batch_id, token, sender))
        return True

def replay(enforce_fencing):
    auth = LeaseAuthority()
    gw = Gateway(enforce_fencing=enforce_fencing)
    t_a = auth.acquire("coord-a", now=0, ttl=15)   # token 41, expires at 15
    # coord-a pauses in GC for 19s and loses path to auth; path to gw stays open.
    t_b = auth.acquire("coord-b", now=15, ttl=15)  # token 42
    # coord-b dispatches B-8841 and B-8842 at t=17
    gw.dispatch("B-8841", t_b, "coord-b")
    gw.dispatch("B-8842", t_b, "coord-b")
    # coord-a wakes at t=19 with stale token 41 and flushes queued dispatches
    gw.dispatch("B-8841", t_a, "coord-a")
    gw.dispatch("B-8843", t_a, "coord-a")
    return gw

unfenced = replay(enforce_fencing=False)
fenced = replay(enforce_fencing=True)

print("Unfenced dispatches:", len(unfenced.dispatches), "duplicates:",
      len(unfenced.dispatches) - len(unfenced.seen_batches))
print("Fenced dispatches:", len(fenced.dispatches), "rejected:", fenced.rejected)

assert len(unfenced.dispatches) == 4 and len(unfenced.seen_batches) == 3
assert len(fenced.dispatches) == 2
assert fenced.rejected == [
    ("B-8841", 41, "coord-a", "stale_token"),
    ("B-8843", 41, "coord-a", "stale_token"),
]
print("PASS")
```

### Read the results

Without fencing, `coord-a` duplicates `B-8841` and also pushes `B-8843` after losing leadership. With fencing enabled at the gateway, `coord-b`'s first command raises `highest_token` to 42; every late packet from `coord-a` carrying token 41 is rejected regardless of whether `coord-b` has touched that specific batch yet.

### Try three variations

1. **Stale leader arrives first.** Deliver `coord-a`'s `B-8841` (token 41) at `t=16` before `coord-b` sends anything, then deliver `coord-b`'s `B-8841` (token 42) at `t=17`. Observe how the idempotency key prevents double payout while advancing `highest_token` to 42.
2. **Same-leader retry.** Have `coord-b` retry `B-8841` with token 42 after a network timeout. Confirm the token check allows `42 >= 42` while `seen_batches` blocks a duplicate transfer.
3. **Multi-shard fencing.** Partition batches across two independent gateway shards and verify what happens if `coord-b` writes only to shard 1 while `coord-a` writes to shard 2.

## 8. Five interview questions and model answers

### 1. Why did a sound 3-node Raft cluster still produce two active leaders?

I would separate lock-service safety from end-to-end execution safety. Raft guaranteed that only one lease was active at a time, but an asynchronous network and a 19-second GC pause let the deposed coordinator execute queued commands against a downstream gateway that never validated leadership tokens.

### 2. Why is a 4-node cluster across two availability zones worse than a 3-node cluster across three zones?

I would compare quorum math and failure domains. Four nodes need a quorum of three, so losing either 2-node zone leaves only two nodes on each side and stalls elections. Lowering the quorum to two breaks quorum intersection and guarantees split brain. Three nodes across three zones tolerate one full zone loss while keeping strict majority intersection.

### 3. Can checking the local clock against lease expiration prevent split brain?

I would treat local lease checks as an optimization to reduce wasted work, never as a safety boundary. Between checking the clock and the packet reaching the storage server, a process can pause for GC, thread starvation or network delay long enough for the lease to expire and a new leader to take over.

### 4. How do fencing tokens and idempotency keys work together?

I would use a monotonically increasing fencing token from the consensus service so the downstream resource rejects any command from an older epoch once a newer leader has communicated. I would combine that with a deterministic business idempotency key so neither a same-epoch retry nor a stale leader arriving before the new leader's first write can execute the same transfer twice.

### 5. What should you do when an external bank API cannot store your fencing tokens?

I would place a fenced internal ledger or state-transition gate in front of the external call where our database atomically checks the fencing token and claims the batch state (`PENDING -> DISPATCHING`), and pass a deterministic idempotency reference supported by the bank API. If a node loses the fence at the ledger, it never initiates the external transfer.

## 9. Closing the incident

A week later, the team runs a game day in staging: they sever `coord-a` from the consensus subnet and inject a 25-second `SIGSTOP` pause right before dispatch. When `coord-a` resumes, the fenced ledger rejects its token-58 commands with `409 Stale Fencing Token`, and every batch clears exactly once.

The incident review closes the payout ticket—just as customer support forwards a merchant's screen recording from another service altogether.

**Next chapter — A Load Balancer Routed Traffic to Unhealthy Servers.** A merchant sees alternating successful downloads and 503 errors while the load balancer insists all twelve targets have passed health checks for forty minutes.

## Technical references

- [Martin Kleppmann — How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Diego Ongaro and John Ousterhout — In Search of an Understandable Consensus Algorithm (Raft)](https://raft.github.io/raft.pdf)
- [Amazon Builders' Library — Leader election in distributed systems](https://aws.amazon.com/builders-library/leader-election-in-distributed-systems/)
- [etcd — Design and quorum FAQ](https://etcd.io/docs/latest/faq/)
- [Jepsen — Distributed systems safety and partition analysis](https://jepsen.io/consistency)
