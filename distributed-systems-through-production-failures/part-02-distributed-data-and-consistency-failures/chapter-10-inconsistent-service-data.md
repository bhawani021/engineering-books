# Chapter 10 — Data Became Inconsistent Across Microservices

*Distributed Systems Through Production Failures · Part 2 — Distributed Data and Consistency Failures*  
**Bhawani Shanker**

At 16:00, the warehouse supervisor prints the dispatch list. The day’s courier has room for 700 parcels. The list contains 638.

An account manager calls about order O-721. It was paid before noon, the stock is reserved and the customer was promised same-day dispatch. The warehouse has no record of it.

The messaging dashboard shows zero consumer lag. Every message published to the shipping topic has been processed.

The supervisor asks a question that the dashboard cannot answer. How many messages should the order service have published?

This fictional incident follows one order through a PostgreSQL database, a message broker and a shipping service. We will use the gap between a committed business change and an absent message to design a recoverable publication path.

## 1. A transaction with two destinations

When a merchant accepts an order, the order service records the state transition in its database. It then publishes an order-confirmed event. Shipping creates a pick instruction and invoicing prepares a document. The storefront reads the order service directly.

```mermaid
flowchart TD
    C[Merchant] --> O[Order service]
    O -->|Commit confirmation| D[(Orders)]
    O -->|Publish event| B[Broker]
    B --> S[Shipping service]
    B --> I[Invoice service]
    S --> W[(Pick instructions)]
    I --> P[(Invoices)]
    H[Customer portal] --> D
```

The order service has two independent destinations for one business change. The database acknowledges a transaction. The broker independently acknowledges a publication. The service uses a retry policy around the broker call, but the retry state lives in the application process.

A routine deployment replaces several instances while the order traffic is high. A process can disappear after the database has committed and before the first publication attempt is recorded. No broker exception is necessary. The code never reaches the broker.

### What consistency should mean here

The customer can tolerate a short gap between the order confirmation and the warehouse receiving a pick instruction. Shipping cannot afford to miss the order indefinitely. The merchant also cannot allow every replay of an event to create another parcel.

The team writes down three separate obligations.

1. Every committed transition that requires publication leaves durable evidence of that obligation.
2. Every eligible, deliverable obligation eventually reaches its required consumers or becomes an explicitly owned exception.
3. Repeated delivery cannot create another copy of the same fulfillment effect.

A transactional outbox directly addresses the first obligation. The other two require relay operations, consumer design and reconciliation.

## 2. Why every individual dashboard was green

| Time (UTC) | Observation | Scope of the evidence |
|---|---|---|
| 11:42:09.200 | O-721 changes from approved to confirmed | Order database |
| 11:42:09.209 | Request handler records commit success | Application log |
| 11:42:09.212 | Instance exits during deployment | Runtime |
| 11:42:12.000 | Customer reloads the order page | Confirmed status visible |
| 12:00:00 | Shipping reports no backlog | All visible messages consumed |
| 15:55:00 | Dispatch reconciliation compares identities | O-721 missing from shipping |
| 16:00:00 | Courier cutoff approaches | Incident escalates |

The broker cannot track a publication it never received. The consumer cannot process an order it never learned about. The customer portal tells the truth about the order database while implying a delivery promise that the logistics workflow has never seen.

### Two failure windows

```mermaid
sequenceDiagram
    participant O as Order service
    participant D as Database
    participant B as Broker
    O->>D: Commit O-721
    D-->>O: Success
    Note over O: Crash before publish
    O->>D: Commit O-722
    D-->>O: Success
    O->>B: Publish O-722
    B--xO: Acknowledgement lost
    O->>B: Publish O-722 again
```

O-721 has a missing event. O-722 can have two deliveries. A system that repairs only missing messages can create duplicate shipments for the second group.

Publishing before the database commit simply moves the failure window. A consumer could create a shipping label for an order whose transaction later rolls back. A broker transaction that protects broker records cannot automatically include an unrelated PostgreSQL transaction.

## 3. Reconstruct the expected population

### Step 1 — Establish eligibility at a shared cutoff

Start with the source of truth for the business transition. The sample store maintains an order history with the order version, fulfillment allocation and time of each change. It also has a cancellation history. Prepare an as-of view of confirmed allocations that still require dispatch at the agreed cutoff.

