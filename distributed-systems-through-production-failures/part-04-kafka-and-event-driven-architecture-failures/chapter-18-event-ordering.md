# Chapter 18 — Events Arrived in the Wrong Order

*Distributed Systems Through Production Failures · Part 4 — Kafka and Event-Driven Architecture Failures*  
**Bhawani Shanker**

At 09:42, the warehouse manager escalates a list of 37 packed cartons sitting on the outbound dock. Every one of those orders had already been cancelled by the customer before the pick list was printed.

Support pulls up order `ord-604918`. The customer clicked checkout at 09:14:02 and cancelled forty seconds later at 09:14:42. Both events appear in the `order-lifecycle` topic in Kafka. The fulfillment projection database shows the order’s current status as `READY_TO_PICK`, with `updated_at` set to `09:14:02`.

“Kafka guarantees ordered delivery. How did an order move backward from cancelled to created?”

This fictional incident examines how ordering guarantees fail across partitions, across partition count changes, and even within a single partition under producer retries. All offsets, partition numbers, order IDs and timestamps are illustrative. The examples assume Apache Kafka 4.1 with default murmur2 key partitioning and a relational fulfillment projection store. The labs verify both why Kafka’s ordering contract breaks and how consumer-side version fencing stops stale events from resurrecting terminal states.

## 1. An order’s lifecycle and the ordering contract

When an order progresses through checkout, two producer services publish domain events to `order-lifecycle`: the checkout service publishes `ORDER_CREATED` and `ORDER_AUTHORIZED`, and the cancellation service publishes `ORDER_CANCELLED`. A consumer group named `fulfillment-state` reads all partitions, updates `order_projection` in PostgreSQL, and enqueues warehouse pick jobs when an order reaches `AUTHORIZED`.

```mermaid
flowchart TD
    CO[Checkout service] -->|key order_id| T[Kafka order-lifecycle]
    CA[Express cancel service] -->|key customer_id| T
    T --> P5[Partition 5]
    T --> P17[Partition 17]
    P5 --> W1[Fulfillment worker A]
    P17 --> W2[Fulfillment worker B]
    W1 --> DB[(order_projection table)]
    W2 --> DB
    DB --> WH[Warehouse pick queue]
```

Kafka guarantees strict ordering **only within a single partition**. There is no global order across partitions, even when two records carry timestamps separated by forty seconds. Two workers consuming partition 5 and partition 17 advance at completely independent speeds determined by each partition’s backlog, batch size and garbage-collection pauses.

In this incident, two separate bugs violated the single-partition assumption within the same week. First, an express-cancel service deployed the previous evening accidentally keyed `ORDER_CANCELLED` events by `customer_id` instead of `order_id`. Second, at 09:10 the platform team expanded `order-lifecycle` from 12 to 24 partitions to absorb morning volume. For the 90 seconds it took every producer instance to refresh cluster metadata, some producers hashed `order_id` modulo 12 while others hashed the same `order_id` modulo 24.

### Why partition expansion scrambles active keys

Under Kafka’s default murmur2 key partitioner, a record’s destination partition is `toPositive(murmur2(key)) % num_partitions`. When `num_partitions` doubles from 12 to 24, roughly half of all existing keys shift to a new partition (`p + 12`).

| Factor | Before change | During or after change | Ordering consequence |
|---|---|---|---|
| Partition key (`checkout` vs `cancel`) | Both used `order_id` | Express cancel uses `customer_id` | Same order routed to two unrelated partitions (`p5` and `p17`) |
| Partition count (`N`) | 12 partitions | 24 partitions | Roughly 50% of active `order_id` keys remap to `p + 12` |
| Metadata refresh window | Synchronized | Staggered up to 90 s across pods | Old and new events for one order split across two partitions |
| Partition 5 consumer lag | 0 ms | 4.8 seconds (transient spike) | Faster partition 17 delivers `CANCELLED` before partition 5 delivers `CREATED` |
| Projection SQL write | Blind `ON CONFLICT DO UPDATE` | No version or state check | Late `ORDER_CREATED` overwrites `CANCELLED` back to `READY_TO_PICK` |

