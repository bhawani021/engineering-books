# Chapter 35 — A Cloud Region Became Unavailable

*Distributed Systems Through Production Failures · Part 7 — Kubernetes and Cloud Infrastructure Failures*  
**Bhawani Shanker**

At 16:40 a flood of merchant requests disappears from the eastern region. At 16:44 the recovery dashboard turns green in the west. The standby database is online, the API responds and an engineer can sign in.

At 16:46 a settlement operator asks a question that nobody in the recovery room can answer.

“Did the bank accept file 817?”

The eastern region stopped responding after the file left the platform. The western copy of the settlement database still shows it as ready to send. Its first scheduled job is due in four minutes.

This fictional incident covers regional disaster recovery for a marketplace that submits merchant settlement files. Paths, identifiers, timestamps and contractual deadlines are illustrative. Chapter 5 examined a database promotion. Here the database is one element of a larger recovery boundary that includes files, queues, signing keys, schedules and a bank.

## 1. Two regions and one settlement mandate

Merchants receive periodic payouts. The platform closes a collection of eligible ledger entries, creates an immutable manifest and generates a bank file. The bank validates its signature and accepts or rejects it. Funds movement and the final settlement report can follow later.

The platform records a stable batch identity, file digest, merchant count, currency and amount. Each bank submission also has a transport attempt identifier. A retransmission should refer to the same commercial instruction unless the bank’s documented correction procedure explicitly requires a new one.

The east runs the full service. The west runs a smaller deployment with asynchronously replicated data. It loads the application continuously but keeps the submission scheduler disabled. A third, independently reachable operations environment holds signed release manifests, recovery procedures and a record of active-writer decisions.

```mermaid
flowchart TD
    E[East settlement scheduler] --> L[(East ledger)]
    E --> F[East file store]
    E --> S[East signing service]
    E --> B[Bank]
    L -->|Async replication| W[(West ledger)]
    F -->|Object replication| G[West file store]
    R[West standby workers] --> W
    R --> G
    O[Independent recovery controls] --> E
    O --> R
```

The three copies move independently. A manifest row can reach the west before the file it describes. The file can arrive while an acceptance record is still missing. The bank’s record of receipt exists outside either region.

### What the platform promises

| Capability | Recovery objective | Required evidence |
|---|---|---|
| Merchant status lookup | Within 10 minutes | Timestamped, authorized views with clear freshness information |
| New settlement intake | Within 20 minutes | Durable receipt and protection against duplicate batch creation |
| Submission of cleared batches | Within 30 minutes | Exclusive submission authority and successful bank acknowledgement |
| Previously acknowledged obligations | No unaccounted obligations at business close | Independent reconciliation of ledger, files and bank records |

The regional database replica has a 60-second recovery point target for its local projection. A projection can be rebuilt from protected business records. Sixty seconds of potential projection loss does not give operations permission to discard sixty seconds of payment obligations.

A contract that demands immediate recovery of every acknowledged entry requires a durability path capable of that guarantee before acknowledgement. An asynchronously copied database plus a promise to investigate tomorrow would leave an unjustified gap.

## 2. Four clocks start running

### Incident timeline

| Time (UTC) | Evidence | Decision |
|---|---|---|
| 16:39:42 | File 817 leaves the east submission worker | Record transport attempt and batch reference |
| 16:40:00 | The eastern application becomes unreachable across multiple paths | Start the service recovery clocks |
| 16:42:00 | Independent controls acknowledge a global submission hold | Freeze schedules and preserve evidence |
| 16:44:00 | Standby health tests pass | Continue with read-only validation |
| 16:46:00 | West reports 817 as ready | Quarantine 817 before any scheduler can act |
| 16:48:00 | Authorized status traffic reaches west with freshness labels | Record status restoration |
| 16:51:00 | Prior writer and submission credentials are effectively fenced | Grant the west narrowly scoped ownership |
| 16:56:00 | New intake passes duplicate-key and durable receipt tests | Reopen intake while holding submissions |
| 17:02:00 | Bank confirms receipt of file 817 | Record its bank reference and suppress retransmission |
| 17:07:00 | A cleared new batch receives a bank acknowledgement | Record submission recovery |
| 17:34:00 | All batches in the uncertainty interval have documented dispositions | Close financial reconciliation for the interval |