Exclude digital products, cancelled quantities, future-dated orders and allocations already moved to a different warehouse. A courier capacity of 700 does not establish that 700 parcels were due.

For this incident, the eligible source view has 680 allocation identities. The dispatch list has 638 lines. Looking only at the difference suggests 42 missing allocations. Two lines are duplicate labels for existing allocations and four refer to orders cancelled before the cutoff. The list contains 632 distinct eligible allocations. The actual missing count is 48.

### Step 2 — Join identities across systems

Land authorized extracts in an isolated reconciliation workspace. Record the high-water mark of each source, extraction time and any delayed replication. The following examples assume a single row per eligible allocation and a complete list of active labels.

```sql
SELECT e.merchant_id, e.order_id, e.allocation_id,
       e.order_version, e.warehouse_id
FROM eligible_allocations AS e
WHERE NOT EXISTS (
    SELECT 1 FROM active_labels AS a
    WHERE a.merchant_id = e.merchant_id
      AND a.allocation_id = e.allocation_id
);
```

A reverse anti-join finds labels for allocations outside the eligible population. A separate grouping reveals multiple labels for one allocation.

```sql
SELECT merchant_id, allocation_id, count(*) AS labels
FROM active_labels
GROUP BY merchant_id, allocation_id
HAVING count(*) > 1;
```

An allocation can support multiple parcels if the shipping contract permits it. In that case the business key must include the parcel slot. A partial shipment should not be mistaken for an unauthorized duplicate.

### Step 3 — Trace the last known boundary

For each of the 48 missing allocations, search the source history, producer logs, retained broker data, consumer receipt table and shipping database. The findings below illustrate why a blanket replay is unsafe.

| Last reliable evidence | Allocations | Recovery owner |
|---|---:|---|
| Committed transition with no publication record | 31 | Order team |
| Event exists but consumer rejected its schema | 9 | Consumer team |
| Consumer accepted event but label generation is pending | 6 | Shipping team |
| Contradictory evidence | 2 | Joint investigation |

A broker search returning no event may reflect retention or an incorrect search key. For O-721 the source transition and process termination bracket the unrecorded dispatch. The matching pattern across replacement instances supports the diagnosis. The remaining cases still need individual evidence.

### Step 4 — Preserve the original meaning

A current order row can differ from its confirmed state. An address may have changed. A line may have been cancelled. If a historical event must be reconstructed, use an immutable transition record and an approved schema. Avoid presenting today’s state as if it were the original event.

Where exact historical reconstruction is impossible, a deliberate state-reconciliation command can be safer. Its contract asks shipping to reconcile a specific allocation against current authorized state. That differs from pretending to replay a historical sale.

## 4. Recover the courier run

The incident lead temporarily holds label printing for disputed allocations. Already verified orders continue through dispatch. The team checks whether any supposedly missing labels have reached an external carrier API. A carrier can accept a request before the local shipping service stores the returned label.

### Divide the recovery work

For the 31 missing publications, the order team prepares an approved manifest containing merchant, allocation, source transition, event identity and expected action. It validates consumer duplicate protection and replays a small sample. The warehouse confirms a single new label per eligible allocation.

For the nine schema failures, the consumer team restores compatibility and reprocesses the preserved original records. Reconstructing a second event would lose the original event identity and complicate deduplication.

For the six pending labels, shipping resumes its own durable work. Republishing the order event would send the same work through the entire pipeline again. The last two conflicts remain on hold with an owner and a customer communication deadline.

### Keep the repair observable

Track the number of new labels, already-completed allocations, rejected commands and unresolved exceptions. Recalculate the eligible set if a cancellation arrives during recovery. Separate a repair’s own incident ID from the original allocation identity so every audit record describes both the reason and the intended effect.

The incident can end only after each eligible allocation has an accepted fulfillment path or an explicit exception. A zero-lag broker and an empty replay file cannot provide that proof.

## 5. Save the obligation beside the order

The order service introduces a transactional outbox. A database transaction that confirms an order also inserts an immutable event row. If either statement fails, the transaction rolls back. A separate relay publishes committed events.