Even if only one of those two routing bugs had existed, the consumer’s blind upsert turned a four-second partition skew into an irreversible physical error on the warehouse floor.

## 2. Follow order `ord-604918` through the incident

At 09:14:02, `checkout` publishes `ORDER_CREATED` (version 1) and `ORDER_AUTHORIZED` (version 2) for `ord-604918` to partition 5, which is momentarily 4.8 seconds behind because of a slow batch of bulk corporate orders. At 09:14:42, the customer cancels. The express-cancel service hashes `customer_id` and writes `ORDER_CANCELLED` (version 3) to partition 17, which has zero lag.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 09:10:00 | Platform team increases `order-lifecycle` from 12 to 24 partitions | Monitor lag across new partitions |
| 09:14:02 | `ORDER_CREATED` (v1) and `ORDER_AUTHORIZED` (v2) land on partition 5 | Partition 5 has a 4.8-second backlog |
| 09:14:42 | `ORDER_CANCELLED` (v3) lands on partition 17 under `customer_id` key | Partition 17 consumer processes immediately |
| 09:14:42 | `fulfillment-state` writes `status=CANCELLED` for `ord-604918` | Worker commits partition 17 offset |
| 09:14:43 | Partition 5 worker reaches `ord-604918` v1 and v2 | Blind upsert overwrites `CANCELLED` with `READY_TO_PICK` |
| 09:14:44 | Pick-list dispatcher sees `READY_TO_PICK` and prints warehouse label | Carton enters packing lane |
| 09:42:00 | Warehouse manager flags 37 cancelled orders on the outbound dock | Freeze outbound carrier handoff for affected shipments |
| 09:56:00 | Audit identifies mixed partition keys and 09:10 partition expansion | Halt express-cancel rollout and inspect projection updates |

Inspecting the raw Kafka metadata and the database audit trail exposes the inversion immediately:

```text
# Kafka topic: order-lifecycle
partition=5   offset=9182041  ts=09:14:02.114Z  key=ord-604918   event=ORDER_CREATED     version=1
partition=5   offset=9182042  ts=09:14:02.890Z  key=ord-604918   event=ORDER_AUTHORIZED  version=2
partition=17  offset=410922   ts=09:14:42.305Z  key=cust-88210   event=ORDER_CANCELLED   version=3

# fulfillment-state consumer application log
09:14:42.418Z worker-11 INFO  upsert order_id=ord-604918 prev=NULL          next=CANCELLED     from=p17:410922
09:14:43.092Z worker-04 INFO  upsert order_id=ord-604918 prev=CANCELLED     next=CREATED       from=p5:9182041
09:14:43.105Z worker-04 INFO  upsert order_id=ord-604918 prev=CREATED       next=READY_TO_PICK from=p5:9182042
```

Thirty-seven cancelled orders entered the packing lane, and eleven more orders experienced out-of-order transitions during the 09:10 partition expansion window where `ORDER_CREATED` stayed on partitions 0–11 while `ORDER_AUTHORIZED` landed on partitions 12–23.

### What to tell warehouse operations and customer support

Operations holds the 37 flagged cartons at the outbound staging dock before the 10:30 carrier pickup so none of them ship to customers who already received cancellation confirmations. Engineering generates a reconciliation list of every order whose event history includes `ORDER_CANCELLED` while `order_projection.status` is not `CANCELLED`, allowing the warehouse floor to pull the exact totes by barcode without halting unaffected shipments.

## 3. Four ways Kafka events lose their order

Teams often assume that fixing the partition key makes ordering airtight. In production, ordering breaks at four distinct layers, and an architecture must know which layer owns which defense.

