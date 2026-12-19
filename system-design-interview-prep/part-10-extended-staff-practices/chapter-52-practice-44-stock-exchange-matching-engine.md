# Chapter 52 — Practice 44 — Design a Stock Exchange & Low-Latency Order Matching Engine

*System Design Interview Preparation: From Zero to Offer · Part 10 — Extended Staff & Principal Practice Projects (Level 4)*  
**Bhawani Shanker**

> **Where we are:** Step 52 of 60 · Practice 44 of 50 (Level 4 — Staff & Principal) · Previously: Multi-Tenant SaaS Billing & Usage Metering Engine · Now: Stock Exchange & Low-Latency Order Matching Engine · Next: Real-Time Fraud Detection & Risk Scoring Engine  
> **One-sentence big idea:** Throw out databases and mutexes on the hot path—feed every order through an **Event Sequencer Ring Buffer** into a **single-threaded deterministic in-memory Order Book** per symbol, mirrored to a hot standby via deterministic replay.

---

## Step 1 (R): Clarifying Requirements

A stock exchange is the ultimate low-latency, zero-error system design problem. In the first three minutes, nail down order types, fairness rules, and failure guarantees.

**Functional requirements:**
- **Place & cancel orders:** Brokers submit **Limit Orders** (buy/sell at a specific price or better), **Market Orders** (fill immediately at best available price), and **Cancel / Replace** requests.
- **Price-Time Priority (FIFO) matching:** Best price always wins (highest bid, lowest ask); ties at the same price are filled strictly in arrival order.
- **Execution reports:** Send immediate fill or ack confirmations back to the submitting broker.
- **Real-time market data:** Broadcast **L1** (best bid/ask), **L2** (aggregated depth per price), and **L3** (every order event) feeds to market participants.
- **Pre-trade risk checks:** Reject fat-finger prices, over-limit order sizes, or insufficient buying power *before* orders enter the matching engine.

**Non-functional requirements:**
- **Ultra-low deterministic latency:** `< 100 µs` (0.1 ms) p99 inside the matching engine; `< 1 ms` gateway-to-gateway.
- **Zero lost trades & strict fairness:** Every accepted order gets a globally ordered sequence number; zero double-fills and 100% regulatory auditability.
- **Sub-second failover:** Survive an active matching engine crash in `< 500 ms` with zero lost state (`RPO = 0`).

**Out of scope:** Post-trade T+1 bank clearing/settlement (DTCC), options/derivatives pricing, and retail mobile UIs.

---

## Step 2 (E): Back-of-the-Envelope Math

Exchanges have spiky traffic—the first and last 5 minutes of the trading day drive massive bursts:

- **Listed symbols:** ~10,000 stocks (top 50 symbols like AAPL, NVDA, SPY drive ~40% of total volume).
- **Daily order flow:** 500 million order messages/day (new orders, cancels, modifies) across a 6.5-hour session (23,400 sec) ≈ **21,000 msgs/sec** average.
- **Market open/close peak (20×):** **400,000–500,000 msgs/sec** globally; ~50,000 msgs/sec on the hottest single symbol.
- **Memory footprint:** Assume 20 million active resting orders × ~128 bytes/node ≈ **2.6 GB RAM** total across all symbols! The entire exchange fits comfortably in RAM.
- **Event journal storage:** 500M events/day × 128 bytes binary struct ≈ **64 GB/day** (~16 TB/year for 250 trading days).

**Math takeaway:** One single-threaded C++/Java/Rust matching loop processes **500K–1M operations/sec** with `< 20 µs` latency and zero lock contention. Partitioning symbols across ~16–32 matching engine shards easily handles peak market open bursts.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design

### Core Trading & Market Data APIs

Institutional brokers connect over persistent binary TCP/FIX sessions, while analytics/UI clients use REST/WebSockets:

| Protocol / Endpoint | Message / Parameters | Response / Output | Purpose |
| :--- | :--- | :--- | :--- |
| **FIX `35=D` / Binary `NEW`** | `{ cl_ord_id, symbol, side, type, price_ticks, qty }` | `35=8 ExecutionReport (NEW / FILLED)` | Submit a Limit or Market order |
| **FIX `35=F` / Binary `CANCEL`** | `{ orig_cl_ord_id, order_id, symbol }` | `35=8 ExecutionReport (CANCELED)` | Cancel an open resting order in `O(1)` |
| **UDP Multicast `ITCH/L3`** | `{ seq_id, symbol, event_type, price, qty }` | Fire-and-forget multicast datagram | Ultra-fast L1/L2/L3 market data broadcast |
| `GET /v1/market/{symbol}/l2` | `?depth=20` | `200 { seq_id, bids[], asks[] }` | Snapshot recovery after UDP packet drop |

