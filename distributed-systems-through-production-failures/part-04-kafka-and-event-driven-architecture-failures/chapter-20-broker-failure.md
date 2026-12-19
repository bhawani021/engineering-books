# Chapter 20 — Kafka Brokers Failed During Peak Business Hours

*Distributed Systems Through Production Failures · Part 4 — Kafka and Event-Driven Architecture Failures*  
**Bhawani Shanker**

At 11:08, the settlement desk receives two reports about the same marketplace. One merchant has already downloaded the morning settlement file. The other merchant sees “Preparing your statement” and has been waiting for nine minutes.

The broker dashboard says four of six Kafka brokers are healthy. The controller quorum has a leader. Most payments still appear on customer statements. An engineer suggests increasing the number of consumers.

The incident lead asks for a single event ID. The missing event is still in the publisher’s outbox. There is nothing yet for a new consumer to read.

In this fictional incident, two brokers become unavailable during a payment peak. Some partitions accept every write, some have a leader that cannot satisfy the producer’s durability policy, and one has no available leader. The distinction determines the recovery sequence. All measurements are illustrative. The examples use conventional Kafka 4.0 replication with eligible leader replicas disabled and unclean leader election disabled.

## 1. The handoff between payment and settlement

A checkout service records a payment and an outbox entry in the same database transaction. A relay publishes the entry to `payment-posted`, keyed by merchant ID. A settlement service consumes each partition in order, records the event ID and posts the corresponding ledger entry in one transaction.

A separate process closes a settlement window after reconciling its expected events. If the window is incomplete, the service must identify the missing payments before releasing the file. Simply summing the events received so far would quietly underpay merchants.

```mermaid
flowchart TD
    C[Checkout] --> D[(Payments and outbox)]
    D --> R[Outbox relay]
    R --> T[Kafka payment-posted]
    T --> S[Settlement consumer]
    S --> L[(Merchant ledger)]
    D --> V[Window reconciliation]
    L --> V
    V --> F[Settlement file]
```

The relay marks an outbox row delivered after a successful broker acknowledgement. The event ID survives retries and relay restarts. If the relay dies after Kafka acknowledges the write but before the database update, another relay can publish that event again. The settlement ledger therefore enforces uniqueness on the business event ID.

The topic has 48 partitions. Each has three assigned replicas. The producer requests `acks=all` and the topic has `min.insync.replicas=2`. Six brokers serve the data plane. Three dedicated KRaft controllers maintain cluster metadata. The incident does not affect their quorum.

### What the configuration buys

The replication factor describes how many replicas are assigned. The in-sync replica set, or ISR, describes which replicas currently count as sufficiently caught up under the replication protocol. A leader handles writes to a partition. A follower can be assigned to the partition without being in the ISR.

With this configuration, when all three replicas are in sync, an all-acks write normally waits for all three. The minimum of two is an admission threshold. It does not tell Kafka to choose the fastest two while the third remains in the ISR.

When the ISR falls to two, an all-acks write can still succeed. There is now no margin for another departure. With only one in-sync replica, the leader cannot acknowledge a new write under the chosen policy.

This is why an incident review starts with the state of each affected partition. The number of healthy machines does not describe the data available for one merchant.

## 2. Two failures and one earlier warning

At 10:47 a storage replacement begins on broker 5. The broker is running again by 10:55, but several followers have yet to regain ISR membership. The maintenance ticket shows “host healthy.” The replica dashboard remains amber.

At 11:00 a shared network path fails. Brokers 1 and 2 become unreachable from the rest of the cluster. The deployment inventory lists them in separate racks. Both racks depend on the same pair of switches under maintenance.

| Time (UTC) | Observation | Decision |
|---|---|---|
| 10:47 | Broker 5 begins storage work | Followers must catch up after restart |
| 10:55 | Broker 5 passes a host check | Maintenance automation incorrectly declares recovery |
| 11:00 | Brokers 1 and 2 disappear | Freeze additional broker changes |
| 11:01 | Several partitions elect new leaders | Measure writes by partition |
| 11:03 | Outbox age grows for selected merchants | Hold affected settlement windows |
| 11:08 | Merchants report delayed files | Compare source events with Kafka acknowledgements |
| 11:12 | Network team restores broker 2’s original path | Observe leadership and ISR convergence |
| 11:18 | All partitions again meet the write policy | Begin controlled backlog drain |
| 11:31 | Remaining consumer work reconciles | Release verified files separately |

