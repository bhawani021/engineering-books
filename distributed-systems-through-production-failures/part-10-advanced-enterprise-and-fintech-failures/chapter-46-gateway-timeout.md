# Chapter 46 — Payment Gateway Timed Out After Processing a Payment

*Distributed Systems Through Production Failures · Part 10 — Advanced Enterprise and Fintech Failures*  
**Bhawani Shanker**

At 19:42:08, a customer pays ₹3,600 for the last two seats on a Friday bus. The payment spinner disappears. The booking page offers the seats for sale again.

At 19:42:11, the customer receives a debit notification.

At 19:43, another passenger buys the seats.

The support engineer can find one completed capture at the gateway, one expired reservation and no ticket for the first customer. The engineer who owns checkout points to a timeout in the gateway client. The reservations team points to its policy of releasing inventory after a failed payment.

Both teams can explain their own records. Neither can tell the customer whether to board the bus.

Chapter 6 investigated two charges for one purchase. Here the gateway captured the correct amount exactly once. The failure was the merchant’s decision to treat a lost response as a decline. This fictional incident uses a simplified gateway protocol. The deadlines and status names belong to the example.

## 1. One purchase, three clocks

When a passenger selects seats, the booking service creates a temporary hold. The payment service submits a capture request before the hold expires. The gateway can return a synchronous result, deliver a webhook later and expose the payment through a status API. A separate settlement export arrives the following day.

```mermaid
flowchart TD
    C[Passenger] --> B[Booking service]
    B --> H[(Seat reservations)]
    B --> P[Payment service]
    P --> G[Gateway]
    G -->|Synchronous result| P
    G -->|Webhook| W[Notification handler]
    W --> D[(Payment records)]
    P --> D
    G --> F[Settlement export]
```

Three clocks govern what happens next.

| Clock | Example duration | What expires |
|---|---:|---|
| HTTP client deadline | 3 seconds | The caller’s willingness to wait for a response |
| Seat hold | 5 minutes | The passenger’s temporary claim on inventory |
| Provider key retention | Defined by the provider’s contract | The period during which a repeated submission can rely on that deduplication policy |

The merchant controls the first two. The gateway controls the third. None of these clocks determines whether the provider already captured the payment.

There is also a fourth deadline that matters to the customer. The bus leaves at 20:00. A settlement export tomorrow can help finance reconcile the capture, but it cannot get the customer onto tonight’s bus.

### Authorization, capture and settlement

An authorization can reserve spending capacity. A capture requests the financial transfer against an authorization or completes a combined payment flow. Settlement records describe the later movement of funds between parties. A refund initiates a separate financial operation. The exact lifecycle varies by provider and payment method.

A debit notification alone may reflect a hold. A gateway capture record is stronger evidence about the customer’s payment. A payment marked captured can still be absent from a particular settlement batch. Support needs language that distinguishes these outcomes.

In this case the provider confirms a completed capture. Releasing an authorization would address the wrong stage of the payment lifecycle.

## 2. Find the decision that released the seats

The payment adapter exposes a Boolean method called `pay`. A response with the provider’s success code returns true. A decline returns false. A broad exception handler also returns false when the connection fails.

The booking service contains a short, apparently reasonable rule. If the result is false, delete the hold and invite the passenger to choose another payment method.

```text
19:37:12.000  hold H-92 created for seats 8A and 8B
19:42:05.000  capture M-721 submitted for 360000 paise
19:42:06.400  gateway records capture G-901
19:42:08.000  merchant client deadline expires
19:42:08.012  booking receives paid=false and releases H-92
19:42:09.200  first status lookup returns no matching record
19:42:11.000  passenger reports a debit notification
19:42:49.000  second booking claims seats 8A and 8B
19:43:02.000  second booking completes
19:43:14.000  webhook for G-901 arrives
```

The hold would have expired at 19:42:12 even if the Boolean bug had been fixed. The service began payment with only seven seconds left. The gateway confirmation arrived more than a minute later. The incident has two contributing causes.