```mermaid
flowchart TD
    A[Domain state transition] --> B{Same entity key and serializer across all producers?}
    B -->|No| X1["Split across partitions: cross-partition race"]
    B -->|Yes| C{Partition count changed while keys are active?}
    C -->|Yes| X2[Old and new events land on different partitions]
    C -->|No| D{"Producer retries with idempotence off and in-flight > 1?"}
    D -->|Yes| X3[Batch 2 commits before retried Batch 1 on same partition]
    D -->|No| E{Consumer processes partition sequentially or fences versions?}
    E -->|No| X4[Worker thread pool applies events out of order]
    E -->|Yes| OK[Ordered state transitions preserved]
```

### Single-partition reordering on the producer

Even when every event shares the same `order_id` key and lands on the same partition with a constant partition count, a producer can still write events out of order. Suppose a producer sends Batch 1 (`v1: ORDER_CREATED`) and immediately pipelines Batch 2 (`v2: ORDER_AUTHORIZED`) on the same connection because `max.in.flight.requests.per.connection` is 5.

If `enable.idempotence=false` and Batch 1 fails with a transient retriable error (such as a brief leader election or network timeout) while Batch 2 succeeds, the broker appends Batch 2 first. When the producer retries Batch 1, the broker appends Batch 1 *after* Batch 2. The partition log itself now permanently holds `[v2, v1]`.

In Apache Kafka 3.0 and 4.x, `enable.idempotence=true` is enabled by default. Under idempotence, each producer attaches a monotonically increasing sequence number per `(producer_id, partition)`. If Batch 1 fails and Batch 2 arrives first, the broker rejects Batch 2 with `OutOfOrderSequenceException` until Batch 1 succeeds, allowing up to 5 in-flight requests per connection **without** reordering. Teams still accidentally break this by explicitly overriding `enable.idempotence=false` in legacy config templates while keeping `max.in.flight.requests.per.connection=5`.

### Comparing ordering controls by layer

| Layer | Control | What it prevents | What it does NOT prevent |
|---|---|---|---|
| Producer key | Canonical entity key (`order_id`) + identical byte serializer | Cross-partition splits across services | Partition count expansion remapping |
| Producer transport | `enable.idempotence=true` (with `max.in.flight <= 5`) | Single-partition batch reordering on retry | Reordering across two separate producer instances sending concurrently |
| Topic topology | Fixed partition count per topic generation; new topic for scaling | Key remapping during `alter --partitions` | Upstream services emitting transitions out of causal order |
| Consumer worker | Single-threaded per-partition execution (or per-key sharded executor) | In-process concurrency races on one partition | Cross-partition or upstream producer inversions |
| Consumer state store | Monotonic `entity_version` guard + FSM transition rules | Stale events overwriting newer or terminal states | Missing prerequisite events (must defer or quarantine) |

Notice the final row. Even with perfect Kafka partitioning, two microservices or two API replicas updating the same order without optimistic locking can publish `v2` before `v1`. Consumer-side version and state-machine fencing is the only control that protects stored state regardless of how the inversion happened.

## 4. Investigate an ordering incident step by step

### Step 1 — Inspect topic partition history and consumer lag skew

Use Apache Kafka 4.1 read-only commands to verify the current partition count, check recent configuration changes, and measure per-partition lag skew across the consumer group.

```bash
bin/kafka-topics.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --topic order-lifecycle

bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group fulfillment-state
```

Look for two immediate signals: whether partition count recently increased (e.g., partitions 12–23 having dramatically lower `LOG-END-OFFSET` than partitions 0–11, proving they were added mid-life), and whether partitions have uneven lag that lets newer events on empty partitions overtake older events on lagging partitions.

```text
TOPIC            PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
order-lifecycle  5          9182040         9186840         4800
order-lifecycle  17         410923          410923             0
```

### Step 2 — Compare partition assignment and keys for one broken entity

Inspect records for `ord-604918` across partitions (using an internal diagnostic consumer or indexed event archive) and inspect the producer configs of every service publishing to `order-lifecycle`.

