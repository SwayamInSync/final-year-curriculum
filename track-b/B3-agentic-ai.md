---
title: "B3 · Agentic AI"
parent: "Track B: Engineering and Career Preparation"
nav_order: 4
---

# CRP-B3 · Agentic AI and AI-Powered Applications

| | |
|---|---|
| **Track** | B: Engineering and Career Preparation |
| **Weeks** | 25–30 (6 weeks) |
| **Credits** | 3 (≈ 80 hours) |
| **Weekly load** | 4 h lectures and reading · 6 h laboratory · 3 h project |
| **Prerequisite** | CRP-B2 |
| **Leads to** | CRP-B4, CRP-B5 |

## 1. Course description

This course teaches the design, evaluation, security, and deployment of applications built on large language models:

- prompted and structured-output applications
- retrieval-augmented generation (RAG)
- tool-using agents
- multi-agent workflows
- integrations through the Model Context Protocol (MCP)

The course teaches primitives first: raw API calls, the tool-calling loop, and retrieval. Frameworks come second, because frameworks change quickly and the primitives do not. Every system built in the course must have an evaluation suite.

**Cost:** all laboratory work can be completed at no cost. Use the free model access provided by GitHub Models (used in the first prescribed course), Hugging Face, or local models run with [Ollama](https://ollama.com/).

## 2. Course objectives

1. Teach effective use of LLM APIs: prompting, structured output, and model selection.
2. Teach the construction and systematic evaluation of retrieval-augmented generation systems.
3. Teach agent design: tool use, workflow patterns, memory, multi-agent systems, and MCP.
4. Teach the security, observability, cost control, and deployment of LLM applications.

## 3. Course outcomes

| Code | On completing the course, the student will be able to… | Bloom's level |
|------|--------------------------------------------------------|---------------|
| CO1 | Build reliable LLM features with prompt design and schema-validated structured output. | Apply (L3) |
| CO2 | Build a RAG system and improve it measurably using retrieval and generation metrics. | Evaluate (L5) |
| CO3 | Implement a tool-using agent without a framework, then rebuild it with a framework, and compare the two. | Create (L6) |
| CO4 | Expose tools through an MCP server. | Apply (L3) |
| CO5 | Identify and mitigate the main security risks of LLM applications (prompt injection, excessive agency). | Analyse (L4) |
| CO6 | Deploy an agentic application with tracing, evaluation, guardrails, and cost estimates. | Create (L6) |

## 4. Prescribed resources

| Unit | Purpose | Resource | Coverage required |
|------|---------|----------|-------------------|
| 1–2 | Course | [Microsoft: Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) | Lessons 1–8, 11, and 13–16 |
| 3–4 | Course | [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course) | Units 1, 3, and 4; Unit 2 (LangGraph section); Bonus Unit 2 (observability and evaluation) |
| 3 | Required reading | Anthropic, [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) | Whole article |
| 2 | Required reading | Hamel Husain, [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) | Whole article |
| 3 | Protocol documentation | [Model Context Protocol](https://modelcontextprotocol.io/) | Introduction, concepts, and the "build a server" quickstart (Python) |
| 4 | Security reference | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | All ten risks |

**Optional reading:** Lilian Weng, [LLM-Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/); [Applied LLMs: What We Learned from a Year of Building with LLMs](https://applied-llms.org/).

## 5. Syllabus

### Unit 1: LLM APIs, prompting, and structured output (week 25, 13 hours)

**Using LLM APIs**
- How chat-completion APIs work: messages and roles, system prompts, tokens, context windows, temperature and top-p, streaming.
- Rate limits and retries with backoff.

**Prompt design**
- Clear instructions, few-shot examples, structured delimiters.
- Step-by-step reasoning; prompt chaining.

**Structured output**
- JSON-schema-constrained generation; validation with Pydantic; retry on validation failure.

**Model selection**
- Hosted vs open models; cost, latency, and quality trade-offs; routing.
- Multimodal inputs.

*Reading:* Microsoft course, lessons 1–7.
*Laboratory:* a document-extraction tool that turns receipts or resumes into validated JSON. Measure its accuracy against 30 hand-labelled examples.

### Unit 2: Retrieval-augmented generation and evaluation (weeks 26–27, 26 hours)

**Retrieval foundations (week 26)**
- Embeddings and similarity measures.
- Vector indexes (flat, HNSW, IVF); vector stores (pgvector, Chroma).
- The RAG pipeline: ingestion, parsing, chunking strategies, embedding, retrieval, prompt assembly with citations, generation.
- Failure modes: retrieval misses, irrelevant context, stale data, unsupported citations.

**Improving retrieval (week 27)**
- Hybrid search (BM25 with vectors); re-ranking; query rewriting; metadata filtering.

**Evaluation (week 27)**
- Building a reference dataset of 50–100 questions.
- Retrieval metrics: recall@k, MRR.
- Generation metrics: faithfulness, relevance, correctness.
- LLM-as-judge with rubrics, validated against human labels.
- Error analysis: reading and categorising traces before changing the system.

*Reading:* Microsoft course, lessons 8, 14, 15, and 16; Husain, *Your AI Product Needs Evals*.

*Laboratory:*
- Week 26: RAG version 1 over a real corpus (university regulations, government scheme documentation, or an open-source project's documentation), with citations.
- Week 27: RAG version 2 with hybrid search and re-ranking, with an evaluation table comparing versions 1 and 2.

### Unit 3: Agents, tool use, and MCP (weeks 28–29, 26 hours)

**Tool use (week 28)**
- Function and tool calling; the agent loop; parallel tool calls; error handling and iteration limits.
- Workflow patterns: prompt chaining, routing, parallelisation, orchestrator–workers, evaluator–optimiser, autonomous agents. Choosing the simplest pattern that works.
- Reasoning patterns (ReAct, planning, reflection).
- Short-term and long-term memory.

**MCP (week 28)**
- Clients, servers, tools, resources, and prompts.

**Frameworks and multi-agent systems (week 29)**
- Stateful agent graphs with LangGraph: state, checkpoints, interrupts, human-in-the-loop approval.
- Multi-agent patterns (supervisor–worker, hand-offs), and when a single agent is better.

*Reading:* Microsoft course, lesson 11; Hugging Face Agents Course, Units 1, 2 (LangGraph), and 3; Anthropic, *Building Effective Agents*; MCP documentation.

*Laboratory:*
- Week 28: a tool-using agent written without any framework (≈ 200 lines), with three to four tools (search, code execution, the RAG system as a tool, a read-only database query). Then expose one tool as an MCP server.
- Week 29: rebuild the agent in LangGraph with a human-approval step, and write a one-page comparison of the two versions.

### Unit 4: Production (week 30, 13 hours)

**Security**
- Direct and indirect prompt injection; data exfiltration; excessive agency; insecure output handling.
- Mitigations: least-privilege tools, allow-lists, human approval, output validation, sandboxing, and separating trusted from untrusted content.

**Guardrails**
- Input and output filtering; PII redaction.

**Observability**
- Tracing every model and tool call; latency and cost dashboards.

**Cost and latency**
- Prompt and response caching; model routing; streaming.

**Deployment**
- A FastAPI backend with streaming, a simple frontend, containers, secrets management, and rate limiting.

*Reading:* Microsoft course, lesson 13; Hugging Face Agents Course, Unit 4 and Bonus Unit 2; OWASP Top 10 for LLM Applications.

*Project 3 (week 30): a production-grade agentic application for a real user group.* Examples:
- a placement-cell assistant with policy retrieval, eligibility checks, and email drafting with approval;
- a GitHub issue-triage agent exposed through MCP;
- a research agent that produces cited reports;
- a natural-language-to-SQL analyst using a read-only role.

Requirements:
- at least three tools
- an evaluation suite of at least 50 cases, with results in the README
- prompt-injection test cases
- tracing
- human approval for consequential actions
- public deployment
- an architecture diagram
- a cost-per-request estimate
- a two-minute demo video

## 6. Assessment

| Component | Weight | Details |
|-----------|--------|---------|
| Continuous assessment | 20% | Weekly laboratory deliverables |
| Mid-course test (week 27) | 15% | 60-minute practical: build a retrieval endpoint with citations and ten evaluation cases from a provided corpus |
| Project 3 | 35% | Functionality, evaluation rigour, security measures, engineering quality, documentation |
| End-course examination (week 30) | 30% | Part A (20 min): defence of Project 3. Part B (20-min viva) on: RAG vs fine-tuning vs long context; chunking choices; agent vs workflow; loop control; prompt-injection defence; cost reduction; MCP; debugging an unreliable agent. |

## 7. Completion requirements

- Project 3 deployed with a public demo and evaluation results.
- RAG versions 1 and 2 with an evaluation comparison.
- End-course examination ≥ 40%; overall ≥ 50%.
