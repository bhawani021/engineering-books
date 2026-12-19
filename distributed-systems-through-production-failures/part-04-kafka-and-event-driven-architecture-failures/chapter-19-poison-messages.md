# Chapter 19 — A Single Corrupted Message Blocked Processing

*Distributed Systems Through Production Failures · Part 4 — Kafka and Event-Driven Architecture Failures*  
**Bhawani Shanker**

At 14:06, billing operations opens an urgent bridge call. Roughly one in twelve completed orders has had no invoice generated for the past twenty-eight minutes.

The `order-lifecycle` topic is healthy. Eleven of its twelve partitions show zero lag in the `invoice-generator` consumer group. Partition 3 shows 168,400 lagging messages, and its committed offset has been pinned at `4812904` since 13:38.

The on-call engineer checks `invoice-worker-03`. Its container has restarted forty-seven times in twenty-eight minutes, each time crashing on the exact same offset with a type conversion exception before returning to the poll loop.

“Should we bump the group offset to 4,812,905 so invoices start flowing again?”

This fictional incident examines how a single unprocessable record—a poison message—halts an entire Kafka partition indefinitely, and how dead-letter queues, failure classification, per-key quarantine and safe replay prevent one bad payload from holding healthy traffic hostage. All offsets, error rates, order IDs and timestamps are illustrative. The examples assume Apache Kafka 4.1 with manual offset commits and JSON payloads validated at the consumer boundary.

## 1. Strict in-order commits and the head-of-line trap

The `invoice-generator` group consumes `order-lifecycle` across twelve partitions, keyed by `order_id`. For each completed order, the worker deserializes the payload, validates required billing fields, writes an immutable invoice record to PostgreSQL, and commits the next offset to Kafka.

```mermaid
flowchart TD
    P1[Checkout service] --> T[Kafka order-lifecycle]
    P2[Legacy partner bridge] -->|malformed amount_cents| T
    T --> P3["Partition 3 offset 4812904"]
    T --> PO[Partitions 0-2 and 4-11]
    P3 --> W3[invoice-worker-03 crashes and retries]
    PO --> WO[Healthy invoice workers]
    WO --> DB[(Invoice store)]
    W3 -.->|blocked 168400 valid orders| DB
```

To prevent silent data loss, the worker follows a sound rule from Chapter 17: never commit a Kafka offset until the database transaction succeeds. Combined with strict sequential processing per partition, that rule creates a sharp edge. If offset `4812904` fails deterministically on every attempt, the worker can never commit `4812905`. Every valid order appended to partition 3 behind `4812904` waits behind it indefinitely.

At 13:37, a legacy partner bridge ships a promotional order `ord-774109` onto partition 3 at offset `4812904` with `"amount_cents": "149.99"`—a quoted decimal string—instead of the integer `14999` expected by the newly tightened consumer deserializer.

### The arithmetic of one blocked offset

| Metric | Value | Operational effect |
|---|---:|---|
| Poison records in partition 3 | 1 record (`offset 4812904`) | Single deterministic parse failure |
| Valid arrival rate on partition 3 | 100 records/s | Healthy orders piling up behind `4812904` |
| Worker crash-and-rejoin cycle | ~35 seconds | 47 restarts and rebalances in 28 minutes |
| Blocked valid records at 14:06 | 168,400 records | 8.3% of platform invoicing halted |
| Probability that retry #48 succeeds | 0% | Deterministic schema mismatch cannot self-heal |

Worse, because `invoice-worker-03` exits on an uncaught exception every 35 seconds, the consumer group triggers repeated rebalances. Under an eager rebalance protocol, even the eleven healthy partitions pause briefly during each rebalance cycle.

## 2. Follow the poison pill through the incident