The bank’s same-day submission cutoff is 17:15. At declaration, 35 minutes remain. The platform can meet a 30-minute recovery target and still have very little time to drain outstanding work.

The merchant support lead receives two updates. Status lookup is available with a stated recovery watermark. Submission remains restricted until the team can identify which files are safe to send. Reporting one blanket recovery time would obscure both conditions.

### The dangerous automatic action

At 16:50 the west’s scheduler would normally scan for ready batches. The standby environment keeps this scheduler disabled at startup. The incident lead also applies a global submission hold before granting any writer authority.

These controls address different failure paths. A deployment restart might restore a local setting from an old manifest. A dormant queue consumer could submit files without using the main scheduler. The incident team inventories every component capable of reaching the bank, including manual tooling.

## 3. Classify the failure before activating a region

A region can disappear from one network without losing power. The inability to reach east from west does not prove that an eastern worker has stopped communicating with the bank. Even if the customer-facing network is isolated, a leased line or batch gateway can remain healthy.

### Step 1 — Gather observations from independent paths

Compare merchant probes, inter-region replication, provider status, management access and bank connectivity. Use timestamps from independent collectors. A green tile from an unreachable collector can be the last successful sample before the outage.

```text
16:40:04 east_public_probe       unreachable
16:40:08 west_to_east_database   disconnected
16:40:11 east_worker_heartbeat   last_seen=16:39:58
16:40:17 bank_status_from_west   reachable
16:40:21 bank_last_file_receipt  pending_operator_lookup
```

Each line has a narrow meaning. The bank status service is reachable from west. That does not establish that west is authorized to submit files, nor that the bank has no pending work from east.

### Step 2 — Populate a recovery inventory

For each resource, identify a named owner, last verified state and test that demonstrates usability in west. A configuration record saying that a key exists is weaker evidence than a verified signature over a controlled challenge.

| Dependency | Failure that a basic health test misses | Recovery check |
|---|---|---|
| Identity | Access depends on a service in east | Exercise approved emergency access from west |
| Signing | West has a key the bank does not recognize | Verify a harmless signed challenge through the agreed test path |
| Object storage | Manifest exists while content is still replicating | Compare exact object version, byte length and digest |
| Queue | Copied messages include already submitted batches | Join message identities to authoritative dispositions |
| Application capacity | Small standby passes low-volume checks | Run a controlled throughput test and confirm quotas |
| Routing | New requests move but old workers retain direct addresses | Verify ingress and outbound authority separately |
| Monitoring | Dashboards depend on the failed region | Read independent telemetry from the recovery site |

The operator records unavailable tests as unknown. A checklist that converts an unperformed test into a green cell becomes a source of risk during the next decision.

### Step 3 — Stop conflicting actions

The recovery controller revokes east’s ability to submit through a bank-enforced channel control, with confirmation from the bank. The application team also prevents old database writers from continuing to mutate the authoritative state. Where independent confirmation is unavailable, the affected write path remains closed.

Pausing a scheduler is useful containment. It cannot recall a file already handed to a transport or guarantee that a disconnected worker received the command. An operation sent before fencing belongs to the reconciliation set.

```mermaid
flowchart TD
    A[Regional service interruption] --> H[Hold schedules and external sends]
    H --> I[Inventory data and dependencies]
    I --> R[Restore qualified reads]
    I --> F{Exclusive authority confirmed?}
    F -->|No| X[Keep conflicting writes closed]
    F -->|Yes| W[Enable controlled intake]
    W --> C{Batch evidence sufficient?}
    C -->|No| Q[Quarantine affected batch]
    C -->|Yes| S[Submit eligible batch and verify receipt]
```

## 4. Recover a business-consistent set

At 16:40 the latest transaction reflected in the western ledger is timestamped 16:39:28. The most recent complete contiguous file manifest ends at 16:38:55. The independent submission log contains an attempt at 16:39:42.