### High-Level Architecture

```mermaid
flowchart LR
    B["Broker FIX/Binary Gateways"] --> RM["Pre-Trade Risk Manager"]
    RM --> IS["Inbound Event Sequencer (Ring Buffer + Journal)"]
    IS --> ME1["Matching Engine Active (Single Thread / Symbol Shard)"]
    IS --> ME2["Matching Engine Hot Standby (Deterministic Replay)"]
    ME1 --> OS["Outbound Event Sequencer"]
    OS --> ER["Execution Report Gateway"]
    OS --> MD["Market Data Publisher (L1/L2/L3 UDP Multicast)"]
    OS --> DB[("Async Clearing & Regulatory Audit DB")]
```

**Why this pipeline is insanely fast:** Brokers terminate TLS/FIX at the **Gateway**, pass a quick in-memory **Risk Check**, and push a tiny fixed-width binary command into the **Inbound Event Sequencer**. The sequencer stamps a strictly monotonic `seq_id`, appends to a sequential memory-mapped journal, and replicates simultaneously to the **Active** and **Hot Standby** Matching Engines. Neither engine touches a database or network socket during matching—only the **Outbound Sequencer** fans out fills, market data, and async SQL persistence.

### UML Design

#### Order Book & Matching Engine Class Diagram

```mermaid
classDiagram
    class EventSequencer {
        -long nextSeqId
        -RingBuffer ringBuffer
        +append(command) long
        +replayFrom(seqId) Iterator
    }
    class MatchingEngine {
        -int shardId
        -Map~string, OrderBook~ books
        -boolean isActive
        +onSequencedEvent(event) List~OutEvent~
    }
    class OrderBook {
        -string symbol
        -SortedMap~long, PriceLevel~ bids
        -SortedMap~long, PriceLevel~ asks
        -Map~long, OrderNode~ orderIndex
        +addLimit(order) List~Trade~
        +cancel(orderId) bool
        +topOfBook() L1Quote
    }
    class PriceLevel {
        +long priceTicks
        +long totalQty
        +OrderNode head
        +OrderNode tail
        +appendTail(node) void
        +remove(node) void
    }
    class OrderNode {
        +long orderId
        +long accountId
        +long priceTicks
        +long remainingQty
        +OrderNode prev
        +OrderNode next
    }
    EventSequencer --> MatchingEngine : feeds strict order
    MatchingEngine --> OrderBook : owns per symbol
    OrderBook --> PriceLevel : sorted by price
    PriceLevel --> OrderNode : FIFO doubly-linked list
```

#### Critical Path Sequence Diagram (Active + Standby Deterministic Matching)

```mermaid
sequenceDiagram
    participant Br as Broker
    participant GW as FIX Gateway + Risk
    participant Seq as Inbound Sequencer
    participant Act as Matching Engine (Active)
    participant Stb as Matching Engine (Standby)
    participant Out as Outbound Sequencer & Multicast

    Br->>GW: NewOrderSingle (BUY AAPL 100 @ $185.00)
    GW->>GW: In-memory risk & collar check (< 5 us)
    GW->>Seq: Append command
    Seq->>Seq: Stamp seq_id=9001 + journal write
    par Parallel Deterministic Feed
        Seq->>Act: Event(seq_id=9001, BUY AAPL 100 @ 18500)
        Seq->>Stb: Event(seq_id=9001, BUY AAPL 100 @ 18500)
    end
    Act->>Act: Match vs Best Ask in RAM (< 15 us)
    Stb->>Stb: Execute identical match in RAM (suppress output)
    Act->>Out: Trade(seq=9001, qty=100, px=18500)
    Out-->>Br: ExecutionReport (FILLED)
    Out--)Br: UDP Multicast L2/L3 Update (seq=9001)
```

### Detailed Database & Storage Schema Design

The hot path uses a **binary append-only sequencer log**, while post-trade audit, compliance, and clearing consume the outbound stream into **PostgreSQL**. Never store stock prices as floats—store **integer price ticks** (e.g., `$185.0250` = `1850250` in `0.0001` sub-penny ticks).

#### Entity-Relationship Diagram (Post-Trade Clearing & Audit Store)

