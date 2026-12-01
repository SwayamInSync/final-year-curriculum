---
title: "Programme Handbook"
nav_order: 1
permalink: "/"
---

# Final-Year Career Readiness Programme

## Programme Handbook

| | |
|---|---|
| **Programme** | Final-Year Career Readiness Programme (CRP) |
| **Level** | Undergraduate, final year (Computer Science / IT / allied branches) |
| **Duration** | 36 instructional weeks + 4 buffer weeks, in two terms |
| **Total credits** | 33 credits (1 credit = 30 notional learning hours) |
| **Weekly load** | 25–28 hours (Track A ≈ 12 h, Track B ≈ 13–15 h) |
| **Mode** | Self-paced study with weekly cohort sessions, peer assessment, and proctored tests |
| **Resource policy** | Every prescribed resource is free to access |

---

## 1. Programme aim

To prepare final-year students for software engineering, machine learning, and AI engineering roles. Graduates of the programme should clear online assessments, technical interviews, and design interviews, and should ship production-quality software on joining.

## 2. Programme Outcomes (POs)

On completing the programme, a student will be able to:

| Code | Programme Outcome |
|------|-------------------|
| PO1 | Write correct, idiomatic, tested Python programs. |
| PO2 | Analyse computational problems and design efficient algorithms using standard data structures and paradigms. |
| PO3 | Explain and apply the core principles of operating systems, databases, computer networks, and object-oriented design. |
| PO4 | Build, test, containerise, and deploy software services using industry-standard tools. |
| PO5 | Build, evaluate, and deploy machine learning, deep learning, and LLM-based systems. |
| PO6 | Design scalable systems and justify architectural trade-offs. |
| PO7 | Communicate technical reasoning clearly and present themselves professionally in recruitment processes. |

## 3. Programme structure

The programme has two parallel tracks. Each track is a sequence of courses; a course starts only after its prerequisite is complete.

### Track A: Problem Solving and Placement

| Code | Course | Weeks | Credits | Prerequisite | Syllabus |
|------|--------|-------|---------|--------------|----------|
| CRP-A1 | Programming in Python | 1–3 | 1 | — | [A1](track-a/A1-python-fundamentals.md) |
| CRP-A2 | Data Structures and Algorithms | 4–22 | 8 | CRP-A1 | [A2](track-a/A2-dsa.md) |
| CRP-A3 | Advanced Problem Solving | 23–30 | 3 | CRP-A2 | [A3](track-a/A3-advanced-problem-solving-cp.md) |
| CRP-A4 | Professional Portfolio and Placement Preparation | 31–36 * | 3 | CRP-A2 | [A4](track-a/A4-portfolio-placement.md) |

### Track B: Engineering and Career Preparation

| Code | Course | Weeks | Credits | Prerequisite | Syllabus |
|------|--------|-------|---------|--------------|----------|
| CRP-B0 | Software Engineering Foundations | 1–4 | 2 | — | [B0](track-b/B0-software-engineering-foundations.md) |
| CRP-B1 | Core Computer Science for Interviews | 5–12 | 4 | CRP-B0 | [B1](track-b/B1-core-cs.md) |
| CRP-B2 | Machine Learning and Artificial Intelligence | 13–24 | 5 | CRP-A1, CRP-B0 | [B2](track-b/B2-machine-learning-ai.md) |
| CRP-B3 | Agentic AI and AI-Powered Applications | 25–30 | 3 | CRP-B2 | [B3](track-b/B3-agentic-ai.md) |
| CRP-B4 | System Design | 31–34 | 2 | CRP-B1 | [B4](track-b/B4-system-design.md) |
| CRP-B5 | Technical Interview Practicum | 35–36 * | 2 | CRP-A2, CRP-B1 | [B5](track-b/B5-technical-interview-prep.md) |

\* CRP-A4 and CRP-B5 also include activities spread across the year (resume drafts from week 8, mock interviews from week 21). Each syllabus lists these.

### Changes from the original outline

| Change | Reason |
|--------|--------|
| Added **CRP-B0 Software Engineering Foundations** (Git, Linux, SQL, REST APIs, Docker, CI, deployment) | Every later project depends on these skills. |
| Ordered Track B as Core CS → ML → Agentic AI → System Design | Core CS (OS, DBMS, networks, OOP, SQL) is tested in the first technical round of most campus recruitment. |
| Added **OOP and Low-Level Design** and **SQL** explicitly | Asked in nearly every SDE interview; missing from the outline. |
| Projects are built in Track B courses; CRP-A4 covers presentation and the recruitment process | Avoids duplication. |
| Interview practice runs as a practicum from week 21 | Interview performance improves through repetition, not a single late block. |
| Added aptitude preparation to CRP-A4 | Many campus drives filter on aptitude before coding rounds. |

