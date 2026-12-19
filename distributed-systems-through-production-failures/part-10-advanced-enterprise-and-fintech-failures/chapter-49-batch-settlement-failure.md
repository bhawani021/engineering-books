# Chapter 49 — A Batch Processing Failure Delayed Financial Settlement

*Distributed Systems Through Production Failures · Part 10 — Advanced Enterprise and Fintech Failures*  
**Bhawani Shanker**

At 16:30, the settlement worker starts dispatching the daily merchant payout batch: 4,800 credit-transfer instructions totaling ₹4.20 crore. The clearing bank’s cutoff is 17:30.

At 16:48, the worker pod is evicted with an out-of-memory error while transmitting chunk 19 of 48.

At 16:49, the job orchestrator restarts the worker from the beginning of the file. At 16:51, the operations lead kills the restarted job after spotting duplicate payout amounts in the bank gateway log.

Thirty-nine minutes remain before cutoff. Eighteen hundred instructions are confirmed accepted. One hundred stopped mid-flight. Twenty-nine hundred have not left the building.

This fictional incident follows a merchant payout pipeline that crashes halfway through an outbound clearing run. It examines chunked checkpointing, deterministic instruction identifiers and safe replay when an external bank does not share your database transaction.

## 1. The settlement pipeline and its cutoff contract

Each afternoon, the treasury engine locks an approved set of merchant payouts into an immutable batch snapshot. Every payout line represents one net disbursement to one merchant bank account in integer paise. A settlement worker reads the snapshot in chunks of 100 lines, builds ISO 20022 credit-transfer messages and submits them to the sponsor bank’s clearing gateway.

```mermaid
flowchart TD
    L[(Approved payout ledger)] --> B[Batch snapshot builder]
    B --> M[(Immutable batch manifest)]
    M --> W[Settlement worker]
    W --> C[(Checkpoint store)]
    W -->|Chunked ISO 20022 API| G[Sponsor bank gateway]
    G -->|Immediate ack or timeout| W
    G -->|Status report pain.002| R[Bank status reader]
    R --> C
    C --> D[Treasury cutoff dashboard]
```

Once the clearing bank accepts an instruction before 17:30, funds move on the T+1 settlement cycle. Instructions submitted after 17:30 roll to the next business day, breaching merchant service-level agreements and distorting treasury cash projections.

### Why a batch cannot rely on database rollback

A database rollback can undo uncommitted local rows. It cannot pull back a credit transfer that a sponsor bank has already queued for clearing. Every instruction therefore crosses a non-transactional boundary and must carry its own durable state.

| State | Meaning in local ledger | Safe to replay automatically? |
|---|---|---|
| `PENDING` | Approved in batch manifest, never sent | Yes, with deterministic instruction ID |
| `DISPATCHING` | Write-ahead intent recorded, bank outcome unknown | No; reconcile with bank first |
| `ACCEPTED` | Bank confirmed receipt of the instruction | Never |
| `REJECTED_TRANSIENT` | Bank rejected due to throttling or temporary error | Yes, after backoff, using same or governed retry ID |
| `REJECTED_PERMANENT` | Invalid account, closed beneficiary or compliance block | Never; route to exception queue |
| `QUARANTINED` | Ambiguous crash or duplicate-attempt risk | Never; requires bank inquiry and treasury sign-off |

Two design errors turned a routine pod eviction into a financial risk. First, the worker updated its progress checkpoint only after finishing all 48 chunks, while buffering every bank acknowledgment in memory. Second, the worker generated a fresh random `uuid4()` as the bank `EndToEndId` on every execution attempt rather than deriving a deterministic key from `(batch_id, payout_line_id)`.

## 2. Reconstruct the interrupted run

### Incident timeline

