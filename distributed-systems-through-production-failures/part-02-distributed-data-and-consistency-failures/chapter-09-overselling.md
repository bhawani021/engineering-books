# Chapter 9 — Two Customers Purchased the Last Available Product

*Distributed Systems Through Production Failures · Part 2 — Distributed Data and Consistency Failures*  
**Bhawani Shanker**

A shop has one pair of size-eight shoes left in its Bengaluru warehouse. At 20:00:00, two shoppers press **Buy now**. At 20:00:01, each receives a confirmed order and a delivery date.

The warehouse dashboard shows zero stock. The database constraint that prevents negative inventory has never fired. Both orders carry different customer IDs, different request IDs and different payment references. Neither shopper retried.

At 20:03, a picker scans the shelf and finds one box for two shipping labels.

This fictional incident follows one unit of stock from a product page to a warehouse. The team first suspects a stale cache. Both customers actually read the correct number from the primary database. The race begins after the reads.

## 1. What exactly did checkout promise?

A store records inventory by warehouse and stock-keeping unit (SKU). Shoppers can view the approximate quantity on a product page. At checkout, the store promises a unit to an order and sends a fulfillment instruction. The warehouse handles the physical shipment later.

```mermaid
flowchart TD
    A[Shopper A] --> X[Checkout instance 1]
    B[Shopper B] --> Y[Checkout instance 2]
    X --> I[(Inventory primary)]
    Y --> I
    X --> O[(Orders)]
    Y --> O
    O --> F[Fulfillment worker]
    F --> W[Warehouse]
```

The diagram separates inventory and orders by responsibility. In this incident they are tables in one PostgreSQL database. The team can choose a single local transaction for the critical transition. The payment processor and warehouse sit outside that transaction.

The existing code reads the quantity, subtracts one in application memory and writes the resulting value. It runs both statements inside a transaction at PostgreSQL’s default Read Committed isolation level. A database check rejects values below zero.

### Define the invariant

Let the warehouse start with one sellable unit and receive no further stock during the example. Every unit must belong to exactly one category.

| Category | Meaning |
|---|---|
| Available | Can be reserved for a new customer |
| Held | Temporarily assigned while payment is pending |
| Committed | Promised to a paid order awaiting shipment |
| Shipped | Already dispatched during the accounting interval |

At any instant in this simplified interval, available plus held plus committed plus shipped must equal one. A release moves a held unit back to available. Shipment moves a committed unit to shipped. A business that tracks on-hand units separately would exclude shipped stock from that on-hand total.

The existing database checks only that available stock remains nonnegative. It cannot detect a second promise attached to the same physical unit.

## 2. Reproduce the failure one statement at a time

The engineers recover the following sequence from request traces and transaction logs. The example uses abbreviated identifiers.

| Time (UTC) | Checkout A | Checkout B |
|---|---|---|
| 20:00:00.010 | Begins transaction | |
| 20:00:00.012 | | Begins transaction |
| 20:00:00.018 | Reads available = 1 | |
| 20:00:00.020 | | Reads available = 1 |
| 20:00:00.025 | Writes available = 0 | |
| 20:00:00.027 | | Attempts to write available = 0 and waits |
| 20:00:00.034 | Inserts confirmed order A and commits | |
| 20:00:00.035 | | Acquires row lock and writes available = 0 |
| 20:00:00.041 | | Inserts confirmed order B and commits |

Both transactions are internally complete. Each writes a legal quantity. The second transaction overwrites the first with the same absolute value.

```mermaid
sequenceDiagram
    participant A as Checkout A
    participant D as Inventory
    participant B as Checkout B
    A->>D: Read stock
    D-->>A: 1
    B->>D: Read stock
    D-->>B: 1
    A->>D: Set stock to 0
    B->>D: Set stock to 0
    Note over B: Wait for A
    A->>D: Confirm A and commit
    D-->>B: UPDATE 1
    B->>D: Confirm B and commit
```

### Why the database lock did not save the order

The application executed a statement of this shape.

```sql
UPDATE inventory
SET available = $3
WHERE warehouse_id = $1 AND sku = $2;
```

