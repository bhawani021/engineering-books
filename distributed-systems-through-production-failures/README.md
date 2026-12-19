# Distributed Systems Through Production Failures

**Bhawani Shanker**

A practical, incident-driven guide to designing, diagnosing, and operating distributed systems through 50 production failure scenarios, each paired with architecture diagrams, structured investigation steps, runnable Python 3 labs, and interview questions.

## Table of Contents

### Part 1 — Database Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 1 | [Someone Accidentally Deleted Production Data](part-01-database-failures/chapter-01-accidental-data-deletion.md) | PITR, WAL, transaction logs |
| 2 | [Database Connections Are Exhausted](part-01-database-failures/chapter-02-connection-exhaustion.md) | Connection pooling, resource management |
| 3 | [A Single Query Brought Down the Database](part-01-database-failures/chapter-03-slow-queries.md) | Indexing, execution plans |
| 4 | [Database Deadlocks During Peak Traffic](part-01-database-failures/chapter-04-database-deadlocks.md) | Locking, isolation levels |
| 5 | [The Primary Database Suddenly Failed](part-01-database-failures/chapter-05-database-failover.md) | Replication, failover, RTO, RPO |

### Part 2 — Distributed Data and Consistency Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 6 | [Customer Charged Twice for a Single Payment](part-02-distributed-data-and-consistency-failures/chapter-06-duplicate-payment.md) | Idempotency, deduplication |
| 7 | [Money Debited but Never Credited](part-02-distributed-data-and-consistency-failures/chapter-07-missing-credit.md) | Saga, compensation, reconciliation |
| 8 | [Customer Sees an Outdated Account Balance](part-02-distributed-data-and-consistency-failures/chapter-08-stale-balance.md) | Replication lag, consistency |
| 9 | [Two Customers Purchased the Last Available Product](part-02-distributed-data-and-consistency-failures/chapter-09-overselling.md) | Race conditions, concurrency control |
| 10 | [Data Became Inconsistent Across Microservices](part-02-distributed-data-and-consistency-failures/chapter-10-inconsistent-service-data.md) | Transactional outbox, CDC |

### Part 3 — Microservices Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 11 | [One Microservice Brought Down the Entire Platform](part-03-microservices-failures/chapter-11-cascading-failure.md) | Cascading failures, circuit breakers |
| 12 | [Retries Made the Outage Worse](part-03-microservices-failures/chapter-12-retry-storm.md) | Exponential backoff, jitter |
| 13 | [A Slow Dependency Exhausted All Application Threads](part-03-microservices-failures/chapter-13-thread-exhaustion.md) | Bulkheads, timeouts |
| 14 | [A New API Version Broke Existing Consumers](part-03-microservices-failures/chapter-14-api-compatibility.md) | API compatibility, contract testing |
| 15 | [Services Could No Longer Discover Each Other](part-03-microservices-failures/chapter-15-service-discovery.md) | Service discovery, DNS |

### Part 4 — Kafka and Event-Driven Architecture Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 16 | [Kafka Consumer Lag Reached Millions of Messages](part-04-kafka-and-event-driven-architecture-failures/chapter-16-consumer-lag.md) | Consumer scaling, throughput |
| 17 | [The Same Event Was Processed Multiple Times](part-04-kafka-and-event-driven-architecture-failures/chapter-17-duplicate-events.md) | Delivery guarantees, idempotency |
| 18 | [Events Arrived in the Wrong Order](part-04-kafka-and-event-driven-architecture-failures/chapter-18-event-ordering.md) | Partitioning, ordering |
| 19 | [A Single Corrupted Message Blocked Processing](part-04-kafka-and-event-driven-architecture-failures/chapter-19-poison-messages.md) | Poison messages, dead-letter queues |
| 20 | [Kafka Brokers Failed During Peak Business Hours](part-04-kafka-and-event-driven-architecture-failures/chapter-20-broker-failure.md) | ISR, replication, acknowledgements |

### Part 5 — Caching Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 21 | [Redis Failure Overwhelmed the Database](part-05-caching-failures/chapter-21-redis-outage.md) | Cache dependency, graceful degradation |
| 22 | [Millions of Cache Entries Expired Simultaneously](part-05-caching-failures/chapter-22-cache-avalanche.md) | Cache avalanche, TTL jitter |
| 23 | [Customers Received Stale Pricing Information](part-05-caching-failures/chapter-23-stale-pricing.md) | Cache invalidation |
| 24 | [Thousands of Requests Rebuilt the Same Cache Entry](part-05-caching-failures/chapter-24-cache-stampede.md) | Cache stampede, singleflight |
| 25 | [One Popular Product Overloaded a Redis Node](part-05-caching-failures/chapter-25-hot-keys.md) | Hot keys, sharding |