| Time | Observation | Decision |
|---|---|---|
| 16:30 | `BATCH-2026-10-14-EOD` locked with 4,800 lines (₹4.20 crore) | Start worker on chunk 1 of 48 |
| 16:47 | Chunks 1–18 accepted by bank gateway; heap reaches 94% | No memory or chunk-checkpoint alert configured |
| 16:48 | Worker pod OOMKilled while awaiting chunk 19 response | Kubernetes marks job attempt 1 failed |
| 16:49 | Orchestrator launches attempt 2 from offset 0 | Attempt 2 generates fresh random `EndToEndId` values |
| 16:50 | Bank gateway accepts re-sent chunk 1 under new IDs | Monitoring flags duplicate merchant totals within 2 minutes |
| 16:51 | Operations lead halts orchestrator and revokes worker credentials | Freeze batch; prevent attempt 3 |
| 16:56 | Gateway log comparison isolates chunk 1 duplicate and chunk 19 gap | Query bank status API by deterministic and fallback attributes |
| 17:04 | 38 lines of chunk 19 confirmed accepted, 42 unreceived, 20 timed out | Quarantine 20 uncertain lines; prepare targeted replay |
| 17:19 | Chunks 20–48 plus 42 confirmed unreceived lines accepted | Meet 17:30 cutoff for 99.6% of batch; recall chunk 1 duplicates |

### Concrete gateway and worker evidence

The worker logs and bank gateway audit excerpt exposed both defects within five minutes of halting the job:

```text
16:47:58Z worker-1 INFO  batch=BATCH-2026-10-14-EOD chunk=18/48 status=ACCEPTED count=100 heap_mb=1910
16:48:11Z worker-1 INFO  batch=BATCH-2026-10-14-EOD chunk=19/48 dispatching lines=1801..1900
16:48:14Z kubelet  ERROR pod=settlement-worker-1 reason=OOMKilled exit_code=137
16:49:02Z worker-2 INFO  batch=BATCH-2026-10-14-EOD checkpoint=none starting_chunk=1/48
16:49:06Z gateway  WARN  batch=BATCH-2026-10-14-EOD line=0001 end_to_end_id=tx-9f2a10c4 accepted=true (prior_id=tx-4b11e8d2 at 16:30:19Z)
16:51:04Z ops      ALERT manual_freeze=true reason="duplicate credit transfer detected on chunk 1"
```

Because `worker-2` generated `tx-9f2a10c4` instead of reusing `tx-4b11e8d2`, the bank’s idempotency filter treated chunk 1 as a brand-new set of 100 payouts.

### Business and regulatory impact

Settlement failures carry an asymmetric risk profile:

- **Duplicate disbursement**: Re-sending an already accepted payout transfers real funds twice. Recovering overpaid funds depends on bank recall messages (`camt.056`) or merchant clawbacks, neither of which is guaranteed once funds settle.
- **Missed clearing cutoff**: Holding the entire batch past 17:30 delays ₹4.20 crore across 4,800 merchants from T+1 to T+2, triggering SLA fee waivers, customer escalations and regulatory reporting under nodal-account settlement timelines.
- **Ledger drift**: An untracked duplicate submission breaks daily bank-statement reconciliation until treasury books manual suspense entries.

## 3. Classify every instruction before replaying

The hardest part of recovery is chunk 19. When a pod dies after writing to a network socket and before persisting the response, local logs cannot tell whether the bank received the request.

```mermaid
sequenceDiagram
    participant W as Worker 1
    participant C as Checkpoint store
    participant G as Bank gateway
    W->>C: No write-ahead intent recorded
    W->>G: Submit chunk 19 (lines 1801..1900)
    Note over G: Bank processes 38 lines,<br/>drops 42 on socket reset,<br/>20 still pending downstream
    W--xW: OOMKilled before response read
    Note over C: Store shows chunk 0 complete
```

### Step 1 — Freeze the batch and fence stale workers

Before inspecting a single row, stop the scheduler and increment a monotonic `lease_epoch` on the batch record. Any surviving worker or retry timer holding an older epoch must fail its database check before touching the bank gateway.

### Step 2 — Reconcile local records against bank acknowledgments

Query the sponsor bank’s status endpoint (`pain.002` or gateway transaction inquiry) for the full batch window. Where deterministic IDs exist, match on `EndToEndId`. For this incident—where attempt 1 and attempt 2 used random UUIDs—match on the composite tuple `(merchant_account_id, amount_paise, value_date, attempt_window)` and verify exact counts against the gateway’s outbound audit log.

### Step 3 — Partition all 4,800 lines into three populations

Never treat a crashed batch as a binary choice between “replay everything” and “abort everything.” Partition every line by proven external state.

