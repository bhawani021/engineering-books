# Chapter 5 — The Primary Database Suddenly Failed

*Distributed Systems Through Production Failures · Part 1 — Database Failures*  
**Bhawani Shanker**

At 14:02:10, the payment service sends `COMMIT` for transfer T-804. The next thing the driver receives is an end-of-file error.

At 14:02:11, a customer taps **Try again**.

At 14:02:13, the on-call engineer opens the replication dashboard. A green tile says the standby was less than a second behind. The small print below the tile says the last sample arrived at 14:02:05.

“Can we promote the standby?”

The database engineer asks who can still reach the primary. A payout worker in another availability zone answers by posting a successful transaction.

The team now has two problems. The payment service has lost its connection to the database, and the database is still accepting money movements from somewhere else.

This fictional incident follows a PostgreSQL 17 cluster through a network partition, promotion and reconciliation. All times, amounts and identifiers are illustrative. The first lab explores what a client can know after a lost response. The second creates a real gap in a disposable replication stream.

## 1. The system before the failure

A marketplace operates a payment API and a background payout service. Both write to one PostgreSQL primary. The primary streams its write-ahead log (WAL) to two physical standbys in separate availability zones. Replication is asynchronous.

The API connects through a writer endpoint. A legacy payout worker uses a direct connection string left over from an earlier migration. Its pool can keep established sessions open for hours.

```mermaid
flowchart TD
    C[Customer] --> A[Payment API]
    A --> E[Writer endpoint]
    E --> P[(Primary A)]
    W[Payout worker] -->|Direct connection| P
    P -->|Async WAL| B[(Standby B)]
    P -->|Async WAL| D[(Standby C)]
    P --> H[WAL archive]
    A --> I[Independent request journal]
    O[Outbox delivery worker] --> E
    O --> X[Payment processor]
```

Before posting a transfer, the API durably records the operation ID and request details in an independent intake journal. The payment database stores the operation, ledger entries and any outgoing event in one transaction. A delivery worker later sends the event to the processor using the operation ID as its idempotency key.

These records answer different questions.

| Evidence | What it establishes | What remains uncertain |
|---|---|---|
| Intake journal | The platform accepted a particular instruction | Whether the ledger transaction committed |
| Ledger and operation record | The transaction is present in the database history being inspected | Whether another history contains additional work |
| Outbox record | The transaction created an instruction for delivery | Whether the processor acted on it |
| Processor reference | The processor recorded a particular external outcome | Whether the local ledger agrees |
| Client receipt | The caller observed a successful response | Whether an asynchronous standby received the commit |

The journal is valuable precisely because it survives the loss of a database node. It cannot reconstruct every ledger decision. A request may have failed a balance check, incurred a fee or used an exchange rate that changed a moment later.

### What the team promised

The marketplace has a **90-second recovery time objective (RTO)** for accepting and confirming new payments. Its **recovery point objective (RPO)** for acknowledged transfers is zero data loss. The team also tracks a separate deadline for resolving requests whose outcome is unknown.

The last failover exercise stopped the primary cleanly after both standbys had caught up. Every test payment survived. Nobody had asked what would happen if the final acknowledged commit existed on one machine.

## 2. The incident timeline

A network change isolates the primary from the API and both replication receivers. A smaller network segment containing the payout worker can still reach it. The primary’s local storage remains healthy.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 14:02:05 | Last healthy replication sample | Preserve its timestamp and WAL positions |
| 14:02:10 | T-804 loses its COMMIT response | Mark the outcome pending and retain its operation ID |
| 14:02:13 | A payout succeeds through the direct connection | Block promotion until the old writer is fenced |
| 14:02:18 | Incident lead pauses write admission and delivery | Preserve accepted requests and stop automatic resubmission |
| 14:02:34 | Infrastructure confirms A is powered off and restart is inhibited | Verify the fencing evidence independently |
| 14:02:46 | B has replayed the furthest verified common history available to the team | Record the possible loss window and escalate the RPO exception |
| 14:02:54 | Incident authority accepts a degraded recovery under the emergency policy | Promote B and keep affected accounts on hold |
| 14:03:06 | B accepts a controlled write | Replace stale pooled connections and verify routing |
| 14:03:25 | New payments on cleared accounts meet the service threshold | Keep reconciliation open for the affected interval |
| 14:17:40 | Isolated evidence from A confirms the last payout | Complete the ledger repair and verify processor outcomes |

