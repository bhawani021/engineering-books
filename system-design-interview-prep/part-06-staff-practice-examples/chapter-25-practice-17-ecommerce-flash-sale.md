# Chapter 25 — Practice 17 — Design an E-Commerce Flash Sale & Inventory Platform (Amazon)

*System Design Interview Preparation: From Zero to Offer · Part 6 — Staff-Level Practice Examples (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 25 of 60 · Practice 17 of 50 (Level 4 — Staff) · Previously: Payment System & Double-Entry Ledger · Now: E-Commerce Flash Sale & Inventory Platform · Next: Real-Time Metrics & Monitoring System  
> **One-sentence big idea:** Sell 50,000 flash-sale phones in seconds without database meltdowns or negative stock by splitting hot SKU counts into Sharded Inventory Buckets, locking in Price Snapshots at checkout, and coordinating stock, payment, and shipping with a compensating Checkout Saga.

---

## Step 1 (R): Clarifying Requirements

E-commerce sounds easy until Black Friday hits and 500,000 shoppers try to buy the *exact same* discounted iPhone SKU in 3 seconds. Unlike Ticketmaster (where each seat is unique), here 50,000 buyers fight over one single integer counter (`stock_count = 10000`).

**Functional requirements:**
- **Browse product catalog & add to cart:** Shoppers view items, prices, and approximate stock badges ("Only 12 left!") and manage a shopping cart.
- **Flash sale inventory reservation:** During checkout, atomically deduct stock without ever dropping below zero (`stock >= 0`).
- **Multi-step checkout orchestration:** Reserve inventory, charge payment, and create a warehouse shipment cleanly across independent microservices.
- **Price integrity:** Protect buyers if a merchant updates a product's price while the buyer is already on the checkout page.
- **Auto-cancel & stock release:** If payment fails or times out, automatically restore the reserved inventory.

**Non-functional requirements:**
- **Zero overselling on physical stock:** Inventory can never go negative—even under 50,000 concurrent checkout clicks on one hot SKU.
- **Extreme write scalability for hot SKUs:** Survive massive single-item spikes without locking out normal catalog shoppers.
- **High availability for browsing & carts:** Cart reads/writes must stay fast (< 100 ms) and highly available (AP).
- **Graceful partial failures:** Payment or shipping outages must never leave stock permanently stuck or customers double-charged.

**Out of scope:** Search ranking/recommendations, warehouse robotics, tax calculation engines, and third-party seller onboarding.

---

## Step 2 (E): Back-of-the-Envelope Math

Let's size a major e-commerce platform running a **Prime Day / Singles' Day flash sale**.

- **Catalog size:** 100 million SKUs × 2 KB metadata = **200 GB** (fits easily across a few read replicas + CDN + Redis).
- **Normal checkout rate:** 5 million orders/day ≈ **60 orders/sec** average.
- **Flash-sale hot-SKU spike:** 10,000 units of one discounted laptop drop at noon, with **200,000 shoppers** clicking "Buy Now" in the first 2 seconds = **100,000 checkout attempts/sec on ONE row!**
  - A single PostgreSQL row locked by `UPDATE inventory SET qty = qty - 1 WHERE sku_id = 'LAPTOP_1' AND qty >= 1` maxes out around **1,500–3,000 writes/sec** because every transaction waits in a single-file lock queue!
  - If we split that SKU into **32 Sharded Inventory Buckets** (or Redis Lua atomic counters backed by async/sharded DB buckets), lock contention drops by **32×**, easily handling **50,000+ reservations/sec**.
- **Order storage:** 5M orders/day × 1 KB = **5 GB/day** ≈ **1.8 TB/year**.

The math proves the golden rule of flash sales: **aggregate QPS is easy, but single-row hot-SKU contention will bring down a naive SQL database in milliseconds.**

---

## Step 3 (D): APIs, Data Model & High-Level Design

### Core APIs

- `POST /v1/cart/items` — Body: `{ "user_id": "u_42", "sku_id": "sku_99", "qty": 1 }` *(Does NOT lock inventory!)*
- `POST /v1/checkout/sessions` — Freezes a **Price Snapshot** (`unit_price_cents`, `currency`, `expires_at`) for the cart so mid-checkout price changes cannot surprise the buyer.
- `POST /v1/orders` — Header: `Idempotency-Key: <uuid>`  
  Body: `{ "checkout_session_id": "cs_77", "payment_token": "tok_123" }` → Starts the Checkout Saga.

### Detailed Database & Storage Schema Design

An e-commerce flash-sale platform uses **polyglot persistence** matched to each stage's consistency requirement:

- **Cart Store (DynamoDB / Redis):** `user_id` PK → list of `(sku_id, qty)` with 30-day TTL. Fast, available, eventually consistent.
- **Sharded Inventory Table (SQL / Redis Cluster):** `(sku_id, bucket_id)` PK, `available_qty`, `reserved_qty`. Normal SKUs use 1 bucket (`bucket_id = 0`); flash-sale SKUs pre-split stock across `N` buckets (e.g., `bucket_id = 0..31`).
- **Orders & Saga State (PostgreSQL):** `order_id` PK, `idempotency_key` UNIQUE, `status` (`RESERVING`, `CHARGING`, `SHIPPING`, `CONFIRMED`, `CANCELLED`), `price_snapshot_json`, `total_cents`.

#### Entity-Relationship Diagram

```mermaid
erDiagram
    PRODUCTS {
        varchar sku_id PK
        varchar title
        bigint live_price_cents
        char currency
        smallint bucket_count
        boolean is_flash_sale
        timestamptz updated_at
    }
    INVENTORY_BUCKETS {
        varchar sku_id PK
        smallint bucket_id PK
        int available_qty
        int reserved_qty
        bigint version
        timestamptz updated_at
    }
    CHECKOUT_SESSIONS {
        uuid session_id PK
        varchar user_id
        jsonb price_snapshot_json
        bigint total_cents
        char currency
        varchar status
        timestamptz expires_at
        timestamptz created_at
    }
    ORDERS {
        uuid order_id PK
        uuid session_id FK
        varchar user_id
        varchar idempotency_key UK
        varchar status
        bigint charged_cents
        jsonb items_snapshot_json
        timestamptz created_at
        timestamptz updated_at
    }
    INVENTORY_RESERVATIONS {
        uuid reservation_id PK
        uuid order_id FK
        varchar sku_id FK
        smallint bucket_id
        int qty
        varchar status
        timestamptz expires_at
        timestamptz created_at
    }
    SAGA_STEP_LOG {
        uuid order_id PK
        smallint step_seq PK
        varchar step_name
        varchar step_status
        text error_reason
        timestamptz updated_at
    }

    PRODUCTS ||--|{ INVENTORY_BUCKETS : "sharded into 1..32 buckets"
    CHECKOUT_SESSIONS ||--o| ORDERS : "materializes"
    ORDERS ||--|{ INVENTORY_RESERVATIONS : "holds stock"
    INVENTORY_BUCKETS ||--o{ INVENTORY_RESERVATIONS : "deducts from"
    ORDERS ||--|{ SAGA_STEP_LOG : "persists state machine"
```

#### Concrete SQL DDL (PostgreSQL — Inventory, Sessions & Saga Log)

```sql
-- 1. Sharded Inventory Buckets (Eliminates single-row lock contention on hot SKUs)
CREATE TABLE inventory_buckets (
    sku_id        VARCHAR(64) NOT NULL,
    bucket_id     SMALLINT NOT NULL CHECK (bucket_id >= 0),
    available_qty INT NOT NULL CHECK (available_qty >= 0),
    reserved_qty  INT NOT NULL DEFAULT 0 CHECK (reserved_qty >= 0),
    version       BIGINT NOT NULL DEFAULT 0,
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (sku_id, bucket_id)
);

-- 2. Idempotent Stock Reservations with TTL Expiry
CREATE TABLE inventory_reservations (
    reservation_id UUID PRIMARY KEY,
    order_id       UUID NOT NULL,
    sku_id         VARCHAR(64) NOT NULL,
    bucket_id      SMALLINT NOT NULL,
    qty            INT NOT NULL CHECK (qty > 0),
    status         VARCHAR(16) NOT NULL
                   CHECK (status IN ('RESERVED','COMMITTED','RELEASED','EXPIRED')),
    expires_at     TIMESTAMPTZ NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (order_id, sku_id),
    FOREIGN KEY (sku_id, bucket_id) REFERENCES inventory_buckets(sku_id, bucket_id)
);

-- Fast scan for the Reservation TTL Reaper to reclaim abandoned holds
CREATE INDEX idx_reservations_reaper
    ON inventory_reservations (expires_at)
    WHERE status = 'RESERVED';

-- 3. Immutable Price Snapshot Sessions
CREATE TABLE checkout_sessions (
    session_id          UUID PRIMARY KEY,
    user_id             VARCHAR(64) NOT NULL,
    price_snapshot_json JSONB NOT NULL,      -- Frozen list of {sku_id, qty, unit_price_cents}
    total_cents         BIGINT NOT NULL CHECK (total_cents >= 0),
    currency            CHAR(3) NOT NULL,
    status              VARCHAR(16) NOT NULL CHECK (status IN ('OPEN','CONSUMED','EXPIRED')),
    expires_at          TIMESTAMPTZ NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Orders & Durable Checkout Saga Log
CREATE TABLE orders (
    order_id            UUID PRIMARY KEY,
    session_id          UUID NOT NULL REFERENCES checkout_sessions(session_id),
    user_id             VARCHAR(64) NOT NULL,
    idempotency_key     VARCHAR(128) NOT NULL UNIQUE,
    status              VARCHAR(32) NOT NULL
                        CHECK (status IN ('RESERVING','CHARGING','SHIPPING','CONFIRMED','COMPENSATING','CANCELLED')),
    charged_cents       BIGINT NOT NULL DEFAULT 0,
    items_snapshot_json JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_user_recent ON orders (user_id, created_at DESC);
CREATE INDEX idx_orders_saga_recovery
    ON orders (updated_at)
    WHERE status IN ('RESERVING', 'CHARGING', 'COMPENSATING');

CREATE TABLE saga_step_log (
    order_id     UUID NOT NULL REFERENCES orders(order_id),
    step_seq     SMALLINT NOT NULL,
    step_name    VARCHAR(32) NOT NULL,       -- RESERVE_STOCK, CHARGE_CARD, CREATE_SHIPMENT, RELEASE_STOCK
    step_status  VARCHAR(16) NOT NULL CHECK (step_status IN ('STARTED','SUCCEEDED','FAILED','COMPENSATED')),
    error_reason TEXT,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (order_id, step_seq)
);
```

#### NoSQL & Redis Flash-Sale Schemas

- **Shopping Cart (DynamoDB):** Partition Key `user_id`, Sort Key `sku_id`, attributes `{ qty, added_at, ttl_epoch }` (30-day automatic DynamoDB TTL; zero inventory locks).
- **Flash-Sale Redis Cluster Keys (100K+ TPS Hot-SKU Tier):**
  - `inv:{sku_id}:b:{0..31}` → integer string (`available_qty` per bucket; hash-tagged `{sku_id}` or spread across dedicated flash-sale shards).
  - `inv:{sku_id}:active_mask` → 32-bit bitmask marking non-empty buckets for `O(1)` spillover lookup.
  - `inv:res:{order_id}:{sku_id}` → JSON `{ bucket_id, qty }` with 15-minute TTL for idempotent Redis Lua deduplication.
- **Sharding & Retention:** Shard `orders` and `saga_step_log` by `user_id` (keeps user order history single-shard); archive completed orders older than 2 years to cold columnar storage while retaining active flash-sale metrics in Redis only for the sale window + 24 hours.

### High-Level Architecture

```mermaid
flowchart LR
    Shoppers["200K Flash-Sale Shoppers"] --> Edge["CDN + Rate Limiter"]
    Edge --> Catalog["Catalog & Cart Service (AP)"]
    Catalog --> CartDB[("Redis / DynamoDB")]
    Edge --> Checkout["Checkout Saga Orchestrator"]
    Checkout --> Inv["Inventory Service (Sharded Buckets)"]
    Inv --> InvDB[("Redis Lua / Sharded SQL")]
    Checkout --> Pay["Payment Service (Idempotent)"]
    Checkout --> Ship["Fulfillment / Shipping Service"]
    Checkout --> OrderDB[("Orders + Saga Log DB")]
```

**End-to-end flow:** Browsing and adding items to cart hit `Catalog & Cart Service` (fast, cached, no stock locks). Clicking "Place Order" creates a `Price Snapshot` and invokes the `Checkout Saga Orchestrator`, which executes three durable steps in order: **Reserve Stock** (via sharded buckets), **Charge Payment**, and **Create Shipment**. If any step fails, the orchestrator automatically runs compensating actions to undo earlier steps.

### UML Design (Domain Model & Checkout Saga Flow)

#### Domain & Service Class Diagram

```mermaid
classDiagram
    class CatalogCartService {
        +getProductBadge(skuId) ProductView
        +addToCart(userId, skuId, qty) Cart
    }
    class CheckoutSessionManager {
        +createSession(userId, cartItems) CheckoutSession
        +validateSnapshot(sessionId) PriceSnapshot
    }
    class CheckoutSession {
        +UUID sessionId
        +String userId
        +long totalCents
        +String status
        +Timestamp expiresAt
        +isExpired() bool
    }
    class CheckoutSagaOrchestrator {
        +placeOrder(sessionId, paymentToken, idempotencyKey) Order
        +recoverStuckSagas() int
        -compensate(orderId, completedSteps) void
    }
    class ShardedInventoryService {
        +reserve(orderId, userId, skuId, qty) ReserveResult
        +commit(orderId) void
        +release(orderId) bool
        +reapExpiredReservations() int
    }
    class InventoryBucket {
        +String skuId
        +int bucketId
        +int availableQty
        +int reservedQty
    }
    class PaymentServiceClient {
        +charge(orderId, amountCents, token, idempotencyKey) ChargeResult
        +refund(orderId, amountCents) RefundResult
    }
    class FulfillmentService {
        +createShipment(orderId, items) Shipment
    }
    class Order {
        +UUID orderId
        +String status
        +long chargedCents
        +String idempotencyKey
    }

    CatalogCartService ..> CheckoutSessionManager : hands off cart
    CheckoutSessionManager --> CheckoutSession : freezes PriceSnapshot
    CheckoutSagaOrchestrator --> CheckoutSession : reads frozen price
    CheckoutSagaOrchestrator --> Order : persists saga state
    CheckoutSagaOrchestrator --> ShardedInventoryService : Step 1 / Compensate
    CheckoutSagaOrchestrator --> PaymentServiceClient : Step 2 (Pivot)
    CheckoutSagaOrchestrator --> FulfillmentService : Step 3
    ShardedInventoryService "1" *-- "1..32" InventoryBucket : probes with spillover
```

#### Critical Sequence: Flash-Sale Checkout Saga with Bucket Spillover & Compensation

```mermaid
sequenceDiagram
    participant U as Shopper
    participant SM as CheckoutSessionMgr
    participant Saga as CheckoutSagaOrchestrator
    participant Inv as ShardedInventoryService
    participant Pay as PaymentService
    participant Ship as FulfillmentService

    U->>SM: POST /v1/checkout/sessions (cart)
    SM-->>U: session_id + frozen PriceSnapshot ($799.00, TTL 15m)
    U->>Saga: POST /v1/orders (session_id, token, Idempotency-Key)
    Saga->>Saga: Persist Order(RESERVING) + SagaStep(1: STARTED)

    Saga->>Inv: reserve(order_id, user_id, sku_id, qty=1)
    Inv->>Inv: Hash user_id -> Bucket 7 (empty!) -> spillover to Bucket 8
    Inv-->>Saga: RESERVED (bucket_id=8, ttl=15m)

    Saga->>Saga: Update Order(CHARGING) + SagaStep(2: STARTED)
    Saga->>Pay: charge(order_id, amount=79900, token, Idempotency-Key)

    alt Payment Approved
        Pay-->>Saga: SUCCEEDED (charge_id=ch_42)
        Saga->>Inv: commit(order_id)
        Saga->>Ship: createShipment(order_id, items)
        Ship-->>Saga: SHIPMENT_CREATED
        Saga->>Saga: Update Order(CONFIRMED)
        Saga-->>U: 200 OK (Order Confirmed)
    else Payment Declined or Timeout Confirmed Failed
        Pay-->>Saga: FAILED (insufficient_funds)
        Saga->>Saga: Update Order(COMPENSATING)
        Saga->>Inv: release(order_id)  [Idempotent Compensation]
        Inv-->>Saga: RELEASED (+1 restored to Bucket 8)
        Saga->>Saga: Update Order(CANCELLED)
        Saga-->>U: 402 Payment Failed (Stock Released)
    end
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Defeating Hot-SKU Contention: Sharded Inventory Buckets

Why does one hot SKU kill PostgreSQL? Because 10,000 transactions fighting for the same row lock serialize into a single queue, exhausting DB connections and timing out the whole site.

**Solution — Sharded Inventory Buckets:**
Before a flash sale of 10,000 phones starts, split the stock across **K = 32 independent rows** (`bucket_id = 0..31`), each holding ~312 units (stored across shards or Redis Cluster slots).

1. **Random/hashed bucket pick:** Each buyer picks a bucket (`hash(user_id) % 32` or random) and runs `UPDATE inventory_buckets SET available = available - qty WHERE sku_id = ? AND bucket_id = ? AND available >= qty`.
2. **Spillover when a bucket empties:** If Bucket 7 hits `0`, immediately probe the next non-empty bucket (tracked via a fast Redis bitmask of active buckets) so we never falsely say "Sold Out" while Bucket 19 still has stock!
3. **High-speed Redis front-end (optional):** For 100K+ TPS drops, run an atomic **Redis Lua script** across sharded keys to decrement stock in < 1 ms, then persist the reservation asynchronously via Kafka to SQL—recovering Redis from SQL + Kafka if a cache node restarts.

### 2. Checkout Saga & Compensating Actions

In microservices, Inventory, Payment, and Shipping each own their own database. You **cannot** wrap all three in one distributed 2-Phase Commit (2PC) lock—if Stripe takes 3 seconds to respond, you would freeze database locks across the whole company!

Instead, use an **Orchestrated Checkout Saga** with explicit **Compensating Actions** (undo steps):

```mermaid
flowchart LR
    Start["Create Order (PENDING)"] --> S1["1. Reserve Stock (Inventory)"]
    S1 -->|Reserved| S2["2. Charge Card (Payment)"]
    S2 -->|Paid| S3["3. Create Shipment (Warehouse)"]
    S3 -->|Created| Done["Order CONFIRMED"]
    S2 -->|Payment Failed| C1["Compensate: Release Stock"]
    S3 -->|Shipping Failed| C2["Compensate: Refund Card + Release Stock"]
    C1 --> Fail["Order CANCELLED"]
    C2 --> Fail
```

- **Forward recovery vs. backward compensation:** Notice the **pivot transaction** is *Charge Card*. Before payment succeeds, failures roll back cleanly (release stock). After payment succeeds, prefer **retrying** `Create Shipment` via a durable queue—only refunding if shipping is permanently impossible (e.g., invalid address).
- **Idempotency everywhere:** Every forward step (`reserve(order_id)`) and compensating step (`release(order_id)`) MUST be idempotent so crashed orchestrators can safely replay from the Saga Log!

### 3. Cart vs. Checkout Consistency

A classic interview mistake is **reserving inventory when a user clicks "Add to Cart."** Never do that—bots and window-shoppers would put all 10,000 phones in their carts and walk away, leaving real buyers seeing "Sold Out"!

| Stage | Consistency Level | Locks Inventory? | Why |
| :--- | :--- | :--- | :--- |
| **Product Page / Search** | Eventual (1–5s cache) | No | Massive read traffic; approximate stock badge is plenty |
| **Shopping Cart** | Eventual / High Availability | No | Shoppers leave items in carts for days; must never block real buyers |
| **Checkout / Place Order** | **Strong (Atomic Decrement)** | **Yes (TTL Reservation)** | Only real buyers committing to pay claim physical units |

### 4. Price Snapshots (Protecting In-Flight Checkouts)

Suppose a phone costs USD 799 when Alice enters checkout at 12:00:00, and the merchant raises the price to USD 899 at 12:00:05 while Alice is typing her CVV. If the Payment Service re-reads the live catalog price, you silently overcharge Alice by USD 100!

**Solution:** When Alice starts checkout, generate an immutable **Price Snapshot** (`checkout_session_id`, `sku_id`, `unit_price_cents = 79900`, `promo_code`, `expires_at = now + 15 min`), signed or stored in `checkout_sessions`. Both the Order and Payment Services read *strictly* from that frozen snapshot. If the session expires after 15 minutes, the UI refreshes and clearly notifies Alice of the new price before she pays.

---

## Easy way to remember this

Think of a **supermarket Black Friday sale with 32 cash registers**. Instead of forcing 10,000 shoppers through **one single cashier** (single-row DB lock), you stack 312 TVs behind **each of 32 lanes** (**Sharded Inventory Buckets**). Putting a TV in your shopping trolley doesn't mean you own it (**Cart = no lock**), your printed checkout receipt locks in the exact sale price (**Price Snapshot**), and if your credit card declines at the register, the cashier puts the TV right back on the shelf (**Saga Compensating Action**).

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Sharded Inventory Buckets with Spillover & Zero Overselling

```python
from concurrent.futures import ThreadPoolExecutor
import hashlib
import threading


class ShardedInventory:
    def __init__(self, sku_id, total_stock, num_buckets=8):
        self.sku_id = sku_id
        self.num_buckets = num_buckets
        base, rem = divmod(total_stock, num_buckets)
        self.buckets = [base + (1 if i < rem else 0) for i in range(num_buckets)]
        self.locks = [threading.Lock() for _ in range(num_buckets)]
        self.reservations = {}  # order_id -> (bucket_id, qty)

    def reserve(self, order_id, user_id, qty=1):
        if order_id in self.reservations:
            return True  # idempotent retry!
        start = int(hashlib.md5(user_id.encode()).hexdigest(), 16) % self.num_buckets
        # Probe preferred bucket first, then spill over to remaining buckets
        for offset in range(self.num_buckets):
            b = (start + offset) % self.num_buckets
            with self.locks[b]:
                if self.buckets[b] >= qty:
                    self.buckets[b] -= qty
                    self.reservations[order_id] = (b, qty)
                    return True
        return False  # genuinely sold out across all buckets

    def release(self, order_id):
        res = self.reservations.pop(order_id, None)
        if not res:
            return False  # idempotent release
        b, qty = res
        with self.locks[b]:
            self.buckets[b] += qty
        return True

    def total_available(self):
        return sum(self.buckets)


inv = ShardedInventory("PHONE_FLASH_1", total_stock=50, num_buckets=8)

# 200 concurrent shoppers try to buy 50 phones -> strictly 50 succeed, 0 oversell!
with ThreadPoolExecutor(max_workers=25) as pool:
    outcomes = list(pool.map(lambda i: inv.reserve(f"ord_{i}", f"user_{i}", 1), range(200)))

assert sum(outcomes) == 50
assert inv.total_available() == 0
assert all(b >= 0 for b in inv.buckets)

# Compensating release restores 1 phone cleanly
winner_id = next(iter(inv.reservations))
assert inv.release(winner_id) is True
assert inv.release(winner_id) is False  # idempotent!
assert inv.total_available() == 1
print("Lab A PASS: Sharded inventory buckets sold exact 50/50 units with 0 oversell & safe spillover")
```

### Lab B: Checkout Saga Orchestrator with Price Snapshot & Compensating Rollback

```python
class InventoryClient:
    def __init__(self, stock):
        self.available = stock
        self.reserved = {}

    def reserve(self, order_id, qty):
        if order_id in self.reserved:
            return True
        if self.available < qty:
            return False
        self.available -= qty
        self.reserved[order_id] = qty
        return True

    def release(self, order_id):
        qty = self.reserved.pop(order_id, 0)
        self.available += qty
        return qty > 0


class CheckoutSagaOrchestrator:
    def __init__(self, inventory, payment_should_fail=False):
        self.inventory = inventory
        self.payment_should_fail = payment_should_fail
        self.orders = {}
        self.shipments = []

    def place_order(self, order_id, price_snapshot_cents, qty=1):
        self.orders[order_id] = {
            "status": "RESERVING", "charged_cents": 0, "snapshot_cents": price_snapshot_cents
        }
        # Step 1: Reserve inventory
        if not self.inventory.reserve(order_id, qty):
            self.orders[order_id]["status"] = "OUT_OF_STOCK"
            return self.orders[order_id]

        # Step 2: Charge payment using FROZEN snapshot price (immune to live catalog edits!)
        self.orders[order_id]["status"] = "CHARGING"
        if self.payment_should_fail:
            # Compensating Action: undo Step 1 cleanly!
            self.inventory.release(order_id)
            self.orders[order_id]["status"] = "CANCELLED_PAYMENT_FAILED"
            return self.orders[order_id]

        self.orders[order_id]["charged_cents"] = price_snapshot_cents * qty

        # Step 3: Create shipment
        self.shipments.append({"order_id": order_id, "qty": qty})
        self.orders[order_id]["status"] = "CONFIRMED"
        return self.orders[order_id]


inv = InventoryClient(stock=5)
live_catalog_price = 79900  # $799.00

# Freeze snapshot at checkout start; merchant raises live price to $899.00 mid-checkout!
snapshot_price = live_catalog_price
live_catalog_price = 89900

# Case 1: Happy path charges frozen $799.00 snapshot and deducts stock
ok_saga = CheckoutSagaOrchestrator(inv, payment_should_fail=False)
res1 = ok_saga.place_order("ord_1", snapshot_price, qty=2)
assert res1["status"] == "CONFIRMED" and res1["charged_cents"] == 159800
assert inv.available == 3

# Case 2: Card declines -> Saga automatically compensates and restores stock!
fail_saga = CheckoutSagaOrchestrator(inv, payment_should_fail=True)
res2 = fail_saga.place_order("ord_2", snapshot_price, qty=2)
assert res2["status"] == "CANCELLED_PAYMENT_FAILED"
assert inv.available == 3  # stock restored completely!
print("Lab B PASS: Checkout Saga honored frozen Price Snapshot & compensated failed payment cleanly")
```

### 3 quick variations to try

1. **Multi-item basket reservation:** Extend `ShardedInventory` so an order with 2 different SKUs reserves both or rolls back the first if the second is out of stock.
2. **Reservation TTL reaper:** Add an `expires_at` timestamp to each reservation so if the orchestrator crashes mid-flight before charging payment, a sweeper automatically releases the stock after 10 minutes.
3. **Active bucket bitmask:** Track non-empty buckets in an integer bitmask so spillover probes skip empty buckets in `O(1)` time instead of scanning all `K` locks.

---

## 5 Tough Staff-Level Interviewer Follow-Up Q&As

1. **With Sharded Inventory Buckets, what if a customer wants to buy `qty = 5`, Bucket 1 has `3`, and Bucket 2 has `2`?**  
   In a flash sale, most platforms enforce `max_qty_per_user = 1` or `2` (which also stops scalpers!). When bulk multi-unit orders are allowed, either merge stock across two buckets in sorted bucket-ID order (deadlock-free) during the final 1% of inventory, or run a background **bucket rebalancer** that consolidates tiny leftover counts into fewer buckets as stock runs low.

2. **What if the Saga Orchestrator crashes right *after* reserving stock and *before* calling Payment?**  
   Persist every Saga state transition (`RESERVING → CHARGING → CONFIRMED`) in the `orders` database before moving to the next step. A background **Saga Recovery Worker** scans for orders stuck in non-terminal states past their timeout, checks the idempotent Payment Service status, and either resumes forward or runs the `release_stock(order_id)` compensation.

3. **Why use an Orchestrated Saga instead of a Choreographed (event-driven) Saga for checkout?**  
   Choreography (services reacting to each other's Kafka events with no central coordinator) gets hard to trace, debug, and change when a checkout spans 6+ steps (inventory, coupons, gift cards, fraud, payment, shipping). A dedicated **Checkout Saga Orchestrator** keeps the entire state machine in one clean, observable place with straightforward retries and timeouts.

4. **How do we stop a flash-sale SKU from starving regular everyday checkout traffic?**  
   Use **Bulkhead Isolation**: isolate flash-sale SKUs into dedicated Redis shards, separate worker pools, and dedicated rate-limited queues (plus an edge Waiting Room if needed). That way, even if 500,000 people hammer one promotional phone, someone buying toothpaste checks out in 150 ms without noticing.

5. **If we decrement stock in Redis Lua for speed and sync to PostgreSQL asynchronously, what happens if Redis crashes before flushing to PostgreSQL?**  
   Never rely on raw un-replicated Redis RAM alone! Use Redis **AOF (`appendfsync always` or `everysec`)** paired with an **immediate synchronous write to a durable Kafka/log partition** (or sharded SQL for < 20K TPS), and run a reconciliation job comparing confirmed orders against remaining bucket counts. For ultra-high-value luxury items, keep the sharded SQL database directly on the synchronous path.

---

## 30-second chapter cheat sheet

- **Hot-SKU bottleneck:** One single SQL inventory row dies around ~2,000 TPS; split flash-sale stock into **Sharded Inventory Buckets** (`(sku_id, bucket_id)`) with empty-bucket spillover.
- **Cart vs. Checkout:** Never lock inventory on "Add to Cart" (AP/eventual); reserve stock atomically only on "Place Order" (CP/strong).
- **Multi-service checkout:** Replace brittle distributed 2PC locks with an **Orchestrated Checkout Saga** (`Reserve → Charge → Ship`) backed by idempotent **Compensating Actions** (`Release Stock`, `Refund`).
- **Price Snapshots:** Freeze product prices in a short-lived `checkout_session` so live merchant price edits never silently overcharge in-flight buyers.
- **Isolation:** Put flash-sale SKUs behind bulkheads and rate limits so normal catalog checkouts stay unaffected.

**Next chapter — Practice 18 — Design a Real-Time Metrics & Monitoring System (Datadog / Prometheus).**

---

## Technical References

- [Chris Richardson (Microservices.io): The Saga Pattern for Distributed Transactions](https://microservices.io/patterns/data/saga.html)
- [Amazon Builders' Library: Implementing Health Checks, Bulkheads, and Overload Control](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- [Redis Documentation: Atomicity with Lua Scripting for Inventory Counters](https://redis.io/docs/latest/develop/interact/programmability/eval-intro/)
- [Shopify Engineering: Surviving Flash Sales at Scale](https://shopify.engineering/surviving-flashes-of-high-write-concurrency-using-scriptable-load-balancers)
- [Martin Kleppmann: Designing Data-Intensive Applications — Consistency & Transactions](https://dataintensive.net/)
