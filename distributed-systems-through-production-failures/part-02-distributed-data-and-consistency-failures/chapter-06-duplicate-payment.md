# Chapter 6 — Customer Charged Twice for a Single Payment

*Distributed Systems Through Production Failures · Part 2 — Distributed Data and Consistency Failures*  
**Bhawani Shanker**

A customer buys a ₹1,249 school bag. The checkout page freezes, then displays an order number. The merchant ships one bag. The following week, the customer sends support a statement showing two completed payments of ₹1,249.

The first engineer opens the order service. One order. One invoice. One shipment.

The second engineer opens the payments dashboard. Two successful captures. Two different processor references. Both passed the duplicate-request check.

The incident commander asks for the idempotency keys. They are different too.

This fictional incident begins where Chapter 5 ended, with a missing response. This time every committed database transaction survives. The platform creates two valid instructions for one purchase, and every component executes its instructions correctly.

## 1. What does “the same payment” mean?

A checkout service creates an order and sends a capture command to a queue. A worker calls a payment processor. If the browser times out, the customer can reopen checkout and ask the API for the result. To speed up recovery, a recent release lets that API call the processor directly when it finds no local receipt.

```mermaid
flowchart TD
    C[Customer] --> O[Checkout]
    O --> D[(Orders)]
    O --> Q[Capture queue]
    Q --> W[Payment worker]
    W --> P[Processor]
    C --> R[Retry endpoint]
    R --> P
    W --> L[(Receipts)]
    R --> L
```

Both paths use the same payment library. Immediately before sending a request the library generates a fresh random identifier. The HTTP client retains the identifier across its own transport retries. The system has excellent protection against one narrow failure. If a TCP connection breaks and that particular client retries, the processor sees the same key.

A second process cannot recover the identifier. Neither can the original worker after a crash. The library has given a name to the lifetime of a call.

The merchant has a much longer-lived concept. It has authorized **one full capture for this order**. In this business, a customer may buy another identical bag immediately afterward. Preventing every second payment of ₹1,249 by the same customer would reject legitimate business.

### Choose an identity at each boundary

| Identifier | Example | When it changes |
|---|---|---|
| Order | O-184 | A new purchase |
| Payment operation | CAP-184-1 | A distinct authorized capture |
| HTTP request | req-703 | Every request to the API |
| Message delivery | delivery-93 | Another delivery of a command |
| Processor key | merchant7-CAP-184-1 | A different processor operation within this merchant account |
| Processor reference | ch-891 | Assigned by the processor to the resulting charge |

Our example permits one capture per order. A travel marketplace that captures each hotel night separately needs a different rule. A merchant might authorize two ₹500 partial captures against a ₹1,000 authorization. The amounts and customer match, yet both charges are legitimate. The operation identity must encode which approved part the service is collecting.

An idempotent payment interface makes repeated submissions of the same operation produce the same intended business effect. It may generate a new trace, record another attempt or return a fresher status on each request. The customer still owes for one bag.

## 2. Reconstruct the overlap

The customer’s browser times out after three seconds. The queue worker continues. A processor webhook can take several seconds to arrive. There is no single clock reading at which all participants agree that a charge has completed.

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Checkout API
    participant W as Queue worker
    participant P as Processor
    C->>A: Confirm O-184
    A->>W: Capture O-184
    W->>P: Charge using key K1
    P->>P: Capture ch-891
    P--xW: Response lost
    C->>A: Retry O-184
    A->>A: No receipt found
    A->>P: Charge using key K2
    P-->>A: Capture ch-892
    A-->>C: One order confirmed