First, the adapter discarded uncertainty. Second, the business had never decided what to do when capture confirmation outlived the inventory hold.

### A timeline across independent systems

```mermaid
sequenceDiagram
    participant B as Booking
    participant P as Payments
    participant G as Gateway
    participant H as Seat inventory
    B->>P: Capture M-721
    P->>G: Submit 360000 paise
    G->>G: Record G-901
    G--xP: Response lost
    P-->>B: False
    B->>H: Release H-92
    H->>H: Assign seats to another passenger
    G-->>P: Capture webhook
```

Server timestamps can have different offsets. The investigation uses the merchant reference, gateway reference, hold version and recorded state transitions to establish causality. Millisecond timestamps add detail only after the team has verified the clock sources.

## 3. Investigate an ambiguous outcome

### Step 1 — Establish the identity of the attempt

Find the stored payment operation before searching by amount. Two passengers can buy identical tickets for ₹3,600 within the same minute. The merchant reference must be scoped to the provider account and environment that received the request.

| Field | Value in this incident | Purpose |
|---|---|---|
| Booking | B-412 | Connect payment to the travel obligation |
| Hold and version | H-92, revision 3 | Detect a released or reassigned reservation |
| Merchant operation | M-721 | Stable identity across request attempts |
| Provider account | BUS-IN-LIVE | Select the correct production account |
| Gateway payment | G-901 | Retrieve provider-side history |
| Amount and currency | 360000, INR | Reject accidental reference collisions |

The synchronous response was lost, so the first investigation had only M-721. Some gateways support lookup by merchant reference. Others require a provider-generated identifier. Decide during integration which references survive a lost response. If a lookup requires an ID available only in the missing response, the webhook and reconciliation export may be the first usable evidence.

### Step 2 — Determine what “not found” means

In the example, the gateway status endpoint reads a delayed search index. It returns no result at 19:42:09. The primary capture journal already contains G-901. The integration guide supplies no immediate read-after-write guarantee on the search endpoint.

A missing search result can also indicate a wrong merchant account, a test credential, a different region or an incorrectly encoded reference. Check a known successful operation through the same route. Ask which negative result, if any, the provider treats as definitive.

A team that automatically retries through a second gateway after one empty lookup can create a second charge. The second gateway has no knowledge of the first provider’s operation key.

### Step 3 — Inspect the webhook path

The gateway reports delivery at 19:43:14. The receiving service acknowledges it. Its handler searches for an open booking, finds none and returns success without recording the event.

The gateway’s delivery log is accurate. The merchant acknowledged receipt. The merchant did not preserve the evidence needed to repair the booking.

The redesigned receiver authenticates the request according to the provider’s documented verification procedure. It persists the event and its provider identity before acknowledging acceptance. A worker later resolves the booking. Unmatched events become visible exceptions with an owner and age.

### Step 4 — Establish the affected population

Search for timeouts in the interval, then include bookings released by the same code path. The following query assumes one current row per operation and one current booking record. An independent provider import supplies a normalized capture table keyed by provider account and gateway capture ID.

```sql
SELECT p.operation_id, p.booking_id, p.amount_minor, p.currency,
       b.state AS booking_state, c.capture_id, c.amount_minor AS captured
FROM payment_operations p
JOIN bookings b ON b.booking_id = p.booking_id
LEFT JOIN provider_captures c
  ON c.provider_account = p.provider_account
 AND c.merchant_reference = p.operation_id
WHERE p.submitted_at >= $1 AND p.submitted_at < $2
  AND (p.transport_result = 'timeout'
       OR (b.state = 'released' AND c.capture_id IS NOT NULL))
ORDER BY p.operation_id, c.capture_id;
```

One operation can have several captures under some provider contracts. Keep each capture visible. A join that turns those rows into a single Boolean can hide duplicate or partial captures. Run a separate check for provider records with no matching local operation, including records with missing references.

## 4. Recover the passenger’s purchase

The incident lead disables the automatic payment-method switch for uncertain attempts. Support sees the merchant reference and the next status review time. Checkout remains available for bookings with enough hold time and a healthy confirmation path.

