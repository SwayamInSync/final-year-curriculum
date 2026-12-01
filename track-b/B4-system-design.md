---
title: "B4 · System Design"
parent: "Track B: Engineering and Career Preparation"
nav_order: 5
---

# CRP-B4 · System Design

| | |
|---|---|
| **Track** | B: Engineering and Career Preparation |
| **Weeks** | 31–34 (4 weeks) |
| **Credits** | 2 (≈ 52 hours) |
| **Weekly load** | 5 h reading and lectures · 8 h design practice |
| **Prerequisite** | CRP-B1 |
| **Leads to** | CRP-B5 |

## 1. Course description

This course teaches the design of scalable, reliable software systems at two levels:

- **High-level design (HLD):** components, data, and their interactions at scale.
- **Low-level design (LLD):** classes and interfaces within a component, continued from CRP-B1.

It also covers the design of ML and LLM-based systems for students targeting ML and AI engineering roles. Interviews for new graduates test mainly LLD and the fundamentals of HLD. The course therefore stresses reasoning about requirements, scale, data, and trade-offs over memorised architectures.

## 2. Course objectives

1. Teach the building blocks of distributed systems and the trade-offs between them.
2. Teach a repeatable method for design interviews.
3. Give practice designing common product systems, ML systems, and LLM systems.
4. Complete the LLD problem set begun in CRP-B1.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Explain caching, replication, partitioning, consistency models, queues, and load balancing, and choose among them. | Understand (L2) |
| CO2 | Estimate load, storage, and bandwidth for a system from its requirements. | Apply (L3) |
| CO3 | Produce a complete high-level design with APIs, a data model, and deep dives into bottlenecks. | Create (L6) |
| CO4 | Design an ML or LLM-based system covering data, model, serving, evaluation, and monitoring. | Create (L6) |
| CO5 | Defend design decisions under questioning in a 45-minute interview. | Evaluate (L5) |

## 4. Prescribed resources

| Purpose | Resource | Coverage required |
|---------|----------|-------------------|
| Concepts and worked designs | [The System Design Primer (GitHub, Donne Martin)](https://github.com/donnemartin/system-design-primer) | All topics in its "Index of system design topics" and all solved interview questions |
| ML and LLM system design | [AI/ML Interviews: ML System Design (GitHub, Alireza Dirafzoon)](https://github.com/alirezadir/AIMLInterviews) | ML system design section |
| LLD problems | [Awesome Low-Level Design](https://github.com/ashishps1/awesome-low-level-design) (continued from CRP-B1) | Problems listed in Unit 3 |

**Optional reading:** [MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.824/) (lectures and papers); engineering blogs of companies such as Netflix, Uber, Discord, and Stripe.

## 5. The design interview method (taught in week 31, applied throughout)

| Step | Time | Activity |
|------|------|----------|
| 1. Requirements | 5 min | Functional requirements (3–5 core features); non-functional requirements (scale, latency, availability vs consistency, durability); out-of-scope items |
| 2. Estimation | 5 min | Daily active users → requests per second (average and peak); storage per year; read/write ratio |
| 3. Interface | 5 min | API endpoints, request and response shapes, pagination, idempotency keys |
| 4. Data model | 5 min | Entities; choice of store (with reasons); keys, indexes, partition key |
| 5. High-level design | 10 min | Clients, load balancers, services, caches, databases, queues, workers, object storage, CDN |
| 6. Deep dives | 10–15 min | Two or three hard parts: the hot path, the main bottleneck, consistency, failure handling |
| 7. Wrap-up | 2–3 min | Remaining bottlenecks, monitoring, trade-offs, next steps |

**Reference figures:**
- One day ≈ 10⁵ seconds, so 1 million requests per day ≈ 12 requests per second.
- Main-memory access ≈ 100 ns; SSD random read ≈ 100 µs; round trip within a data centre ≈ 0.5 ms; round trip between continents ≈ 150 ms.
- 2¹⁰ ≈ 10³, 2²⁰ ≈ 10⁶, 2³⁰ ≈ 10⁹.

## 6. Syllabus

### Unit 1: Fundamentals (week 31, 13 hours)

**Scale and reliability**
- Vertical and horizontal scaling; stateless services.
- Latency and throughput; availability and SLAs/SLOs.
- Rate limiting (token bucket, sliding window); circuit breakers; retries with exponential backoff and jitter; timeouts.

**Traffic and caching**
- Load balancing (layer 4 and layer 7; algorithms; health checks).
- Caching: placement; cache-aside, write-through, and write-back; eviction; invalidation; stampedes.
- Content delivery networks.

**Data**
- Relational vs non-relational stores.
- Replication (single-leader, multi-leader, leaderless); partitioning (range, hash, consistent hashing); hot keys; denormalisation.
- Consistency: CAP and PACELC; strong and eventual consistency; quorums.
- Object storage.

**Communication**
- Message queues and logs (Kafka, RabbitMQ); delivery guarantees; idempotency; dead-letter queues.
- REST, gRPC, and GraphQL; WebSockets and server-sent events; API gateways.

**Architecture and operations**
- Monoliths and microservices; sagas and the outbox pattern.
- Observability: logs, metrics, traces.

### Unit 2: Design problems (weeks 32–33, 26 hours)

Each design is produced using the method in Section 5 (a diagram and a one-page write-up), then compared with the Primer's solution where one exists.

**Week 32: core components and services**
1. URL shortener
2. Distributed rate limiter
3. Distributed key-value cache
4. Unique ID generator
5. Notification service
6. Typeahead suggestions
7. Web crawler

**Week 33: product systems and ML/LLM systems**
1. Chat application
2. Social news feed
3. Video upload and streaming
4. Ride-hailing dispatch
5. Ticket booking under flash traffic
6. Payment system with ledger and reconciliation
7. Recommendation system (candidate generation, ranking, online and offline metrics)
8. Fraud detection in real time
9. LLM-powered customer-support assistant (retrieval at scale, caching, routing, guardrails, evaluation, human hand-off)

### Unit 3: LLD completion and design practice (week 34, 13 hours)

Implement the remaining LLD problems from the prescribed repository in Python:
- Elevator System
- Splitwise
- Pub-Sub System
- Movie Ticket Booking (concurrent seat locking)
- Logging Framework
- Snake and Ladder

Concurrency in LLD: thread safety, lock granularity, optimistic vs pessimistic locking.

Then two practice design interviews with peers (one HLD, one LLD), scored on the rubric in Section 7.

## 7. Design interview rubric

| Dimension | Meets the bar |
|-----------|---------------|
| Requirements | Asks clarifying questions; scopes sensibly; states assumptions |
| Estimation | Produces reasonable figures that inform decisions |
| High-level design | Complete, coherent components with a clear data flow |
| Data model | Storage choice and schema fit the access patterns |
| Deep dives | Finds the real bottleneck; compares at least two alternatives |
| Trade-offs | Explicit about consistency, availability, cost, and complexity |
| Communication | Leads the discussion; responds well to hints |

## 8. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Design portfolio | 30% | Sixteen design write-ups (Unit 2) |
| LLD implementations | 20% | Six implementations (Unit 3) |
| End-course examination (week 34) | 50% | One 45-minute unseen HLD interview and one 45-minute unseen LLD interview, each scored on the rubric by a faculty member or senior mentor |

## 9. Completion requirements

- All design write-ups and LLD implementations submitted.
- "Meets the bar" on at least five of the seven rubric dimensions in both examination interviews.
- Overall ≥ 50%.
