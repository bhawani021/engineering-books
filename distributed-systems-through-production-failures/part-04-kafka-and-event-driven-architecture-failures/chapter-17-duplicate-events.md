# Chapter 17 — The Same Event Was Processed Multiple Times

*Distributed Systems Through Production Failures · Part 4 — Kafka and Event-Driven Architecture Failures*  
**Bhawani Shanker**

At 16:12, a merchant finance controller opens a support ticket with two remittance emails attached. Both list settlement `pay-984120` for $18,450.00. Both landed in the merchant’s payout balance nineteen seconds apart.

The payments team checks the card processor first. The shopper’s card was charged once. The `settled-payments` topic contains a single record for `pay-984120` at partition 0, offset `11440217`. The merchant statement store from the earlier incident shows one line.

The payout ledger shows two credits.

“We turned on idempotence on the producer last quarter. How did Kafka deliver the same offset twice?”

This fictional incident examines how a single Kafka record produces duplicate financial state and duplicate external side effects. All amounts, client names, offsets and timestamps are illustrative. The examples assume Apache Kafka 4.1 with manual synchronous offset commits and a relational ledger store. The labs verify why delivery semantics depend on the boundary between Kafka and downstream state.

## 1. One topic, two consumers, opposite outcomes

When a payment settles, the payment service publishes one record to `settled-payments`, keyed by merchant ID. Two consumer groups read the same log independently. The `merchant-statement` group writes statement rows keyed by `payment_id` with a unique constraint. A second group, `merchant-payout-credit`, updates each merchant’s available payout balance in PostgreSQL and sends a webhook to the merchant’s accounting endpoint.

```mermaid
flowchart TD
    P[Payment service] --> T[Kafka settled-payments]
    T --> S[merchant-statement group]
    S --> ST[(Statement store with unique payment_id)]
    T --> C[merchant-payout-credit group]
    C --> L[(Payout ledger without event key)]
    C --> W[Merchant accounting webhook]
```

The payout worker processes records in batches of 50. For each batch, it opens a database transaction, executes `UPDATE merchant_balances SET available_cents = available_cents + $1 WHERE merchant_id = $2`, inserts an audit row, and commits PostgreSQL. After PostgreSQL confirms the commit, the worker sends the accounting webhooks and calls `commitSync()` on Kafka.

During normal operation, the group runs twelve workers across twelve partitions. Each worker processes roughly 600 records per second and commits every 50 records. Under steady traffic, the gap between database commit and Kafka offset commit is about 12 milliseconds.

### The window that looks harmless

| Parameter | Value | Operational meaning |
|---|---:|---|
| Batch size per commit | 50 records | Records exposed to replay if commit fails |
| Database commit to offset commit window | 12 ms | Time a worker holds durable state before Kafka knows |
| Batch processing rate | 12 batches/s per worker | Number of commit boundaries crossed every second |
| Aggregate boundaries across 12 workers | 144 boundaries/s | Opportunities per second for a split failure |
| Duplicate exposure on one crash | Up to 50 payments | Credits re-applied when the next owner resumes |

Twelve milliseconds sounds negligible in isolation. Across twelve workers committing 144 batches per second, the fleet spends a meaningful fraction of every minute inside the gap between external durability and offset durability. When deployments, memory limits or consumer rebalances arrive, landing inside that gap stops being rare.

## 2. Follow the duplicate through the incident

At 15:54, the platform team rolls a configuration change to `merchant-payout-credit` to raise heap limits after the afternoon traffic spike. One worker, `payout-worker-04`, already holds partition 0. At 15:54:18, it finishes committing offsets `11440200` through `11440249` to PostgreSQL. Six milliseconds later, before its `commitSync()` reaches the group coordinator, Kubernetes terminates the pod after a memory spike crosses its cgroup limit.