```mermaid
flowchart TD
    A[Order command] --> T[One local transaction]
    T --> O[(Order and transition history)]
    T --> X[(Outbox)]
    X --> R[Relay]
    R --> B[Broker]
    B --> C[Shipping consumer]
    C --> U[One shipping transaction]
    U --> I[(Processed event IDs)]
    U --> S[(Fulfillment instructions)]
```

### Store the event once

This illustrative PostgreSQL schema gives each transition an immutable ID. The store publishes one event of a given type for each order version. A different event model may require a sequence within the version.

```sql
CREATE TABLE order_outbox (
    event_id uuid PRIMARY KEY,
    merchant_id bigint NOT NULL,
    order_id bigint NOT NULL,
    order_version bigint NOT NULL,
    event_type text NOT NULL,
    schema_version integer NOT NULL,
    payload jsonb NOT NULL,
    created_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    published_at timestamptz,
    lease_until timestamptz,
    claim_token uuid,
    UNIQUE (merchant_id, order_id, order_version, event_type)
);

CREATE INDEX order_outbox_pending
ON order_outbox (created_at, event_id)
WHERE published_at IS NULL;
```

The application supplies a stable event ID. The event carries the allocation the consumer needs, an explicit schema version and the aggregate version used for ordering. The following example assumes a single allocation per order and uses a conditional transition.

```sql
WITH changed AS (
    UPDATE orders
    SET state = 'confirmed', version = version + 1
    WHERE merchant_id = $1 AND order_id = $2
      AND state = 'approved' AND version = $3
    RETURNING merchant_id, order_id, version, allocation_id
)
INSERT INTO order_outbox
    (event_id, merchant_id, order_id, order_version,
     event_type, schema_version, payload)
SELECT $4, merchant_id, order_id, version, 'OrderConfirmed', 1,
       jsonb_build_object('allocation_id', allocation_id)
FROM changed
RETURNING event_id;
```

If no transition is eligible, no event is inserted. The caller must resolve whether the command already succeeded, the version is stale or a business precondition failed. If the event insertion violates a constraint, the order update in this statement is rolled back.

Keep sensitive data out of the payload unless downstream consumers genuinely need it. An immutable event copied to several systems has a much larger retention footprint than a reference to an authorized resource.

## 6. Publish without losing track of a crash

A polling worker can claim a bounded batch in a short transaction. It records a lease and claim token, commits, publishes outside the transaction and marks each confirmed publication afterward.

```sql
WITH batch AS (
    SELECT event_id
    FROM order_outbox
    WHERE published_at IS NULL
      AND (lease_until IS NULL OR lease_until < clock_timestamp())
    ORDER BY created_at, event_id
    LIMIT 50
    FOR UPDATE SKIP LOCKED
)
UPDATE order_outbox AS o
SET lease_until = clock_timestamp() + interval '30 seconds',
    claim_token = $1
FROM batch
WHERE o.event_id = batch.event_id
RETURNING o.*;
```

The 30-second lease is an example. Size the batch against measured dispatch latency and define what happens when a worker stalls. The final update includes both the event ID and the current claim token so a worker with an expired claim cannot mark a newer worker’s assignment complete.

An expired lease does not stop a paused process from eventually sending its old message. The broker may already have received a publication whose acknowledgement disappeared. The relay must preserve the original event ID across every retry.

```mermaid
flowchart TD
    A[Outbox committed] --> B[Claim event]
    B --> C[Send with original event ID]
    C --> D{Broker acknowledgement recorded?}
    D -->|No| E[Lease expires or retry scheduled]
    E --> B
    D -->|Yes| F[Mark published under claim token]
    F --> G[Retain evidence for reconciliation]
```

Ordering the claim query does not guarantee the order of publication. Worker A can pause on version 7 while worker B sends version 8. Use an appropriate ownership or sequencing strategy for each aggregate, partition events by the required business key and have consumers detect gaps. A consumer of a complete snapshot can sometimes replace an older snapshot. A consumer of financial deltas generally needs every missing transition.

### When to use change data capture

Change data capture (CDC) can read committed changes through a database log and publish the outbox inserts without an application polling loop. PostgreSQL logical decoding exposes changes through a replication slot. A connector tracks progress and maps the outbox record to the broker’s envelope.