### What failed first?

The network outage explains the sudden loss of two brokers. It cannot explain why partition 17 had no acceptable leader when another assigned machine was still online. For that, the team has to recover the ISR recorded before the network failed.

A maintenance job had evaluated broker 5 using process health and port reachability. Neither check asked whether its replicas had caught up. A failure that looked like a simultaneous loss of two machines actually started with a third machine returning to service too early in the maintenance system’s view.

## 3. Reconstruct the partition map

The following table uses a small sample of the topic. The first listed replica is the leader immediately before the outage. For clarity, assume failure detection and membership changes have settled.

| Partition | Assigned replicas | ISR before outage | Surviving in-sync replicas | Result |
|---|---|---|---|---|
| 3 | 1, 3, 4 | 1, 3, 4 | 3, 4 | Elect a leader and continue |
| 9 | 2, 1, 6 | 2, 1, 6 | 6 | Eligible leader, insufficient ISR for writes |
| 17 | 1, 2, 5 | 1, 2 | None | No clean election candidate |
| 22 | 4, 5, 6 | 4, 5, 6 | 4, 5, 6 | Unaffected by the loss |

```mermaid
flowchart TD
    A[Check one partition] --> B{Current leader available?}
    B -->|No| C{Eligible in-sync survivor?}
    C -->|No| D[Restore an eligible replica]
    C -->|Yes| E[Observe clean election]
    B -->|Yes| F{ISR meets minimum?}
    E --> F
    F -->|No| G[Restore replication capacity]
    F -->|Yes| H[Verify an acknowledged write]
```

Partition 9 explains an apparent contradiction. A consumer can continue reading previously committed data from broker 6 while the producer fails to publish new events. Once the consumer catches up to the available log, the lag dashboard can show zero.

Partition 17 tells a different story. Broker 5 has a copy of some data. It had fallen out of the ISR before the outage. The team cannot establish from its assigned position alone that it has every acknowledged record. Selecting that copy as leader could discard committed history.

### The dangerous shortcut

Someone proposes lowering the minimum ISR to one for five minutes. On partition 9 this could allow writes with only one in-sync copy. On partition 17 it cannot create an eligible leader. The intervention changes the durability assumptions for new writes while leaving one outage unresolved.

The settlement owner declines the change. The source outbox can retain new events for hours, and the team can identify incomplete windows. A delayed statement has a defined remediation path. A statement silently missing acknowledged payments would require reconstructing financial history.

## 4. Follow the missing event

### Step 1 — Locate the last durable boundary

Take the event ID from the support ticket. The source transaction committed. Its outbox row is pending. The last relay attempt identifies partition 9 and a replication error. The ledger has no matching event. The team records the attempt time and producer identity before restarting anything.

```text
11:07:31 UTC event=evt-7319 merchant=m-45 source=committed
11:07:31 UTC event=evt-7319 partition=9 attempt=3
11:07:32 UTC event=evt-7319 result=NOT_ENOUGH_REPLICAS
11:08:05 UTC event=evt-7319 outbox=pending ledger=absent
```

The relay distinguishes a rejection for insufficient replicas from a failure after append and from a client deadline. An after-append failure or lost acknowledgement can leave a record in the log. A retry must retain the same identity even when a lookup has yet to find the record.

### Step 2 — Inspect metadata and replication

Use the cluster’s approved read-only administrative client. In an installation with the Kafka scripts on the path, the topic description provides a useful first sample. Substitute an authorized bootstrap address and client properties file.

```bash
kafka-topics.sh --bootstrap-server "$BOOTSTRAP" \
  --command-config "$CLIENT_CONFIG" \
  --describe --topic payment-posted
```