The emergency decision matters. A team with an absolute prohibition on any possible loss must wait for sufficient evidence or recover the missing WAL before reopening. In this scenario the incident authority explicitly accepts temporary divergence for a bounded set of accounts. A successful promotion cannot grant that authority.

### Business impact

Checkout teams see timeouts. Merchants see payouts marked pending. A customer who received a receipt just before the partition may temporarily find no corresponding transaction in the restored service.

Support needs a precise message. “We received your transfer request and are checking its status. Keep reference T-804. You do not need to submit another payment.” A generic failure screen encourages the customer to create a second instruction while the first one may already have succeeded.

The platform uses independent intake and payout records to identify potentially affected accounts. It holds both sides of uncertain transfers and any dependent activity that could spend those balances. Without a defensible boundary, the team would have to extend the hold or keep writes closed.

## 3. What happened to the last commit?

Chapter 4 ended with PostgreSQL explicitly aborting a transaction. Here the connection disappears before the client learns the outcome. The same driver error can describe several different database histories.

```mermaid
sequenceDiagram
    participant API as Payment API
    participant A as Primary A
    participant B as Standby B
    API->>A: COMMIT T-804
    A->>A: Flush commit record locally
    A->>B: Stream WAL for T-804
    A--xAPI: Response lost
    B->>B: Replay commit
    Note over API: Outcome unknown
```

This diagram shows one possible ordering. Under asynchronous replication, A can also acknowledge a commit before transmitting its WAL to B. The relative order of the client response and standby progress is central to the incident.

| Failure boundary | What the client sees | What B can show after promotion |
|---|---|---|
| Connection breaks before A processes COMMIT | No response | No committed transfer |
| A commits locally but its final WAL never reaches B | No response | No transfer, even though A committed |
| B receives and replays the commit before the response reaches the client | No response | A committed transfer |
| Client receives success before replication stops short of that commit | Success | A missing acknowledged transfer |

The first two rows produce the same evidence at the client and on B. A lookup on B alone cannot distinguish them. Even a unique constraint on B cannot detect a key that vanished with the missing WAL.

### Follow three operations

The recovery team keeps a short list of representative operations rather than treating the entire outage as one undifferentiated retry queue.

| Operation | Last evidence before promotion | Evidence on B | Decision |
|---|---|---|---|
| T-803 · ₹400 | API recorded a successful response | Matching ledger entries and event | Return the existing receipt |
| T-804 · ₹750 | COMMIT response lost | Matching ledger entries and event | Return the recorded result to the retrying customer |
| P-805 · ₹2,000 | Payout worker recorded success on A | No operation record | Hold affected balances and reconcile the missing payout |

T-804 generated the first alarm. P-805 is the confirmed breach of the durability objective. A recovery process that investigates only failed HTTP requests would miss the operation that actually lost its place in the ledger.

## 4. Read replication evidence correctly

### Step 1 — Establish who can reach whom

Compare observations from the API, workers, database hosts and an independent management network. Verify endpoint resolution, existing connections and database identity. A failed health check establishes a failed path from a particular observer.

```sql
SELECT inet_server_addr() AS server_address,
       inet_server_port() AS server_port,
       pg_is_in_recovery() AS in_recovery,
       current_setting('transaction_read_only') AS read_only,
       pg_postmaster_start_time() AS started_at;
```

A Unix-socket connection can return null for the network address. Record the infrastructure instance identifier as well. Two machines can both report that they are out of recovery. Neither answer proves that the cluster has exactly one authorized writer.

### Step 2 — Inspect the sender when it is reachable

Use an authorized monitoring connection to the primary. If it is unreachable, retrieve the last successful sample and label it with its collection time. An empty result after a disconnect is not a measurement of zero lag.

```sql
SELECT clock_timestamp() AS sampled_at,
       application_name, state, sync_state,
       sent_lsn, write_lsn, flush_lsn, replay_lsn,
       pg_wal_lsn_diff(pg_current_wal_flush_lsn(), flush_lsn)
           AS local_to_remote_flush_bytes,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication
ORDER BY application_name;
```

A log sequence number (LSN) identifies a position in WAL. The sender reports progress at several stages. The measurements reflect feedback received from directly connected standbys.