```mermaid
erDiagram
    ACCOUNTS ||--o{ ORDERS : "submits"
    ORDERS ||--o{ EXECUTIONS : "buy_order / sell_order"
    EVENT_JOURNAL ||--o{ EXECUTIONS : "deterministically produces"

    ACCOUNTS {
        bigint account_id PK
        varchar broker_code
        bigint buying_power_ticks
        bigint max_order_qty
        varchar status
    }
    ORDERS {
        bigint order_id PK
        bigint inbound_seq_id UK
        bigint account_id FK
        varchar symbol
        char side
        varchar order_type
        bigint price_ticks
        bigint orig_qty
        bigint filled_qty
        varchar status
    }
    EXECUTIONS {
        bigint trade_id PK
        bigint outbound_seq_id UK
        varchar symbol
        bigint buy_order_id FK
        bigint sell_order_id FK
        bigint exec_price_ticks
        bigint exec_qty
        bigint engine_ts_ns
    }
    EVENT_JOURNAL {
        bigint seq_id PK
        smallint shard_id
        smallint msg_type
        bytea payload_bytes
        bigint sequencer_ts_ns
    }
```

#### Binary Event Sequencer Log Layout (Hot Path — Partitioned by `shard_id`)

| Field | Size | Partition / Ordering Role | Purpose |
| :--- | :--- | :--- | :--- |
| `shard_id` | 2 bytes | **Partition Key** (`hash(symbol) % N`) | Isolates hot symbols onto dedicated CPU cores |
| `seq_id` | 8 bytes | **Strict Monotonic Sort Key** | Global causal ordering; drives gap detection & replay |
| `sequencer_ts_ns` | 8 bytes | Deterministic timestamp | Matching engine uses THIS clock, never `System.now()` |
| `msg_type` | 1 byte | `1=NEW, 2=CANCEL, 3=MODIFY` | Fixed dispatch switch with zero JSON/XML parsing |
| `payload` | 64 bytes | Fixed C-struct (`order_id, symbol_id, px, qty`) | Fits cleanly in 2 CPU L1 cache lines (64B each) |

#### Post-Trade Regulatory Audit & Clearing DDL (PostgreSQL — Async Outbound Consumer)

```sql
CREATE TABLE orders (
    order_id        BIGINT      PRIMARY KEY,
    inbound_seq_id  BIGINT      NOT NULL UNIQUE,
    account_id      BIGINT      NOT NULL,
    symbol          VARCHAR(12) NOT NULL,
    side            CHAR(1)     NOT NULL CHECK (side IN ('B', 'S')),
    order_type      VARCHAR(8)  NOT NULL CHECK (order_type IN ('LIMIT', 'MARKET')),
    price_ticks     BIGINT      NOT NULL CHECK (price_ticks >= 0),
    orig_qty        BIGINT      NOT NULL CHECK (orig_qty > 0),
    filled_qty      BIGINT      NOT NULL DEFAULT 0 CHECK (filled_qty <= orig_qty),
    status          VARCHAR(16) NOT NULL, -- NEW, PARTIAL, FILLED, CANCELED
    created_at_ns   BIGINT      NOT NULL
);

CREATE INDEX idx_orders_account_symbol ON orders (account_id, symbol, order_id DESC);

CREATE TABLE executions (
    trade_id          BIGINT      PRIMARY KEY,
    outbound_seq_id   BIGINT      NOT NULL UNIQUE,
    symbol            VARCHAR(12) NOT NULL,
    buy_order_id      BIGINT      NOT NULL REFERENCES orders(order_id),
    sell_order_id     BIGINT      NOT NULL REFERENCES orders(order_id),
    exec_price_ticks  BIGINT      NOT NULL CHECK (exec_price_ticks > 0),
    exec_qty          BIGINT      NOT NULL CHECK (exec_qty > 0),
    engine_ts_ns      BIGINT      NOT NULL
);

CREATE INDEX idx_exec_symbol_seq ON executions (symbol, outbound_seq_id DESC);
```

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs

### 1. Why Databases & Multi-Threaded Locks Fail on the Hot Path

A relational database takes **1–5 ms** just for network RTT, SQL parsing, B-tree traversal, and `fsync` WAL commits. Worse, putting 32 threads on one order book causes **mutex contention and CPU cache-line bouncing** across cores—making 32 threads *slower* than 1 pinned thread!

- **The fix:** Pin **one single thread per CPU core** to own a shard of symbols (e.g., Shard 0 owns `AAPL`, Shard 1 owns `NVDA`). Zero locks, zero context switches, and L1/L2 CPU caches stay blazing hot.