Capture leader IDs, replicas and ISR for the problem partitions. Compare snapshots over time. A bootstrap endpoint reachable from an operator laptop does not prove that the relay can reach the advertised leader endpoints in its own network.

| Signal | Question |
|---|---|
| `UnderReplicatedPartitions` | Which leaders have fewer in-sync replicas than assigned replicas? |
| `AtMinIsrPartitionCount` | Where would one more ISR departure put all-acks writes at risk? |
| `UnderMinIsrPartitionCount` | Which led partitions have already crossed that threshold? |
| Partitions without leaders | Which partitions cannot currently serve normal leader traffic? |
| Oldest pending outbox age | How long has accepted business work been waiting before publication? |
| Consumer group position | How much available Kafka work remains after publication? |

Avoid relying on a single aggregate from surviving brokers. A leaderless partition may have no live leader reporting its local replication counters. Cross-check controller metadata and the expected partition inventory.

### Step 3 — Separate election delay from sustained failure

Immediately after a leader changes, a client may still route to the old broker. Metadata refresh and a bounded retry can recover. If a partition has a stable reachable leader and remains below the required ISR, refreshing metadata repeatedly adds traffic without changing the eligibility of the follower.

Check disk errors, free space, network loss and replication throughput on surviving brokers. Determine whether returning followers are closing the gap. If new writes arrive faster than those followers can copy them, an unlimited backlog drain can prolong the period of reduced redundancy.

### Step 4 — Verify the controller plane independently

Controller quorum health matters for leadership changes and metadata updates. It cannot make a missing partition replica current. In this incident the controllers agree that partition 17 has no safe candidate. That is a useful and accurate decision.

When controller health is uncertain, preserve quorum membership and escalate to the cluster owner. Reformatting storage or improvising a new metadata quorum can turn a recoverable network fault into a separate data recovery problem.

## 5. Recover in the order the data requires

### Protect work at the source

The relay stops tight retries for partitions 9 and 17. It retains the oldest pending event per ordered merchant stream and prevents later events from passing a failed predecessor where that order matters. Healthy merchants continue under a separate admission budget.

The database team estimates how long the outbox can absorb new work. At 800 affected events per second and 1.5 KiB per stored event, 30 minutes adds 1,440,000 events, approximately 2.06 GiB of payload. Indexes, row overhead, replication and database WAL require additional capacity. The retention job must preserve pending events regardless of age.

### Restore an eligible copy

The network team restores broker 2’s original connectivity with its intact storage and established broker identity. For partition 17 that restores an in-sync candidate from the earlier history. The operator verifies election and waits for another assigned replica to catch up and rejoin. A new leader alone is insufficient for the minimum of two.

For partition 9, broker 6 is already serving as leader. The returning broker must follow the current leader and meet the replication criteria before it counts toward the required ISR. The team checks the resulting metadata instead of prescribing which machine must lead.

```mermaid
sequenceDiagram
    participant R as Relay
    participant L as Partition leader
    participant F as Returning follower
    participant S as Settlement
    R->>L: Publish event with stable ID
    L-->>R: Insufficient replicas
    F->>L: Fetch missing records
    L-->>F: Replicate current history
    Note over L,F: ISR reaches required size
    R->>L: Retry same event
    L-->>R: Acknowledge replicated event
    L->>S: Deliver committed record
    S->>S: Enforce unique ledger event
```

### Drain at a measured rate

At 11:18, suppose the relay has accumulated 864,000 pending events. Current affected traffic remains 800 events per second. A sustainable relay rate of 2,000 per second leaves 1,200 per second for old work. That gives a 720-second drain time if downstream capacity holds.

If the ledger can consume only 1,500 per second, the entire pipeline clears at a net 700 per second. The relay can show an empty outbox while Kafka still holds a substantial queue. Measure both stages before announcing a file release.

The incident lead checks a canary event, increments the drain limit and observes broker request latency, ISR changes, downstream database contention and oldest pending age. A falling ISR or rising customer payment latency is a reason to reduce the drain rate.

### Reconcile before releasing statements

For each settlement window, compare source and ledger membership by event ID. Confirm currency, signed amount, merchant and effective date. Count duplicates that were suppressed. Check late reversals separately. Two missing credits and two unrelated extras can balance in an aggregate.

