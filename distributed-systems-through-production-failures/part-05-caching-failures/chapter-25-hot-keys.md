# Chapter 25 — One Popular Product Overloaded a Redis Node

*Distributed Systems Through Production Failures · Part 5 — Caching Failures*  
**Bhawani Shanker**

At 11:02 UTC an electronics retailer releases a limited-edition colorway of a flagship phone, `sku-48218`. The product cache hit rate sits at 99.98%. The origin catalog database barely registers the launch.

Two minutes later, shoppers browsing coffee grinders, winter jackets and AA batteries start seeing gateway timeouts. The storefront dashboard shows eight Redis Cluster primaries averaging 18% CPU.

“The cluster has 82% headroom. Why are unrelated product pages timing out?”

“Open the per-shard view. Shard 4 is at 100% CPU and saturating its ten-gigabit link on a single key.”

This fictional incident examines a hot-key failure in a sharded cache. Unlike a cache stampede, the value never expires and the origin never rebuilds it. Every caller receives a valid hit until one shard runs out of CPU and network bandwidth. The examples use synthetic measurements. The labs demonstrate hash-slot skew with key salting and a bounded in-process L1 cache with event-driven invalidation.

## 1. Eight shards, one hash slot

A retail storefront serves product detail pages through 60 stateless catalog API pods backed by an eight-shard Redis Cluster and a PostgreSQL catalog database. Redis Cluster partitions its 16,384 hash slots evenly across the eight primaries—2,048 slots per shard. Each primary runs a single main command thread on a host with a 10 Gbps network interface and one asynchronous replica for failover.

The storefront’s CDN caches static marketing assets, while the catalog API fetches the serialized product document from Redis on every page load so that promotional badges, regional pricing and stock indicators stay current.

```mermaid
flowchart TD
    S[Shoppers] --> E[Edge gateway]
    E --> A[60 Catalog API pods]
    A --> R{CRC16 mod 16384}
    R -->|Slots 0 to 6143| S1[(Shards 1 to 3)]
    R -->|Slot 7669 and 2047 peers| S4[(Shard 4 saturated)]
    R -->|Slots 8192 to 16383| S5[(Shards 5 to 8)]
    A -->|0.02% Miss| DB[(Catalog database)]
```

The key `product:sku-48218:detail` hashes under Redis Cluster’s CRC16 algorithm to slot `7669`, which belongs to Shard 4 (slots `6144` through `8191`). Its cached value is an 18 KB JSON document containing full technical specifications, localized copy, variant metadata, image URLs and current price.

### Calculate the shard ceiling

A 10 Gbps network interface carries at most 1,250 MB/s on the wire, or roughly 1,100 MB/s of usable application payload after TCP, IP and RESP framing overhead. On a single thread, copying large responses into client socket buffers also competes with command parsing and epoll scheduling.

At 75,000 `GET` requests per second for `product:sku-48218:detail`:

\[
\text{Egress rate} = 75{,}000\ \text{req/s} \times 18\ \text{KB} = 1{,}350\ \text{MB/s} \approx 10.8\ \text{Gbps}.
\]

One key demands more outbound bandwidth than Shard 4’s physical interface can transmit. Meanwhile the other seven shards share roughly 14,000 requests per second for the rest of the catalog—about 36 MB/s per shard, or less than 3% of each link.

Doubling the cluster from eight shards to sixteen leaves slot `7669` on one primary. Adding shards redistributes distinct keys. It cannot split a single key’s request rate across two primaries.

## 2. The launch that saturated one eighth of the cluster

