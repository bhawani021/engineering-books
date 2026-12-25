# Chapter 4 — Database Deadlocks During Peak Traffic

*Distributed Systems Through Production Failures · Part 1 — Database Failures*  
**Bhawani Shanker**

> **What you will be able to do after this chapter**
> 1. Explain a deadlock to a five-year-old and to a senior engineer.
> 2. Read a PostgreSQL deadlock report and rebuild the cycle.
> 3. Fix the cause with one rule: **lock in the same order everywhere.**

---

## 0. The incident in 30 seconds

At 18:00 a marketplace starts its evening payouts. At 18:01 a merchant approves a refund. The payout succeeds. The refund fails with `SQLSTATE 40P01 — deadlock detected`.

Both failing statements are tiny `UPDATE ... WHERE account_id = ?` queries that normally finish in under a millisecond.

The question that solves the case is not *"why was this query slow?"*. It is:

> **"What did this transaction already lock *before* it got stuck?"**

*(Fictional incident. PostgreSQL 17. All numbers are illustrative.)*

---

## 1. ELI1 — Two kids, two toys

```mermaid
flowchart LR
    A["👦 Asha<br/>holds 🚗 car"] -->|wants 🧸 bear| B["👧 Ben<br/>holds 🧸 bear"]
    B -->|wants 🚗 car| A
```

- Asha holds the car and wants the bear.
- Ben holds the bear and wants the car.
- Neither lets go. **Waiting forever won't help.** Someone has to drop a toy.

That is a deadlock. A database is just a room full of kids (transactions) and toys (rows).

**The grown-up fix:** "Everyone must pick up the car *before* the bear." Now whoever gets the car first also gets the bear; the other kid simply waits with empty hands. No circle can form.

---

## 2. First principles — the four ingredients

A deadlock needs **all four** of these at once. Remove any one and it cannot happen.

| # | Ingredient | In the toy room | In PostgreSQL |
|---|---|---|---|
| 1 | **Exclusive** | One kid per toy | One writer per row |
| 2 | **Hold and wait** | Keep your toy while asking for another | A transaction keeps row locks until COMMIT/ROLLBACK |
| 3 | **No snatching** | You can't grab a toy from another kid | You can't steal another transaction's lock |
| 4 | **Circular wait** | A waits for B, B waits for A | T1 → T2 → T1 |

Databases need 1–3 to stay correct. So the only ingredient **we** can practically remove is **#4 — the circle**.

> 🧠 **Remember it:** *"Exclusive, Hold, No-snatch, Circle"* → **E-H-N-C**. Break the **C**.

---

## 3. The real system

```mermaid
flowchart LR
    P[Payout worker] --> DB[(PostgreSQL)]
    R[Refund service] --> DB
    DB --- S["Account 101<br/>Settlement"]
    DB --- M["Account 202<br/>Merchant"]
```

| Transfer | From → To | Amount |
|---|---|---|
| Payout **P-71** | 101 → 202 | ₹1,000 |
| Refund **R-82** | 202 → 101 | ₹250 |

Both teams follow a sensible-sounding rule: **"debit first, then credit."** That way an account with too little money is rejected before anything else is touched.

```sql
-- Step 1: debit the source (only if funds are enough)
UPDATE accounts
SET balance_paise = balance_paise - $1
WHERE account_id = $2 AND balance_paise >= $1
RETURNING balance_paise;

-- Step 2: credit the destination
UPDATE accounts
SET balance_paise = balance_paise + $1
WHERE account_id = $3;
```

Both run inside one transaction, so the lock from step 1 is **held** while step 2 runs.

> ⏸️ **Predict before reading on:** Payout debits 101 first. Refund debits 202 first. What happens if they start at the same moment?

---

## 4. Schematic — how the circle closes

