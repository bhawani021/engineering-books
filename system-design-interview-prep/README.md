# System Design Interview Preparation: From Zero to Offer

**Bhawani Shanker**

A plain-English, step-by-step System Design Interview handbook—teaching the repeatable 4-step **R-E-D-S** framework (Requirements → Estimations → Design → Scale/Deep-Dive), core building blocks, distributed patterns, **50 complete progressive practice projects** (Level 1 Beginner → Level 4 Staff & Principal)—every single project complete with **UML diagrams** (`classDiagram` + `sequenceDiagram`/`stateDiagram-v2`), **detailed Database & Storage Schema Design** (`erDiagram` + SQL DDL / NoSQL key & index specs), and **runnable Python 3 prototypes**—plus final 45-minute mock playbooks.

## How This Book Flows (60 Chapters · 50 Complete Practice Projects)

1. **Part 1 (Ch 1–4) — Start Here:** How interviews are scored (L4/L5/L6), the **R-E-D-S** framework, back-of-the-envelope math, and core building blocks.
2. **Part 2 (Ch 5–8) — Must-Know Distributed Patterns:** Scaling reads & writes, CAP/PACELC & reliability, real-time/search/location indexing, and surviving "What if traffic grows 10×?".
3. **Parts 3–6 (Ch 9–28) — Core 20 Practice Projects (Levels 1 → 4):** Classic warm-ups through Staff-level fintech & AI/RAG systems—all with UML + detailed schemas.
4. **Parts 7–10 (Ch 29–58) — Extended 30 Practice Projects (Levels 1 → 4):** 30 more high-frequency beginner-to-principal designs covering consumer apps, marketplaces, media, streaming, consensus, global databases, CI/CD, recommendations, and multi-agent AI—all with UML + detailed schemas.
5. **Part 11 (Ch 59–60) — Final Interview Playbooks:** 45-Minute Pacing Script, 1-Page Numbers Cheat Sheet, Pattern Picker, L4–L6 Mock Scorecards & 30-Day Prep Plan.

---

## Table of Contents

### Part 1 — Start Here: How System Design Interviews Work & Core Building Blocks

| Chapter | Title | What you will remember |
|---:|---|---|
| 1 | [How to Crack Any System Design Interview](part-01-how-interviews-work-and-building-blocks/chapter-01-how-to-crack-system-design-interviews.md) | **R-E-D-S** 45-minute framework & L4/L5/L6 scoring rubric |
| 2 | [Requirements and Back-of-the-Envelope Math](part-01-how-interviews-work-and-building-blocks/chapter-02-requirements-and-estimations.md) | 5 clarifying questions, QPS/storage shortcuts & 8 latency numbers |
| 3 | [Core Building Blocks Part 1: Traffic & Compute](part-01-how-interviews-work-and-building-blocks/chapter-03-building-blocks-traffic-and-compute.md) | DNS, CDN, L4/L7 Load Balancers, API Gateways, Stateless Services, Rate Limiters |
| 4 | [Core Building Blocks Part 2: Data, Caching & Queues](part-01-how-interviews-work-and-building-blocks/chapter-04-building-blocks-data-caching-and-queues.md) | SQL vs. NoSQL, B-Tree vs. LSM, Caching patterns, Queues & Object Storage |

### Part 2 — Must-Know Distributed Patterns & Interview Defenses

| Chapter | Title | What you will remember |
|---:|---|---|
| 5 | [Scaling Reads and Writes](part-02-distributed-patterns-and-defenses/chapter-05-scaling-reads-and-writes.md) | Read/write scaling levers, Consistent Hashing + Virtual Nodes & Hot Keys |
| 6 | [Reliability, Consistency, and Trade-Offs](part-02-distributed-patterns-and-defenses/chapter-06-reliability-consistency-and-tradeoffs.md) | CAP/PACELC, Idempotency Keys, Backoff+Jitter, Circuit Breakers & Sagas |
| 7 | [Real-Time Updates, Search, and Location Indexing](part-02-distributed-patterns-and-defenses/chapter-07-realtime-search-and-location.md) | Polling/SSE/WebSockets, Inverted Indexes, Geohash, Quadtree & H3 |
| 8 | [Common Interview Traps and Answering "What If Traffic Grows 10×?"](part-02-distributed-patterns-and-defenses/chapter-08-interview-traps-and-scaling-10x.md) | 7 classic traps & the 5-point **E-A-C-D-S** 10× scaling playbook |

