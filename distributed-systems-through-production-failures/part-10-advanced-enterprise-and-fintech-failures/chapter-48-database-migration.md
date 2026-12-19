# Chapter 48 — A Zero-Downtime Database Migration Went Wrong

*Distributed Systems Through Production Failures · Part 10 — Advanced Enterprise and Fintech Failures*  
**Bhawani Shanker**

At 11:00, the migration dashboard reaches 100%. Every payment limit has a value in the new column. At 11:02, the release engineer enables the new reader for one merchant.

The merchant’s daily limit jumps from ₹750 to ₹1,000.

The old admin console still shows ₹750. Both applications read from the same PostgreSQL primary. Neither reports an error. The replication dashboard shows no lag.

The engineer disables the new reader and checks the audit history. At 10:47, a risk analyst had lowered the limit. The database contains the analyst’s change and the previous limit, side by side, on the same row.

This fictional migration follows a team replacing a decimal rupee field with an integer paise field while the platform continues processing payments. It examines a particular danger of online migrations. A backfill can complete successfully while the two representations drift apart.

## 1. The promise behind the migration

The risk platform checks an account’s daily debit limit before authorizing a payment. The legacy schema stores INR limits in a `numeric(14,2)` column called `limit_rupees`. A new decision engine expects integer minor units. The platform plans to add `limit_paise bigint`, populate it and eventually remove the original column.

For this exercise the accounts hold INR, limits are nonnegative and the old field is mandatory. The conversion is exact. One rupee equals 100 paise. A limit of zero blocks spending. A null in the new field initially means the migration has yet to populate it.

A multi-currency product needs a currency-specific scale and an explicit rounding policy. Applying the INR multiplier everywhere would create a different incident.

```mermaid
flowchart TD
    A[Risk console v1] -->|Rupees only| D[(Account limits)]
    B[Merchant API v2] -->|Rupees and paise| D
    C[Scheduled import v1] -->|Rupees only| D
    F[Backfill worker] -->|Populate paise| D
    D --> O[Legacy authorization reader]
    D --> N[New authorization reader]
```

The initial migration plan lists the two public services and the backfill. The scheduled import is missing from its dependency inventory. An emergency console still runs a previous software version. The migration crosses at least five independent deployment boundaries.

### Define what must stay true

During the compatibility window, each committed row visible to a new reader must satisfy the conversion rule. An account with an unmigrated value must use a documented authoritative read path. A completed migration must have no missing or divergent values.

The service must also honor a limit reduction as soon as the business contract requires. A migration that eventually corrects a stale limit after an authorization has already succeeded can satisfy a database check and still fail the customer.

| Account | Authoritative rupees | Expected paise | New column | Interpretation |
|---|---:|---:|---:|---|
| 101 | 750.00 | 75000 | 100000 | Populated but stale |
| 102 | 0.00 | 0 | 0 | Valid blocked account |
| 103 | 125.25 | 12525 | NULL | Incomplete backfill |
| 104 | 500.00 | 50000 | 50000 | Consistent |

A progress query that counts non-null values treats account 101 as complete. A fallback expression that uses the new value whenever present makes the same mistake.

## 2. Reconstruct two different races

### Incident timeline

| Time | Observation | Decision |
|---|---|---|
| 09:00 | Nullable column added | Leave authorization reads on rupees |
| 09:15 | New merchant API writes both values | Begin historical conversion |
| 10:45 | Account 101 backfilled at ₹1,000 | Mark the range complete |
| 10:47 | Legacy console lowers the limit to ₹750 | Only the rupee field changes |
| 11:00 | No null values remain | Mark backfill complete |
| 11:02 | Canary reader displays ₹1,000 | Disable the new reader and pause conversion |
| 11:07 | Comparison identifies drift in completed ranges | Audit all writers and past decisions |
| 11:21 | A second failure reproduces under concurrent writes | Replace stale client-side conversion |

The release engineer initially assumes the console edited the account while the backfill was running. The audit log disproves that explanation for account 101. The row was converted correctly. The legacy write came later.