At 13:38:04, `invoice-worker-03` fetches a batch starting at offset `4812904`. The value deserializer throws `SerializationException` while constructing `ConsumerRecords` inside `poll()`. Because the exception occurs before application code even sees the record, the consumer loop aborts, the pod crashes, and Kubernetes restarts it. On restart, Kafka hands the worker offset `4812904` again.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 13:37:52 | Legacy partner bridge emits `ord-774109` with `"amount_cents": "149.99"` | Record appended to partition 3, offset `4812904` |
| 13:38:04 | `invoice-worker-03` throws `SerializationException` inside `poll()` | Pod crashes without committing offset |
| 13:38:39 | Partition 3 reassigned to `invoice-worker-07` | `invoice-worker-07` hits `4812904` and crashes too |
| 13:45:00 | CrashLoopBackOff spreads across half the consumer fleet | Alert fires on pod restarts, not yet correlated to one offset |
| 14:06:00 | Billing reports missing invoices for ~8% of orders | Incident bridge opened; lag confirmed isolated to partition 3 |
| 14:14:00 | Engineer inspects raw bytes at `p3:4812904` | Confirms malformed string `"149.99"` for `amount_cents` |
| 14:21:00 | Team rejects blind `--reset-offsets` skip | Preserves raw record and routes via verified quarantine |
| 14:32:00 | Partition 3 resumes at `4812905` and drains 240,000 queued orders | Partner bridge patched and quarantined order replayed safely |

The exception stack and raw payload reveal why application-level `try/catch` never ran:

```text
# invoice-worker-03 stderr (repeated 47 times)
13:38:04.219Z ERROR KafkaConsumer poll failed on order-lifecycle-3 at offset 4812904:
org.apache.kafka.common.errors.RecordDeserializationException:
  Error deserializing key/value for partition order-lifecycle-3 at offset 4812904.
  Caused by: InvalidFormatException: Cannot deserialize value of type `long` from String "149.99"

# Raw bytes inspected at partition=3 offset=4812904 (PII redacted)
{"event_id":"evt-992014","order_id":"ord-774109","version":1,"status":"COMPLETED","amount_cents":"149.99","currency":"USD"}
```

Over twenty-eight minutes, 168,400 valid customer orders waited for invoices, and the poison pill moved from pod to pod as each rebalance handed partition 3 to a fresh worker—knocking down healthy workers one by one until Kubernetes crash backoff slowed the loop.

### What to tell billing operations

Engineering informs billing operations that all 168,400 delayed orders remain safely persisted in Kafka and none have been lost. Once the single malformed record at `4812904` is safely quarantined with its full raw payload preserved, the backlog on partition 3 will drain automatically within roughly four minutes. The single affected promotional order (`ord-774109`) will be invoiced after the partner schema mismatch is resolved and replayed.

## 3. Failure taxonomy, DLQ envelopes and ordering trade-offs

Not every consumer failure should go to a dead-letter queue, and not every failure should be retried forever. Treating all exceptions identically creates one of two outages: either one bad message halts the partition forever, or a thirty-second database blip dumps fifty thousand valid orders into a DLQ.

```mermaid
flowchart TD
    R[Fetch raw bytes from partition] --> D{Deserialization succeeds?}
    D -->|No| Q1["Deterministic: route raw bytes to DLQ"]
    D -->|Yes| V{Business and schema validation succeeds?}
    V -->|No| Q2["Deterministic: route to DLQ and quarantine key"]
    V -->|Yes| E{Downstream DB or API write succeeds?}
    E -->|No| T["Transient: bounded backoff retry or pause partition"]
    T -->|Exhausted after breaker window| Q3["Alert and pause or escalate to retry policy"]
    E -->|Yes| C[Commit source offset]
```

### Three failure classes every consumer must distinguish

| Failure class | Concrete examples | Deterministic? | Correct consumer action |
|---|---|---|---|
| Deserialization / framing error | Truncated UTF-8, invalid JSON/Avro bytes, unknown Schema Registry ID, type mismatch in deserializer | Yes | Capture raw bytes via safe wrapper, publish to DLQ with `acks=all`, then commit source offset |
| Business / semantic validation error | `amount_cents: "149.99"`, negative invoice quantity, unknown ISO currency code, invalid state transition | Yes (under current code) | Route to DLQ with full diagnostic envelope; quarantine entity key if strict per-key ordering is required |
| Transient infrastructure error | PostgreSQL deadlock, connection pool exhaustion, broker timeout, downstream HTTP 503 | No | Retry with bounded backoff (respecting `max.poll.interval.ms`), or pause partition (`consumer.pause()`) until dependency recovers; **do not** blindly dump to DLQ |