### Part 3 — Core Starter Practice Projects (Level 1 — Practices 1–4)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 9 | [Practice 1 — Design a URL Shortener (TinyURL / Bitly)](part-03-starter-practice-examples/chapter-09-practice-01-url-shortener.md) | Base62, KGS/Snowflake, 301 vs. 302, hot-link caching |
| 10 | [Practice 2 — Design a Distributed Rate Limiter](part-03-starter-practice-examples/chapter-10-practice-02-distributed-rate-limiter.md) | Token Bucket, Sliding Window, Redis Lua atomicity, `429 Retry-After` |
| 11 | [Practice 3 — Design a Key-Value Store (DynamoDB / Redis-style)](part-03-starter-practice-examples/chapter-11-practice-03-key-value-store.md) | Consistent hashing, `R+W>N` quorums, Vector Clocks, Merkle Trees, LSM |
| 12 | [Practice 4 — Design a Distributed Unique ID Generator (Snowflake)](part-03-starter-practice-examples/chapter-12-practice-04-distributed-unique-id-generator.md) | 64-bit Snowflake layout, 4,096 IDs/ms/node, clock-drift safety |

### Part 4 — Core Intermediate Practice Projects (Level 2 — Practices 5–9)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 13 | [Practice 5 — Design a Social Media News Feed (X / Instagram)](part-04-intermediate-practice-examples/chapter-13-practice-05-social-media-news-feed.md) | Hybrid push/pull celebrity fan-out, Redis feed cache, cursor pagination |
| 14 | [Practice 6 — Design a Chat & Messaging System (WhatsApp / Slack)](part-04-intermediate-practice-examples/chapter-14-practice-06-chat-and-messaging-system.md) | Stateful WebSockets, offline cursor sync, group fan-out, presence TTL |
| 15 | [Practice 7 — Design a Notification System (Push / SMS / Email)](part-04-intermediate-practice-examples/chapter-15-practice-07-notification-system.md) | Priority queues, dedup, quiet hours, multi-provider failover & DLQ |
| 16 | [Practice 8 — Design Typeahead / Search Autocomplete](part-04-intermediate-practice-examples/chapter-16-practice-08-typeahead-autocomplete.md) | Pre-computed Top-K Trie, async log aggregation, debouncing & prefix sharding |
| 17 | [Practice 9 — Design a Web Crawler](part-04-intermediate-practice-examples/chapter-17-practice-09-web-crawler.md) | Priority & Politeness URL frontier, Bloom Filters, SimHash & spider traps |

### Part 5 — Core Advanced Practice Projects (Level 3 — Practices 10–14)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 18 | [Practice 10 — Design Cloud File Storage & Sync (Google Drive / Dropbox)](part-05-advanced-practice-examples/chapter-18-practice-10-cloud-file-storage.md) | 4 MB chunking, SHA-256 dedup, delta sync, pre-signed S3 & conflict forks |
| 19 | [Practice 11 — Design a Video Streaming Platform (YouTube / Netflix)](part-05-advanced-practice-examples/chapter-19-practice-11-video-streaming-platform.md) | Parallel DAG transcoding, HLS/DASH adaptive bitrate & CDN/ISP edge caching |
| 20 | [Practice 12 — Design a Ride-Hailing System (Uber / Lyft)](part-05-advanced-practice-examples/chapter-20-practice-12-ride-hailing-system.md) | In-memory Geo index, Geohash/H3 matching, atomic driver lock & surge pricing |
| 21 | [Practice 13 — Design a Proximity & Maps Service (Yelp / Google Maps)](part-05-advanced-practice-examples/chapter-21-practice-13-proximity-and-maps-service.md) | Quadtree vs. Geohash, CDN map tiles, road-graph routing & live traffic ETA |
| 22 | [Practice 14 — Design a Distributed Job Scheduler](part-05-advanced-practice-examples/chapter-22-practice-14-distributed-job-scheduler.md) | Timing wheels, worker leases/heartbeats, fencing tokens & idempotent retries |