Nineteen seconds later, after rebalance assignment settles, `payout-worker-09` takes partition 0. It asks Kafka for the last committed offset and receives `11440200`. It fetches offsets `11440200` through `11440249`, credits all fifty balances a second time, posts fifty duplicate webhook notifications, and commits `11440250`.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 15:54:02 | Rolling update begins on `merchant-payout-credit` | Monitor lag and rebalance completion |
| 15:54:18 | `payout-worker-04` commits DB batch for offsets `11440200..11440249` | Worker attempts `commitSync()` |
| 15:54:18 | Pod receives OOMKilled before offset commit lands | Coordinator waits for session expiry / rebalance |
| 15:54:37 | `payout-worker-09` receives partition 0 at offset `11440200` | Replays batch and commits `11440250` |
| 15:55:10 | A second worker exceeds `max.poll.interval.ms` during webhook slowness | Group revokes partition 4 while DB transaction is in flight |
| 16:12:00 | Merchant reports duplicate $18,450.00 credit for `pay-984120` | Freeze automated bank disbursements immediately |
| 16:19:00 | Audit SQL finds 97 duplicated `payment_id` credits across partitions 0 and 4 | Pause payout sweeps for affected merchants |
| 16:40:00 | Engineering verifies source topic has only one record per `payment_id` | Classify root cause as non-idempotent consumer |

The worker logs capture the exact split across the two pods:

```text
15:54:18.412Z payout-worker-04 INFO  pg.commit ok partition=0 offsets=11440200..11440249 rows=50
15:54:18.418Z kubelet          WARN  pod/payout-worker-04 reason=OOMKilled exitCode=137
15:54:37.104Z payout-worker-09 INFO  consumer.assign partition=0 committed_offset=11440200
15:54:37.241Z payout-worker-09 INFO  pg.commit ok partition=0 offsets=11440200..11440249 rows=50
15:54:37.390Z payout-worker-09 INFO  kafka.commitSync ok partition=0 next_offset=11440250
```

Ninety-seven payments totaling $412,680.00 were credited twice across 31 merchants: fifty from the OOMKill on partition 0, and forty-seven from a slow external webhook call on partition 4 that pushed a worker past `max.poll.interval.ms` and triggered a rebalance while its database write was already committing.

### What to tell treasury and merchants

Treasury freezes the 17:00 automated bank settlement sweep for the 31 affected merchants while allowing unaffected merchants to settle on schedule. No funds have left the company’s bank account yet, because payouts sweep on a fixed batch schedule rather than per event. Support sends a direct notice to affected merchants explaining that the card charges were not duplicated, only the internal payout balance entries and webhook notifications, and that correcting debit adjustments will appear before the next sweep.

## 3. Delivery guarantees and where Kafka’s boundary ends

Engineers often speak of “at-most-once,” “at-least-once,” and “exactly-once” as broker checkboxes. In practice, delivery semantics describe the joint contract between the broker, the consumer’s commit order, and the downstream state store.

```mermaid
flowchart TD
    A[Fetch batch from Kafka] --> B{Commit offset before or after DB write?}
    B -->|Commit first| C["At-most-once: crash after commit loses payment"]
    B -->|Write first| D["At-least-once: crash before commit replays batch"]
    D --> E{Downstream store enforces event uniqueness?}
    E -->|No| F[Duplicate balance credit and duplicate webhook]
    E -->|Yes in same DB tx| G[Effectively-once state in database]
```

Switching to “commit first” does not fix the bug; it trades duplicate credits for silently lost merchant funds. If a worker calls `commitSync()` and crashes before PostgreSQL commits, Kafka permanently advances past those fifty payments.

### What Kafka exactly-once semantics actually covers

The engineer’s question in the opening paragraph reflects one of the most common misconceptions in event-driven systems. Enabling `enable.idempotence=true` on the producer prevents duplicate appends when a single producer retries a produce request after a network timeout. Kafka’s transactional API (`transactional.id`, `sendOffsetsToTransaction`, and `isolation.level=read_committed`) extends that guarantee across a **consume-transform-produce** loop whose input and output are both Kafka topics.