### Race A — A writer invalidates completed work

The migration worker reads ₹1,000 and stores 100000 paise. The console later updates the original field to ₹750. The next backfill pass scans only null values. It will never revisit this row.

This failure requires no overlapping transactions. Running the same backfill at a higher isolation level would leave the later legacy write untouched.

### Race B — A backfill overwrites a fresh conversion

For another account, the worker reads ₹1,000 into an application buffer. A newer writer changes both fields to ₹750 and 75000 paise. The worker then submits its previously computed 100000 paise by primary key.

```mermaid
sequenceDiagram
    participant F as Backfill
    participant D as Database
    participant W as New writer
    F->>D: Read rupees and revision 8
    D-->>F: 1000.00
    W->>D: Set 750.00 and 75000 at revision 9
    D-->>W: Commit
    F->>D: Set paise to 100000 using ID only
    D-->>F: One row updated
```

The final state looks identical to race A. The repair differs. Updating every writer prevents A. Protecting the backfill against stale reads prevents B. The team needs both protections before restarting.

## 3. Investigate the affected range

### Step 1 — Establish authority for this phase

The cutover record shows that rupees remained authoritative. No approved writer had switched to paise-only updates. The team verifies the release versions, database roles and audit entries before treating the original field as the repair source.

This decision would be unsafe after a later phase in which some updates exist only in paise. An old column can be complete and stale in exactly the same way as the new one.

### Step 2 — Count missing and divergent rows separately

Run a bounded query against a known range. Coordinate a larger scan with the database owner. The examples assume exact, non-null INR values in the original column.

```sql
SELECT count(*) AS examined,
       count(*) FILTER (WHERE limit_paise IS NULL) AS missing,
       count(*) FILTER (
           WHERE limit_paise IS NOT NULL
             AND limit_paise <> (limit_rupees * 100)::bigint
       ) AS divergent,
       count(*) FILTER (
           WHERE limit_paise > (limit_rupees * 100)::bigint
       ) AS too_permissive
FROM account_limits
WHERE account_id >= $1 AND account_id < $2;
```

A higher stale limit can approve spending the risk team intended to stop. A lower stale limit can decline legitimate transactions. Separate the two populations and assign review priorities.

Calculate the conversion using decimal arithmetic. A floating-point intermediary can introduce a rounding discrepancy. Verify the source scale, allowable range and conversion rules before using an integer cast. In this schema multiplication by 100 produces an exact integer within bigint range.

### Step 3 — Recover past decisions

The current table says little about which limit was used for yesterday’s authorization. The team retrieves the original decision record, account revision, reader build, effective limit and usage snapshot. It compares the observed outcome with the intended decision under the historical policy.

Consider a ₹900 debit against a ₹750 limit when no previous usage exists. The stale ₹1,000 field would permit the debit. If a separate rule declined the payment, the incorrect limit still represents exposure but did not cause an approval.

The team distinguishes exposure, changed decisions and completed financial effects. It does not reverse payments merely because an affected row appeared in a scan.

### Step 4 — Find hidden writers

| Source | Evidence to inspect | Failure it can hide |
|---|---|---|
| Public APIs | Deployment inventory and write traces | An old instance remains behind a load balancer |
| Admin console | Database role, release build and audit entries | Low-volume privileged edits |
| Imports | Batch schedule, file mapping and SQL version | A monthly job has yet to run during the migration |
| Repair scripts | Approved operational procedures | A manual correction updates only one field |
| Rollback image | Compatibility test against expanded schema | Redeploying the old version reintroduces drift |

An absence of legacy writes over a single business day cannot clear a monthly job. Trigger a controlled execution of rare paths or disable them until they comply.

## 4. Stabilize the service

Turn authorization reads back to the verified authoritative field. Confirm the flag reached every instance, including background workers and local configuration caches. Keep the additive schema in place. Dropping the new field while mixed versions are running can turn a correctness defect into an availability outage.