### Part 6 — Core Staff Practice Projects (Level 4 — Practices 15–20)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 23 | [Practice 15 — Design a Ticket Booking System (Ticketmaster / BookMyShow)](part-06-staff-practice-examples/chapter-23-practice-15-ticket-booking-system.md) | Zero overselling locks, 10-min seat holds, Virtual Waiting Room |
| 24 | [Practice 16 — Design a Payment System & Double-Entry Ledger (Stripe / UPI)](part-06-staff-practice-examples/chapter-24-practice-16-payment-system-and-ledger.md) | Immutable double-entry ledger, idempotency, Outbox + PSP webhooks & 3-way recon |
| 25 | [Practice 17 — Design an E-Commerce Flash Sale & Inventory Platform (Amazon)](part-06-staff-practice-examples/chapter-25-practice-17-ecommerce-flash-sale.md) | Sharded inventory buckets, checkout Saga + compensations & price snapshots |
| 26 | [Practice 18 — Design a Real-Time Metrics & Monitoring System (Datadog / Prometheus)](part-06-staff-practice-examples/chapter-26-practice-18-realtime-metrics-monitoring.md) | Pull vs. Push, Gorilla TSDB compression, rollups, cardinality caps & alerts |
| 27 | [Practice 19 — Design a Collaborative Document Editor (Google Docs)](part-06-staff-practice-examples/chapter-27-practice-19-collaborative-document-editor.md) | Operational Transformation (OT) vs. CRDTs, sticky WS rooms & snapshots |
| 28 | [Practice 20 — Design an AI / RAG Chat & Search Platform at Scale](part-06-staff-practice-examples/chapter-28-practice-20-ai-rag-platform.md) | Hybrid search, pre-retrieval ACLs, SSE streaming, semantic cache & guardrails |

### Part 7 — Extended Beginner Practice Projects (Level 1 — Practices 21–28)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 29 | [Practice 21 — Design Pastebin / Code Snippet Service](part-07-extended-beginner-practices/chapter-29-practice-21-pastebin.md) | Metadata SQL + S3 blobs, KGS Base62, TTL sweepers & atomic burn-after-read |
| 30 | [Practice 22 — Design a Smart Parking Lot & Occupancy System](part-07-extended-beginner-practices/chapter-30-practice-22-smart-parking-lot.md) | OOP + distributed edge-first gates, nearest-spot min-heap, dynamic pricing |
| 31 | [Practice 23 — Design a Feature Flag & Dynamic Config Service (LaunchDarkly)](part-07-extended-beginner-practices/chapter-31-practice-23-feature-flag-service.md) | Local `<1ms` SDK eval, deterministic hash rollouts & `<2s` SSE kill-switch |
| 32 | [Practice 24 — Design an Uptime & API Health Monitoring Service (Pingdom)](part-07-extended-beginner-practices/chapter-32-practice-24-uptime-monitoring-service.md) | 2-of-3 multi-region probe quorum, consistent-hash scheduling & hysteresis |
| 33 | [Practice 25 — Design a Real-Time Gaming Leaderboard Service](part-07-extended-beginner-practices/chapter-33-practice-25-gaming-leaderboard.md) | Redis `ZSET` Skip Lists, timestamp tie-breaking, snapshots & range sharding |
| 34 | [Practice 26 — Design a Live Polling & Voting System](part-07-extended-beginner-practices/chapter-34-practice-26-live-polling-voting.md) | Double-vote prevention, 500k/s Kafka + sharded counters & SSE live tally |
| 35 | [Practice 27 — Design an Image Upload, Resize & CDN Thumbnail Service](part-07-extended-beginner-practices/chapter-35-practice-27-image-upload-thumbnail.md) | Pre-signed S3 uploads, eager vs. edge resize, EXIF strip & SHA-256 dedup |
| 36 | [Practice 28 — Design a Distributed Cache Cluster (Memcached / Redis)](part-07-extended-beginner-practices/chapter-36-practice-28-distributed-cache-cluster.md) | `O(1)` LRU/LFU internals, consistent hashing, lazy/active TTL & failover |