| Population | Lines | Proven bank state | Action before 17:30 cutoff |
|---|---:|---|---|
| Confirmed accepted (chunks 1–18, plus 38 of chunk 19) | 1,838 | `ACCEPTED` at bank | Mark `ACCEPTED` locally; do not replay |
| Duplicate submission risk (chunk 1 from attempt 2) | 100 | Dual `ACCEPTED` under two IDs | Issue bank cancellation (`camt.056`) immediately; hold merchant reserve until confirmed |
| Confirmed unreceived (42 of chunk 19, plus chunks 20–48) | 2,942 | Absent from bank gateway | Dispatch in deterministic replay before cutoff |
| Uncertain (remaining 20 of chunk 19) | 20 | Bank inquiry timed out / pending | Move to `QUARANTINED`; never blind-replay; resolve after bank status settles |

### Step 4 — Verify cutoff math before dispatching

At 17:04, 26 minutes remain before the 17:30 cutoff. The bank gateway sustains 3 chunks (300 instructions) per minute. Dispatching the 2,942 confirmed-unreceived lines requires roughly 10 minutes, leaving a 16-minute buffer.

Blocking those 2,942 clean instructions while waiting for manual confirmation on 20 uncertain lines would miss the cutoff for the majority of merchants. Splitting the recovery—replaying proven-unreceived lines immediately while quarantining the 20 uncertain lines—protects both cash safety and the clearing SLA.

## 4. Stabilize and execute deterministic recovery

The recovery team patches the worker to use deterministic instruction identifiers (`BATCH-2026-10-14-EOD:<line_id>`), enables chunked checkpoints and records write-ahead intent in PostgreSQL before any outbound HTTP call.

```sql
WITH next_chunk AS (
    SELECT payout_line_id
    FROM settlement_instructions
    WHERE batch_id = $1
      AND state = 'PENDING'
    ORDER BY payout_line_id
    LIMIT 100
    FOR UPDATE SKIP LOCKED
)
UPDATE settlement_instructions AS s
SET state = 'DISPATCHING',
    instruction_id = s.batch_id || ':' || lpad(s.payout_line_id::text, 6, '0'),
    lease_epoch = $2,
    attempt_count = s.attempt_count + 1,
    dispatched_at = now()
FROM next_chunk
WHERE s.batch_id = $1
  AND s.payout_line_id = next_chunk.payout_line_id
  AND EXISTS (
      SELECT 1
      FROM settlement_batches b
      WHERE b.batch_id = $1
        AND b.lease_epoch = $2
        AND b.status = 'REPLAYING'
  )
RETURNING s.payout_line_id, s.instruction_id, s.merchant_id, s.amount_paise;
```

Notice the ordering of work:

1. Claim 100 `PENDING` lines inside a short transaction verified against the active `lease_epoch`.
2. Commit `state = 'DISPATCHING'` and the deterministic `instruction_id` *before* transmitting the chunk to the bank.
3. Transmit only the 100 claimed lines, then immediately update each line to `ACCEPTED`, `REJECTED_TRANSIENT` or `REJECTED_PERMANENT` based on the bank’s per-line acknowledgment.
4. Release heap buffers after every chunk commit so memory usage stays flat regardless of batch size.

At 17:19, all 2,942 confirmed-unreceived instructions finish with bank acknowledgments. The batch control check confirms exact conservation: `1,838 accepted + 2,942 replayed + 20 quarantined = 4,800 lines`, matching the ₹4.20 crore approved manifest to the last paise. Meanwhile, treasury confirms that the bank canceled all 100 duplicate chunk 1 instructions before the clearing file sealed at 17:30.

## 5. Permanent architectural and operational controls

The team redesigns the settlement runner around write-ahead intent, idempotent rails and cutoff-aware operations.

```mermaid
flowchart TD
    A[Immutable batch snapshot] --> B[Claim chunk with lease epoch]
    B --> C[Commit DISPATCHING + deterministic EndToEndId]
    C --> D[Transmit chunk to bank gateway]
    D --> E{Ack received?}
    E -->|Yes| F[Commit per-line ACCEPTED or REJECTED]
    E -->|No / Crash| G[Reconcile DISPATCHING lines via bank status API]
    G --> H{Bank status known?}
    H -->|Confirmed accepted| F
    H -->|Confirmed absent| I[Return line to PENDING for safe replay]
    H -->|Still unknown| J[Move line to QUARANTINED; continue other chunks]
    F --> K{More chunks?}
    I --> K
    J --> K
    K -->|Yes| B
    K -->|No| L[Verify batch control totals before cutoff]
```

