---
title: "B1 · Core Computer Science"
parent: "Track B: Engineering and Career Preparation"
nav_order: 2
---

# CRP-B1 · Core Computer Science for Interviews

| | |
|---|---|
| **Track** | B: Engineering and Career Preparation |
| **Weeks** | 5–12 (8 weeks) |
| **Credits** | 4 (≈ 110 hours) |
| **Weekly load** | 6 h lectures · 5 h laboratory · 2 h revision |
| **Prerequisite** | CRP-B0 |
| **Leads to** | CRP-B4, CRP-B5 |

## 1. Course description

This course covers the four computer-science subjects examined in almost every software engineering interview and in the multiple-choice sections of most online assessments:

- Operating Systems
- Database Management Systems
- Computer Networks
- Object-Oriented Design, including low-level design (LLD)

The emphasis is on conceptual clarity, interview-level depth, and hands-on demonstrations rather than examination-style derivations.

## 2. Course objectives

1. Explain how an operating system manages processes, concurrency, memory, and storage.
2. Teach relational database design, transactions, and indexing, and contrast them with NoSQL systems.
3. Explain how data moves across networks from the physical layer to the application layer.
4. Teach object-oriented design principles and patterns, and apply them to low-level design problems.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Explain process and thread management, scheduling, synchronisation, deadlocks, and memory management, and solve standard numerical problems on them. | Apply (L3) |
| CO2 | Design a normalised relational schema and explain transactions, isolation levels, and indexing. | Create (L6) |
| CO3 | Trace a network request through every layer of the TCP/IP model, and solve subnetting problems. | Analyse (L4) |
| CO4 | Apply SOLID principles and design patterns to produce an extensible class design with working code. | Create (L6) |
| CO5 | Answer interview questions on all four subjects with accuracy and depth. | Evaluate (L5) |

## 4. Prescribed resources