### Part 8 — Extended Intermediate Practice Projects (Level 2 — Practices 29–36)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 37 | [Practice 29 — Design an Instagram Photo & Reels Sharing Platform](part-08-extended-intermediate-practices/chapter-37-practice-29-instagram-photo-reels.md) | Multi-res CDN pipeline, 24h Stories TTL, batched like counters & Explore index |
| 38 | [Practice 30 — Design a Food Delivery Platform (DoorDash / Swiggy / Zomato)](part-08-extended-intermediate-practices/chapter-38-practice-30-food-delivery-platform.md) | 3-sided marketplace, Order State Machine, two-part ETA & courier batching |
| 39 | [Practice 31 — Design a Hotel & Vacation Rental Booking System (Airbnb / Booking.com)](part-08-extended-intermediate-practices/chapter-39-practice-31-hotel-booking-system.md) | Date-range search, zero double-booking (`CHECK` & `EXCLUDE`), dynamic pricing |
| 40 | [Practice 32 — Design a Podcast & Music Streaming Service (Spotify)](part-08-extended-intermediate-practices/chapter-40-practice-32-music-streaming-service.md) | Chunked `OGG`/`AAC` CDN edge, DRM offline licenses, library sync & royalties |
| 41 | [Practice 33 — Design a Commenting & Nested Discussion Thread System (Reddit)](part-08-extended-intermediate-practices/chapter-41-practice-33-commenting-nested-threads.md) | Materialized Path trees, lazy replies, Wilson Score ranking & tombstones |
| 42 | [Practice 34 — Design a Digital Wallet & Peer-to-Peer Transfer Service (Venmo / PayPal)](part-08-extended-intermediate-practices/chapter-42-practice-34-digital-wallet-p2p.md) | Deadlock-free ordered locks, double-entry ledger, cross-shard Saga & velocity caps |
| 43 | [Practice 35 — Design a Job Board & Candidate Matching Platform (LinkedIn Jobs)](part-08-extended-intermediate-practices/chapter-43-practice-35-job-board-matching.md) | Multi-facet Elasticsearch, 2-stage skill matching, ATS webhooks & Percolator alerts |
| 44 | [Practice 36 — Design a Product Review, Ratings & Q&A System](part-08-extended-intermediate-practices/chapter-44-practice-36-product-reviews-ratings.md) | Incremental `O(1)` star histograms, verified purchases, moderation & keyset paging |

### Part 9 — Extended Advanced Practice Projects (Level 3 — Practices 37–43)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 45 | [Practice 37 — Design a Video Conferencing & Live Webinar Platform (Zoom / Google Meet)](part-09-extended-advanced-practices/chapter-45-practice-37-video-conferencing.md) | WebRTC signaling/STUN/TURN, SFU + Simulcast, cascading SFUs & cloud recording |
| 46 | [Practice 38 — Design a Live Streaming & Chat Platform (Twitch / YouTube Live)](part-09-extended-advanced-practices/chapter-46-practice-38-live-streaming-chat.md) | RTMP/SRT ingest, LL-HLS origin shield, 2-tier chat pub/sub & priority shedding |
| 47 | [Practice 39 — Design a Distributed Log Aggregation & Search Platform (ELK / Splunk)](part-09-extended-advanced-practices/chapter-47-practice-39-distributed-log-aggregation.md) | Ring-buffer agents, Hot/Warm/Cold ILM inverted indexes, PII scrub & isolation |
| 48 | [Practice 40 — Design a Real-Time Ad Click Aggregation & Billing Pipeline](part-09-extended-advanced-practices/chapter-48-practice-40-ad-click-aggregation.md) | 1-min tumbling windows + watermarks, fraud dedup & reconciled Lambda billing |
| 49 | [Practice 41 — Design a Distributed Message Broker & Event Streaming Platform (Kafka)](part-09-extended-advanced-practices/chapter-49-practice-41-distributed-message-broker.md) | Segmented commit logs, Zero-Copy `sendfile`, ISR/HW, KRaft & log compaction |
| 50 | [Practice 42 — Design a Search Engine & Page Ranking System (Google Search)](part-09-extended-advanced-practices/chapter-50-practice-42-search-engine-ranking.md) | Doc-partitioned inverted index, BM25 + PageRank, scatter-gather top-K & snippets |
| 51 | [Practice 43 — Design a Multi-Tenant SaaS Billing & Usage Metering Engine](part-09-extended-advanced-practices/chapter-51-practice-43-saas-billing-metering.md) | Idempotent metering, integer tiered/proration math, immutable invoices & dunning |

