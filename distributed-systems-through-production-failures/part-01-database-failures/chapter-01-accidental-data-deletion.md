# Chapter 1 — Someone Accidentally Deleted Production Data

*Distributed Systems Through Production Failures · Part 1 — Database Failures*  
**Bhawani Shanker**

At 10:05, a customer calls about a payment that has disappeared from her transaction history. She still has the receipt. The merchant still has the money. The reporting dashboard shows a sharp drop in yesterday’s payments, yet every database health check is green.

An engineer checks the standby. The payment is missing there too.

“Can we restore the ten o’clock backup?” someone asks.

Before anyone answers, the payments team reports that customers have made another 312 payments since the incident began. Restoring the entire live database to an earlier state could turn one incident into two.

**The recovery team has two obligations. Recover the missing history and preserve everything legitimate that happened afterward.**

This chapter follows a fictional incident. The times, amounts and volumes are illustrative. The lab uses six synthetic records and PostgreSQL 17 so you can inspect every decision.

## 1. The system before the incident

A payment service records completed transactions in PostgreSQL. Customers read recent activity through a history API. A reporting worker reads from a physical standby. An independent processor supplies settlement records. A separate backup system stores physical base backups and archived write-ahead log (WAL) segments.

```mermaid
flowchart TD
    C[Customer] --> P[Payment service]
    C --> H[History API]
    P --> D[(PostgreSQL primary)]
    H --> D
    D -->|Stream WAL| S[(Physical standby)]
    S --> R[Reporting worker]
    D -->|Base backups and WAL| B[(Backup archive)]
    P --> X[Payment processor]
    X --> F[Settlement records]
    M[Maintenance session] --> D
```

The standby handles read traffic and can take over if the primary fails. The archive serves a different purpose. It lets the team reconstruct an earlier database state. The processor provides independent evidence that a payment took place.

Those distinctions matter. A healthy standby can be an exact copy of the wrong state. A recovered database can show that a row existed without proving that the business still wants it.

## 2. The mistake

A maintenance job should remove expired test imports from one tenant. The engineer reviews the correct count query.

```sql
SELECT count(*)
FROM payment_history
WHERE tenant_id = 42
  AND source = 'test_import'
  AND business_date < DATE '2026-01-01';
```

The deletion runs from a different editor tab. That version contains only the date condition.

```sql
-- Incident reconstruction only. Never run against a live database.
DELETE FROM payment_history
WHERE business_date < DATE '2026-01-01';
```

The client reports `DELETE 2000000`. Autocommit is enabled. The affected-row count arrives too late to serve as an approval gate.

PostgreSQL has done exactly what the session requested. The role had permission, the statement was valid and the transaction committed. No disk failed. No replica fell behind. This is a **logical data loss** incident.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 10:00 | Maintenance begins | Record the job ID and operator |
| 10:02 | The broad deletion commits | Audit records show two million affected rows |
| 10:03 | The standby replays the change | Rule out ordinary failover as a repair |
| 10:05 | Customers report missing payments | Compare receipts with history |
| 10:07 | Reporting totals drop | Pause affected reports and exports |
| 10:10 | The incident lead declares a major incident | Stop maintenance and restrict destructive access |
| 10:15 | The team confirms 312 subsequent payments | Preserve the live database and start an isolated restore |

The incident affects visibility and reporting. There is no evidence yet that money moved incorrectly. Support tells customers the team is investigating missing history and advises against repeating a payment solely because it is absent from the history screen.

## 3. Triage before restoration

The first useful question is **has the transaction committed?** The answer changes the recovery procedure.

```mermaid
flowchart TD
    A[Suspected deletion] --> B{Transaction still open?}
    B -->|Yes| C[Roll back in the owning session]
    B -->|Unknown| D[Verify session and commit evidence]
    D --> B
    B -->|Committed| E{Verified recovery source?}
    E -->|Yes| F[Restore an isolated copy]
    E -->|No| G[Reconstruct from independent records]
    F --> H[Compare with live state]
    G --> H
    H --> I[Review and repair approved records]
```

### If the transaction is still open

In the session that executed the deletion inside an explicit transaction, issue `ROLLBACK;` if discarding the whole transaction is appropriate. If a savepoint was created before the mistake, a rollback to that savepoint may preserve earlier work.

Cancelling a running statement is different from undoing a completed transaction. Confirm the outcome in the original session. A disconnected client may have lost the server’s acknowledgement after the commit succeeded.

