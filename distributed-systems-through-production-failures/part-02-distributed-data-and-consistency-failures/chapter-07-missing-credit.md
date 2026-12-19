# Chapter 7 — Money Debited but Never Credited

*Distributed Systems Through Production Failures · Part 2 — Distributed Data and Consistency Failures*  
**Bhawani Shanker**

At 07:40, a parent sends ₹8,000 to a student wallet. The sender’s available balance falls from ₹12,000 to ₹4,000. The student is still standing at the college payment counter, refreshing a wallet that shows ₹500.

The support console says “Debit successful.” The destination service says “Transfer not found.” A recovery job is scheduled to refund every transfer older than fifteen minutes.

At 07:54, the destination queue starts moving again.

Should the engineer let the refund job run?

This fictional incident follows a domestic transfer between two independently operated wallets. The systems share a transfer protocol and maintain separate ledgers. All amounts and service targets are illustrative. The critical decision is whether a delayed credit can still take effect after the platform returns funds to the sender.

## 1. Follow the obligation between ledgers

The source wallet and student wallet were built by different teams. Each service owns its database. A source transaction can update the sender’s account and write a message for delivery. It cannot commit a change in the destination database.

```mermaid
flowchart TD
    C[Sender] --> S[Source wallet]
    S --> A[(Source ledger and outbox)]
    A --> Q[Transfer queue]
    Q --> W[Student wallet]
    W --> B[(Destination ledger)]
    W --> N[Completion notification]
    N --> S
    R[Age-based refund job] --> S
```

The two services exchange a stable identifier, TR-617. The source records a balanced journal entry moving ₹8,000 from the sender into a transfer clearing account. The student wallet is expected to record the corresponding incoming amount against its own clearing account. For the example we follow customer balances and a single logical amount in transit. Actual inter-wallet settlement can involve additional assets, liabilities and settlement accounts.

A transfer can be locally balanced on the source ledger while remaining incomplete for the customer. A successful database commit confirms one step.

### Define the outcomes before debugging

| Outcome | Sender available | Student available | Amount in transit |
|---|---:|---:|---:|
| Before TR-617 | ₹12,000 | ₹500 | ₹0 |
| Debit committed, credit outstanding | ₹4,000 | ₹500 | ₹8,000 |
| Credit committed | ₹4,000 | ₹8,500 | ₹0 |
| Debit compensated before credit | ₹12,000 | ₹500 | ₹0 |
| Both credit and compensation applied | ₹12,000 | ₹8,500 | ₹0 |

The first four rows account for ₹12,500 in the simplified model. The last row gives the two customers ₹20,500 of available value. The institutions must absorb or recover ₹8,000. A recovery action intended to help the sender can create a second financial incident.

The customer-facing contract allows exactly one terminal disposition for an accepted debit. Either the destination receives the funds or the source releases them back to the sender. In a nonterminal state, the platform must know who owns the next action and how long the transfer has been waiting.

## 2. Fifteen minutes of conflicting evidence

The destination introduces a new validation dependency for student accounts. Requests queue while that dependency times out. The source continues to accept transfers because it has a durable queue and capacity to store pending instructions.

| Time (UTC) | Observation | What it proves |
|---|---|---|
| 07:40:00 | Source ledger commits TR-617 | Sender funds moved to clearing |
| 07:40:02 | Broker acknowledges the credit command | A transport accepted the message |
| 07:41:30 | Student checks the balance | No visible increase at that instant |
| 07:45:00 | Destination status lookup returns no record | No known result at the queried store |
| 07:50:00 | Oldest unprocessed message exceeds ten minutes | Delivery is delayed |
| 07:53:00 | Incident lead suspends age-based refunds | Prevent a possible credit and refund overlap |
| 07:54:00 | Destination validation recovers | Workers can resume |
| 07:54:57 | Destination commits the credit | Funds become available to the student |
| 07:55:04 | Completion reaches the source | Source tracking becomes current |

