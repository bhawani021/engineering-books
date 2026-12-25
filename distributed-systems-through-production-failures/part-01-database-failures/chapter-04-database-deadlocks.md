# Chapter 4 — Database Deadlocks During Peak Traffic

*Distributed Systems Through Production Failures · Part 1 — Database Failures*  
**Bhawani Shanker**

At 18:00, a marketplace starts its evening payouts. At 18:01, a merchant approves a refund. The customer sees “Refund pending.” The merchant’s payout completes.

At 18:03, the on-call engineer finds two copies of the same error in the refund logs. Both point to an update by primary key. On a copy of the production database, the update finishes in less than a millisecond.

“Which account was the refund trying to update?”

“The settlement account.”

“And which account did it already own?”

That second question changes the investigation. A trace of the slow statement shows where a transaction stopped. To understand a deadlock, the team also needs to recover what each transaction did **before** it stopped.

This fictional incident uses PostgreSQL 17 and a simplified marketplace ledger. All times, identifiers and operational measurements are illustrative. The two labs follow the same pair of transfers, first through a small scheduling model and then through two real database sessions.

## 1. Two transfers in opposite directions

The marketplace keeps a settlement balance and a merchant balance. A payout moves available funds from settlement to the merchant. A refund moves funds from the merchant back to settlement, where a separate workflow can arrange the customer credit.

The balance transfer and the external credit have different completion states. A successful internal transfer means the platform has reserved the money for the refund. The processor still has to confirm the customer credit.

```mermaid
flowchart TD
    S[Evening scheduler] --> P[Payout worker]
    M[Merchant portal] --> R[Refund service]
    P --> D[(PostgreSQL primary)]
    R --> D
    D --> A[Account balances]
    D --> J[Transfer journal]
    D --> O[Pending refund events]
    O --> W[Delivery worker]
    W --> X[Payment processor]
```

Each service opens a transaction, claims a unique operation ID, debits the source and credits the destination. It records the transfer in the journal. The refund service also records an event for delivery after commit. The database commits these changes together.

The payout and refund have distinct operation IDs. Both operations are legitimate. Suppressing one as a duplicate would leave a business obligation unfulfilled.

| Account | ID | Opening balance | Role in payout P-71 | Role in refund R-82 |
|---|---:|---:|---|---|
| Settlement | 101 | ₹10,000 | Debit ₹1,000 | Credit ₹250 |
| Merchant | 202 | ₹2,000 | Credit ₹1,000 | Debit ₹250 |

The service stores amounts as integer paise. The two accounts use the same currency. For clarity, the examples omit fees, currency conversion and other merchants.

### Work out the expected result

If both operations commit once, account 101 holds ₹9,250 and account 202 holds ₹2,750. If only the payout commits, the balances are ₹9,000 and ₹3,000. If only the refund commits, they are ₹10,250 and ₹1,750.

Every one of those outcomes totals ₹12,000. Even processing the payout twice would preserve that total.

**Conservation of money is one check. Proving that each authorized transfer happened exactly once requires its identity, direction and amount.**

## 2. Why the failure appears at six o’clock

The previous payout worker processed one merchant at a time. A release increases worker concurrency and brings forward a batch that used to run after most merchants had closed. The refund service has followed the same debit-first convention for months.

Both teams regard the convention as a safeguard. If the source lacks funds, they want to reject the transfer before touching the destination. Each service uses a conditional update like this one.

```sql
UPDATE accounts
SET balance_paise = balance_paise - $1
WHERE account_id = $2
  AND balance_paise >= $1
RETURNING balance_paise;
```

The application checks that the amount is positive and that exactly one row came back. On success it issues a second update to credit the destination. Both statements run inside the same explicit transaction. The first update retains its row lock while the second runs.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 18:00 | Evening payout concurrency increases | Monitor batch completion and refund latency |
| 18:01 | R-82 remains pending while P-71 completes | Look up both operation IDs |
| 18:03 | Several workers log SQLSTATE 40P01 | Group failures by operation and database transaction |
| 18:05 | Refund p95 rises from 180 ms to 3.4 seconds | Pause new payout claims and suppress immediate retries |
| 18:07 | Lock waits fall as existing work drains | Keep refund intake open with a visible pending state |
| 18:10 | The journal confirms P-71 and lacks R-82 | Check the refund outbox and processor history |
| 18:14 | A controlled retry commits R-82 | Verify balances and follow the external credit separately |
| 18:22 | Payouts resume with one worker and a monitored queue | Reproduce the overlap before increasing concurrency |