| Mechanism | Prevents producer retry duplicates? | Prevents consumer rebalance replays to PostgreSQL? | Prevents duplicate HTTP webhooks? |
|---|---|---|---|
| `enable.idempotence=true` on producer | Yes (within one producer session and partition) | No | No |
| Kafka transactions (`read_committed` + `sendOffsetsToTransaction`) | Yes | No (PostgreSQL is outside Kafka’s transaction) | No |
| `enable.auto.commit=true` | No | No (can lose or duplicate depending on timing) | No |
| Atomic DB transaction: dedup key + state mutation | Tolerates them if keyed by business `event_id` | Yes | Only when paired with outbox + downstream idempotency key |

No Kafka broker configuration can make a Kafka offset commit and a PostgreSQL `COMMIT` atomic together without a two-phase commit coordinator—and Kafka does not participate in XA distributed transactions. Furthermore, an external HTTP webhook has no transaction protocol at all. Once the consumer crosses out of Kafka into a database or an HTTP endpoint, **at-least-once delivery combined with idempotent processing** is the real architecture.

### Why Kafka offsets are a fragile deduplication key

A tempting shortcut is to deduplicate in PostgreSQL using `(topic, partition, offset)`. That catches consumer-side replays of the same Kafka record, such as the OOMKill on `payout-worker-04`. It fails if the upstream payment service publishes the same logical payment twice under two different offsets—for example, after an outbox relay restarts between broker acknowledgement and marking the outbox row sent, or during a topic migration.

Deduplicating on a stable business key—such as `event_id` or `(payment_id, entry_type)`—protects the ledger against both consumer redeliveries and upstream duplicate publications.

## 4. Investigate duplicates without guessing

### Step 1 — Separate producer duplicates from consumer replays

Start by checking whether the Kafka topic itself contains one record or two for the duplicated payment, and inspect the consumer group’s state and offset history. The read-only commands below use Apache Kafka 4.1 CLI tools.

```bash
bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group merchant-payout-credit --state

bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group merchant-payout-credit --members --verbose
```

To inspect the exact records around offset `11440217` without mutating group offsets, read a bounded slice from partition 0 (filtering to non-sensitive headers or IDs in production):

```bash
bin/kafka-console-consumer.sh --bootstrap-server "$BOOTSTRAP" \
  --consumer.config "$CLIENT_CONFIG" --topic settled-payments \
  --partition 0 --offset 11440200 --max-messages 50 \
  --property print.offset=true --property print.key=true --property print.timestamp=true
```

In this incident, `pay-984120` appears once at offset `11440217`. That immediately rules out a producer retry bug and focuses the investigation on consumer-side redelivery.

### Step 2 — Query the ledger to bound the blast radius

Next, query the payout ledger for duplicate business keys within the incident window rather than relying on customer reports alone.

```sql
SELECT payment_id, merchant_id, COUNT(*) AS credit_count,
       SUM(amount_cents) AS total_credited_cents,
       MIN(created_at) AS first_seen, MAX(created_at) AS last_seen
FROM payout_ledger_entries
WHERE entry_type = 'SETTLEMENT_CREDIT'
  AND created_at >= TIMESTAMP '2026-04-12 15:45:00+00'
GROUP BY payment_id, merchant_id
HAVING COUNT(*) > 1
ORDER BY first_seen;
```

Comparing `first_seen` and `last_seen` timestamps against pod termination logs and consumer rebalance events shows two distinct clusters: fifty entries at 15:54:18 / 15:54:37 (partition 0 OOMKill) and forty-seven entries at 15:55:10 / 15:55:49 (partition 4 `max.poll.interval.ms` rebalance).

### Step 3 — Match the failure signature

