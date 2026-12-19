# Chapter 60 — Mock Interview Scorecards, Grading Rubric & 30-Day Prep Plan

*System Design Interview Preparation: From Zero to Offer · Part 11 — Final Interview Playbooks*  
**Bhawani Shanker**

> **Where we are:** Step 60 of 60 · Part 11 (Final Interview Playbooks) · Previously: The 45-Minute Interview Script & Numbers Cheat Sheet · Now: Mock Interview Scorecards, Grading Rubric, 30-Day Study Plan & Full-Book Recap (All 50 Practice Projects) · Next: Your Offer!  
> **One-sentence big idea:** Reading system designs builds familiarity, but timed mock interviews graded honestly against a real **L4 / L5 / L6 rubric** turn familiarity into calm, offer-winning execution in 30 days.

---

## The complete L4 vs. L5 vs. L6 grading rubric (6 dimensions)

Hiring committees do not vote on gut feelings. Every interviewer grades you across **six concrete dimensions** on a **1–4 scale** (`1 = No Hire`, `2 = Leaning No`, `3 = Hire`, `4 = Strong Hire`), calibrated to your target level.

| # | Dimension | L4 (Mid-Level) Bar | L5 (Senior) Bar | L6 (Staff / Principal) Bar |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Scoping & Requirements (R)** | Clarifies core features and scale with light nudges | Drives functional + non-functional scope independently in `< 5m` | Reframes vague business goals into crisp constraints & explicit non-goals |
| **2** | **Estimation & Data Model (E)** | Does basic QPS/storage math; picks sensible tables | Connects rounded math directly to caching/sharding choices; clean shard keys | Spots hidden cost/memory cliffs (e.g., HNSW RAM, cross-AZ egress) immediately |
| **3** | **High-Level Design (D)** | Clean, working end-to-end architecture by minute 25 | Modular, well-bounded services + crisp APIs + clear write/read flow walkthrough | Extensible platform architecture aligned with team ownership & future roadmap |
| **4** | **Deep-Dive & Bottlenecks (S)** | Fixes 1–2 bottlenecks well when prompted | Proactively identifies top bottlenecks (hot keys, lag, locks) and solves them | Designs multi-layer defenses (backpressure, isolation cells, graceful degradation) |
| **5** | **Trade-Offs & Reliability** | Explains basic pros/cons (SQL vs. NoSQL, cache TTL) | Compares 2+ concrete options with latency/consistency/failure trade-offs | Quantifies cost, operational toil, multi-region DR, migrations & observability |
| **6** | **Communication & Time** | Clear answers; needs occasional pacing help | Runs the 45-min clock smoothly; collaborative check-ins; narrates clearly | Feels like a Staff peer design review; executive clarity under pushback |

```mermaid
flowchart LR
    L4["L4 Mid: Working Design + Answers Prompts"] --> L5["L5 Senior: Self-Driven Clock + Clear Trade-Offs"]
    L5 --> L6["L6 Staff: Failure-Resilient + Cost & Org-Aware"]
```

### Quick Hiring Bar Check
- **Strong Hire (3.5–4.0 avg, zero scores `< 3`):** You led the clock, finished the baseline by minute 25, nailed 2+ deep-dives with trade-offs, and handled follow-ups calmly.
- **Hire (3.0–3.4 avg, zero scores `< 2.5`):** Solid end-to-end design and good bottleneck fixes, with minor missed edge cases.
- **Leaning No / No Hire (`< 3.0` avg or any `1`):** Jumped straight into boxes without scoping, failed to finish a working baseline, could not explain *why* a box existed, or froze on failure modes.

### Copy-Paste Mock Interview Scorecard (Grade Every Mock in 5 Minutes)

Keep a simple scorecard log after each mock so you see measurable weekly progress instead of guessing:

| Prompt & Date | Target Level | R (Scope) | E (Math) | D (HLD) | S (Deep-Dive) | Trade-Offs | Comm / Clock | Avg | #1 Fix for Next Mock |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| *Example: Ticket Booking (Day 14)* | L5 | 3.5 | 3.0 | 3.5 | 2.5 | 3.0 | 3.0 | **3.08** | Practice `FOR UPDATE` vs. optimistic lock speed |
| *Example: AI / RAG Chat (Day 27)* | L5 | 4.0 | 3.5 | 3.5 | 3.5 | 3.5 | 4.0 | **3.67** | Mention tenant whale-shard isolation earlier |