### 2. Single-Threaded Deterministic In-Memory Order Book

How do we achieve **Price-Time Priority (FIFO)** with `O(1)` cancels (90%+ of exchange traffic is cancels from market makers)? Combine three structures inside each `OrderBook`:
1. **Price Levels Map (Bids descending, Asks ascending):** Tracks active price levels and exposes `best_bid` and `best_ask` in `O(1)` (cached pointer) or `O(log P)` when a level empties.
2. **Doubly-Linked List per `PriceLevel`:** New orders append to `tail` in `O(1)`; matching pops from `head` in `O(1)` (strict FIFO time priority!).
3. **Hash Map (`order_id -> OrderNode`):** Canceling any resting order looks up its node in `O(1)` and unlinks `node.prev <-> node.next` in `O(1)` without scanning the book.

### 3. Event Sequencer & Ring Buffer (LMAX Disruptor Pattern)

Inspired by the **LMAX Disruptor**, the sequencer pre-allocates a fixed-size circular array (**Ring Buffer**) in contiguous RAM at startup.
- **No dynamic allocation = zero GC pauses:** Events overwrite old ring slots instead of allocating objects on the heap.
- **Mechanical sympathy:** Padding sequence counters avoids **false sharing** between producer and consumer CPU cores.
- **Single source of truth:** Because every input is sequenced before matching, you can replay the entire trading day on any machine and verify every single penny matched.

### 4. Active-Standby Deterministic Replay (Sub-Second Failover)

| Failover Strategy | Failover Time | Hot-Path Overhead | Consistency Guarantee |
| :--- | :--- | :--- | :--- |
| **Write-through to SQL / Distributed Lock** | 5–30 seconds | Huge (`+5 ms` per order) | Strong, but misses latency SLA |
| **Active-Standby Deterministic Replay** | **< 200 ms** | **Near zero** (async multicast/Aeron stream) | **Exact byte-for-byte state match** |

**Rule of determinism:** The matching engine must be a pure state machine—no `time.now()`, no random IDs, no HashMap iteration order dependencies. It uses **only** `event.seq_id` and `event.sequencer_ts_ns`. If Active dies, Standby already holds the exact same in-memory order book up to the last sequenced event and simply flips `isActive = True`!

### 5. Market Data L1 / L2 / L3 Multicast Fan-Out

High-frequency trading firms cannot poll a REST API—they need fair, simultaneous delivery:
- **L1:** Best bid price/size + best ask price/size (top of book).
- **L2:** Aggregated total quantity at the top 10–20 price levels.
- **L3:** Full order-by-order stream (`ADD`, `MODIFY`, `CANCEL`, `TRADE`).
- **UDP Multicast + Gap Recovery:** One multicast packet reaches 500 colocated brokers simultaneously at identical wire speed (fairness!). Because UDP can drop packets, every message carries `outbound_seq_id`. If a broker jumps from `seq=500` to `seq=502`, it requests missing packet `501` over a separate TCP **Retransmission / Snapshot** channel.

---

## Easy way to remember this

Think of an **air traffic control tower with a single runway per airline**. Every plane gets a **numbered boarding ticket** from the Sequencer, lands **one at a time** on a lock-free runway (single-threaded Order Book), while an identical **shadow tower** replays every ticket in lockstep ready to take over in a heartbeat.

---

## Hands-On Labs

Both labs use Python 3's standard library only.

### Lab A: Price-Time Priority (FIFO) In-Memory Order Book with O(1) Cancel