| Pattern | Investigate first | Discriminating evidence |
|---|---|---|
| One record in Kafka, two rows in DB after a pod restart | Crash between DB commit and Kafka `commitSync()` | DB commit timestamp precedes pod kill; no matching offset commit in worker logs |
| One record in Kafka, two rows in DB without pod restarts | Rebalance from slow processing exceeding `max.poll.interval.ms` | `CommitFailedException` or `RebalanceInProgressException` on old owner after DB commit |
| Two records in Kafka with same `payment_id`, different offsets | Upstream producer or outbox relay retry across sessions | Same business `event_id` at two offsets in `kafka-console-consumer` |
| One row in DB, two HTTP webhooks received by merchant | Non-idempotent side effect retried after timeout or replay | Outbound HTTP client timeout followed by retry without an idempotency key |
| Missing rows in DB, offset already advanced | `enable.auto.commit=true` or commit executed before DB write | Auto-commit interval logged prior to worker crash or async write failure |

On partition 4, the logs confirm `CommitFailedException: Offset commit cannot be completed since the consumer is not part of an active group for auto partition assignment`. The worker spent 312 seconds waiting on timed-out merchant webhook connections, exceeded the 300-second `max.poll.interval.ms`, lost ownership of partition 4, and still committed its PostgreSQL transaction before noticing the revocation.

## 5. Stabilize and reconcile without corrupting history

The incident lead rejects running a raw `DELETE` on duplicate rows in `payout_ledger_entries`. Financial ledgers are append-only: erasing historical rows destroys the audit trail explaining why two webhooks were sent and why a merchant’s balance briefly changed.

### Step-by-step containment and correction

1. **Hold affected disbursements.** Keep the payout sweep paused for the 31 impacted merchants until reconciling entries are verified.
2. **Stop the immediate bleed.** Move synchronous merchant webhooks out of the consumer poll loop (temporarily disabling inline webhook dispatch behind a feature flag) so slow external endpoints cannot trigger `max.poll.interval.ms` rebalances.
3. **Add a database uniqueness guard before resuming.** Create a unique index on a new deduplication table `processed_settlement_events(event_id)` and deploy a hotfix that inserts into `processed_settlement_events` inside the same database transaction as the balance credit.
4. **Post compensating reversal entries.** For each of the 97 confirmed duplicate `payment_id` credits, insert a linked `DUPLICATE_CREDIT_REVERSAL` ledger entry referencing the original duplicate row ID, atomically decrementing `available_cents` back to the true total.
5. **Reconcile against the source of truth.** Verify that for every merchant, the sum of net settlement credits in `payout_ledger_entries` equals the sum of settled payments in the `merchant-statement` store for the same window.

```mermaid
flowchart TD
    A[Detect duplicate credits] --> B[Hold bank sweep for affected merchants]
    B --> C[Identify all duplicate payment_ids in ledger]
    C --> D[Deploy atomic dedup table guard]
    D --> E[Post linked reversal entries in ledger]
    E --> F{Net payout sum matches settled payments?}
    F -->|No| G[Audit discrepancy before releasing sweep]
    F -->|Yes| H[Release payout sweep and notify merchants]
```

## 6. Design an idempotent consumer across side-effect boundaries

A permanent fix separates three concerns that the original worker tangled together: consuming from Kafka, mutating durable ledger state, and invoking external HTTP endpoints.

### Atomic deduplication and state mutation

Inside one PostgreSQL transaction, the consumer attempts to claim the business event before modifying any balance:

```sql
BEGIN;
INSERT INTO processed_settlement_events (event_id, payment_id, kafka_partition, kafka_offset)
VALUES ($1, $2, $3, $4)
ON CONFLICT (event_id) DO NOTHING;
-- Execute the three writes below only if the INSERT above affected 1 row.
INSERT INTO payout_ledger_entries (entry_id, event_id, payment_id, merchant_id, entry_type, amount_cents)
VALUES ($5, $1, $2, $6, 'SETTLEMENT_CREDIT', $7);
UPDATE merchant_balances SET available_cents = available_cents + $7 WHERE merchant_id = $6;
INSERT INTO webhook_outbox (outbox_id, idempotency_key, merchant_id, payload)
VALUES ($8, $1, $6, $9);
COMMIT;
```