Notice how tracking one concrete **#1 Fix** per mock compounds fast—five targeted fixes erase 80% of common interview mistakes.

---

## How to run effective solo & peer mock interviews

Reading a chapter feels easy because the answer is right in front of you. In a real interview, you stare at a **blank white canvas**. Close that gap with deliberate mocks!

### The Solo Mock Protocol (60 minutes total)
1. **Pick one prompt blind** (e.g., *"Design a Ticket Booking System"*) and open a blank whiteboard (Excalidraw, Miro, or paper).
2. **Start a strict 45-minute countdown** and **speak out loud** (record your audio or screen—silent thinking hides rambling!).
3. **Hit your R-E-D-S checkpoints:** Lock scope by minute 5, math by 10, working diagram by 25, deep-dives by 40, recap by 45.
4. **Grade yourself within 10 minutes:** Open the chapter, score all 6 dimensions honestly (`1–4`), and write down **one specific fix** for your next mock (e.g., *"I forgot to check failure modes on the queue"*).

### The Peer Mock Protocol (60 minutes total)
1. **Minutes 0–45 (Simulation):** The interviewer stays mostly quiet during `R` and `E`, answers scope questions crisply, and injects **two realistic twists** around minutes 28 and 35 (e.g., *"What if traffic jumps 10×?"* or *"A whole region goes dark"*).
2. **Minutes 45–55 (Scorecard Debrief):** The interviewer reads scores for all 6 dimensions with **exact timestamps** (*"At minute 19 you added Kafka without saying why"*).
3. **Minutes 55–60 (Redo One Weak Spot):** Re-practice the single weakest 3-minute segment aloud immediately while the feedback is fresh.

```mermaid
flowchart LR
    Mock["45m Timed Mock (Blank Canvas + Speak Aloud)"] --> Grade["10m Honest 6-Dimension Scorecard"]
    Grade --> Target["Spot #1 Weakest Dimension"]
    Target --> Fix["Re-Drill That Pattern Next Day"]
    Fix --> Mock
```

---

## The concrete 30-day study plan (Chapters 1–59, Core + Extended 50 Projects)

Budget **60–90 minutes per weekday** and **2–3 hours on weekends**. Focus on the 20 Core Projects first, then pick 10–15 Extended Projects matching your target company domain—and always sketch **UML + DB Schema** from memory after closing the chapter!