PostgreSQL also permits a transactional `TRUNCATE` to be rolled back before commit. It takes an exclusive table lock and can affect related tables through `CASCADE`. Investigate the full scope. A new `ROLLBACK` cannot reverse a previously committed deletion or truncation.

### If the transaction committed

1. **Stop the cause.** Disable the job and its retries. Check for other sessions running the same maintenance script.
2. **Contain the impact.** Pause affected exports, automated corrections and any workflow that treats missing history as permission to charge again. Keep independent services running where safe.
3. **Preserve evidence.** Save audit logs, job parameters, transaction identifiers, deployment versions and the relevant archive retention window. Protect a fresh copy of current state before repair.
4. **Assign responsibilities.** One person coordinates, one manages recovery, one validates business records and one handles communications. Record decisions in UTC.
5. **Determine the blast radius.** Check triggers, cascading foreign keys, partitions, caches, change-data-capture consumers and downstream files.

A transaction can delete one parent row and remove many dependent rows. The command tag alone may understate the damage.

## 4. Investigating the missing payments

Start with a known receipt and the correct tenant. Query the primary through an authorized read-only connection. A stale cache or an API filter can imitate data loss.

```sql
SELECT tenant_id, payment_id, amount_minor, currency, business_date
FROM payment_history
WHERE tenant_id = 42 AND payment_id = 1042;
```

Check whether a maintenance transaction is still active. This view shows current session activity. It is not a historical audit log.

```sql
SELECT pid, usename, application_name, state, xact_start,
       wait_event_type, wait_event
FROM pg_stat_activity
WHERE datname = current_database()
  AND xact_start IS NOT NULL
ORDER BY xact_start;
```

Next, compare a bounded slice of history with an independent control report. Use the business date agreed with finance and keep currencies separate. On large tables, check the query plan and resource budget first.

```sql
SELECT tenant_id, business_date, currency,
       count(*) AS payments, sum(amount_minor) AS total_minor
FROM payment_history
WHERE tenant_id = 42
  AND business_date = DATE '2025-12-31'
GROUP BY tenant_id, business_date, currency;
```

A count and a sum can both match while individual records are wrong. Two missing ₹500 payments and two unrelated extra ₹500 payments cancel out in the aggregates. Reconcile stable payment identifiers and compare the details of each payment.

### What the team establishes

The maintenance audit identifies the session and the broad predicate. The processor confirms that the sampled payments settled. Both primary and standby lack the rows. The job was authorized to delete some test imports, so putting every missing row back would also undo legitimate work.

The direct cause was a missing predicate. Three conditions made it consequential.

- The operator could delete across tenants.
- Preview and execution used separate statements that could drift apart.
- The job had no enforced limit on affected rows before commit.

The durable fix must address all three.

## 5. How point-in-time recovery works

PostgreSQL records changes in its write-ahead log before corresponding data pages need to reach durable storage. Physical recovery starts from a base backup and replays WAL forward. To reconstruct a state before a bad commit, recovery needs a suitable backup that finished before the target and an unbroken sequence of required WAL records through that target.

```mermaid
flowchart TD
    B[Completed base backup] --> V[Valid payment commits]
    V --> T[Chosen recovery boundary]
    T --> X[Accidental deletion commits]
    X --> N[312 new payments]
    N --> L[(Current live state)]
    T --> I[(Isolated historical state)]
    I --> D[Reviewed repair set]
    L --> D
    D --> A[Apply approved changes to live system]
```

**Physical PITR reconstructs a PostgreSQL cluster.** Selective recovery happens afterward, when you extract the required records from the restored copy.

### Choosing a safe stopping point

| Evidence available | Possible target | Important qualification |
|---|---|---|
| A unique restore point created before maintenance | `recovery_target_name` | It must already exist in the WAL history |
| Verified transaction ID of the bad commit | `recovery_target_xid` with `recovery_target_inclusive = off` | Transaction IDs are assigned before commit and can commit out of order |
| Reliable commit timestamp | `recovery_target_time` with explicit time zone and appropriate inclusivity | A statement start time can differ substantially from its commit time |

Choose one target and verify the correct timeline after any previous failover. Use application evidence to confirm the last expected good change is present and the destructive change is absent. An arbitrary “one second earlier” can omit other valid commits.

The lab uses a named restore point for repeatability. During an unexpected incident, you cannot create a restore point retroactively.

### When the archive has a gap