At 07:55:00 the age-based job would still have seen a pending source record. The destination had already committed the credit. Even extending the threshold to thirty minutes would only move the race to a later time.

### What customer support can safely promise

Support can confirm the debit, quote the transfer ID and say the recipient credit is being checked. It should avoid promising an automatic refund at an exact time unless the platform can establish that further credit is impossible.

The queue delay also affects students who have already retried. Two accepted transfers with different IDs require a separate review of customer intent. Solving the stuck workflow for TR-617 cannot identify whether TR-618 was an intended second transfer.

## 3. Locate the last durable step

An engineer opens a dashboard showing 2,400 pending source transfers. The temptation is to replay all 2,400 commands. First determine how many are already complete elsewhere.

### Step 1 — Reconcile the transfer population

Take an immutable extract of the source debit population up to a recorded cutoff. Obtain destination outcomes and source compensation records for the same identities. Record the time and freshness of each extract. A delayed completion feed can make an otherwise healthy transfer appear incomplete.

The following query runs against prepared reconciliation tables. Each table has one summary per transfer ID and currency. The preparation step has already identified duplicate postings and amount mismatches for separate investigation.

```sql
SELECT s.transfer_id, s.amount_minor, s.currency,
       d.decision, r.compensation_id,
       CASE
         WHEN d.decision = 'credited' AND r.compensation_id IS NOT NULL
           THEN 'both_effects'
         WHEN d.decision = 'credited' THEN 'complete_source_tracking'
         WHEN d.decision = 'cancelled' AND r.compensation_id IS NULL
           THEN 'review_compensation'
         WHEN d.decision = 'cancelled' THEN 'returned'
         WHEN r.compensation_id IS NOT NULL THEN 'refund_without_proof'
         ELSE 'unresolved'
       END AS action
FROM source_debits AS s
LEFT JOIN destination_decisions AS d USING (transfer_id, currency)
LEFT JOIN source_returns AS r USING (transfer_id, currency)
WHERE s.accepted_at < $1;
```

Run the reverse comparison as well. A source-driven join cannot find orphan destination credits. A mismatched currency can appear as two orphans if the comparison uses currency in the join key. Compare identity separately to distinguish those cases.

### Step 2 — Separate the queues

An illustrative breakdown of the 2,400 pending transfers looks like this.

| Evidence | Count | Next action |
|---|---:|---|
| Destination credit exists, completion missing | 1,100 | Repair the source’s view |
| Credit command waiting in the broker | 850 | Resume controlled delivery |
| Source committed, command never dispatched | 360 | Recover durable dispatch records |
| Destination has a final cancellation decision | 70 | Verify and compensate once |
| Conflicting or incomplete records | 20 | Assign manual investigation |

The counts sum to 2,400. The team also sums values by currency and classification. A low-count category can contain most of the unsettled value. The oldest transfer and the largest transfer may deserve different escalation owners.

A queue acknowledgement cannot establish that application code ran. A worker log saying “processing” cannot establish a commit. A local outbound event marked sent cannot establish the remote result. At every boundary ask which record would remain after a process restart.

### Step 3 — Replay the dangerous ordering

```mermaid
sequenceDiagram
    participant S as Source
    participant Q as Delayed queue
    participant D as Destination
    participant J as Refund job
    S->>Q: Credit TR-617
    J->>D: Look up TR-617
    D-->>J: No record yet
    Q->>D: Deliver TR-617
    D->>D: Commit student credit
    J->>S: Return sender funds
    D-->>S: Credit completed
```

Even a lookup against the destination primary can return a perfectly accurate absence just before a credit arrives. Stronger reads eliminate some stale evidence. They do not reserve the right to cancel a future write.

The defect is a gap between observation and authority. The refund job observes an old transfer and a missing destination record. It has no authority over the delayed command.

## 4. Contain the backlog without creating money

### Stop competing repairs

