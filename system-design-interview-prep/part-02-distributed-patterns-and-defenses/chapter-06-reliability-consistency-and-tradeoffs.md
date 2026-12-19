# Chapter 6 — Reliability, Consistency, and Trade-Offs

*System Design Interview Preparation: From Zero to Offer · Part 2 — Must-Know Distributed Patterns & Interview Defenses*  
**Bhawani Shanker**

> **Where we are:** Step 6 of 60 · Part 2 (Core Patterns) · Previously: Scaling Reads and Writes · Now: Reliability, Consistency, and Trade-Offs · Next: Real-Time Updates, Search, and Location Indexing  
> **One-sentence big idea:** Networks drop packets and servers crash, so great designs explicitly pick consistency vs. latency, make retries safe with idempotency, stop cascades with circuit breakers, and replace brittle distributed locks with Sagas.

---

Imagine you tap **"Pay \$45"** on a food delivery app right as your train enters a tunnel. The spinner freezes. Did the restaurant get your order? Did your card get charged? If you tap **"Pay"** again, will you buy two dinners?

That single subway moment captures almost every reliability question in a system design interview. Distributed systems fail in partial, messy ways—not clean on/off switches. If you can explain CAP, consistency models, idempotency, backoff, circuit breakers, and Sagas in plain English, you will immediately sound like a senior engineer.

---

## 1. CAP and PACELC Without the Math Fear

Suppose you run two bank branches in two cities, and the phone line between them snaps (a **Network Partition**). A customer walks into Branch A to withdraw money. You have only two choices:

- **CP (Consistency over Availability):** Refuse the withdrawal until the phone line is fixed, so the two branches never disagree on the balance.
- **AP (Availability over Consistency):** Let the customer continue, accept that the branches may temporarily disagree, and reconcile later.

Because real networks *always* suffer occasional partitions, **P is not optional**—you really choose **CP vs. AP** during an outage. **PACELC** adds the part CAP forgot: *even when the network is healthy (`E` = Else), you still choose between **L**atency (fast reply) and **C**onsistency (wait for replicas to confirm).*

| System Style | During Partition (P) | Normal Operation (E) | Real-World Examples |
| :--- | :--- | :--- | :--- |
| **PC / EC** | Reject writes (Consistent) | Wait for sync (Consistent) | Banking ledgers, Spanner, ZooKeeper |
| **PA / EL** | Serve stale reads (Available) | Reply fast (Low Latency) | DynamoDB (default), Cassandra, social feeds |
| **PC / EL** | Block minority side (Consistent) | Fast local reads (Low Latency) | Some primary-replica SQL setups with async reads |

---

## 2. Picking the Right Consistency Level

You rarely need strong consistency everywhere. Strong consistency costs latency and limits throughput, so match the rule to the feature:

- **Strong Consistency:** Every read sees the latest committed write. Use for bank balances, seat reservations, and inventory counts.
- **Eventual Consistency:** Replicas catch up within milliseconds or seconds. Use for YouTube view counts, product reviews, and follower totals.
- **Read-Your-Own-Writes (Session Consistency):** Users immediately see *their own* edits (like updating a profile bio or posting a comment), even if other people see it 2 seconds later. Easy trick: route a user's reads to the primary DB for 5 seconds right after they write (or pass a write version token in a cookie/header so any replica waits until it catches up to that version).

| Consistency Model | User Experience | Typical Latency | Best Fit in Interviews |
| :--- | :--- | :--- | :--- |
| **Strong** | Never sees stale data | Higher (sync quorum) | Payments, ticket booking, inventory |
| **Read-Your-Own-Writes** | Author sees own edit immediately | Low–Medium | User profiles, comments, settings |
| **Eventual** | Brief lag (ms to seconds) | Lowest (local read) | Likes, view counts, timelines, search |

> **Interview phrase that wins points:** *"I don't want global strong consistency everywhere—I'll use strong consistency on the payment ledger, read-your-own-writes on user profile edits, and eventual consistency on analytics counters."*

---

## 3. Making Retries Safe: Idempotency + Backoff + Jitter

When a client times out, it retries. Without protection, two disasters happen: **duplicate side effects** (double-charging a credit card) and **retry storms** (100,000 clients retrying at the exact same millisecond and crushing a recovering server).

1. **Idempotency Keys:** The client generates a unique UUID (`Idempotency-Key: pay-9841`) before sending `POST /charge`. The server stores that key with the payment result in the same database transaction. If the retry arrives with the same key, the server skips charging again and returns the saved receipt.
2. **Exponential Backoff + Jitter:** Never retry in a tight loop. Double the wait time each attempt (`100ms → 200ms → 400ms → 800ms`) and add **random jitter** so clients spread out instead of marching in lockstep.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Payment API
    participant DB as Ledger DB
    C->>S: POST /charge (Idempotency-Key: k1)
    S->>DB: Commit charge + save key k1
    Note over C,S: Network drops before response reaches client!
    C->>S: Retry POST /charge (Idempotency-Key: k1)
    S->>DB: Lookup key k1 (Already exists)
    S-->>C: Return saved receipt (Charged ONCE)