The ledger watermark is 32 seconds old, apparently inside its 60-second objective. The contiguous file watermark is 65 seconds old. Selecting the newest of those timestamps would hide missing inputs. Selecting the oldest is a useful conservative starting point but still cannot establish correctness if an earlier record is missing.

Use a source sequence, immutable batch IDs and explicit dependency checks. A timestamped latest object says nothing about a hole earlier in a parallel copy. Build the set of batches that should exist from independent obligations and closing records. Compare each against all relevant recovery sources.

| Batch | West ledger | West file | Independent bank evidence | Action |
|---|---|---|---|---|
| 815 | Accepted | Digest matches | Same reference and digest | Preserve the existing result |
| 816 | Ready | Missing | No confirmed send | Recover and verify content before eligibility |
| 817 | Ready | Digest matches | Accepted under reference K-91 | Repair local status without a second send |
| 818 | Ready | Digest differs | Unknown | Isolate and investigate version history |
| 819 | Ready | Digest matches | Confirmed never dispatched, old sender fenced | Eligible after business approval |

### Why “not found” deserves a second question

A bank search interface may show only accepted batches. A file could be received, still validating, rejected or awaiting import into that interface. Ask which states the search covers, its freshness and whether the response identifies the exact file.

For 817, bank operations confirms the client batch ID, amount, currency and content digest. The original worker had submitted the file successfully. Its update to the eastern database did not reach west before the disconnect.

The recovery service writes an audited observation referencing K-91, links it to the original batch and removes 817 from eligibility for submission. It retains the earlier evidence of the ready state for review. Acknowledged receipt and final cash settlement remain distinct statuses.

```mermaid
sequenceDiagram
    participant E as East worker
    participant B as Bank
    participant W as West worker
    participant R as Reconciliation
    E->>B: Submit batch 817
    B-->>E: Accept with reference K-91
    Note over E,W: Acceptance update missing in west
    W->>R: Resolve ready batch 817
    R->>B: Query original submission identity
    B-->>R: Matching accepted file
    R->>W: Record K-91 and block resubmission
```

For 816, recovery retrieves an immutable source object and verifies it against the known manifest. If only a regenerated candidate exists, compare every required field and follow the bank’s rules for reissued files. A changed creation timestamp can change a signed file even when its merchant payments are identical.

### Bound the uncertainty interval

Start before the oldest relevant stale or incomplete watermark by a margin that covers ingestion delay and clock differences. Extend the interval through verified fencing and the final possible in-flight delivery. Include earlier obligations with unresolved delivery status regardless of their age.

Check both directions. Every expected batch must have a disposition. Every bank receipt must map to an authorized batch. Looking only from the local database outward misses an accepted file whose local batch record disappeared.

## 5. Select a recovery design that can meet the cutoff

| Strategy | Work that remains after declaration | Typical operational concern |
|---|---|---|
| Backup and restore | Provision infrastructure, restore data and establish connectivity | Restore duration and missing dependencies |
| Pilot light | Expand a minimal core into a working application | Slow provisioning and quota surprises |
| Warm standby | Increase capacity in an already running environment | Configuration drift and under-tested external paths |
| Multi-region active service | Shift traffic and settle ownership of shared operations | Conflicting writes and duplicate external actions |

The marketplace chooses warm standby because it can operate the application continuously at modest cost and exercise signing and lookup paths regularly. A fully active API in two regions would still require a single owner or a safe partition of ownership for each settlement batch.

### Capacity planning against a wall-clock deadline

At 17:07 there are 360 cleared files waiting after the first successful submission. New work arrives at 12 files per minute. The measured sustainable bank intake is 60 files per minute. With no further delays, the net drain rate is 48 per minute.

The queue takes 7.5 minutes to clear. At 17:14:30 only 30 seconds remain before cutoff. A ten-second pause for every minute of work can make the deadline impossible. The incident lead contacts the bank early about the contingency procedure instead of relying on ideal throughput.

The calculation assumes similar file sizes and a provider limit expressed in files. A bank may limit bytes, records or monetary value per window. Use the unit that actually binds. A queue of ten large files can represent more work than hundreds of small files.

