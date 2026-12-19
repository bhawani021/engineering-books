# Chapter 45 — Backups Existed but Recovery Failed

*Distributed Systems Through Production Failures · Part 9 — Observability and Operational Failures*  
**Bhawani Shanker**

At 02:00, the backup dashboard reports its ninety-third consecutive successful night. At 09:15, a database engineer starts a scheduled recovery exercise. By 09:27, the restored database is accepting connections.

At 09:29, a finance analyst asks for the evidence attached to invoice 671.

The application displays a file name, the correct amount and a download button. Clicking the button produces a permissions error. The engineer signs in with an administrator account and downloads the file successfully.

“Can we mark the exercise as passed?”

The analyst asks the engineer to open invoice 672.

This time the download works, even with the ordinary recovery account. The document belongs to yesterday’s revision. Its amount differs from the approved invoice by ₹18,000.

This fictional exercise follows an invoice platform through two independent failures. The team can recover the database. It cannot yet reconstruct the service that an auditor or a customer would use.

## 1. Decide what the backup must recover

A supplier uploads an invoice. An intake service stores the original file in object storage and records a document reference in PostgreSQL. A reviewer can replace a draft before approval. The system records the approved amount, currency and a digest of the bytes reviewed. An independent approval journal records the decision.

```mermaid
flowchart TD
    S[Supplier] --> I[Invoice intake]
    I --> P[(PostgreSQL)]
    I --> O[Versioned document store]
    R[Reviewer] --> A[Approval service]
    A --> P
    A --> J[Approval journal]
    P --> B[Base backup and WAL archive]
    O --> C[Document copy job]
```

The database team takes physical base backups and continuously archives write-ahead log records. The storage team copies documents to a recovery account. The identity team maintains the role that the application assumes during a disaster. Each team tests its own component.

The contract between the components is incomplete. The invoice row records a mutable object key such as `supplier-8/672.pdf`. The recovery copy job exposes the most recently copied version under that name. The approval journal knows which bytes were approved, but the restore procedure never consults it.

### What does success mean?

The business owner chooses a recovery target of 09:00 UTC. For every invoice approved through that boundary, a reviewer must be able to retrieve the exact bytes associated with the approval, using the recovery application’s normal permissions. An approval after 09:00 must stay outside the reconstructed state.

The exercise has a 45-minute recovery time objective. The clock starts when the recovery lead declares the exercise at 09:15. The team agrees to count access setup, validation and service checks. A separate five-minute recovery point objective concerns the acceptable age of recoverable data in a real outage. Today’s deliberately historical target tests consistency at a chosen boundary. It cannot establish that the latest available point is within five minutes of now.

| Recovery question | Evidence required |
|---|---|
| Can we retrieve the artifacts? | Recovery identity reads the selected backup, WAL and document versions |
| Can we reconstruct the database? | Recovery reaches the target on the expected timeline |
| Can we reconstruct the application? | A compatible application reads the restored schema and retrieves documents |
| Can we trust the result? | Approval IDs, amounts and document digests agree with independent evidence |
| Can we do it in time? | Timed drill through the first verified business workflow |

A successful backup job answers a narrower question about the work that job performed. The incident begins when the team treats its status as an answer to all five questions.

## 2. Reconstruct the exercise

### Timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 09:15 | Recovery lead chooses the 09:00 checkpoint | Start the clock and record source identities |
| 09:20 | Backup files pass the configured verification | Restore the database into isolation |
| 09:27 | Database accepts read queries | Launch the recovery application |
| 09:29 | Invoice 671 returns an access failure | Compare application and administrator identities |
| 09:33 | Invoice 672 opens with a different amount | Stop the acceptance test and preserve both files |
| 09:42 | Storage inventory shows two revisions under one key | Match historical versions against approval digests |
| 09:54 | Recovery role can read the approved objects | Run the full invoice comparison |
| 10:00 | The recovery deadline passes | Record the missed objective |
| 10:07 | All scoped invoices and negative controls pass | Close the functional test at 52 minutes |