Pause the age-based job and any manual action that can refund a transfer without destination evidence. Preserve the backlog. Record the last job checkpoint and identify refunds already in flight. A scheduler marked paused can still have active worker leases.

Do not pause every destination task blindly. If destination workers can safely deduplicate credits by transfer ID, allowing known-good deliveries to complete reduces the number of uncertain transfers. If existing refunds might conflict, quarantine those identities or hold the affected partition until the platform can separate them.

### Decide whether to complete or compensate

When a student account is active and a delayed command remains valid, the simplest recovery may be to finish the credit. Resume delivery with a measured rate, reconcile completed operations and repair missing notifications.

If the student account has closed, an incoming transfer must be rejected or redirected through an approved process. For this example the destination can permanently cancel a given transfer ID. Once that decision is durable and all posting paths honor it, the source can return the money.

Where the destination provides neither authoritative finality nor a safe cancellation protocol, keep the transfer unresolved. Escalate to the responsible operations team. A provisional customer credit, if permitted by business policy, is a distinct risk-bearing action with its own accounting and recovery process.

### Check the rate of recovery

Suppose 850 credit commands are queued. The service can complete 12 per second while new arrivals consume eight per second. The backlog drains at four per second, so the ideal lower bound is 212.5 seconds. If account validation slows and capacity falls to eight per second, the backlog stops shrinking.

Track completion rate, queue age and rejections together. An empty queue can mean every message moved to a dead-letter store. The financial recovery criterion is the number and value of transfers with a verified disposition.

## 5. Turn cancellation into a durable decision

A saga coordinates several local transactions and records how to continue or compensate when a step fails. The essential design choice here is to let one authority decide whether the destination may credit TR-617.

```mermaid
stateDiagram-v2
    [*] --> Debited
    Debited --> AwaitingDecision: Dispatch credit
    AwaitingDecision --> AwaitingDecision: Timeout or retry
    AwaitingDecision --> Credited: Destination confirms credit
    AwaitingDecision --> Cancelled: Destination confirms cancellation
    Cancelled --> Returned: Source posts compensation
    Credited --> [*]
    Returned --> [*]
```

The destination accepts two commands. Both contain the same transfer ID and validated business fields. One requests a credit. The other requests a permanent cancellation. A unique decision row serializes the two operations.

If the credit wins, its transaction records the decision, posts the recipient credit and enqueues a result. A later cancellation returns the existing credit outcome. If cancellation wins, it writes a durable cancelled record even when no credit request has arrived yet. A delayed credit finds that record and cannot post.

### Enforce the decision in the destination database

The following schema assumes transfer IDs are unique within the issuing platform and every command authenticates its issuer.

```sql
CREATE TABLE incoming_decision (
    issuer text NOT NULL,
    transfer_id text NOT NULL,
    recipient_id bigint NOT NULL,
    amount_minor bigint NOT NULL CHECK (amount_minor > 0),
    currency text NOT NULL,
    outcome text NOT NULL CHECK (outcome IN ('credited','cancelled')),
    PRIMARY KEY (issuer, transfer_id)
);
```

A destination handler validates the command and starts a local transaction. It attempts a conditional insert.

```sql
INSERT INTO incoming_decision
    (issuer, transfer_id, recipient_id, amount_minor, currency, outcome)
VALUES ($1, $2, $3, $4, $5, $6)
ON CONFLICT (issuer, transfer_id) DO NOTHING
RETURNING outcome;
```

For a newly inserted credit decision the handler must write its balanced journal, validate that the account is eligible under appropriate concurrency control and store the outgoing result in the same transaction. If any step fails, the inserted decision rolls back too. A terminal business rejection can be recorded through a controlled cancellation path.

On a conflict, retrieve the committed decision using a fresh statement under Read Committed, compare the immutable request fields and return the recorded result. A mismatch is an exception. Never update an existing cancellation into a credit merely because the new command arrived later.