### Design for recurring evidence

```mermaid
flowchart TD
    C[Independent recovery controls] --> A[Regional writer authorization]
    A --> W[Authorized settlement region]
    W --> L[(Ledger and manifest)]
    W --> U[Submission gate]
    U --> B[Bank]
    B --> J[Independent receipt record]
    L --> R[Batch reconciliation]
    J --> R
    R --> Q[Hold disputed batches]
    R --> U
    T[Scheduled recovery drill] --> C
```

The submission gate checks active ownership and the batch’s durable disposition at the point of action. A downstream partner that enforces unique submission identities provides additional protection. The team documents exactly how long those identities remain valid and how the partner handles retransmission.

A controller election decides which region may proceed. It cannot tell whether a file left a previously authorized process just before that process was fenced. The receipt record and reconciliation step remain essential.

## 6. Hands-on lab A — Decide which files may leave the recovery site

Save the program as `settlement_recovery.py` and run `python3 settlement_recovery.py`. The synthetic inputs contain a stale status, a missing object, a mismatched object, an uncertain attempt and a file that exists only at the bank.

The program models a decision queue. It does not transmit files. The short strings represent verified content identifiers. In a real recovery exercise, compare the actual protected manifest and the bank’s documented evidence.

```python
from dataclasses import dataclass
from fractions import Fraction

@dataclass(frozen=True)
class Batch:
    expected: str
    local_status: str
    delivery_evidence: str

batches = {
    815: Batch("a", "accepted", "sent"),
    816: Batch("b", "ready", "never_sent"),
    817: Batch("c", "ready", "sent"),
    818: Batch("d", "ready", "unknown"),
    819: Batch("e", "ready", "never_sent"),
    820: Batch("f", "ready", "unknown"),
}
files = {815: "a", 817: "c", 818: "different", 819: "e", 820: "f"}
bank = {815: ("a", "K-90"), 817: ("c", "K-91"), 822: ("g", "K-92")}

def decide(key, fenced):
    if key not in batches:
        return "unmapped receipt"
    item = batches[key]
    if key in bank:
        digest, reference = bank[key]
        if digest != item.expected or not reference:
            return "receipt conflict"
        if item.local_status == "accepted":
            return "preserve"
        return "record receipt"
    if item.local_status != "ready":
        return "review local state"
    if files.get(key) != item.expected:
        return "check file"
    if not fenced or item.delivery_evidence != "never_sent":
        return "hold"
    return "eligible"

keys = sorted(set(batches) | set(bank))
assert not any(decide(k, False) == "eligible" for k in keys)
actions = {k: decide(k, True) for k in keys}
for k in keys:
    print(k, actions[k])
assert actions == {
    815: "preserve", 816: "check file", 817: "record receipt",
    818: "check file", 819: "eligible", 820: "hold",
    822: "unmapped receipt",
}

def drain_minutes(backlog, capacity, arrivals):
    if capacity <= arrivals:
        return None
    return Fraction(backlog, capacity - arrivals)

assert drain_minutes(360, 60, 12) == Fraction(15, 2)
assert drain_minutes(360, 57, 12) == 8
assert drain_minutes(360, 12, 12) is None
print("PASS")
```

### Inspect the decisions

Batch 820 is the easiest one to send by mistake. Its object is present and its status is ready. No bank record is present. The independent submission history cannot establish that it was never sent. Its proper destination is an investigation queue.

Receipt 822 appears because the program takes the union of both sets of keys. It would be invisible to a loop over the western ledger alone. Investigate the source of the instruction and search for a missing obligation before creating any local financial record.

The receipt branch can identify a recommended repair while the old writer is unfenced. No persistent change occurs in the model. In a real incident, a recovery analyst can classify evidence before ownership transfers, but only the authorized system can apply the repair.

### Try three variations

1. Supply a verified object for 816. Confirm that it becomes eligible only after fencing and under the existing never-sent evidence.
2. Replace the bank digest for 817 with an unrelated value. Observe the conflict. Explain why matching an amount and batch number alone cannot justify recording a successful receipt.
3. Reduce sustainable capacity to 54 files per minute while keeping arrivals at 12. The net rate becomes 42 per minute. Calculate how many files remain after eight minutes and identify the earliest point at which operations could have predicted the miss.

