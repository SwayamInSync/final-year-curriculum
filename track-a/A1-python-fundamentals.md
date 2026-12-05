---
title: "A1 · Programming in Python"
parent: "Track A: Problem Solving and Placement"
nav_order: 1
---

# CRP-A1 · Programming in Python

| | |
|---|---|
| **Track** | A: Problem Solving and Placement |
| **Weeks** | 1–3 |
| **Credits** | 1 (≈ 36 hours) |
| **Weekly load** | 4 h lectures · 8 h practice |
| **Prerequisite** | None |
| **Leads to** | CRP-A2, CRP-B0, CRP-B2 |

## 1. Course description

This course builds fluency in Python, the programme's language for interviews, data structures, and machine learning. It covers the core language, program structure, object-oriented programming, and testing. It ends with the standard-library tools that algorithmic problem solving depends on. Practice uses the "Beginner Problems" section of Striver's A2Z sheet, the same sheet that CRP-A2 is built on.

## 2. Course objectives

1. Teach the syntax and semantics of Python 3 and the use of its built-in data types.
2. Develop the ability to structure programs with functions, modules, classes, and tests.
3. Introduce the standard-library data structures and their time complexities.
4. Build basic logical reasoning through graded problem solving.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Write Python programs using control flow, functions, and built-in collections. | Apply (L3) |
| CO2 | Design simple classes and handle errors and files correctly. | Apply (L3) |
| CO3 | Write unit tests with pytest for their own functions. | Apply (L3) |
| CO4 | Choose the right built-in or standard-library structure for a task and state its complexity. | Analyse (L4) |
| CO5 | Solve elementary logic, maths, array, string, and recursion problems. | Apply (L3) |

## 4. Prescribed resources

| Purpose | Resource | Coverage required |
|---------|----------|-------------------|
| Lectures and problem sets | [Harvard CS50's Introduction to Programming with Python (CS50P)](https://cs50.harvard.edu/python/) | Lectures 0–8 and Problem Sets 0–8 |
| Practice | [Striver's A2Z DSA Sheet](https://takeuforward.org/prep-hub/strivers-a2z-dsa-sheet): "Beginner Problems" section | All 83 items |
| Reference table | [Python Time Complexity (python.org wiki)](https://wiki.python.org/moin/TimeComplexity) | Whole page |

**Plus-only items:** 33 of the beginner items (all 22 patterns and 11 others) are Plus-only on takeUforward. Solve them through the free equivalents in [A2 Annex B](A2-dsa.md#annex-b-free-equivalents-for-plus-only-a2z-items), items B1–B33.

**Optional reading:** Allen B. Downey, [*Think Python*, 3rd ed.](https://allendowney.github.io/ThinkPython/) (free online). Consult the [official Python tutorial](https://docs.python.org/3/tutorial/) when a language detail is unclear.

## 5. Syllabus

### Unit 1: Core language (week 1, 12 hours)
Setting up Python 3.12+, VS Code, and virtual environments. Variables, types (int, float, bool, str, None), and dynamic typing. Conditionals, loops, `range`, `enumerate`, and `zip`. Functions: parameters, defaults, the mutable-default pitfall, `*args` and `**kwargs`, and scope. Strings: slicing, immutability, f-strings, and common methods. Lists, tuples, dictionaries, and sets. Comprehensions. References vs copies.
*CS50P Lectures 0–3 · Problem Sets 0–3 · A2Z: Patterns 1–22*

### Unit 2: Structuring programs (week 2, 12 hours)
Modules, packages, and `pip`. Unit testing with pytest. File I/O with context managers; CSV and JSON. Regular expressions. Object-oriented programming: classes, instance and class attributes, inheritance, `super()`, properties, and the special methods `__repr__`, `__eq__`, `__lt__`, and `__hash__`. Exceptions and custom exception classes. Type hints and `dataclasses`.
*CS50P Lectures 4–8 · Problem Sets 4–8 · A2Z: Basic Maths (13 items)*

### Unit 3: Python for problem solving (week 3, 12 hours)
Time and space complexity of built-in operations. Standard-library structures: `collections.deque`, `Counter`, `defaultdict`, `heapq` (min-heap; max-heap by negation), `bisect`, and `functools.cache`. Sorting with `key` functions. `itertools` (`accumulate`, `permutations`, `combinations`). Recursion and the recursion limit. Integer arithmetic and bitwise operators. Fast input for online judges (`sys.stdin.readline`).
*A2Z theory items: Time Complexity; Python Libraries Parts 1–2 · A2Z: Basic Arrays, Basic Hashing, Basic Strings, Basic Recursion*

## 6. Weekly schedule

| Week | Lectures | Practice | Outcomes |
|------|----------|----------|----------|
| 1 | CS50P 0–3 | Problem Sets 0–3; A2Z Patterns 1–22 | CO1, CO5 |
| 2 | CS50P 4–8 | Problem Sets 4–8; A2Z Basic Maths | CO2, CO3, CO5 |
| 3 | A2Z Python library and complexity theory items | A2Z Basic Arrays, Hashing, Strings, Recursion | CO4, CO5 |

## 7. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Continuous assessment | 40% | CS50P problem sets submitted (auto-graded by `check50`); A2Z beginner items completed |
| Project | 20% | CS50P Final Project, a command-line tool with pytest tests, published on GitHub |
| End-course examination | 40% | 90 minutes, proctored (see below) |

**End-course examination:**
- *Part A, programming (60 min):* five functions with tests, covering string processing, a class used with `heapq` ordering, a memoised recursive function, file parsing, and a generator.
- *Part B, short answer (30 min):* complexity of common operations (for example, `x in list` vs `x in set`, `list.pop(0)` vs `deque.popleft()`); spot the bug in code containing aliasing or mutable-default errors.

## 8. Completion requirements

- All CS50P problem sets passing `check50`.
- All 83 A2Z beginner items solved.
- Final project on GitHub with a README and passing tests.
- End-course examination score ≥ 40%; overall ≥ 50%.
