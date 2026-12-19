# Chapter 47 — Financial Reports Did Not Match Transaction Records

*Distributed Systems Through Production Failures · Part 10 — Advanced Enterprise and Fintech Failures*  
**Bhawani Shanker**

The control total is ₹12,000. The report total is ₹12,000. The reconciliation dashboard displays a green tick.

A merchant calls to ask why the platform has deducted a refund she never issued. The analyst opens the report and finds the refund under the correct customer name, with the correct amount and the wrong merchant ID.

Five minutes later, another merchant asks why a capture is missing.

The finance team has a decision to make before the next payout run. Can it trust a report that balances to the last paise?

This fictional incident follows a merchant activity statement from the transaction journal through a warehouse transformation and into a published file. The exercise uses a deliberately small control population. Every error can be explained without resorting to a statistical sample.

## 1. Agree on the question the report answers

A marketplace gives each merchant a daily statement of captured payments and completed refunds. A separate service calculates payouts using settled funds, fees, reserves and prior adjustments. The reports share some identifiers and amounts, but they answer different questions.

The activity statement describes signed movements effective during a business day. A capture contributes a positive amount. A completed refund contributes a negative amount on its own effective date. The statement keeps each currency separate.

The team does not use the word “transaction” as a unique identifier. A customer payment can have two partial captures and three refunds. Each financial movement has a distinct immutable movement ID within a provider account.

```mermaid
flowchart TD
    G[Provider movements] --> L[(Transaction journal)]
    L --> C[Change stream]
    C --> W[(Warehouse facts)]
    M[Merchant assignment history] --> J[Report transformation]
    W --> J
    J --> S[Merchant statements]
    L --> T[Control total]
    S --> V[Compare grand totals]
    T --> V
```

### The report contract

| Decision | Definition for this exercise |
|---|---|
| Grain | One row per provider account and movement ID |
| Time basis | Effective timestamp in the merchant reporting calendar |
| Business day | Local midnight inclusive through the next local midnight exclusive |
| Close | Include journal records visible through a recorded source checkpoint |
| Ownership | Merchant entitled to the movement under the original transaction contract |
| Value | Signed integer minor units and a separate currency code |
| Corrections | Preserve the published edition and issue a traceable replacement or adjustment |

The ownership rule is specific to this marketplace. A store can change operator. The agreement assigns a refund to the merchant responsible for the original purchase. Using the merchant that owns the store today can produce a valid lookup and an incorrect statement.

### Why the settlement export differs

Consider the ₹3,600 ticket from Chapter 46. The gateway captures it on Monday. The refund completes on Tuesday. The processor includes the capture in a Wednesday payout and deducts the refund on Thursday.

The activity report and the payout report can both be correct with different daily amounts. Before comparing files, identify which event controls inclusion, which date applies and which amount is gross or net. A formula designed to force these reports to match by day would manufacture adjustments.

## 2. Reconstruct the ₹12,000 day

The analyst isolates a closed set of five INR movements. All belong to the same provider account. The journal records the following approved population.

| Movement | Merchant | Type | Signed amount |
|---|---|---|---:|
| C-11 | A | Capture | ₹5,000 |
| C-12 | A | Capture | ₹2,000 |
| R-13 | A | Refund | −₹1,000 |
| C-14 | B | Capture | ₹2,000 |
| C-15 | B | Capture | ₹4,000 |
| **Total** | | | **₹12,000** |

The generated report also contains five rows.

| Movement | Merchant | Type | Signed amount |
|---|---|---|---:|
| C-11 | A | Capture | ₹5,000 |
| C-12 | A | Capture | ₹2,000 |
| C-12 | A | Capture | ₹2,000 |
| R-13 | B | Refund | −₹1,000 |
| C-15 | B | Capture | ₹4,000 |
| **Total** | | | **₹12,000** |

Write down the differences before reading further. How many movement identities are affected? How many merchants need a corrected statement? Would comparing the sum of positive amounts and the sum of negative amounts reveal the problem?

Both populations have ₹13,000 in captures and ₹1,000 in refunds. The duplicated capture exactly offsets the missing capture. Moving a refund between merchants leaves both global totals unchanged.