```

### Incident timeline

| Time (UTC) | Evidence | Meaning |
|---|---|---|
| 10:11:00.000 | Checkout commits O-184 | One purchase accepted |
| 10:11:00.080 | Worker dispatches under K1 | First processor request |
| 10:11:00.271 | Processor records ch-891 | First capture succeeds |
| 10:11:03.000 | Customer sees timeout | The browser lacks a receipt |
| 10:11:04.200 | Retry path reads an empty receipt table | No local proof of completion |
| 10:11:04.410 | Processor records ch-892 under K2 | A second independent capture succeeds |
| 10:11:06.510 | Callback for ch-891 reaches the merchant | The order already shows paid |
| 16:25:00 | Reconciliation flags two references for one order | Operations starts an investigation |

The callback handler regards a second paid notification for an already-paid order as a harmless duplicate. It records a metric and stops. It never compares the processor references. The order state machine has hidden the evidence that would have exposed the failure within seconds.

### What the customer actually lost

Two authorization holds can temporarily reduce available credit without two settled charges. One settled payment may appear beside a pending authorization. A processor can also send repeated notifications about a single capture.

Support should collect the merchant account, original operation reference and authorized view of the payment status. Reconcile authorization, capture, reversal, refund and settlement separately. Avoid requesting raw card data. Here both references correspond to completed captures for the same single-capture instruction. The customer has paid ₹1,249 too much.

## 3. Investigate from the money back to the request

### Step 1 — Start with independent evidence

The order table contains one row by design. Counting orders will always understate duplicate financial effects. Start with an independently obtained processor export and preserve its cutoff, account, currency and timezone. Make sure that an export of events has been reduced to the appropriate state of each capture before aggregating it.

In this case the operations team has a reviewed snapshot named `processor_captures`. It has one row per processor account and capture reference. Each row maps to a merchant operation using the immutable merchant reference sent on the original request. An unmapped reference goes to a separate exception queue.

```sql
SELECT merchant_id, operation_id, currency,
       count(*) AS capture_count,
       sum(amount_minor) AS captured_minor
FROM processor_captures
WHERE status = 'captured'
  AND operation_id IS NOT NULL
GROUP BY merchant_id, operation_id, currency
HAVING count(*) > 1;
```

This is a candidate list. A charge that has since been refunded still needs to be accounted for, and a refund may live in a separate table. If the provider reports different states, adjust the snapshot definition accordingly. Compare the gross captures with approved amounts, reversals and completed refunds before calculating outstanding exposure.

### Step 2 — Distinguish a repeated event from a repeated charge

```text
order=O-184 operation=CAP-184-1
worker      attempt=1 key_alias=K1 outcome=network_unknown
retry_api   attempt=2 key_alias=K2 processor_ref=ch-892
callback    event=e-77 processor_ref=ch-891 outcome=already_paid
redelivery  event=e-77 processor_ref=ch-891 outcome=already_paid
```

The last two lines describe the same notification. The middle lines identify two processor resources. Deduplicating the callback by event ID prevents repeat processing of e-77. It cannot undo the request already dispatched with K2.

Build a timeline for one order and trace all call sites that can create a charge. Search for scheduled recovery workers, admin consoles, mobile retries, webhook repair jobs and old application versions. A code search limited to the public endpoint would miss the queue worker.

### Step 3 — Measure exposure without double-counting it

Suppose a review finds 120 candidate orders. Twenty involve authorized split captures. Of the remaining 100, each has one extra completed ₹1,249 capture. Fifteen of those extra captures already have confirmed full refunds. Five more have refunds in progress.

Gross duplicate value is ₹124,900. Confirmed refunds total ₹18,735. Outstanding confirmed exposure is ₹106,165, including ₹6,245 still in the refund pipeline. Eighty orders have no refund in progress. An operator who submits 85 new refunds risks duplicating five repairs.

Keep these numbers separate by currency. For partial refunds, reconcile the remaining amount on each original reference. A count of affected orders cannot tell finance how much is left to return.

## 4. Stop further charges and repair existing ones

Disable the direct retry path first. Keep a read-only status endpoint available so customers can see pending orders. Pause automatic replay for operations with uncertain outcomes, and preserve the queue, attempt history and pending callbacks.

A worker that already has a processor request in flight can finish after the feature flag changes. Monitor late completions before declaring the incident contained. The team needs a list of every operation admitted during the affected interval and a disposition for each one.

```mermaid
flowchart TD
    A[Group by authorized operation] --> B{Distinct completed captures}
    B -->|Zero| C[Check pending requests and provider finality]
    B -->|One| D[Link receipt and verify amount]
    B -->|Several| E[Compare with approved capture plan]
    E --> F{Excess amount confirmed?}
    F -->|No| G[Record explanation or escalate]
    F -->|Yes| H[Check previous repairs]
    H --> I[Reverse or refund approved excess]
    I --> J[Verify final processor and ledger states]