| Week | Days | Focus & Chapters | Hands-On Goal |
| :--- | :--- | :--- | :--- |
| **Week 1: Foundations & Defenses** | Days 1–2 | **Ch 1–2:** R-E-D-S Framework, Scoping & Mental Math | Memorize 5 clarifying questions & QPS shortcuts |
| | Days 3–4 | **Ch 3–4:** Traffic, Compute, DBs, Caching & Queues | Practice explaining SQL vs. NoSQL & cache invalidation aloud |
| | Days 5–7 | **Ch 5–8:** Scaling, Consistency, Realtime/Geo & 10× Traps | Run Labs + drill hot keys, thundering herd & CAP/PACELC |
| **Week 2: Level 1 & Level 2 Projects** | Days 8–10 | **Ch 9–12 (Core L1) + Ch 29–36 (Extended L1):** URL Shortener, Rate Limiter, KV Store, ID Gen, Pastebin, Parking Lot, Feature Flags, Leaderboard, Cache Cluster | Re-draw 6 Level-1 designs + ER/UML schemas in 15 min each |
| | Days 11–13 | **Ch 13–17 (Core L2) + Ch 37–44 (Extended L2):** News Feed, Chat, Notifications, Typeahead, Crawler, Instagram, Food Delivery, Hotel Booking, Digital Wallet, Reddit Comments | Compare fan-out, WebSockets, state machines & nested-tree schemas |
| | Day 14 | **Mock #1 (Solo Timed 45m)** on a random Level 1–2 prompt | Score on 6-dimension rubric; fix weakest dimension |
| **Week 3: Level 3 Advanced Projects** | Days 15–17 | **Ch 18–22 (Core L3):** File Sync, Video Streaming, Ride-Hailing, Proximity/Maps, Job Scheduler | Master chunked uploads, HLS/CDN, Geohash/H3 & lease-based scheduling |
| | Days 18–20 | **Ch 45–51 (Extended L3):** Zoom/Meet, Twitch Live, ELK Logs, Ad Clicks, Kafka, Google Search, SaaS Billing | Drill SFU/WebRTC, LL-HLS, inverted indexes, streaming windows & proration |
| | Day 21 | **Mock #2 (Peer Timed 45m)** on a random Level 3 prompt | Have peer inject 2 failure twists at minute 28 & 35 |
| **Week 4: Level 4 Staff, AI & Polish** | Days 22–24 | **Ch 23–28 (Core L4) + Ch 52–58 (Extended L4):** Tickets, Payments, Flash Sale, Metrics, Docs, AI/RAG, Stock Exchange, Fraud, Raft/etcd, Spanner, CI/CD, Recs, Multi-Agent AI | Drill ACID ledgers, Raft fencing, Multi-Raft HLC, 4-stage Recs & Agent checkpoints |
| | Days 25–26 | **Ch 59:** 45-Min Script, Numbers Sheet & Pattern Picker | Recite numbers & Pattern Picker cold in `< 3 minutes` |
| | Days 27–28 | **Mock #3 & #4 (Full Timed 45m Peer Mocks)** | Target `≥ 3.3` avg across all 6 dimensions |
| | Day 29 | **Rapid-Fire Curveball Drills** (below) + weak-spot review | 10-second verbal reflex drills only—no new topics! |
| | Day 30 | **Rest & Light 15-Minute Numbers Review** | Sleep 8 hours—a calm brain beats cramming every time |

---

## Sample rapid-fire follow-up drills (10-second reflex training)

Read the prompt on the left, cover the right column, and speak your first 2 sentences aloud in **under 10 seconds**.

| Minute-35 Interviewer Curveball | Strong Senior / Staff Reflex Answer |
| :--- | :--- |
| **"Traffic jumps 10× in 60 seconds!"** | Shed non-critical load via API Gateway rate limits, serve stale-while-revalidate from CDN/Redis, buffer burst writes in Kafka, and autoscale stateless compute. |
| **"Redis crashes and restarts completely empty!"** | Protect the DB from a **thundering herd** using singleflight request coalescing, short jittered TTLs, circuit breakers, and pre-warming top hot keys. |
| **"A celebrity with 50M followers posts right now!"** | Never fan-out-on-write to 50M timelines! Switch to **hybrid fan-out** (pull celebrity posts at read time) and cache their post in local L1 app memory. |
| **"Our primary database region goes completely dark!"** | Promote the cross-region standby via automated DNS/routing failover, accept bounded RPO if async replicated (or use synchronous quorum for money), and drain retry queues. |
| **"The payment gateway timed out after charging the card!"** | Never blindly retry without an **Idempotency-Key**! Mark the ledger row `PENDING`, run an async reconciliation job to poll gateway status, and resolve via webhook or refund. |
| **"Two users click Buy on the last concert seat at the exact same millisecond!"** | Place a short Redis TTL hold for checkout UX, then enforce the real guarantee in ACID SQL using `SELECT ... FOR UPDATE` or optimistic locking (`WHERE status='OPEN' AND version=v`). |
| **"Kafka consumer lag grows to 2 hours!"** | Check for poison-pill messages (route to Dead Letter Queue), scale consumer replicas up to partition count, batch DB writes, or increase partition count for hot keys. |
| **"Your AI RAG bot leaked a secret HR memo to an intern!"** | Move permissions to **pre-retrieval ACL filtering** inside BM25 + HNSW search, resolve live IAM groups at query time, and scope Semantic Cache keys by `tenant_id + acl_hash`. |

---

## Easy way to remember this