A release record includes the source cutoff, unresolved exceptions, file checksum and distribution state. If a bank already accepted a partial file, the business owner must coordinate a correction. Replaying a complete replacement under a fresh file identity could settle the original items twice.

## 6. Redesign the maintenance gate

The platform changes the condition for closing a broker maintenance task. The replacement must be reachable, its expected replicas must have recovered, and the next proposed maintenance action must preserve the topic’s availability policy.

```mermaid
flowchart TD
    M[Replica inventory] --> G{Can the next broker leave safely?}
    H[Failure domain map] --> G
    G -->|No| P[Pause maintenance]
    G -->|Yes| W[Change one broker]
    W --> V[Verify replicas and business probes]
    V --> M
    D[Payment outbox] --> R[Partition-aware relay]
    R --> K[(Kafka cluster)]
    K --> S[Idempotent settlement ledger]
    D --> A[Window audit]
    S --> A
```

Replica placement takes physical failure domains into account. The team checks actual network and storage dependencies against the rack labels. Three replicas distributed among three broker IDs can still share a power supply, disk subsystem or network boundary.

The producer explicitly enables idempotence with compatible settings. This helps control duplicates from producer retries within the supported protocol. It cannot recognize two independent business submissions that the relay creates after losing its own state. The unique ledger key stays in place.

### Choose the failure policy by event type

| Workload | Acceptable degradation | Engineering cost |
|---|---|---|
| Settlement events | Hold source work until the replication policy is met | Durable outbox and reconciliation capacity |
| Live dashboard counters | Update less often while preserving source transactions | Staleness indicator and independent rebuild |
| Diagnostic samples | Drop a controlled share under overload | Reduced visibility and explicit sample accounting |

The organization can choose different policies for different topics. A cluster-wide emergency change would apply the same compromise to workloads with very different consequences.

## 7. Hands-on lab A — Predict which partitions can accept writes

Save the next block as `replica_map.py` and run `python3 replica_map.py`. The model takes pre-failure ISR membership as input and assumes elections have converged. It does not implement the controller protocol, transient ISR changes, producer timing or replica catch-up.

Predict the result for partition 17 before running the code. Would changing the write minimum alone recover it?

```python
from itertools import combinations

# Assigned replicas, then replicas in sync before the incident.
partitions = {
    3: ((1, 3, 4), (1, 3, 4)),
    9: ((2, 1, 6), (2, 1, 6)),
    17: ((1, 2, 5), (1, 2)),
    22: ((4, 5, 6), (4, 5, 6)),
}

def assess(layout, down, minimum=2):
    result = {}
    for partition, (assigned, isr) in layout.items():
        assert set(isr) <= set(assigned)
        survivors = set(isr) - set(down)
        if not survivors:
            status = "no eligible leader"
        elif len(survivors) < minimum:
            status = "below minimum"
        else:
            status = "writable"
        result[partition] = status
    return result

failure = assess(partitions, {1, 2})
print(failure)
assert failure == {
    3: "writable", 9: "below minimum",
    17: "no eligible leader", 22: "writable"
}
relaxed = assess(partitions, {1, 2}, minimum=1)
assert relaxed[9] == "writable"
assert relaxed[17] == "no eligible leader"

# One more follower had rejoined before the outage.
ready = dict(partitions)
ready[17] = ((1, 2, 5), (1, 2, 5))
assert assess(ready, {1, 2})[17] == "below minimum"

def unsafe_pairs(layout):
    return [pair for pair in combinations(range(1, 7), 2)
            if any(state != "writable"
                   for state in assess(layout, pair).values())]

print("Unsafe broker pairs before catch-up:", unsafe_pairs(partitions))
print("Unsafe broker pairs after catch-up:", unsafe_pairs(ready))
assert all(state == "writable" for broker in range(1, 7)
           for state in assess(ready, {broker}).values())
assert (1, 2) in unsafe_pairs(ready)
print("PASS")
```