If a required WAL segment is missing, recovery cannot replay across that gap. Look for another verified backup chain, a protected snapshot, a delayed replica that has not replayed the deletion, or an independent ledger. A logical dump can supply older rows, but it cannot serve as a physical base for WAL replay.

If only partial evidence remains, document which fields can be reconstructed and which remain unknown. Escalate unresolved financial discrepancies. Never manufacture missing payments to force totals to balance.

## 6. Recovery runbook

### Step 1 — Build an isolated recovery environment

Use a compatible PostgreSQL version, required extensions and sufficient storage. Restore into a separate data directory or managed database instance. Block application traffic, scheduled jobs, outbound integrations and writes to the production archive. Use restricted credentials and encryption because the clone contains real customer data.

Start restoration and monitor recovery logs. If the target cannot be reached, stop and investigate. A server accepting connections alone does not establish that the desired state was recovered.

### Step 2 — Define the repair set

Export only the required columns and keys to an access-controlled staging area. Attach an incident ID, source backup identifier, recovery target, extraction time and checksum. Compare the export with both current data and independent evidence.

| Historical state | Live state | Evidence | Action |
|---|---|---|---|
| Present | Missing | Confirmed accidental deletion | Candidate for restoration |
| Present | Missing | Authorized deletion or privacy erasure | Exclude |
| Present | Present with identical values | Already intact | Skip |
| Present | Present with different values | Later update or key reuse | Review individually |
| Missing | Present | New payment after the target | Preserve |

A historical snapshot cannot reveal a valid update made after the recovery target and before the deletion. Reconstruct that interval from an audit trail or event history. A current row may also have been legitimately deleted after the incident. Missing keys alone are insufficient evidence.

### Step 3 — Rehearse the merge

Test against a copy of the current database. Check composite keys, foreign keys, generated columns, sequence values, schema changes and trigger behavior. Restore parent rows before dependent rows. Decide how downstream systems will distinguish a repair from a new payment.

An insert trigger that publishes a payment event can turn a data repair into a second charge. Use a reviewed repair path with explicit event handling and downstream deduplication. Avoid disabling integrity checks globally.

### Step 4 — Apply and verify

For a large repair, process deterministic batches with a recorded manifest and checkpoint. Prevent concurrent changes to the affected keys during each decision and write. If that cannot be guaranteed, use an appropriate isolation strategy and retry conflicts after revalidation.

Track inserted keys and row versions. Watch lock waits, replication lag, disk headroom and WAL generation. Stop on unexpected conflicts, unexplained count differences or unsafe load. A single transaction covering two million rows can substantially prolong recovery.

Before commit, roll back a failed batch. After commit, any reversal is a new reviewed repair. Never blindly delete the inserted IDs because some may have received subsequent updates.

### Step 5 — Reconcile and reopen

Verify individual values, counts and totals by tenant, business date and currency. Confirm later payments are unchanged. Rebuild affected read models, invalidate stale caches and regenerate only the impacted reports. Check customer-facing history and confirm no duplicate financial events were emitted.

Record the actual time to service restoration and any unrecoverable data. Retain the repair evidence under the incident policy and securely retire the temporary clone when review is complete.

## 7. Hands-on lab — Recover two payments without losing later work

**Environment:** Docker with the official PostgreSQL 17 image, Bash and local disk space for two small clusters. No existing database, host directory mount or published network port is required.

The exercise runs two PostgreSQL instances inside one disposable container. They use separate data directories and Unix sockets. The shared local archive is convenient for teaching but would fail with the container in a real disaster.

### Predict the result

| ID | Before deletion | Live after incident | Expected after repair |
|---|---|---|---|
| 101 | ₹100 settled | Missing | ₹100 settled |
| 102 | ₹250 settled | Missing | ₹250 settled |
| 103 | ₹70 test import | Intentionally removed | Absent |
| 104 | ₹80 settled | ₹80 refunded | ₹80 refunded |
| 105 | Absent | ₹40 settled | ₹40 settled |
| 106 | Absent | ₹60 settled | ₹60 settled |

The base backup will contain only IDs 101, 103 and 104. Payment 102 arrives after the backup. Recovering it demonstrates that WAL replay did real work.

### Run the simulation

Copy the entire block into a Bash terminal. The first command downloads the official image. The container runs as the PostgreSQL operating-system user with external networking disabled. All data disappears when the container exits.