At 11:02:00 UTC a push notification reaches 1.4 million mobile subscribers. Tens of thousands of shoppers open `sku-48218` simultaneously and refresh the page waiting for the buy button to activate.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 10:55 | All eight shards sit below 12% CPU; cache hit rate is 99.9% | Confirm pre-launch catalog warmup |
| 11:02 | Push notification lands; reads for `sku-48218` climb past 65,000 req/s | Monitor cluster overview dashboard |
| 11:03 | Shard 4 main-thread CPU reaches 99% and TX queues begin dropping packets | Inspect per-shard metrics instead of cluster averages |
| 11:04 | Product pages for unrelated SKUs in slots `6144–8191` exceed the 150 ms read timeout | Check whether the catalog database is degraded |
| 11:07 | On-call triggers a live slot migration of slot `7669` to Shard 7 | Saturation follows the slot to Shard 7 within seconds |
| 11:11 | Engineering runs `redis-cli --hotkeys` on the Shard 7 replica and isolates `product:sku-48218:detail` | Confirm single hot key and 18 KB payload size |
| 11:15 | Feature flag enables a 3-second bounded in-process L1 cache on catalog API pods | Observe Shard 7 egress drop from 1.1 GB/s to 45 MB/s |
| 11:22 | Unrelated checkout and browsing error rates return to baseline | Audit price and stock freshness across the fleet |

During the peak at 11:04 UTC, the operator captures telemetry from the saturated primary and its replica:

```text
# Shard 4 (slots 6144-8191) sampled over 10s window at 11:04 UTC
main_thread_cpu_pct=99.4   nic_tx_gbps=9.68   nic_tx_drops_per_sec=1420
instantaneous_ops_per_sec=68400
instantaneous_output_kbps=1184200
client_recent_max_output_buffer=33554432
keyspace_hit_ratio=0.9998  evicted_keys=0

# redis-cli --hotkeys (executed against Shard 4 replica with allkeys-lfu)
[00.00%] Hot key 'product:sku-48218:detail' found (lfu_counter=255)
MEMORY USAGE product:sku-48218:detail  ->  (integer) 18624
```

### Collateral damage across unrelated products

Because Shard 4 owns one eighth of the hash-slot ring, roughly 12.5% of the retailer’s catalog shares its event loop and network queue. When `product:sku-48218:detail` fills the primary’s socket send buffers, a 400-byte lookup for a coffee grinder waits behind thousands of 18 KB replies.

Catalog API pods time out after 150 ms and automatically retry twice against the same shard. Retries push offered load even higher, exhaust per-pod Redis connection pools, and spill errors into cart validation calls that never requested `sku-48218`. Over twelve minutes of degradation, checkout conversion across unrelated categories drops by 11% while the origin database remains 94% idle.

## 3. Mechanics and structured investigation

A single-shard overload feeds on itself through client retries and shared event-loop queueing.

```mermaid
flowchart TD
    H[Viral SKU hits slot 7669] --> Q[Shard 4 TX buffer and CPU saturate]
    Q --> U[Unrelated keys in slots 6144 to 8191 wait]
    U --> T[Catalog API hits 150 ms read timeout]
    T --> R[Automatic retries hit slot 7669 again]
    R --> Q
    T --> P[Client pools exhaust across other routes]
```

### Step 1 — Separate cluster averages from per-shard ceilings

Cluster-wide aggregates hide skew in exact proportion to the shard count. With eight shards, one primary at 100% CPU and seven primaries at 6% produce a 17.8% cluster average—comfortably below a 70% alert threshold.

| Metric (11:04 UTC) | Shard 4 (hot primary) | Shards 1–3, 5–8 (median) | Cluster average |
|---|---:|---:|---:|
| Main-thread CPU | 99.4% | 6.2% | 17.8% |
| Commands per second | 68,400 | 2,050 | 10,340 |
| Outbound bandwidth | 9.68 Gbps | 0.29 Gbps | 1.46 Gbps |
| Read latency p99 | 164 ms | 1.1 ms | 21.5 ms |

Alert on the **maximum** shard CPU, outbound bandwidth and p99 latency across the cluster, alongside a skew ratio (`max_shard_ops / mean_shard_ops`).

### Step 2 — Identify the hot key without breaking the hot shard

Once per-shard metrics point to Shard 4, resist the instinct to run `MONITOR` on the primary. `MONITOR` streams every executed command to the diagnostic client over the same saturated main thread and outbound NIC, often pushing a struggling shard into complete unavailability.