### What a dead-letter queue envelope must carry

Writing only the broken JSON payload to `order-lifecycle.invoice-generator.dlq` leaves the next on-call engineer blind. A production DLQ record preserves the **unmodified original key and raw value bytes** and attaches structured Kafka headers: `dlq.original.topic`, `dlq.original.partition`, `dlq.original.offset`, `dlq.original.timestamp`, `dlq.consumer.group`, `dlq.error.class`, `dlq.error.message`, `dlq.error.fingerprint`, `dlq.failure.stage` (`DESERIALIZATION`, `VALIDATION`, or `RETRY_EXHAUSTED`), `dlq.attempt.count`, and `dlq.first.failed.at` / `dlq.last.failed.at`.

Two strict rules govern DLQ publication. First, **never commit the source partition offset until the DLQ producer receives a durable broker acknowledgement (`acks=all`)**; committing before the DLQ write succeeds silently loses the message on crash. Second, enforce the **same ACLs, encryption and retention policies** on the DLQ topic as on the source topic, because DLQ payloads contain real customer business data.

### The hidden hazard: per-key ordering after DLQ diversion

Suppose `ord-774109` has three sequential events on partition 3: `v1: ORDER_CREATED` (poisoned at offset `4812904`), `v2: ORDER_ADJUSTED` (valid at `4812990`), and `v3: ORDER_REFUNDED` (valid at `4813105`). If the consumer diverts `v1` to the DLQ and moves on, `v2` and `v3` execute against a missing order or apply out of order before `v1` is replayed. Systems resolve this either with **per-key quarantine** (insert `ord-774109` into a lightweight `quarantined_keys` store so subsequent events for `ord-774109` route into the keyed DLQ in order while unrelated orders keep flowing) or with **partition pause** (halt the partition and alert without crash-looping when strict global-partition order forbids skipping any record).

## 4. Investigate a stuck partition step by step

### Step 1 — Confirm one pinned offset rather than slow throughput

Run read-only Apache Kafka 4.1 consumer-group checks twice, ten seconds apart, to verify whether `CURRENT-OFFSET` is advancing slowly or completely frozen.

```bash
bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group invoice-generator

bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group invoice-generator --members --verbose
```

```text
TOPIC            PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG     CONSUMER-ID
order-lifecycle  2          4981300         4981300         0       invoice-worker-02-...
order-lifecycle  3          4812904         4981304         168400  invoice-worker-07-...
order-lifecycle  4          4981298         4981298         0       invoice-worker-04-...
```

Notice that `CURRENT-OFFSET` on partition 3 does not move by even one message across samples, while `CONSUMER-ID` keeps changing as workers crash and rebalance.

### Step 2 — Inspect the exact pinned record safely

Fetch **only** offset `4812904` from partition 3 using raw byte/string printing—without modifying the consumer group's offset—and restrict access to authorized operators because the payload may contain PII.

```bash
bin/kafka-console-consumer.sh --bootstrap-server "$BOOTSTRAP" \
  --consumer.config "$CLIENT_CONFIG" --topic order-lifecycle \
  --partition 3 --offset 4812904 --max-messages 1 \
  --property print.offset=true --property print.key=true \
  --property print.headers=true --property print.timestamp=true
```

Also inspect the next few offsets (`4812905..4812910`) to confirm whether the corruption is an isolated record or a systemic broken deploy affecting every subsequent message on the topic. If every subsequent message is also malformed, diverting to a DLQ would flood the DLQ; pausing consumption until the producer rolls back is safer.

### Step 3 — Diagnose the stall pattern

| Pattern | Investigate first | Discriminating evidence |
|---|---|---|
| One partition pinned at offset `K`; `K+1..K+5` look valid; pods crash-looping | Isolated poison message (deserialization or validation failure) | Repeated exception naming exact partition and offset `K`; consumer ownership hopping across pods |
| All partitions pinned at different offsets simultaneously | Shared downstream outage (DB down, auth expired) or broken consumer deployment | Transient errors (`TimeoutException`, `503`) across every worker rather than one bad payload |
| Offset `K` and `K+1..K+100` all fail with the same schema error | Incompatible upstream producer release without Schema Registry compatibility check | `producer_version` header changed right before offset `K`; systemic across partitions |
| Deserializer throws inside `poll()` before application catch block runs | Missing `ErrorHandlingDeserializer` / raw `ByteArrayDeserializer` boundary | `RecordDeserializationException` thrown out of `consumer.poll()` with zero business logs |
| DLQ topic receiving thousands of valid messages per minute | Transient dependency failure misclassified as poison message | DLQ headers show `SQLTransientConnectionException` or `503` instead of parse/validation errors |