| Merchant | Journal | Published | Published minus journal |
|---|---:|---:|---:|
| A | ₹6,000 | ₹9,000 | +₹3,000 |
| B | ₹6,000 | ₹3,000 | −₹3,000 |

The absolute differences sum to ₹6,000. It would be misleading to report ₹6,000 of missing cash. The same allocation error appears on both sides. The platform has misstated two merchant positions, while the global movement total remains unchanged.

## 3. Follow the evidence through the pipeline

### Incident timeline

| Time | Observation | Action |
|---|---|---|
| 00:10 | Close service records the source checkpoint | Freeze the journal population |
| 00:12 | Warehouse job retries a partially written batch | A duplicate C-12 enters staging |
| 00:14 | Statement build starts despite an incomplete partition | C-14 misses the published edition |
| 00:16 | Merchant lookup resolves R-13 to the current operator | Refund moves from A to B |
| 00:20 | Row count and grand totals match | Publication proceeds |
| 08:35 | Merchant B disputes the refund | Preserve the issued file and publication manifest |
| 08:42 | Merchant A reports an unexpected excess | Stop downstream use of the affected edition |
| 09:05 | Movement-level comparison identifies three keys | Prepare a corrected edition and review recipients |

The calls come from opposite sides of the same defect. A merchant complaining about an unexpected credit is as valuable an incident signal as one reporting a deduction.

### Step 1 — Preserve the exact published bytes

The report portal normally regenerates a file when an analyst requests a preview. That operation reads the latest warehouse state. By 08:35 the missing partition has arrived. A preview now includes C-14 and no longer reproduces the original customer experience.

Retrieve the actual edition delivered to the merchant. Preserve its digest, generation ID, business calendar, source checkpoint, transformation revision, delivery log and recipient list. Store evidence under restricted access. A file delivered to the wrong merchant can also raise a confidentiality concern that requires its own review.

### Step 2 — Reconstruct the source population

Use a stable snapshot or an immutable journal with a source-defined checkpoint. The following example assumes a single committed, ordered journal position and an append-only movement table. Each adjustment is a new movement. The two timestamp parameters are already resolved UTC instants for the local business day.

```sql
SELECT provider_account, movement_id, original_merchant_id AS merchant_id,
       currency, signed_minor, effective_at
FROM financial_movements
WHERE effective_at >= $1
  AND effective_at < $2
  AND journal_position <= $3
  AND movement_type IN ('capture', 'completed_refund');
```

A sequence allocated before commit is not automatically a committed high-water mark. In a partitioned stream the checkpoint can be a vector of partition offsets. Use a barrier or other protocol that establishes which committed records are included. A maximum observed ID is dangerous when earlier records can still arrive.

### Step 3 — Separate duplicate keys from conflicting values

Check key multiplicity before joining the two populations. If one table has two copies and the other has three, an ordinary equality join can produce six matches. The comparison itself can exaggerate the defect.

```sql
SELECT provider_account, movement_id, count(*) AS copies,
       count(DISTINCT (merchant_id, currency, signed_minor)) AS variants
FROM issued_lines
WHERE edition_id = $1
GROUP BY provider_account, movement_id
HAVING count(*) > 1;
```

Two identical copies point toward a replay or fan-out join. Two variants deserve additional scrutiny. A change to the merchant, amount or currency cannot be repaired by selecting an arbitrary row.

For the next query, the team materializes a unique expected set and a unique issued set after isolating duplicates on both sides. It keeps the duplicate exception list separately. The sets have non-null keys and contain only the chosen edition and checkpoint.

```sql
SELECT COALESCE(e.provider_account, i.provider_account) AS account,
       COALESCE(e.movement_id, i.movement_id) AS movement,
       CASE
         WHEN e.movement_id IS NULL THEN 'unexpected'
         WHEN i.movement_id IS NULL THEN 'missing'
         WHEN (e.merchant_id, e.currency, e.signed_minor)
              IS DISTINCT FROM
              (i.merchant_id, i.currency, i.signed_minor)
           THEN 'changed'
         ELSE 'matched'
       END AS result
FROM expected_unique e
FULL OUTER JOIN issued_unique i USING (provider_account, movement_id);
```