| Purpose | Resource | Coverage required |
|---------|----------|-------------------|
| OS lectures | [Gate Smashers: Operating System (complete playlist)](https://www.youtube.com/playlist?list=PLxCzCOWd7aiGz9donHRrE9I3Mwn6XdP8p) | All 92 videos |
| DBMS lectures | [Gate Smashers: DBMS (complete playlist)](https://www.youtube.com/playlist?list=PLxCzCOWd7aiFAN6I8CuViBuCdJgiOkT2Y) | All videos (≈ 140) |
| Networks lectures | [Gate Smashers: Computer Networks (complete playlist)](https://www.youtube.com/playlist?list=PLxCzCOWd7aiGFBD2-2joCpWOLUrDLvVV_) | All 106 videos |
| OOP and LLD | [Awesome Low-Level Design (GitHub, Ashish Pratap Singh)](https://github.com/ashishps1/awesome-low-level-design) | OOP, design principles, design patterns, and the LLD problems listed in Unit 4 (Python implementations) |
| Interview question banks | InterviewBit: [OS](https://www.interviewbit.com/operating-system-interview-questions/), [DBMS](https://www.interviewbit.com/dbms-interview-questions/), [Networking](https://www.interviewbit.com/networking-interview-questions/), [OOP](https://www.interviewbit.com/oops-interview-questions/) | All questions, used for weekly self-testing |

The prescribed lectures are taught in Hindi with English technical terms. Neso Academy's [Operating System](https://www.youtube.com/playlist?list=PLBlnK6fEyqRiVhbXDGLXDk_OQAeuVcp2O) and [Computer Networks](https://www.youtube.com/playlist?list=PLBlnK6fEyqRgMCUAG0XRw78UA8qnv6jEx) playlists are English-medium substitutes for those two subjects.

**Optional reading:** Remzi and Andrea Arpaci-Dusseau, [*Operating Systems: Three Easy Pieces*](https://pages.cs.wisc.edu/~remzi/OSTEP/) (free online); Markus Winand, [*Use The Index, Luke*](https://use-the-index-luke.com/) (free online, on SQL indexing).

## 5. Syllabus

### Unit 1: Operating Systems (weeks 5–7, 39 hours)

**Week 5: Processes and scheduling**
- Functions of an OS; kernel and user mode; system calls.
- Processes, the process control block, and process states; `fork`, `exec`, and `wait`.
- Threads: user and kernel threads, multithreading models; context switching.
- Inter-process communication.
- CPU scheduling: FCFS, SJF, SRTF, round robin, priority, and multilevel feedback queues, with Gantt-chart numerical problems.

**Week 6: Concurrency and deadlocks**
- Race conditions and the critical-section problem.
- Mutexes, semaphores, and monitors.
- Classical problems: producer–consumer, readers–writers, dining philosophers.
- Deadlock: necessary conditions, prevention, avoidance (Banker's algorithm), detection, and recovery. Starvation.

**Week 7: Memory and storage**
- Contiguous allocation and fragmentation.
- Paging, page tables, the TLB, and multilevel paging. Segmentation.
- Virtual memory and demand paging; page-replacement algorithms (FIFO, LRU, Optimal) and Belady's anomaly; thrashing.
- File systems and allocation methods; disk scheduling (FCFS, SSTF, SCAN, C-SCAN).

*Laboratory (choose two):*
- Demonstrate a race condition in Python with `threading`, then fix it with a lock.
- Simulate CPU-scheduling algorithms and print their Gantt charts.
- Simulate page-replacement algorithms.
- Write a minimal shell using `subprocess`.

### Unit 2: Database Management Systems (weeks 8–9, 26 hours)

**Week 8: Design**
- File systems vs DBMS; data models.
- Entity–relationship modelling and conversion to relational schemas.
- Keys and integrity constraints; relational algebra.
- SQL revision (from CRP-B0) plus views, triggers, and constraints.
- Functional dependencies; normalisation from 1NF to BCNF; lossless and dependency-preserving decomposition.

**Week 9: Internals and NoSQL**
- Indexing: B+ trees, hash indexes, clustered and non-clustered indexes, composite indexes.
- Transactions and ACID; schedules and serialisability.
- Isolation levels and their anomalies.
- Concurrency control: two-phase locking, timestamp ordering, MVCC. Recovery with write-ahead logging.
- NoSQL data models and the CAP theorem.

*Laboratory:*
- Design an e-commerce or university schema: ER diagram, normalised tables, and fifteen queries.
- Use `EXPLAIN ANALYZE` in PostgreSQL to show the effect of an index.
- Demonstrate a non-repeatable read under READ COMMITTED versus REPEATABLE READ.

### Unit 3: Computer Networks (weeks 10–11, 26 hours)

**Week 10: Lower layers**
- The OSI and TCP/IP models.
- Data link layer: MAC addressing, ARP, switching.
- Network layer: IPv4 and IPv6, subnetting and CIDR, NAT, routing (distance vector and link state), ICMP.
- Transport layer: TCP vs UDP, ports, connection establishment and termination, flow control, congestion control.

**Week 11: Application layer and security**
- HTTP/1.1, HTTP/2, and HTTP/3; HTTPS and the TLS handshake.
- DNS resolution and record types; DHCP; email protocols.
- WebSockets; content delivery networks; forward and reverse proxies; layer-4 vs layer-7 load balancing.
- Security fundamentals: symmetric and asymmetric encryption, hashing, firewalls, and common attacks (man-in-the-middle, DDoS, XSS, CSRF, SQL injection).

*Laboratory:*
- Capture and annotate a TCP handshake and an HTTPS request in Wireshark.
- Use `dig`, `traceroute`, `curl -v`, and `ss`.
- Write a TCP chat server and client in Python.
- Write a one-page answer to "what happens when you type a URL into a browser", covering every layer.

### Unit 4: Object-Oriented Design and Low-Level Design (week 12, 13 hours; continued in CRP-B4)

**Principles and patterns**
- Encapsulation, abstraction, inheritance, and polymorphism; abstract classes and interfaces in Python.
- Composition vs inheritance.
- SOLID, DRY, KISS, YAGNI.
- UML class and sequence diagrams.
- Design patterns: Singleton, Factory, Abstract Factory, Builder, Adapter, Decorator, Facade, Strategy, Observer, State, Command, Chain of Responsibility.

**LLD method**
1. Requirements.
2. Entities and relationships.
3. Class diagram.
4. Interfaces.
5. Patterns where they fit.
6. Core implementation.
7. Concurrency and edge cases.
8. Extensibility.

*Laboratory:* implement four problems from the prescribed repository in Python, each with a short design note:
- Parking Lot
- Tic-Tac-Toe
- Vending Machine
- Library Management System

Six more are completed in CRP-B4.

## 6. Weekly schedule

| Week | Unit | Laboratory | Test |
|------|------|------------|------|
| 5 | OS: processes and scheduling | Scheduling simulator | |
| 6 | OS: concurrency and deadlocks | Race-condition demonstration | |
| 7 | OS: memory and storage | Page-replacement simulator | Test 1 (OS) |
| 8 | DBMS: design | Schema design | |
| 9 | DBMS: internals and NoSQL | Index and isolation experiments | Test 2 (DBMS) |
| 10 | Networks: lower layers | Wireshark capture | |
| 11 | Networks: application layer and security | Chat server; URL write-up | Test 3 (CN) |
| 12 | OOP and LLD | Four LLD implementations | End-course examination |

## 7. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Subject tests 1–3 | 30% | Each: 30 multiple-choice questions, 3 numerical problems, and a 10-minute viva |
| Laboratory work | 20% | Laboratory deliverables and notes |
| End-course examination | 50% | Part A (60 min): an unseen LLD problem (class diagram and working code). Part B (30-min viva): questions across all four subjects, drawn from the prescribed question banks. |

## 8. Completion requirements

- Each subject test ≥ 40%.
- Four LLD implementations submitted.
- A one-page summary sheet per subject, submitted to the course repository.
- End-course examination ≥ 40%; overall ≥ 50%.