```

### Repair the excess effect

For O-184 the merchant confirms ch-891 fulfilled the purchase and ch-892 was excess. Operations checks whether ch-892 can still be voided or requires a refund under the processor’s rules. The original charge remains in the journal. A compensating entry references the exact extra capture and incident record.

The repair has its own operation identity, such as `refund-ch-892-1`. A lost refund response can create another uncertain outcome. Record the request before dispatch, reuse its identity where the processor supports that guarantee and reconcile the resulting reference. Never repeat a refund solely because an agent cannot see the first response.

Customer communications distinguish the time the merchant submitted a refund from the time the issuer posts the credit. Finance checks that the original invoice still has one valid paid capture and the repair has not triggered shipment cancellation.

## 5. Give the payment a durable identity

The redesigned checkout creates the payment operation before it dispatches any external request. The mobile app, browser, queue worker and support tooling resolve the same operation through the checkout record. A new browser session can retrieve the existing operation even if the original browser lost all local state.

```mermaid
flowchart TD
    A[Checkout and retry API] --> T[Claim authorized capture]
    T --> D[(Operations and outbox)]
    D --> W[Dispatch worker]
    W -->|Stable processor key| P[Processor]
    P --> H[Verified callback handler]
    H --> D
    W --> D
    S[Status API] --> D
    R[Reconciliation] --> P
    R --> D
```

### Claim the operation atomically

This illustrative PostgreSQL schema assumes a permanent, single full capture per merchant order. The application derives the merchant from authenticated context and verifies order ownership and authorization independently. The request fingerprint represents the agreed semantics, including currency, amount, destination and payment-method reference.

```sql
CREATE TABLE capture_operations (
    merchant_id bigint NOT NULL,
    operation_id text NOT NULL,
    order_id text NOT NULL,
    amount_minor bigint NOT NULL CHECK (amount_minor > 0),
    currency text NOT NULL,
    request_fingerprint text NOT NULL,
    state text NOT NULL CHECK
        (state IN ('pending','unknown','succeeded','declined')),
    provider_ref text,
    PRIMARY KEY (merchant_id, operation_id),
    UNIQUE (merchant_id, order_id)
);

CREATE TABLE capture_commands (
    merchant_id bigint NOT NULL,
    operation_id text NOT NULL,
    PRIMARY KEY (merchant_id, operation_id),
    FOREIGN KEY (merchant_id, operation_id)
        REFERENCES capture_operations (merchant_id, operation_id)
);
```

The order constraint matters if the client generates a new operation ID during a retry. In a split shipment model the constraint would instead describe an approved capture slot. A decline followed by a different payment method requires an explicit business decision about opening a new attempt. The old outcome must be definitive before doing so.

```sql
WITH claimed AS (
    INSERT INTO capture_operations
        (merchant_id, operation_id, order_id, amount_minor,
         currency, request_fingerprint, state)
    VALUES ($1, $2, $3, $4, $5, $6, 'pending')
    ON CONFLICT DO NOTHING
    RETURNING merchant_id, operation_id
)
INSERT INTO capture_commands (merchant_id, operation_id)
SELECT merchant_id, operation_id FROM claimed
RETURNING operation_id;
```

Only the transaction that inserted the operation inserts the command. A conflicting request may return zero rows. Resolve the existing record by both operation and order using a fresh statement at Read Committed. If the two identifiers point to different records, stop and investigate. If visibility or isolation prevents a conclusive read, retry the local transaction under a bounded policy.

A matching record returns its current state. A different amount under the same key is a conflict. A client must never receive another tenant’s stored response just because it guessed an identifier. Canonicalize the fields used for comparison and keep mutable presentation fields such as localized descriptions out of the financial identity.

### Dispatch across the network boundary

A worker claims a command in a short local transaction, then calls the processor outside that transaction. A lease can prevent routine concurrent dispatch. A paused worker can still resume after its lease expires. Both the old and new workers must use the same stored processor identity and parameters.

If the processor accepts a request but the worker dies before saving the result, the next worker can recover through that identity within the processor’s documented contract. Check how the provider treats concurrent requests, prior errors, parameter differences, key retention and account scope. A gateway switch can move the retry into an entirely different deduplication domain.

A local operation may outlive the provider’s key retention interval. Mark old uncertain requests for status lookup or reconciliation before redelivery. If the processor cannot enforce idempotency and offers no authoritative lookup, the merchant may have to stop automatic processing and investigate manually. A local unique constraint cannot make an unrelated network participant join a database transaction.

### Handle late evidence

A callback can arrive before the synchronous response. Verify its authenticity, locate the operation, compare account, currency and amount, and record the provider reference. A later transport timeout must never overwrite a verified success with an unknown state.

Two success callbacks carrying different capture references for one operation deserve an exception even if the order already shows paid. Store each observation separately from the current operation summary. A transition table that protects the final state should still preserve contradictory evidence.

## 6. Hands-on lab A — Lose the reply after the capture

Save the following block as `duplicate_capture.py` and run `python3 duplicate_capture.py`. Both the processor and merchant use in-memory data. The first request completes at the simulated processor. The caller then loses its response.

Predict the number of effects for a fresh transport key, a stable operation key and a stable key that the processor has forgotten.

```python
class Processor:
    def __init__(self):
        self.keys = {}
        self.captures = []

    def capture(self, key, amount):
        if key in self.keys:
            original, reference = self.keys[key]
            if original != amount:
                raise ValueError("same key, different amount")
            return reference
        reference = f"ch-{len(self.captures) + 1}"
        self.captures.append((reference, amount))
        self.keys[key] = (amount, reference)
        return reference