| Detection method | Primary impact | Prerequisites and limits |
|---|---|---|
| `MONITOR` on primary | Severe CPU and egress overhead | Unsafe during active saturation |
| `redis-cli --hotkeys` on replica | None on primary if routed to replica | Requires an LFU `maxmemory-policy`; scans keyspace |
| Client-side Top-K / Count-Min Sketch | Zero Redis load | Runs inside API pods; catches bursts in milliseconds |
| Proxy or packet capture sampling | Out-of-band on mirror interface | Requires network tap or L7 proxy visibility |

Also inspect whether Redis Cluster **hash tags** (`{sku-48218}`) are pinning multiple keys to the same slot. Developers often group `{sku-48218}:detail`, `{sku-48218}:price`, `{sku-48218}:reviews` and `{sku-48218}:promo` with braces to permit multi-key `MGET` or Lua scripts. Under a viral launch, hash tags turn one hot product into a concentrated cluster of hot keys trapped on the same shard.

### Step 3 — Separate payload size from request rate

Before changing topology, inspect the value itself. A 68,400 req/s rate of 200-byte values consumes only 13.7 MB/s (~0.11 Gbps)—well inside one primary’s network budget. Here, 14.8 KB of the 18 KB document consists of static HTML descriptions, dimensions and gallery URLs that never change during the launch. Only 3.2 KB carries dynamic price, promotional flags and availability metadata. The primary is spending 82% of its outbound link shipping unchanged static prose.

## 4. Stabilize the hot shard and verify business recovery

At 11:15 UTC the on-call team flips an emergency feature flag that activates a bounded in-process L1 micro-cache inside the 60 catalog API pods for `product:*:detail` keys with a 3-second TTL and a 256-entry LRU limit per pod.

The traffic arithmetic changes immediately:

\[
\text{Worst-case Shard 7 reads for sku-48218} = \frac{60\ \text{pods}}{3\ \text{seconds}} = 20\ \text{req/s}.
\]

Combined with ordinary catalog traffic, Shard 7 drops from 68,400 req/s and 9.68 Gbps to 2,100 req/s and 0.30 Gbps within four seconds. Simultaneously, the team disables retries for timed-out product-detail reads so any future saturation fails fast rather than amplifying load.

### Verify business correctness, not just Redis CPU

A green Redis dashboard does not end the incident. Local caching introduces staleness across 60 independent processes. The incident lead defines explicit freshness boundaries with the commerce team before leaving the L1 flag enabled:

| Data field | Staleness tolerance | Caching tier | Failure or fallback policy |
|---|---|---|---|
| Static specs and gallery URLs | Up to 1 hour | CDN and L1 cache | Serve cached versioned document |
| Display price and promo badge | Up to 3 seconds (or instant invalidation) | L1 micro-cache + invalidation | Re-verify price authoritatively at checkout |
| Available inventory count | Zero at reservation time | Never served from L1 during checkout | Authoritative reservation check on add-to-cart |

Operations verifies three business metrics over the next ten minutes: checkout conversion on unrelated SKUs in slots `6144–8191` returns to 100% of baseline, a live test price edit propagates to all 60 pods inside the 3-second window, and zero orders are confirmed at an outdated price because checkout re-reads the authoritative price record.

## 5. Permanent architectural design

No single technique handles every hot-key workload. The platform adopts a layered architecture that removes unnecessary bytes first, absorbs read spikes locally second, and spreads remaining shared-tier load across shards third.

```mermaid
flowchart TD
    U[Shopper] --> C[CDN static specs 15 KB]
    U --> A[Catalog API pod]
    A --> L1{Bounded L1 hot cache}
    L1 -->|Hit| R[Return dynamic metadata 1 KB]
    L1 -->|Miss| RC[(Redis Cluster salted or replicated)]
    W[Price update service] --> RC
    W --> PUB[Invalidation broadcast channel]
    PUB --> L1
```

### Choose the right mitigation for the access pattern

