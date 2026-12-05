---
title: "Student Guide"
nav_order: 1
permalink: "/"
---

# Final-Year Career Readiness Programme

A 36-week plan that takes you from Python basics to being ready for software engineering, ML engineering, and AI engineering interviews. You follow two tracks in parallel, every week. Every resource you need is free.

**By the end you will have:**
- solved about 700 problems, from beginner exercises to contest-level hard problems
- covered OS, DBMS, networks, and OOP to interview depth
- built and deployed four projects: a backend service, two ML systems, and an agentic AI application
- practised system design
- sat twelve scored mock interviews
- a finished resume and portfolio

This page tells you exactly what to do and when. Read it once fully before week 1.

---

## The two tracks

| | Track A: Problem Solving and Placement | Track B: Engineering and Career Preparation |
|---|---|---|
| **What it builds** | Coding-round skill: Python, data structures and algorithms, contest speed, plus the placement process | Everything else interviews and jobs test: core CS, ML and AI, agentic AI, system design, interview performance |
| **Time** | About 2 hours a day (≈ 12 h/week) | About 2 hours a day plus a weekend project block (≈ 13 h/week) |
| **Courses** | [A1 Python](track-a/A1-python-fundamentals.md) → [A2 DSA](track-a/A2-dsa.md) → [A3 Advanced](track-a/A3-advanced-problem-solving-cp.md) → [A4 Placement](track-a/A4-portfolio-placement.md) | [B0 Foundations](track-b/B0-software-engineering-foundations.md) → [B1 Core CS](track-b/B1-core-cs.md) → [B2 ML & AI](track-b/B2-machine-learning-ai.md) → [B3 Agentic AI](track-b/B3-agentic-ai.md) → [B4 System Design](track-b/B4-system-design.md) → [B5 Interviews](track-b/B5-technical-interview-prep.md) |

**Why two tracks at once:** coding skill needs daily practice over months; it can't be crammed. Running DSA alongside everything else means it keeps compounding while you learn CS, ML, and AI. Each track only moves forward. You are always in exactly one Track A course and one Track B course, so on any given day you know what to work on.

