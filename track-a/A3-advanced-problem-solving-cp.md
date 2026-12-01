---
title: "A3 · Advanced Problem Solving"
parent: "Track A: Problem Solving and Placement"
nav_order: 3
---

# CRP-A3 · Advanced Problem Solving

| | |
|---|---|
| **Track** | A: Problem Solving and Placement |
| **Weeks** | 23–30 (8 weeks) |
| **Credits** | 3 (≈ 96 hours) |
| **Weekly load** | 3 h study · 7 h practice · 2 h contest |
| **Prerequisite** | CRP-A2 |
| **Leads to** | CRP-B5 |

## 1. Course description

This course extends CRP-A2 to the level expected by high-bar online assessments and competitive programming contests: number theory, advanced graph algorithms, range-query data structures, and advanced dynamic programming. It also trains contest technique: reading constraints, managing time, and testing under pressure.

The course follows selected modules of the **USACO Guide** (Gold, Platinum, and Advanced levels). Practice comes from the **CSES Problem Set** and the **AtCoder Educational DP Contest**.

## 2. Course objectives

1. Teach algorithms and data structures beyond the standard interview syllabus.
2. Develop a systematic approach to unfamiliar problems.
3. Build contest performance and accuracy under time pressure.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Infer the required complexity from the constraints and choose a matching technique. | Analyse (L4) |
| CO2 | Apply modular arithmetic, combinatorics, and number-theoretic algorithms. | Apply (L3) |
| CO3 | Implement segment trees (with lazy propagation), Fenwick trees, binary lifting, and SCC algorithms. | Apply (L3) |
| CO4 | Design bitmask, digit, tree, and range DP solutions. | Create (L6) |
| CO5 | Reach a LeetCode contest rating of 1800 or a Codeforces rating of 1400. | Evaluate (L5) |

## 4. Prescribed resources