### Control 1 — Deterministic idempotency keys across every retry

Construct `EndToEndId` from immutable business coordinates (`batch_id` + `payout_line_id`), never a random per-attempt UUID. Confirm in writing with every sponsor bank how long their idempotency window lasts (at least 72 hours to cover weekend and holiday clearing delays) and verify that a duplicate `EndToEndId` returns the original status rather than executing a second transfer.

### Control 2 — Write-ahead intent and chunked checkpoints

Never send an external payment instruction without first committing its `DISPATCHING` intent and deterministic ID locally. Commit progress per fixed-size chunk (for example, 100 lines) and stream acknowledgments straight to durable storage rather than accumulating an entire batch in memory.

### Control 3 — Fencing tokens on batch ownership

Every batch execution acquires a monotonically increasing `lease_epoch`. Both the database state transitions and the outbound proxy check the epoch so a paused or zombie worker cannot dispatch a stale chunk after a takeover.

### Control 4 — Automated startup reconciliation

On worker startup or restart, prohibit scanning `PENDING` rows until every existing `DISPATCHING` row has been queried against the bank status API and transitioned to `ACCEPTED`, `PENDING` or `QUARANTINED`. Recovery becomes part of normal startup rather than an ad-hoc emergency script.

### Control 5 — Cutoff burn-rate alerting and pre-approved split batches

Alert when projected completion time (`remaining_lines / observed_rate`) comes within 20 minutes of clearing cutoff, or when `QUARANTINED` lines exceed zero. Pre-authorize treasury runbooks to quarantine uncertain chunks so isolated ambiguities never delay the rest of the merchant population past cutoff.

## 6. Hands-on lab A — Reproduce duplicate replay vs deterministic checkpointing

Save the following script as `settlement_replay.py` and run it with Python 3. It contrasts a naive worker (random per-attempt IDs, end-of-batch checkpoint) against a safe worker (deterministic `EndToEndId`, write-ahead `DISPATCHING` intent, chunked checkpoints and bank-status reconciliation) when both crash midway through chunk 2.

```python
from dataclasses import dataclass
import uuid

@dataclass
class Line:
    line_id: int
    amount_paise: int
    state: str = "PENDING"
    instruction_id: str | None = None

class BankGateway:
    def __init__(self):
        self.accepted_by_id: dict[str, int] = {}
        self.disbursements: list[tuple[str, int]] = []

    def submit(self, instruction_id: str, amount_paise: int) -> str:
        if instruction_id in self.accepted_by_id:
            return "ACCEPTED_DUPLICATE_IGNORED"
        self.accepted_by_id[instruction_id] = amount_paise
        self.disbursements.append((instruction_id, amount_paise))
        return "ACCEPTED"

    def query(self, instruction_id: str) -> str:
        return "ACCEPTED" if instruction_id in self.accepted_by_id else "NOT_FOUND"

def run_naive(lines: list[Line], bank: BankGateway, crash_after: int | None):
    sent = 0
    for line in lines:
        if line.state == "ACCEPTED":
            continue
        bank.submit(f"rand-{uuid.uuid4().hex[:8]}", line.amount_paise)
        sent += 1
        if crash_after is not None and sent == crash_after:
            return  # Crashes before end-of-batch checkpoint commit
    for line in lines:
        line.state = "ACCEPTED"

def reconcile_in_flight(lines: list[Line], bank: BankGateway):
    for line in lines:
        if line.state == "DISPATCHING":
            assert line.instruction_id is not None
            line.state = "ACCEPTED" if bank.query(line.instruction_id) == "ACCEPTED" else "PENDING"

def run_safe(batch_id: str, lines: list[Line], bank: BankGateway, chunk_size: int, crash_at: int | None):
    reconcile_in_flight(lines, bank)
    sent = 0
    for start in range(0, len(lines), chunk_size):
        chunk = [ln for ln in lines[start : start + chunk_size] if ln.state == "PENDING"]
        if not chunk:
            continue
        for ln in chunk:  # Write-ahead intent with deterministic instruction IDs
            ln.instruction_id = f"{batch_id}:{ln.line_id:04d}"
            ln.state = "DISPATCHING"
        for ln in chunk:  # Transmit chunk; simulate crash mid-chunk before ack commit
            bank.submit(ln.instruction_id, ln.amount_paise)
            sent += 1
            if crash_at is not None and sent == crash_at:
                return
        for ln in chunk:
            ln.state = "ACCEPTED"

naive_lines = [Line(i, 10_000) for i in range(1, 11)]
naive_bank = BankGateway()
run_naive(naive_lines, naive_bank, crash_after=5)
run_naive(naive_lines, naive_bank, crash_after=None)
naive_total = sum(amt for _, amt in naive_bank.disbursements)
expected_total = sum(ln.amount_paise for ln in naive_lines)
assert naive_total == expected_total + 50_000
print("naive disbursed paise:", naive_total, "expected:", expected_total)

safe_lines = [Line(i, 10_000) for i in range(1, 11)]
safe_bank = BankGateway()
run_safe("BATCH-01", safe_lines, safe_bank, chunk_size=4, crash_at=5)
assert sum(1 for ln in safe_lines if ln.state == "ACCEPTED") == 4
assert sum(1 for ln in safe_lines if ln.state == "DISPATCHING") == 4

run_safe("BATCH-01", safe_lines, safe_bank, chunk_size=4, crash_at=None)
safe_total = sum(amt for _, amt in safe_bank.disbursements)
assert safe_total == expected_total
assert all(ln.state == "ACCEPTED" for ln in safe_lines)
assert len(safe_bank.disbursements) == len(safe_lines)
print("safe disbursed paise:", safe_total, "expected:", expected_total)
print("PASS")
```