The extra follower changes partition 17 from having no eligible leader to having one surviving copy. That is an improvement for availability of existing data, but it still cannot meet the two-copy write threshold.

Try replacing broker IDs with the sets of brokers lost when a switch, rack or zone fails. A maintenance gate should evaluate the failures the topology makes plausible. The number of pairs alone cannot tell you how frequently they occur.

## 8. Hands-on lab B — Reconcile two queues and a duplicate

The second experiment models the relay and consumer as separate stages. An acknowledgement is lost after one event reaches the broker. The relay retries the same business ID. At first, the consumer has zero lag and the settlement is incomplete.

```python
from collections import deque

source = {"a": 500, "b": 700, "c": -100}
outbox = deque(source)
log = []
ledger = {}
position = 0

def publish(acknowledged):
    key = outbox[0]
    log.append((key, source[key]))
    if acknowledged:
        outbox.popleft()

def consume():
    global position
    while position < len(log):
        key, amount = log[position]
        if key in ledger:
            assert ledger[key] == amount
        else:
            ledger[key] = amount
        position += 1

publish(True)
consume()
assert position == len(log) and set(source) - set(ledger) == {"b", "c"}
publish(False)
publish(True)
publish(True)
assert not outbox and len(log) - position == 3
consume()
assert len(log) == 4 and len(ledger) == 3
assert ledger == source and sum(ledger.values()) == 1100
print("PASS", "events:", len(log), "postings:", len(ledger))
```

The duplicate here represents a new application submission after an uncertain outcome. The model intentionally omits Kafka’s producer sequence tracking. The ledger comparison catches a conflicting amount under an existing ID, which a simple “already seen” check would hide.

### Try three variations

1. Leave event `c` pending and consume the log completely. Which signal should prevent file release?
2. Insert a duplicate of `b` with a different amount before the last consume. The assertion should fail. Decide what evidence an operator would need to resolve that conflict.
3. Make the consumer process one record per call. Track how long the outbox and consumer backlog disagree. Plot expected completion using each stage’s net throughput.

## 9. Five interview questions and model answers

### 1. Four of six brokers are healthy. Why are payments still blocked?

I would inspect the affected partition’s leader, its in-sync replicas and the producer’s acknowledgement policy. Two failed machines can hold two replicas of the same partition. A third assigned replica may also have fallen out of sync before the failure.

### 2. Does a replication factor of three guarantee writes after two broker failures?

It depends on placement, prior ISR health and the write policy. With three current copies and a minimum ISR of two, losing two copies of one partition leaves only one. It may lead and serve reads while the requested writes fail.

### 3. Can consumer lag be zero while customers have missing payments?

Yes. The consumer can be caught up with every record available in Kafka. An earlier producer failure can leave events in the database outbox. I would compare source event IDs, publication state and committed ledger entries.

### 4. Would you enable unclean leader election during a settlement outage?

I would first try to restore an eligible replica with its original storage. An out-of-sync leader can lose acknowledged history. Any exception needs an explicit business decision, a documented recovery point and a verified reconstruction path for affected events.

### 5. How would you demonstrate that recovery is complete?

I would verify stable leadership, sufficient ISR, successful canary writes, falling source and consumer backlog, and complete window reconciliation. I would also confirm that acknowledged settlement files were distributed once and that the cluster regained its intended fault tolerance.

## 10. Closing the incident

The merchant waiting at 11:08 receives a verified file. The incident review attaches the partition map from 10:55 to the maintenance ticket. The next storage replacement remains open until every affected partition meets the agreed readiness checks.

This ends Part 4. In the next incident, a database stays healthy until an apparently optional dependency becomes unavailable. Within seconds the platform discovers how much work that dependency had been absorbing.

**Next chapter — Redis Failure Overwhelmed the Database.**

## Technical references

- [Apache Kafka 4.0 — Replication and delivery design](https://kafka.apache.org/40/design/design/)
- [Apache Kafka 4.0 — Producer acknowledgements, idempotence and retries](https://kafka.apache.org/40/configuration/producer-configs/)
- [Apache Kafka 4.0 — Broker and replication monitoring](https://kafka.apache.org/40/operations/monitoring/)