def simulate(second_key, expire=False):
    gateway = Processor()
    gateway.capture("CAP-184-1", 124900)  # Reply lost.
    if expire:
        gateway.keys.clear()  # Effects survive key eviction.
    observed = gateway.capture(second_key, 124900)
    print(second_key, expire, observed, gateway.captures)
    return gateway

fresh = simulate("new-request")
stable = simulate("CAP-184-1")
expired = simulate("CAP-184-1", expire=True)
assert [len(g.captures) for g in (fresh, stable, expired)] == [2, 1, 2]
try:
    stable.capture("CAP-184-1", 199900)
except ValueError:
    pass
else:
    raise AssertionError("a conflicting payload was accepted")
assert stable.captures == [("ch-1", 124900)]
print("PASS")
```

The simulation retains a permanent list of captures but a disposable key map. Erasing a mapping does nothing to a previously completed charge. This is why a short-lived deduplication cache and a long-lived financial record serve separate purposes.

A provider may behave differently from this illustrative implementation. For example, a provider can cache certain error responses, reject simultaneous requests or retain keys for a defined minimum period. Record those properties as part of integration testing.

## 7. Hands-on lab B — Race two entry points

The next program uses a private in-memory SQLite database and one coordinator connection. It explicitly interleaves two observations before either writer claims the order. This deterministic schedule demonstrates the check-then-act race without depending on thread timing. It does not model PostgreSQL’s lock manager.

Save it as `capture_claim.py` and run it with Python 3.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE claims (
    merchant TEXT, operation TEXT, order_id TEXT, amount INTEGER,
    PRIMARY KEY (merchant, operation),
    UNIQUE (merchant, order_id)
);
CREATE TABLE jobs (
    merchant TEXT, operation TEXT,
    PRIMARY KEY (merchant, operation)
);
""")

def absent():
    return db.execute(
        "SELECT 1 FROM claims WHERE merchant=? AND order_id=?",
        ("m7", "O-184")
    ).fetchone() is None

observations = [absent(), absent()]
assert observations == [True, True]
unsafe_calls = sum(observations)

def claim(op, amount):
    with db:
        inserted = db.execute(
            "INSERT INTO claims VALUES (?,?,?,?) ON CONFLICT DO NOTHING",
            ("m7", op, "O-184", amount)
        ).rowcount
        if inserted:
            db.execute("INSERT INTO jobs VALUES (?,?)", ("m7", op))
            return "created"
        existing = db.execute(
            "SELECT operation, amount FROM claims "
            "WHERE merchant=? AND order_id=?", ("m7", "O-184")
        ).fetchone()
        if existing != (op, amount):
            return "conflict"
        return "existing"

assert claim("CAP-184-1", 124900) == "created"
assert claim("CAP-184-1", 124900) == "existing"
assert claim("new-id", 124900) == "conflict"
assert claim("CAP-184-1", 99900) == "conflict"
jobs = db.execute("SELECT * FROM jobs").fetchall()
assert jobs == [("m7", "CAP-184-1")]
print("unsafe decisions", unsafe_calls, "durable commands", len(jobs))
db.close()
print("PASS")
```