### Interpret the output

The naive worker disburses 150,000 paise for a 100,000-paise batch because its restart generates new random identifiers and lacks chunk checkpoints. The safe worker crashes after sending 1 of 4 lines in chunk 2. On restart, `reconcile_in_flight` queries the bank for all four `DISPATCHING` lines, advances line 5 to `ACCEPTED`, returns lines 6–8 to `PENDING` and completes the batch with zero duplicate transfers.

### Try three variations

1. Skip `reconcile_in_flight` on restart, but keep deterministic `instruction_id` values and allow re-sending `DISPATCHING` lines. Verify that the bank’s idempotency filter still prevents duplicates—then explain what fails if the bank’s idempotency window expired overnight.
2. Add a `lease_epoch` check to `BankGateway.submit` or the local state update, and simulate a zombie worker trying to submit chunk 1 after recovery has started.
3. Introduce a permanent bank rejection on line 7 (`REJECTED_PERMANENT`) and verify that the remaining lines in chunk 2 still reach `ACCEPTED` without retrying line 7 infinitely.

## 7. Hands-on lab B — Cutoff-window recovery with quarantined instructions

A batch recovery must respect both safety (never blind-replay uncertain instructions) and timeliness (meet the clearing cutoff for proven-safe instructions). Save this script as `cutoff_recovery.py` and run it with Python 3.

```python
from dataclasses import dataclass

@dataclass
class Instruction:
    line_id: int
    amount_paise: int
    bank_status: str  # ACCEPTED, ABSENT, UNKNOWN

def plan_recovery(instructions: list[Instruction], minutes_to_cutoff: int, lines_per_minute: int, allow_split: bool):
    accepted = [x for x in instructions if x.bank_status == "ACCEPTED"]
    absent = [x for x in instructions if x.bank_status == "ABSENT"]
    unknown = [x for x in instructions if x.bank_status == "UNKNOWN"]

    if not allow_split and unknown:
        return {
            "met_cutoff": False,
            "replayed": 0,
            "quarantined": len(unknown),
            "delayed_safe": len(absent),
        }

    capacity = minutes_to_cutoff * lines_per_minute
    replayed = absent[:capacity]
    delayed = absent[capacity:]
    return {
        "met_cutoff": len(delayed) == 0,
        "accepted_before": len(accepted),
        "replayed": len(replayed),
        "quarantined": len(unknown),
        "delayed_safe": len(delayed),
        "total_accounted": len(accepted) + len(replayed) + len(unknown) + len(delayed),
        "replayed_paise": sum(x.amount_paise for x in replayed),
    }


batch = []
for i in range(1, 4801):
    if i <= 1838:
        status = "ACCEPTED"
    elif i <= 1858:
        status = "UNKNOWN"
    else:
        status = "ABSENT"
    batch.append(Instruction(i, 875_000, status))  # ₹8,750 each -> ₹4.20 crore total

assert sum(x.amount_paise for x in batch) == 4_200_000_000

blocked = plan_recovery(batch, minutes_to_cutoff=26, lines_per_minute=300, allow_split=False)
assert not blocked["met_cutoff"] and blocked["delayed_safe"] == 2942

split = plan_recovery(batch, minutes_to_cutoff=26, lines_per_minute=300, allow_split=True)
assert split["met_cutoff"]
assert split["accepted_before"] == 1838
assert split["replayed"] == 2942
assert split["quarantined"] == 20
assert split["total_accounted"] == 4800
print("split recovery:", split)
print("PASS")
```