1. **Slim the payload and split static from dynamic fields.** Move the 15 KB specification document to versioned object storage behind the CDN. Store only the 1 KB dynamic pricing and badge record in Redis. This cuts network egress per hit by more than 90% even before adding another cache layer.
2. **Bounded L1 cache with Redis client-side tracking or pub/sub invalidation.** Keep a small in-process cache (e.g., 512 hot entries per pod, admitted only after crossing a local frequency threshold so cold scans do not pollute it). Subscribe pods to an invalidation channel (or Redis `CLIENT TRACKING` broadcasting) so a price update purges stale entries across all 60 pods in milliseconds, while a short 5–10 second TTL bounds staleness if an invalidation message is ever dropped.
3. **Key salting (key splitting) across shards.** When an L1 cache is impractical—such as across thousands of short-lived workers or a shared proxy tier—replicate a known hot key into `K` salted copies: `product:sku-48218:dyn#0` through `#K-1`. Because each suffix hashes independently, the `K` copies spread across all eight primaries. Readers choose a random salt `[0, K-1]`; writers fan out updates to all `K` keys.
4. **Read replicas (`READONLY` mode).** Offload read-only lookups to replicas of a busy shard when asynchronous replication lag (typically milliseconds, higher under burst writes) is acceptable.

| Strategy | Benefit | Consistency and operational tradeoff | Failure to test |
|---|---|---|---|
| Payload slimming + CDN split | Cuts NIC egress by >90% permanently | Two fetch paths to coordinate on schema updates | CDN version mismatch against dynamic price |
| Local L1 + invalidation | Eliminates >99% of hot-key Redis traffic | Brief cross-pod staleness; per-pod memory cap needed | Dropped pub/sub invalidation; stampede on simultaneous L1 expiry |
| Key salting (`K` copies) | Spreads single key across all cluster primaries | `K`x write amplification; partial-update window during writes | Writer crashes after updating 6 of 16 salted copies |
| Read replicas (`READONLY`) | Scales reads horizontally per shard | Asynchronous replication lag; replicas still cap out per node | Failover promotion changes shard topology mid-burst |

## 6. Hands-on lab A — Slot skew and key salting across an eight-shard cluster

Save this script as `hot_key_salting.py` and run it with Python 3. It uses Redis Cluster’s exact CRC16-XMODEM hash-slot function so `product:sku-48218:detail` maps to its real slot (`7669`). It compares an 8-shard cluster, a 16-shard cluster without salting, and an 8-shard cluster with 16 salted copies of the hot key.

```python
import random

def crc16_xmodem(data: bytes) -> int:
    crc = 0
    for byte in data:
        crc ^= byte << 8
        for _ in range(8):
            if crc & 0x8000:
                crc = ((crc << 1) ^ 0x1021) & 0xFFFF
            else:
                crc = (crc << 1) & 0xFFFF
    return crc

def redis_slot(key: str) -> int:
    start = key.find("{")
    if start != -1:
        end = key.find("}", start + 1)
        if end != -1 and end > start + 1:
            key = key[start + 1:end]
    return crc16_xmodem(key.encode("utf-8")) % 16384

def shard_for(key: str, num_shards: int) -> int:
    slot = redis_slot(key)
    return (slot * num_shards) // 16384

def simulate_reads(num_shards: int, salt_copies: int, seed: int = 42):
    rng = random.Random(seed)
    hot_key = "product:sku-48218:detail"
    counts = [0] * num_shards
    total_requests = 100_000
    for i in range(total_requests):
        if i % 10 < 6:  # 60% of all traffic targets the hot SKU
            if salt_copies > 1:
                k = f"{hot_key}#{rng.randrange(salt_copies)}"
            else:
                k = hot_key
        else:
            k = f"product:sku-{10000 + rng.randrange(1000)}:detail"
        counts[shard_for(k, num_shards)] += 1
    return counts

assert redis_slot("product:sku-48218:detail") == 7669
assert shard_for("product:sku-48218:detail", 8) == 3  # 0-indexed Shard 4

cap_per_shard = 25_000
unsalted_8 = simulate_reads(num_shards=8, salt_copies=1)
unsalted_16 = simulate_reads(num_shards=16, salt_copies=1)
salted_8 = simulate_reads(num_shards=8, salt_copies=16)

print("8 shards, unsalted  max:", max(unsalted_8), "counts:", unsalted_8)
print("16 shards, unsalted max:", max(unsalted_16), "min:", min(unsalted_16))
print("8 shards, 16 salts  max:", max(salted_8), "counts:", salted_8)

assert max(unsalted_8) > 60_000        # Severe overload (> 2.4x capacity)
assert max(unsalted_16) > 60_000       # Doubling shards does not help
assert max(salted_8) < cap_per_shard   # All 8 shards stay within capacity
print("PASS")
```