### Part 6 — Scalability and Performance Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 26 | [The Platform Failed During a Flash Sale](part-06-scalability-and-performance-failures/chapter-26-flash-sale-failure.md) | Capacity planning, load testing |
| 27 | [API Latency Increased from 100 ms to 10 Seconds](part-06-scalability-and-performance-failures/chapter-27-tail-latency.md) | Tail latency, distributed tracing |
| 28 | [A Memory Leak Crashed Production Services](part-06-scalability-and-performance-failures/chapter-28-memory-leak.md) | Heap analysis, garbage collection |
| 29 | [One Customer Consumed Most Platform Resources](part-06-scalability-and-performance-failures/chapter-29-noisy-neighbour.md) | Multi-tenancy, noisy neighbours |
| 30 | [Autoscaling Failed to Handle a Traffic Spike](part-06-scalability-and-performance-failures/chapter-30-autoscaling.md) | Reactive and predictive scaling |

### Part 7 — Kubernetes and Cloud Infrastructure Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 31 | [Kubernetes Pods Entered CrashLoopBackOff](part-07-kubernetes-and-cloud-infrastructure-failures/chapter-31-crashloopbackoff.md) | Container diagnostics |
| 32 | [Production Pods Were Repeatedly OOMKilled](part-07-kubernetes-and-cloud-infrastructure-failures/chapter-32-oomkilled-pods.md) | Memory limits, resource sizing |
| 33 | [A Bad Deployment Caused Complete Downtime](part-07-kubernetes-and-cloud-infrastructure-failures/chapter-33-bad-deployment.md) | Canary, blue-green, rollback |
| 34 | [An Entire Availability Zone Went Down](part-07-kubernetes-and-cloud-infrastructure-failures/chapter-34-availability-zone-outage.md) | Multi-AZ architecture |
| 35 | [A Cloud Region Became Unavailable](part-07-kubernetes-and-cloud-infrastructure-failures/chapter-35-region-outage.md) | Disaster recovery, multi-region architecture |

### Part 8 — Networking and Configuration Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 36 | [An Expired TLS Certificate Stopped All Transactions](part-08-networking-and-configuration-failures/chapter-36-expired-tls-certificate.md) | Certificate lifecycle management |
| 37 | [A DNS Misconfiguration Made the Platform Unreachable](part-08-networking-and-configuration-failures/chapter-37-dns-misconfiguration.md) | DNS, TTL, propagation |
| 38 | [Network Partition Created Conflicting Leaders](part-08-networking-and-configuration-failures/chapter-38-split-brain.md) | Split brain, consensus, quorum |
| 39 | [A Load Balancer Routed Traffic to Unhealthy Servers](part-08-networking-and-configuration-failures/chapter-39-unhealthy-targets.md) | Health checks, traffic management |
| 40 | [A Configuration Change Triggered a Global Outage](part-08-networking-and-configuration-failures/chapter-40-configuration-outage.md) | Configuration validation, feature flags |

### Part 9 — Observability and Operational Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 41 | [Customers Reported an Outage Before Monitoring Did](part-09-observability-and-operational-failures/chapter-41-monitoring-blind-spot.md) | SLIs, SLOs, synthetic monitoring |
| 42 | [Thousands of Alerts Hid the Actual Problem](part-09-observability-and-operational-failures/chapter-42-alert-storm.md) | Alert fatigue, correlation |
| 43 | [Engineers Could Not Trace a Failed Transaction](part-09-observability-and-operational-failures/chapter-43-distributed-tracing.md) | Distributed tracing, correlation IDs |
| 44 | [Logging Exhausted Production Disk Space](part-09-observability-and-operational-failures/chapter-44-disk-exhaustion-logging.md) | Log management, retention |
| 45 | [Backups Existed but Recovery Failed](part-09-observability-and-operational-failures/chapter-45-failed-restore.md) | Backup validation, recovery drills |

### Part 10 — Advanced Enterprise and Fintech Failures

| Chapter | Production failure scenario | Key concepts |
|---:|---|---|
| 46 | [Payment Gateway Timed Out After Processing a Payment](part-10-advanced-enterprise-and-fintech-failures/chapter-46-gateway-timeout.md) | Ambiguous outcomes, reconciliation |
| 47 | [Financial Reports Did Not Match Transaction Records](part-10-advanced-enterprise-and-fintech-failures/chapter-47-financial-reconciliation.md) | Data integrity, auditability |
| 48 | [A Zero-Downtime Database Migration Went Wrong](part-10-advanced-enterprise-and-fintech-failures/chapter-48-database-migration.md) | Expand-contract, schema evolution |
| 49 | [A Batch Processing Failure Delayed Financial Settlement](part-10-advanced-enterprise-and-fintech-failures/chapter-49-batch-settlement-failure.md) | Checkpointing, replay, recovery |
| 50 | [A Global Payment Platform Suffered a Multi-System Outage](part-10-advanced-enterprise-and-fintech-failures/chapter-50-multi-system-outage.md) | Incident command, resilience, business continuity |