## 5. Stabilize and recover without skipping records

The on-call engineer’s initial question—“Should we manually run `--reset-offsets --to-offset 4812905`?”—is a classic trap. Manually bumping the committed offset unblocks the lag graph in ten seconds, but unless you first capture the exact raw record, metadata headers and downstream order ID into durable quarantine, you have permanently dropped a billable customer order with no audit trail.

### Safe containment and recovery sequence

1. **Confirm scope.** Verify that offsets `4812905` through `4812915` parse cleanly so you know the failure is isolated rather than a topic-wide schema breakage.
2. **Preserve before advancing.** If the consumer does not yet have DLQ handling deployed, deploy the raw-byte error-handling patch (or run an authorized, audited quarantine script that copies `p3:4812904` with `acks=all` into `order-lifecycle.invoice-generator.dlq` and records `ord-774109` in `quarantined_keys`) *before* advancing past `4812904`.
3. **Resume and monitor drain.** Let `invoice-generator` drain the 240,000 queued valid orders on partition 3 while watching PostgreSQL write latency and confirming no further deserialization errors appear.
4. **Fix the root cause upstream and add a schema compatibility gate.** Patch the legacy partner bridge to emit integer `amount_cents` and enforce backward-compatible schema validation at the producer/registry boundary.
5. **Execute a bounded, idempotent DLQ replay.** Once the fix or a targeted transformer for `amount_cents` is verified, replay only the targeted DLQ records for `ord-774109` in sequence, clear its quarantine flag atomically on success, and reconcile the invoice count against completed orders.

```mermaid
flowchart TD
    A[Partition 3 pinned at 4812904] --> B{"Offsets 4812905 and onward valid?"}
    B -->|No systemic schema break| C[Pause consumers and roll back producer]
    B -->|Yes isolated poison pill| D["Durably write raw record and headers to DLQ"]
    D --> E[Mark entity key quarantined if ordered]
    E --> F[Advance source offset to 4812905 and drain backlog]
    F --> G[Fix schema or parser bug]
    G --> H[Bounded idempotent replay from DLQ and unquarantine key]
```

## 6. Permanent architectural design for poison-pill resilience

A production Kafka consumer should never allow one unparseable byte sequence to crash a process or stall healthy partitions.

### 1. Deserialize inside an explicit error boundary

Configure the Kafka consumer with `ByteArrayDeserializer` (or a framework `ErrorHandlingDeserializer`) so `consumer.poll()` **always** succeeds and hands raw `byte[]` records to application code. Perform schema parsing and validation inside your per-record processor where you control error classification, metrics, DLQ headers and offset commits.

### 2. Separate transient retry from deterministic DLQ routing

- **Deterministic errors** (corrupt bytes, unknown schema, business validation errors): emit a metric (`consumer_dlq_routed_total{reason=...}`), produce the raw record and diagnostic headers to `<topic>.<group>.dlq` using `acks=all`, record the key in `quarantined_keys` if per-key ordering matters, and only then advance the source offset.
- **Transient errors** (database timeout, downstream 503): retry with bounded exponential backoff well within `max.poll.interval.ms`. If the downstream remains unhealthy, call `consumer.pause(assignedPartitions)` and continue calling `poll()` (which sends heartbeats without fetching new records) until a circuit breaker probe confirms recovery, then call `consumer.resume()`. Never dump transient outages into a DLQ unless a bounded retry-topic pipeline has explicitly exhausted its SLA.

### 3. Design DLQ replay to terminate safely