Pause the backfill at a bounded checkpoint. Preserve examples of each discrepancy and the corresponding audit trail. Restrict legacy writes until the platform has one mechanism that keeps both representations consistent.

The recovery team chooses a compatibility function at the database boundary for the remaining rupee-authoritative phase. Its job is to derive the new field on every insert or relevant update. It rejects or reports contrary application assumptions under the team’s rollout policy.

```sql
CREATE FUNCTION mirror_inr_limit() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.limit_paise := (NEW.limit_rupees * 100)::bigint;
    RETURN NEW;
END;
$$;

CREATE TRIGGER mirror_inr_limit_before_write
BEFORE INSERT OR UPDATE OF limit_rupees, limit_paise
ON account_limits
FOR EACH ROW EXECUTE FUNCTION mirror_inr_limit();
```

This example is deliberately one-directional. It overwrites a paise-only change using the authoritative rupees. Deploy it only after excluding paise-only writers. Test bulk imports, trigger order, permissions and any other row-modifying triggers in a representative environment.

A trigger can simplify a mixed-version window, but it also creates behavior outside the application source. The removal plan and owner belong in the migration record from the beginning.

## 5. Expand, reconcile, switch and contract

The team replaces the original “column populated” milestone with a set of explicit release conditions.

```mermaid
flowchart TD
    A[Expand schema] --> B[Cover every write path]
    B --> C[Backfill from current authority]
    C --> D[Compare values and decisions]
    D --> E{Zero unexplained drift?}
    E -->|No| F[Keep old readers and investigate]
    F --> B
    E -->|Yes| G[Canary new readers]
    G --> H[Retire old writers and rollback images]
    H --> I[Contract schema in a later release]
```

### Phase 1 — Expand with a bounded lock wait

For the original expansion, a nullable column without a default avoids rewriting existing row values. PostgreSQL still needs a table lock. A short catalog operation can wait behind a long transaction and delay incoming traffic.

```sql
BEGIN;
SET LOCAL lock_timeout = '500ms';
SET LOCAL statement_timeout = '5s';
ALTER TABLE account_limits ADD COLUMN limit_paise bigint;
COMMIT;
```

The timeouts are illustrative for this small change. Review blockers first. If the operation fails, roll back, verify the actual schema and reschedule. A tight automated retry loop can repeatedly place a disruptive request in the lock queue.

Test clients that depend on column order. Positional inserts, broad row mappings and data exports can fail even when the schema change is additive.

### Phase 2 — Protect ongoing writes

Deploy the compatibility mechanism before the historical conversion. For exclusively controlled services, an application transaction can write both values using one authoritative input. A stored generated column can be suitable when the second representation is permanently derived. PostgreSQL 17 stores generated columns physically, so evaluate the cost of adding one to an existing large table.

Avoid having each version infer which column is newer from whether it is null. A stale value can be perfectly well formed.

### Phase 3 — Repair in small transactions

The following PostgreSQL example selects a bounded group of mismatched rows, locks them and derives the update from the database row. It assumes the write path already preserves the rule for subsequent updates.

```sql
WITH batch AS (
    SELECT account_id
    FROM account_limits
    WHERE account_id >= $1 AND account_id < $2
      AND limit_paise IS DISTINCT FROM (limit_rupees * 100)::bigint
    ORDER BY account_id
    LIMIT 500
    FOR UPDATE SKIP LOCKED
)
UPDATE account_limits AS a
SET limit_paise = (a.limit_rupees * 100)::bigint
FROM batch
WHERE a.account_id = batch.account_id
RETURNING a.account_id;
```

Commit each bounded unit and record its progress. A batch returning zero rows can mean that the remaining mismatches are locked. Run a final comparison without skipping locked work and revisit unresolved ranges. A single pass with a monotonically increasing cursor can leave holes behind it.

Measure write latency, replication delay, generated WAL, dead tuples, storage capacity and the work required for each scan. A batch size of 500 says little about the number of rows examined to find those 500 candidates. Partition the scan into manageable ranges and inspect its plan.