The incident lead also checks the earliest payout deadline and the age of the oldest refund. Reducing concurrency protects the database but delays merchants. Operations needs an estimate of how long the backlog can safely grow.

### The misleading health checks

CPU utilization stays below 40%. Storage latency looks ordinary. A probe can read both accounts. Yet workers remain occupied and the connection pool starts to queue requests.

PostgreSQL’s ordinary snapshot reads can see committed versions while another transaction updates a row. A successful read says little about whether a second writer can acquire the necessary lock. That distinction explains how a balance page can appear healthy while transfers fail.

## 3. Reconstruct the cycle

Consider one possible sequence. Session A processes the payout. Session B processes the refund. Neither has issued a commit.

| Step | Session A · P-71 | Session B · R-82 |
|---|---|---|
| 1 | Debit 101 and retain its lock | |
| 2 | | Debit 202 and retain its lock |
| 3 | Try to credit 202. Wait for B. | |
| 4 | | Try to credit 101. Wait for A. |

At step 3, B can still make progress. If B completes without needing 101, A can proceed after B ends. This is ordinary contention.

At step 4, A cannot finish until B releases 202. B cannot finish until A releases 101. Both transactions retain their first lock while waiting. Waiting longer cannot give either one a path to commit.

```mermaid
flowchart TD
    A[Payout transaction A] -->|Needs account 202| B[Refund transaction B]
    B -->|Needs account 101| A
    C[Another payout C] -->|Needs account 101| A
```

Each arrow points from a waiter to a transaction blocking it. C can suffer the longest customer-visible delay even though it sits outside the cycle. Cancelling C would remove one waiting request and leave A and B exactly where they were.

### What PostgreSQL does

After a lock wait reaches the configured deadlock check delay, PostgreSQL checks for a cycle. When it detects this deadlock, it chooses a participant to abort. The application receives SQLSTATE `40P01`. The remaining transaction can continue once the conflict clears.

In our incident B loses the first attempt. Its debit to 202 rolls back with the rest of its transaction. A can now credit 202 and commit. The application must clear the failed transaction state before reusing B’s connection. A different run can choose A instead. Business priority, transaction age and which client submitted the last statement are poor foundations for a recovery policy.

A fresh collision can occur immediately if the next pair of workers follows the same order. PostgreSQL has resolved one cycle. The application still generates the conditions for another.

### Which locks matter here?

| Operation | Relevant behavior in PostgreSQL |
|---|---|
| Ordinary SELECT | Reads a snapshot. Its table-level access-share lock can conflict with an access-exclusive operation such as some schema changes. |
| UPDATE of a balance column | Typically takes a row-level lock equivalent to FOR NO KEY UPDATE when no qualifying key changes. Another writer of that row can wait. |
| SELECT FOR UPDATE | Locks the selected rows against conflicting updates, deletes and locking reads until the transaction ends, subject to savepoint rollback. |
| UPDATE of different rows | The two statements can hold compatible table-level row-exclusive locks while modifying separate rows. Other objects can still introduce conflicts. |

An access mode with “row” in its name can refer to a table lock. When reading a deadlock report, identify the object and the conflicting operations before deciding which lock is responsible.

## 4. Find evidence before it disappears

### Step 1 — Preserve the actual deadlock report

The error reaches the application after PostgreSQL has chosen a victim. By the time an engineer opens a monitoring connection, the cycle may already have disappeared. Start with the server log and the application’s structured error fields.

```text
ERROR:  deadlock detected
DETAIL: Process 4101 waits for ShareLock on transaction 7812;
        blocked by process 4102.
        Process 4102 waits for ShareLock on transaction 7811;
        blocked by process 4101.
SQLSTATE: 40P01
```