Every replayed message carries a `dlq.replay.attempt` header and a `dlq.replay.run_id`. A bounded replay tool reads from a fixed `[start_offset, end_offset]` snapshot of the DLQ—never an unbounded live tail—so a record that still fails after replay lands at a new DLQ offset beyond `end_offset` instead of spinning in an infinite replay loop. Consumers remain idempotent on `event_id` (Chapter 17) so replaying a batch never double-bills an order.

```mermaid
flowchart TD
    S[Source partition] --> B[ByteArrayDeserializer poll loop]
    B --> K{Entity key already quarantined?}
    K -->|Yes| DLQ["Durable DLQ producer acks=all"]
    K -->|No| P[Parse and validate payload]
    P -->|Malformed or invalid| Q[Mark key quarantined] --> DLQ
    P -->|Valid| W[Idempotent DB write]
    W -->|Transient failure| R[Bounded backoff or consumer pause]
    W -->|Success| OC[Commit source offset]
    DLQ -->|Ack confirmed| OC
```

## 7. Hands-on lab A — Classify failures without dropping or stalling valid records

Run this self-contained Python 3 script as `poison_classifier.py`. It feeds a partition containing valid orders, one truncated corrupt byte payload (deserialization failure), one schema-invalid payload (`"amount_cents": "149.99"`), and a two-attempt transient downstream 503 outage. Compare three handlers: infinite retry (stalls forever), naive DLQ-on-all-errors (wrongly dumps valid orders during the 503), and classified handling (routes only true poison pills to the DLQ and processes every valid order).

```python
import json

partition_log = [
    (0, "ord-1", b'{"event_id":"e1","order_id":"ord-1","amount_cents":1200}'),
    (1, "ord-2", b'{"event_id":"e2","order_id":"ord-2",TRUNCATED'),  # deserialization poison
    (2, "ord-3", b'{"event_id":"e3","order_id":"ord-3","amount_cents":3500}'),
    (3, "ord-4", b'{"event_id":"e4","order_id":"ord-4","amount_cents":"149.99"}'),  # validation poison
    (4, "ord-5", b'{"event_id":"e5","order_id":"ord-5","amount_cents":2400}'),  # hits transient 503 twice
    (5, "ord-6", b'{"event_id":"e6","order_id":"ord-6","amount_cents":5000}'),
]

class TransientError(Exception):
    pass

class ValidationError(Exception):
    pass

def parse_and_validate(raw_bytes):
    try:
        doc = json.loads(raw_bytes.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise ValueError(f"deserialization_error: {exc}") from exc
    if not isinstance(doc.get("amount_cents"), int) or doc["amount_cents"] <= 0:
        raise ValidationError("amount_cents must be a positive integer")
    return doc

def run_consumer(policy):
    processed = []
    dlq = []
    transient_failures_left = 2
    offset = 0
    steps = 0

    while offset < len(partition_log) and steps < 25:
        steps += 1
        rec_offset, key, raw = partition_log[offset]
        try:
            doc = parse_and_validate(raw)
            if rec_offset == 4 and transient_failures_left > 0:
                transient_failures_left -= 1
                raise TransientError("invoice DB 503")
            processed.append(doc["order_id"])
            offset += 1
        except (ValueError, ValidationError) as exc:
            if policy == "infinite_retry":
                continue  # stuck forever at offset 1
            dlq.append({"offset": rec_offset, "key": key, "reason": type(exc).__name__, "raw": raw})
            offset += 1
        except TransientError as exc:
            if policy == "dlq_everything":
                dlq.append({"offset": rec_offset, "key": key, "reason": "TransientError", "raw": raw})
                offset += 1
            else:
                continue  # retry after backoff without losing ord-5

    return processed, dlq, offset

p_inf, dlq_inf, off_inf = run_consumer("infinite_retry")
p_all, dlq_all, off_all = run_consumer("dlq_everything")
p_cls, dlq_cls, off_cls = run_consumer("classified")

print("infinite_retry:", "processed=", p_inf, "stuck_at=", off_inf)
print("dlq_everything:", "processed=", p_all, "dlq_keys=", [d["key"] for d in dlq_all])
print("classified:    ", "processed=", p_cls, "dlq_keys=", [d["key"] for d in dlq_cls])

assert off_inf == 1 and p_inf == ["ord-1"]
assert "ord-5" in [d["key"] for d in dlq_all] and "ord-5" not in p_all
assert p_cls == ["ord-1", "ord-3", "ord-5", "ord-6"]
assert [d["key"] for d in dlq_cls] == ["ord-2", "ord-4"]
assert len(p_cls) + len(dlq_cls) == len(partition_log)
print("PASS")
```