```

---

## 4. Circuit Breakers (Stop the Domino Effect)

Imagine Service A calls Service B, and Service B starts hanging for 30 seconds per call. Service A's worker threads fill up waiting, so Service A crashes too—then Service C crashes. One sick service just took down the whole company.

A **Circuit Breaker** works like the fuse box in your house:

- **Closed:** Normal traffic flows through. Count consecutive failures.
- **Open:** Once failures cross a threshold (say, 50% failing), trip open! Immediately fail fast (or return a fallback) without calling Service B for a cooldown window (say, 15 seconds).
- **Half-Open:** After cooldown, let 1–2 probe requests through. If they succeed, close the breaker; if they fail, open it again.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: Failure threshold reached
    OPEN --> HALF_OPEN: Cooldown timer expires
    HALF_OPEN --> CLOSED: Probe succeeds
    HALF_OPEN --> OPEN: Probe fails
```

---

## 5. Multi-Service Writes: 2PC vs. Saga + Outbox

How do you book a flight, reserve a hotel, and charge a card when each lives in a different microservice?

- **Two-Phase Commit (2PC):** A coordinator asks every database to lock rows and vote "Prepare," then sends "Commit." Simple conceptually, but slow and fragile—if the coordinator crashes mid-flight, rows stay locked and block other users.
- **Saga Pattern:** Break the work into local transactions. If Step 3 (payment) fails, run **compensating actions** to undo Step 2 (cancel hotel) and Step 1 (release flight).
- **Transactional Outbox:** Never write to a database and publish to Kafka as two separate unlinked steps (if the process dies in between, the event is lost!). Instead, write the business row and an `outbox_events` row in **one local DB transaction**, and let a relay worker publish outbox rows to Kafka reliably.

```mermaid
flowchart LR
    OrderSvc["Order Service"] -->|"1 Local TX: Insert Order + Outbox Row"| DB["Order DB"]
    Relay["Outbox Relay Worker"] -->|"2 Poll / CDC"| DB
    Relay -->|"3 Publish Event"| Kafka["Kafka Topic"]
    Kafka --> PaySvc["Payment Service"]
    PaySvc -->|"On Failure: Emit Refund / Cancel"| Kafka
```

---

## Easy way to remember this

- **CAP + PACELC:** "During a split, pick **C** or **A**; during normal weather, pick **L**atency or **C**onsistency."
- **Safe Retries:** "Key to stop doubles, backoff to slow down, jitter to break the crowd."
- **Circuit Breaker:** "Fail fast so one slow friend does not drown everyone."
- **Distributed Transactions:** "Avoid 2PC across microservices; use **Outbox** to emit safely and **Saga** to undo cleanly."

---

## Hands-on Lab A: Idempotency Key + Exponential Backoff with Jitter

Run this script to verify that retries recover from transient failures without double-charging the user.

```python
import random


class FlakyPaymentService:
    def __init__(self, fail_times=2):
        self.fail_times = fail_times
        self.attempts = 0
        self.charges = 0
        self.saved_results = {}

    def charge(self, idem_key: str, amount: int) -> dict:
        self.attempts += 1
        if idem_key in self.saved_results:
            return self.saved_results[idem_key]
        if self.attempts <= self.fail_times:
            raise TimeoutError("Network timeout before commit")
        self.charges += 1
        receipt = {"status": "charged", "amount": amount, "charge_id": f"ch_{self.charges}"}
        self.saved_results[idem_key] = receipt
        return receipt


rng = random.Random(42)
svc = FlakyPaymentService(fail_times=2)
key = "idem-order-101"
waits_ms = []
receipt = None

for attempt in range(5):
    try:
        receipt = svc.charge(key, 45)
        break
    except TimeoutError:
        cap_ms = min(1000, 100 * (2 ** attempt))
        jitter_ms = round(rng.uniform(0, cap_ms), 1)  # Full jitter
        waits_ms.append(jitter_ms)

# Simulate client sending a duplicate retry after a dropped response
duplicate_receipt = svc.charge(key, 45)

print(f"Backoff waits (ms): {waits_ms}")
print(f"Total charges: {svc.charges} | Receipt: {receipt}")

assert receipt == duplicate_receipt, "Duplicate retry must return the exact same receipt"
assert svc.charges == 1, "Customer must be charged exactly once"
assert len(waits_ms) == 2, "Should back off twice before succeeding on attempt 3"
print("PASS")
```

## Hands-on Lab B: Circuit Breaker State Machine