This abbreviated example describes a wait on a transaction ID. PostgreSQL stores row-lock information in the tuple itself. A backend that encounters a conflicting row modification often waits to learn the outcome of the modifying transaction. In a lock view that dependency can appear as a transaction-ID lock.

The word `ShareLock` in this report does not establish that someone locked the entire accounts table in share mode.

Correlate the server timestamp, database, backend PID, transaction ID and application name with request traces. Look for the last successful statement on each connection as well as the failed one. Keep payment details out of general-purpose logs. An approved operation reference and a stable account token are sufficient for most reconstructions.

### Step 2 — Sample current waits

Use an authorized monitoring connection. The following query shows waiting clients in the current database and expands their immediate blockers. A left join preserves a waiter if the blocker disappears during sampling or a prepared transaction is represented by PID zero.

```sql
SELECT w.pid AS waiting_pid,
       w.application_name AS waiting_app,
       clock_timestamp() - w.query_start AS statement_age,
       w.wait_event,
       x.blocking_pid,
       b.application_name AS blocking_app,
       b.state AS blocking_state,
       clock_timestamp() - b.xact_start AS blocking_xact_age
FROM pg_stat_activity AS w
CROSS JOIN LATERAL unnest(pg_blocking_pids(w.pid))
    AS x(blocking_pid)
LEFT JOIN pg_stat_activity AS b ON b.pid = x.blocking_pid
WHERE w.datname = current_database()
  AND w.wait_event_type = 'Lock'
  AND w.backend_type = 'client backend'
ORDER BY statement_age DESC;
```

Statement age includes work before the wait. To inspect a particular outstanding request, use `pg_locks.waitstart` where available. Replace the sample PIDs with those from the current observation.

```sql
SELECT pid, locktype, mode, granted, transactionid,
       relation::regclass AS relation_name, waitstart
FROM pg_locks
WHERE pid IN (4101, 4102)
ORDER BY pid, granted, locktype;
```

A session shown as `idle in transaction` can still hold locks. Its displayed query may be the last statement it ran. Check the age of the open transaction and the application trace. A worker might be waiting for an HTTP response while holding a row needed by dozens of other requests.

Frequent calls to `pg_blocking_pids` also have a cost. Sample the relevant sessions at a sensible interval. A queue can include dependencies on earlier waiters as well as current lock holders.

### Step 3 — Count incidents without counting every log line

```sql
SELECT datname, deadlocks, xact_commit, xact_rollback, stats_reset
FROM pg_stat_database
WHERE datname = current_database();
```

Suppose the deadlock counter rises from 41 to 59 over three minutes with no reset. The database detected 18 deadlocks, averaging six per minute. Application dashboards show 27 error entries because the service and worker both logged some exceptions. Five operation IDs appear more than once.

The incident lead reports three numbers separately. How many cycles did the database detect? How many unique business operations encountered one? How many still need action? Only the last number tells the recovery team how much customer work remains.

### Step 4 — Distinguish errors that look alike

| SQLSTATE | Meaning | First response |
|---|---|---|
| `40P01` | Deadlock detected | Roll back the failed attempt, investigate the cycle and consider a bounded transaction retry |
| `40001` | Serialization failure | Recompute the transaction from fresh reads and retry when safe |
| `55P03` | Lock unavailable, including NOWAIT or a lock timeout | Check the caller’s wait policy and current blockers |
| `57014` | Query cancelled, including a statement timeout | Inspect the message and cancellation source |
| `25P02` | Current transaction is already in a failed state | Find the earlier error and roll back before sending more work |

A short `lock_timeout` can interrupt a wait before deadlock detection runs. A dashboard showing fewer deadlock errors alongside more lock timeouts might reflect a change in which error arrives first. Compare completion rates and wait duration before calling that an improvement.

## 5. Recover the business operation

### Contain the source of repeated collisions

Pause new batch claims and stop overlapping retry loops. Let healthy transactions finish. Preserve enough worker capacity for interactive requests and reconciliation. If a long-lived session continues to block progress, verify its identity, owner, current transaction and business impact before intervening.