Retain cancellation records for as long as an old command can reappear, including replays from backups. Once a key is retired, the protocol needs a separate rule for rejecting expired commands. An indefinitely replayable message paired with a short-lived cancellation record can recreate the original failure years later.

### Make the compensation a first-class posting

At the source, a compensation references TR-617 and the original debit journal. A unique compensation identity prevents duplicate deliveries of the cancellation result from returning the money twice. The same local transaction records the return, updates source tracking and stores a completion event.

A compensation is a new financial event. Restoring an earlier balance value would overwrite unrelated activity. If the sender deposits ₹2,000 while waiting, their balance becomes ₹6,000. Adding back ₹8,000 yields ₹14,000. Resetting it to the original ₹12,000 would erase the deposit.

## 6. Orchestration, choreography and ownership

```mermaid
flowchart TD
    A[Transfer API] --> O[Durable transfer coordinator]
    O --> S[Source ledger]
    S --> X[Debit evidence]
    X --> O
    O --> D[Destination decision service]
    D --> T[(Decision and recipient journal)]
    D --> O
    O --> R[Reconciliation and exception queue]
    R --> H[Operations review]
```

An orchestrator stores the workflow state, schedules retries and asks the destination for its durable decision. A restart recovers outstanding work from storage. A coordinator lease alone cannot prevent duplicate network messages, so each ledger still enforces its own operation identity.

With choreography the source emits a debit event, the destination reacts and publishes its result, and the source consumes the result. The workflow can be efficient and loosely coupled. Operators still need a way to reconstruct a transfer across services and recover missing steps.

| Choice | Benefit | Cost |
|---|---|---|
| Durable orchestration | One place to inspect timers, ownership and pending steps | Coordinator state and availability require maintenance |
| Event choreography | Services evolve around local events | Tracing and versioning cross-service transitions require care |
| One ledger transaction | Simpler atomic movement when both accounts share a database | May conflict with independent ownership or isolation requirements |
| Permanent destination cancellation | Delayed messages cannot revive cancelled transfers | Durable identity retention and universal enforcement are necessary |

Before implementing a saga, check whether the two balances truly require independent ownership. A transfer inside one ledger may be simpler and safer as a single local transaction. Adding a coordinator to that design introduces failure boundaries the business may never have needed.

## 7. Hands-on lab A — Enumerate credit and cancellation races

Save the following program as `transfer_race.py` and run it with Python 3. The sender has already been debited. The two commands are each delivered twice. We explore every unique ordering of two credits and two cancellation attempts.

The unsafe implementation returns the sender’s money on timeout. It already deduplicates credits and refunds individually. Predict whether that is sufficient.

```python
from itertools import permutations

def run(schedule, safe):
    sender, student = 4000, 500
    credited = returned = False
    decision = None
    for command in schedule:
        if safe and decision is None:
            decision = command
        if command == "C" and not credited:
            if not safe or decision == "C":
                student += 8000
                credited = True
        if command == "X" and not returned:
            if not safe or decision == "X":
                sender += 8000
                returned = True
    return sender, student, credited, returned

schedules = sorted(set(permutations("CCXX")))
assert len(schedules) == 6
for schedule in schedules:
    unsafe = run(schedule, False)
    safe = run(schedule, True)
    print("".join(schedule), "unsafe", unsafe, "safe", safe)
    assert unsafe[:2] == (12000, 8500)
    sender, student, credited, returned = safe
    assert credited != returned
    assert sender + student == 12500
    assert credited == (schedule[0] == "C")
print("PASS")
```

Every unsafe schedule eventually performs both effects because the two handlers enforce different uniqueness rules. The safe model chooses one disposition and rejects its opposite.

The model collapses the destination decision and the source’s response into one action. Production can lose the cancellation response after the destination has committed it. The next exercise separates those steps.

## 8. Hands-on lab B — Crash after the destination decision