Preparing for a system design interview is just like **training for a marathon**. Week 1 builds your aerobic base (**building blocks & math**), Weeks 2–3 build endurance (**20 real practice systems**), Week 4 runs timed race simulations (**45-minute mocks graded on a real rubric**), and Day 30 is your **taper and rest** so you step onto the starting line sharp, calm, and ready.

---

## Hands-On Labs

Both labs use only the Python 3 standard library.

### Lab A: Automated L4 / L5 / L6 Mock Interview Scorecard Grader

```python
DIMENSIONS = [
    ("scoping", "Ch 1-2"),
    ("estimation", "Ch 2, 29"),
    ("high_level_design", "Ch 3-4, 9-17"),
    ("deep_dive", "Ch 5, 8, 18-28"),
    ("tradeoffs_reliability", "Ch 6, 23-24"),
    ("communication_time", "Ch 1, 29"),
]

LEVEL_BARS = {
    "L4": {"min_avg": 2.8, "min_dim": 2.0, "deep_dive_min": 2.5},
    "L5": {"min_avg": 3.1, "min_dim": 2.5, "deep_dive_min": 3.0},
    "L6": {"min_avg": 3.5, "min_dim": 3.0, "deep_dive_min": 3.5},
}


def grade_mock(level, scores):
    bar = LEVEL_BARS[level]
    vals = [scores[d] for d, _ in DIMENSIONS]
    avg = round(sum(vals) / len(vals), 2)
    weakest_dim, review_ref = min(DIMENSIONS, key=lambda item: scores[item[0]])

    passed = (
        avg >= bar["min_avg"]
        and min(vals) >= bar["min_dim"]
        and scores["deep_dive"] >= bar["deep_dive_min"]
    )
    if passed and avg >= bar["min_avg"] + 0.35:
        verdict = "Strong Hire"
    elif passed:
        verdict = "Hire"
    elif avg >= bar["min_avg"] - 0.3:
        verdict = "Leaning No"
    else:
        verdict = "No Hire"

    return {"level": level, "avg": avg, "verdict": verdict, "weakest": weakest_dim, "review": review_ref}


l5_strong = grade_mock("L5", {
    "scoping": 3.5, "estimation": 3.5, "high_level_design": 4.0,
    "deep_dive": 3.5, "tradeoffs_reliability": 3.5, "communication_time": 3.5,
})
assert l5_strong["verdict"] == "Strong Hire"

# Same candidate judged against L6 bar misses deep_dive / avg slightly -> actionable fix!
l6_check = grade_mock("L6", {
    "scoping": 3.5, "estimation": 3.5, "high_level_design": 3.5,
    "deep_dive": 3.0, "tradeoffs_reliability": 3.0, "communication_time": 3.5,
})
assert l6_check["verdict"] == "Leaning No"
assert l6_check["weakest"] in ("deep_dive", "tradeoffs_reliability")
print(f"Lab A PASS: L5={l5_strong['verdict']} ({l5_strong['avg']}) | L6={l6_check['verdict']} -> review {l6_check['review']}")
```

### Lab B: 30-Day Study Plan Tracker & Spaced-Repetition Drill Scheduler

```python
STUDY_PLAN = {
    1: "Ch 1-2: R-E-D-S & Math",
    5: "Ch 5-8: Scaling, Consistency & Traps",
    10: "Ch 9-12: Level 1 Starter Designs",
    14: "Mock #1 (Timed 45m)",
    21: "Mock #2 (Timed 45m Peer)",
    24: "Ch 28: AI / RAG Platform",
    26: "Ch 29: 45m Script & Numbers Sheet",
    28: "Mock #4 (Final Timed Peer)",
    30: "Rest & Light 15m Numbers Review",
}


class PrepTracker:
    def __init__(self):
        self.mock_scores = {}   # topic -> score
        self.review_queue = []  # (due_day, topic)

    def record_mock(self, day, topic, score):
        self.mock_scores[topic] = score
        # Spaced repetition: weak topics (< 3.2) return in +2 days and +5 days
        if score < 3.2:
            self.review_queue.append((min(29, day + 2), f"Re-drill {topic}"))
            self.review_queue.append((min(29, day + 5), f"Final check {topic}"))

    def tasks_for_day(self, day):
        tasks = []
        if day in STUDY_PLAN:
            tasks.append(STUDY_PLAN[day])
        for due_day, item in self.review_queue:
            if due_day == day:
                tasks.append(item)
        return tasks


tracker = PrepTracker()
tracker.record_mock(day=14, topic="Ticket Booking", score=2.7)
tracker.record_mock(day=21, topic="AI / RAG Platform", score=3.6)

assert "Re-drill Ticket Booking" in tracker.tasks_for_day(16)
assert "Final check Ticket Booking" in tracker.tasks_for_day(19)
assert all("AI / RAG" not in item for _, item in tracker.review_queue)
assert tracker.tasks_for_day(30) == ["Rest & Light 15m Numbers Review"]
print("Lab B PASS: 30-day prep tracker & spaced-repetition scheduler verified")
```

