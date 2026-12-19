# Chapter 33 — Practice 25 — Design a Real-Time Gaming Leaderboard Service

*System Design Interview Preparation: From Zero to Offer · Part 7 — Extended Beginner Practice Projects (Level 1)*  
**Bhawani Shanker**

> **Where we are:** Step 33 of 60 · Practice 25 of 50 (Level 1 — Beginner) · Previously: Uptime & API Health Monitoring Service (Practice 24) · Now: Real-Time Gaming Leaderboard Service · Next: Live Polling & Voting System  
> **One-sentence big idea:** Never sort millions of rows in SQL on every page load—keep live scores in an in-memory **Redis Sorted Set (`ZSET`)** for `O(log N)` rank updates, and archive finished seasons to a relational database.

Every multiplayer game—from mobile puzzles to battle royales—shows a live scoreboard the second a match ends. It sounds simple until five million active players finish matches at the same time and all ask, "What is my exact rank right now?" Walk through the **R-E-D-S** steps below to design a leaderboard that stays sub-20 ms under heavy gaming traffic.

---

## Step 1 (R): Clarifying Requirements (Minutes 0–5)

Ask crisp questions to pin down scope before drawing any boxes.

### Functional Requirements
1. **Update score:** When a player finishes a match, add points to their current season score (for example, `+25` points).
2. **Top-K leaderboard:** Show the global Top 10 (or Top 100) players with rank, username, avatar, and score.
3. **Player rank & neighbors:** Given a `player_id`, return their exact rank plus the 4 players right above and 4 players right below them.
4. **Deterministic tie-breaking:** If two players have the exact same score, the player who reached that score **earlier** ranks higher.
5. **Seasonal resets & history:** Reset the live board at the end of every month, while keeping past seasonal final ranks readable.

### Non-Functional Requirements
- **Scale:** 5 million Daily Active Users (DAU), 25 million Monthly Active Users (MAU), and 10 matches per DAU per day.
- **Low latency:** Score updates and Top-K / rank reads must finish in **< 50 ms** at p99.
- **Freshness:** Ranks update in **real time** (within 1 second of match end).
- **Idempotency & anti-cheat:** Duplicate match-end callbacks must never award double points; only trusted game servers can submit scores.
- **High availability:** Aim for **99.99%** uptime during tournament peaks.

---

## Step 2 (E): Back-of-the-Envelope Math (Minutes 5–10)

Keep every estimate clean and easy to say aloud.

| Metric | Simple Formula | Estimated Number |
| :--- | :--- | :--- |
| **Matches / day** | 5M DAU × 10 matches | **50 million updates/day** |
| **Write QPS (avg)** | 50M / 86,400 sec | **~600 score updates/sec** |
| **Write QPS (peak 5x)** | 600 × 5 (evening peak) | **~3,000 updates/sec** |
| **Read QPS (avg)** | Players check board ~5× per match → 250M / 86,400 | **~3,000 reads/sec** |
| **Read QPS (peak 5x)** | 3,000 × 5 | **~15,000 reads/sec** |
| **RAM for 1 Season ZSET** | 25M players × ~64 bytes (`player_id` + score + skip-list overhead) | **~1.6 GB RAM** |
| **Match Audit Storage / yr** | 50M/day × 365 × 100 bytes | **~1.8 TB/year** |

Look how revealing that math is. A full monthly season of 25 million players needs only **~1.6 GB of RAM** in Redis, which easily fits on a single memory-optimized node (with replicas for reads and failover). You only need sharding when a single leaderboard crosses tens of millions of hot entries or exceeds one Redis core's ~100k ops/sec ceiling.

---

## Step 3 (D): APIs, High-Level Design, UML & Detailed Schema Design (Minutes 10–25)

### REST / RPC APIs

| Endpoint | Caller | Request / Params | Response & Notes |
| :--- | :--- | :--- | :--- |
| `POST /internal/v1/scores` | Trusted Game Server | `{ "match_id", "season_id", "player_id", "delta" }` | `200 OK` `{ "new_score", "rank" }`. Signed server-to-server; idempotent by `(match_id, player_id)`. |
| `GET /api/v1/leaderboards/{season_id}/top` | Game Client | `?limit=10` (max 100) | `200 OK` ordered list of `{ rank, player_id, display_name, avatar_url, score }`. |
| `GET /api/v1/leaderboards/{season_id}/players/{id}` | Game Client | `?neighbors=4` | `200 OK` `{ self: {...}, above: [...], below: [...] }`. |
| `GET /api/v1/leaderboards/{season_id}/archive` | Game Client | `?limit=50&cursor=50` | `200 OK` read-only final standings for closed seasons from SQL/CDN. |