The full join preserves unexpected rows as well as missing ones. A comparison driven only by journal keys would miss an invented movement in the report.

### Step 4 — Locate the first disagreement

```mermaid
flowchart TD
    A[Expected journal keys] --> B{Present once in staging?}
    B -->|Missing| C[Check partition progress]
    B -->|Repeated| D[Inspect replay and batch identity]
    B -->|Yes| E{Merchant and amount agree?}
    E -->|No| F[Inspect historical ownership join]
    E -->|Yes| G[Compare exported bytes and recipient]
```

C-12 appeared twice before the merchant join. The loader acknowledged progress only after an entire batch, but wrote part of that batch directly into visible staging. A crash exposed a prefix, and the retry appended the same prefix again.

C-14 was present in the journal and absent from staging at build time. The close job waited for a fixed delay. One stream partition was still behind the recorded checkpoint. The delay had worked for months because normal ingestion took less than a minute.

R-13 appeared once in staging with the correct original merchant. The transformation joined the store ID to the current owner and replaced the original assignment. The error survived a perfect replay of the same code.

The team now has three causes and one failed control. A single instruction to rerun the report would repair only the late arrival.

## 4. The date boundary is another input

The marketplace reports in India Standard Time. For 12 March 2026, local midnight corresponds to 18:30 UTC on 11 March. The next local midnight corresponds to 18:30 UTC on 12 March.

A filter using the UTC date would exclude the first five and a half hours of local activity and include part of the following business day. The totals can approximately balance on a steady-volume platform. Complaints cluster around midnight, where the errors are concentrated.

```sql
SELECT timestamp '2026-03-12 00:00' AT TIME ZONE 'Asia/Kolkata' AS start_at,
       timestamp '2026-03-13 00:00' AT TIME ZONE 'Asia/Kolkata' AS end_at;
```

These expressions produce timestamp-with-time-zone values. The session time zone controls how they display. Persist the calendar identifier and resolved instants in the report manifest.

In markets observing daylight saving time, a local day can contain 23 or 25 elapsed hours. Resolve each boundary under the relevant time-zone rules. Adding a fixed 86,400 seconds to a start instant can move the cutoff.

### Effective time and arrival time

An event effective at 23:59 can reach the warehouse at 00:08. Its effective time determines the economic day under the example contract. The close checkpoint determines whether the current edition includes it.

If the movement committed before the recorded checkpoint and a partition has yet to deliver it, the edition is incomplete. If the movement first committed after that checkpoint, the late-arrival policy determines whether to issue a replacement or a later adjustment. Those are different operational decisions.

## 5. Contain the error and repair the statements

### Stop the affected edition

Disable new downloads of the defective edition while retaining its evidence. Identify customers who already received it through email, file transfer or API. A corrected portal view cannot retract a file already imported into a merchant’s accounting system.

Check which consumers use the report. In this case the payout calculator reads its own settlement ledger. The incident lead confirms that the incorrect file did not trigger a payment. If the payout service had consumed the file, finance would need a separate reconciliation of actual funds before proposing any adjustment.

### Build a replacement from the original checkpoint

1. Recover the original expected population from the close manifest. Record any differences introduced by later corrections separately.
2. Materialize the complete source partition set. Make duplicate deliveries harmless by staging on the movement identity and detecting conflicting payloads.
3. Apply the ownership rule using the approved source mapping. Verify how historical corrections are represented.
4. Generate a new edition in isolation. Compare every movement and reconcile positive amounts, negative amounts and counts by merchant and currency.
5. Obtain review for the exact file digest and publish the replacement with a reference to the superseded edition.

A downstream importer must know whether the new artifact replaces the previous one or supplies a delta. Sending a complete replacement to an additive importer can double the entire day.

```mermaid
flowchart TD
    A[Preserve original edition] --> B[Freeze dependency manifest]
    B --> C[Build replacement in isolation]
    C --> D{All identities and dimensions agree?}
    D -->|No| E[Quarantine exceptions]
    D -->|Yes| F[Approve exact file digest]
    F --> G[Publish with supersession reference]
    G --> H[Verify consumer acknowledgement]
```