```bash
# Verify producer key convention and idempotence flags across deployed services
grep -rnE "order-lifecycle|enable\.idempotence|max\.in\.flight|partitioner" deploy/configs/
```

In this incident, the audit reveals two findings at once: `express-cancel-service` sets `recordKey = event.customerId`, and `order-lifecycle` shows partitions 12–23 created at 09:10:00 UTC.

### Step 3 — Classify the ordering failure

| Pattern | Investigate first | Discriminating evidence |
|---|---|---|
| Same `order_id` appears on two partitions with different record keys | Producer key mismatch across services or serializers | One service keys by `customer_id` or uses JSON vs raw UTF-8 string bytes |
| Same `order_id` with identical key appears on partition `p` and `p + N` | Recent topic partition expansion (`kafka-topics --alter`) | Partitions `N..2N-1` have much lower end offsets and creation timestamp matches incident |
| Same `order_id` on one partition, higher version has lower offset | Producer retry reordering (`enable.idempotence=false`) or uncoordinated concurrent producers | `offset(v2) < offset(v1)` in same partition; broker logs show retried produce requests |
| Partition log is in order (`v1` then `v2`), DB shows `v1` overwrote `v2` | Consumer multi-threaded worker pool committing out of order | Worker dispatches records from one partition to a thread pool without per-key serialization |
| `CANCELLED` arrived before `CREATED` and never reverted | Missing prerequisite handling when events split partitions | `order_projection` shows `CANCELLED` or rejected row with no prior `CREATED` |

## 5. Stabilize and reconcile without losing order history

When state transitions have already been applied out of order, simply restarting consumers will not repair rows that were overwritten in PostgreSQL.

### Immediate stabilization

1. **Hold physical side effects.** Pause automatic pick-list printing for any order whose audit history contains a `CANCELLED` event within the last two hours.
2. **Fix the broken key producer.** Roll back or patch `express-cancel-service` so every event emitted to `order-lifecycle` uses the canonical `order_id` UTF-8 string key and verifies `enable.idempotence=true`.
3. **Deploy consumer version fencing before replaying.** Update `fulfillment-state` so no SQL upsert can overwrite a higher `entity_version` or transition out of a terminal state (`CANCELLED`, `REFUNDED`).
4. **Reconcile corrupted projections from the immutable event history.** Replay the incident time window into a reconciliation query (or rebuild affected `order_id` rows by sorting all recorded events for each `order_id` by `entity_version`) and apply the authoritative state via the fenced update.

```mermaid
flowchart TD
    A[Detect out-of-order state] --> B[Hold downstream physical dispatch]
    B --> C[Fix mismatched producer key and verify idempotence]
    C --> D[Deploy consumer version and FSM guard]
    D --> E[Sort affected entity events by entity_version]
    E --> F[Repair projection state and cancel stale warehouse picks]
    F --> G[Verify zero terminal-state regressions]
```

Never "fix" a partition expansion by shrinking partitions back—Kafka does not support reducing partition counts on an existing topic. Instead, allow active orders from before the 09:10 cutover to drain while consumer-side version fencing protects every in-flight transition.

## 6. Permanent architectural design for ordered state

A resilient event-driven state machine combines strict routing discipline on the producer with defensive state fencing on the consumer.

### 1. Enforce a single entity key and safe topic scaling

Every producer writing to `order-lifecycle` must use a shared event-envelope library that derives the Kafka record key directly from `order_id` with an identical UTF-8 serializer and keeps `enable.idempotence=true` with `acks=all`. When throughput genuinely requires more partitions on a keyed topic, do not call `kafka-topics.sh --alter --partitions` in place on live active entities. Instead, create `order-lifecycle-v2` with the target partition count, route new orders to `v2` (or drain `v1` through a clean cutover boundary), and consume `v1` to completion before retiring it.