The value of `$3` was already zero in both requests. PostgreSQL serialized the writes to the row. Once A committed, the row still matched B’s warehouse and SKU. B could legally update it to zero again.

The row count of one meant that the warehouse record matched the condition. The statement never asked whether a unit remained. The application interpreted the database response as permission to fulfill the order.

Under Read Committed, an ordinary earlier SELECT does not reserve the result for later use. Placing BEGIN and COMMIT around a flawed decision protects the atomicity of each order’s writes while leaving the decision exposed to a competing transaction.

### Why a primary read still failed

Imagine a perfectly current inventory service that returns one unit to both shoppers just before either purchase. Both responses are accurate. If the store treats each response as a reservation, it can still oversell.

A product page describes what was available at a moment in time. A successful reservation must change what the next buyer can obtain. That change needs an authoritative decision point shared by every channel selling the same physical stock.

## 3. Investigate beyond the stock counter

### Step 1 — Count obligations

The warehouse has two open order lines for one SKU. Identify the location and fulfillment state of each. A shipment may have moved between warehouses. A refunded order may still have an outstanding pick instruction. Check the actual reservation or fulfillment status before counting active obligations.

Suppose the store maintains an independently reconciled stock snapshot and an order-line projection. This query compares promises with current physical sellable stock that has yet to leave the warehouse. The projection represents each committed line once.

```sql
WITH promised AS (
    SELECT warehouse_id, sku, sum(quantity) AS units
    FROM order_lines
    WHERE fulfillment_state IN ('confirmed','picking','packed')
    GROUP BY warehouse_id, sku
)
SELECT p.warehouse_id, p.sku, p.units AS promised_units,
       s.sellable_on_hand,
       p.units - s.sellable_on_hand AS shortage
FROM promised AS p
JOIN warehouse_snapshot AS s USING (warehouse_id, sku)
WHERE p.units > s.sellable_on_hand;
```

Compare a consistent cutoff. A pick recorded before the snapshot and a shipping update applied afterward can create a transient mismatch. Report missing snapshot rows separately because the inner join omits them. Include active unpaid holds when evaluating whether further sales are safe.

### Step 2 — Find the common selling boundary

The same SKU is sold through a mobile app, a website and a store counter. Ask which process can decrement, reset or reconstruct availability. A warehouse import that overwrites available stock from an earlier snapshot can undo a correct reservation.

The team checks three alternatives.

| Hypothesis | Evidence to look for | Finding |
|---|---|---|
| Stale product-page cache | Checkout accepts a cached count without revalidation | Checkout queried the owner directly |
| Duplicate checkout request | Same customer, operation and order submitted twice | Two distinct authorized orders |
| Lost inventory update | Both read one, write zero and confirm | Matches statement traces and final stock |

A distributed lock in one application instance cannot coordinate a second instance unless both share the same lock authority. An in-memory mutex would make a single-process load test look safe while other replicas continued to oversell.

### Step 3 — Measure financial exposure

Assume 40 warehouse and SKU combinations show shortages totaling 63 units. Twenty orders can be fulfilled from another location. Nine have unsettled authorizations. The remaining orders may have captured payments.

Units and orders are different measures. One order can contain several missing units, and another can contain one missing item plus three available items. Reconcile each line, its payment allocation and shipping promise before issuing refunds or changing delivery dates.

## 4. Recover without promising the same box again

Freeze new reservations for the affected location and SKU, including store-counter sales and warehouse imports. Keep unrelated stock available. Hold pick commands for disputed order lines and record all commands that have already reached the warehouse.

### Allocate the physical unit

Operations uses the merchant’s published allocation policy, such as the earliest successfully committed reservation. The team verifies the order IDs and authoritative ordering evidence. A browser timestamp alone is inappropriate when clocks differ or requests were queued.

If another warehouse can satisfy the second order, first reserve the replacement unit there. A second location showing one unit on a dashboard offers no stronger guarantee than the original location did.

Where the store cannot fulfill the order, determine whether a payment was merely authorized or already captured. Cancel or refund through an approved operation with its own durable identity. Notify the customer of the actual disposition and preserve the original audit trail.