Infinite retry stalls at offset 1 forever. Routing every error to a DLQ quietly misfiles valid order `ord-5` during a transient 503. Classified handling processes all four valid orders, quarantines only the two genuine poison records with their raw bytes preserved, and conserves `processed + dlq == total`.

## 8. Hands-on lab B — Per-key quarantine preserves entity order through DLQ replay

This exercise models interleaved events for two orders on one partition. `ord-A` has a poisoned `v1` (`amount_cents: "149.99"`) followed by valid `v2` (`ADJUSTED`) and `v3` (`REFUNDED`). Meanwhile `ord-B` has valid `v1`, `v2`, `v3`. Compare naive DLQ diversion (which lets `ord-A v2` apply before `v1`) against per-key quarantine followed by a bounded replay after the parser fix.

```python
stream = [
    ("ord-A", 1, "CREATED", "149.99"),   # poison payload on v1
    ("ord-B", 1, "CREATED", 2000),
    ("ord-A", 2, "ADJUSTED", 14999),
    ("ord-B", 2, "ADJUSTED", 2500),
    ("ord-A", 3, "REFUNDED", 14999),
    ("ord-B", 3, "REFUNDED", 2500),
]

def apply_event(state, order_id, version, status, amount, fixed_parser=False):
    if fixed_parser and isinstance(amount, str):
        amount = round(float(amount) * 100)
    if not isinstance(amount, int):
        raise ValueError("invalid amount_cents type")
    expected_version = state.get(order_id, (0, None, 0))[0] + 1
    if version != expected_version:
        raise RuntimeError(f"out_of_order for {order_id}: got v{version}, expected v{expected_version}")
    state[order_id] = (version, status, amount)

# 1. Naive DLQ without per-key quarantine breaks ord-A ordering on v2
naive_state, naive_dlq, order_violations = {}, [], 0
for rec in stream:
    try:
        apply_event(naive_state, *rec)
    except ValueError:
        naive_dlq.append(rec)
    except RuntimeError:
        order_violations += 1
        naive_dlq.append(rec)

# 2. Per-key quarantine parks all subsequent ord-A events while ord-B flows cleanly
q_state, quarantined_keys, q_dlq = {}, set(), []
for rec in stream:
    order_id = rec[0]
    if order_id in quarantined_keys:
        q_dlq.append(rec)
        continue
    try:
        apply_event(q_state, *rec)
    except ValueError:
        quarantined_keys.add(order_id)
        q_dlq.append(rec)

assert order_violations == 2
assert q_state == {"ord-B": (3, "REFUNDED", 2500)}
assert [r[1] for r in q_dlq] == [1, 2, 3]  # entire ord-A sequence preserved in order

# 3. Bounded replay of DLQ snapshot after parser fix restores ord-A cleanly
replay_snapshot = list(q_dlq)
for rec in replay_snapshot:
    apply_event(q_state, *rec, fixed_parser=True)
quarantined_keys.discard("ord-A")

print("final_state:", q_state)
assert q_state["ord-A"] == (3, "REFUNDED", 14999)
assert q_state["ord-B"] == (3, "REFUNDED", 2500)
assert not quarantined_keys
print("PASS")
```

With per-key quarantine, `ord-B` completes with zero delay while every event for `ord-A` is preserved in strict version order inside the DLQ. Once the parser fix is deployed, replaying the snapshot advances `ord-A` through `v1 -> v2 -> v3` cleanly with zero order violations.

### Try three variations

1. **Simulate a failed DLQ broker write.** In Lab A, make the DLQ append raise an error on offset 3. Verify that the consumer refuses to increment `offset` when the DLQ write fails, preventing silent message loss.
2. **Test a systemic broken deploy.** In Lab A, mark offsets 3, 4 and 5 all invalid and add a circuit breaker that pauses the consumer if more than 25% of records in a sliding window hit the DLQ, rather than dumping an entire topic into the DLQ.
3. **Replay the same DLQ snapshot twice.** In Lab B, run the bounded replay loop a second time and add an `applied_events` idempotency guard so the duplicate replay leaves `q_state` unchanged instead of raising an `out_of_order` error.