```bash
docker pull postgres:17 &&
docker run --rm -i --network none --user postgres \
  --entrypoint bash postgres:17 -s <<'LAB'
set -Eeuo pipefail
cd /tmp
root=$(mktemp -d /tmp/pitr.XXXXXX)
cd "$root"
mkdir archive live_sock old_sock
export PGUSER=postgres PGDATABASE=postgres
trap 'for d in old live; do
  if [ -f "$d/postmaster.pid" ]; then
    pg_ctl -D "$d" -m fast -w stop || true
  fi
done' EXIT

live_sql() { psql -X -v ON_ERROR_STOP=1 -h "$root/live_sock" -p 5432 "$@"; }
old_sql()  { psql -X -v ON_ERROR_STOP=1 -h "$root/old_sock" -p 5433 "$@"; }

# 1. Create a throwaway primary. Local trust is confined to this lab.
initdb -D live -A trust --no-locale -E UTF8 >/dev/null
cat >> live/postgresql.conf <<CONF
listen_addresses = ''
unix_socket_directories = '$root/live_sock'
port = 5432
wal_level = replica
archive_mode = on
archive_command = 'test ! -f $root/archive/%f && cp %p $root/archive/%f'
CONF
pg_ctl -D live -l "$root/live.log" -w start || { cat live.log; exit 1; }

live_sql <<'SQL'
CREATE TABLE payments (
  id integer PRIMARY KEY,
  amount_paise integer NOT NULL CHECK (amount_paise > 0),
  status text NOT NULL CHECK (status IN ('settled','refunded','test'))
);
INSERT INTO payments VALUES
  (101,10000,'settled'), (103,7000,'test'), (104,8000,'settled');
SQL

# 2. Take a physical backup, then commit a payment absent from that backup.
pg_basebackup -h "$root/live_sock" -p 5432 -D old -X stream
pg_verifybackup old
live_sql -c "INSERT INTO payments VALUES (102,25000,'settled');"
live_sql -c "SELECT pg_create_restore_point('before_cleanup_ch1');"
segment=$(live_sql -Atc 'SELECT pg_walfile_name(pg_current_wal_insert_lsn());')
live_sql -c 'SELECT pg_switch_wal();'

# Wait until PostgreSQL has acknowledged archiving the target segment.
for i in {1..60}; do
  test -f "live/pg_wal/archive_status/$segment.done" && break
  sleep 1
done
if ! test -s "archive/$segment" ||
   ! test -f "live/pg_wal/archive_status/$segment.done"; then
  tail -40 live.log
  exit 1
fi

# 3. Simulate an overbroad cleanup, followed by legitimate activity.
live_sql <<'SQL'
DELETE FROM payments WHERE id BETWEEN 101 AND 103;
UPDATE payments SET status = 'refunded' WHERE id = 104;
INSERT INTO payments VALUES (105,4000,'settled'),(106,6000,'settled');
SELECT * FROM payments ORDER BY id;
SQL

# 4. Replay the backup to the named restore point on a separate socket.
cat >> old/postgresql.conf <<CONF
port = 5433
unix_socket_directories = '$root/old_sock'
archive_mode = off
restore_command = 'cp $root/archive/%f %p'
recovery_target_name = 'before_cleanup_ch1'
recovery_target_action = 'promote'
CONF
touch old/recovery.signal
pg_ctl -D old -l "$root/old.log" -w start || { cat old.log; exit 1; }
for i in {1..60}; do
  if [ "$(old_sql -Atc 'SELECT pg_is_in_recovery();')" = f ]; then break; fi
  sleep 1
done
test "$(old_sql -Atc 'SELECT pg_is_in_recovery();')" = f
test "$(old_sql -Atc 'SELECT array_agg(id ORDER BY id) FROM payments;')" = '{101,102,103,104}'
old_sql -c 'SELECT * FROM payments ORDER BY id;'
old_sql -c "\copy payments TO 'historical.csv' WITH (FORMAT csv, HEADER true)"

# 5. Stage the historical records. The approved list represents a review
# against independent receipts, never an automatic list of missing IDs.
live_sql <<'SQL'
CREATE TEMP TABLE historical (LIKE payments INCLUDING ALL);
\copy historical FROM 'historical.csv' WITH (FORMAT csv, HEADER true)
CREATE TEMP TABLE approved (id integer PRIMARY KEY, expected_paise integer);
INSERT INTO approved VALUES (101,10000),(102,25000);

SELECT h.id, h.status AS old_status, p.status AS live_status,
  CASE WHEN p.id IS NOT NULL THEN 'preserve current'
       WHEN a.id IS NULL THEN 'exclude'
       ELSE 'review for insert' END AS decision
FROM historical h LEFT JOIN payments p USING (id)
LEFT JOIN approved a USING (id) ORDER BY h.id;

BEGIN;
-- Short, table-wide write exclusion is suitable only for this tiny lab.
SET LOCAL lock_timeout = '3s';
LOCK TABLE payments IN SHARE ROW EXCLUSIVE MODE;
INSERT INTO payments (id, amount_paise, status)
SELECT h.id, h.amount_paise, h.status
FROM historical h JOIN approved a USING (id)
WHERE h.amount_paise = a.expected_paise AND h.status = 'settled'
  AND NOT EXISTS (SELECT 1 FROM payments p WHERE p.id = h.id)
RETURNING id;

-- Compare every field in both directions before committing.
CREATE TEMP TABLE expected (LIKE payments INCLUDING ALL);
INSERT INTO expected VALUES
  (101,10000,'settled'), (102,25000,'settled'), (104,8000,'refunded'),
  (105,4000,'settled'), (106,6000,'settled');
DO $$
BEGIN
  IF EXISTS (SELECT * FROM expected EXCEPT SELECT * FROM payments)
     OR EXISTS (SELECT * FROM payments EXCEPT SELECT * FROM expected)
  THEN RAISE EXCEPTION 'Unexpected final state. Abort repair.';
  END IF;
END $$;
COMMIT;
SELECT * FROM payments ORDER BY id;
SELECT count(*) AS rows_after_repair,
       sum(amount_paise) FILTER (WHERE status = 'settled') AS settled_paise
FROM payments;
SELECT count(*) AS remaining_missing
FROM approved a LEFT JOIN payments p USING (id) WHERE p.id IS NULL;
SQL
echo 'PASS: historical and repaired rows match the exercise.'
LAB
```