### Restore the baseline

Reconcile physical on-hand stock, active holds, committed lines and pending stock changes at a defined cutoff. Apply a reviewed inventory adjustment rather than deleting order history. Capture the warehouse and SKU, old quantity, corrected quantity, evidence and approval.

Verify that an old scheduled import cannot reload the faulty value. Resume reservations behind a small traffic allowance and compare the rate of successful claims with physical supply and fulfillment acknowledgements.

## 5. Make availability part of the write

For a single inventory row, PostgreSQL can evaluate the condition and mutation in the same UPDATE.

```sql
UPDATE inventory
SET available = available - $3
WHERE warehouse_id = $1
  AND sku = $2
  AND $3 > 0
  AND available >= $3
RETURNING available;
```

A requests one unit and changes the quantity from one to zero. B waits for the same row. Under Read Committed, after A commits, PostgreSQL rechecks the condition against the updated row. The available quantity no longer satisfies the predicate. B receives zero rows.

A zero-row result means no reservation was granted by that statement. The row might be missing, the requested quantity might be invalid or the warehouse might have no stock. Return an appropriate business response. Do not interpret a successful SQL execution with no eligible row as a successful reservation.

### Couple the claim to an identity

A conditional decrement protects stock. It does not distinguish two network attempts for the same reservation when five units remain. The store also needs a unique reservation key for each approved order line.

```sql
CREATE TABLE reservations (
    merchant_id bigint NOT NULL,
    reservation_id text NOT NULL,
    order_id text NOT NULL,
    line_id text NOT NULL,
    warehouse_id bigint NOT NULL,
    sku text NOT NULL,
    quantity integer NOT NULL CHECK (quantity > 0),
    state text NOT NULL CHECK
        (state IN ('held','committed','released','shipped')),
    expires_at timestamptz NOT NULL,
    PRIMARY KEY (merchant_id, reservation_id),
    UNIQUE (merchant_id, order_id, line_id)
);
```

The example allocates each line to one warehouse. A split line needs an allocation identity of its own. Include the merchant in the stock key too if warehouse identifiers are tenant-local.

The service validates the request and attempts to insert the reservation in a local transaction. Only the new claimant executes the conditional decrement. If the decrement returns zero rows it rolls back the transaction, including the reservation. A duplicate request reads the original record and compares all immutable fields before returning its outcome.

Store the fulfillment or payment instruction in the same transaction when appropriate. Call external systems after commit. A database transaction held open while the shopper completes a challenge can monopolize an inventory row for minutes.

```mermaid
flowchart TD
    A[Authorized checkout line] --> B{New reservation identity?}
    B -->|No| C[Verify and return existing state]
    B -->|Yes| D{Conditional decrement succeeded?}
    D -->|No| E[Roll back and report unavailable]
    D -->|Yes| F[Save hold and payment instruction]
    F --> G[Commit]
    G --> H[Dispatch payment outside transaction]
```

### Alternative concurrency controls

| Technique | Good fit | Important limitation |
|---|---|---|
| Conditional decrement | One authoritative stock row and a simple predicate | A hot row can still build a queue |
| SELECT FOR UPDATE | Several checks need the locked current row | Hold time and acquisition order affect throughput |
| Version comparison | An earlier decision depends on several fields remaining unchanged | A conflict requires reloading and reconsidering the decision |
| Serializable transaction | A rule spans several rows or predicates | The whole transaction may need a retry |
| Preallocated stock quotas | Regions need independent local sales | Unsold quota in one region can strand capacity elsewhere |

For a multi-item order, acquire resources in a common order, check every requested line and roll back all changes if the product promises all-or-nothing fulfillment. The deadlock in Chapter 4 can reappear when two baskets list the same products in opposite order.

## 6. Handle the second race at expiration

A hold expires after ten minutes. The payment provider confirms payment while an expiration worker tries to release the unit. The same original mistake can reappear if both handlers read `held` and then act independently.