### Phase 4 — Enforce and validate the invariant

During the compatibility phase, a database constraint can protect against drift. Introduce it only with a tested plan for existing mismatches and every write path.

```sql
ALTER TABLE account_limits
ADD CONSTRAINT limit_representations_agree
CHECK (limit_paise IS NOT NULL
       AND limit_paise = (limit_rupees * 100)::bigint) NOT VALID;
```

A new check marked `NOT VALID` still applies to new and updated rows. An unrelated update to an existing invalid row can fail. The team first brings old rows into compliance and exercises the write paths under the new rule.

```sql
ALTER TABLE account_limits
VALIDATE CONSTRAINT limit_representations_agree;
```

Validation has its own resource and locking costs. The explicit null test matters because a SQL check that evaluates to unknown can otherwise permit a missing value.

### Phase 5 — Switch behavior, then remove dependencies

Run the old and new decision logic against the same input snapshot. Record any difference without executing a second real authorization. Include zero limits, fractional rupees, large limits and requests just above or below the boundary.

Enable the new reader for a small cohort. Continue maintaining the old field while rollback remains an option. When the team later makes paise authoritative, change the compatibility mechanism deliberately. Drain old writers, coordinate the authority switch and prove the reverse path if the old reader must remain available.

```mermaid
flowchart TD
    I[Validated INR amount] --> W[One authoritative write path]
    W --> D[(Compatible account row)]
    D --> O[Current decision]
    D --> N[Shadow decision]
    O --> A[One authorization effect]
    O --> C[Compare with same usage snapshot]
    N --> C
    C --> G[Release gate]
```

Remove the old reader, compatibility trigger, dependent checks and obsolete column only after reviewing their dependencies and replacement constraints. The final schema must still enforce a mandatory nonnegative amount. A rollback image that requires a dropped field is no longer a rollback option.

## 6. Hands-on lab A — Reproduce both stale-value races

Save the following block as `limits.py` and run it with Python 3. The program uses exact decimal values and explicitly schedules the relevant reads and writes. It models row revisions rather than starting a PostgreSQL server.

```python
from dataclasses import dataclass
from decimal import Decimal

def paise(rupees):
    value = Decimal(rupees) * 100
    if value != value.to_integral_value() or value < 0:
        raise ValueError("invalid INR limit")
    return int(value)

@dataclass
class Row:
    rupees: str
    minor: object = None
    revision: int = 0

    def set_limit(self, value, compatible):
        converted = paise(value)
        self.rupees = value
        if compatible:
            self.minor = converted
        self.revision += 1

    def repair(self, expected_revision):
        if expected_revision != self.revision:
            return False
        self.minor = paise(self.rupees)
        self.revision += 1
        return True

    def valid(self):
        return self.minor == paise(self.rupees)

a = Row("1000.00")
assert a.repair(0)
a.set_limit("750.00", compatible=False)
assert a.minor is not None and not a.valid()
print("legacy writer", a)

b = Row("1000.00")
buffered = paise(b.rupees)
b.set_limit("750.00", compatible=True)
b.minor = buffered
assert not b.valid()
print("stale worker", b)

c = Row("1000.00")
seen = c.revision
c.set_limit("750.00", compatible=True)
assert not c.repair(seen)
assert c.valid() and c.minor == 75000
assert c.repair(c.revision)
assert c.valid()
for value in ("0.00", "0.01", "125.25", "999999999999.99"):
    c.set_limit(value, compatible=True)
    assert c.valid()
assert paise("0.00") == 0
print("PASS")
```

### Interpret the output

The first row fails after an old writer runs. The second fails after the stale worker runs. For the third row, the worker detects a changed revision and declines the write. The fresh row remains correct.

The revision technique depends on every relevant writer incrementing the revision. A forgotten script that changes the amount without updating the revision defeats the guard. The production SQL example instead derives the amount from the current locked row.

### Try three variations