### Read the evidence

The historical server should show four rows, including 102 and the test import. The primary should show only 104, 105 and 106 before the merge. The insert should return 101 and 102 in either order. The final checks should show the following values.

| Check | Expected value | Why it matters |
|---|---:|---|
| Live rows after recovery | 5 | The test import stays deleted |
| Settled amount | 45,000 paise (₹450) | The refunded ₹80 is excluded |
| Approved keys still missing | 0 | Both approved payments are present |
| Current status of 104 | refunded | A later change survived |

The final comparison uses two set differences. The first finds expected rows that are missing. The second finds unexpected rows. Comparing all columns catches a stale status even when the primary key and amount are correct.

The exception runs before commit. With the client configured to stop on error, a mismatch closes the session and the open repair transaction rolls back. The container then exits and cleans up.

### Try three variations

Run each variation in a fresh container by editing a copy of the block.

1. **Break the approval evidence.** Change the approved amount for 102 to 24000. The amount check excludes it and the final assertion aborts the repair.
2. **Test an existing payment.** Add `INSERT INTO payments VALUES (101,10000,'settled');` immediately after the broad deletion. The merge should insert only 102 and still pass.
3. **Introduce a conflict.** Instead add `INSERT INTO payments VALUES (101,10000,'refunded');` after the deletion. The merge leaves the live row untouched. The assertion should fail because the approved expectation is stale. Investigate the refund before changing the expected result.

### Troubleshooting

| Symptom | First check |
|---|---|
| Docker cannot connect | Confirm the local Docker engine is running and accessible |
| Archive wait times out | Inspect the primary log printed by the script for copy failures or disk pressure |
| Recovery server fails to start | Check the recovery log for a missing required segment, invalid target or incompatible backup |
| Historical IDs are wrong | Verify the restore point follows payment 102 and precedes the deletion |
| Final comparison fails | Review the approved keys, current statuses and any intentional exercise changes |

The script deliberately uses a disposable superuser, local trust authentication, a simple archive copy and a table-wide lock. Production deployments need restricted roles, independent durable storage, monitored archiving and a concurrency plan sized for the workload.

## 8. Redesigning the maintenance path

The strongest prevention is to remove the need for broad deletion privileges. In this system, test imports can live in a separate staging table with their own retention policy. The cleanup role then has no reason to delete settled payments.