```mermaid
stateDiagram-v2
    [*] --> Held: Conditional stock claim
    Held --> Committed: Payment accepted under policy
    Held --> Released: Expiration or cancellation
    Committed --> Shipped: Dispatch confirmed
    Released --> [*]
    Shipped --> [*]
```

Define an explicit cutoff policy. In this example the payment handler must win a transition while the hold is still eligible according to the database clock. A late payment that reaches an already released hold goes to a separate recovery flow.

A release can restore stock only if it wins the state change.

```sql
WITH released AS (
    UPDATE reservations
    SET state = 'released'
    WHERE merchant_id = $1
      AND reservation_id = $2
      AND state = 'held'
      AND expires_at <= clock_timestamp()
    RETURNING warehouse_id, sku, quantity
)
UPDATE inventory AS i
SET available = i.available + r.quantity
FROM released AS r
WHERE i.warehouse_id = r.warehouse_id AND i.sku = r.sku
RETURNING i.available;
```

This statement assumes a unique inventory row and a guaranteed parent relationship. Enforce that relationship with a foreign key or verify the transition and inventory update together in an explicit transaction and roll back on a missing parent. A zero-row outer result alone cannot distinguish an ineligible hold from a missing inventory record.

A payment callback similarly changes only an eligible held reservation to committed. If the callback arrives after release, it cannot simply revive the order. Another shopper might already own the unit. Attempt a new authorized allocation or reconcile the payment for reversal under the merchant policy.

The expiration worker may run late. Decide whether the business honors the payment provider’s event time or the database transition time. If provider event time controls the promise, design a grace interval and a process for late evidence. The state transition still needs one authority.

## 7. Hands-on lab A — Explore every read and write ordering

Save the following program as `oversell.py` and run it with Python 3. A schedule contains a read and an attempted purchase for each shopper. Each read must precede its own purchase. The program enumerates every valid ordering once.

```python
from itertools import permutations

def valid(schedule):
    return all(schedule.index(name + "r") < schedule.index(name + "w")
               for name in "AB")

def simulate(schedule, conditional):
    stock = 1
    seen = {}
    confirmed = []
    for name, step in schedule:
        if step == "r":
            seen[name] = stock
        elif conditional:
            if stock >= 1:
                stock -= 1
                confirmed.append(name)
        elif seen[name] >= 1:
            stock = seen[name] - 1
            confirmed.append(name)
        assert stock >= 0
    return stock, confirmed

schedules = [s for s in permutations(("Ar", "Aw", "Br", "Bw")) if valid(s)]
failures = 0
for schedule in schedules:
    unsafe = simulate(schedule, False)
    safe = simulate(schedule, True)
    print(schedule, unsafe, safe)
    failures += len(unsafe[1]) > 1
    assert safe[0] + len(safe[1]) == 1
assert len(schedules) == 6 and failures == 4
print("PASS")
```

Four schedules permit both shoppers to read one before either writes. Every unsafe execution keeps stock at or above zero. The invariant that catches the incident compares the remaining quantity with the number of promises.

The ratio four out of six is a count of possible schedules in this model. Real traffic does not sample them uniformly. A production failure rate depends on the interval between read and write and the frequency with which competing requests target the same item.

## 8. Hands-on lab B — Exercise a hold and a late payment

The second lab uses a private SQLite database. It executes two possible orderings of payment and release at a point where either handler is eligible under a simplified first-winner policy. It tests atomic state changes and duplicate deliveries. It does not reproduce PostgreSQL’s concurrent row locking or the production time cutoff.

Save it as `reservation_state.py` and run with Python 3.

