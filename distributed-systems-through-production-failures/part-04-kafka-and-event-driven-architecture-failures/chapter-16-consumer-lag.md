# Chapter 16 — Kafka Consumer Lag Reached Millions of Messages

*Distributed Systems Through Production Failures · Part 4 — Kafka and Event-Driven Architecture Failures*  
**Bhawani Shanker**

At 15:20, a merchant asks why the settlement dashboard still shows transactions from 15:04. The payments service is publishing events successfully. The Kafka brokers are healthy. The settlement worker dashboard displays 24 running consumers, twice as many as the team started with.

One operator refreshes the lag graph. It has crossed 2.4 million.

The engineer who doubled the worker count opens the assignment view. Twelve consumers own one partition each. Twelve own nothing. Of the twelve with work, eleven are keeping up.

“Can we give some of partition zero to the idle workers?”

This fictional incident introduces Part 4 through a single overloaded partition. All rates, client names and records are illustrative. The examples use a conventional Kafka consumer group with partition assignment. The labs make the difference between available processing capacity and usable processing capacity measurable.

## 1. Payment success and settlement progress

When a purchase settles, the payment service emits a record to `settled-payments`. A consumer group called `merchant-statement` builds the transaction list used by merchant finance teams. A separate group builds an internal analytics view. Each group advances independently.

```mermaid
flowchart TD
    P[Payment service] --> K[Settled payments topic]
    K --> A[Partition 0]
    K --> B[Partitions 1 through 11]
    A --> W[Statement worker A]
    B --> X[Other statement workers]
    W --> S[(Merchant statement store)]
    X --> S
    K --> Y[Independent analytics group]
    S --> D[Settlement dashboard]
```

The statement service uses merchant ID as the record key. Keeping one merchant’s records together simplifies the running statement calculation. Workers apply each partition in order. The application writes a batch of statement lines durably, then commits the next offset it can safely resume from. Replaying a previously applied payment ID is safe in this store.

During ordinary traffic each of the 12 partitions receives about 800 records per second. A worker can apply 1,200 records per second under the observed workload. The system has comfortable aggregate headroom.

At 15:00 a large marketplace launches a promotion. It uses a single merchant identity across thousands of its sellers. Its payments fall in partition zero. The partition’s arrival rate reaches 3,200 records per second. The other eleven continue to receive 800 each.

### A capacity calculation that looks safe

| Measure | Calculation | Result |
|---|---|---:|
| Incoming rate | 3,200 + 11 × 800 | 12,000 records/s |
| Nominal processing capacity | 12 × 1,200 | 14,400 records/s |
| Effective processing rate | 1,200 + 11 × 800 | 10,000 records/s |
| Growth of the backlog | 12,000 − 10,000 | 2,000 records/s |
| Backlog after 20 minutes | 2,000 × 1,200 | 2,400,000 records |

The arithmetic assumes an initially caught-up group, dense offsets, constant rates and no processing pauses. Later sections relax those assumptions.

For this implementation, partition zero cannot borrow the 400 spare records per second from each of the other eleven owners. The spare capacity is real. The ordering boundary prevents the application from using it.

## 2. Follow the lag through the incident

| Time (UTC) | Observation | Decision |
|---|---|---|
| 15:00 | Promotion begins under one merchant identity | Observe overall ingestion and consumer rates |
| 15:05 | Statement group lag reaches 600,000 | Scale from 12 consumers to 24 |
| 15:09 | Group stabilizes with 12 unassigned consumers | Inspect assignment by partition |
| 15:15 | Several merchants report stale statements | Compare merchant keys in the affected partition |
| 15:20 | Partition zero has about 2.4 million outstanding records | Stop scaling and measure the sink’s batch behavior |
| 15:22 | Team tests a previously validated larger write batch against a controlled workload | Verify ordering and replay behavior |
| 15:25 | Effective hot-partition capacity reaches 4,200 records/s | Estimate catch-up time and monitor downstream load |
| 15:35 | Promotion ends and partition-zero input drops to 800 records/s | Recalculate the drain estimate |
| 15:47 | Statement processing reaches current events | Reconcile control totals before closing the reporting window |

The analytics group stayed current. The customer’s card had been charged once and the payment service had recorded the result. The lagging component was a derived statement. Replaying customer payment requests would have addressed the wrong system and risked duplicate charges.

A second merchant, far smaller than the marketplace running the sale, shared partition zero. Its statement also fell behind. A partition can become the boundary through which tenants affect each other.

### What to tell finance

The portal displays a verified “processed through” watermark for the affected statement stream. The team suspends automated distribution of final reports for the incomplete window. It keeps ingestion open while checking that the source retains enough history for recovery.

A dashboard clock that simply prints the time of the last HTTP request would hide the delay. A useful watermark identifies which business events the statement actually includes and whether earlier gaps remain.