| Position | Question it helps answer |
|---|---|
| `sent_lsn` | How far has the sender transmitted WAL? |
| `write_lsn` | How much has the receiver written to its operating system? |
| `flush_lsn` | How far has the receiver reported durable storage? |
| `replay_lsn` | How far has the standby applied the changes? |

The lag intervals estimate recent replication delays. They can become null on an idle, caught-up system. They do not predict a promotion time or state how many payments are at risk.

### Step 3 — Inspect each candidate directly

```sql
SELECT clock_timestamp() AS sampled_at,
       pg_is_in_recovery() AS standby,
       pg_last_wal_receive_lsn() AS received,
       pg_last_wal_replay_lsn() AS replayed,
       pg_last_xact_replay_timestamp() AS last_replayed_commit_or_abort;

SELECT status, sender_host, received_tli, flushed_lsn,
       last_msg_receipt_time
FROM pg_stat_wal_receiver;
```

The receiver view can be empty after disconnection. The last streaming receive position can also be null if streaming never started. Recovery may have obtained WAL from an archive. Inspect recovery logs, timeline history, replay state and available archive segments before ranking candidates.

Suppose B last received and flushed through `0/54000000` and has replayed through `0/53000000`. C has received and replayed through `0/53800000`. Both are verified descendants of the same cluster on the same timeline, and neither has additional archived WAL available.

```sql
SELECT pg_wal_lsn_diff('0/54000000', '0/53000000') AS b_pending,
       pg_wal_lsn_diff('0/54000000', '0/53800000') AS b_ahead_of_c;
```

B has 16 MiB still to apply and holds 8 MiB more WAL than C. C looks fresher if the team sorts only by replay position. B can recover further if that WAL is valid and replay completes. The team observes B advance and checks the logs for recovery errors.

Those 8 MiB might contain index changes, full-page images or many transactions. Dividing by an average payment size cannot establish the number of missing payments. Positions on diverged histories also cannot be ranked safely by numeric value alone.

### Step 4 — Explain the stale green tile

The last healthy sample preceded the failure by five seconds. It could say nothing about P-805. Even a current value of zero for receive-to-replay distance would show only that a standby applied what it received. The primary could have generated additional WAL after the connection broke.

The revised dashboard shows the age of the sample alongside the sender, receiver and replay positions. If collection stops, it displays an unknown state. In a quiet system, an old replayed transaction timestamp can simply mean that nobody committed anything recently.

## 5. Fail over without creating two writers

### Fence the old primary

Fencing removes the former primary’s ability to accept further writes. In this incident an infrastructure controller powers off A through an independent management path and prevents automatic restart. A second operator checks the instance identity, power state and restart policy before authorizing promotion.

Changing DNS would redirect some new connections. The payout worker had an established session and a direct address. Removing A from the writer endpoint alone would have left that worker free to commit on the old history.

```mermaid
flowchart TD
    A[Writer unreachable] --> B[Pause new writes and deliveries]
    B --> C{Old writer fenced?}
    C -->|No| D[Keep writes closed and escalate]
    C -->|Yes| E[Verify candidate history and WAL]
    E --> F{Recovery point acceptable?}
    F -->|No| G[Recover missing evidence or escalate]
    F -->|Yes| H[Promote one candidate]
    H --> I[Verify routing and a committed probe]
    I --> J[Reopen cleared traffic in stages]
```

If fencing cannot be confirmed, the team keeps writes closed. A network partition can leave two healthy machines with incompatible views of ownership. Once both accept writes, reconnecting the replication stream cannot decide which of two withdrawals spent the last available ₹500.

### Promote exactly one candidate

In a managed cluster, use the designated failover controller. A manual promotion behind its back can race the controller’s own election. For a self-managed PostgreSQL standby under explicit manual control, the following command requests promotion and waits up to 60 seconds.

```sql
SELECT pg_promote(wait => true, wait_seconds => 60);
```

A false return or a lost connection leaves the operator with a verification task. Check the candidate’s role, controller state and server logs before taking another action. A promotion can finish after the caller stops waiting. Immediately promoting C as a fallback could create the very split brain the team worked to prevent.

### Route and prove the write path