## 9. Five interview questions and model answers

### 1. A single malformed message is blocking partition 3. Should we run `kafka-consumer-groups --reset-offsets` to skip it?

Not directly. Skipping the offset unblocks the partition immediately, but it permanently drops that record unless its raw bytes and metadata have already been captured. I would first verify whether subsequent offsets are valid, durably archive or route the single record to a DLQ with `acks=all`, quarantine its entity key if ordering matters, and only then advance past the blocked offset.

### 2. Why did the application’s `try/catch` block fail to catch the poison message?

Because standard Kafka consumers execute `key.deserializer` and `value.deserializer` inside `consumer.poll()` before returning `ConsumerRecords` to user code. A `RecordDeserializationException` aborts the entire `poll()` call. I would configure `ByteArrayDeserializer` (or an `ErrorHandlingDeserializer` wrapper) so `poll()` always returns raw bytes and deserialization failures are handled per record.

### 3. Should every consumer exception be sent straight to a dead-letter queue?

No. I would strictly separate deterministic failures (corrupt bytes, incompatible schemas, invalid business values) from transient infrastructure failures (database deadlocks, timeouts, HTTP 503s). Sending transient failures straight to a DLQ empties healthy traffic out of the main pipeline during a brief downstream outage. Transient errors should use bounded retry or `consumer.pause()` until the dependency recovers.

### 4. What happens to entity ordering when you divert a poisoned event to a DLQ?

If `v1` for `order-A` moves to the DLQ and the partition continues, `v2` and `v3` for `order-A` will be processed without `v1`, causing out-of-order state transitions or secondary failures. I would maintain a per-key quarantine set so subsequent events for `order-A` are parked into the DLQ in sequence while unrelated keys on the same partition proceed normally, then replay `order-A` in order once fixed.

### 5. How do you replay a DLQ safely without creating an infinite failure loop or duplicate side effects?

I would first confirm the root cause is fixed and verified against a sample DLQ payload. Then I would run a bounded replay over a fixed offset range (never tailing the live DLQ end), tag replayed records with a replay run ID and attempt count, rely on the consumer’s business-key idempotency so previously succeeded side effects are never duplicated, and alert if any replayed record fails again.

## 10. Closing the incident

At 14:36, partition 3 finishes draining all 240,000 queued orders with zero dropped invoices. After the legacy partner bridge is patched to emit integer `amount_cents`, the bounded DLQ replay invoices `ord-774109` cleanly and clears its quarantine entry. Platform engineering adds a Schema Registry compatibility gate on `order-lifecycle` and standardizes `ByteArrayDeserializer` with classified DLQ routing across all consumer groups.

Every consumer group is now idempotent, version-fenced and poison-pill resilient. Two weeks later, however, an incident arrives from underneath the consumers: the brokers themselves start disappearing while traffic is at its morning peak.

**Next chapter — Kafka Brokers Failed During Peak Business Hours.** Two brokers become unavailable during a payment peak while four of six remain healthy, and a missing settlement event stays stuck in the publisher’s outbox.

## Technical references

- [Apache Kafka 4.1 — Consumer configuration (`key.deserializer`, `value.deserializer`, `max.poll.interval.ms`)](https://kafka.apache.org/41/configuration/consumer-configs/)
- [Apache Kafka 4.1 — KafkaConsumer `pause`, `resume`, `seek` and `RecordDeserializationException`](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [Apache Kafka 4.1 — Deserializer interface and raw byte handling](https://kafka.apache.org/41/javadoc/org/apache/kafka/common/serialization/Deserializer.html)
- [Apache Kafka 4.1 — Consumer group inspection and offset management](https://kafka.apache.org/41/operations/basic-kafka-operations/#managing-consumer-groups)
- [Apache Kafka 4.1 — Producer durability (`acks=all`) for reliable DLQ writes](https://kafka.apache.org/41/configuration/producer-configs/)