### Explain the correction

Merchant A’s replacement reduces the reported amount by ₹3,000. Removing the extra capture reduces it by ₹2,000. Returning the refund deduction to A reduces it by a further ₹1,000. Merchant B receives the missing capture and loses the incorrect deduction.

The communication should name the affected edition, corrected edition, period, change and required import action. State whether actual payouts changed only after independently checking the payout path.

## 6. Redesign publication as a controlled transition

The original scheduler triggered publication at a clock time. The revised scheduler creates an immutable candidate edition. Publication depends on complete input progress, a movement-level comparison and recorded authorization for that candidate.

```mermaid
flowchart TD
    J[Journal checkpoint] --> E[Independent expected set]
    P[Partition progress] --> B[Build candidate edition]
    H[Historical ownership] --> B
    B --> V[Compare keys, values and counts]
    E --> V
    V --> Q{Exceptions resolved?}
    Q -->|No| R[Hold candidate and alert]
    Q -->|Yes| S[Publish versioned statements]
```

The independent control should avoid reusing the transformation that produced the statement. If both pipelines resolve ownership through the same incorrect current-owner join, agreement provides weak evidence.

| Control | Detects | Limitation |
|---|---|---|
| Global signed sum | Large net discrepancies | Opposite errors cancel |
| Per-merchant and currency controls | Misallocated amounts | Equal-value swaps within a group can escape |
| Key multiplicity | Missing and repeated identities | Cannot detect changed values on its own |
| Full normalized row comparison | Changed merchant, currency, amount and other covered fields | Requires a trustworthy independent population |
| Delivery acknowledgement | A consumer received an identified edition | Does not prove correct interpretation by its importer |

### When the comparison is expensive

For high-volume reports, partition both sets using the same deterministic key ranges. Compare counts and canonical digests per partition, then inspect differences at row level. Define a stable field order, number representation, null encoding and row ordering. Retain duplicate multiplicity. A set of distinct row hashes can conceal an identical duplicate.

A partition comparison saves investigation time. It cannot compensate for omitted fields or shared mistakes in the expected and issued populations. Periodically exercise known errors and confirm that each control fails for the intended reason.

## 7. Hands-on lab A — Make every total pass

Save this as `statement_check.py` and run it with Python 3. Values are in paise. The provider account and currency are constant in this small fixture.

```python
from collections import Counter, defaultdict

expected = [
    ("C-11", "A", 500000), ("C-12", "A", 200000),
    ("R-13", "A", -100000), ("C-14", "B", 200000),
    ("C-15", "B", 400000),
]
issued = [expected[0], expected[1], expected[1],
          ("R-13", "B", -100000), expected[4]]

def controls(rows):
    values = [v for _, _, v in rows]
    return (len(rows), sum(values), sum(v for v in values if v > 0),
            sum(v for v in values if v < 0))

def merchants(rows):
    result = defaultdict(int)
    for _, merchant, value in rows:
        result[merchant] += value
    return dict(result)

def audit(left, right):
    counts = Counter(key for key, _, _ in right)
    duplicates = {key for key, n in counts.items() if n > 1}
    missing_rows = Counter(left) - Counter(right)
    extra_rows = Counter(right) - Counter(left)
    return duplicates, missing_rows, extra_rows

assert controls(expected) == controls(issued) == (5, 1200000, 1300000, -100000)
assert merchants(expected) == {"A": 600000, "B": 600000}
assert merchants(issued) == {"A": 900000, "B": 300000}
duplicates, missing, extra = audit(expected, issued)
assert duplicates == {"C-12"}
assert missing == Counter([expected[2], expected[3]])
assert extra == Counter([expected[1], ("R-13", "B", -100000)])
print("missing or changed", missing)
print("extra or changed", extra)

replacement = list(reversed(expected))
assert audit(expected, replacement) == (set(), Counter(), Counter())
print("PASS")
```

### Read the exceptions

R-13 appears once on each side of the difference. The journal version is missing and the issued version is unexpected. They are two representations of one changed movement. Group by the stable business key before assigning work to separate teams.