1. Confirm B has left recovery and the control plane recognizes the new writer. Record its new timeline and promotion time.
2. Redirect the writer endpoint. Drain obsolete pools and invalidate direct connection settings. Reconnect with bounded backoff so every application instance does not reconnect at once.
3. Through the ordinary application route, commit a unique marker in a dedicated health-check table. Read it back through a fresh writer connection and confirm the expected server identity. Keep the probe outside the financial event pipeline.
4. Test a previously committed operation and a duplicate submission with the same payload. Verify that the duplicate returns the stored outcome without creating another journal entry.
5. Resume a small share of cleared traffic. Watch commit latency, errors, connection counts, pending events and reconciliation exceptions before expanding.

The first successful write is a milestone. The service recovery clock continues until ordinary requests meet the agreed threshold.

### Bring the old node back safely

Keep A isolated. Preserve its disks and logs before any repair. A forensic copy may contain the only record of P-805. Starting the old node on the application network to “see what happens” would expose a stale writer.

Once reconciliation evidence is secured, rebuild A from a fresh backup of B or use `pg_rewind` when its prerequisites are satisfied. Rewind requires appropriate checksums or prior WAL hint logging, full-page writes and access to the required WAL history. It discards divergent target changes. It cannot merge business transactions.

Configure the repaired node to follow B and verify recovery mode, timeline and replication progress before restoring its eligibility. Re-establish redundancy promptly. With A offline and C still following the former primary, B may have no working failover partner.

## 6. Design for the recovery promise

### Choose what a successful response means

With asynchronous streaming and normal local durability, PostgreSQL can return success after the primary flushes the commit locally. A synchronous policy can require progress on a standby before returning success. That extra wait changes both the latency of a payment and what happens when the standby is unavailable.

| Commit setting | What a successful commit waits for under the stated policy | Consequence |
|---|---|---|
| `local` | Local WAL flush only | A promoted standby can lack acknowledged work |
| `remote_write` | Local flush and required standby operating-system write | A standby operating-system crash can still lose the remote copy |
| `on` | Local flush and required synchronous standby flush | A durable remote copy exists under the configured failure assumptions |
| `remote_apply` | Required synchronous standby replay as well | A fresh snapshot on that standby can see the change, at the cost of replay delay |

The remote guarantees require a configured synchronous standby policy. Setting `synchronous_commit = on` with an empty `synchronous_standby_names` gives local durability only. Check application overrides as well as the server defaults.

Consider this illustrative configuration. The names must match the replication connections’ application names.

```conf
synchronous_standby_names = 'ANY 1 (standby_b, standby_c)'
synchronous_commit = on
```

A can acknowledge a transaction after B flushes it even if C is behind. If A and B then become unreachable, C can be missing an acknowledged payment. The controller must establish which surviving candidate contains the required history or decline promotion under the strict policy.

If both standbys disconnect, commits requiring their acknowledgement can wait. A client timeout during that wait can leave a locally committed transaction. Sending the same transfer with a fresh operation ID remains unsafe. Automatically relaxing the policy during an outage would change the durability promise precisely when the cluster is most exposed.

### Separate election from replication

```mermaid
flowchart TD
    API[Payment API and payout workers] --> E[Single writer endpoint]
    E --> A[(Authorized writer)]
    A -->|WAL| B[(Standby B)]
    A -->|WAL| C[(Standby C)]
    Q[Quorum-backed controller] --> F[Independent fencing mechanism]
    F --> L[Former writer isolated]
    Q -->|Publish verified owner| E
    A --> H[Independent backup and WAL archive]
    J[Request journal] --> R[Reconciliation worker]
    R --> E
    R --> P[Processor status lookup]
```

The controller decides which node is authorized to write. Replication determines which changes a candidate possesses. A majority of controller votes cannot supply missing WAL. Conversely, a fully caught-up standby still needs exclusive authority before it becomes the writer.

Automate the cases where the controller can verify ownership, fencing and candidate eligibility. Escalate ambiguous histories and exceptions to the recovery policy. Manual failover uses the same checks, with people coordinating the decisions. Test what the controller does when its management network fails independently of the database network.

### Measure RTO and RPO separately

| Milestone | Time from interruption |
|---|---:|
| A fenced | 24 seconds |
| Candidate evidence reviewed | 36 seconds |
| Promotion authorized | 44 seconds |
| Controlled write succeeds | 56 seconds |
| Cleared payment traffic meets the service threshold | 75 seconds |
| P-805 reconciled | 15 minutes 30 seconds |

The platform resumed service for cleared accounts in 75 seconds, inside the 90-second target for that scope. Accounts on hold remained degraded. If the service agreement includes those accounts, reporting 75 seconds as full recovery would be misleading.