| Purpose | Resource | Coverage required |
|---------|----------|-------------------|
| Study material | [USACO Guide](https://usaco.guide/) | Modules listed in Section 6 |
| Practice | [CSES Problem Set](https://cses.fi/problemset/) | Problems listed in Section 6 |
| DP practice | [AtCoder Educational DP Contest](https://atcoder.jp/contests/dp/tasks) | All 26 problems |
| Contests | [LeetCode contests](https://leetcode.com/contest/) (mandatory); [Codeforces](https://codeforces.com/contests) Div. 2/3 (recommended) | Weekly |

**Optional reading:** Antti Laaksonen, [*Competitive Programmer's Handbook*](https://cses.fi/book/book.pdf) (free PDF; the companion text to CSES).

**Language note:** Python is acceptable throughout. On Codeforces, submit with PyPy 3 and use iterative DFS. Students targeting a Codeforces rating above 1600 should learn enough C++ for contests from [USACO Guide: General](https://usaco.guide/general/).

## 5. Problem-solving method

### Constraint-to-complexity table

| Input size *n* up to | Feasible complexity | Typical techniques |
|----------------------|---------------------|--------------------|
| 10–12 | O(n!) | Permutations, exhaustive search |
| 20–25 | O(2ⁿ·n) | Bitmask DP; meet in the middle (n ≤ 40) |
| 500 | O(n³) | Floyd–Warshall, range DP |
| 5 000 | O(n²) | Two-dimensional DP |
| 10⁵–10⁶ | O(n log n) | Sorting, heaps, segment trees, binary search |
| 10⁹–10¹⁸ | O(log n) or O(√n) | Binary search on the answer, number theory, matrix exponentiation |

### Strategy when stuck
1. Solve a smaller or special case (small *n*, sorted input, binary values).
2. Find the repeated work in the brute-force solution.
3. Look for monotonicity (binary search) or an invariant (parity, sums).
4. Reverse the process, count each element's contribution, or fix one variable.
5. Change the representation (graph, prefix sums, bits).

### Stress testing
Write a brute-force solver and a random input generator, then compare outputs on thousands of cases. See [USACO Guide: Debugging Checklist](https://usaco.guide/general/debugging-checklist).

## 6. Syllabus and weekly schedule

### Unit 1: Contest technique and searching (week 23)
Problem-solving method; constraint analysis; stress testing; sorting with custom comparators; two pointers and binary search in contest settings.
- **Study:** USACO Guide Silver: *Custom Comparators and Coordinate Compression*, *Two Pointers*, *Binary Search*, *Greedy Algorithms with Sorting*
- **Practice:** CSES [Collecting Numbers](https://cses.fi/problemset/task/2216), [Collecting Numbers II](https://cses.fi/problemset/task/2217), [Traffic Lights](https://cses.fi/problemset/task/1163), [Nested Ranges Check](https://cses.fi/problemset/task/2168), [Nested Ranges Count](https://cses.fi/problemset/task/2169), [Sum of Four Values](https://cses.fi/problemset/task/1642), [Movie Festival II](https://cses.fi/problemset/task/1632), [Maximum Subarray Sum II](https://cses.fi/problemset/task/1644), [Josephus Problem I](https://cses.fi/problemset/task/2162), [Josephus Problem II](https://cses.fi/problemset/task/2163), [Raab Game I](https://cses.fi/problemset/task/3399), [Mex Grid Construction](https://cses.fi/problemset/task/3419), [Grid Coloring I](https://cses.fi/problemset/task/3311)
- **Contests:** two Codeforces Div. 3 virtual contests

### Unit 2: Number theory and combinatorics (week 24)
Sieve and smallest-prime-factor sieve; divisors; GCD and extended Euclid; modular arithmetic and inverses; binomial coefficients modulo a prime; inclusion–exclusion; matrix exponentiation.
- **Study:** USACO Guide Gold: *Divisibility*, *Modular Arithmetic*, *Combinatorics*; Platinum: *Matrix Exponentiation*
- **Practice:** CSES [Exponentiation II](https://cses.fi/problemset/task/1712), [Counting Divisors](https://cses.fi/problemset/task/1713), [Common Divisors](https://cses.fi/problemset/task/1081), [Sum of Divisors](https://cses.fi/problemset/task/1082), [Binomial Coefficients](https://cses.fi/problemset/task/1079), [Creating Strings II](https://cses.fi/problemset/task/1715), [Distributing Apples](https://cses.fi/problemset/task/1716)

### Unit 3: Advanced graph algorithms (week 25)
Dijkstra with extra state; 0-1 BFS; negative edge weights and cycle detection; DAG dynamic programming; strongly connected components; binary lifting; lowest common ancestor.
- **Study:** USACO Guide Gold: *Shortest Paths with Non-Negative Edge Weights*, *Topological Sort*; Platinum: *Binary Jumping*; Advanced: *Strongly Connected Components*, *Shortest Paths with Negative Edge Weights*
- **Practice:** CSES [Flight Discount](https://cses.fi/problemset/task/1195), [Cycle Finding](https://cses.fi/problemset/task/1197), [Longest Flight Route](https://cses.fi/problemset/task/1680), [Game Routes](https://cses.fi/problemset/task/1681), [Flight Routes Check](https://cses.fi/problemset/task/1682), [Planets and Kingdoms](https://cses.fi/problemset/task/1683), [Company Queries I](https://cses.fi/problemset/task/1687), [Company Queries II](https://cses.fi/problemset/task/1688), [Distance Queries](https://cses.fi/problemset/task/1135)

### Unit 4: Range queries (week 26)
Prefix and difference arrays; sparse tables; Fenwick trees; segment trees with point and range updates; lazy propagation; coordinate compression; offline query processing.
- **Study:** USACO Guide Gold: *Point Update Range Sum*; Platinum: *Range Update Range Query*, *More Applications of Segment Tree*
- **Practice:** CSES [Static Range Minimum Queries](https://cses.fi/problemset/task/1647), [Dynamic Range Sum Queries](https://cses.fi/problemset/task/1648), [Dynamic Range Minimum Queries](https://cses.fi/problemset/task/1649), [Range Xor Queries](https://cses.fi/problemset/task/1650), [Range Update Queries](https://cses.fi/problemset/task/1651), [Forest Queries](https://cses.fi/problemset/task/1652), [Hotel Queries](https://cses.fi/problemset/task/1143), [List Removals](https://cses.fi/problemset/task/1749), [Salary Queries](https://cses.fi/problemset/task/1144), [Range Updates and Sums](https://cses.fi/problemset/task/1735)

### Unit 5: Advanced dynamic programming (weeks 27–28)
Knapsack variants; range DP; bitmask DP; digit DP; DP on trees and rerooting; DP with monotonic queues; probability and expected-value DP.
- **Study (week 27):** USACO Guide Gold: *Knapsack DP*, *Range DP*, *Bitmask DP*, *Digit DP*, *DP on Trees: Introduction*, *DP on Trees: Solving for All Roots*
- **Practice (week 27):** CSES [Elevator Rides](https://cses.fi/problemset/task/1653), [Counting Towers](https://cses.fi/problemset/task/2413), [Removal Game](https://cses.fi/problemset/task/1097), [Projects](https://cses.fi/problemset/task/1140), [Tree Matching](https://cses.fi/problemset/task/1130), [Tree Diameter](https://cses.fi/problemset/task/1131), [Tree Distances I](https://cses.fi/problemset/task/1132), [Tree Distances II](https://cses.fi/problemset/task/1133)
- **Practice (week 28):** AtCoder Educational DP Contest, problems A–T

### Unit 6: Strings, game theory, and contest practice (weeks 29–30)
Polynomial string hashing; KMP and the Z-function in contest settings; meet in the middle; Nim and the Sprague–Grundy theorem; interactive problems.
- **Study (week 29):** USACO Guide Gold: *Hashing*, *(Optional) Meet In The Middle*; Advanced: *String Searching*, *Game Theory*, *Interactive and Communication Problems*
- **Practice (week 29):** CSES [Finding Borders](https://cses.fi/problemset/task/1732), [Finding Periods](https://cses.fi/problemset/task/1733), [Minimal Rotation](https://cses.fi/problemset/task/1110), [Longest Palindrome](https://cses.fi/problemset/task/1111), [Meet in the Middle](https://cses.fi/problemset/task/1628), [Stick Game](https://cses.fi/problemset/task/1729), [Nim Game I](https://cses.fi/problemset/task/1730), [Nim Game II](https://cses.fi/problemset/task/1098), [Stair Game](https://cses.fi/problemset/task/1099), [Grundy's Game](https://cses.fi/problemset/task/2207)
- **Week 30:** AtCoder Educational DP Contest, problems U–Z; four LeetCode virtual contests; two Codeforces Div. 2 virtual contests; **end-course examination**

## 7. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Continuous assessment | 40% | Prescribed problems completed; contest participation; upsolving record (at least one unsolved contest problem per contest) |
| Contest rating | 20% | Full marks at LeetCode ≥ 1800 or Codeforces ≥ 1400; pro rata above LeetCode 1500 |
| End-course examination | 40% | Part A (150 min): 3 unseen hard problems. Part B (45 min): write from memory a lazy segment tree, binary-lifting LCA, Tarjan's or Kosaraju's SCC, and nCr modulo p. |

## 8. Completion requirements

- All prescribed CSES and AtCoder problems solved.
- At least 30 contests attended across CRP-A2 and CRP-A3.
- End-course examination ≥ 40%; overall ≥ 50%.