## 4. Academic calendar

**Term I: weeks 1–18. Term II: weeks 19–36. Buffer: weeks 37–40.**

| Week | Track A | Track B | Assessments and deliverables |
|------|---------|---------|------------------------------|
| 1 | A1 Unit 1: Core language | B0 Unit 1: Shell, Git, GitHub | |
| 2 | A1 Unit 2: Structuring programs | B0 Unit 2: SQL | |
| 3 | A1 Unit 3: Python for DSA | B0 Unit 3: HTTP, REST, FastAPI | A1 end-course exam |
| 4 | A2 Unit 1: Complexity, sorting, arrays I | B0 Unit 4: Docker, CI, deployment | B0 end-course exam; Project 0 |
| 5 | A2 Unit 1: Arrays II, hashing, binary search I | B1 Unit 1: OS I | |
| 6 | A2 Unit 1: Binary search II, strings | B1 Unit 1: OS II | |
| 7 | A2 Unit 2: Recursion and backtracking | B1 Unit 1: OS III | B1 Test 1 (OS) |
| 8 | A2 Unit 2: Linked lists | B1 Unit 2: DBMS I | Contest participation begins; Resume v1 |
| 9 | A2 Unit 2: Bit manipulation, greedy | B1 Unit 2: DBMS II | B1 Test 2 (DBMS) |
| 10 | A2 Unit 3: Sliding window, two pointers | B1 Unit 3: Networks I | |
| 11 | A2 Unit 3: Stacks and queues | B1 Unit 3: Networks II | B1 Test 3 (CN) |
| 12 | A2 Unit 4: Binary trees I | B1 Unit 4: OOP and LLD | B1 end-course exam |
| 13 | A2 Unit 4: Binary trees II, BST | B2 Unit 1: Math for ML, data handling | A2 mid-course test |
| 14 | A2 Unit 4: Heaps | B2 Unit 1: EDA, feature engineering | |
| 15 | A2 Unit 5: Graphs I | B2 Unit 2: Supervised learning I | |
| 16 | A2 Unit 5: Graphs II | B2 Unit 2: Supervised learning II | |
| 17 | A2 Unit 6: Dynamic programming I | B2 Unit 2: Unsupervised learning, tuning | Project 1 |
| 18 | A2 Unit 6: Dynamic programming II | B2 Unit 3: Deep learning I | B2 mid-course test |
| 19 | A2 Unit 6: Dynamic programming III | B2 Unit 3: Deep learning II | |
| 20 | A2 Unit 7: Tries, strings, maths, design | B2 Unit 3: Deep learning III | Resume v2 |
| 21 | A2 Unit 7: Revision, mock assessments | B2 Unit 4: LLMs I | Mock interview 1 |
| 22 | A2 Unit 7: Revision | B2 Unit 4: LLMs II | A2 end-course exam |
| 23 | A3 Unit 1: Method, sorting and searching | B2 Unit 5: MLOps I | Mock 2 |
| 24 | A3 Unit 2: Number theory, combinatorics | B2 Unit 5: MLOps II | B2 end-course exam; Project 2 |
| 25 | A3 Unit 3: Advanced graphs | B3 Unit 1: LLM APIs, prompting | Mock 3 |
| 26 | A3 Unit 4: Range queries | B3 Unit 2: RAG | |
| 27 | A3 Unit 5: Advanced DP I | B3 Unit 2: Evaluation | Mock 4; B3 mid-course test |
| 28 | A3 Unit 5: Advanced DP II | B3 Unit 3: Agents and tool use | |
| 29 | A3 Unit 6: Strings, game theory | B3 Unit 3: Frameworks, multi-agent | Mock 5 |
| 30 | A3 Unit 6: Contest practice | B3 Unit 4: Production | A3 and B3 end-course exams; Project 3 |
| 31 | A4 Unit 1: Portfolio and resume | B4 Unit 1: Fundamentals | Mock 6 |
| 32 | A4 Unit 2: Aptitude | B4 Unit 2: Design problems I | |
| 33 | A4 Unit 3: Online assessments | B4 Unit 2: Design problems II | Mock 7 |
| 34 | A4 Unit 4: Job search | B4 Unit 3: LLD and design practice | B4 end-course exam |
| 35 | A4 Unit 4: Applications (continued) | B5 Intensive I | Mocks 8–10 |
| 36 | A4 end-course review | B5 Intensive II | Mocks 11–12; Final Readiness Review |