P-805 was acknowledged and absent from the promoted history. That single confirmed omission violates the zero-loss objective, even though the team later reconstructs it. The exact time span of the missing history requires commit evidence. The age of the last monitoring sample is insufficient.

The reconciliation team compares the payout instruction, the isolated journal on A, the processor reference and B’s ledger. The processor already accepted P-805. An approved repair records the missing ledger effect and links it to the existing processor reference without dispatching another payout. Finance verifies both entries and releases the hold.

## 7. Hands-on lab A — What can the client know?

Save this block as `commit_outcomes.py` and run `python3 commit_outcomes.py`. It needs only Python 3. The model assumes an intact local disk, one standby and a single transaction. A remote flush survives promotion. The old primary is fenced before the standby takes over.

Try to identify which two histories look identical to a caller that lost its response and found no operation on the new writer.

```python
from itertools import product

def histories(sync):
    for local, remote, response in product((False, True), repeat=3):
        if remote and not local:
            continue  # Simplified ordering for this model.
        if response and not local:
            continue
        if sync and response and not remote:
            continue
        yield local, remote, response

def classify(response, present):
    if present:
        return "return recorded result"
    if response:
        return "missing acknowledged transfer"
    return "unresolved"

for sync in (False, True):
    cases = list(histories(sync))
    print("synchronous" if sync else "asynchronous")
    for local, remote, response in cases:
        print(local, remote, response, classify(response, remote))
    missing = [case for case in cases if case[2] and not case[1]]
    assert missing == ([] if sync else [(True, False, True)])
    unknown = {local for local, remote, response in cases
               if classify(response, remote) == "unresolved"}
    assert unknown == {False, True}

# A second standby can be behind the acknowledging one.
durable = {"B": True, "C": False}
assert any(durable.values())
assert classify(True, durable["B"]) == "return recorded result"
assert classify(True, durable["C"]) == "missing acknowledged transfer"

# A processor can retain an effect absent from the promoted ledger.
processor = {"P-805": (200000, "reference-91")}
ledger = {}
operation = "P-805"
assert operation not in ledger and operation in processor
amount, reference = processor[operation]
# Model a reviewed local repair with no outbound send.
ledger[operation] = (amount, reference)
assert ledger == processor and len(processor) == 1
print("PASS")
```

### Interpret the result

The printed Boolean columns represent local durability, standby durability and a success response observed by the caller. The asynchronous model permits five combinations. Requiring the single standby to flush before success removes one combination. It eliminates the acknowledged-but-missing case for promotion of that particular standby.

Both models still produce an unresolved outcome. The client can lose its connection before commit or after a local commit that has yet to reach the standby. The model deliberately leaves both possibilities open.

The final dictionary assignment represents the result of an approved repair. A production ledger would require balanced entries, audit evidence and duplicate protection. The exercise never calls a payment processor.

## 8. Hands-on lab B — Promote a standby with a known gap

This PostgreSQL 17 lab uses Bash and Docker. It starts two clusters inside one disposable container, with separate data directories, ports and Unix sockets. There are no published ports, external network connections or host mounts.

The exercise deliberately stops the standby before the last write. That makes the gap deterministic without racing a network disconnect. Stopping the primary and keeping it stopped provides exclusive ownership inside the lab. This setup does not simulate independent machines or verify production fencing.

### Predict the outcome

| Operation | When it commits on A | Expected on promoted B |
|---|---|---|
| T-803 | Before the base backup | Present |
| T-804 | After the backup, while streaming works | Present |
| P-805 | After B has stopped | Absent |

The script checks T-804 on B before stopping replication. It also confirms P-805 on A before shutting A down. There is no shared archive from which B can retrieve the missing change.

### Run the experiment

Copy the entire block into a Bash terminal. The official image supplies the PostgreSQL binaries. Local trust authentication is confined to the disposable container.