### Interpret the result

Doubling the cluster from 8 to 16 shards trims the hot primary only by the tiny share of unrelated background keys moved away; the 60,000 hot-key reads still strike a single shard. Salting `product:sku-48218:detail` into 16 independent keys distributes those reads across all eight primaries so every shard stays well below the 25,000-request ceiling—at the cost of updating 16 keys whenever the product changes.

### Try three variations

1. Wrap the SKU in a Redis hash tag (`product:{sku-48218}:detail#0` .. `#15`) and rerun. Observe why salting completely stops working when a hash tag overrides CRC16.
2. Reduce `salt_copies` from `16` to `4` on 8 shards. Measure how unevenly four random slots land across eight primaries.
3. Add a simulated writer that crashes halfway through updating 16 salted copies and measure the fraction of readers who observe the old price.

## 7. Hands-on lab B — Bounded L1 cache with invalidation and TTL fallback

Save this script as `l1_hot_cache.py` and run it with Python 3. It simulates 60 API pods serving 60,000 reads over 10 seconds for `sku-48218` while a price change happens at `t = 2.00 s` (mid-way through a 5-second TTL). It compares direct Redis reads, pure 5-second TTL caching, and invalidation-driven L1 caching where 10% of pods miss the broadcast message and rely on TTL fallback.

```python
def run_experiment(mode: str, ttl_s: float = 5.0, inv_lag_s: float = 0.1):
    pods = 60
    price_change_t = 2.0
    # Each pod stores (cached_price, expires_at)
    l1 = [None] * pods
    redis_hits = 0
    stale_reads = 0
    invalidated = False

    # 1,000 ticks of 10 ms each (10 seconds total); 60 reads/tick = 60,000 reads
    for tick in range(1000):
        now = tick * 0.01
        true_price = 799 if now < price_change_t else 749

        if mode == "l1_invalidate" and not invalidated and now >= price_change_t + inv_lag_s:
            # 90% of pods receive invalidation; 10% drop it and fall back to TTL
            for p in range(pods):
                if p % 10 != 0:
                    l1[p] = None
            invalidated = True

        for p in range(pods):
            if mode == "direct":
                redis_hits += 1
                served = true_price
            else:
                entry = l1[p]
                if entry is None or now >= entry[1]:
                    redis_hits += 1
                    # Small per-pod TTL jitter avoids synchronized pod refetches
                    jitter = (p % 10) * 0.05
                    l1[p] = (true_price, now + ttl_s + jitter)
                    served = true_price
                else:
                    served = entry[0]
            if served != true_price:
                stale_reads += 1

    return redis_hits, stale_reads

direct_hits, direct_stale = run_experiment("direct")
ttl_hits, ttl_stale = run_experiment("l1_ttl", ttl_s=5.0)
inv_hits, inv_stale = run_experiment("l1_invalidate", ttl_s=2.5, inv_lag_s=0.1)

print(f"direct:        redis_hits={direct_hits:5d}  stale_reads={direct_stale:5d}")
print(f"l1_ttl (5s):   redis_hits={ttl_hits:5d}  stale_reads={ttl_stale:5d}")
print(f"l1_inv (2.5s): redis_hits={inv_hits:5d}  stale_reads={inv_stale:5d}")

assert direct_hits == 60_000 and direct_stale == 0
assert ttl_hits < 200 and ttl_stale > 18_000
assert inv_hits < 400 and inv_stale < 1_000
assert inv_hits < direct_hits * 0.01
print("PASS")
```

### Interpret the result