Both initial reads were accurate when they ran. Their answers became unsafe when used as permission to charge. The unique constraints resolve competing claims at the point of mutation. The command remains in the same transaction as the operation that authorizes it.

### Try three variations

1. Remove the order uniqueness constraint and submit two different operation IDs for O-184. Explain why operation-key uniqueness alone cannot protect this merchant.
2. Raise an exception immediately after inserting the claim but before inserting its command. Catch it outside the transaction context and verify both tables remain empty on a fresh run.
3. Give a second merchant the same order number. Extend the functions to take a merchant argument and verify that both merchants can complete their own purchase while neither can read the other’s receipt.

## 8. Release and observe the fix

Backfill operation mappings for existing pending orders before enabling the new dispatch worker. If an old record has more than one possible processor reference, route it to review. Generating a new key for every historical pending order could charge customers again at deployment time.

| Signal | What the team investigates |
|---|---|
| Repeated requests returning an existing receipt | Expected recovery traffic, potentially a client timeout regression |
| Different payloads under one operation ID | Client identity reuse, changed order or tampering |
| Pending operations older than the provider response window | Worker failures or unresolved provider outcomes |
| Distinct successful references per authorized slot | Potential duplicate money movement |
| Unmatched settlement lines | Missing mappings, report timing or lost local history |

The release test interrupts execution after every boundary. Kill the worker after claiming the job, after the provider accepts it and after the local receipt commits. Redeliver the message and submit a browser retry at each point. Verify the processor reference, local financial entries and shipment count independently.

## 9. Five interview questions and model answers

### 1. Two retries carry different idempotency keys. How can the server identify a duplicate?

I would resolve the durable business operation behind both requests. For a single-capture order, the merchant and order form a second uniqueness boundary. For partial captures I need the approved capture slot. Matching amount and time alone is insufficient.

### 2. Can a database transaction guarantee a single external charge?

It can atomically create the local operation and dispatch instruction. A remote processor can commit independently while the response disappears. I would carry the same operation identity across that boundary and reconcile any outcome outside the processor’s guarantee.

### 3. A request repeats with the same key but a different amount. What should happen?

Authenticate and authorize the caller, compare canonical request fields and reject the conflicting use. I would preserve the original operation, log a safe diagnostic reference and require an explicit flow for changing the order.

### 4. How long should we retain deduplication records?

I would compare the longest permitted retry, queue replay, disaster recovery and support intervention windows with provider retention. I would keep a durable financial identity under the applicable retention policy and prohibit blind replay once provider protection may have expired.

### 5. Why did the webhook deduplicator miss the second charge?

It compared notification identities or the already-paid order state. Two distinct captures can produce different legitimate events. I would deduplicate deliveries by event ID and independently reconcile distinct processor references against authorized capture slots.

## 10. Closing the incident

The customer receives a credit for the extra ₹1,249. The merchant retains one invoice, one fulfilled order and a complete record of both original charges and the correction.

The next time a browser retries, the engineer can answer a more useful question than how many times the API ran. Which financial instruction did each attempt represent, and what evidence shows its final effect?

**Next chapter — Money Debited but Never Credited.** One payment identity survives every retry. The sender still loses access to the money while the recipient waits.

## Technical references

- [Stripe — Idempotent requests and provider-specific behavior](https://docs.stripe.com/api/idempotent_requests)
- [PostgreSQL 17 — INSERT, conflict handling and RETURNING](https://www.postgresql.org/docs/17/sql-insert.html)
- [PostgreSQL 17 — Transaction isolation and concurrent inserts](https://www.postgresql.org/docs/17/transaction-iso.html)
- [AWS Prescriptive Guidance — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [RFC 9110 — Idempotent HTTP methods](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)