### High-Level Architecture

```mermaid
flowchart LR
    GameSrv["Game Server (Trusted)"] --> LB["API Gateway / LB"]
    Client["Player App"] --> LB
    LB --> ScoreSvc["Score Ingestion Service"]
    LB --> QuerySvc["Leaderboard Query Service"]
    ScoreSvc --> Redis["Redis Primary (ZSET + Dedup)"]
    ScoreSvc --> PG["PostgreSQL (Match Audit & Profiles)"]
    Redis -.-> Replica["Redis Read Replicas"]
    QuerySvc --> Replica
    QuerySvc --> ProfileCache["Profile Cache (Redis Hash)"]
    ProfileCache -.-> PG
    Cron["Season Rollover Worker"] --> Replica
    Cron --> PG
    Cron --> S3["S3 Cold Archive"]
```

**Write flow:** After a match finishes, the trusted Game Server sends a signed `POST /internal/v1/scores` with a unique `match_id`. The Score Ingestion Service records the match event in PostgreSQL (rejecting duplicates via a `UNIQUE` key) and atomically updates the player's score in the active Redis `ZSET`.

**Read flow:** The Leaderboard Query Service reads ranks from Redis Read Replicas using `ZREVRANGE` or `ZREVRANK`, which returns only `(player_id, score)` pairs. It then batch-hydrates usernames and avatars with a single `MGET` against the Profile Cache so the `ZSET` stays tiny and fast.

### UML Design

#### Core Class Diagram

```mermaid
classDiagram
    class LeaderboardService {
        -RedisZSetStore zsetStore
        -MatchAuditRepo auditRepo
        -ProfileCache profileCache
        +recordMatchScore(matchId, seasonId, playerId, delta, ts) RankEntry
        +getTopK(seasonId, limit) List~RankEntry~
        +getPlayerWithNeighbors(seasonId, playerId, radius) NeighborView
    }
    class RedisZSetStore {
        +updateScoreAtomic(seasonKey, playerId, delta, ts) double
        +topK(seasonKey, limit) List~ScorePair~
        +rankAndSlice(seasonKey, playerId, radius) SliceResult
    }
    class MatchAuditRepo {
        +insertIdempotent(matchId, seasonId, playerId, delta) bool
        +saveSeasonSnapshot(seasonId, rows) void
    }
    class ProfileCache {
        +multiGet(playerIds) Map~long, PlayerProfile~
    }
    class RankEntry {
        +int rank
        +long playerId
        +string displayName
        +int score
    }
    LeaderboardService --> RedisZSetStore : ranks in O(log N)
    LeaderboardService --> MatchAuditRepo : durable audit & dedup
    LeaderboardService --> ProfileCache : hydrates names
    LeaderboardService ..> RankEntry : returns
```

#### Critical Path Sequence Diagram (Score Update & Live Top-K Read)

```mermaid
sequenceDiagram
    participant GS as Game Server
    participant Svc as LeaderboardService
    participant DB as PostgreSQL (Audit)
    participant R as Redis ZSET (Primary)
    participant P as Player App

    GS->>Svc: POST /internal/v1/scores (match_id, player_id, +25)
    Svc->>DB: INSERT INTO match_score_events (...) ON CONFLICT DO NOTHING
    alt Duplicate match_id
        DB-->>Svc: 0 rows inserted
        Svc-->>GS: 200 OK (already applied)
    else New Match Event
        DB-->>Svc: 1 row inserted
        Svc->>R: Lua: ZSCORE + add delta + tie-break fraction -> ZADD
        R-->>Svc: new_score, new_rank
        Svc-->>GS: 200 OK (new_score, new_rank)
    end

    P->>Svc: GET /leaderboards/2026-05/players/42?neighbors=4
    Svc->>R: ZREVRANK lb:season:2026-05 42
    R-->>Svc: rank = 120
    Svc->>R: ZREVRANGE lb:season:2026-05 116 124 WITHSCORES
    R-->>Svc: 9 player_ids + scores
    Svc->>R: MGET player:profile:{ids...}
    R-->>Svc: display names + avatars
    Svc-->>P: 200 OK (ranks 117..125)
```