```python
class OrderNode:
    def __init__(self, order_id, side, price, qty):
        self.order_id = order_id
        self.side = side      # "B" or "S"
        self.price = price    # integer ticks
        self.qty = qty
        self.prev = None
        self.next = None


class PriceLevel:
    def __init__(self, price):
        self.price = price
        self.total_qty = 0
        self.head = None
        self.tail = None

    def append(self, node):
        node.prev = self.tail
        node.next = None
        if self.tail:
            self.tail.next = node
        else:
            self.head = node
        self.tail = node
        self.total_qty += node.qty

    def remove(self, node):
        if node.prev:
            node.prev.next = node.next
        else:
            self.head = node.next
        if node.next:
            node.next.prev = node.prev
        else:
            self.tail = node.prev
        self.total_qty -= node.qty


class OrderBook:
    def __init__(self, symbol):
        self.symbol = symbol
        self.bids = {}        # price -> PriceLevel
        self.asks = {}        # price -> PriceLevel
        self.order_index = {} # order_id -> OrderNode (O(1) cancel!)
        self.trades = []

    def add_limit(self, order_id, side, price, qty):
        incoming = OrderNode(order_id, side, price, qty)
        opp_book = self.asks if side == "B" else self.bids

        while incoming.qty > 0 and opp_book:
            best_px = min(opp_book) if side == "B" else max(opp_book)
            if (side == "B" and incoming.price < best_px) or (side == "S" and incoming.price > best_px):
                break
            level = opp_book[best_px]
            maker = level.head
            fill_qty = min(incoming.qty, maker.qty)
            incoming.qty -= fill_qty
            maker.qty -= fill_qty
            level.total_qty -= fill_qty
            self.trades.append((order_id, maker.order_id, best_px, fill_qty))
            if maker.qty == 0:
                level.remove(maker)
                del self.order_index[maker.order_id]
                if level.head is None:
                    del opp_book[best_px]

        if incoming.qty > 0:
            own_book = self.bids if side == "B" else self.asks
            if price not in own_book:
                own_book[price] = PriceLevel(price)
            own_book[price].append(incoming)
            self.order_index[order_id] = incoming

    def cancel(self, order_id):
        node = self.order_index.pop(order_id, None)
        if not node:
            return False
        own_book = self.bids if node.side == "B" else self.asks
        level = own_book[node.price]
        level.remove(node)
        if level.head is None:
            del own_book[node.price]
        return True

    def l2_snapshot(self):
        b = [(p, self.bids[p].total_qty) for p in sorted(self.bids, reverse=True)]
        a = [(p, self.asks[p].total_qty) for p in sorted(self.asks)]
        return {"bids": b, "asks": a}


book = OrderBook("AAPL")
book.add_limit(1, "S", 18500, 50)   # First at 18500 (FIFO head)
book.add_limit(2, "S", 18500, 100)  # Second at 18500
book.add_limit(3, "S", 18510, 75)   # Worse ask price
assert book.cancel(2) is True       # O(1) cancel middle/tail order
book.add_limit(4, "B", 18510, 80)   # Crosses 50 @ 18500, then 30 @ 18510!

assert book.trades == [(4, 1, 18500, 50), (4, 3, 18510, 30)]
assert book.l2_snapshot() == {"bids": [], "asks": [(18510, 45)]}
print("Lab A PASS: Price-time FIFO matching & O(1) cancel verified!", book.trades)
```

### Lab B: Deterministic Event Sequencer & Active-Standby Failover Replay

```python
class DeterministicEngine:
    def __init__(self, name, active=True):
        self.name = name
        self.active = active
        self.last_seq = 0
        self.bids = {}  # price -> list of [order_id, qty]
        self.asks = {}
        self.outbox = []

    def apply(self, seq_id, cmd):
        assert seq_id == self.last_seq + 1, "Sequence gap detected!"
        self.last_seq = seq_id
        op, oid, side, px, qty = cmd
        if op == "NEW":
            opp = self.asks if side == "B" else self.bids
            while qty > 0 and opp:
                best = min(opp) if side == "B" else max(opp)
                if (side == "B" and px < best) or (side == "S" and px > best):
                    break
                maker = opp[best][0]
                fill = min(qty, maker[1])
                qty -= fill
                maker[1] -= fill
                if self.active:
                    self.outbox.append((seq_id, "TRADE", oid, maker[0], best, fill))
                if maker[1] == 0:
                    opp[best].pop(0)
                    if not opp[best]:
                        del opp[best]
            if qty > 0:
                own = self.bids if side == "B" else self.asks
                own.setdefault(px, []).append([oid, qty])

    def state_fingerprint(self):
        return (self.last_seq, sorted(self.bids.items()), sorted(self.asks.items()))


sequencer_log = []
active = DeterministicEngine("active", active=True)
standby = DeterministicEngine("standby", active=False)

events = [
    ("NEW", 101, "S", 1000, 40),
    ("NEW", 102, "B", 1000, 25),
    ("NEW", 103, "B", 995, 60),
    ("NEW", 104, "S", 995, 50),  # Will run after failover!
]

# Process first 3 events on both Active & Standby
for i, cmd in enumerate(events[:3], start=1):
    sequencer_log.append((i, cmd))
    active.apply(i, cmd)
    standby.apply(i, cmd)

# Verify bit-for-bit identical in-memory state before crash!
assert active.state_fingerprint() == standby.state_fingerprint()

# Simulate Active crash -> promote Standby instantly!
active.active = False
standby.active = True
standby.apply(4, events[3])

assert standby.outbox == [(4, "TRADE", 104, 103, 995, 50)]
assert standby.bids == {995: [[103, 10]]} and standby.asks == {1000: [[101, 15]]}
print("Lab B PASS: Deterministic Active-Standby failover matched bit-for-bit!", standby.outbox)
```