Cancelling a statement in an idle session cannot close an open transaction. Ask the owner to roll it back. Where the owner is unavailable, an authorized operator may need to terminate the verified session after assessing the consequences. Restarting the database would interrupt unrelated transfers.

### Reconcile P-71 and R-82

The payout journal contains one committed P-71 for ₹1,000. The corresponding debit and credit match. R-82 has an accepted request in the intake system but no committed transfer or outbox event. The processor has no matching customer credit. The failed attempt is accounted for by the deadlock report.

The team resubmits R-82 with its original operation ID through the normal transfer service. A fresh transaction checks current funds and applies the transfer. The delivery worker subsequently sends the refund event with a stable processor idempotency key.

| Evidence | Action |
|---|---|
| Matching committed journal entry and completed delivery | Return the recorded outcome |
| Committed journal entry and undelivered event | Resume delivery without moving the money again |
| Confirmed aborted transaction and no committed operation | Retry the whole operation if current business rules permit |
| Client lost the response during COMMIT | Resolve the outcome through the authoritative operation record and the same unique key |
| Same key with a different amount or destination | Reject the conflicting request and investigate |

A lost connection during commit deserves special care. The server might have committed before the client disconnected. A lookup can also race an earlier attempt that is still finishing. Use a database-enforced unique operation key in the same transaction as the transfer. A preliminary check for absence alone cannot prevent duplicates.

### Set a retry budget

A reasonable starting policy for this example allows three attempts in total, with a randomized delay before each retry and a single end-to-end deadline. The transaction wrapper below is pseudocode. It assumes that leaving the transaction context commits on success, rolls back on failure and releases the connection before sleeping.

```python
# Pseudocode. The database adapter exposes SQLSTATE on DatabaseError.
def post_with_retry(request, deadline):
    for attempt in range(3):
        require_time_remaining(deadline)
        try:
            with transaction(deadline=deadline) as tx:
                result = post_once(tx, request)
            return result
        except DatabaseError as error:
            if error.sqlstate not in {"40P01", "40001"} or attempt == 2:
                raise
            delay = uniform(0, 0.050 * (2 ** attempt))
            if monotonic() + delay >= deadline:
                raise
            sleep(delay)
```

The retry includes the operation claim, reads, balance checks, both writes and the event. Assume a competing transfer consumes the remaining balance while the first attempt rolls back. A fresh attempt may legitimately fail for insufficient funds. Reusing an earlier approval would violate the account rule.

The wrapper handles known transaction aborts. An ambiguous commit follows the reconciliation path. The API, queue consumer and database wrapper must agree on which layer owns retries. Three attempts at each of three nested layers can multiply one request into 27 attempts.

## 6. Change the acquisition order

The two teams had implemented the same rule, “debit first.” The rule describes a business role. The settlement account plays opposite roles in the two transfers. The fix is to give every writer the same order over stable account identities.

For both P-71 and R-82, lock 101 before 202. After acquiring both locks, debit the original source and credit the original destination. **Sort the lock requests. Keep the transfer instructions intact.**

```mermaid
sequenceDiagram
    participant A as Payout
    participant D as PostgreSQL
    participant B as Refund
    A->>D: Lock 101
    B->>D: Request 101
    Note over B: Waiting without holding 202
    A->>D: Lock 202
    A->>D: Transfer 101 to 202 and commit
    D-->>B: Grant 101
    B->>D: Lock 202
    B->>D: Transfer 202 to 101 and commit
```

### Implement one shared posting path

Validate the request, including a positive amount, distinct accounts and compatible currencies. Within the transaction, claim the operation key and compare the immutable request fields on a duplicate. For a new transfer, execute the following two point lookups in sequence. Here `$1` is the source and `$2` the destination.

```sql
SELECT account_id, balance_paise FROM accounts
WHERE account_id = LEAST($1, $2)
FOR UPDATE;

SELECT account_id, balance_paise FROM accounts
WHERE account_id = GREATEST($1, $2)
FOR UPDATE;
```