### Detailed Database & Storage Schema Design

#### Entity-Relationship Diagram

```mermaid
erDiagram
    PLAYERS ||--o{ MATCH_SCORE_EVENTS : "earns"
    SEASONS ||--o{ MATCH_SCORE_EVENTS : "contains"
    SEASONS ||--o{ SEASON_FINAL_RANKS : "archives"
    PLAYERS ||--o{ SEASON_FINAL_RANKS : "places in"

    PLAYERS {
        bigint player_id PK
        varchar display_name
        varchar avatar_url
        varchar region_code
        timestamp updated_at
    }
    SEASONS {
        varchar season_id PK
        timestamp starts_at
        timestamp ends_at
        varchar status
    }
    MATCH_SCORE_EVENTS {
        bigint event_id PK
        uuid match_id UK
        bigint player_id FK
        varchar season_id FK
        int score_delta
        timestamp recorded_at
    }
    SEASON_FINAL_RANKS {
        varchar season_id PK
        int final_rank PK
        bigint player_id FK
        bigint final_score
        timestamp archived_at
    }
```

#### PostgreSQL DDL (Durable Audit, Profiles & Archived Seasons)

```sql
CREATE TABLE players (
    player_id     BIGINT PRIMARY KEY,
    display_name  VARCHAR(64)  NOT NULL,
    avatar_url    VARCHAR(255) NOT NULL,
    region_code   VARCHAR(8)   NOT NULL DEFAULT 'GLOBAL',
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE seasons (
    season_id     VARCHAR(16) PRIMARY KEY, -- e.g. '2026-05'
    starts_at     TIMESTAMPTZ NOT NULL,
    ends_at       TIMESTAMPTZ NOT NULL,
    status        VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE', 'FROZEN', 'ARCHIVED'))
);

CREATE TABLE match_score_events (
    event_id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    match_id      UUID        NOT NULL,
    player_id     BIGINT      NOT NULL REFERENCES players(player_id),
    season_id     VARCHAR(16) NOT NULL REFERENCES seasons(season_id),
    score_delta   INT         NOT NULL CHECK (score_delta BETWEEN -1000 AND 10000),
    recorded_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_match_player UNIQUE (match_id, player_id)
);

-- Fast rebuild of a season's ZSET from durable events if Redis ever loses data
CREATE INDEX idx_match_events_season_player
    ON match_score_events (season_id, player_id, recorded_at);

CREATE TABLE season_final_ranks (
    season_id     VARCHAR(16) NOT NULL REFERENCES seasons(season_id),
    final_rank    INT         NOT NULL CHECK (final_rank > 0),
    player_id     BIGINT      NOT NULL REFERENCES players(player_id),
    final_score   BIGINT      NOT NULL,
    archived_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (season_id, final_rank)
);

CREATE INDEX idx_final_ranks_player
    ON season_final_ranks (player_id, season_id);
```

#### Redis Key & Sharding Layout

| Redis Key Pattern | Data Type | Stored Value | TTL / Eviction | Why It Works |
| :--- | :--- | :--- | :--- | :--- |
| `lb:season:{season_id}` | `ZSET` | Member = `player_id`, Score = `encoded_score` | 45 days (then archived) | `O(log N)` insert/update/rank via Skip List + Hash Table |
| `lb:season:{season_id}:b:{bucket}` | `ZSET` | Same, for score-range sharded boards | 45 days | Keeps each ZSET under 5M members at extreme scale |
| `player:profile:{player_id}` | `HASH` / JSON | `{display_name, avatar_url}` | 24h + `allkeys-lru` | Avoids storing bloated strings inside every ZSET node |
| `lb:top100:{season_id}` | `STRING` (JSON) | Pre-hydrated Top-100 JSON payload | `1s`–`2s` | Absorbs viral reads so 15k RPS barely touches the ZSET |

---

## Step 4 (S): Deep-Dive, Scaling & Trade-Offs (Minutes 25–45)

### 1. Why SQL `ORDER BY score DESC` Collapses at 5M Players
In a relational database, asking for the Top 10 with a B-Tree index on `score` is fast. The disaster happens when a player asks **"What is my rank?"** (`SELECT COUNT(*) FROM scores WHERE score > my_score`). That query must scan millions of index entries on every request, taking hundreds of milliseconds while concurrent `UPDATE` statements fight over B-Tree page locks.