### 3 quick variations to try

1. **Multi-round trend tracker:** Store a list of mock scorecards over 4 weeks and verify whether your average across the 6 dimensions is trending upward week-over-week.
2. **Weighted L6 rubric:** Give `deep_dive` and `tradeoffs_reliability` `2×` weight for L6 scoring while keeping all 6 dimensions equal weight for L4.
3. **Random rapid-fire flashcard runner:** Put the 8 curveballs from the table above into a Python list, shuffle them, and print one every 15 seconds while you speak your answer aloud!

---

## 5 Interviewer Follow-Up Questions & Strong Answers

1. **How do I know if I am ready for my real system design interview?**  
   You are ready when you can pick **any random prompt**, open a blank canvas, and calmly hit `R → E → D → S → Wrap-Up` in 45 minutes with a working design by minute 25 and **zero scores below 3.0** across two consecutive peer mocks.

2. **What is the single biggest difference between getting leveled at L5 vs. L6 on the exact same question?**  
   Scope of ownership and failure realism. An L5 designs a clean, scalable system with solid trade-offs. An L6 also anticipates **operational reality**—cost drivers, gradual migrations, blast-radius isolation, multi-region failover, and how teams actually operate and monitor the system at 3 a.m.

3. **What if I get a domain I have never seen before (like an Ad Tech auction or Satellite Telemetry)?**  
   Never panic—every unfamiliar product is just the same core building blocks wearing a different hat! Fall back cleanly to **R-E-D-S**: clarify the 3 core user actions, compute QPS and storage, match traffic clues with your **Pattern Picker**, and build from first principles.

4. **Should I prepare differently for a virtual whiteboard (Excalidraw/Miro) vs. a physical whiteboard?**  
   Yes! On virtual whiteboards, practice dragging boxes, grouping sub-systems, and zooming cleanly for 15 minutes before interview day so awkward UI fumbling doesn't eat 8 minutes of your clock. Keep labels short (`API GW`, `Orders DB`, `Kafka`) and arrows tidy.

5. **What if I stumble badly in the first 10 minutes—can I still pass?**  
   Absolutely! Interviewers weight the **middle and end** (`D` and `S`, minutes 15–40) far more heavily than a rocky start. Acknowledge the hiccup calmly, reset on the board (*"Let's tighten our baseline flow and move right into the scaling deep-dive"*), and finish strong.

---

## 30-second master recap of the entire book