1. Make the legacy writer maintain both fields. Leave the unsafe buffered worker unchanged. Which failure survives?
2. Give the source the value `12.345`. The model rejects it. Decide whether a real migration should reject, quarantine or round such inputs under an approved business rule.
3. Replace the check for a missing value with a truthiness test. Set the amount to zero and explain why treating zero as missing can change an authorization decision.

## 7. Hands-on lab B — Test decisions at the boundary

A successful data comparison does not prove that the new reader interprets the units correctly. A developer can compare an integer paise limit with an amount still expressed in rupees. The following independent test compares two implementations over a small input space.

```python
from decimal import Decimal
from itertools import product

def legacy(limit, used, requested):
    scale = Decimal("100")
    return Decimal(used) / scale + Decimal(requested) / scale <= Decimal(limit)

def migrated(limit_minor, used, requested):
    return used + requested <= limit_minor

cases = 0
for limit, used in product(("0.00", "0.01", "750.00", "1000.25"), (0, 1, 50000)):
    minor = int(Decimal(limit) * 100)
    remaining = minor - used
    requests = {1, 2, 90000, remaining - 1, remaining, remaining + 1}
    for requested in sorted(x for x in requests if x > 0):
        assert legacy(limit, used, requested) == migrated(minor, used, requested)
        cases += 1

assert migrated(100000, 0, 90000)
assert not migrated(75000, 0, 90000)
print("PASS", cases, "decision comparisons")
```

The two final assertions show the original exposure. With no prior usage, the same ₹900 debit receives opposite answers under the old and reduced limits.

Extend the test with a deliberately incorrect strict inequality in the new implementation. A request exactly equal to the remaining capacity should expose the regression. A suite containing only obviously allowed and obviously disallowed requests can miss that boundary.

## 8. Five interview questions and model answers

### 1. All rows are backfilled. Why did the new reader return the wrong amount?

A non-null column can contain an older revision. I would compare both values using the authorized conversion, inspect legacy writers and reconstruct whether a worker applied data read before a later edit.

### 2. How do you run a large backfill without overriding concurrent updates?

I would first protect ongoing writes. Then I would derive each value from the current locked row or use a version predicate and re-read conflicts. I would commit bounded units, monitor production impact and reconcile skipped ranges.

### 3. Is adding a nullable column a zero-downtime operation?

It can avoid a table rewrite in this case, but the schema change still needs a lock. I would assess blockers, set a bounded wait, exercise old clients and plan how to verify the result after any timeout.

### 4. Why not roll back by dropping the new column?

New processes may still depend on it, and a later phase may already contain changes unique to it. I would identify the current authority, route compatible readers to it and preserve both fields until the rollback dependencies are understood.

### 5. What evidence would convince you to remove the old representation?

I would require a complete writer inventory, validated row equivalence, matching decisions on representative inputs, successful mixed-version and rollback drills, and confirmation that delayed jobs and recovery images no longer depend on the old field.

## 9. Closing the incident

The next migration dashboard displays three numbers. How many rows remain unconverted? How many disagree with the authoritative amount? How many shadow decisions differ from the live decision?

The team tests the emergency console during the canary. A risk analyst lowers a limit while the worker is converting that account. The decision engine rejects a debit above the new limit. That single exercise covers the behavior the original 100% progress bar missed.

**Next chapter — A Batch Processing Failure Delayed Financial Settlement.** A worker stops halfway through an outbound file. How can the team determine which instructions are safe to send again?

## Technical references

- [PostgreSQL 17 — ALTER TABLE and constraint validation](https://www.postgresql.org/docs/17/sql-altertable.html)
- [PostgreSQL 17 — Numeric types and precision](https://www.postgresql.org/docs/17/datatype-numeric.html)
- [PostgreSQL 17 — Explicit locking](https://www.postgresql.org/docs/17/explicit-locking.html)
- [PostgreSQL 17 — SELECT locking clauses](https://www.postgresql.org/docs/17/sql-select.html)
- [PostgreSQL 17 — Generated columns](https://www.postgresql.org/docs/17/ddl-generated-columns.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/library/decimal.html)