```python
import sqlite3

def run(events):
    db = sqlite3.connect(":memory:")
    db.executescript("""
        CREATE TABLE stock (sku TEXT PRIMARY KEY, available INTEGER CHECK(available >= 0));
        CREATE TABLE holds (id TEXT PRIMARY KEY, state TEXT);
        INSERT INTO stock VALUES ('shoe', 0);
        INSERT INTO holds VALUES ('H1', 'held');
    """)
    exceptions = set()
    for event in events:
        with db:
            desired = "committed" if event == "paid" else "released"
            changed = db.execute(
                "UPDATE holds SET state=? WHERE id='H1' AND state='held'",
                (desired,)
            ).rowcount
            state = db.execute("SELECT state FROM holds").fetchone()[0]
            if event == "expire" and changed:
                assert db.execute(
                    "UPDATE stock SET available=available+1 WHERE sku='shoe'"
                ).rowcount == 1
            if event == "paid" and state == "released":
                exceptions.add("review-payment-H1")
        available = db.execute("SELECT available FROM stock").fetchone()[0]
        assert available + int(state in ("held", "committed")) == 1
    db.close()
    return state, available, exceptions

paid = run(["paid", "expire", "expire", "paid"])
late = run(["expire", "paid", "paid", "expire"])
assert paid == ("committed", 0, set())
assert late == ("released", 1, {"review-payment-H1"})
print(paid, late)
print("PASS")
```

In the first run the expiration worker never returns a unit because it cannot transition the committed hold. In the second run two payment notifications produce a single logical exception. A production service would persist that exception with the operation ID and financial evidence.

### Try three variations

1. Start the first model with three units and let both shoppers ask for two. Update the invariant to count quantities. A check for positive stock alone should now fail.
2. Add a second delivery for shopper A while stock remains available. Introduce a reservation identity and verify that a retry consumes no additional stock.
3. After release, transfer the unit to a new hold H2 before delivering H1’s payment. Confirm that H1 stays released, H2 remains valid and only H1’s payment enters review.

## 9. Release criteria and operational checks

The store runs a burst against a single SKU with ten available units. It submits 1,000 distinct valid requests plus repeated deliveries of the successful ones. With no replenishment or expiration during the test, at most ten different units can be promised.

Check the number of committed reservation identities, the corresponding inventory movement, duplicate payment attempts and the warehouse’s accepted pick instructions. High throughput with only nine successful reservations might indicate a leaked hold or a timeout. Excessive retries can turn one hot product into a platform-wide bottleneck.

For high-demand launches, restrict admission before work reaches the row. A queue or reservation token can regulate fairness and capacity. The authoritative stock transition still decides whether the promise is valid.

## 10. Five interview questions and model answers

### 1. Both buyers read from the primary. Why did overselling occur?

Both reads were correct when they ran. The transaction later wrote a calculated value without verifying current eligibility. I would place the availability check and decrement in one authoritative mutation.

### 2. Why did the nonnegative constraint fail to catch the problem?

Both writers stored zero. The violated rule concerned the relationship between available stock and confirmed obligations. I would check the conservation of units and reconcile active reservations against physical supply.

### 3. Would you use a distributed lock for the last item?

If one database owns the unit, I would first use its conditional update or row lock. An external lock introduces ownership, expiry and stale-holder problems. Every sales channel still has to respect the same authority.

### 4. What if the payment succeeds one second after the reservation expires?

I would check the durable reservation state and the agreed cutoff rule. If the unit has been released, I would obtain a new allocation or arrange an approved payment reversal. A callback cannot reclaim another customer’s reservation.

### 5. How would you handle a basket with twenty products?

I would define whether partial fulfillment is allowed. For a single transactional owner, I would acquire the required stock rows in a consistent order and commit only eligible allocations. Across owners I would use explicit holds, expiry and a coordinated release process.

## 11. Closing the incident

The warehouse allocates the original box once. The second shopper receives a confirmed alternative from another location. The next load test verifies both the stock quantity and the number of distinct promises issued.

The error was easy to miss because the final stock count looked exactly right. The extra unit existed only in what the store had promised its customers.

**Next chapter — Data Became Inconsistent Across Microservices.** The store reserves stock correctly and commits the order. A shipping service never hears about it.

## Technical references

- [PostgreSQL 17 — Read Committed updates and serialization](https://www.postgresql.org/docs/17/transaction-iso.html)
- [PostgreSQL 17 — Row locking and deadlock prevention](https://www.postgresql.org/docs/17/explicit-locking.html)
- [PostgreSQL 17 — Unique conflicts and INSERT](https://www.postgresql.org/docs/17/sql-insert.html)
- [AWS Prescriptive Guidance — Coordinating local transactions with a saga](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)