The recovery was useful even though it missed the objective. It revealed a permissions dependency and a version-selection error without putting live customer records at risk.

### What would have happened in production?

The first error would have produced visible support tickets. The second could have gone unnoticed. A finance analyst downloading the wrong invoice might approve an incorrect adjustment or send evidence that contradicted the ledger.

The team places the affected workflow behind a clear unavailable state during a real recovery. An operator may be able to reopen unrelated features earlier. That decision depends on whether those features can make commitments against invoices that have yet to be verified.

## 3. Follow one document all the way back

The team starts with invoice 672. The application log contains a success status and a byte count. Neither proves which revision was returned.

```text
08:14  object key=supplier-8/672.pdf  revision=v1  amount=92000 INR
08:20  recovery copy completes for v1
08:43  supplier submits revision v2               amount=110000 INR
08:48  reviewer approves v2                      digest=H2
09:00  requested recovery boundary
09:03  supplier uploads an amendment v3          digest=H3
09:29  recovery download returns v1              digest=H1
```

Here H1, H2 and H3 abbreviate distinct recorded digests. The live object history retains v2. The recovery copy job had only published v1 by the selected checkpoint. Repeating a copy of the current object after the exercise began would bring in v3. Neither the previous copy nor the latest source file represents what the reviewer approved.

```mermaid
flowchart TD
    A[Original v1] --> B[Approved v2]
    B --> C[Later amendment v3]
    A --> D[Recovery copy points to v1]
    B --> E[Approval journal identifies v2]
    C --> F[Current object points to v3]
    E --> G[Resolve exact historical version]
```

### Step 1 — Classify the failure before changing access

Use the application identity to check one known accessible object, the failing object and a deliberately forbidden object. Record the identity, resource, version, account and audit decision. Avoid recording signed URLs or document contents in logs.

For invoice 671, the role can locate the object but cannot use the required decryption key under the recovery account’s policy. The administrator’s success narrowed the problem. It did not establish that the application could perform the operation.

The team grants only the required recovery access through the existing identity process. It repeats the test using a fresh application session. The forbidden object must remain inaccessible. A broad administrative grant would make the positive test pass while silently breaking tenant isolation.

### Step 2 — Compare identities before totals

The approval journal supplies a list of eligible invoice IDs and approved digests at the boundary. A recovery worker reads each selected document with the application role, computes its digest and stages the observation. The following example assumes one approved revision per supplier and invoice at this checkpoint. The two staging tables enforce that composite key.

```sql
SELECT COALESCE(a.supplier_id, r.supplier_id) AS supplier_id,
       COALESCE(a.invoice_id, r.invoice_id) AS invoice_id,
       CASE
         WHEN a.invoice_id IS NULL THEN 'unexpected'
         WHEN r.invoice_id IS NULL THEN 'missing'
         WHEN r.read_ok IS NOT TRUE THEN 'unreadable'
         WHEN r.observed_digest IS DISTINCT FROM a.approved_digest
           THEN 'wrong document'
         WHEN (r.amount_minor, r.currency) IS DISTINCT FROM
              (a.amount_minor, a.currency) THEN 'wrong amount'
         ELSE 'matched'
       END AS disposition
FROM approved_at_target a
FULL OUTER JOIN restored_observations r
  USING (supplier_id, invoice_id);
```

A missing row and a failed download need different owners. Stage a row even when the read fails. Otherwise an access failure will be mistaken for an extraction gap.

For large inventories, partition the work by stable identifier ranges and checkpoint completed ranges. Record the manifest version alongside the result. If the underlying evidence changes midway, restart the affected comparison against one consistent inventory.

### Step 3 — Test both sides of the recovery boundary

Find one transaction known to have committed before the target and another known to have committed after it. Check the application journals as well as the database. A particularly useful negative control is a document with a later revision under the same key.

A recovery that includes every expected approved invoice could still expose tomorrow’s amendment. Count unexpected records and verify document identities even when the totals match.

## 4. How far does backup verification go?

A PostgreSQL physical backup can include a backup manifest describing the backed-up files and required WAL ranges. For a supported plain-format PostgreSQL 17 backup, a recovery engineer can run the matching verification utility against the extracted backup directory.