| Concern | Polling relay | Log-based relay |
|---|---|---|
| Source load | Repeated indexed claims and status updates | Decoding, replication traffic and retained WAL |
| Recovery cursor | Pending records and leases | Connector offsets and slot progress |
| Operational failure | Stuck leases or long scans | Stalled connector, missing slot or WAL pressure |
| Duplicate publication | Possible after a lost acknowledgement | Possible after restart or replay |
| Schema contract | Explicit outbox event | Explicit outbox event or raw table change |

A dedicated outbox describes a business transition. Raw CDC on an orders table may expose several updates that together form one customer action. A change to an internal housekeeping column should rarely trigger an invoice. If the connector consumes the outbox, filter out maintenance updates and deletions according to its contract.

Monitor slot retention and disk headroom. A disconnected connector can make the source retain WAL until a configured limit or operational intervention changes the situation. If required history becomes unavailable, recovery may require a controlled resnapshot and consumer reconciliation.

## 7. Protect the consumer’s own boundary

Shipping stores a receipt for the event in the same local transaction as the pick instruction. The receipt is scoped to the consumer so invoicing can process the same event independently. A uniqueness constraint on the allocation protects the business effect even when a faulty producer emits a second event ID.

Acknowledge the delivery only after the transaction commits. If the process dies before acknowledgement, redelivery finds the receipt and returns the existing outcome. A receipt written in an earlier transaction could suppress work that never happened.

An external carrier request adds another boundary. A shipping database can atomically record its intention to create a label. The carrier needs a stable reference, duplicate protection or an authoritative lookup. The lesson from Chapter 6 applies again one service downstream.

## 8. Hands-on lab A — Interrupt the producer at every boundary

Save this as `outbox_crash.py` and run it with Python 3. Each run starts with a private SQLite database. The broker is an in-memory list. A raised exception represents an interrupted application step. The program leaves committed database state intact between the interrupted step and simulated recovery.

```python
import sqlite3

class Crash(Exception):
    pass

def run(use_outbox, point):
    db = sqlite3.connect(":memory:")
    db.executescript("""
        CREATE TABLE orders (id TEXT PRIMARY KEY);
        CREATE TABLE outbox (id TEXT PRIMARY KEY, sent INTEGER);
    """)
    broker = []

    def relay(interrupt):
        for (event,) in db.execute("SELECT id FROM outbox WHERE sent=0").fetchall():
            broker.append(event)
            if interrupt:
                raise Crash()
            with db:
                db.execute("UPDATE outbox SET sent=1 WHERE id=?", (event,))

    try:
        with db:
            db.execute("INSERT INTO orders VALUES ('O-721')")
            if point == "inside":
                raise Crash()
            if use_outbox:
                db.execute("INSERT INTO outbox VALUES ('E-721',0)")
        if point == "after_commit":
            raise Crash()
        if use_outbox:
            relay(point == "after_send")
        else:
            broker.append("E-721")
    except Crash:
        pass

    if use_outbox:
        relay(False)
    count = db.execute("SELECT count(*) FROM orders").fetchone()[0]
    db.close()
    print(use_outbox, point, count, broker)
    return count, broker

assert run(False, "after_commit") == (1, [])
assert run(True, "inside") == (0, [])
assert run(True, "after_commit") == (1, ["E-721"])
assert run(True, "after_send") == (1, ["E-721", "E-721"])
print("PASS")
```

The first run reconstructs O-721. The second proves that an interrupted local transaction leaves neither an order nor a publication. The third recovers a committed obligation. The last run is deliberately surprising. The outbox works correctly and the broker receives the same event twice.

## 9. Hands-on lab B — Interrupt the shipping consumer