### 2. Carry a monotonic entity version from the source of truth

Wall-clock timestamps (`updated_at`) are unsafe for ordering because two application servers can have skewed clocks or emit two transitions within the same millisecond. Instead, the authoritative order service increments an integer `version` column in the same database transaction that records the state change and writes the outbox event (`v1: CREATED`, `v2: AUTHORIZED`, `v3: CANCELLED`).

### 3. Fence updates atomically in the consumer database

The consumer enforces both monotonic version ordering and terminal-state transitions directly in SQL:

```sql
INSERT INTO order_projection (order_id, status, entity_version, updated_at)
VALUES ($1, $2, $3, $4)
ON CONFLICT (order_id) DO UPDATE
SET status = EXCLUDED.status,
    entity_version = EXCLUDED.entity_version,
    updated_at = EXCLUDED.updated_at
WHERE EXCLUDED.entity_version > order_projection.entity_version
  AND order_projection.status NOT IN ('CANCELLED', 'REFUNDED');
```

```mermaid
flowchart TD
    E[Incoming event with order_id and entity_version] --> G{"version > stored_version and state not terminal?"}
    G -->|Yes| U[Apply transition atomically in DB]
    G -->|No| L["Record stale or out-of-order metric and audit log"]
    U --> M{Prerequisite fields present?}
    M -->|Yes| W[Emit warehouse pick task if AUTHORIZED]
    M -->|No e.g. CANCELLED arrived first| T[Persist terminal tombstone so late CREATED is ignored]
```

Look closely at the bottom-right branch. If `ORDER_CANCELLED` (`v3`) arrives before `ORDER_CREATED` (`v1`), inserting a minimal tombstone row `(ord-604918, 'CANCELLED', version=3)` ensures that when `ORDER_CREATED` (`v1`) and `ORDER_AUTHORIZED` (`v2`) arrive one second later, `WHERE EXCLUDED.entity_version > order_projection.entity_version` rejects both of them cleanly. The cancelled order is never resurrected.

## 7. Hands-on lab A — Partition expansion splits an order across two partitions

Run this self-contained Python 3 script as `partition_split.py`. It routes 200 orders whose `CREATED` (`v1`) and `AUTHORIZED` (`v2`) events are published under 12 partitions, while `CANCELLED` (`v3`) is published after expanding to 24 partitions. Because partition group 12–23 has zero lag and partition group 0–11 is delayed, cancellations arrive before creations. Compare a naive overwrite consumer against a version-fenced consumer.

```python
import hashlib

def partition_for(key, num_partitions):
    digest = int.from_bytes(hashlib.sha256(key.encode()).digest()[:4], "big")
    return digest % num_partitions

def run_simulation(use_version_fence):
    queues = {p: [] for p in range(24)}
    split_orders = 0

    for i in range(200):
        order_id = f"ord-{i:04d}"
        p_old = partition_for(order_id, 12)
        p_new = partition_for(order_id, 24)
        if p_old != p_new:
            split_orders += 1
        queues[p_old].append((order_id, 1, "CREATED"))
        queues[p_old].append((order_id, 2, "AUTHORIZED"))
        queues[p_new].append((order_id, 3, "CANCELLED"))

    # Simulate faster consumption of newly added partitions (12..23) before lagging 0..11
    delivery_order = []
    for p in range(12, 24):
        delivery_order.extend(queues[p])
    for p in range(0, 12):
        delivery_order.extend(queues[p])

    projection = {}
    for order_id, version, status in delivery_order:
        current = projection.get(order_id)
        if not use_version_fence:
            projection[order_id] = (version, status)
        else:
            if current is None or (version > current[0] and current[1] != "CANCELLED"):
                projection[order_id] = (version, status)

    resurrected = sum(1 for _, status in projection.values() if status != "CANCELLED")
    return split_orders, resurrected

split_naive, resurrected_naive = run_simulation(use_version_fence=False)
split_fenced, resurrected_fenced = run_simulation(use_version_fence=True)

print("split_orders:", split_naive)
print("resurrected_without_fence:", resurrected_naive)
print("resurrected_with_fence:", resurrected_fenced)

assert split_naive > 0
assert resurrected_naive == split_naive
assert resurrected_fenced == 0
print("PASS")
```