```bash
pg_verifybackup /recovery/verified-copy/base
```

The path is illustrative. Use an isolated copy, the correct tool version and the actual WAL location for the backup process. Investigate missing files, checksum failures and WAL parsing errors before attempting recovery.

Verification of the WAL required to make the base backup consistent does not establish that every later segment exists through the requested target. A backup ending on Monday can pass its own checks even though a missing Tuesday segment prevents recovery to Wednesday.

| Test | Example defect it exposes | Remaining uncertainty |
|---|---|---|
| Inventory | Expected backup never arrived | File contents may be damaged |
| Manifest verification | File differs from the recorded backup | Recovery beyond the backup may need unavailable WAL |
| Isolated database restore | Missing extension or unreachable recovery target | Application access may fail |
| Workflow validation | Wrong version of an attachment | A sample may miss rare records |
| Full reconciliation | Missing or unexpected approved invoice | Reopening under production load may take longer |

### A second dependency hidden in the calendar

The database retains 30 days of recoverable history. The document store keeps replaced revisions for seven days. On day 12, a historical database row can point to an approved document that has already disappeared.

The useful recovery window is the intersection of the required histories. A 30-day database window cannot extend a seven-day document window. A gap in the middle can also make that intersection discontinuous. Build a calendar of tested checkpoints rather than reporting the oldest date on any one dashboard.

## 5. Recover the service safely

### Establish an isolated destination

Provision a separate account or network with explicit routes only to approved recovery resources. Keep email, webhooks, automated payment submissions and background consumers disabled. Use an internal replacement for external delivery when testing a workflow.

Preserve source artifacts. A recovery application configured with live worker credentials could process pending jobs from the restored database and send invoices a second time. Verify isolation before the first application startup.

### Reconstruct the approved version set

For each eligible approval, resolve its immutable revision or an independently verified digest. If the normal recovery copy lacks it, consult retained versions through an authorized, read-only recovery path. Copy the identified version into the isolated destination and record the source and destination identifiers.

Some stores assign new version identifiers during a copy. A source version and a destination version may identify identical bytes under different names. Preserve that mapping instead of assuming the identifiers will remain equal.

If no matching version exists, record a gap. Possessing an unapproved replacement with the correct amount does not give the team the original signed document.

### Correct access and reopen in stages

1. Validate the recovery role against each required storage location and key policy. Check a denied cross-tenant read.
2. Confirm that the restored application version understands the backup schema and the recovered document references.
3. Compare ledger amounts and currencies, every required document digest and the target approval set.
4. Exercise retrieval through the same route an ordinary reviewer uses. Capture timings and request IDs.
5. Before a real cutover, account for work accepted after the recovery target and verify exclusive ownership of background tasks. A historical drill should never publish its isolated state to live users.

A recovery operator and a finance reviewer sign off separately. One verifies the technical path. The other verifies that the data represents the intended business checkpoint.

## 6. Design a recovery checkpoint the team can prove

The redesigned intake path writes immutable revisions. Approval records the exact revision and digest. A verification worker builds a recovery inventory of approved revisions already available under recovery permissions. The inventory includes the database target, journal high-water mark, application build and required schema version.

```mermaid
flowchart TD
    I[Immutable invoice revision] --> A[Approval with revision and digest]
    A --> J[Independent approval journal]
    A --> P[(Database history)]
    I --> S[Recovery object versions]
    S --> V[Verify access and bytes]
    J --> V
    P --> V
    V --> M[Publish verified checkpoint]
```

If one document is still copying, the worker keeps that checkpoint pending. It can expose an earlier verified checkpoint while reporting how far behind the latest approvals it falls. A missing dependency now affects a visible recovery metric before the next incident.

### Choose the cost of certainty