Require one result from each lookup. Check current eligibility and available funds while holding both locks. Apply the debit and credit, verify the affected rows, write the journal and enqueue any required event in the same transaction. Commit before making a network call.

Two explicit lookups make the order easy to inspect. A single `UPDATE ... WHERE account_id IN (101, 202)` offers no guarantee that the executor will visit those IDs in the order they appear in the text.

### Why the ordering rule works

Suppose a transaction holds account 101 and waits for 202. If the holder of 202 is also waiting for another account, that next account must have an ID greater than 202. Following the chain can only lead to larger IDs. A cycle would require a step back to a smaller ID.

That argument assumes every participant follows the rule and acquires the required lock strength from the outset. Two transactions can still deadlock if both take compatible shared locks on one row and then each tries to upgrade. Triggers, foreign keys, journal keys and maintenance jobs can introduce other dependencies.

```mermaid
flowchart TD
    P[Payout worker] --> T[Shared posting routine]
    R[Refund service] --> T
    T --> K{Operation key claimed?}
    K -->|Existing| E[Verify payload and return recorded state]
    K -->|New| L[Lock accounts in ascending ID order]
    L --> V[Validate balances and transfer direction]
    V --> C[Commit balances, journal and outbox together]
    C --> D[Deliver event with stable key]
```

For a batch involving many accounts, establish the complete set before acquiring any account locks, or split the batch into smaller independent transactions where the business permits. Sorting each pair separately inside one long transaction can still acquire 202 before 101 across two successive pairs.

## 7. Choose a concurrency strategy

### Isolation and locking answer different questions

Isolation controls which concurrent effects a transaction can observe and which outcomes are permitted. Lock ordering governs how competing writers acquire resources. Changing isolation alone leaves the opposing update sequences in place.

| PostgreSQL isolation level | What matters for these transfers |
|---|---|
| Read Uncommitted | PostgreSQL treats this as Read Committed. It provides no shortcut around conflicting writes. |
| Read Committed | Each statement obtains a fresh snapshot. A waiting update can recheck its condition against the newly committed row version. |
| Repeatable Read | A stable snapshot supports consistent reads. Trying to modify a row changed by a concurrent transaction since that snapshot can produce a serialization failure. |
| Serializable | Successful transactions must have an outcome consistent with some serial execution. The application must handle serialization failures as well as possible deadlocks. |

Consider a different rule. Two merchant reserves together must retain at least ₹500. Each holds ₹500. Two workers independently read ₹1,000 and withdraw ₹400 from different rows. Both can pass their own checks and leave ₹200 combined. They never need to wait for the same row.

This is a write-skew problem. Ordering only the rows each worker writes leaves the shared rule exposed. Lock both reserves before evaluating the rule under Read Committed, or use a suitable shared guard or Serializable transaction with retries. Test the invariant under concurrent withdrawals.

### Optimistic versus pessimistic locking

Pessimistic locking reserves the rows before deciding. It is useful when the service expects conflicts and can finish quickly once it holds the locks. Optimistic concurrency records a version during the read and makes the update conditional on that version.

```sql
UPDATE accounts
SET balance_paise = balance_paise - $1,
    version = version + 1
WHERE account_id = $2
  AND version = $3
  AND balance_paise >= $1
RETURNING version;
```

This alternative assumes a version column and participation by every writer. Zero returned rows can mean a stale version, a missing account or insufficient funds. Roll back any partial transfer and diagnose the outcome. An optimistic update still acquires a write lock. Two such updates in opposite order can still deadlock.

For a heavily used settlement account the ordered design can leave a substantial queue. Measure lock-hold time, queue age and completed transfers per second. Moving independent work outside the transaction can shorten the queue. Partitioning balances requires a separate design for liquidity and reconciliation.

A queue consumer may use `SKIP LOCKED` to claim another independent job. Skipping a locked account and posting only the other side of a transfer would corrupt the ledger. A caller using `NOWAIT` must also handle immediate failure and decide when to reschedule.

## 8. Hands-on lab A — Explore every two-worker schedule

