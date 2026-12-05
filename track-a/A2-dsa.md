---
title: "A2 · Data Structures and Algorithms"
parent: "Track A: Problem Solving and Placement"
nav_order: 2
---

# CRP-A2 · Data Structures and Algorithms

| | |
|---|---|
| **Track** | A: Problem Solving and Placement |
| **Weeks** | 4–22 (19 weeks) |
| **Credits** | 8 (≈ 230 hours) |
| **Weekly load** | 4 h lectures · 8 h practice (includes the weekly contest from week 8) |
| **Prerequisite** | CRP-A1 |
| **Leads to** | CRP-A3, CRP-A4, CRP-B5 |

## 1. Course description

This is the programme's main course in data structures and algorithms. It follows **Striver's A2Z DSA Course** in full: every lecture and every problem in the sheet from "Sorting" to "Maths", in the sheet's own order. The "Beginner Problems" section is completed in CRP-A1.

Each week also has a short **interview supplement** (Annex A): 69 LeetCode problems that are standard in interviews but absent from the A2Z sheet. The prescribed lectures cover the concepts these problems need. A **CSES practice set** (Annex C) of 80 problems adds judge-graded practice with strict time limits, the format used in online assessments.

From week 8, students take part in the weekly LeetCode contest to build speed under time pressure.

## 2. Course objectives

1. Teach the standard linear and non-linear data structures, their operations, and their complexities.
2. Teach the main algorithmic paradigms: two pointers, sliding window, binary search, recursion and backtracking, greedy, graph algorithms, and dynamic programming.
3. Develop a disciplined process for solving an unseen problem: clarify, design, code, test, and analyse.
4. Build the speed and accuracy needed for online assessments and coding interviews.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Analyse the time and space complexity of iterative and recursive algorithms. | Analyse (L4) |
| CO2 | Implement arrays, linked lists, stacks, queues, heaps, trees, tries, graphs, and disjoint sets from scratch. | Apply (L3) |
| CO3 | Recognise the paradigm a problem calls for and design a correct, efficient algorithm. | Analyse (L4) |
| CO4 | Formulate dynamic programming states and transitions, and convert memoised recursion to tabulation. | Create (L6) |
| CO5 | Solve an unseen medium-difficulty problem in 25 minutes while explaining the reasoning aloud. | Evaluate (L5) |

## 4. Prescribed resources