- **Part 1 — Foundations & Building Blocks (Ch 1–4):** Run **R-E-D-S** (`0–5m R`, `5–10m E`, `10–25m D`, `25–40m S`, `40–45m Wrap-Up`). Round math (`1 day ≈ 10^5 s`, `100M/day ≈ 1k QPS`, Peak `3×`). Know your core bricks: DNS, CDN, L4/L7 Load Balancers, API Gateways, Stateless Compute, SQL vs. NoSQL, Redis Caches, and Kafka Queues.
- **Part 2 — Distributed Patterns & Defenses (Ch 5–8):** Scale reads (CDN, Cache-Aside, Read Replicas) and writes (Sharding, Consistent Hashing, Queues, LSM-Trees). Pick CAP/PACELC deliberately; protect mutations with Idempotency, Outbox, Sagas, and Locks. Use WebSockets/SSE for real-time, Inverted Indexes/Tries for search, and Geohash/H3 for location. Always defend against hot keys, thundering herds, and cascading retries.
- **Part 3 — Level 1 Starter Systems (Ch 9–12):** URL Shortener (Base62 + cache), Distributed Rate Limiter (Redis Lua Token Bucket / Sliding Window), Key-Value Store (Consistent Hashing + Quorum + LSM), Unique ID Generator (Snowflake 64-bit).
- **Part 4 — Level 2 Intermediate Systems (Ch 13–17):** News Feed (Hybrid Fan-Out), Chat (WebSocket Gateways + Session Map), Notifications (Priority Queues + Retries + Dedupe), Typeahead (Top-K Trie + Debounce), Web Crawler (Front/Back Frontier + Bloom Filter + SimHash).
- **Part 5 — Level 3 Advanced Systems (Ch 18–22):** Cloud File Storage (Chunked Delta Sync + Pre-Signed URLs), Video Streaming (Async Transcode + HLS/DASH + CDN), Ride-Hailing (Geohash/H3 + Live Driver Matching), Proximity & Maps (Spatial Indexing + Routing), and Distributed Job Scheduler (DB/Redis Leases + Retries + Idempotency).
- **Part 6 — Core Level 4 Staff Systems (Ch 23–28, Practices 15–20):** Ticket Booking, Payments & Double-Entry Ledger, E-Commerce Flash Sale, Real-Time Metrics, Collaborative Document Editor (OT/CRDT), and Enterprise AI / RAG Platform.
- **Part 7 — Extended Level 1 Beginner Projects (Ch 29–36, Practices 21–28):** Pastebin, Smart Parking Lot, Feature Flags (LaunchDarkly), Uptime Monitor (Pingdom), Gaming Leaderboard, Live Polling, Image Upload & Thumbnails, and Distributed Cache Cluster.
- **Part 8 — Extended Level 2 Intermediate Projects (Ch 37–44, Practices 29–36):** Instagram Photo & Reels, Food Delivery (DoorDash/Swiggy), Hotel Booking (Airbnb), Music Streaming (Spotify), Nested Comments (Reddit), Digital Wallet P2P (Venmo), Job Board & Matching, and Product Reviews & Q&A.
- **Part 9 — Extended Level 3 Advanced Projects (Ch 45–51, Practices 37–43):** Video Conferencing (Zoom SFU), Live Streaming & Chat (Twitch LL-HLS), Distributed Log Aggregation (ELK), Real-Time Ad Click Billing, Distributed Message Broker (Kafka), Search Engine & PageRank, and Multi-Tenant SaaS Billing & Metering.
- **Part 10 — Extended Level 4 Staff & Principal Projects (Ch 52–58, Practices 44–50):** Stock Exchange Matching Engine, Real-Time Fraud Detection, Distributed Lock & Consensus (Raft/etcd), Global Active-Active Database (Spanner/CockroachDB), Distributed CI/CD (GitHub Actions/Firecracker), Real-Time Recommendation Engine (TikTok/Netflix), and Enterprise Multi-Agent AI Orchestration.
- **Part 11 — Final Interview Playbooks (Ch 59–60):** The **45-Minute Interview Script & Numbers Cheat Sheet** and **L4/L5/L6 Mock Scorecards & 30-Day Prep Plan**.

Every single one of all **50 practice projects** includes **R-E-D-S pacing, UML diagrams (`classDiagram` + `sequenceDiagram`/`stateDiagram-v2`), detailed SQL/NoSQL schema design (`erDiagram` + DDL/indexes), and runnable Python 3 labs**. Trust your checklist, breathe, enjoy the conversation, and go earn that offer!

---

## Technical References

- [Google Careers: Software Engineering Interview Prep & System Design Guide](https://buildyourfuture.withgoogle.com/resources)
- [Meta Engineering: Preparing for Your System Design Interview](https://www.metacareers.com/life/preparing-for-your-software-engineering-interview-at-meta/)
- [Will Larson: Staff Engineer — Leadership Beyond the Management Track](https://staffeng.com/)
- [Alex Xu: System Design Interview — An Insider's Guide](https://bytebytego.com/)
- [Hello Interview: System Design in a Hurry & Grading Rubrics](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction)