```bash
docker pull postgres:17 &&
docker run --rm -i --network none --user postgres \
  --entrypoint bash postgres:17 -s <<'LAB'
set -Eeuo pipefail
root=$(mktemp -d /tmp/ch5.XXXXXX)
cd "$root"
mkdir a_socket b_socket
export PGUSER=postgres PGDATABASE=postgres
cleanup() {
  for node in b a; do
    if [ -f "$node/postmaster.pid" ]; then
      pg_ctl -D "$node" -m fast -w stop || true
    fi
  done
}
trap cleanup EXIT
a_sql() { psql -X -v ON_ERROR_STOP=1 -h "$root/a_socket" -p 5432 "$@"; }
b_sql() { psql -X -v ON_ERROR_STOP=1 -h "$root/b_socket" -p 5433 "$@"; }
start_b() {
  pg_ctl -D b -l "$root/b.log" -w start || {
    tail -40 b.log
    exit 1
  }
}

# 1. Start A with local durability and asynchronous replication.
initdb -D a -A trust --no-locale -E UTF8 >/dev/null
cat >> a/postgresql.conf <<CONF
listen_addresses = ''
unix_socket_directories = '$root/a_socket'
port = 5432
wal_level = replica
max_wal_senders = 5
synchronous_commit = on
synchronous_standby_names = ''
hot_standby = on
CONF
pg_ctl -D a -l "$root/a.log" -w start || { cat a.log; exit 1; }
a_sql <<'SQL'
CREATE TABLE operations (
    id text PRIMARY KEY,
    amount_paise bigint NOT NULL CHECK (amount_paise > 0)
);
INSERT INTO operations VALUES ('T-803',40000);
SQL

# 2. Seed B and let pg_basebackup configure its upstream connection.
pg_basebackup -h "$root/a_socket" -p 5432 -D b -X stream -R
cat >> b/postgresql.conf <<CONF
unix_socket_directories = '$root/b_socket'
port = 5433
CONF
start_b
test "$(b_sql -Atc 'SELECT pg_is_in_recovery()')" = t

# 3. Verify a commit that was absent from the base backup.
a_sql -c "INSERT INTO operations VALUES ('T-804',75000)"
for i in {1..60}; do
  if [ "$(b_sql -Atc "SELECT count(*) FROM operations WHERE id='T-804'")" = 1 ]; then
    break
  fi
  sleep 1
done
if [ "$(b_sql -Atc 'SELECT count(*) FROM operations')" != 2 ]; then
  tail -40 b.log
  exit 1
fi
b_sql -c 'SELECT * FROM operations ORDER BY id'

# 4. Create the gap and record the last acknowledged operation.
pg_ctl -D b -m fast -w stop
a_sql -c "INSERT INTO operations VALUES ('P-805',200000)"
a_sql -c 'SELECT * FROM operations ORDER BY id'
test "$(a_sql -Atc 'SELECT count(*) FROM operations')" = 3

# 5. Stop A before B starts again. Never restart A in this exercise.
pg_ctl -D a -m fast -w stop
test ! -f a/postmaster.pid
start_b
test "$(b_sql -Atc 'SELECT pg_is_in_recovery()')" = t
pg_ctl -D b -w -t 60 promote
test "$(b_sql -Atc 'SELECT pg_is_in_recovery()')" = f

# 6. Check exactly what survived and exercise the new writer.
b_sql <<'SQL'
SELECT * FROM operations ORDER BY id;
DO $$
BEGIN
    IF (SELECT count(*) FROM operations) <> 2
       OR NOT EXISTS (SELECT FROM operations
                      WHERE id = 'T-803' AND amount_paise = 40000)
       OR NOT EXISTS (SELECT FROM operations
                      WHERE id = 'T-804' AND amount_paise = 75000)
    THEN RAISE EXCEPTION 'Unexpected promoted history';
    END IF;
END $$;
CREATE TABLE writer_probe (id integer PRIMARY KEY);
INSERT INTO writer_probe VALUES (1);
SQL
test "$(b_sql -Atc 'SELECT count(*) FROM writer_probe')" = 1
echo 'PASS: T-803 and T-804 survived. P-805 is missing as predicted.'
LAB
```

### Read the evidence

A shows three committed operations. B shows two and accepts a new write. The final check opens another session to read the probe. The success message means the experiment reproduced a missing acknowledged transfer. A deployment with a zero-loss objective should treat that same observation as a failed recovery exercise.

A clean shutdown of A cannot transfer WAL to a stopped B. Both data directories still exist until the container exits. The lab deliberately makes A unavailable to B so that recovery depends on what B already possesses.

### Troubleshooting