Save this independent example as `resume_transfer.py`. It models a coordinator restart by discarding its in-memory knowledge. Two dictionaries stand in for durable services that survive the coordinator.

```python
destination = {}
returns = {}
available = {"sender": 4000, "student": 500}

def decide(key, requested):
    if key in destination:
        return destination[key]
    destination[key] = requested
    if requested == "credited":
        available["student"] += 8000
    return requested

def consume(key, decision):
    if decision == "cancelled" and key not in returns:
        returns[key] = 8000
        available["sender"] += 8000

key = "TR-617"
decide(key, "cancelled")  # Reply disappears here.
assert available == {"sender": 4000, "student": 500}

# Original credit arrives late, after the coordinator has restarted.
actual = decide(key, "credited")
assert actual == "cancelled"
available["sender"] += 2000  # A separate deposit.
for _ in range(3):
    consume(key, decide(key, "cancelled"))

assert available == {"sender": 14000, "student": 500}
assert returns == {"TR-617": 8000}
print(destination, returns, available)
print("PASS")
```

The repeated cancellation requests recover the original decision. The source applies one return despite three deliveries. The independent deposit survives because compensation adds a new posting.

The dictionaries represent atomic local operations for this exercise. In a real service, crashing between recording the return and crediting the sender would leave a permanent gap unless both changes committed together.

### Try three variations

1. Let the credit reach the destination first. Confirm that cancellation returns the credit outcome and no compensation entry is created. With the independent deposit, the sender should have ₹6,000 and the student ₹8,500.
2. Remove the cancelled record immediately before delivering the delayed credit. Observe the failure and identify which retention assumption the original design relied on.
3. Add a second transfer ID with a different amount. Change the model to store the amount and recipient alongside the decision. Reject a repeated ID whose payload differs, even if the requested outcome is unchanged.

## 9. Five interview questions and model answers

### 1. A debit succeeded and the credit service returned a timeout. Should we compensate?

I would classify the destination outcome as unknown. I would look up the transfer by stable ID and determine whether delivery remains possible. I would compensate only after obtaining an authoritative cancellation or another final outcome that excludes a later credit.

### 2. Why is a strongly consistent lookup insufficient before refunding?

The lookup can correctly report no credit while a valid command remains in flight. A credit can commit immediately afterward. The destination must serialize cancellation and credit against the same durable identity or supply an equivalent finality guarantee.

### 3. Can we recover by putting the sender’s balance back to its previous value?

That overwrites unrelated deposits and withdrawals. I would create a uniquely identified compensating journal entry referencing the original debit and verify both the posting and resulting clearing balance.

### 4. What happens if the saga coordinator crashes after sending a cancellation?

A replacement coordinator retrieves the recorded workflow, asks the destination for its durable decision and resumes the appropriate step. The source compensation must tolerate repeat delivery. I would test crashes before and after each local commit.

### 5. The transfer queue is empty. How do we know the incident is over?

I would reconcile every accepted debit against destination credits, verified cancellations and source returns. I would review orphan credits, duplicate postings, value by currency and the age of unresolved transfers. An empty delivery queue is only transport evidence.

## 10. Closing the incident

At 07:55:04 the source receives the student wallet’s completion event. The student can pay the college. The sender sees a completed transfer. The suspended job never returns the same ₹8,000.

The most important change in the runbook is a new question attached to every proposed compensation. What prevents the original instruction from taking effect afterward?

**Next chapter — Customer Sees an Outdated Account Balance.** Both ledgers agree and the confirmation is correct. A customer opens another screen and sees the money missing again.

## Technical references

- [AWS Prescriptive Guidance — Saga orchestration](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)
- [Microsoft Azure Architecture Center — Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)
- [PostgreSQL 17 — Conflict handling in INSERT](https://www.postgresql.org/docs/17/sql-insert.html)
- [PostgreSQL 17 — Transaction isolation](https://www.postgresql.org/docs/17/transaction-iso.html)
- [AWS Prescriptive Guidance — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