### 3 quick variations to try

1. **Self-Trade Prevention (STP):** Add `account_id` to `OrderNode` and cancel the resting maker order if `incoming.account_id == maker.account_id`.
2. **Market Orders & IOC (Immediate-or-Cancel):** Support `order_type="IOC"` so any unfilled remainder is immediately canceled instead of resting on the book.
3. **UDP Multicast Gap Recovery:** Skip `seq_id = 3` on a market data subscriber and trigger a mock TCP snapshot + replay from `sequencer_log`.

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **What if one mega-symbol (like NVDA or SPY on earnings day) saturates a single matching engine shard?**  
   Never split one symbol across two threads—that reintroduces locks! Instead, **isolate the hot symbol onto its own dedicated CPU core** (move other symbols off its shard), use kernel-bypass networking (DPDK/Solarflare), and offload pre-trade risk, FIX parsing, and L2 aggregation to separate cores so the matching core does *only* pointer arithmetic.

2. **How do you prevent a buggy trading algorithm from crashing the market with a "fat-finger" order (e.g., selling AAPL at \$1 instead of \$185)?**  
   Enforce **pre-trade price collars** at the Risk Manager (reject orders > ±5% from the reference price), per-order notional caps, and **exchange-wide LULD (Limit Up–Limit Down) circuit breakers** that pause matching for 5 minutes if a stock moves violently.

3. **How does the system handle Self-Trade Prevention (wash trading)?**  
   Every order carries a `firm_id` / `stp_group_id`. During matching, before generating a fill, the engine checks if `incoming.stp_group_id == maker.stp_group_id`. Depending on the broker's flag (`Cancel-Newest`, `Cancel-Oldest`, or `Cancel-Both`), it cancels the conflicting order deterministically inside the same sequenced step.

4. **What if the Inbound Event Sequencer itself crashes?**  
   Run the Inbound Sequencer as a **3-node Raft/Aeron consensus cluster** (using low-latency RDMA/kernel-bypass replication) across availability zones in the same datacenter. Only once a quorum (2 of 3) persists `seq_id` to memory-mapped NVMe/battery-backed RAM does the sequencer release the event to the matching engine.

5. **How do you recover a broker that missed UDP multicast market data packets?**  
   Every UDP packet has a strict `outbound_seq_id`. A broker detecting a gap calls a separate **TCP Retransmission Server** for small gaps (< 100 messages) or pulls a fresh **L2/L3 Snapshot** stamped with `as_of_seq_id`, buffers live UDP messages with `seq_id > as_of_seq_id`, and merges them cleanly.

---

## 30-second chapter cheat sheet

- **Hot-path rule:** Zero SQL databases, zero mutexes, zero GC pauses—**one single-threaded deterministic matching engine per symbol shard**.
- **Data structure:** **Sorted price levels + doubly-linked FIFO queues + `order_id` hash map** gives Price-Time Priority with `O(1)` cancels.
- **Event Sequencer (LMAX Disruptor):** Pre-allocated Ring Buffer stamps strict `seq_id` and `sequencer_ts_ns` so every trade is deterministic and auditable.
- **High availability:** **Active-Standby deterministic replay** keeps a hot shadow book in RAM for `< 200 ms` failover with `RPO = 0`.
- **Market data:** Broadcast **L1/L2/L3 via UDP Multicast** for fair simultaneous delivery, backed by TCP snapshot/gap recovery.

**Next chapter — Practice 45 — Design a Real-Time Fraud Detection & Risk Scoring Engine.**

---

## Technical References

- [Martin Fowler: The LMAX Architecture](https://martinfowler.com/articles/lmax.html)
- [LMAX Disruptor High-Performance Inter-Thread Messaging Library](https://lmax-exchange.github.io/disruptor/)
- [FIX Trading Community: FIX Protocol Technical Standards](https://www.fixtrading.org/standards/)
- [Nasdaq Trader: TotalView-ITCH Market Data Protocol Specification](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHspecification.pdf)
- [Aeron: Efficient Reliable UDP Unicast, Multicast, and IPC Message Transport](https://aeron.io/)