## 3. Understand the three positions

An offset is a position in one partition. Its numeric value has no ordering relationship with an offset from another partition. For a simple consumer, three different numbers can be called “where we are.”

```mermaid
flowchart TD
    A[End position 1200] -->|100 positions not delivered| B[Consumer position 1100]
    B -->|60 positions not durable| C[Durable next position 1040]
    C -->|40 durable positions not committed| D[Group restart position 1000]
```

In this dense example the consumer has received records up to 1099. Its store has durably completed every record through 1039. Kafka holds a group commit of 1000. If the worker crashes now, the new owner can receive records 1000 through 1039 again.

| Quantity | Calculation | Interpretation |
|---|---|---|
| Lag from committed position | 1,200 − 1,000 = 200 | Distance from the group’s restart point |
| Lag from client position | 1,200 − 1,100 = 100 | Distance from the next position the consumer expects to fetch or return |
| Unfinished business work | 1,200 − 1,040 = 160 | Outstanding work under this application’s dense, contiguous model |

Kafka exposes the group commit. The durable business position comes from the application or its sink. A fetch metric can improve as a worker fills its in-memory queue while customer-visible processing falls further behind.

### When subtraction stops counting records

Offsets need not form a dense set of application messages. Log compaction can leave holes. Transaction markers occupy positions. A consumer reading committed transactions can be held behind an open transaction and skip aborted records. If a monitoring tool uses a different end boundary from the consumer, their lag values may legitimately disagree.

Define what your tool means by “end.” An end based on what a committed reader can presently consume may differ from a broker-side position observed by another tool. Track application completions and record age alongside offset distance.

### A second clock for business freshness

At 15:20 the hot partition has received 3.84 million records since the promotion began. At 1,200 per second it has completed 1.44 million. With uniform arrival and processing in order, the last completed event arrived roughly 450 seconds after 15:00. The statement watermark would be near 15:07:30, about 12.5 minutes behind.

A merchant’s last visible payment can be older than that watermark because the merchant did not submit a transaction at every instant. The customer who sees 15:04 may be looking at the last payment belonging to their own account. Check the stream watermark before converting that observation into a pipeline-wide lag estimate.

## 4. Investigate before adding workers

### Step 1 — Confirm the group and assignments

The following read-only examples use Apache Kafka 4.1 command-line tools. Use the authorized bootstrap address and client configuration for your environment. The placeholders refer to an existing cluster and do not create a topic or change offsets.

```bash
bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group merchant-statement

bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group merchant-statement \
  --members --verbose

bin/kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" --describe --group merchant-statement --state
```

Check the environment, group ID and topic before interpreting the output. Verify that the group has settled after the scaling change. During a rebalance, assignment observations can be transient.

```text
TOPIC              PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
settled-payments   0          11440000        13840000        2400000
settled-payments   1          11920000        11920000              0
settled-payments   2          11920000        11920000              0
```

The abbreviated sample starts all three partitions at offset 10 million for convenience. Compare rate changes over several samples. A periodic commit policy can make the group advance in large steps even when processing is steady.

### Step 2 — Test several explanations

| Pattern | Investigate first | Discriminating evidence |
|---|---|---|
| One partition grows while the rest stay current | Uneven keys, a slow record class or a partition-specific resource | Compare arrivals and completions per partition and per operation type |
| Every partition slows together | Shared sink, CPU quota or downstream dependency | Compare write latency, resource pressure and process changes |
| Position advances while commits stay fixed | Outstanding asynchronous work or failed commits | Compare durable results with consumer position and commit errors |
| Repeated assignment changes | Worker churn, long processing between polls or failures | Align poll intervals, deployment events and group state |
| One offset repeats and later records never apply | Deterministic processing failure | Inspect the error class and record metadata under restricted access |

The team samples merchant identifiers through a controlled aggregate query. A single marketplace accounts for most of the incremental records. Processing cost per row is close to baseline. The broker serving partition zero has spare capacity. The sink shows a large fixed cost for each write batch.

### Step 3 — Examine the poll cycle

In the original worker one thread polls, transforms the batch, writes the results and commits the offset. A larger batch reduces calls to the statement store but lengthens the time before the next poll. If the consumer exceeds its permitted interval, the group can reassign work. Membership behavior also depends on the group protocol and static membership settings.

Inspect the consumer’s configured `max.poll.interval.ms`, observed time between polls and worst-case processing duration, including retries and pauses. The `max.poll.records` setting limits records returned by a poll. It does not directly cap all bytes the client can buffer. A few unusually large messages deserve a separate memory test.

If work is delegated to another executor, define who owns pause, resume, commit and partition revocation. The Kafka Java consumer generally requires single-threaded ownership. Hand records to bounded workers and return completion information to the consumer thread. A fast polling loop feeding an unlimited queue would merely relocate the backlog to the heap.