Direct Redis access keeps staleness at zero but sends all 60,000 hits to one shard. A pure 5-second L1 TTL cuts Redis load by 99.8% (`120` hits), yet serves more than 19,000 stale reads across the three seconds before entries expire. Combining a 2.5-second TTL with invalidation broadcasts keeps Redis load below 0.6% of direct reads while cutting stale reads by more than 95%—even when 10% of pods miss the invalidation message.

### Try three variations

1. Remove the per-pod TTL `jitter` and count how many pods hit Redis on the exact same tick when the TTL expires.
2. Change the dropped-invalidation rate from 10% to 0% and verify that stale reads drop strictly to the `100 ms` propagation window (`600` reads).
3. Add a bounded LRU of size 10 and inject 500 one-off cold SKU reads per tick; verify why an admission filter (cache only keys seen at least `N` times) prevents cold scans from evicting `sku-48218`.

## 8. Five interview questions and model answers

### 1. Why didn’t doubling the Redis Cluster from 8 to 16 shards relieve a 100% CPU hot node?

Redis Cluster maps every key to a single hash slot via CRC16, and each slot lives on exactly one primary. Doubling the shard count moves other slots away, but 100% of traffic for the hot key still lands on whichever primary owns its slot. I would inspect per-shard CPU, outbound bandwidth and key frequency, then absorb or split the hot key itself rather than adding shards.

### 2. Why is running `MONITOR` on a saturated Redis primary risky during a hot-key incident?

`MONITOR` forces Redis’s single main thread to format and copy every executed command into the diagnostic client’s output buffer. On a shard already pegged at 99% CPU and near NIC saturation, that extra work can stall legitimate traffic completely. I would check client-side Top-K telemetry first or run `redis-cli --hotkeys` against a replica with LFU enabled.

### 3. When would you choose an in-process L1 cache over key salting across shards?

I would choose an L1 cache when the fleet size is modest, payloads are read-heavy and a few seconds of staleness (or fast pub/sub invalidation) is acceptable, because it eliminates network hops and cuts Redis load by orders of magnitude. I would choose key salting when thousands of ephemeral workers make per-process caching ineffective or when clients cannot hold local state.

### 4. If you salt a hot key into 16 copies across the cluster, what breaks on writes and invalidation?

Every update becomes a 16-key fan-out write, increasing write load and creating a partial-update window where different readers see different versions of the same product. If the writer fails partway through, stale copies survive until expiry. I would pair salting with a short TTL, idempotent versioned payloads and an authoritative check at checkout.

### 5. Can Redis Cluster hash tags (`{...}`) make hot-key failures worse?

Yes. Hash tags force all keys sharing the braced substring onto the exact same hash slot and primary. Grouping `{sku-48218}:detail`, `{sku-48218}:price` and `{sku-48218}:reviews` pins every read for a viral product onto one node and also prevents key salting unless the tag is removed.

## 9. Closing the incident

After moving static product specifications to the CDN and deploying bounded L1 caching with invalidation broadcasts on the catalog API pods, the retailer replays the launch workload at double the peak traffic. Shard 4’s outbound link stays under 400 Mbps, unrelated product categories show zero elevated latency, and price updates propagate across all 60 pods in under 150 ms.

The cache layer is now calm even under a viral product hit. A month later, the retailer announces a scheduled noon flash sale. Every tier—CDN, catalog cache, checkout API and database—passes its Wednesday load test with 65% headroom to spare.

**Next chapter — The Platform Failed During a Flash Sale.** Every service looks healthy at ten thousand steady requests per second—until one hundred and twenty thousand shoppers click Buy Now in the same three seconds.

## Technical references

- [Redis — Cluster Specification (Hash Slots and Hash Tags)](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Redis — Client-Side Caching (`CLIENT TRACKING`)](https://redis.io/docs/latest/develop/reference/client-side-caching/)
- [Redis — CLI Hot Keys and Big Keys Analysis](https://redis.io/docs/latest/develop/tools/cli/)
- [Redis — Key Eviction and LFU Mode](https://redis.io/docs/latest/develop/reference/eviction/)
- [USENIX NSDI — Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