```mermaid
sequenceDiagram
    participant A as Payout (A)
    participant DB as PostgreSQL
    participant B as Refund (B)
    A->>DB: UPDATE 101 (debit) ✅ holds 101
    B->>DB: UPDATE 202 (debit) ✅ holds 202
    A->>DB: UPDATE 202 (credit) ⏳ waits for B
    B->>DB: UPDATE 101 (credit) ⏳ waits for A
    Note over A,B: 🔁 Circle! Neither can ever finish
    DB-->>B: ❌ ERROR 40P01 — B is rolled back
    DB-->>A: ✅ A gets 202, commits
```

Two key observations:

- **After step 3 it is only a queue.** A waits, but B could still finish and free 202.
- **Step 4 closes the circle.** Now it is a deadlock.

**"Debit first" is a *business* order. Locks care about *resource* order.** Account 101 is the source for the payout but the destination for the refund, so the two teams lock in opposite directions.

### What PostgreSQL does

After a lock wait lasts `deadlock_timeout` (default 1s), PostgreSQL looks for a circle. If it finds one, it **kills one participant** (you can't choose which) with `40P01`. That transaction's earlier debit rolls back too. The survivor continues.

PostgreSQL broke *this* circle. Your code will build the next one on the next pair of requests.

### Queue vs deadlock

```mermaid
flowchart LR
    C[Payout C] -->|needs 101| A[Payout A]
    A -->|needs 202| B[Refund B]
    B -->|needs 101| A
```

C is stuck *behind* the circle but is not part of it. Killing C fixes nothing. **Many waiters ≠ deadlock. Only a loop is a deadlock.**

---

## 5. Why health checks looked green

- CPU < 40%, disk normal.
- A probe that **reads** both accounts succeeds.

PostgreSQL reads use a snapshot (MVCC) and **never wait for writers**. So "I can read the row" says nothing about "a writer can lock the row". Meanwhile workers sit blocked and the connection pool fills up.

> 🧠 **Readers don't block writers. Writers don't block readers. Writers block writers.**

---

## 6. Investigate — evidence disappears fast

The circle is gone milliseconds after PostgreSQL picks a victim. So **start with the logs**, then live views.

### 6.1 Read the deadlock report

```text
ERROR:  deadlock detected
DETAIL: Process 4101 waits for ShareLock on transaction 7812;
        blocked by process 4102.
        Process 4102 waits for ShareLock on transaction 7811;
        blocked by process 4101.
SQLSTATE: 40P01
```

Don't panic at `ShareLock`: it does **not** mean the table was locked. PostgreSQL stores row locks inside the row itself, so a waiter waits *for the other transaction to finish* — shown as a lock on its transaction ID.

Then match PID / transaction ID / timestamp to your request traces and find **the earlier statement each one already ran**.

### 6.2 Who is waiting on whom (live)

```sql
SELECT w.pid                              AS waiting_pid,
       w.application_name                 AS waiting_app,
       x.blocking_pid,
       b.application_name                 AS blocking_app,
       b.state                            AS blocking_state,
       clock_timestamp() - b.xact_start   AS blocking_xact_age
FROM pg_stat_activity w
CROSS JOIN LATERAL unnest(pg_blocking_pids(w.pid)) AS x(blocking_pid)
LEFT JOIN pg_stat_activity b ON b.pid = x.blocking_pid
WHERE w.wait_event_type = 'Lock'
ORDER BY blocking_xact_age DESC;
```

Watch for `idle in transaction`: a session that is doing nothing but **still holds locks** (e.g., waiting on an HTTP call mid-transaction).

### 6.3 Which locks each session holds

```sql
SELECT pid, locktype, mode, granted, transactionid,
       relation::regclass AS relation_name, waitstart
FROM pg_locks
WHERE pid IN (4101, 4102)
ORDER BY pid, granted;
```

### 6.4 How many deadlocks happened

```sql
SELECT datname, deadlocks, xact_commit, xact_rollback, stats_reset
FROM pg_stat_database
WHERE datname = current_database();
```

Report three different numbers: **cycles detected** (DB counter), **business operations affected** (unique operation IDs), and **operations still needing action**. Only the last one matters to customers.

### 6.5 Errors that look alike

| SQLSTATE | Meaning | Do |
|---|---|---|
| `40P01` | Deadlock | Roll back, retry **whole** transaction, fix lock order |
| `40001` | Serialization failure | Retry whole transaction from fresh reads |
| `55P03` | Lock not available (`NOWAIT` / `lock_timeout`) | Check blockers and wait policy |
| `57014` | Query cancelled (`statement_timeout`) | Find who cancelled it |
| `25P02` | Transaction already failed | Find the first error; `ROLLBACK` |

⚠️ A short `lock_timeout` can fire *before* deadlock detection. "Fewer deadlocks" may just mean "more timeouts".

---

## 7. Recover — retry the whole thing, once

```mermaid
flowchart TD
    E[40P01 received] --> RB[ROLLBACK the whole transaction]
    RB --> Q{Operation ID already committed?}
    Q -->|Yes| RET[Return saved result — don't move money again]
    Q -->|No| RETRY[Retry full transaction<br/>same operation ID, fresh balances]
    RETRY --> LIM{Under 3 attempts<br/>and deadline?}
    LIM -->|No| FAIL[Surface error, reconcile later]
```

Rules from first principles:

- **The debit was rolled back too.** Retrying only the credit would *create* money.
- **Re-check everything.** Balances may have changed; the retry may now legitimately fail for insufficient funds.
- **Same operation ID + unique constraint** in the same transaction makes the retry safe. A "check if it exists first" query alone cannot prevent duplicates.
- **Retry in one layer only.** 3 retries × 3 layers = 27 attempts.
- **Add random jitter** (e.g., 0–50 ms, then 0–100 ms) so the same two workers don't collide again.

In the incident: P-71 committed once. R-82 had no committed journal row, so it was safely resubmitted with its original ID and succeeded.

---

## 8. Fix — break the circle with ordering

**Rule:** Lock rows in **ascending account ID**, no matter who is source or destination. Then do the debit/credit in the original business direction.

> **Sort the locks. Keep the transfer direction.**

```mermaid
sequenceDiagram
    participant A as Payout (101→202)
    participant DB as PostgreSQL
    participant B as Refund (202→101)
    A->>DB: Lock 101 ✅
    B->>DB: Lock 101 ⏳ (waits, holding nothing)
    A->>DB: Lock 202 ✅
    A->>DB: Debit 101, credit 202, COMMIT
    DB-->>B: Lock 101 ✅
    B->>DB: Lock 202 ✅
    B->>DB: Debit 202, credit 101, COMMIT
```

B now waits **with empty hands** — ingredient #2 (hold-and-wait) can no longer link into a circle.

```sql
-- $1 = source, $2 = destination
SELECT account_id, balance_paise FROM accounts
WHERE account_id = LEAST($1, $2)    FOR UPDATE;

SELECT account_id, balance_paise FROM accounts
WHERE account_id = GREATEST($1, $2) FOR UPDATE;

-- now both are held: validate funds, then
UPDATE accounts SET balance_paise = balance_paise - $amount WHERE account_id = $1;
UPDATE accounts SET balance_paise = balance_paise + $amount WHERE account_id = $2;
-- insert journal + outbox event, then COMMIT (no network calls inside!)
```

Use **two separate statements**. `UPDATE ... WHERE account_id IN (101, 202)` does **not** guarantee the order rows are locked.

### Why it works (one-line proof)

If everyone only ever waits for a **bigger** ID than they hold, following the waits always goes *up*. A circle would need to come back *down*. Impossible.

### Where it can still break

```mermaid
flowchart LR
    O[Lock ordering] --> OK[Prevents circles<br/>between ordered rows]
    O -.does not cover.-> X1[Lock upgrades<br/>shared → exclusive]
    O -.does not cover.-> X2[Triggers, FKs,<br/>unique keys]
    O -.does not cover.-> X3[Batches sorted<br/>pair by pair]
    O -.does not cover.-> X4[Writers that skip<br/>the shared path]
```

- **One shared posting function** for payout and refund, so nobody forgets the rule.
- **Batches:** collect *all* account IDs first, sort, lock once — not pair by pair.

---

## 9. Related ideas in one table

| Concept | Answers the question | Fixes deadlocks? |
|---|---|---|
| **Lock ordering** | In what order do writers grab rows? | ✅ Yes (for covered resources) |
| **Isolation level** | What can a transaction *see*? | ❌ No — opposing orders still collide |
| **Optimistic locking** (`version = $v`) | Did someone change this since I read it? | ❌ No — the UPDATE still takes a lock |
| **`NOWAIT`** | Fail instead of waiting? | Turns waits into `55P03`; you must reschedule |
| **`SKIP LOCKED`** | Skip busy rows? | ✅ For job queues. ❌ Never for ledgers — posting half a transfer corrupts money |

---

## 10. Lab — make a deadlock with your own hands

You need Docker and **three terminals**: **A**, **B**, **C**.

**C — start a throwaway database:**

```bash
docker run --rm -d --name ch4-lab --network none \
  -e POSTGRES_PASSWORD=local_demo_only postgres:17
docker exec ch4-lab pg_isready -h 127.0.0.1 -U postgres   # repeat until ready
docker exec -i ch4-lab psql -X -U postgres <<'SQL'
CREATE TABLE accounts (
  account_id    integer PRIMARY KEY,
  balance_paise bigint NOT NULL CHECK (balance_paise >= 0)
);
INSERT INTO accounts VALUES (101, 1000000), (202, 200000);
SQL
```

**A and B — open one session each (keep them open):**

```bash
docker exec -it ch4-lab psql -X -U postgres
```

### Part 1 — Break it (opposite order)

| Step | Terminal A (payout) | Terminal B (refund) |
|---|---|---|
| 1 | `BEGIN;`<br/>`UPDATE accounts SET balance_paise = balance_paise - 100000 WHERE account_id = 101;` | |
| 2 | | `BEGIN;`<br/>`UPDATE accounts SET balance_paise = balance_paise - 25000 WHERE account_id = 202;` |
| 3 | `UPDATE accounts SET balance_paise = balance_paise + 100000 WHERE account_id = 202;` ⏳ | |
| 4 | | `UPDATE accounts SET balance_paise = balance_paise + 25000 WHERE account_id = 101;` |

> ⏸️ **Predict:** After step 3, is it a deadlock yet? After step 4?

After step 4 one terminal shows `ERROR: deadlock detected`. Run `ROLLBACK;` there and `COMMIT;` in the other.

### Part 2 — Fix it (same order)

Reset in **C**: `docker exec ch4-lab psql -X -U postgres -c "UPDATE accounts SET balance_paise = CASE account_id WHEN 101 THEN 1000000 ELSE 200000 END;"`

| Step | Terminal A (payout 101→202) | Terminal B (refund 202→101) |
|---|---|---|
| 1 | `BEGIN;`<br/>`SELECT * FROM accounts WHERE account_id = 101 FOR UPDATE;` | |
| 2 | | `BEGIN;`<br/>`SELECT * FROM accounts WHERE account_id = 101 FOR UPDATE;` ⏳ |
| 3 | `SELECT * FROM accounts WHERE account_id = 202 FOR UPDATE;`<br/>`UPDATE accounts SET balance_paise = balance_paise - 100000 WHERE account_id = 101;`<br/>`UPDATE accounts SET balance_paise = balance_paise + 100000 WHERE account_id = 202;`<br/>`COMMIT;` | |
| 4 | | *(unblocks)*<br/>`SELECT * FROM accounts WHERE account_id = 202 FOR UPDATE;`<br/>`UPDATE accounts SET balance_paise = balance_paise - 25000 WHERE account_id = 202;`<br/>`UPDATE accounts SET balance_paise = balance_paise + 25000 WHERE account_id = 101;`<br/>`COMMIT;` |

**Check in C:**

```bash
docker exec ch4-lab psql -X -U postgres -c "SELECT * FROM accounts ORDER BY account_id;"
```

Expect **101 = 925000** and **202 = 275000** (total 1200000). Clean up: `docker stop ch4-lab`.

**Try it:** In Part 2 add `NOWAIT` to B's first `SELECT ... FOR UPDATE`. What error do you get? (`55P03`)

---

## 11. Active recall — test yourself

Cover the answers. Say yours out loud first.

<details><summary><b>1.</b> Eighty sessions wait on one account. Deadlock?</summary>

Not necessarily. If the holder can finish on its own, it's a **queue**. A deadlock needs a **loop** of waits. Check `pg_blocking_pids` for a cycle; otherwise shorten lock-hold time.
</details>

<details><summary><b>2.</b> Which of the four ingredients does lock ordering remove?</summary>

**Circular wait.** Exclusive, hold-and-wait and no-preemption still exist.
</details>

<details><summary><b>3.</b> Can we retry only the failed credit?</summary>

No. The debit rolled back with it. Retrying only the credit creates money. Retry the **whole** transaction with the same operation ID.
</details>

<details><summary><b>4.</b> Why didn't the read probe catch the problem?</summary>

MVCC reads never wait for writers. Reading a row proves nothing about locking it.
</details>

<details><summary><b>5.</b> Deadlocks dropped to zero but latency doubled. Ship it?</summary>

Not yet. Check whether errors shifted to lock timeouts, measure queue age at the hot settlement account, throughput and oldest pending operation. Zero deadlocks ≠ healthy.
</details>

<details><summary><b>6.</b> Why not <code>UPDATE ... WHERE account_id IN (101, 202)</code>?</summary>

The executor may lock rows in any order. Ordering must be explicit: two statements, lower ID first.
</details>

---

## 12. One-page summary

```mermaid
flowchart TD
    S[Symptom: 40P01 on a fast UPDATE] --> Q[Ask: what did it lock BEFORE?]
    Q --> C[Find the circle: A holds X wants Y,<br/>B holds Y wants X]
    C --> R[Recover: rollback + retry WHOLE txn<br/>same operation ID, bounded, jittered]
    R --> F[Fix: lock rows in ascending ID order<br/>via one shared posting path]
    F --> V[Verify: no deadlocks AND no hidden<br/>timeouts AND queue drains on time]
```

- **Deadlock = a circle of waits.** Many waiters is just a queue.
- **E-H-N-C:** you can only realistically break the **Circle**.
- **Business order ≠ lock order.** "Debit first" causes opposite lock orders.
- **Sort the locks, keep the transfer direction.**
- **Retry the whole transaction**, idempotently, in one layer.

**Next chapter — The Primary Database Suddenly Failed.** The payment service sends COMMIT and loses the connection before the reply. After failover, how does it know whether the money moved?

---

## Technical references

- [PostgreSQL 17 — Explicit locking and deadlocks](https://www.postgresql.org/docs/17/explicit-locking.html)
- [PostgreSQL 17 — Transaction isolation](https://www.postgresql.org/docs/17/transaction-iso.html)
- [PostgreSQL 17 — pg_locks](https://www.postgresql.org/docs/17/view-pg-locks.html)
- [PostgreSQL 17 — pg_blocking_pids](https://www.postgresql.org/docs/17/functions-info.html)
- [PostgreSQL 17 — Lock management (deadlock_timeout)](https://www.postgresql.org/docs/17/runtime-config-locks.html)
- [PostgreSQL 17 — Error codes](https://www.postgresql.org/docs/17/errcodes-appendix.html)