| Approach | Advantage | Cost |
|---|---|---|
| Verify a sample every hour | Fast signal for broken access or common corruption | Rare invoice classes can escape detection |
| Verify every new approval incrementally | Quickly identifies a missing version | Requires durable progress and reconciliation of late arrivals |
| Periodically restore a complete checkpoint | Tests infrastructure, volume and recovery time together | Consumes isolated compute and storage |
| Keep a prebuilt recovery environment | Cuts provisioning time | Configuration can drift and requires regular maintenance |

The team adds an on-demand drill after changes to identity, encryption, backup tooling or document lifecycle. A weekly exercise that always uses yesterday’s checkpoint will never expose the retention mismatch at day 12.

```mermaid
flowchart TD
    A[Choose checkpoint and start clock] --> B[Restore isolated service]
    B --> C{Expected approvals and bytes agree?}
    C -->|No| D[Preserve exceptions and block release]
    C -->|Yes| E{Negative controls pass?}
    E -->|No| D
    E -->|Yes| F[Record elapsed time and coverage]
```

## 7. Hands-on lab A — A healthy database and a broken recovery

Use Python 3 with its standard library. Save the block as `restore_invoice.py` and run `python3 restore_invoice.py`. It creates a temporary SQLite backup, synthetic document versions and an independent approval inventory. No cloud credentials or customer documents are required.

The simulation uses a Python set to represent access decisions. It demonstrates the acceptance checks. It does not exercise a cloud identity service or PostgreSQL WAL replay.

```python
import hashlib
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory

def digest(data):
    return hashlib.sha256(data).hexdigest()

versions = {
    "671/a": b"invoice 671 INR 4500",
    "672/a": b"invoice 672 INR 92000",
    "672/b": b"invoice 672 INR 110000",
    "672/c": b"invoice 672 INR 111000",
    "673/a": b"invoice 673 INR 700",
}
approved = {
    671: (450000, digest(versions["671/a"])),
    672: (11000000, digest(versions["672/b"])),
}

def inspect(db, mapping, allowed):
    rows = dict(db.execute("SELECT id, amount_minor FROM invoices"))
    issues = {}
    for key in sorted(set(rows) | set(approved)):
        version = mapping.get(key)
        if key not in approved:
            issues[key] = "unexpected"
        elif key not in rows:
            issues[key] = "missing row"
        elif version not in allowed:
            issues[key] = "unreadable"
        elif version not in versions:
            issues[key] = "missing bytes"
        elif (rows[key], digest(versions[version])) != approved[key]:
            issues[key] = "mismatch"
    return issues

with TemporaryDirectory() as folder:
    source = sqlite3.connect(":memory:")
    source.execute("CREATE TABLE invoices(id INTEGER PRIMARY KEY, amount_minor INTEGER)")
    source.executemany("INSERT INTO invoices VALUES (?, ?)",
                       [(671, 450000), (672, 11000000)])
    source.commit()
    path = Path(folder) / "checkpoint.db"
    dest = sqlite3.connect(path)
    source.backup(dest)
    dest.close()
    source.execute("INSERT INTO invoices VALUES (673, 70000)")
    source.commit()

    recovered = sqlite3.connect(path)
    assert recovered.execute("PRAGMA integrity_check").fetchone() == ("ok",)
    copied = {671: "671/a", 672: "672/a"}
    allowed = {"672/a", "672/b", "672/c"}
    issues = inspect(recovered, copied, allowed)
    print("first attempt", issues)
    assert issues == {671: "unreadable", 672: "mismatch"}

    allowed.add("671/a")
    copied[672] = "672/c"
    assert inspect(recovered, copied, allowed) == {672: "mismatch"}
    copied[672] = "672/b"
    assert inspect(recovered, copied, allowed) == {}
    assert inspect(source, copied, allowed) == {673: "unexpected"}
    assert "673/a" not in allowed
    recovered.close()
    source.close()
print("PASS")
```

### Read the evidence

The database integrity check passes before either document fault is corrected. Granting access to 671 fixes one issue. Selecting the newest version of 672 leaves the second issue intact. Only the approved revision satisfies the independent comparison.

The final check deliberately inspects the live source against the historical inventory. Invoice 673 exists there and is correctly classified as unexpected for the drill. This is how a successful connection to the wrong database can fail a business acceptance test.