## 5. Recover without losing the backlog

The incident lead rejects a suggestion to reset the group to the end. That operation could make the graph drop to zero while skipping 2.4 million legitimate records. The team instead asks two questions. Can the source keep the outstanding data long enough? Can the statement store absorb a higher completion rate?

### Build a retention budget

Check the oldest required position against the partition’s actual beginning offset. Inspect time and size retention, segment behavior and cleanup policy. A configured duration is insufficient if a size limit can remove segments sooner. The team also checks an independently retained source for rebuilding a statement if required records have already expired.

If a committed position has fallen behind the log start, stop automatic recovery until the missing interval is understood. A client that silently starts at the earliest available offset can process today’s records while permanently omitting yesterday’s first missing segment.

### Improve the slow stage

The sink uses a fixed request overhead for each batch and supports an atomic multi-row write with per-payment uniqueness. A controlled test shows a larger batch can sustain 4,200 records per second on the hot worker without breaching the store’s latency limits. The team checks a failure immediately after the database commit and before the offset commit. Replaying the batch leaves the same statement rows.

The change is enabled for the affected workload with limits on batch bytes and batch age. A quiet merchant should not wait for a busy merchant’s target batch size. The team also monitors the effect on the sink’s other users.

### Calculate a changing recovery estimate

From 15:20 to 15:25 another 300 seconds of growth adds 600,000 records. Backlog at the change is about three million. While the sale continues, spare throughput is 4,200 − 3,200 = 1,000 records per second. The initial drain estimate is 3,000 seconds, or 50 minutes.

Ten minutes later the promotion ends. The worker has drained 600,000 records and 2.4 million remain. With arrivals now at 800 per second, the drain rate is 3,400 per second. Dividing 2.4 million by 3,400 gives about 706 seconds. That places catch-up near 15:46:46.

```mermaid
flowchart TD
    A[Measure arrivals and durable completions] --> B{Completions exceed arrivals?}
    B -->|No| C[Limit input or improve processing]
    C --> A
    B -->|Yes| D[Estimate time to drain]
    D --> E{Retention and business deadline safe?}
    E -->|No| F[Protect source and activate contingency]
    E -->|Yes| G[Monitor actual drain and verify output]
```

Dividing three million by 4,200 would have promised recovery in about 12 minutes at 15:25. That estimate assumes arrivals cease entirely. Never promise a fixed catch-up time without stating what happens to new work.

## 6. Revisit the partition key

The promotion reveals an important distinction. The business needs ordered adjustments within one seller’s settlement account. It does not need a total order across every independent seller using the marketplace.

The next design uses a stable settlement-account key after confirming that all adjustments affecting one balance share that key. A separate aggregation step prepares marketplace totals only after the required inputs are complete.

```mermaid
flowchart TD
    A[Settled payment] --> K[Select settlement account key]
    K --> P1[Partition A]
    K --> P2[Partition B]
    P1 --> W1[Ordered account writer A]
    P2 --> W2[Ordered account writer B]
    W1 --> S[(Durable statement lines)]
    W2 --> S
    S --> R[Reconciled marketplace totals]
```

Simply increasing the partition count does not divide a single unchanged key among many owners under a deterministic key mapping. It may also move a key’s future records to a different partition while its earlier records remain behind. A migration needs a cutover boundary, a way to finish or reconcile the old stream and a check for duplicate or missing business effects.

If one account genuinely requires a single order, keep that ordering point. Parallelize independent preparation, reduce per-record cost and reserve enough capacity for that account. Arbitrarily salting its key would exchange a visible throughput problem for a harder consistency problem.

## 7. Hands-on lab A — Double the workers and watch lag grow

Run this self-contained Python 3 block as `lag.py`. One tick represents one second. The model assumes a stable group, no rebalancing delay and no contention at the common sink. Each partition has at most one owner. Additional owners are idle.

```python
def simulate(workers, improve):
    assert workers >= 12
    owners = [partition % workers for partition in range(12)]
    assert len(set(owners)) == 12
    backlog = [0] * 12
    checkpoints = {}
    finished = None
    arrived = applied = 0
    for second in range(1, 3001):
        rates = [3200 if second <= 2100 else 800] + [800] * 11
        for partition, incoming in enumerate(rates):
            capacity = 1200
            if improve and second > 1500 and partition == 0:
                capacity = 4200
            arrived += incoming
            backlog[partition] += incoming
            done = min(backlog[partition], capacity)
            backlog[partition] -= done
            applied += done
        assert arrived - applied == sum(backlog)
        if second in (1200, 1500, 2100):
            checkpoints[second] = sum(backlog)
        if not sum(backlog) and finished is None:
            finished = second
    return checkpoints, finished, workers - len(set(owners))

original = simulate(12, False)
larger = simulate(24, False)
fixed = simulate(24, True)
assert original[:2] == larger[:2]
assert larger[2] == 12
assert fixed[0] == {1200: 2400000, 1500: 3000000, 2100: 2400000}
assert fixed[1] == 2806
print("12 workers", original)
print("24 workers", larger)
print("24 with improved batch", fixed)
print("PASS")
```