### Part 10 — Extended Staff & Principal Practice Projects (Level 4 — Practices 44–50)

| Chapter | Practice Project (UML + Schema Included) | Key Deep Dives |
|---:|---|---|
| 52 | [Practice 44 — Design a Stock Exchange & Low-Latency Order Matching Engine](part-10-extended-staff-practices/chapter-52-practice-44-stock-exchange-matching-engine.md) | Single-threaded Price-Time FIFO book, Sequencer/Disruptor & deterministic replay |
| 53 | [Practice 45 — Design a Real-Time Fraud Detection & Risk Scoring Engine](part-10-extended-staff-practices/chapter-53-practice-45-realtime-fraud-detection.md) | `<100ms` feature store velocity, Rules + ML ensemble, shadow mode & chargebacks |
| 54 | [Practice 46 — Design a Distributed Lock Manager & Consensus Coordination Service (ZooKeeper / etcd)](part-10-extended-staff-practices/chapter-54-practice-46-distributed-lock-consensus.md) | Raft quorum consensus, TTL leases, monotonic fencing tokens & `ReadIndex` |
| 55 | [Practice 47 — Design a Multi-Region Active-Active Globally Distributed Database (Spanner / CockroachDB)](part-10-extended-staff-practices/chapter-55-practice-47-global-distributed-database.md) | Multi-Raft 64 MB ranges, 2PC on Raft, TrueTime vs. HLC MVCC & GDPR pinning |
| 56 | [Practice 48 — Design a Distributed CI/CD & Artifact Build Platform (GitHub Actions)](part-10-extended-staff-practices/chapter-56-practice-48-distributed-cicd-platform.md) | DAG workflow engine, Firecracker MicroVM warm pools, content cache & OIDC deploys |
| 57 | [Practice 49 — Design a Real-Time Recommendation & Personalization Engine (TikTok / Netflix)](part-10-extended-staff-practices/chapter-57-practice-49-recommendation-engine.md) | 4-stage funnel (Two-Tower ANN → Rank → Re-Rank), live session vectors & bandits |
| 58 | [Practice 50 — Design an Enterprise Multi-Agent AI Orchestration & Evaluation Platform](part-10-extended-staff-practices/chapter-58-practice-50-enterprise-multi-agent-ai.md) | Durable step checkpoints, sandboxed OAuth tool gateway, HITL, loop breakers & replay |

### Part 11 — Final Interview Playbooks

| Chapter | Title | What you will remember |
|---:|---|---|
| 59 | [The 45-Minute Interview Script & Numbers Cheat Sheet](part-11-final-interview-playbooks/chapter-59-45-minute-interview-script-and-cheat-sheet.md) | Minute-by-minute R-E-D-S pacing, 1-page numbers card & Pattern Picker |
| 60 | [Mock Interview Scorecards, Grading Rubric & 30-Day Prep Plan](part-11-final-interview-playbooks/chapter-60-mock-scorecards-and-30-day-prep-plan.md) | L4/L5/L6 grading rubric, 30-day plan, curveball drills & full 60-chapter recap |