| Symptom | First check |
|---|---|
| Docker cannot start the container | Verify local engine access and availability of the PostgreSQL 17 image |
| B fails to start | Inspect the printed log for socket conflicts, recovery errors or copied settings |
| T-804 never appears | Check B’s upstream socket, replication authentication and receiver messages |
| B reports connection failures after A stops | Expected while it tries to reconnect. Verify that B reached a consistent read-only state before promotion. |
| Promotion times out | Inspect B’s log and recovery state. Keep A stopped while resolving the uncertainty. |

### Try three variations

1. **Close the gap.** Move B’s shutdown after P-805 and wait until B shows all three operations before stopping it. Change the final assertion to require all three IDs and amounts. The original two-row check should now fail if left unchanged.
2. **Lose only the response.** Treat T-804 as pending in a separate client-side list despite the successful insert. After promotion, look up its ID and amount. Return the stored result without inserting another transfer. This models the caller’s uncertainty without injecting a network fault.
3. **Challenge the election.** Extend the Python model to three standbys and require two remote flushes. Enumerate which candidates can still be missing the acknowledged transfer. Decide what evidence the controller needs if only one standby remains reachable.

## 9. Five interview questions and model answers

### 1. The primary stopped responding. Why wait before promoting a healthy standby?

I would verify whether the failure is limited to one network path. Another service may still be posting transactions. I need evidence that the old writer can no longer accept writes and that the candidate meets the recovery policy. Otherwise promotion can produce two incompatible histories.

### 2. One standby has replayed more WAL. Another has flushed more. Which should become primary?

I would first verify cluster identity, timeline ancestry and the availability of archived WAL. The standby with more durable WAL may be able to recover further after replay. I would watch it apply the remaining records, verify the required recovery point and assess the delay against the service objective.

### 3. The customer received a timeout during COMMIT. Is it safe to retry with the same key?

I would keep the original key and compare the request with the authoritative operation record. A matching committed result can be returned. If the record is absent after an asynchronous failover, I would check independent evidence and processor status before posting again. The original uniqueness record may have disappeared with the missing commit.

### 4. Does synchronous replication guarantee zero data loss?

The guarantee depends on the acknowledgement policy, durable storage, failure assumptions and promotion choice. If one of two standbys must flush, promoting the other without checking its history can still lose an acknowledged transaction. I would test the election policy with the acknowledging standby unavailable.

### 5. The team promoted a standby in 30 seconds. Did it meet its RTO?

I would start the clock at service interruption and measure through client reconnection, successful commits and restoration of the agreed service level. I would report restricted accounts separately. I would also verify the recovery point because a fast promotion can leave acknowledged payments missing.

## 10. Closing the incident

The next exercise isolates the API from the primary while leaving a background worker connected. The drill succeeds only if the controller prevents a second writer, the service preserves uncertain operation IDs and the team can account for every acknowledged transfer.

The marketplace removes the direct connection string. It also adds a test that deliberately withholds replication feedback and checks what the customer sees when a synchronous commit cannot complete promptly.

T-804, the payment that appeared to fail, was safe on the new writer. P-805, the payout that appeared to succeed, required a repair. The two operations belong side by side in the incident report.

This closes Part 1. A database can recover its ability to accept writes while the business still has an unanswered question about an earlier payment. Part 2 begins with what happens when two services answer that question independently.

**Next chapter — Customer Charged Twice for a Single Payment.** A client retries, a queue redelivers and the processor receives two valid instructions. Where should the system recognize that they represent one purchase?

## Technical references

- [PostgreSQL 17 — Log shipping, streaming and synchronous replication](https://www.postgresql.org/docs/17/warm-standby.html)
- [PostgreSQL 17 — Failover and isolation of the former primary](https://www.postgresql.org/docs/17/warm-standby-failover.html)
- [PostgreSQL 17 — WAL durability and synchronous commit](https://www.postgresql.org/docs/17/runtime-config-wal.html)
- [PostgreSQL 17 — Replication configuration](https://www.postgresql.org/docs/17/runtime-config-replication.html)
- [PostgreSQL 17 — Replication statistics and WAL receiver monitoring](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL 17 — Recovery functions and promotion](https://www.postgresql.org/docs/17/functions-admin.html)
- [PostgreSQL 17 — Creating a standby with pg_basebackup](https://www.postgresql.org/docs/17/app-pgbasebackup.html)
- [PostgreSQL 17 — Rejoining a diverged cluster with pg_rewind](https://www.postgresql.org/docs/17/app-pgrewind.html)