### 2. Redis Sorted Sets (`ZSET`) Internals: Skip List + Hash Table
A Redis `ZSET` pairs two data structures under the hood:
- A **Hash Table** mapping `player_id -> score` in `O(1)`.
- A **Skip List** keeping elements sorted by `(score, member)` with express-lane pointers that also store span counts.

Because of those span counts, `ZADD` / `ZINCRBY` runs in **`O(log N)`**, `ZREVRANK` (your exact rank among 25M players) runs in **`O(log N)`**, and `ZREVRANGE 0 9` (Top 10) runs in **`O(log N + K)`**—well under **1 millisecond**.

### 3. Deterministic Tie-Breaking by Earliest Timestamp
By default, Redis breaks equal scores alphabetically by `player_id`, which is unfair. To rank the **earlier** achiever higher, pack a tiny inverted timestamp into the fractional part of the `double` score:

```text
composite_score = integer_points + (MAX_EPOCH - achieved_epoch_sec) / 10_000_000_000
```

Because an IEEE-754 64-bit `double` has **53 bits of exact precision** (~9 × 10^15), use integer points up to ~900,000 and second-level timestamps inside a 1-month season (~2.6 million seconds, only 22 bits!). Using season-relative seconds (`season_end_sec - now_sec`) keeps all numbers well inside exact 53-bit precision with zero rounding drift. A tiny Redis Lua script reads the current integer part, adds `delta`, attaches the fresh tie-break fraction, and calls `ZADD` atomically.

### 4. Seasonal Snapshots & Archiving
Never overwrite or delete the live leaderboard key on the first of the month. Instead, include the season ID in the key (`lb:season:2026-05`). At midnight UTC on June 1, the app starts writing to `lb:season:2026-06`. A background worker freezes `2026-05`, streams `ZREVRANGE` in batches of 5,000 into `season_final_ranks` in PostgreSQL (and Parquet in S3), awards trophies, and sets a 7-day expiry on the old Redis key.

### 5. Sharding When One `ZSET` Gets Too Huge
If your game hits 100M+ active players or >100k updates/sec, one Redis primary becomes CPU-bound. You have two clean ways to shard:

| Strategy | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Score-Range Sharding (Fixed Buckets)** | Put scores `0–999` in Shard 0, `1000–4999` in Shard 1, `5000+` in Shard 2. Global rank = `sum(ZCARD of higher shards) + local ZREVRANK`. | True global leaderboard; Top-K only reads the highest shard. | Hot top bucket needs careful boundary tuning; moving between buckets needs `ZREM` + `ZADD`. |
| **Cohort / League Sharding (Duolingo-style)** | Group players into independent 100-player leagues (`lb:league:{id}`). | Infinitely shardable by `league_id`; more fun for casual players. | No single global rank across all 100M players. |

---

## Easy way to remember this

- **SQL fails on rank, Redis shines:** `COUNT(*)` is `O(N)`; Redis `ZSET` Skip List spans give exact rank in `O(log N)`.
- **Keep ZSET slim:** Store only `(player_id, composite_score)` in the `ZSET`; batch-fetch names and avatars from a separate cache.
- **Season-relative tie-breaker:** `points + (season_end - now) / 1e7` stays exact inside 53-bit floats and rewards earlier achievers.
- **New month, new key:** Rotate `lb:season:YYYY-MM` cleanly, then snapshot the old key offline into PostgreSQL/S3.

---

## Hands-On Labs

### Lab A — Real-Time ZSET Leaderboard with Tie-Breaking, Neighbors & Idempotency

Run this stdlib-only Python 3 prototype to simulate idempotent match score ingestion, earliest-timestamp tie-breaking, Top-K, and surrounding-player lookup.