Run this script to see a circuit breaker trip `OPEN` on repeated failures, block calls during cooldown, and recover cleanly through `HALF_OPEN`.

```python
class CircuitBreaker:
    def __init__(self, failure_threshold=3, cooldown_sec=10):
        self.failure_threshold = failure_threshold
        self.cooldown_sec = cooldown_sec
        self.state = "CLOSED"
        self.failures = 0
        self.opened_at = 0

    def call(self, now: int, fn):
        if self.state == "OPEN":
            if now - self.opened_at >= self.cooldown_sec:
                self.state = "HALF_OPEN"
            else:
                return "FAST_FAIL"
        try:
            result = fn()
            self.failures = 0
            self.state = "CLOSED"
            return result
        except RuntimeError:
            self.failures += 1
            if self.state == "HALF_OPEN" or self.failures >= self.failure_threshold:
                self.state = "OPEN"
                self.opened_at = now
            return "DOWNSTREAM_ERROR"


downstream_calls = 0
healthy = False


def call_inventory():
    global downstream_calls
    downstream_calls += 1
    if not healthy:
        raise RuntimeError("503 Service Unavailable")
    return "OK"


cb = CircuitBreaker(failure_threshold=3, cooldown_sec=10)
results = [cb.call(t, call_inventory) for t in (1, 2, 3)]
assert cb.state == "OPEN"

# During cooldown, breaker fast-fails without touching downstream
blocked = cb.call(5, call_inventory)
assert blocked == "FAST_FAIL" and downstream_calls == 3

# After cooldown, downstream recovers and probe closes the circuit
healthy = True
recovered = cb.call(15, call_inventory)
print(f"Initial: {results} | Cooldown: {blocked} | Probe: {recovered} | State: {cb.state}")

assert recovered == "OK" and cb.state == "CLOSED" and downstream_calls == 4
print("PASS")
```

**Three practice ideas:**
1. In Lab A, simulate a crash *after* `self.charges += 1` but before replying to the client, and verify the retry still returns `charges == 1`.
2. In Lab B, make the `HALF_OPEN` probe fail once and verify the breaker immediately returns to `OPEN` for another full cooldown.
3. Write a 20-line Saga runner for `[reserve_seat, charge_card, send_email]` that runs `release_seat` whenever `charge_card` throws an error.

---

## 5 Realistic Interview Q&As

**Q1: Is my database "CA" if I run a single Postgres node?**  
**A:** Technically a single node has no network partition between replicas, so CAP is usually discussed for *distributed* stores. Once you add replicas across machines or availability zones, network splits can happen—so you must state whether you prefer CP or AP during a split.

**Q2: Where should idempotency keys live, and how long should we keep them?**  
**A:** Store them in the same database as the mutation (so saving the key and the row share one atomic transaction), with a unique index on `(user_id, idempotency_key)`. Keep them for 24–72 hours for typical API retries, or longer for financial settlements.

**Q3: Why is jitter so important when using exponential backoff?**  
**A:** Without jitter, if 50,000 clients get disconnected during a 1-second blip, all 50,000 wait 1s, hit the server together, wait 2s, and hit it together again (a thundering herd). Random jitter spreads those retries smoothly across time.

**Q4: What should a circuit breaker return when it is OPEN?**  
**A:** Return a graceful fallback whenever possible—cached recommendations, a default product image, or "ratings temporarily unavailable"—rather than failing the entire page. Only hard-fail if the dependency is strictly critical (like checkout payment).

**Q5: Why can't I just do `db.save(order)` followed by `kafka.publish(order)`?**  
**A:** Because your service can crash right between those two lines! Then the order exists in Postgres, but no downstream service ever hears about it. The **Transactional Outbox** pattern fixes this by storing the event inside the same Postgres transaction.

---

## 30-second chapter cheat sheet

- **CAP / PACELC:** Partitions always happen (pick **CP** vs. **AP**); in normal times, trade **Latency** vs. **Consistency**.
- **Consistency tiers:** Strong (money/inventory), Read-Your-Own-Writes (user edits), Eventual (likes/counts).
- **Retries:** Pair **Idempotency Keys** (no doubles) + **Exponential Backoff with Jitter** (no retry storms).
- **Circuit Breakers:** `CLOSED → OPEN → HALF_OPEN` to fail fast and stop cascading outages.
- **Distributed writes:** Prefer **Saga + Transactional Outbox** over slow, blocking Two-Phase Commit.

**Next chapter — Real-Time Updates, Search, and Location Indexing.**

---

## Technical References

1. [AWS Builders' Library — Timeouts, Retries, and Backoff with Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
2. [Stripe Engineering — Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
3. [Martin Fowler — Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
4. [Microservices.io — Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
5. [Daniel Abadi — Problems with CAP, and Yahoo's Little Known NoSQL System (PACELC)](https://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html)