### Try three variations

1. Delete `versions["672/b"]` after creating the approval inventory. Keep the approved digest. Which evidence can establish that a required file is missing, and which evidence could restore it?
2. Change the restored amount by one paise while leaving the document untouched. Confirm that the comparison rejects the row even though the digest matches.
3. Remove the negative control and connect the checker to the source. Observe which check still catches the mistake. Then consider a source with no new invoices and explain why recording the actual server identity remains important.

## 8. Hands-on lab B — Find the latest defensible recovery point

At 10:00, an incident lead receives the following inventory. Each row represents a complete independently restorable checkpoint. The service has a five-minute RPO. No later changes can be reconstructed outside these checkpoints.

| Checkpoint | Database restore tested | Documents complete | Recovery role tested | Application compatible |
|---|---|---|---|---|
| 09:45 | Yes | Yes | Yes | Yes |
| 09:50 | Yes | Yes | Yes | Yes |
| 09:55 | Yes | No | Yes | Yes |
| 10:00 | Yes | Yes | No | Yes |

Which point can the lead defend immediately? Which test offers the greatest potential improvement?

09:50 is the latest verified checkpoint. Its age is ten minutes. The five-minute objective is already at risk. Testing the 10:00 role against the required versions could close the entire gap. In parallel, investigate the missing 09:55 documents. A more recent complete checkpoint can include a superseding revision that an earlier historical checkpoint still needs.

Now suppose the access test takes eight minutes and the incident deadline is six minutes away. Report both constraints. Do not silently choose an older history on behalf of the business. Preserve incoming work and determine whether any read-only operation can safely resume while the decision is made.

## 9. Five interview questions and model answers

### 1. Every backup job succeeded. Why did the recovery exercise fail?

The jobs covered different artifacts and times. I would start with the first failed customer workflow and identify its database, object, identity and application dependencies. Then I would verify one shared recovery boundary with the same permissions the service will use.

### 2. Does a passing backup verification tool prove that point-in-time recovery will work?

It provides evidence about the backup and the checks the tool performed. I still need the correct WAL through the requested target, compatible runtime dependencies and a successful isolated restore. I would verify known changes on both sides of the target.

### 3. An administrator can open the attachment. Can you release the application?

I would repeat the operation as the application role and check access logs for the relevant version and key. I would also test a forbidden read. Administrator access can conceal both missing privileges and overly permissive emergency changes.

### 4. How would you test a multi-terabyte recovery without paying for a full restore every night?

I would combine frequent incremental verification, rotating workflow samples and scheduled full-volume restores. I would include old checkpoints and uncommon document classes. Only the full-scale exercises provide direct evidence about end-to-end recovery time at that volume.

### 5. The database was ready in twelve minutes. What recovery time would you report?

I would report twelve minutes for database availability and 52 minutes for the validated service. The latter missed its 45-minute objective by seven minutes. I would retain the stage timings so the next exercise can show whether access and version resolution improved.

## 10. Closing the incident

The next exercise begins with a finance analyst choosing an invoice at random. The recovery team must show its approval, open the exact revision as an ordinary reviewer and demonstrate that an unauthorized tenant cannot retrieve it.

Invoice 672 becomes a permanent test fixture. Its three revisions guard against two attractive shortcuts. Restoring the last copied document is wrong. Fetching the latest live document is wrong too. The reviewer needs the document that was approved.

**Next chapter — Payment Gateway Timed Out After Processing a Payment.** The evidence now belongs to a different company. How should a merchant respond when the gateway knows more about a payment than the checkout service does?

## Technical references

- [PostgreSQL 17 — Backup verification and its limits](https://www.postgresql.org/docs/17/app-pgverifybackup.html)
- [PostgreSQL 17 — Backup manifest format](https://www.postgresql.org/docs/17/backup-manifest-format.html)
- [PostgreSQL 17 — Continuous archiving and recovery targets](https://www.postgresql.org/docs/17/continuous-archiving.html)
- [AWS Backup — Restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)
- [Python — SQLite backup API](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.backup)