Save the next program as `shipping_inbox.py`. The first delivery fails after the receipt insert but before the label instruction commits. The second succeeds. The third repeats the same delivery. The fourth uses a different event ID for the same allocation.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE inbox (event TEXT PRIMARY KEY);
CREATE TABLE picks (allocation TEXT PRIMARY KEY, sku TEXT NOT NULL);
""")

def consume(event, allocation, sku, interrupt=False):
    with db:
        fresh = db.execute(
            "INSERT INTO inbox VALUES (?) ON CONFLICT DO NOTHING", (event,)
        ).rowcount
        if not fresh:
            return "redelivery"
        if interrupt:
            raise RuntimeError("worker interrupted")
        created = db.execute(
            "INSERT INTO picks VALUES (?,?) ON CONFLICT DO NOTHING",
            (allocation, sku)
        ).rowcount
        existing = db.execute(
            "SELECT sku FROM picks WHERE allocation=?", (allocation,)
        ).fetchone()
        if existing != (sku,):
            raise ValueError("conflicting allocation")
        return "created" if created else "existing"

try:
    consume("E-721", "A-1", "shoe", True)
except RuntimeError:
    pass
assert db.execute("SELECT count(*) FROM inbox").fetchone()[0] == 0
assert consume("E-721", "A-1", "shoe") == "created"
assert consume("E-721", "A-1", "shoe") == "redelivery"
assert consume("E-999", "A-1", "shoe") == "existing"
try:
    consume("E-1000", "A-1", "bag")
except ValueError:
    pass
else:
    raise AssertionError("payload conflict accepted")
assert db.execute("SELECT count(*) FROM inbox").fetchone()[0] == 2
assert db.execute("SELECT * FROM picks").fetchall() == [("A-1", "shoe")]
db.close()
print("PASS")
```

The inbox recognizes repeated delivery. The allocation key protects against a distinct event describing an already completed business effect. The lab assumes immutable event IDs. In a production inbox, store an event fingerprint so a reused ID with different content raises an exception.

### Try three variations

1. Commit the inbox record before raising the simulated crash. Observe how a redelivery can lose the pick instruction permanently.
2. Remove the allocation uniqueness rule while preserving event deduplication. Send two event IDs for the same allocation. Count the resulting obligations.
3. Create order versions 7 and 8 and make the relay publish 8 first. Decide whether the consumer should wait, fetch a snapshot or reconstruct the missing transition.

## 10. Five interview questions and model answers

### 1. Consumer lag is zero. How could shipping still be missing an order?

Lag measures progress against records visible in the broker. An order committed without a corresponding publication never enters that population. I would compare eligible source transitions with downstream business effects.

### 2. Why does a transactional outbox still produce duplicates?

The broker can accept the message before the relay records its acknowledgement. Another attempt then republishes the same event. I would keep its identity stable and commit the consumer receipt and local effect together.

### 3. Would CDC remove the need for an outbox?

CDC can transport committed changes. An explicit outbox still helps when consumers need a stable business event independent of the source table layout. I would choose the event contract first and the delivery mechanism second.

### 4. How do you recover an old event when the order has since changed?

I would retrieve the original transition and verify whether its intended effect remains valid. If history is insufficient, I would issue a reviewed reconciliation command against current authoritative state. I would avoid fabricating an old payload from current fields.

### 5. Can two polling workers preserve ordering by sorting on creation time?

A claim order does not control completion order. I would coordinate per aggregate, preserve a sequence number and detect gaps at the consumer. The appropriate recovery depends on whether each message is a complete snapshot or an indispensable delta.

## 11. Closing the incident

The warehouse prints a label for O-721 after verifying that the carrier has no existing shipment. The merchant receives a list of every unresolved allocation with an owner and a delivery commitment.

The new dashboard compares eligible orders with recorded fulfillment outcomes. Beside it, a smaller chart still shows consumer lag. Both are useful. Only one can tell the supervisor how many parcels should be waiting on the loading dock.

**Next chapter — One Microservice Brought Down the Entire Platform.** The order is present everywhere it belongs. A service added to make checkout more helpful starts delaying every customer.

## Technical references

- [AWS Prescriptive Guidance — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [PostgreSQL 17 — Logical decoding and replication slots](https://www.postgresql.org/docs/17/logicaldecoding-explanation.html)
- [PostgreSQL 17 — Row locking](https://www.postgresql.org/docs/17/explicit-locking.html)
- [PostgreSQL 17 — INSERT and conflict handling](https://www.postgresql.org/docs/17/sql-insert.html)
- [PostgreSQL 17 — Monitoring database and replication activity](https://www.postgresql.org/docs/17/monitoring-stats.html)