The recovery team verifies that G-901 belongs to B-412 and that its amount, currency and merchant account match. It then asks the booking service to confirm the original hold conditionally. That operation fails because another booking now owns the seats.

A late payment success gives the team a financial obligation. It does not give the team authority to evict the second passenger.

| Gateway evidence | Inventory evidence | Permitted next action in this example |
|---|---|---|
| Definitive decline | Original hold remains | Offer another attempt under the booking policy |
| Unknown | Hold can be extended | Extend once within the agreed limit and continue status checks |
| Captured | Original hold still valid | Atomically claim the hold and issue one ticket |
| Captured | Seats reassigned | Offer an approved alternative or begin a refund |
| Authorized only | Reservation expired | Check the provider’s cancellation or reversal path |
| Refund requested | Processor outcome pending | Track the existing refund reference before submitting anything else |

### A refund is another ambiguous operation

The passenger declines an alternative departure. The merchant records refund request F-721 with the original capture reference and the full amount. It uses a stable refund-specific provider key and persists the state before sending the instruction.

The provider accepts the refund request but has yet to confirm completion. Support can now say “We initiated the refund under F-721.” It cannot promise that the customer’s bank has posted the credit.

If the refund request times out, the same investigation starts at the refund boundary. The merchant checks the existing refund state and the remaining refundable balance. A retry with a fresh identity could exceed the intended amount when partial refunds are allowed.

### When can the incident close?

The customer case stays open until the agreed travel or refund outcome is confirmed. The engineering incident also needs a complete population check. For each affected operation, record the capture amount, ticket status, outstanding obligation, assigned owner and next deadline.

The team reconciles the later settlement export against the provider account. A payment and its refund can appear in different settlement periods. The gross movement matters even when the eventual net amount is zero.

## 5. Model uncertainty directly

The adapter returns a typed result that distinguishes a provider-confirmed decline, a confirmed capture and an uncertain outcome. Other states, such as an authorization requiring customer action, receive their own handling. A transport exception carries diagnostic information without deciding a business outcome.

```mermaid
flowchart TD
    A[Capture submitted] --> B{Definitive result?}
    B -->|Declined| C[Record decline]
    B -->|Unknown| D[Pending investigation]
    D -->|Verified evidence| B
    B -->|Captured| E{Original seats still held?}
    E -->|Yes| F[Confirm booking once]
    E -->|No| G[Resolve travel or refund obligation]
    G --> H[Track remedy through confirmation]
```

### Keep independent facts independent

A single status column is tempting. A row that reads `refunded` says little about whether a ticket was issued, whether the refund covered the full capture or whether another notification is pending.

The redesigned system keeps a provider payment record, a reservation record and a remedy record. It derives the customer-facing message from all three. For M-721 the sequence might look like this.

| Observation | Payment | Reservation | Remedy |
|---|---|---|---|
| Deadline expires | Unknown | Held | None |
| Hold expires | Unknown | Released | Review pending |
| Gateway confirms capture | Captured | Reassigned | Customer choice required |
| Passenger chooses refund | Captured | Reassigned | Refund submitted |
| Refund confirmed | Captured | Reassigned | Refunded in full |

The capture remains a historical fact even after the refund. That distinction helps finance match both entries later.

### Reconcile webhook and polling races

A worker may be polling while a webhook arrives. Both can observe success. Route them through a shared transition function that validates the operation identity and current state inside a transaction. Persist any new business action with a uniqueness constraint appropriate to that obligation.

Event ID deduplication protects against repeated transport delivery. Two different events can describe the same capture. Use the provider’s capture identity when deciding whether to create a new obligation. An older pending notification must never erase a verified capture.

```mermaid
flowchart TD
    W[Verified webhook] --> I[Durable event inbox]
    P[Status lookup] --> T[Payment transition worker]
    I --> T
    S[Settlement import] --> T
    T --> D[(Operations and obligations)]
    D --> O[Transactional outbox]
    O --> B[Conditional booking confirmation]
    O --> R[Refund workflow]
    D --> Q[Unresolved cases by age]
```