If `payout-worker-04` crashes six milliseconds after `COMMIT` and before Kafka’s `commitSync()`, `payout-worker-09` replays offset `11440217`, receives zero inserted rows from `ON CONFLICT DO NOTHING`, skips the balance update and outbox insert, and advances the offset cleanly. Storing `(group_id, topic, partition, next_offset)` inside the same PostgreSQL transaction and seeking on partition assignment closes the consumer replay window even further, though keeping the `event_id` uniqueness constraint remains mandatory for upstream duplicate publications.

### Decoupling external side effects with an outbox and idempotency keys

Because PostgreSQL cannot enroll a merchant’s HTTP endpoint in a database transaction, the consumer writes a row to `webhook_outbox` in the same transaction as the ledger credit, carrying a deterministic `Idempotency-Key` derived from `event_id`.

```mermaid
flowchart TD
    T[Kafka settled-payments] --> C[Payout consumer]
    C --> TX[Single PostgreSQL transaction]
    TX --> D[(processed_settlement_events)]
    TX --> L[(payout_ledger_entries and balances)]
    TX --> O[(webhook_outbox)]
    O --> R[Async webhook relay]
    R -->|POST with Idempotency-Key| W[Merchant endpoint]
```

When the webhook relay retries after a timeout, the merchant endpoint sees the same `Idempotency-Key` and ignores duplicates, and a slow merchant endpoint can no longer stall the consumer poll loop. For deduplication storage growth, a unique constraint `UNIQUE (payment_id, entry_type)` on the append-only ledger requires zero extra tables; where a dedicated deduplication table is used, partition it by time and retain rows beyond the topic retention plus replay window.

## 7. Hands-on lab A — Crash between database commit and offset commit

Run this self-contained Python 3 script as `duplicate_consumer.py`. It processes a 10-event Kafka partition across three consumer modes: at-most-once, naive at-least-once, and idempotent at-least-once. It injects a worker crash immediately after batch 1 commits to the database (before the Kafka offset commit lands) and also includes a producer-level duplicate of `pay-7` at two different offsets.

```python
events = [
    (0, "evt-0", "pay-0", 100),
    (1, "evt-1", "pay-1", 200),
    (2, "evt-2", "pay-2", 150),
    (3, "evt-3", "pay-3", 300),
    (4, "evt-4", "pay-4", 250),
    (5, "evt-5", "pay-5", 400),
    (6, "evt-6", "pay-6", 100),
    (7, "evt-7", "pay-7", 500),
    (8, "evt-7", "pay-7", 500),  # upstream duplicate at a second offset
    (9, "evt-8", "pay-8", 350),
]
expected_total = 100 + 200 + 150 + 300 + 250 + 400 + 100 + 500 + 350

def run_consumer(mode):
    committed_offset = 0
    balance = 0
    applied_events = set()
    crashed_once = False

    while committed_offset < len(events):
        batch = events[committed_offset : committed_offset + 5]
        if mode == "at_most_once":
            committed_offset = batch[-1][0] + 1
            if not crashed_once and batch[0][0] == 0:
                crashed_once = True
                continue  # crashed after offset commit, before DB write
            for _, _, _, amount in batch:
                balance += amount
        elif mode == "at_least_once_naive":
            for _, _, _, amount in batch:
                balance += amount
            if not crashed_once and batch[0][0] == 0:
                crashed_once = True
                continue  # crashed after DB commit, before offset commit
            committed_offset = batch[-1][0] + 1
        elif mode == "at_least_once_idempotent":
            for _, event_id, _, amount in batch:
                if event_id not in applied_events:
                    applied_events.add(event_id)
                    balance += amount
            if not crashed_once and batch[0][0] == 0:
                crashed_once = True
                continue  # crashed after DB commit, before offset commit
            committed_offset = batch[-1][0] + 1
    return balance

lost = run_consumer("at_most_once")
duplicated = run_consumer("at_least_once_naive")
exact = run_consumer("at_least_once_idempotent")

print("expected:", expected_total)
print("at_most_once:", lost)
print("at_least_once_naive:", duplicated)
print("at_least_once_idempotent:", exact)

assert expected_total == 2350
assert lost == 1850          # lost batch 0 (1000) and double-counted upstream dup (+500)
assert duplicated == 3850    # double-credited batch 0 (+1000) and upstream dup (+500)
assert exact == expected_total
print("PASS")
```