```python
import bisect


class RealTimeLeaderboard:
    """In-memory ZSET-style leaderboard with earliest-timestamp tie-breaking."""
    def __init__(self, season_end_ts: int = 10_000_000):
        self.season_end_ts = season_end_ts
        self.scores = {}         # player_id -> (points, achieved_ts)
        self.sorted_keys = []    # sorted ascending by (-points, achieved_ts, player_id)
        self.seen_matches = set()

    def _sort_key(self, player_id: str, points: int, ts: int) -> tuple:
        return (-points, ts, player_id)

    def record_match(self, match_id: str, player_id: str, delta: int, ts: int) -> int:
        dedup = (match_id, player_id)
        if dedup in self.seen_matches:
            return self.scores[player_id][0]
        self.seen_matches.add(dedup)

        if player_id in self.scores:
            old_pts, old_ts = self.scores[player_id]
            old_key = self._sort_key(player_id, old_pts, old_ts)
            idx = bisect.bisect_left(self.sorted_keys, old_key)
            self.sorted_keys.pop(idx)
            new_pts = old_pts + delta
        else:
            new_pts = delta

        self.scores[player_id] = (new_pts, ts)
        bisect.insort(self.sorted_keys, self._sort_key(player_id, new_pts, ts))
        return new_pts

    def top_k(self, k: int) -> list[tuple[int, str, int]]:
        return [(i + 1, pid, -neg_pts) for i, (neg_pts, _, pid) in enumerate(self.sorted_keys[:k])]

    def player_and_neighbors(self, player_id: str, radius: int = 1) -> list[tuple[int, str, int]]:
        pts, ts = self.scores[player_id]
        idx = bisect.bisect_left(self.sorted_keys, self._sort_key(player_id, pts, ts))
        lo, hi = max(0, idx - radius), min(len(self.sorted_keys), idx + radius + 1)
        return [(i + 1, self.sorted_keys[i][2], -self.sorted_keys[i][0]) for i in range(lo, hi)]


if __name__ == "__main__":
    lb = RealTimeLeaderboard()
    lb.record_match("m1", "alice", 100, ts=1000)
    lb.record_match("m2", "bob", 100, ts=1005)      # Same score, reached later
    lb.record_match("m1", "alice", 100, ts=1006)    # Duplicate match_id ignored!
    lb.record_match("m3", "carol", 150, ts=1010)
    lb.record_match("m4", "dave", 80, ts=1015)

    top3 = lb.top_k(3)
    assert top3 == [(1, "carol", 150), (2, "alice", 100), (3, "bob", 100)], f"Got {top3}"
    neighbors = lb.player_and_neighbors("bob", radius=1)
    assert neighbors == [(2, "alice", 100), (3, "bob", 100), (4, "dave", 80)]
    print(f"Lab A: top3={top3}, bob_neighbors={neighbors} -> PASS")
```

### Lab B — Score-Range Sharded Leaderboard & Season Archiver

Verify exact global rank calculation across 4 score-range shards using higher-shard `ZCARD` prefix sums and test seasonal snapshot archiving across 2,000 players.

```python
import bisect
import random


class ShardedLeaderboard:
    """Shards players across fixed score buckets: [0..99], [100..499], [500..999], [1000+]."""
    BOUNDS = [100, 500, 1000, float("inf")]

    def __init__(self):
        self.shards = [[] for _ in self.BOUNDS]  # Each shard sorted by (-score, player_id)
        self.player_loc = {}                     # player_id -> (shard_idx, score)

    def _bucket_for(self, score: int) -> int:
        for i, upper in enumerate(self.BOUNDS):
            if score < upper:
                return i
        return len(self.BOUNDS) - 1

    def upsert(self, player_id: str, new_score: int) -> None:
        if player_id in self.player_loc:
            old_b, old_s = self.player_loc[player_id]
            idx = bisect.bisect_left(self.shards[old_b], (-old_s, player_id))
            self.shards[old_b].pop(idx)
        b = self._bucket_for(new_score)
        bisect.insort(self.shards[b], (-new_score, player_id))
        self.player_loc[player_id] = (b, new_score)

    def global_rank(self, player_id: str) -> int:
        b, score = self.player_loc[player_id]
        higher_count = sum(len(self.shards[i]) for i in range(b + 1, len(self.shards)))
        local_idx = bisect.bisect_left(self.shards[b], (-score, player_id))
        return higher_count + local_idx + 1

    def archive_top(self, limit: int) -> list[tuple[int, str, int]]:
        snapshot, rank = [], 1
        for shard in reversed(self.shards):
            for neg_score, pid in shard:
                snapshot.append((rank, pid, -neg_score))
                rank += 1
                if len(snapshot) == limit:
                    return snapshot
        return snapshot


if __name__ == "__main__":
    rng = random.Random(42)
    slb = ShardedLeaderboard()
    truth = {}
    for i in range(2_000):
        pid, sc = f"p{i:04d}", rng.randint(0, 2000)
        slb.upsert(pid, sc)
        truth[pid] = sc
    # Promote a player across shard boundaries
    slb.upsert("p0010", 1850)
    truth["p0010"] = 1850

    ordered = sorted(truth.items(), key=lambda kv: (-kv[1], kv[0]))
    for expected_rank, (pid, _) in enumerate(ordered[:50], start=1):
        assert slb.global_rank(pid) == expected_rank
    archive = slb.archive_top(5)
    assert [p for _, p, _ in archive] == [p for p, _ in ordered[:5]]
    print(f"Lab B: 2000 players across 4 shards, top1={archive[0]} -> PASS")
```