Every single order whose hash remapped onto partitions 12–23 was resurrected to `AUTHORIZED` by the naive consumer. Adding the monotonic version and terminal-state guard reduces resurrected orders from 89 to zero, even though the underlying partitions still delivered events out of order.

## 8. Hands-on lab B — Single-partition retry reordering and sequence fencing

This exercise models a single partition with no partition expansion and a single `order_id` key. The producer sends Batch 1 (`v1: CREATED`) and Batch 2 (`v2: CANCELLED`) in flight together (`max_in_flight=2`). Batch 1 hits a transient broker timeout on attempt 1 while Batch 2 lands first. Compare a non-idempotent producer against an idempotent producer that enforces broker-side sequence numbers.

```python
class PartitionBroker:
    def __init__(self, enforce_idempotence):
        self.enforce_idempotence = enforce_idempotence
        self.expected_seq = 0
        self.log = []
        self.fail_first_seq0 = True

    def produce(self, seq, record):
        if seq == 0 and self.fail_first_seq0:
            self.fail_first_seq0 = False
            raise ConnectionError("transient timeout on seq 0")
        if self.enforce_idempotence:
            if seq != self.expected_seq:
                raise ValueError(f"OutOfOrderSequence: got {seq}, expected {self.expected_seq}")
            self.expected_seq += 1
        self.log.append(record)

def send_two_in_flight(enforce_idempotence):
    broker = PartitionBroker(enforce_idempotence)
    batches = [(0, ("ord-604918", 1, "CREATED")), (1, ("ord-604918", 2, "CANCELLED"))]
    pending = list(batches)

    # First wave: send seq 0 and seq 1 in flight before retrying failures
    retry_queue = []
    for seq, rec in pending:
        try:
            broker.produce(seq, rec)
        except (ConnectionError, ValueError):
            retry_queue.append((seq, rec))

    # Retry failed batches in original sequence order
    for seq, rec in retry_queue:
        broker.produce(seq, rec)

    return broker.log

reordered_log = send_two_in_flight(enforce_idempotence=False)
ordered_log = send_two_in_flight(enforce_idempotence=True)

print("idempotence=False log:", reordered_log)
print("idempotence=True  log:", ordered_log)

assert [r[1] for r in reordered_log] == [2, 1]
assert [r[1] for r in ordered_log] == [1, 2]
print("PASS")
```

With `enable.idempotence=false` and two in-flight requests, the broker itself persists `[v2, v1]` permanently in the partition log. With `enable.idempotence=true`, the broker rejects `seq 1` with `OutOfOrderSequence` while `seq 0` is missing, preserving `[v1, v2]` on disk without sacrificing pipelining under normal conditions.

### Try three variations

1. **Test a non-terminal out-of-order pair.** In Lab A, send `v1: CREATED` and `v2: AUTHORIZED` across different partitions (no `CANCELLED` event), where `v2` carries only `order_id` and `payment_ref` while `v1` carries the shipping address. Observe why a pure version guard skips `v1` and loses the shipping address unless partial updates merge missing immutable fields or defer `v2`.
2. **Disable pipelining without idempotence.** Modify Lab B so the producer waits for `seq 0` to succeed (including retries) before sending `seq 1` (`max_in_flight=1`) with `enforce_idempotence=False`. Verify the log stays `[1, 2]` and consider the latency cost when round-trip time is high.
3. **Simulate serializer mismatch.** In Lab A, keep 12 partitions fixed, but hash `"ord-0001"` for `CREATED` and `"\"ord-0001\""` (JSON-quoted string) for `CANCELLED`. Measure how many orders split across partitions despite using the "same" logical field.