The booking action uses the original hold ID and version. A successful response from a stale booking read is insufficient. The booking service must make the ownership check and the transition together. If booking confirmation itself times out, resolve its outcome before refunding a passenger who may already have a valid ticket.

## 6. Give each deadline a business consequence

The merchant now measures checkout authorization time, the distribution of webhook delays, provider lookup availability and the passenger’s remaining hold time. It uses those observations to decide whether a new capture should begin.

Suppose a hold has twelve seconds remaining. The product policy requires at least 30 seconds to initiate payment. The service can request a bounded extension before submission. If the extension fails, the customer gets a clear reservation message before money is requested.

This policy reduces exposure. A provider outage can outlast any finite hold. The late-capture workflow remains necessary.

| Option | Benefit | Cost or limitation |
|---|---|---|
| Longer hold | More time for confirmation | Fewer seats available to other buyers |
| Authorize before final capture | Can separate a funds check from fulfillment | Payment-method support, authorization expiry and capture failures |
| Frequent polling | Earlier resolution when callbacks are delayed | Provider rate limits and potential overload |
| Webhook plus periodic reconciliation | Multiple sources of evidence | Requires authentication, deduplication and exception handling |
| Immediate cross-provider fallback | May help a request proven never to have been sent | Unsafe when the first provider’s result is unknown |

Provider idempotency guarantees depend on the operation, account, endpoint, geography, payload and retention rules. Capture those conditions in the integration’s recovery guide. Do not transfer the retry rules of one provider to another by analogy.

## 7. Hands-on lab A — Race a callback against a status lookup

Save the following as `late_capture.py` and run it with Python 3. The model receives a confirmed capture from two independent sources and a delayed pending status. It explores every order of those observations for both a live hold and a reassigned seat.

The model assumes the booking ownership decision is atomic. It uses one in-memory object to represent serialized transitions. It does not claim to test real transaction isolation.

```python
from itertools import permutations

class Booking:
    def __init__(self, owner):
        self.owner = owner
        self.payment = "unknown"
        self.capture = None
        self.actions = []
        self.seen = set()

    def observe(self, event_id, state, capture, amount):
        if event_id in self.seen:
            return
        if amount != 360000:
            raise ValueError("amount mismatch")
        if state == "captured":
            if self.capture is not None and self.capture != capture:
                raise ValueError("additional capture requires investigation")
            if self.capture is None:
                self.capture = capture
                self.payment = "captured"
                if self.owner == "B-412":
                    self.actions.append(("ticket", "B-412"))
                else:
                    self.actions.append(("review", capture))
        elif state == "pending" and self.capture is None:
            self.payment = "pending"
        self.seen.add(event_id)

events = [
    ("webhook-1", "captured", "G-901", 360000),
    ("poll-9", "captured", "G-901", 360000),
    ("poll-8", "pending", None, 360000),
]
tested = 0
for owner in ("B-412", "B-413"):
    for order in permutations(events):
        booking = Booking(owner)
        for event in order:
            booking.observe(*event)
        booking.observe(*events[0])
        expected = ("ticket", "B-412") if owner == "B-412" else ("review", "G-901")
        assert booking.actions == [expected]
        assert booking.owner == owner
        assert booking.payment == "captured"
        tested += 1

for suspicious in [("new", "captured", "G-902", 360000),
                   ("wrong", "captured", "G-901", 359999)]:
    try:
        booking.observe(*suspicious)
    except ValueError as error:
        print(error)
    else:
        raise AssertionError("suspicious observation accepted")
assert tested == 12
print("PASS", tested, "arrival and ownership cases")
```

### What the assertions prove

Three distinct observations have six possible arrival orders. With two ownership states, the lab checks twelve cases. Every case produces one action. A replayed webhook has no effect. A delayed pending status leaves the captured outcome intact.

A second capture ID raises an exception even when the amount matches. In production that exception belongs in a durable review queue. A handler that drops the evidence after throwing an exception would reproduce the original investigation problem.

### Try three variations