### 3 Quick Interview Variations
1. **Friends-only leaderboard:** Fetch the user's friend IDs (usually < 500), run a single Redis `ZMSCORE` against the global `ZSET`, and sort those 500 scores in application RAM in < 1 ms.
2. **Rolling 24-hour leaderboard:** Maintain 24 hourly `ZSET`s (`lb:hour:YYYYMMDDHH`) and compute the sliding window with `ZUNIONSTORE` every minute into a cached read key.
3. **Anti-cheat score validation:** Never accept `new_score` directly from a mobile client. Have the authoritative game server submit signed match results, and flag impossible score jumps (e.g., `+5000` in 3 seconds) in an async fraud pipeline.

---

## 5 Tough Interviewer Follow-Up Questions & Winning Answers

1. **Q: What happens if Redis crashes and loses in-memory data?**  
   **A:** Enable Redis AOF (`appendfsync everysec`) plus a standby replica in another availability zone for instant failover. In a total disaster, we can rebuild the active season's `ZSET` in minutes by summing `match_score_events` for the current `season_id` from PostgreSQL.

2. **Q: Why not store player usernames and avatars directly as the Redis `ZSET` member string?**  
   **A:** Two reasons. First, if a player renames their account, you would have to delete and re-insert their `ZSET` entry—or risk duplicate rows. Second, bloated JSON members multiply Redis RAM usage by 5–10×. Storing only a compact `player_id` keeps the `ZSET` tiny and clean.

3. **Q: How do you prevent a tie-break float from losing precision in Redis `ZSET`?**  
   **A:** Redis scores are IEEE-754 64-bit doubles with 53 bits of exact integer precision (~9 × 10^15). Instead of using full Unix epoch milliseconds, use **seconds remaining until season end** (only ~2.6M for a 30-day season). That leaves over 30 bits for exact integer points with zero rounding errors.

4. **Q: What if 500,000 viewers open the global Top 10 right after an esports finale?**  
   **A:** Cache the pre-hydrated Top-100 JSON payload in Redis and an edge CDN / local app cache with a **1-second TTL** (plus singleflight coalescing on refresh). Half a million viewers hit the cached JSON instead of running 500,000 `ZREVRANGE` calls.

5. **Q: How do you find a player's percentile (e.g., "Top 5%") cheaply?**  
   **A:** Call `ZREVRANK` (0-indexed rank) and `ZCARD` (total players in the season), both `O(log N)` / `O(1)`. Percentile is simply `(rank + 1) / total_players * 100`.

---

## 30-second chapter cheat sheet

- **Core engine:** Redis Sorted Set (`ZSET` = Skip List + Hash Table) gives `O(log N)` updates, Top-K, and exact rank.
- **Scale math:** 5M DAU / 25M MAU = ~3k peak writes/sec, ~15k peak reads/sec, only **~1.6 GB RAM** per season.
- **Tie-breaking:** Encode season-relative `(season_end - now)` into the fractional score inside an atomic Lua script.
- **Durability & safety:** Trusted server writes only, idempotent `UNIQUE(match_id, player_id)` in PostgreSQL, monthly key rotation + SQL/S3 archive.
- **Mega-scale sharding:** Score-range buckets (`sum(ZCARD)` of higher shards + local rank) or Duolingo-style 100-player leagues.

**Next chapter — Practice 26 — Design a Live Polling & Voting System.**

---

## Technical References

1. [Redis Documentation — Sorted Sets (`ZSET`) Commands & Time Complexity](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
2. [Redis Documentation — High Availability with Sentinel & Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
3. [PostgreSQL Documentation — `INSERT ... ON CONFLICT` for Idempotent Writes](https://www.postgresql.org/docs/current/sql-insert.html)
4. [IEEE 754 Double-Precision Floating-Point Precision Limits](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)