## 9. Five interview questions and model answers

### 1. Does Kafka guarantee global message ordering across a topic?

No. Kafka guarantees strict ordering only within a single partition. Across partitions, independent broker leaders, network timing and consumer lag mean a later event on partition 17 can easily be processed before an earlier event on partition 5. I would route all events that require mutual ordering to the same partition using a deterministic entity key.

### 2. We increased partitions from 12 to 24 and suddenly saw out-of-order events. Why?

Kafka’s default key partitioner computes `hash(key) % num_partitions`. Changing `num_partitions` changes the destination partition for roughly half of all active keys, and staggered producer metadata refreshes amplify the overlap. I would avoid in-place partition expansion on strictly ordered keyed topics; instead, I would migrate to a new topic generation with a controlled cutover or protect consumers with entity version fencing.

### 3. Can events arrive out of order within a single partition?

Yes, in at least three ways: if a producer disables `enable.idempotence` while setting `max.in.flight.requests.per.connection > 1` and retries a failed batch; if multiple uncoordinated producer instances emit transitions for the same entity concurrently; or if a consumer hands records from one partition to a multi-threaded worker pool without per-key serialization. I would keep `enable.idempotence=true`, generate monotonic entity versions at the authoritative writer, and process or fence updates by entity version at the sink.

### 4. Why shouldn’t I use event timestamps (`updated_at`) to resolve out-of-order updates?

Producer host clocks can drift by tens or hundreds of milliseconds, and two legitimate transitions can occur within the same clock tick. A database-generated monotonic integer `entity_version` (incremented per order in the source transaction) gives an unambiguous total order for that entity independent of wall-clock skew.

### 5. What should a consumer do if `ORDER_CANCELLED` (`v3`) arrives before `ORDER_CREATED` (`v1`)?

It depends on whether `v3` is self-contained or requires fields from `v1`. For a terminal state like `CANCELLED`, I would persist a terminal tombstone with `entity_version = 3` so late `v1` and `v2` events are ignored by the version guard and never trigger fulfillment. For a non-terminal event that depends on missing payload fields from `v1`, I would either merge immutable fields independently or park `v3` in a bounded pending table until `v1` arrives and emit an alert if the gap exceeds a threshold.

## 10. Closing the incident

By 10:20, warehouse staff pull all 37 flagged cartons from the staging dock before the carrier arrives. The reconciled `order_projection` table matches the authoritative order database with zero terminal-state regressions. Platform engineering adds a guardrail blocking `kafka-topics --alter --partitions` on topics tagged `ordered-by-key` and rolls out the shared canonical-key producer library across checkout and cancellation services.

One follow-up task from the review introduces strict schema validation on `order-lifecycle` consumers so malformed payloads cannot silently corrupt order fields. A legacy partner integration bridge is still deployed on an older schema version and emits `amount_cents` as a decimal string on promotional orders.

**Next chapter — A Single Corrupted Message Blocked Processing.** One malformed payload at offset 4,812,904 causes a consumer to fail, retry, and stall an entire partition indefinitely.

## Technical references

- [Apache Kafka 4.1 — Design: Distribution and partition ordering](https://kafka.apache.org/41/design/design/#distribution)
- [Apache Kafka 4.1 — Producer configuration (`enable.idempotence`, `max.in.flight.requests.per.connection`, `partitioner.class`)](https://kafka.apache.org/41/configuration/producer-configs/)
- [Apache Kafka 4.1 — Modifying topics and partition expansion caveats](https://kafka.apache.org/41/operations/basic-kafka-operations/#modifying-topics)
- [Apache Kafka 4.1 — KafkaProducer guarantees and transactional ordering](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html)
- [PostgreSQL Documentation — `INSERT ... ON CONFLICT DO UPDATE` with conditional `WHERE` fencing](https://www.postgresql.org/docs/current/sql-insert.html)