The first lab uses Python 3 with no external packages. Save the block as `lock_order.py` and run `python3 lock_order.py`. The program explores every possible next successful lock acquisition. A worker commits immediately after acquiring its second lock.

This is a scheduling model. It has two exclusive resources, no timeouts, no lock upgrades and no database engine. If unfinished workers have no possible move, the model has found a deadlock. Predict which first two acquisitions cause that outcome.

```python
transfers = {"P": (101, 202, 100000), "R": (202, 101, 25000)}
opening = {101: 1000000, 202: 200000}
expected = {101: 925000, 202: 275000}

def explore(ordered):
    paths = []
    def visit(done, held, balances, trace):
        if len(done) == len(transfers):
            assert balances == expected
            paths.append(("commit", trace))
            return
        moved = False
        for name, (source, target, amount) in transfers.items():
            if name in done:
                continue
            keys = [source, target]
            if ordered:
                keys.sort()
            key = keys[int(name in held)]
            if key in held.values():
                continue
            moved = True
            steps = trace + [f"{name} locks {key}"]
            locks = held.copy()
            if name not in held:
                locks[name] = key
                visit(done, locks, balances, steps)
            else:
                # Both locks are ours. Apply the original direction.
                updated = balances.copy()
                assert updated[source] >= amount
                updated[source] -= amount
                updated[target] += amount
                assert sum(updated.values()) == sum(opening.values())
                del locks[name]
                visit(done | {name}, locks, updated, steps + [name + " commits"])
        if not moved:
            paths.append(("deadlock", trace))

    visit(set(), {}, opening, [])
    for outcome, steps in paths:
        print(outcome, "->".join(steps))
    return sorted(outcome for outcome, _ in paths)

assert explore(False) == ["commit", "commit", "deadlock", "deadlock"]
assert explore(True) == ["commit", "commit"]
print("PASS")
```

### Interpret the paths

When P acquires 101 and R acquires 202, neither can take the remaining lock. Starting with R produces the same cycle in reverse chronological order. If either worker gets both resources first, it commits and releases them.

With ordering enabled, both workers initially request 101. Once one succeeds, the other has no successful move until the first commits. The model omits failed attempts to acquire a busy lock because they leave its state unchanged.

Two deadlocked paths out of four do **not** imply a 50% production failure rate. Real scheduling depends on arrival times, execution duration and the distribution of account pairs. The model establishes that a failure is reachable and that this particular cycle disappears under the new rule.

## 9. Hands-on lab B — Reproduce a PostgreSQL deadlock

Use Docker and three local terminals. Terminal A and terminal B hold separate database sessions. Terminal C starts the disposable database and observes waits. No host directory or published port is needed. The lab uses a local-only demonstration password and synthetic balances.

### Step 1 — Start the database in terminal C

```bash
docker run --rm -d --name ch4-lock-lab --network none \
  -e POSTGRES_PASSWORD=local_demo_only postgres:17
```

Wait for startup to finish. Run the following check until it reports that the server accepts connections over local TCP inside the container. Then run the setup once.

```bash
docker exec ch4-lock-lab pg_isready -h 127.0.0.1 -U postgres
```

```bash
docker exec -i ch4-lock-lab psql -X -U postgres -v ON_ERROR_STOP=1 <<'SQL'
CREATE TABLE accounts (
    account_id integer PRIMARY KEY,
    balance_paise bigint NOT NULL CHECK (balance_paise >= 0)
);
INSERT INTO accounts VALUES (101,1000000), (202,200000);
SQL
```

Open a separate interactive client in **each** of terminals A and B using the same command. Keep both sessions open. Running each statement in a fresh client would release the first lock when that connection closes.

```bash
docker exec -it ch4-lock-lab psql -X -U postgres -d postgres
```

### Step 2 — Hold one row in each session

In **A**, start the payout.

```sql
\set VERBOSITY verbose
SET application_name = 'ch4_payout';
BEGIN;
UPDATE accounts SET balance_paise = balance_paise - 100000
WHERE account_id = 101;
```

In **B**, start the refund.