The replacement reverses row order. It still passes the content check because this report treats line order as immaterial. A file format with mandatory ordering needs its own sequence test. A byte-level digest answers whether the artifact changed, while a normalized comparison answers which business facts changed.

### Try three variations

1. Swap the equal-value C-12 and C-14 merchant assignments in a clean copy of the journal. The merchant totals remain equal. Check whether the movement comparison catches the swap.
2. Assign a different currency to one row and extend the key and amount controls appropriately. Verify that a combined numerical sum cannot hide the mismatch.
3. Duplicate an entire retry batch and replace the counters with ordinary sets. Observe what information disappears. Restore multiplicity before relying on the check.

## 8. Hands-on lab B — Test the calendar

Use Python 3.9 or later with an installed IANA time-zone database. Save this block as `business_day.py`. The exercise converts each local midnight separately before subtracting the resulting UTC instants.

```python
from datetime import date, datetime, time, timedelta, timezone
from zoneinfo import ZoneInfo

def bounds(day, zone):
    tz = ZoneInfo(zone)
    def midnight(d):
        return datetime.combine(d, time.min, tzinfo=tz).astimezone(timezone.utc)
    return midnight(day), midnight(day + timedelta(days=1))

start, end = bounds(date(2026, 3, 12), "Asia/Kolkata")
assert start.isoformat() == "2026-03-11T18:30:00+00:00"
points = [start - timedelta(microseconds=1), start,
          end - timedelta(microseconds=1), end]
assert [start <= p < end for p in points] == [False, True, True, False]
for day, hours in [(date(2025, 3, 9), 23), (date(2025, 11, 2), 25)]:
    lo, hi = bounds(day, "America/New_York")
    assert hi - lo == timedelta(hours=hours)
    print(day, hours)
print("PASS")
```

The start belongs to the report. The next midnight belongs to the following report. The last representable microsecond before the boundary is included without making the production query depend on timestamp precision.

For a market that closes at a time other than midnight, confirm how the business handles a repeated or nonexistent local time. The two markets and dates above illustrate ordinary midnight boundaries. They do not define every country’s financial calendar.

## 9. Five interview questions and model answers

### 1. The counts and totals match. Why do you still need a row-level comparison?

Equal-value errors can cancel. I would compare movement identities with multiplicity and verify the merchant, currency, signed amount and relevant date. I would also check whether the expected population comes from an independent source.

### 2. Why can a rerun produce a different result even with identical code?

Late arrivals, mutable ownership tables and different source snapshots can change the input. I would preserve the original edition and rerun against a recorded checkpoint, transformation version and historical reference data.

### 3. How would you distinguish a late transaction from a missing one?

I would compare its source commit position with the edition’s checkpoint and inspect partition progress. A movement committed before the cutoff belongs to the original population under this contract. A later correction follows the documented revision policy.

### 4. The published amount is wrong. Should you immediately adjust the merchant payout?

I would first trace the payout calculator’s actual inputs and verify the external settlement. A statement defect may have no effect on money movement. Any financial correction needs independent evidence and approval.

### 5. How do you prevent a corrected file from being imported twice?

I would assign immutable edition identifiers, label the replacement or delta semantics, reference the superseded artifact and require duplicate-resistant import handling. I would reconcile consumer acknowledgements against the exact issued digest.

## 10. Closing the incident

The finance analyst adds a test population to every release. It contains a duplicate, a missing equal-value movement and a refund assigned to a different merchant. All the old controls still pass. Publication must now stop.

The next morning both merchants see ₹6,000. The most valuable evidence sits behind that total. Each merchant can identify the exact movements that produced it.

**Next chapter — A Zero-Downtime Database Migration Went Wrong.** The team changes how financial amounts are stored while old and new application versions continue to write.

## Technical references

- [PostgreSQL 17 — Date and time functions](https://www.postgresql.org/docs/17/functions-datetime.html)
- [PostgreSQL 17 — Joined tables and outer joins](https://www.postgresql.org/docs/17/queries-table-expressions.html)
- [Python — IANA time-zone support](https://docs.python.org/3/library/zoneinfo.html)
- [Stripe — Balance report definitions](https://docs.stripe.com/reports/balance)