## 5. Resource policy

1. **One prescribed resource per learning need.** Each syllabus names a single primary resource for lectures and a single resource for practice. Students complete the prescribed resources in full. Nothing else is required.
2. **Optional reading** (textbooks, alternative lectures) is listed separately in each syllabus. It is for depth or for students who need another explanation. No assessment depends on it.
3. **Free access.** All prescribed resources are free. Where a platform has a paid tier (for example, LeetCode Premium or TUF+), the syllabus states the free route.

## 6. Assessment regulations

Unless a syllabus states otherwise, each course is assessed as follows:

| Component | Weight | Description |
|-----------|--------|-------------|
| Continuous assessment | 30% | Weekly practice completion, quizzes, contest participation, lab submissions |
| Mid-course test | 20% | Proctored, closed-book (courses of 6+ weeks only; otherwise merged into continuous assessment) |
| Project / practical | 20% | Course project or practical examination |
| End-course examination | 30% | Proctored; written, coding, or viva as specified |

**Grading:**

| Score | Grade |
|-------|-------|
| ≥ 85 | Distinction |
| 70–84 | Merit |
| 50–69 | Pass |
| < 50 | Fail |

A student must score at least 40% in the end-course examination to pass. A student who fails may retake the end-course examination once, during the buffer weeks.

**Academic integrity:** AI assistants and solution sites are not permitted during tests, examinations, or mock interviews. In project work, AI coding tools are permitted; students must disclose where they used them (see CRP-B0 Unit 4).

## 7. Programme completion criteria

A student completes the programme on passing all ten courses and meeting the following:

| Area | Requirement |
|------|-------------|
| Problem solving | All prescribed problems in CRP-A1 to CRP-A3 solved (≈ 700, of which ≈ 80 are beginner exercises); LeetCode contest rating ≥ 1700 or Codeforces rating ≥ 1400 |
| Fundamentals | All CRP-B1 tests passed; six LLD problems implemented |
| Projects | Projects 0–3 deployed, each with tests, CI, documentation, and a public demo |
| Interviews | Twelve mock interviews completed; final three rated "Hire" on the CRP-B5 rubric |
| Professional | Final resume approved; GitHub and LinkedIn profiles complete; aptitude test ≥ 75% |

## 8. Programme Outcome mapping

Correlation of each course with each programme outcome: 3 = high, 2 = medium, 1 = low, – = none.

| Course | PO1 | PO2 | PO3 | PO4 | PO5 | PO6 | PO7 |
|--------|-----|-----|-----|-----|-----|-----|-----|
| CRP-A1 | 3 | 1 | – | 1 | – | – | – |
| CRP-A2 | 2 | 3 | – | – | – | – | 1 |
| CRP-A3 | 2 | 3 | – | – | – | – | – |
| CRP-A4 | – | 1 | – | 1 | – | – | 3 |
| CRP-B0 | 2 | – | 1 | 3 | – | 1 | – |
| CRP-B1 | 1 | 1 | 3 | 1 | – | 2 | 1 |
| CRP-B2 | 2 | 1 | – | 2 | 3 | 1 | – |
| CRP-B3 | 2 | – | – | 3 | 3 | 2 | – |
| CRP-B4 | – | 1 | 2 | 2 | 1 | 3 | 2 |
| CRP-B5 | 1 | 2 | 2 | – | 1 | 2 | 3 |

## 9. Weekly study pattern

| Day | Track A (≈ 2 h) | Track B (≈ 2 h) |
|-----|-----------------|-----------------|
| Monday–Friday | Prescribed lecture, then 2–4 practice problems | Prescribed lecture or reading, then lab exercise |
| Saturday | LeetCode Biweekly Contest (alternate weeks) or timed practice | Project work (3–4 h) |
| Sunday | LeetCode Weekly Contest, then upsolving and weekly revision | Weekly review: notes, flashcards, plan for next week |

Students maintain two records throughout the programme. They are part of continuous assessment.

- **Problem log:** every problem not solved independently, with the missed idea and dates for re-solving (day 3, day 7, day 21).
- **Learning journal:** one paragraph per week on what was learned and what remains unclear.

## 10. Delivery for institutions

- Cohorts are divided into pods of 4–5 students with a weekly one-hour pod session (progress review and one problem walkthrough each).
- A faculty coordinator or senior mentor conducts proctored tests, reviews projects, and leads the final readiness panel.
- Mock interviews from week 21 pair students in rotation, using the CRP-B5 rubric.