```sql
\set VERBOSITY verbose
SET application_name = 'ch4_refund';
BEGIN;
UPDATE accounts SET balance_paise = balance_paise - 25000
WHERE account_id = 202;
```

Both clients should report `UPDATE 1`. In **A**, request the merchant row.

```sql
UPDATE accounts SET balance_paise = balance_paise + 100000
WHERE account_id = 202;
```

A now waits. Leave it running. In **C**, inspect the dependency and the balances visible to an ordinary reader.

```bash
docker exec -i ch4-lock-lab psql -X -U postgres <<'SQL'
SELECT application_name, pid, state, wait_event_type,
       pg_blocking_pids(pid) AS blocked_by
FROM pg_stat_activity
WHERE application_name IN ('ch4_payout', 'ch4_refund');
SELECT * FROM accounts ORDER BY account_id;
SQL
```

A should list B’s PID. B is idle in its open transaction. C sees both opening balances because neither debit has committed. At this point there is no cycle. You can spend a minute examining the output without PostgreSQL declaring a deadlock under the default lab settings.

### Step 3 — Close the cycle

In **B**, issue the credit to settlement.

```sql
UPDATE accounts SET balance_paise = balance_paise + 25000
WHERE account_id = 101;
```

Inspect **both** terminals. One should display `40P01`. The other should eventually report `UPDATE 1`. Record which transfer survived. Run `ROLLBACK;` in the failed session and `COMMIT;` in the successful session. Keep the clients connected.

Run the terminal C inspection again. Match the balances to exactly one row below.

| Survivor | Account 101 in paise | Account 202 in paise |
|---|---:|---:|
| Payout A | 900000 | 300000 |
| Refund B | 1025000 | 175000 |

If either account still shows the opening value, check whether the survivor committed and whether both updates affected one row. The exercise deliberately omits journal and event tables. Do not use these balance updates as a production recovery script.

### Step 4 — Reset and acquire locks in order

After both sessions have ended their transactions, reset the disposable accounts in **C**.

```bash
docker exec ch4-lock-lab psql -X -U postgres -c \
  'UPDATE accounts SET balance_paise = CASE account_id
     WHEN 101 THEN 1000000 WHEN 202 THEN 200000 END;'
```

In **A**, lock the lower ID.

```sql
BEGIN;
SELECT * FROM accounts WHERE account_id = 101 FOR UPDATE;
```

In **B**, request the same lower ID, even though the refund debits 202.

```sql
BEGIN;
SELECT * FROM accounts WHERE account_id = 101 FOR UPDATE;
```

B waits. In **A**, finish the payout. A can acquire 202 because B has yet to lock it.

```sql
SELECT * FROM accounts WHERE account_id = 202 FOR UPDATE;
UPDATE accounts SET balance_paise = balance_paise - 100000
WHERE account_id = 101;
UPDATE accounts SET balance_paise = balance_paise + 100000
WHERE account_id = 202;
COMMIT;
```

B’s waiting statement should return account 101 with 900000 paise under Read Committed. In **B**, lock 202 and complete the refund in its original direction.

```sql
SELECT * FROM accounts WHERE account_id = 202 FOR UPDATE;
UPDATE accounts SET balance_paise = balance_paise - 25000
WHERE account_id = 202;
UPDATE accounts SET balance_paise = balance_paise + 25000
WHERE account_id = 101;
COMMIT;
```

### Step 5 — Check the result and clean up

In **C**, validate account identities and amounts together. A mismatch raises an exception and causes the client to exit with an error.

```bash
docker exec -i ch4-lock-lab psql -X -U postgres -v ON_ERROR_STOP=1 <<'SQL'
DO $$
BEGIN
    IF (SELECT count(*) FROM accounts) <> 2
       OR NOT EXISTS (SELECT 1 FROM accounts
                      WHERE account_id = 101 AND balance_paise = 925000)
       OR NOT EXISTS (SELECT 1 FROM accounts
                      WHERE account_id = 202 AND balance_paise = 275000)
    THEN RAISE EXCEPTION 'Unexpected account balances';
    END IF;
END $$;
SELECT 'PASS' AS result, sum(balance_paise) AS total_paise FROM accounts;
SQL
```