1. Remove the guard that protects captured payments from a late pending observation. Find the first ordering that leaves the wrong final state.
2. Change the second booking’s owner to a third booking. Confirm that the model still opens a review instead of issuing a ticket to the original passenger.
3. Add a properly authorized partial refund event. Track the refunded amount independently and reject a cumulative refund that exceeds the capture.

## 8. Hands-on lab B — Reconcile a provider file

The next exercise assumes one full capture per booking, one currency and finalized provider observations. It separates a missing local record from an ordinary amount discrepancy. Save it as `gateway_close.py` and run it with Python 3.

```python
from collections import defaultdict

local = {"M1": (10000, "ticket"), "M2": (20000, "released"),
         "M3": (30000, "ticket"), "M4": (40000, "ticket")}
captures = [("G1", "M1", 10000), ("G2", "M2", 20000),
            ("G3", "M3", 29999), ("G5", "M5", 5000)]
by_op = defaultdict(list)
for capture, operation, amount in captures:
    by_op[operation].append((capture, amount))

issues = {}
for op in sorted(set(local) | set(by_op)):
    if op not in local:
        issues[op] = "unmatched provider record"
    elif not by_op[op]:
        issues[op] = "no provider evidence in file"
    elif len(by_op[op]) != 1:
        issues[op] = "check multiple captures"
    elif local[op][0] != by_op[op][0][1]:
        issues[op] = "amount mismatch"
    elif local[op][1] != "ticket":
        issues[op] = "fulfillment gap"

assert issues == {"M2": "fulfillment gap", "M3": "amount mismatch",
                  "M4": "no provider evidence in file",
                  "M5": "unmatched provider record"}
print(issues)
```

M4 needs investigation of the file’s coverage and cutoff. Its absence does not prove a decline. M5 needs an owner even though it has no local booking. Starting the comparison from local rows alone would have dropped it.

The exercise reports the first exception per operation. A production workflow should preserve multiple simultaneous discrepancies. An overcharge and a missing ticket can affect the same passenger.

## 9. Five interview questions and model answers

### 1. A payment times out after three seconds. Should checkout display “failed”?

I would distinguish a confirmed provider decline from a transport timeout. I would retain the merchant reference, show a pending status and start reconciliation. The payment outcome and the inventory deadline need separate handling.

### 2. The provider’s lookup says no payment exists. Can you switch gateways?

I would verify the account, environment, reference and the lookup’s consistency guarantee. If absence is inconclusive, switching creates a risk of two independent captures. I would use the existing provider’s documented recovery path and keep the uncertain payment visible.

### 3. A late capture arrives after the seats were sold. What happens next?

I would verify the capture and conditionally check the original hold. If ownership changed, I would preserve the new reservation and create an explicit obligation to the original customer. The resolution might be an accepted alternative or a separately tracked refund.

### 4. How do you prevent polling and webhooks from issuing two refunds?

Both paths submit evidence to the same transactional decision. I would deduplicate deliveries, enforce one remedy for the same business obligation and reuse the refund identity at the gateway. A second distinct capture would require a separate investigation.

### 5. What production metric best exposes this failure?

I would track captured value without confirmed fulfillment or an approved remedy, grouped by currency, age and departure time. I would also measure unresolved submissions because a delayed gateway feed can make the confirmed capture count look deceptively low.

## 10. Closing the incident

The customer receives confirmation of the refund. The second passenger keeps the seats. The team replays the original notification against the repaired handler and sees one recorded capture, one existing refund and no new instruction.

The next release removes the Boolean payment adapter. The booking service now asks two questions. What evidence do we have about the money? What can we still promise the passenger?

**Next chapter — Financial Reports Did Not Match Transaction Records.** Finance receives the capture today and the refund tomorrow. Which report should contain them?

## Technical references

- [Stripe — Handling low-level errors](https://docs.stripe.com/error-low-level)
- [Stripe — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe — Webhook delivery and event handling](https://docs.stripe.com/webhooks)
- [Adyen — API idempotency and request scope](https://docs.adyen.com/development-resources/api-idempotency/)