The improved case empties the queue 2,806 seconds after the start, at 15:46:46. The unused consumers did not produce the improvement. The change in effective service rate did.

The conservation check runs at every tick. If a supposed optimization simply discards outstanding records, the difference between arrivals and completions ceases to match the queue.

## 8. Hands-on lab B — Find a hidden backlog in one snapshot

A second exercise explores a group that delegates work to concurrent tasks. Five records have been delivered. The tasks for offsets 100, 101, 103 and 104 have finished durably. Offset 102 is outstanding.

```python
delivered = [100, 101, 102, 103, 104]
completed = {100, 101, 103, 104}

def restart_position(records, durable):
    for offset in records:
        if offset not in durable:
            return offset
    return records[-1] + 1

position = restart_position(delivered, completed)
unsafe = max(completed) + 1
print("safe restart", position, "unsafe restart", unsafe)
assert position == 102 and unsafe == 105

replayed = [o for o in delivered if o >= position]
assert replayed == [102, 103, 104]
assert [o for o in replayed if o in completed] == [103, 104]
completed.add(102)
assert restart_position(delivered, completed) == 105
print("PASS")
```

The safe position is the first outstanding record in the ordered delivery list. Choosing the largest completed offset plus one would skip 102. A restart from 102 can repeat 103 and 104, so the store must recognize previously applied work. The exercise assumes independent processing is permissible. Ordered balance updates may need to wait for 102 before committing the business effect of 103.

In a real client, track delivered records separately for each partition, respect offset gaps and use the appropriate next position supplied by the client when a batch is complete. Remove or fence outstanding work when ownership changes.

### Try three variations

1. **Pause processing during a rebalance.** Give every worker zero capacity for 20 seconds at the five-minute mark. Compare the largest backlog with the original and estimate how much spare capacity each quiet partition needs afterward.
2. **Make the promotion permanent.** Keep the hot arrival rate at 3,200. Extend the simulation until it drains. Verify the new catch-up estimate against the measured completion time.
3. **Reduce the sink budget.** Apply a shared maximum of 12,000 durable writes per second. Allocate it fairly among nonempty partitions. Can the group catch up while 12,000 records per second continue to arrive?

## 9. Five interview questions and model answers

### 1. Why did doubling the consumer count have no effect?

The group already had an owner for every partition. All excess work belonged to one partition, which the implementation processed serially. I would check assignment, incoming rates and durable completions per partition before adding instances.

### 2. Is a lag of two million always worse than a lag of twenty thousand?

I need the age of the oldest required event, the arrival and completion rates, the retention horizon and the business deadline. A high-throughput pipeline can process two million records quickly. Twenty thousand records blocked behind a failing dependency can remain stale indefinitely.

### 3. The fetch metric is current but merchants still see old balances. What would you inspect?

I would compare the client position, committed restart position, outstanding worker queue and durable statement watermark. Records may have moved into memory without reaching the store. I would also check downstream projections and caches after confirming the store.

### 4. Can we reset the group to the latest offset during an outage?

Only if the business explicitly permits discarding the interval or a verified alternative rebuild covers it. I would preserve the required positions and reconciliation evidence first. For a financial statement, the goal is complete records rather than a smaller lag metric.

### 5. How would you prevent a large merchant from affecting smaller merchants?

I would identify the smallest entity requiring ordered updates and evaluate a more granular stable key, dedicated processing capacity or a separate stream for unusually large workloads. I would test skew and ordering through a live migration before changing the routing rule.

## 10. Closing the incident

The team compares statement IDs and per-currency totals with the accepted payments for the reporting window. The small merchant who shared the hot partition now has a complete file. The incident closes only after that check succeeds.

A second finding remains. Several records were fetched twice during the scaling attempt. The statement store handled them correctly. Another consumer of the same topic has no such protection.

**Next chapter — The Same Event Was Processed Multiple Times.** A worker commits its database update and disappears before Kafka receives its offset commit.

## Technical references

- [Apache Kafka 4.1 — Consumer group operations and partition changes](https://kafka.apache.org/41/operations/basic-kafka-operations/)
- [Apache Kafka 4.1 — Consumer configuration](https://kafka.apache.org/41/configuration/consumer-configs/)
- [Apache Kafka 4.1 — KafkaConsumer positions, polling and commits](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [Apache Kafka 4.1 — Consumer and broker monitoring](https://kafka.apache.org/41/operations/monitoring/)