Expect `PASS` and 1200000 paise. Exit both interactive sessions with `\q`. Stop the disposable container in **C** when finished.

```bash
docker stop ch4-lock-lab
```

### Try three variations

1. **Reverse the winner.** Reset the accounts and let B acquire 101 first in the ordered exercise. Allow B to finish before A. The final balances should match even though the intermediate balances differ.
2. **Fail instead of waiting.** In the ordered exercise add `NOWAIT` to B’s first locking read while A holds 101. Expect `55P03`. Roll back B and start a fresh transaction after A commits.
3. **Change the snapshot.** Start B with `BEGIN ISOLATION LEVEL REPEATABLE READ;` and issue its first locking read while A holds 101. Once A updates and commits, B should receive `40001`. Roll back and retry B from the beginning. Explain why a consistent lock order still permits this failure.

## 10. Five interview questions and model answers

### 1. Eighty sessions are waiting for one account. Is that a deadlock?

I would inspect the blocking relationships. If the holder can finish independently, the other sessions form a queue. I would investigate how long the holder keeps the lock and how quickly requests arrive. A cycle requires a dependency path that leads back to a waiting participant.

### 2. Why did PostgreSQL report a transaction-ID lock when the application updated a row?

The waiting updater needs the outcome of the transaction that changed the row. PostgreSQL can represent that dependency as a wait on the other transaction’s ID. I would use the server report, session identities and earlier statements to reconstruct which account each transaction already held.

### 3. Can we retry just the failed credit after a deadlock?

In this transaction the debit rolled back too. Retrying only the credit could create money. I would roll back the failed transaction, reuse the operation ID and rerun the complete posting logic against current balances. I would reconcile an uncertain commit separately.

### 4. Why are deadlocks still possible after sorting account IDs?

Another writer may acquire a different resource first, or both transactions may upgrade compatible locks. I would include triggers, unique keys, foreign keys and batch boundaries in the investigation. The ordering proof covers only resources and lock modes governed by the shared protocol.

### 5. The deadlock count is zero, but payout latency doubled. Would you release the change?

I would check whether errors shifted to timeouts, then measure the queue at the settlement account, completion throughput and the oldest pending operation. If the batch misses its deadline, I would shorten the critical section or limit admission while preserving reconciliation. Zero detected cycles alone cannot establish readiness.

## 11. Closing the incident

The release test now pauses each worker after its first lock. Under the old implementation both workers can reach that point on different accounts. Under the new implementation the second worker waits on 101. The test driver lets the first worker continue instead of waiting for both to reach a barrier that one can no longer reach.

The operations team verifies both journal entries, the final balances and the processor’s refund confirmation. It also checks that the next evening’s payout queue drains before the merchant deadline.

The most useful line in the incident review is the one that never appeared in the original error message. **The refund had already locked account 202.** Once the team recovered that earlier statement, the two fast updates made sense together.

**Next chapter — The Primary Database Suddenly Failed.** The payment service sends COMMIT and loses its connection before the acknowledgement arrives. After failover, how can it determine whether the transfer succeeded?

## Technical references

- [PostgreSQL 17 — Explicit locking and deadlocks](https://www.postgresql.org/docs/17/explicit-locking.html)
- [PostgreSQL 17 — Transaction isolation](https://www.postgresql.org/docs/17/transaction-iso.html)
- [PostgreSQL 17 — Serialization failure handling](https://www.postgresql.org/docs/17/mvcc-serialization-failure-handling.html)
- [PostgreSQL 17 — Lock monitoring with pg_locks](https://www.postgresql.org/docs/17/view-pg-locks.html)
- [PostgreSQL 17 — System information functions and pg_blocking_pids](https://www.postgresql.org/docs/17/functions-info.html)
- [PostgreSQL 17 — Monitoring database activity](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL 17 — Lock management and deadlock detection](https://www.postgresql.org/docs/17/runtime-config-locks.html)
- [PostgreSQL 17 — Error codes](https://www.postgresql.org/docs/17/errcodes-appendix.html)
