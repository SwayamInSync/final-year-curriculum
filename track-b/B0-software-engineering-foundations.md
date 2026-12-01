---
title: "B0 · Software Engineering Foundations"
parent: "Track B: Engineering and Career Preparation"
nav_order: 1
---

# CRP-B0 · Software Engineering Foundations

| | |
|---|---|
| **Track** | B: Engineering and Career Preparation |
| **Weeks** | 1–4 |
| **Credits** | 2 (≈ 52 hours) |
| **Weekly load** | 4 h lectures/reading · 9 h laboratory |
| **Prerequisite** | None (taken alongside CRP-A1) |
| **Leads to** | CRP-B1, CRP-B2, CRP-B3 |

## 1. Course description

This course introduces the working tools of a professional software engineer:
- the Unix shell
- version control with Git and GitHub
- relational databases and SQL
- HTTP and REST API development
- containers
- continuous integration
- cloud deployment

Every project in the programme builds on this course. It ends with each student deploying a tested web service at a public URL.

## 2. Course objectives

1. Make students productive at the command line and with Git-based collaboration.
2. Build fluency in SQL for querying relational data.
3. Teach the design and implementation of REST APIs with a Python framework.
4. Teach packaging, testing, continuous integration, and deployment of a service.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Use the shell, scripts, and Git (branching, merging, rebasing, pull requests) in daily work. | Apply (L3) |
| CO2 | Write SQL queries using joins, aggregation, subqueries, CTEs, and window functions. | Apply (L3) |
| CO3 | Build a REST API with authentication, persistence, validation, and tests. | Create (L6) |
| CO4 | Containerise a service, set up CI, and deploy it publicly. | Apply (L3) |

## 4. Prescribed resources

| Purpose | Resource | Coverage required |
|---------|----------|-------------------|
| Shell, Git, and tooling | [MIT: The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) | All lectures |
| Git practice | [Learn Git Branching](https://learngitbranching.js.org/) | "Main" and "Remote" sections |
| SQL (learning) | [SQLBolt](https://sqlbolt.com/) | Lessons 1–18 |
| SQL (practice) | [LeetCode: SQL 50](https://leetcode.com/studyplan/top-sql-50/) | All 50 problems |
| HTTP | [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview) | Whole page, plus linked pages on methods and status codes |
| API development | [FastAPI Tutorial: User Guide](https://fastapi.tiangolo.com/tutorial/) | Through *Security* and *SQL (Relational) Databases*, and *Testing* |
| Containers | [Docker: Get Started](https://docs.docker.com/get-started/) | Whole guide |
| Continuous integration | [GitHub Actions: Quickstart](https://docs.github.com/en/actions/get-started/quickstart) and the Python build-and-test guide | Whole |

**Optional reading:** Scott Chacon and Ben Straub, [*Pro Git*](https://git-scm.com/book/en/v2) (free online); [The Twelve-Factor App](https://12factor.net/).

## 5. Syllabus

### Unit 1: Shell, Git, and GitHub (week 1)
The shell: navigation, pipes and redirection, `grep`, `find`, `sed`, and `awk`; processes and job control; permissions; environment variables; SSH keys; shell scripting. Git's data model; commits, branches, merging, and rebasing; resolving conflicts; undoing changes safely; `.gitignore`; commit-message conventions. GitHub: forks, pull requests, and code review.
*Laboratory:* complete Learn Git Branching; open a pull request on a classmate's repository and merge it after review.

### Unit 2: SQL (week 2)
The relational model. `SELECT`, filtering, and sorting. Inner, outer, and self joins. `GROUP BY` and `HAVING`. Subqueries and common table expressions. Window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, and running totals. `CASE` expressions. Date functions. Reading `EXPLAIN` output.
*Laboratory:* SQLBolt lessons 1–18; LeetCode SQL 50 (all), using PostgreSQL syntax.

### Unit 3: HTTP, REST, and FastAPI (week 3)
The HTTP request–response cycle; methods, status codes, headers, cookies, and CORS. REST resource design, pagination, and idempotency. FastAPI: path and query parameters, Pydantic models, dependency injection, error handling. Persistence with SQLAlchemy and Alembic migrations. Authentication: password hashing and JWT. Testing with pytest and `TestClient`. Configuration through environment variables. Structured logging.
*Laboratory:* begin **Project 0**, a REST API for a real use case (for example, event registration, a library system, or expense sharing) with user accounts, three related resources, PostgreSQL, and tests with ≥ 70% coverage.

### Unit 4: Containers, CI, deployment, and AI-assisted development (week 4)
Images, containers, Dockerfiles, volumes, and Docker Compose. CI with GitHub Actions: linting (ruff) and tests on every push. Deployment to a free hosting tier ([Render](https://render.com/docs/free) or [Hugging Face Spaces](https://huggingface.co/spaces)). Secrets management.

AI-assisted development (the standard for all later project work):
- The student writes the specification and tests.
- AI tools may draft the implementation.
- The student reviews every generated line.
- Each repository has an `AI_USAGE.md` recording where AI tools were used.
- AI tools are not permitted in DSA practice, tests, or mock interviews.

*Laboratory:* complete **Project 0**. It must have a Dockerfile, a Compose file (application and database), a CI workflow, deployment at a public URL, and a README with an architecture diagram.

## 6. Weekly schedule

| Week | Unit | Laboratory deliverable |
|------|------|------------------------|
| 1 | 1 | Learn Git Branching complete; one reviewed pull request |
| 2 | 2 | LeetCode SQL 50 complete |
| 3 | 3 | Project 0 API with tests |
| 4 | 4 | Project 0 containerised, under CI, deployed |

## 7. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Continuous assessment | 30% | Weekly laboratory deliverables |
| Project 0 | 30% | Functionality, code quality, tests, CI, deployment, documentation |
| End-course examination | 40% | Part A (60 min, practical): add an endpoint with a migration and tests to Project 0, open a pull request, and pass CI. Part B (30 min): five unseen SQL queries. Part C (15 min viva): Git internals, containers, HTTP semantics, authentication. |

## 8. Completion requirements

- Project 0 live at a public URL with passing CI.
- LeetCode SQL 50 complete.
- End-course examination ≥ 40%; overall ≥ 50%.