## 7. Hands-on lab B — Rehearse recovery and return

Create a controlled rehearsal using a bank simulator, fake settlement manifests and test identities. Disable access to real submission channels. Keep an independent observer outside the two simulated regions and log the clock at each milestone.

| Injected condition | Expected action | Evidence required |
|---|---|---|
| Eastern API unreachable while its sender can reach the bank | Block independent west submission | No concurrent sender authority |
| Western replica runs with an older file set | Hold incomplete batches | Every manifest linked to a verified file or an exception |
| Signing key loads but the bank rejects its identity | Keep submission closed | Verified partner acceptance after correction |
| East returns with an old schedule still enabled | Prevent automatic submission | Stale worker receives an explicit rejection |
| West serves new work during east reseeding | Keep west authoritative | Every new west operation appears in the rebuilt east before transfer |

### Failback is another migration

After the original region returns, leave it isolated from live submissions. Preserve its divergent data before rebuilding anything. Compare its last activity with the independently documented recovery interval. The old system may contain evidence that changes the disposition of a quarantined batch.

Rebuild or resynchronize east from the current authoritative state. Check the application version, file inventory, keys, schedules, queues and status records. A database replica with zero measured replay distance can still be missing a file or an updated bank configuration.

Schedule the return during a safe business window. Pause new ownership changes, drain or record in-flight operations, confirm the final recovery position and fence west’s submission authority before granting it to east. Send a controlled test and monitor for stale clients. There is no requirement to fail back immediately merely because the original infrastructure is reachable.

Score the drill using separate times for status, intake, submission, backlog clearance and reconciliation. Include the oldest unresolved obligation and the number of duplicate submissions observed at the simulated bank.

## 8. Five interview questions and model answers

### 1. The backup region is healthy. Why would you hold writes?

I would verify the former region’s ability to write or submit externally, the freshness of the recovery data and the authority of the new region. Healthy processes do not establish exclusive ownership or the outcome of previously dispatched requests.

### 2. Can a database recovery point prove the recovery point of an entire application?

It describes one recovery source. I would compare ledger sequences, versioned objects, queue identities and partner receipts. A usable business recovery point requires all dependencies for the operation or a documented way to hold missing work.

### 3. How would you choose warm standby over active-active?

I would compare the required recovery time with measured activation work, cost, write ownership and the handling of irreversible side effects. Warm standby can be sufficient when recovery is rehearsed and traffic can shift within the deadline. Active-active adds value when the business can partition or coordinate concurrent work safely.

### 4. A bank file appears ready after failover. Would you send it?

I would verify its identity, content and authorization, then inspect earlier attempts and bank records. If the bank accepted the same file, I would repair the local state. A missing receipt with uncertain dispatch remains on hold until the partner’s procedure resolves it.

### 5. The service recovered in 27 minutes against a 30-minute objective. Was the drill successful?

I would also check the same-day cutoff, available drain capacity, remaining exceptions and financial reconciliation. With only eight minutes left, a small throughput loss can still delay settlement. I would report service recovery and business completion separately.

## 9. Closing the incident

File 817 appears exactly once in the bank’s settlement report. Its western record contains the bank reference and the explanation for the delayed status change. The recovery team retains both the original evidence and the repair approval.

The next drill begins with a deceptively easy condition. All western servers are healthy. The first test is whether the recovery team can explain why one particular ready file must remain unsent.

**Next chapter — An Expired TLS Certificate Stopped All Transactions.** The network connects, the servers are healthy and the certificate inventory shows a recent renewal. Why do new clients still refuse the connection?

## Technical references

- [AWS Well-Architected — Disaster recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html)
- [AWS Well-Architected — Test disaster recovery](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_dr_tested.html)
- [PostgreSQL — Failover](https://www.postgresql.org/docs/17/warm-standby-failover.html)
- [Route 53 ARC routing controls](https://docs.aws.amazon.com/r53recovery/latest/dg/routing-control.html)