```mermaid
flowchart TD
    O[Operator] --> J[Reviewed cleanup job]
    J --> G{Scope and count approved?}
    G -->|No| A[Abort and alert]
    G -->|Yes| T[(Test import staging)]
    P[Payment service] --> D[(Payment history)]
    D --> S[(Standby)]
    D --> B[(Protected backup archive)]
    B --> V[Scheduled restore drill]
    V --> Q[Verify known records]
    D --> M[Deletion and balance monitoring]
    M --> A
```

Where a shared table is unavoidable, materialize the approved identifiers once. Bind approval to the tenant, cutoff, expected count and manifest checksum. Recheck eligibility at execution. Abort inside the transaction if the scope or count changes. For large jobs, record approved batches and require review when a batch deviates.

| Control | Benefit | Cost or limitation |
|---|---|---|
| Separate staging data | Limits the reach of a cleanup mistake | Requires changes to the import process |
| Restricted maintenance role | Reduces cross-tenant exposure | Requires careful privilege testing |
| Delayed standby | Can provide a short intervention window | Serves stale data and eventually replays the mistake |
| Retained base backups and WAL | Supports historical recovery | Adds storage and restore time |
| Restore drills | Demonstrate that data can be recovered | Require isolated capacity and engineering time |

### Measure recovery, not just backup success

The recovery time objective (RTO) is the target time to restore the agreed service. The recovery point objective (RPO) describes the acceptable loss of recent data in time. The age of the historical clone alone does not tell you the final loss after a selective repair.

Suppose the team has a 60-minute service recovery target. Detection takes 5 minutes, provisioning 8, restore and replay 30, reconciliation 15 and reopening 7. If those steps run sequentially, the total is 65 minutes. The team misses its target even though the backup is valid.

A useful drill measures each stage. If provisioning dominates, prepare an isolated restore environment in advance. If reconciliation dominates, automate the comparison and exception report while retaining approval for disputed records.

## 9. Five interview questions and model answers

### 1. A developer deleted production rows five minutes ago. What do you do first?

Stop further damage and determine whether the transaction committed. Roll back an open transaction in its owning session when appropriate. For a committed deletion, preserve evidence, identify the affected keys and restore a separate copy to a verified point before the deletion. Compare it with current data and business records before applying a selective repair.

### 2. Why not promote the read replica?

A physical standby normally replays committed deletions. Promoting it after replay preserves the loss and introduces a failover. If a deliberately delayed replica has not replayed the change, isolate it and verify its replay position before using it as a recovery source.

### 3. Can you recover a single table using PostgreSQL PITR?

Physical recovery operates on the cluster. Restore the cluster separately, then extract the table or approved rows. Check foreign keys, related tables, schema compatibility and downstream events before merging.

### 4. How do you protect payments created or modified after the deletion?

Keep the current database authoritative for subsequent activity. Stage historical rows, compare stable business keys and insert only reviewed missing records. Flag conflicting values for investigation. Validate later inserts and updates explicitly, including refunds and reversals.

### 5. What if the backup exists but the WAL chain is incomplete?

Identify the last reachable recovery point and search for an alternative backup chain or snapshot. Use independent records to reconstruct the remaining interval where possible. Quantify unresolved gaps and explain their business impact. A successful backup job is insufficient evidence that a particular recovery target is reachable.

## 10. Closing the incident

The team can close the incident when every affected key has a documented disposition, later transactions remain intact, dependent reports agree with validated records and customer-facing checks pass. Any unresolved discrepancy needs an owner and an explicit business decision.

The most important decision happened before the first restore command. The team treated the current database as evidence worth preserving. That allowed it to recover yesterday’s payments without sacrificing today’s work.

**Next chapter — Database Connections Are Exhausted.** The database is online, queries are fast and requests are still timing out. Where did all the connections go?

## PostgreSQL 17 references

- [Continuous archiving and point-in-time recovery](https://www.postgresql.org/docs/17/continuous-archiving.html)
- [Recovery targets and archive configuration](https://www.postgresql.org/docs/17/runtime-config-wal.html#RUNTIME-CONFIG-WAL-RECOVERY-TARGET)
- [Backup control functions and named restore points](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-ADMIN-BACKUP)
- [Physical backups with pg_basebackup](https://www.postgresql.org/docs/17/app-pgbasebackup.html)
- [Backup integrity checks with pg_verifybackup](https://www.postgresql.org/docs/17/app-pgverifybackup.html)
- [Transaction control and savepoints](https://www.postgresql.org/docs/17/tutorial-transactions.html)
- [TRUNCATE semantics and locking](https://www.postgresql.org/docs/17/sql-truncate.html)