Blocking the entire run on 20 unresolved instructions delays 2,942 clean merchant payouts past the 17:30 cutoff. Splitting the batch isolates the 20 uncertain instructions for bank inquiry while clearing 99.6% of the batch on time with exact line and amount conservation.

Extend the model by reducing `minutes_to_cutoff` to 8 minutes (capacity 2,400 lines) and sorting `absent` lines by merchant SLA tier or amount descending so the highest-priority payouts clear before the window closes.

## 8. Five interview questions and model answers

### 1. A settlement worker crashed halfway through a 5,000-line payout file. What is your first action?

I would freeze automated retries and fence the batch lease so no second worker restarts from offset zero. Then I would reconcile local checkpoints against the sponsor bank’s acknowledgment records to partition every line into confirmed accepted, confirmed unreceived and uncertain before sending anything again.

### 2. Why is a database transaction insufficient to make batch payout processing atomic?

The sponsor bank lives outside our database transaction boundary. A worker can crash after the bank accepts an instruction and before our local commit completes. I would use write-ahead intent (`DISPATCHING`) paired with deterministic end-to-end idempotency keys and startup reconciliation against the bank’s status API.

### 3. How should you construct an idempotency key for a payout instruction?

I would derive it deterministically from immutable business identity—such as `batch_id` plus `payout_line_id`—rather than generating a random UUID per retry attempt. I would also verify the bank’s idempotency retention window and confirm how duplicate submissions are reported back.

### 4. Twenty lines in a crashed chunk have unknown bank status and cutoff is 25 minutes away. What do you do?

I would never blind-replay the 20 uncertain lines because duplicate disbursement carries immediate principal loss. I would move them to a quarantined state for bank status inquiry and treasury sign-off, while replaying the confirmed-unreceived lines immediately so the remaining merchants do not miss the clearing cutoff.

### 5. What causes a batch worker to OOM mid-file, and how do you prevent it?

Workers commonly load the entire manifest or accumulate every external response payload in memory until a single end-of-batch commit. I would stream fixed-size chunks, commit each chunk’s checkpoint and acknowledgments durably, cap concurrency and test restart recovery under forced mid-chunk kills.

## 9. Closing the incident

The next settlement dashboard tracks four figures instead of one progress bar: lines confirmed accepted, lines currently `DISPATCHING`, lines quarantined for inquiry and projected completion minutes before clearing cutoff.

Before the next month-end payout, the team runs a staging drill that kills the worker pod mid-chunk with `SIGKILL`. The replacement pod acquires a higher `lease_epoch`, reconciles the in-flight chunk against the mock clearing gateway, skips the accepted subset and finishes the remaining chunks with zero duplicate transfers.

**Next chapter — A Global Payment Platform Suffered a Multi-System Outage.** An availability-zone impairment triggers primary failover, stale caches, retry amplification and forty-seven simultaneous alerts during peak settlement hours, testing incident command and business continuity together.

## Technical references

- [AWS Builders’ Library — Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [ISO 20022 — Message definitions (pain.001, pain.002, camt.056)](https://www.iso20022.org/iso-20022-message-definitions)
- [PostgreSQL 17 — SELECT locking clauses (`FOR UPDATE SKIP LOCKED`)](https://www.postgresql.org/docs/17/sql-select.html)
- [Stripe API Reference — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Martin Kleppmann — How to do distributed locking (fencing tokens)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