Notice how `at_most_once` both loses the crashed first batch (`-1000`) and still double-counts the upstream duplicate (`+500`), ending at `1850`. Naive `at_least_once` avoids loss but ends up `$1,500` over the true total. Only `at_least_once_idempotent` keyed by `event_id` converges to the exact `2350` despite both the mid-commit crash and the duplicate offset on the topic.

## 8. Hands-on lab B — Crossing the side-effect boundary

This exercise models a consumer that updates a local ledger and triggers an external payout gateway. The gateway drops its HTTP response once (simulated timeout after executing the transfer), forcing a retry. Compare an inline non-idempotent call against a transactional outbox paired with a gateway idempotency key.

```python
class PayoutGateway:
    def __init__(self, honor_idempotency_key):
        self.honor_idempotency_key = honor_idempotency_key
        self.seen_keys = {}
        self.executed_transfers = []
        self.drop_next_response = True

    def transfer(self, payment_id, amount, idempotency_key=None):
        if self.honor_idempotency_key and idempotency_key in self.seen_keys:
            return self.seen_keys[idempotency_key]
        receipt = f"rcpt-{len(self.executed_transfers) + 1}"
        self.executed_transfers.append((payment_id, amount))
        if self.honor_idempotency_key and idempotency_key is not None:
            self.seen_keys[idempotency_key] = receipt
        if self.drop_next_response:
            self.drop_next_response = False
            raise TimeoutError("response lost after gateway execution")
        return receipt

def run_inline_without_key():
    gw = PayoutGateway(honor_idempotency_key=False)
    for attempt in range(2):
        try:
            gw.transfer("pay-984120", 1845000)
            break
        except TimeoutError:
            continue
    return gw.executed_transfers

def run_outbox_with_key():
    gw = PayoutGateway(honor_idempotency_key=True)
    outbox = [{"idempotency_key": "evt-984120", "payment_id": "pay-984120", "amount": 1845000, "sent": False}]
    while any(not row["sent"] for row in outbox):
        for row in outbox:
            if row["sent"]:
                continue
            try:
                gw.transfer(row["payment_id"], row["amount"], row["idempotency_key"])
                row["sent"] = True
            except TimeoutError:
                pass
    return gw.executed_transfers

unsafe_transfers = run_inline_without_key()
safe_transfers = run_outbox_with_key()
print("unsafe_transfers:", unsafe_transfers)
print("safe_transfers:", safe_transfers)

assert len(unsafe_transfers) == 2
assert len(safe_transfers) == 1
assert safe_transfers[0] == ("pay-984120", 1845000)
print("PASS")
```

When a timeout occurs after the remote server executes a side effect, the client cannot tell whether the request failed before or after execution. Without a shared idempotency key, any retry duplicates the transfer; with a shared idempotency key persisted in the outbox, retries converge to one executed transfer.

### Try three variations