**Total time:** about 25 hours a week (3.5 hours a day, more on weekends). If you can only manage less, see [Falling behind](#if-you-fall-behind).

---

## How the year is organised

The 36 weeks fall into five phases. Each phase pairs a Track A course with a Track B course that supports it.

| Phase | Weeks | Track A | Track B | You come out with |
|-------|-------|---------|---------|-------------------|
| 1. Foundations | 1–4 | A1 Python (weeks 1–3), then A2 begins (week 4) | B0 Git, Linux, SQL, APIs, Docker | Fluent Python; Project 0 (a deployed API) |
| 2. Core skills | 5–12 | A2: arrays to binary trees | B1 OS, DBMS, networks, OOP and LLD | Half of DSA done; all core CS subjects done |
| 3. Depth | 13–24 | A2: trees to DP, then revision (ends week 22); A3 begins (week 23) | B2 Machine learning, deep learning, LLMs, MLOps | DSA complete; Projects 1 and 2 (deployed ML) |
| 4. Advanced | 25–30 | A3 Advanced problem solving | B3 Agentic AI | Contest-level skill; Project 3 (agentic AI app) |
| 5. Placement | 31–36 | A4 Portfolio, aptitude, assessments, applications | B4 System design (31–34), then B5 interview intensive (35–36) | Interview-ready; applications under way |

Weeks 37–40 are buffer weeks for catching up.

Two things run across phases rather than inside one:
- **Placement preparation** (part of A4): resume version 1 in week 8, version 2 in week 20, and 30 minutes of aptitude practice every day from week 8.
- **Mock interviews** (part of B5): one every two weeks from week 21, then several in weeks 35–36.

---

## A typical week

| When | Track A | Track B |
|------|---------|---------|
| **Monday–Friday** | ~2 hours. Watch that day's prescribed lecture (30–45 min), then solve the day's problems. | ~2 hours. That day's lecture or reading, then the lab exercise. |
| **Saturday** | Every other week: LeetCode Biweekly Contest (8:00 PM IST). Otherwise, timed practice. | Project work, 3–4 hours. |
| **Sunday** | LeetCode Weekly Contest (8:00 AM IST), then upsolve the problems you missed. Re-solve problems due from your problem log. | Weekly review: tidy notes, review flashcards, read next week's plan. |
| **Every day from week 8** | 30 minutes of aptitude practice (A4) | — |

Contests start in **week 8**. Before that, use the Saturday and Sunday Track A slots to finish the week's problems.

Track A in the morning and Track B in the evening works well. Problem solving needs a fresh mind; lectures and labs tolerate tiredness better.

---

## Week-by-week plan

Each line tells you which part of which course to do. The course page has the detail: the exact lectures, problems, and lab tasks for that week.

| Week | Track A | Track B | Due this week |
|------|---------|---------|---------------|
| 1 | A1: Python core language | B0: Shell, Git, GitHub | |
| 2 | A1: Program structure, OOP, testing | B0: SQL | |
| 3 | A1: Python for problem solving | B0: HTTP, REST, FastAPI | A1 final test |
| 4 | A2: Complexity, sorting, arrays I | B0: Docker, CI, deployment | **Project 0** deployed; B0 final test |
| 5 | A2: Arrays II, hashing, binary search I | B1: OS: processes and scheduling | |
| 6 | A2: Binary search II, strings | B1: OS: concurrency and deadlocks | |
| 7 | A2: Recursion and backtracking | B1: OS: memory and storage | OS test |
| 8 | A2: Linked lists | B1: DBMS: design | First weekly contest; resume v1; daily aptitude begins |
| 9 | A2: Bit manipulation, greedy | B1: DBMS: internals and NoSQL | DBMS test |
| 10 | A2: Sliding window, two pointers | B1: Networks: lower layers | |
| 11 | A2: Stacks and queues | B1: Networks: application layer, security | Networks test |
| 12 | A2: Binary trees I | B1: OOP and low-level design | B1 final test |
| 13 | A2: Binary trees II, BST | B2: Math for ML, data handling | A2 mid-course test |
| 14 | A2: Heaps | B2: EDA, feature engineering | |
| 15 | A2: Graphs I | B2: Supervised learning I | |
| 16 | A2: Graphs II | B2: Supervised learning II | |
| 17 | A2: Dynamic programming I | B2: Unsupervised learning, tuning | **Project 1** (tabular ML) deployed |
| 18 | A2: Dynamic programming II | B2: Deep learning I | B2 mid-course test |
| 19 | A2: Dynamic programming III | B2: Deep learning II | |
| 20 | A2: Tries, string algorithms, maths, design | B2: Deep learning III | Resume v2; LinkedIn complete |
| 21 | A2: Timed revision (Grind 75), mock assessments | B2: Transformers and LLMs I | Mock interview 1 |
| 22 | A2: Re-solve problem log | B2: Transformers and LLMs II | A2 final test |
| 23 | A3: Contest technique | B2: MLOps I | Mock 2 |
| 24 | A3: Number theory, combinatorics | B2: MLOps II | **Project 2** (DL or LLM) deployed; B2 final test |
| 25 | A3: Advanced graphs | B3: LLM APIs, prompting | Mock 3 |
| 26 | A3: Range queries | B3: Retrieval (RAG) | |
| 27 | A3: Advanced DP I | B3: Evaluation | Mock 4; B3 mid-course test |
| 28 | A3: Advanced DP II | B3: Agents, tool use, MCP | |
| 29 | A3: Strings, game theory | B3: Frameworks, multi-agent | Mock 5 |
| 30 | A3: Contest practice | B3: Production | **Project 3** (agentic app) deployed; A3 and B3 final tests |
| 31 | A4: Portfolio and resume | B4: System design fundamentals | Final resume; Mock 6 |
| 32 | A4: Aptitude intensive | B4: Design problems I | |
| 33 | A4: Online assessments, company research | B4: Design problems II | Mock 7 |
| 34 | A4: Applications and referrals | B4: LLD and design practice | B4 final test |
| 35 | B5 intensive (uses both slots) | B5 intensive | Mocks 8–10 |
| 36 | B5 intensive (uses both slots) | B5 intensive | Mock 11; **final readiness panel** (Mock 12) |

In weeks 35–36 the interview intensive takes over both time slots. Keep your A4 applications going on the side, about 30 minutes a day.

---

## How to use a course page

Every course page has the same sections. Here is what each one means for you:

| Section | What to do with it |
|---------|--------------------|
| **Prescribed resources** | Your study material. Complete all of it. There is exactly one resource for each need, so you never have to choose. |
| **Optional reading** | Skip it unless a topic isn't clicking and you want a second explanation. Nothing depends on it. |
| **Syllabus / weekly schedule** | Your to-do list for each week: which lectures, which problems, which lab tasks. |
| **Assessment** | How to test yourself. Each test describes its format, so you can sit it under timed conditions on your own or with a friend. |
| **Completion requirements** | The checklist for moving on. Don't start the next course in a track until this list is done. |

---

## Rules that make this work

1. **Follow the prescribed resource and nothing else.** Switching between YouTube channels and problem sheets is the most common way students lose months. Everything here was chosen so that one source per need is enough.
2. **Use the 30-minute rule.** If a problem is unsolved after 30 minutes, read the solution and understand it. Then close it and write the solution yourself from memory.
3. **Keep a problem log.** Record every problem you couldn't solve on your own, with the idea you missed. Re-solve it after 3 days, 7 days, and 21 days. This is how patterns stick. A spreadsheet is enough.
4. **No AI help while practising problems or taking tests.** AI coding tools are fine for project work (see [B0](track-b/B0-software-engineering-foundations.md)). They are not fine when you are building the skill an interview will test.
5. **Deploy every project.** A project with a live link, tests, and a clear README counts on your resume. A notebook on your laptop doesn't.
6. **Think aloud from day one.** Explain your approach out loud while you solve, even alone. Interviews test this, and it takes months to become natural.
7. **Keep the order.** Courses build on each other. B2 needs your Python and APIs; B4 needs B1. Don't skip ahead.

---

## Before week 1: accounts to create

All free:

| Account | Used in |
|---------|---------|
| [GitHub](https://github.com/) | Every project; your portfolio; submitting CS50P problem sets (A1). Claim [GitHub Education](https://education.github.com/) benefits with your college email. |
| [LeetCode](https://leetcode.com/) | A2, A3 practice and weekly contests |
| [takeUforward](https://takeuforward.org/) | Tracking progress on Striver's A2Z sheet (A1, A2) |
| [CSES](https://cses.fi/) | A2, A3 practice |
| [GeeksforGeeks](https://www.geeksforgeeks.org/) and [Naukri Code360](https://www.naukri.com/code360) | Free equivalents for the A2Z items that are Plus-only on takeUforward (A1, A2) |
| [Codeforces](https://codeforces.com/) and [AtCoder](https://atcoder.jp/) | A3 contests and the DP contest |
| [Kaggle](https://www.kaggle.com/) | B2 courses, datasets, free GPUs |
| [Hugging Face](https://huggingface.co/) | B2, B3 models and free app hosting |
| [Google Colab](https://colab.research.google.com/) | B2 notebooks with free GPUs |

You also need a laptop that can run Python, VS Code, and Docker. Any recent laptop with 8 GB of RAM works; GPU-heavy work runs on Colab or Kaggle.

---

## If you fall behind

- **Use the buffer.** Weeks 37–40 are there to absorb slippage. Falling one or two weeks behind is normal.
- **When catching up, protect Track A.** DSA skill fades fastest without daily practice. In a busy week, shorten Track B (watch lectures at 1.5× speed) and keep at least an hour of Track A daily.
- **If you have fewer hours overall,** slow both tracks by the same amount rather than dropping one. At about 18 hours a week, the 36 weeks become about 50. Start the summer before final year if you can.

## If placement season starts early

Many campus drives begin early in the final year. The minimum for most SDE interviews is:
- A2 through dynamic programming (week 19);
- all of B1 Core CS (week 12);
- B0 SQL (week 2).

If drives start before week 24, pull these forward and run them alongside your current courses:

| Pull forward | From | Start it by |
|--------------|------|-------------|
| Resume, LinkedIn, GitHub profile | [A4 Unit 1](track-a/A4-portfolio-placement.md) | Week 8 |
| Aptitude, 30 minutes a day | [A4 Unit 2](track-a/A4-portfolio-placement.md) | Week 8 |
| Online assessment practice | [A4 Unit 3](track-a/A4-portfolio-placement.md) | Two weeks before the first drive |
| Behavioural story bank and project briefs | [B5 Units 3–4](track-b/B5-technical-interview-prep.md) | Week 14 |
| Weekly mock interviews with a friend | [B5](track-b/B5-technical-interview-prep.md) | Week 16 |

---

## Studying alone or with others

You can do the whole programme alone. Two parts go much better with other people:
- **Mock interviews** need an interviewer. Pair up with a classmate following the same plan and take turns, using the scoring rubric in [B5](track-b/B5-technical-interview-prep.md).
- **A weekly check-in** with two or three friends (30 minutes: what you finished, where you're stuck) is the best protection against drifting.

Faculty or institutions running this as a formal programme: see the [Programme Handbook](handbook.md) for outcomes, credits, assessment regulations, and delivery guidance.

---

## You're ready when

- You can solve an unseen LeetCode medium in 25 minutes while explaining your reasoning aloud, most of the time.
- Your LeetCode contest rating is 1700+ (or Codeforces 1400+).
- You can answer OS, DBMS, networks, and OOP questions without notes, and write SQL live.
- Four deployed projects are on your GitHub, and you can defend each for ten minutes.
- You can run a 45-minute system design discussion using the method in [B4](track-b/B4-system-design.md).
- Your last three mock interviews were rated "Hire".

**Start with week 1:** [A1 Programming in Python](track-a/A1-python-fundamentals.md) and [B0 Software Engineering Foundations](track-b/B0-software-engineering-foundations.md).