| Purpose | Resource | Coverage required |
|---------|----------|-------------------|
| Lectures, notes, and problem list | [Striver's A2Z DSA Course and Sheet (takeUforward)](https://takeuforward.org/prep-hub/strivers-a2z-dsa-sheet). Each item has a free lecture on the [takeUforward YouTube channel](https://www.youtube.com/@takeUforward) and a free written article. | Every section from "Sorting" to "Maths" (≈ 370 items) |
| Interview supplement | LeetCode problems in [Annex A](#annex-a-interview-supplement) | All 69 problems |
| Assessment-style practice | [CSES Problem Set](https://cses.fi/problemset/), problems in [Annex C](#annex-c-cses-practice-set) | All 80 problems |
| Revision list | [Grind 75 (Tech Interview Handbook)](https://www.techinterviewhandbook.org/grind75) | All 75, timed, in weeks 21–22 |
| Contests | [LeetCode Weekly and Biweekly Contests](https://leetcode.com/contest/) | Every weekly contest from week 8 |

**How to use the A2Z sheet free of charge:** a free takeUforward account is enough to track progress. For each item, use the YouTube lecture, the written article, and the linked practice problem. TUF+ is not required. 103 practice items are Plus-only on takeUforward; [Annex B](#annex-b-free-equivalents-for-plus-only-a2z-items) gives the same problem on a free judge (GeeksforGeeks, Naukri Code360, or LeetCode) for each.

**Optional reading:** [MIT 6.006 Introduction to Algorithms, Spring 2020 (MIT OpenCourseWare)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) for proofs and formal analysis.

## 5. Problem-solving method (taught in week 4, applied throughout)

1. **Understand.** Restate the problem; confirm the input range, constraints, and edge cases.
2. **Brute force.** State the simplest correct approach and its complexity.
3. **Optimise.** Identify the pattern; write the approach as comments before coding.
4. **Implement.** Use clear names and small helper functions.
5. **Verify.** Dry-run an example; test empty, single-element, duplicate, and extreme inputs.
6. **Analyse.** State the final time and space complexity.

If a problem is unsolved after 30 minutes, study the article, close it, and implement the solution from memory. Then record the problem in the problem log for re-solving on day 3, day 7, and day 21.

## 6. Syllabus and weekly schedule

"A2Z" refers to sections of the prescribed sheet. Supplement and CSES codes refer to Annexes A and C.

### Unit 1: Arrays, hashing, binary search, and strings (weeks 4–6)
Asymptotic analysis. Sorting algorithms (selection, bubble, insertion, merge, quick). Array techniques: in-place manipulation, Kadane's algorithm, the Dutch national flag algorithm, Boyer–Moore voting, prefix sums with hashing. Hashing internals. Binary search on sorted arrays, on rotated arrays, and on the answer space. String manipulation.

| Week | A2Z coverage | Supplement (Annex A) | CSES (Annex C) |
|------|--------------|----------------------|----------------|
| 4 | Time Complexity (theory); **Sorting** (all 7); **Arrays**: Linear Search → Set Matrix Zeroes (20) | A1–A4 | C1–C10 |
| 5 | **Arrays**: Two Sum → Merge Two Sorted Arrays Without Extra Space (10); **Hashing** (all); **Binary Search**: Search X in Sorted Array → Count Occurrences in a Sorted Array (12) | A5–A8 | C11–C18 |
| 6 | **Binary Search**: Find Square Root of a Number → Matrix Median (19); **Strings (Basic and Medium)** (all 7) | A9 | C19–C26 |

### Unit 2: Recursion, linked lists, bits, and greedy (weeks 7–9)
Recursion trees, the pick/not-pick pattern, backtracking with pruning, and handling duplicates. Singly and doubly linked lists, the fast/slow pointer technique, Floyd's cycle detection, and in-place reversal. Bitwise operators and their identities. Greedy choice and the exchange argument; interval scheduling.

| Week | A2Z coverage | Supplement (Annex A) | CSES (Annex C) |
|------|--------------|----------------------|----------------|
| 7 | **Recursion** (all) | A10–A12 | C27–C32 |
| 8 | **Linked-List** (all) · *first LeetCode Weekly Contest* | A13–A14 | — |
| 9 | **Bit Manipulation** (all); **Greedy Algorithms** (all) | A15–A23 | C33–C38 |

### Unit 3: Sliding window, two pointers, stacks, and queues (weeks 10–11)
Fixed and variable windows; counting "exactly K" as "at most K minus at most K−1". Stack and queue implementations. Expression conversion. Monotonic stacks for next greater and smaller elements. Monotonic deques. LRU and LFU caches.

| Week | A2Z coverage | Supplement (Annex A) | CSES (Annex C) |
|------|--------------|----------------------|----------------|
| 10 | **Sliding Window / 2 Pointer** (all) | A24–A29 | C39–C43 |
| 11 | **Stack / Queues** (all) | A30–A32 | C44–C46 |

### Unit 4: Trees and heaps (weeks 12–14)
Recursive and iterative traversals, level-order traversal, views, and boundary traversal. Height, diameter, and path problems. Lowest common ancestor. Constructing trees from traversals; serialisation; Morris traversal. BST operations and properties. Binary heaps: heapify, heap sort, top-K problems, the two-heap median, and k-way merging.

| Week | A2Z coverage | Supplement (Annex A) | CSES (Annex C) |
|------|--------------|----------------------|----------------|
| 12 | **Binary Trees**: Introduction → Right/Left View of BT (18) | A33–A35 | C47–C48 |
| 13 | **Binary Trees**: Print Root to Leaf Path → Morris Preorder Traversal (13); **Binary Search Trees** (all) · *mid-course test* | A36 | — |
| 14 | **Heaps** (all) | A37–A39 | C49–C50 |

### Unit 5: Graphs (weeks 15–16)
Graph representations. BFS and DFS. Connected components. Cycle detection in undirected and directed graphs. Bipartite graphs. Topological sort (Kahn's algorithm and DFS). Shortest paths: BFS for unit weights, Dijkstra, Bellman–Ford, and Floyd–Warshall. Disjoint set union. Minimum spanning trees (Prim, Kruskal). Bridges and articulation points.

| Week | A2Z coverage | Supplement (Annex A) | CSES (Annex C) |
|------|--------------|----------------------|----------------|
| 15 | **Graphs**: Introduction to Graph → Shortest Distance in a Binary Maze (25) | A40–A44 | C51–C58 |
| 16 | **Graphs**: Path with Minimum Effort → Articulation Point in Graph (19) | A45–A47 | C59–C61 |

### Unit 6: Dynamic programming (weeks 17–19)
Overlapping subproblems and optimal substructure. The progression from recursion to memoisation, then tabulation, then space optimisation. 1D and grid DP. Stock problems as state machines. Subset-sum and knapsack variants. LIS. DP on strings. Partition and matrix-chain DP.

| Week | A2Z coverage | Supplement (Annex A) | CSES (Annex C) |
|------|--------------|----------------------|----------------|
| 17 | **Dynamic Programming**: Introduction to DP → Count Square Submatrices with All Ones (12) | A48–A53 | C62–C67 |
| 18 | **Dynamic Programming**: Best Time to Buy and Sell Stock → Rod Cutting Problem (17) | A54 | C68–C71 |
| 19 | **Dynamic Programming**: Longest Increasing Subsequence → Different Ways to Evaluate a Boolean Expression (23) | A55–A58 | C72–C75 |

### Unit 7: Tries, string algorithms, mathematics, and consolidation (weeks 20–22)
Tries and binary tries for XOR queries. Rabin–Karp, the Z-function, and KMP. Sieve and prime factorisation. Design of composite data structures. Fenwick trees for dynamic prefix sums. Then timed revision and mock assessments.

| Week | Coverage |
|------|----------|
| 20 | A2Z **Tries**, **Strings (Advanced Algo)**, **Maths** (all); Supplement A59–A69; CSES C76–C80 |
| 21 | Grind 75, timed (Easy ≤ 10 min, Medium ≤ 25 min, Hard ≤ 45 min); two LeetCode virtual contests under examination conditions |
| 22 | Re-solve every problem in the problem log; two further virtual contests; **end-course examination** |

## 7. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Continuous assessment | 30% | Weekly sheet, supplement, and CSES completion (verified by spot viva); contest participation from week 8; problem log |
| Mid-course test (week 13) | 20% | 3 unseen problems in 90 minutes covering Units 1–3, plus 15 minutes of complexity questions |
| End-course examination (week 22) | 50% | Part A (90 min): 4 unseen problems (1 easy, 2 medium, 1 hard). Part B (45 min): live interview with a peer and a faculty observer, scored on the CRP-B5 rubric. Part C (30 min): write from memory any two of Dijkstra, disjoint set union, KMP, quicksort, heap insertion and deletion, LIS in O(n log n). |

## 8. Completion requirements

- All A2Z items from "Sorting" to "Maths" (Plus-only items solved through their Annex B equivalents), all 69 supplement problems, and all 80 CSES problems completed.
- At least 12 contests attended.
- End-course examination ≥ 40%; overall ≥ 50%.

---

## Annex A: Interview supplement

All problems are free on LeetCode. E = easy, M = medium, H = hard.

| # | Week | Problem | Level |
|---|------|---------|-------|
| A1 | 4 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | E |
| A2 | 4 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | M |
| A3 | 4 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | M |
| A4 | 4 | [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) | M |
| A5 | 5 | [Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) | M |
| A6 | 5 | [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) | M |
| A7 | 5 | [Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) | M |
| A8 | 5 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | H |
| A9 | 6 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | M |
| A10 | 7 | [Permutations](https://leetcode.com/problems/permutations/) | M |
| A11 | 7 | [Permutations II](https://leetcode.com/problems/permutations-ii/) | M |
| A12 | 7 | [Permutation Sequence](https://leetcode.com/problems/permutation-sequence/) | H |
| A13 | 8 | [Reorder List](https://leetcode.com/problems/reorder-list/) | M |
| A14 | 8 | [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) | M |
| A15 | 9 | [Counting Bits](https://leetcode.com/problems/counting-bits/) | E |
| A16 | 9 | [Reverse Bits](https://leetcode.com/problems/reverse-bits/) | E |
| A17 | 9 | [Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/) | M |
| A18 | 9 | [Gas Station](https://leetcode.com/problems/gas-station/) | M |
| A19 | 9 | [Partition Labels](https://leetcode.com/problems/partition-labels/) | M |
| A20 | 9 | [Merge Triplets to Form Target Triplet](https://leetcode.com/problems/merge-triplets-to-form-target-triplet/) | M |
| A21 | 9 | [Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | M |
| A22 | 9 | [Car Pooling](https://leetcode.com/problems/car-pooling/) | M |
| A23 | 9 | [Minimum Interval to Include Each Query](https://leetcode.com/problems/minimum-interval-to-include-each-query/) | H |
| A24 | 10 | [Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | M |
| A25 | 10 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | M |
| A26 | 10 | [Boats to Save People](https://leetcode.com/problems/boats-to-save-people/) | M |
| A27 | 10 | [Permutation in String](https://leetcode.com/problems/permutation-in-string/) | M |
| A28 | 10 | [Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | M |
| A29 | 10 | [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | M |
| A30 | 11 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | M |
| A31 | 11 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | M |
| A32 | 11 | [Car Fleet](https://leetcode.com/problems/car-fleet/) | M |
| A33 | 12 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | E |
| A34 | 12 | [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) | E |
| A35 | 12 | [Count Good Nodes in Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) | M |
| A36 | 13 | [Path Sum II](https://leetcode.com/problems/path-sum-ii/) | M |
| A37 | 14 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | M |
| A38 | 14 | [Reorganize String](https://leetcode.com/problems/reorganize-string/) | M |
| A39 | 14 | [IPO](https://leetcode.com/problems/ipo/) | H |
| A40 | 15 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | M |
| A41 | 15 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | M |
| A42 | 15 | [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | M |
| A43 | 15 | [Open the Lock](https://leetcode.com/problems/open-the-lock/) | M |
| A44 | 15 | [Snakes and Ladders](https://leetcode.com/problems/snakes-and-ladders/) | M |
| A45 | 16 | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | M |
| A46 | 16 | [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) | M |
| A47 | 16 | [Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary/) | H |
| A48 | 17 | [Decode Ways](https://leetcode.com/problems/decode-ways/) | M |
| A49 | 17 | [Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/) | M |
| A50 | 17 | [Perfect Squares](https://leetcode.com/problems/perfect-squares/) | M |
| A51 | 17 | [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | M |
| A52 | 17 | [Maximal Square](https://leetcode.com/problems/maximal-square/) | M |
| A53 | 17 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | H |
| A54 | 18 | [Ones and Zeroes](https://leetcode.com/problems/ones-and-zeroes/) | M |
| A55 | 19 | [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) | M |
| A56 | 19 | [Interleaving String](https://leetcode.com/problems/interleaving-string/) | M |
| A57 | 19 | [Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/) | H |
| A58 | 19 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) | H |
| A59 | 20 | [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | M |
| A60 | 20 | [Replace Words](https://leetcode.com/problems/replace-words/) | M |
| A61 | 20 | [Word Search II](https://leetcode.com/problems/word-search-ii/) | H |
| A62 | 20 | [Multiply Strings](https://leetcode.com/problems/multiply-strings/) | M |
| A63 | 20 | [Detect Squares](https://leetcode.com/problems/detect-squares/) | M |
| A64 | 20 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | M |
| A65 | 20 | [Design Browser History](https://leetcode.com/problems/design-browser-history/) | M |
| A66 | 20 | [Design Underground System](https://leetcode.com/problems/design-underground-system/) | M |
| A67 | 20 | [Snapshot Array](https://leetcode.com/problems/snapshot-array/) | M |
| A68 | 20 | [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (Fenwick tree) | M |
| A69 | 20 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | H |

## Annex B: Free equivalents for Plus-only A2Z items

takeUforward marks 103 practice items on the A2Z sheet as Plus items: solving them on takeUforward needs a paid TUF+ subscription. Their YouTube lectures stay free, and most have a free article. For each item, solve the free equivalent below instead. It is the same problem on a free judge; where the wording, input format, or return value differs, the note says how.

Items B1–B33 belong to the "Beginner Problems" section, which is taught in [CRP-A1](A1-python-fundamentals.md). Every other A2Z item is free on takeUforward with a free account; solve those there, even where the sheet's LeetCode link is a Premium problem.

Three items (B30, B61, B70) have no free judge for the same problem. The note gives the free route for each.

Verified December 2026. If takeUforward changes which items are Plus-only, use this rule: solve on takeUforward when the item is free, and here when it is not.

| # | A2Z section | A2Z item | Free equivalent | Note |
|---|-------------|----------|-----------------|------|
| B1 | Beginner: Patterns | Pattern 1 | [N-Forest](https://www.naukri.com/code360/problems/n-forest_6570177) (Code360) |  |
| B2 | Beginner: Patterns | Pattern 2 | [N/2-Forest](https://www.naukri.com/code360/problems/n-2-forest_6570178) (Code360) |  |
| B3 | Beginner: Patterns | Pattern 3 | [N-Triangles](https://www.naukri.com/code360/problems/n-triangles_6573689) (Code360) |  |
| B4 | Beginner: Patterns | Pattern 4 | [Triangle](https://www.naukri.com/code360/problems/triangle_6573690) (Code360) |  |
| B5 | Beginner: Patterns | Pattern 5 | [Seeding](https://www.naukri.com/code360/problems/seeding_6581892) (Code360) |  |
| B6 | Beginner: Patterns | Pattern 6 | [Reverse Number Triangle](https://www.naukri.com/code360/problems/reverse-number-triangle_6581889) (Code360) |  |
| B7 | Beginner: Patterns | Pattern 7 | [Star Triangle](https://www.naukri.com/code360/problems/star-triangle_6573671) (Code360) |  |
| B8 | Beginner: Patterns | Pattern 8 | [Reverse Star Triangle](https://www.naukri.com/code360/problems/reverse-star-triangle_6573685) (Code360) |  |
| B9 | Beginner: Patterns | Pattern 9 | [Star Diamond](https://www.naukri.com/code360/problems/star-diamond_6573686) (Code360) |  |
| B10 | Beginner: Patterns | Pattern 10 | [Rotated Triangle](https://www.naukri.com/code360/problems/rotated-triangle_6573688) (Code360) |  |
| B11 | Beginner: Patterns | Pattern 11 | [Binary Number Triangle](https://www.naukri.com/code360/problems/binary-number-triangle_6581890) (Code360) |  |
| B12 | Beginner: Patterns | Pattern 12 | [Number Crown](https://www.naukri.com/code360/problems/number-crown_6581894) (Code360) |  |
| B13 | Beginner: Patterns | Pattern 13 | [Increasing Number Triangle](https://www.naukri.com/code360/problems/increasing-number-triangle_6581893) (Code360) |  |
| B14 | Beginner: Patterns | Pattern 14 | [Increasing Letter Triangle](https://www.naukri.com/code360/problems/increasing-letter-triangle_6581897) (Code360) |  |
| B15 | Beginner: Patterns | Pattern 15 | [Reverse Letter Triangle](https://www.naukri.com/code360/problems/reverse-letter-triangle_6581906) (Code360) |  |
| B16 | Beginner: Patterns | Pattern 16 | [Alpha-Ramp](https://www.naukri.com/code360/problems/alpha-ramp_6581888) (Code360) |  |
| B17 | Beginner: Patterns | Pattern 17 | [Alpha Hill](https://www.naukri.com/code360/problems/alpha-hill_6581921) (Code360) |  |
| B18 | Beginner: Patterns | Pattern 18 | [Alpha-Triangle](https://www.naukri.com/code360/problems/alpha-triangle_6581429) (Code360) |  |
| B19 | Beginner: Patterns | Pattern 19 | [Symmetric Void](https://www.naukri.com/code360/problems/symmetric-void_6581919) (Code360) |  |
| B20 | Beginner: Patterns | Pattern 20 | [Symmetry](https://www.naukri.com/code360/problems/symmetry_6581914) (Code360) |  |
| B21 | Beginner: Patterns | Pattern 21 | [Ninja And The Star Pattern I](https://www.naukri.com/code360/problems/ninja-and-the-star-pattern-i_6581920) (Code360) |  |
| B22 | Beginner: Patterns | Pattern 22 | [Ninja And The Number Pattern](https://www.naukri.com/code360/problems/ninja-and-the-number-pattern-i_6581959) (Code360) |  |
| B23 | Beginner: Basic Maths | Count all Digits of a Number | [Count Digits in Number](https://www.geeksforgeeks.org/problems/count-total-digits-in-a-number/1) (GeeksforGeeks) |  |
| B24 | Beginner: Basic Maths | Count number of odd digits in a number | [Count Odd Digits](https://jutge.org/problems/X52586_en) (Jutge.org) |  |
| B25 | Beginner: Basic Maths | Return the Largest Digit in a Number | [maxDigit](https://codingbat.com/prob/p248809) (CodingBat) |  |
| B26 | Beginner: Basic Maths | Check for Prime Number | [Prime Number](https://www.geeksforgeeks.org/problems/prime-number2314/1) (GeeksforGeeks) |  |
| B27 | Beginner: Basic Arrays | Sum of Array Elements | [Sum of Array](https://www.geeksforgeeks.org/problems/sum-of-array2326/1) (GeeksforGeeks) |  |
| B28 | Beginner: Basic Arrays | Count of odd numbers in Array | [Count Odd and Even](https://www.geeksforgeeks.org/problems/count-odd-even/1) (GeeksforGeeks) | Returns both counts; the odd count is the TUF answer. |
| B29 | Beginner: Basic Arrays | Check if the Array is Sorted I | [Check Sorted Array](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1) (GeeksforGeeks) |  |
| B30 | Beginner: Basic Hashing | Sum of Highest and Lowest Frequency | None | No free judge hosts this problem. Read the statement on takeUforward and test against its examples. |
| B31 | Beginner: Basic Recursion | Sum of Array Elements II | [Sum of Array](https://www.geeksforgeeks.org/problems/sum-of-array2326/1) (GeeksforGeeks) | Solve recursively. |
| B32 | Beginner: Basic Recursion | Check if a Number is Prime or Not | [Prime Number](https://www.geeksforgeeks.org/problems/prime-number2314/1) (GeeksforGeeks) | Solve recursively. |
| B33 | Beginner: Basic Recursion | Check if the Array is Sorted II | [Check Sorted Array](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1) (GeeksforGeeks) | Solve recursively. |
| B34 | Arrays | Linear Search | [Array Search](https://www.geeksforgeeks.org/problems/search-an-element-in-an-array-1587115621/1) (GeeksforGeeks) |  |
| B35 | Arrays | Union of two sorted arrays | [Union of 2 Sorted Arrays](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-1587115621/1) (GeeksforGeeks) |  |
| B36 | Arrays | Leaders in an Array | [Array Leaders](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1) (GeeksforGeeks) | GfG counts equal elements as leaders (≥); TUF uses strictly greater. |
| B37 | Hashing | Longest subarray with sum K | [Longest Subarray with Sum K](https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1) (GeeksforGeeks) |  |
| B38 | Hashing | Largest Subarray with Sum 0 | [Largest Subarray with 0 Sum](https://www.geeksforgeeks.org/problems/largest-subarray-with-0-sum/1) (GeeksforGeeks) |  |
| B39 | Hashing | Count subarrays with given XOR K | [Count Subarrays with XOR](https://www.geeksforgeeks.org/problems/count-subarray-with-given-xor/1) (GeeksforGeeks) |  |
| B40 | Binary Search | Find Nth root of a number | [Nth Root of M](https://www.geeksforgeeks.org/problems/find-nth-root-of-m5843/1) (GeeksforGeeks) |  |
| B41 | Binary Search | Minimise Max Distance to Gas Station | [Minimize Max Distance of Adjacent Gas Stations](https://www.geeksforgeeks.org/problems/minimize-max-distance-to-gas-station/1) (GeeksforGeeks) |  |
| B42 | Binary Search | Matrix Median | [Median in a Row-Wise Sorted Matrix](https://www.geeksforgeeks.org/problems/median-in-a-row-wise-sorted-matrix1527/1) (GeeksforGeeks) |  |
| B43 | Recursion | Reverse a Stack | [Reverse a Stack](https://www.geeksforgeeks.org/problems/reverse-a-stack/1) (GeeksforGeeks) | Use recursion only, as the TUF statement requires. |
| B44 | Recursion | Rat in a Maze | [Rat in Maze](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1) (GeeksforGeeks) |  |
| B45 | Linked List | Traversal in Linked List | [Linked List Traversal](https://www.geeksforgeeks.org/problems/print-linked-list-elements/1) (GeeksforGeeks) |  |
| B46 | Linked List | Find the length of the Linked List | [Length of Linked List](https://www.geeksforgeeks.org/problems/count-nodes-of-linked-list/1) (GeeksforGeeks) |  |
| B47 | Linked List | Search in Linked List | [Search in Linked List](https://www.geeksforgeeks.org/problems/search-in-linked-list-1664434326/1) (GeeksforGeeks) |  |
| B48 | Linked List | Convert Array to Doubly Linked List | [Doubly Linked List from an Array](https://www.geeksforgeeks.org/problems/introduction-to-doubly-linked-list/1) (GeeksforGeeks) |  |
| B49 | Linked List | Add one to a number represented by LL | [Add 1 to a Linked List Number](https://www.geeksforgeeks.org/problems/add-1-to-a-number-represented-as-linked-list/1) (GeeksforGeeks) |  |
| B50 | Bit Manipulation | Check if the i-th bit is Set or Not | [Check K-th Bit](https://www.geeksforgeeks.org/problems/check-whether-k-th-bit-is-set-or-not-1587115620/1) (GeeksforGeeks) |  |
| B51 | Bit Manipulation | Check if a Number is Odd or Not | [Odd or Even](https://www.geeksforgeeks.org/problems/odd-or-even3618/1) (GeeksforGeeks) | GfG returns true for even; TUF returns true for odd. |
| B52 | Bit Manipulation | Set the Rightmost Unset Bit | [Set Rightmost Unset Bit](https://www.geeksforgeeks.org/problems/set-the-rightmost-unset-bit4436/1) (GeeksforGeeks) |  |
| B53 | Bit Manipulation | XOR of numbers in a given range | [XOR of Number Range](https://www.geeksforgeeks.org/problems/find-xor-of-numbers-from-l-to-r/1) (GeeksforGeeks) |  |
| B54 | Greedy | Shortest Job First | [Shortest Job First](https://www.geeksforgeeks.org/problems/shortest-job-first/1) (GeeksforGeeks) |  |
| B55 | Greedy | Job Sequencing Problem | [Job Sequencing Problem](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1) (GeeksforGeeks) |  |
| B56 | Greedy | Minimum number of platforms required for a railway | [Minimum Platforms](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1) (GeeksforGeeks) |  |
| B57 | Sliding Window / Two Pointer | Max Consecutive Ones III | [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) (LeetCode) |  |
| B58 | Sliding Window / Two Pointer | Longest Substring With At Most K Distinct Characters | [Longest Sub-string with at most K Distinct Characters](https://www.naukri.com/code360/problems/longest-sub-string-with-at-most-k-distinct-characters_699944) (Code360) |  |
| B59 | Sliding Window / Two Pointer | Minimum Window Subsequence | [Minimum Window Subsequence](https://www.geeksforgeeks.org/problems/minimum-window-subsequence/1) (GeeksforGeeks) |  |
| B60 | Stack / Queues | Infix to Postfix Conversion | [Infix to Postfix](https://www.geeksforgeeks.org/problems/infix-to-postfix-1587115620/1) (GeeksforGeeks) |  |
| B61 | Stack / Queues | Infix to Prefix Conversion | None | No free judge hosts this problem. It is infix-to-postfix on the reversed string (swap the brackets), then the result reversed. Write it, then test it by feeding your output into your judged Prefix to Infix solution. |
| B62 | Stack / Queues | Prefix to Infix Conversion | [Prefix to Infix Conversion](https://www.geeksforgeeks.org/problems/prefix-to-infix-conversion/1) (GeeksforGeeks) |  |
| B63 | Stack / Queues | Prefix to Postfix Conversion | [Prefix to Postfix Conversion](https://www.geeksforgeeks.org/problems/prefix-to-postfix-conversion/1) (GeeksforGeeks) |  |
| B64 | Stack / Queues | Postfix to Infix Conversion | [Postfix to Infix Conversion](https://www.geeksforgeeks.org/problems/postfix-to-infix-conversion/1) (GeeksforGeeks) |  |
| B65 | Stack / Queues | Postfix to Prefix Conversion | [Postfix to Prefix Conversion](https://www.geeksforgeeks.org/problems/postfix-to-prefix-conversion/1) (GeeksforGeeks) |  |
| B66 | Stack / Queues | Celebrity Problem | [Celebrity Problem](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1) (GeeksforGeeks) |  |
| B67 | Binary Trees | Boundary Traversal | [Tree Boundary Traversal](https://www.geeksforgeeks.org/problems/boundary-traversal-of-binary-tree/1) (GeeksforGeeks) |  |
| B68 | Binary Trees | Top View of BT | [Top View of Binary Tree](https://www.geeksforgeeks.org/problems/top-view-of-binary-tree/1) (GeeksforGeeks) |  |
| B69 | Binary Trees | Bottom View of BT | [Bottom View of Binary Tree](https://www.geeksforgeeks.org/problems/bottom-view-of-binary-tree/1) (GeeksforGeeks) |  |
| B70 | Binary Trees | Requirements needed to construct a unique BT | None | A yes/no concept question; no judge needed. The answer is true only when inorder is one of the two traversals. Confirm it from the lecture. |
| B71 | Binary Search Trees | Inorder successor and predecessor in BST | [Predecessor and Successor in BST](https://www.geeksforgeeks.org/problems/predecessor-and-successor/1) (GeeksforGeeks) |  |
| B72 | Binary Search Trees | Largest BST in Binary Tree | [Largest BST Subtree](https://www.geeksforgeeks.org/problems/largest-bst/1) (GeeksforGeeks) |  |
| B73 | Heaps | Heapify Algorithm | [Binary Heap Operations](https://www.geeksforgeeks.org/problems/operations-on-binary-min-heap/1) (GeeksforGeeks) | Its delete-at-index operation needs the same sift-up and sift-down routine. |
| B74 | Heaps | Build heap from a given Array | [Build Min Heap](https://www.naukri.com/code360/problems/build-min-heap_1171167) (Code360) |  |
| B75 | Heaps | Implement Min Heap | [Min Heap Implementation](https://www.naukri.com/code360/problems/min-heap-implementation_5480527) (Code360) |  |
| B76 | Heaps | Implement Max Heap | [Min Heap](https://www.naukri.com/code360/problems/min-heap_4691801) (Code360) | No free max-heap judge exists. Write the max-heap, then submit it here with the comparison flipped; nothing else changes. |
| B77 | Heaps | Check if an array represents a min heap | [Check if Array is Max Heap](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1) (GeeksforGeeks) | Max-heap version; the check is identical with the comparison flipped. |
| B78 | Heaps | Convert Min Heap to Max Heap | [Convert Min Heap To Max Heap](https://www.naukri.com/code360/problems/convert-min-heap-to-max-heap_1381084) (Code360) |  |
| B79 | Heaps | Minimum Cost to Connect Sticks | [Min Cost to Connect Ropes](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1) (GeeksforGeeks) |  |
| B80 | Graphs | Traversal Techniques | [BFS of Graph](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) (GeeksforGeeks) and [DFS of Graph](https://www.geeksforgeeks.org/problems/depth-first-traversal-for-a-graph/1) (GeeksforGeeks) |  |
| B81 | Graphs | Connected Components | [Connected Components in Undirected](https://www.geeksforgeeks.org/problems/connected-components-in-an-undirected-graph/1) (GeeksforGeeks) | Returns the components; their count is the TUF answer. |
| B82 | Graphs | Number of distinct islands | [Number of Distinct Islands](https://www.geeksforgeeks.org/problems/number-of-distinct-islands/1) (GeeksforGeeks) |  |
| B83 | Graphs | Detect a cycle in an undirected graph | [Undirected Graph Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) (GeeksforGeeks) |  |
| B84 | Graphs | Alien Dictionary | [Alien Dictionary](https://www.geeksforgeeks.org/problems/alien-dictionary/1) (GeeksforGeeks) |  |
| B85 | Graphs | Shortest path in DAG | [Shortest Path in Directed Acyclic Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph/1) (GeeksforGeeks) |  |
| B86 | Graphs | Shortest path in undirected graph with unit weights | [Shortest Path in Unweighted Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph-having-unit-distance/1) (GeeksforGeeks) |  |
| B87 | Graphs | Dijkstra's algorithm | [Dijkstra Algorithm](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1) (GeeksforGeeks) |  |
| B88 | Graphs | Print Shortest Path | [Shortest Path in Undirected Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1) (GeeksforGeeks) |  |
| B89 | Graphs | Minimum multiplications to reach end | [Minimum Multiplications to Reach End](https://www.geeksforgeeks.org/problems/minimum-multiplications-to-reach-end/1) (GeeksforGeeks) | GfG uses modulo 1000; TUF uses 100000. |
| B90 | Graphs | Bellman Ford algorithm | [Bellman Ford](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1) (GeeksforGeeks) |  |
| B91 | Graphs | Floyd Warshall algorithm | [Floyd Warshall](https://www.geeksforgeeks.org/problems/implementing-floyd-warshall2042/1) (GeeksforGeeks) |  |
| B92 | Graphs | Disjoint Set | [Design Disjoint Set](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1) (GeeksforGeeks) |  |
| B93 | Graphs | Find the MST weight | [Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) (GeeksforGeeks) |  |
| B94 | Graphs | Number of islands II | [Count Islands After Every Operation](https://www.geeksforgeeks.org/problems/number-of-islands/1) (GeeksforGeeks) |  |
| B95 | Graphs | Kosaraju's algorithm | [Count Strongly Connected Components](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1) (GeeksforGeeks) |  |
| B96 | Graphs | Articulation point in graph | [Articulation Point](https://www.geeksforgeeks.org/problems/articulation-point-1/1) (GeeksforGeeks) |  |
| B97 | Dynamic Programming | Frog Jump | [Frog Jump](https://www.geeksforgeeks.org/problems/geek-jump/1) (GeeksforGeeks) |  |
| B98 | Dynamic Programming | Frog jump with K distances | [Minimal Cost of Jumps](https://www.geeksforgeeks.org/problems/minimal-cost/1) (GeeksforGeeks) |  |
| B99 | Dynamic Programming | Unbounded knapsack | [Knapsack with Duplicate Items](https://www.geeksforgeeks.org/problems/knapsack-with-duplicate-items4201/1) (GeeksforGeeks) |  |
| B100 | Tries | Trie Implementation and Advanced Operations | [Implement Trie II](https://www.naukri.com/code360/problems/implement-trie_1387095) (Code360) |  |
| B101 | Tries | Longest Word with All Prefixes | [Complete String](https://www.naukri.com/code360/problems/complete-string_2687860) (Code360) |  |
| B102 | Tries | Number of distinct substrings in a string | [Count Distinct Substrings](https://www.geeksforgeeks.org/problems/count-of-distinct-substrings/1) (GeeksforGeeks) | GfG excludes the empty substring; add 1 for the TUF answer. |
| B103 | Strings (Advanced) | Minimum number of bracket reversals to make an expression balanced | [Minimum Bracket Reversals to Balance](https://www.geeksforgeeks.org/problems/count-the-reversals0401/1) (GeeksforGeeks) | GfG uses { } instead of ( ); the logic is identical. |

## Annex C: CSES practice set

80 problems from the [CSES Problem Set](https://cses.fi/problemset/), chosen to match each week's topic. CSES uses strict time limits, so solutions must meet the intended complexity. Problems from CSES used in CRP-A3 are not repeated here.

| # | Week | Problem |
|---|------|---------|
| C1 | 4 | [Weird Algorithm](https://cses.fi/problemset/task/1068) |
| C2 | 4 | [Missing Number](https://cses.fi/problemset/task/1083) |
| C3 | 4 | [Repetitions](https://cses.fi/problemset/task/1069) |
| C4 | 4 | [Increasing Array](https://cses.fi/problemset/task/1094) |
| C5 | 4 | [Permutations](https://cses.fi/problemset/task/1070) |
| C6 | 4 | [Number Spiral](https://cses.fi/problemset/task/1071) |
| C7 | 4 | [Two Knights](https://cses.fi/problemset/task/1072) |
| C8 | 4 | [Two Sets](https://cses.fi/problemset/task/1092) |
| C9 | 4 | [Bit Strings](https://cses.fi/problemset/task/1617) |
| C10 | 4 | [Trailing Zeros](https://cses.fi/problemset/task/1618) |
| C11 | 5 | [Coin Piles](https://cses.fi/problemset/task/1754) |
| C12 | 5 | [Palindrome Reorder](https://cses.fi/problemset/task/1755) |
| C13 | 5 | [Distinct Numbers](https://cses.fi/problemset/task/1621) |
| C14 | 5 | [Sum of Two Values](https://cses.fi/problemset/task/1640) |
| C15 | 5 | [Maximum Subarray Sum](https://cses.fi/problemset/task/1643) |
| C16 | 5 | [Subarray Sums I](https://cses.fi/problemset/task/1660) |
| C17 | 5 | [Subarray Sums II](https://cses.fi/problemset/task/1661) |
| C18 | 5 | [Subarray Divisibility](https://cses.fi/problemset/task/1662) |
| C19 | 6 | [Apartments](https://cses.fi/problemset/task/1084) |
| C20 | 6 | [Ferris Wheel](https://cses.fi/problemset/task/1090) |
| C21 | 6 | [Concert Tickets](https://cses.fi/problemset/task/1091) |
| C22 | 6 | [Stick Lengths](https://cses.fi/problemset/task/1074) |
| C23 | 6 | [Factory Machines](https://cses.fi/problemset/task/1620) |
| C24 | 6 | [Array Division](https://cses.fi/problemset/task/1085) |
| C25 | 6 | [Digit Queries](https://cses.fi/problemset/task/2431) |
| C26 | 6 | [String Reorder](https://cses.fi/problemset/task/1743) |
| C27 | 7 | [Tower of Hanoi](https://cses.fi/problemset/task/2165) |
| C28 | 7 | [Creating Strings](https://cses.fi/problemset/task/1622) |
| C29 | 7 | [Apple Division](https://cses.fi/problemset/task/1623) |
| C30 | 7 | [Chessboard and Queens](https://cses.fi/problemset/task/1624) |
| C31 | 7 | [Gray Code](https://cses.fi/problemset/task/2205) |
| C32 | 7 | [Grid Path Description](https://cses.fi/problemset/task/1625) |
| C33 | 9 | [Counting Bits](https://cses.fi/problemset/task/1146) |
| C34 | 9 | [Restaurant Customers](https://cses.fi/problemset/task/1619) |
| C35 | 9 | [Movie Festival](https://cses.fi/problemset/task/1629) |
| C36 | 9 | [Tasks and Deadlines](https://cses.fi/problemset/task/1630) |
| C37 | 9 | [Reading Books](https://cses.fi/problemset/task/1631) |
| C38 | 9 | [Missing Coin Sum](https://cses.fi/problemset/task/2183) |
| C39 | 10 | [Sliding Window Sum](https://cses.fi/problemset/task/3220) |
| C40 | 10 | [Sliding Window Minimum](https://cses.fi/problemset/task/3221) |
| C41 | 10 | [Sliding Window Distinct Values](https://cses.fi/problemset/task/3222) |
| C42 | 10 | [Distinct Values Subarrays](https://cses.fi/problemset/task/3420) |
| C43 | 10 | [Sum of Three Values](https://cses.fi/problemset/task/1641) |
| C44 | 11 | [Nearest Smaller Values](https://cses.fi/problemset/task/1645) |
| C45 | 11 | [Playlist](https://cses.fi/problemset/task/1141) |
| C46 | 11 | [Towers](https://cses.fi/problemset/task/1073) |
| C47 | 12 | [Subordinates](https://cses.fi/problemset/task/1674) |
| C48 | 12 | [Tree Diameter](https://cses.fi/problemset/task/1131) |
| C49 | 14 | [Room Allocation](https://cses.fi/problemset/task/1164) |
| C50 | 14 | [Sliding Window Median](https://cses.fi/problemset/task/1076) |
| C51 | 15 | [Counting Rooms](https://cses.fi/problemset/task/1192) |
| C52 | 15 | [Labyrinth](https://cses.fi/problemset/task/1193) |
| C53 | 15 | [Message Route](https://cses.fi/problemset/task/1667) |
| C54 | 15 | [Building Teams](https://cses.fi/problemset/task/1668) |
| C55 | 15 | [Round Trip](https://cses.fi/problemset/task/1669) |
| C56 | 15 | [Monsters](https://cses.fi/problemset/task/1194) |
| C57 | 15 | [Knight Moves Grid](https://cses.fi/problemset/task/3217) |
| C58 | 15 | [Course Schedule](https://cses.fi/problemset/task/1679) |
| C59 | 16 | [Shortest Routes I](https://cses.fi/problemset/task/1671) |
| C60 | 16 | [Shortest Routes II](https://cses.fi/problemset/task/1672) |
| C61 | 16 | [High Score](https://cses.fi/problemset/task/1673) |
| C62 | 17 | [Dice Combinations](https://cses.fi/problemset/task/1633) |
| C63 | 17 | [Minimizing Coins](https://cses.fi/problemset/task/1634) |
| C64 | 17 | [Coin Combinations I](https://cses.fi/problemset/task/1635) |
| C65 | 17 | [Removing Digits](https://cses.fi/problemset/task/1637) |
| C66 | 17 | [Grid Paths I](https://cses.fi/problemset/task/1638) |
| C67 | 17 | [Minimal Grid Path](https://cses.fi/problemset/task/3359) |
| C68 | 18 | [Coin Combinations II](https://cses.fi/problemset/task/1636) |
| C69 | 18 | [Book Shop](https://cses.fi/problemset/task/1158) |
| C70 | 18 | [Money Sums](https://cses.fi/problemset/task/1745) |
| C71 | 18 | [Array Description](https://cses.fi/problemset/task/1746) |
| C72 | 19 | [Increasing Subsequence](https://cses.fi/problemset/task/1145) |
| C73 | 19 | [Edit Distance](https://cses.fi/problemset/task/1639) |
| C74 | 19 | [Longest Common Subsequence](https://cses.fi/problemset/task/3403) |
| C75 | 19 | [Rectangle Cutting](https://cses.fi/problemset/task/1744) |
| C76 | 20 | [Word Combinations](https://cses.fi/problemset/task/1731) |
| C77 | 20 | [Maximum Xor Subarray](https://cses.fi/problemset/task/1655) |
| C78 | 20 | [String Matching](https://cses.fi/problemset/task/1753) |
| C79 | 20 | [Exponentiation](https://cses.fi/problemset/task/1095) |
| C80 | 20 | [Static Range Sum Queries](https://cses.fi/problemset/task/1646) |