1. **Deduplicate by Kafka offset instead of `event_id` in Lab A.** Replace `event_id` with `offset` in `applied_events`. Confirm that the crash replay is still caught, while the upstream duplicate at offset 8 slips through and corrupts the balance.
2. **Simulate a conflict under the same `event_id`.** Change offset 8 in Lab A to carry `("evt-7", "pay-7", 550)`. Modify the consumer to detect and raise an integrity alert when a duplicate `event_id` arrives with a mismatched amount instead of silently ignoring it.
3. **Commit offsets inside the database transaction.** In Lab A, persist `committed_offset` alongside `balance` and `applied_events` as one atomic tuple update, then remove the separate Kafka offset commit crash window. Verify what happens if the process still crashes right before the atomic tuple update.

## 9. Five interview questions and model answers

### 1. We enabled `enable.idempotence=true` and Kafka transactions. Why did our database still receive duplicate writes?

Kafka’s transactional guarantees apply to produce requests and Kafka-to-Kafka read-process-write loops. A relational database commit and a Kafka offset commit are two separate operations without a shared atomic coordinator. I would make the database mutation idempotent by recording a business `event_id` with a unique constraint inside the same database transaction as the state change.

### 2. Why not commit the Kafka offset before writing to the database to prevent duplicates?

Committing before the database write switches the pipeline to at-most-once delivery. If the worker crashes or the database transaction rolls back after the offset commit, those events are permanently skipped. For business-critical records, I would keep at-least-once delivery—writing state durably before committing offsets—and enforce idempotency at the sink.

### 3. Should I deduplicate using `(topic, partition, offset)` or a business `event_id`?

I would deduplicate using a stable business `event_id` (or a natural ledger key like `(payment_id, entry_type)`). Kafka coordinates only protect against consumer-side replays of the exact same record. A business key also protects against upstream outbox retries, dual writes, topic migrations and manual replays where the same logical event appears at a new offset.

### 4. How do you make an external HTTP call or email send idempotent from a Kafka consumer?

First, I would not invoke slow or unreliable external HTTP endpoints directly inside the consumer’s poll loop, because timeouts can trigger `max.poll.interval.ms` rebalances. I would write the local state change and an outbox record atomically in the database, then let an asynchronous relay call the downstream API with a deterministic `Idempotency-Key`. If the downstream service does not support idempotency keys, I would record dispatch intent before sending, limit automatic retries, and reconcile against the partner’s status API.

### 5. What happened on partition 4 when no pod crashed, yet forty-seven payments were still credited twice?

Slow external webhook calls kept the consumer thread busy longer than `max.poll.interval.ms`. The group coordinator assumed the member was dead and reassigned partition 4 to another worker. The original worker finished its database commit before its Kafka `commitSync()` failed with `CommitFailedException`, while the new owner resumed from the previous committed offset and processed the same batch again.

## 10. Closing the incident

At 17:42, the reconciliation job confirms that all 31 affected merchants match the settled payment totals to the cent after the 97 linked reversal entries are posted. Treasury releases the held settlement sweep. The post-incident review removes inline webhook calls from every Kafka consumer group and adds a deployment checklist requiring every database sink to prove atomic idempotency under a crash test.

While verifying the full day’s ledger, one engineer flags an unrelated anomaly on a different stream: an order that a customer cancelled at 16:04 still showed up in the warehouse queue as ready to pick.

**Next chapter — Events Arrived in the Wrong Order.** Two state transitions for the same order landed on different partitions, and the cancellation was applied before the creation.

## Technical references

- [Apache Kafka 4.1 — Design: Message delivery semantics](https://kafka.apache.org/41/design/design/#semantics)
- [Apache Kafka 4.1 — Producer configuration (`enable.idempotence`, `transactional.id`)](https://kafka.apache.org/41/configuration/producer-configs/)
- [Apache Kafka 4.1 — Consumer configuration (`enable.auto.commit`, `isolation.level`, `max.poll.interval.ms`)](https://kafka.apache.org/41/configuration/consumer-configs/)
- [Apache Kafka 4.1 — KafkaConsumer offset commits and rebalance listeners](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [PostgreSQL Documentation — `INSERT ... ON CONFLICT` atomic upsert and deduplication](https://www.postgresql.org/docs/current/sql-insert.html)
