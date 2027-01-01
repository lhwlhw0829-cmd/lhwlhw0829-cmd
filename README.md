# Hyewon Lee · 이혜원

**AI agents · RAG backends · LLM observability &amp; agent security**

Undergraduate researcher at the **AI Service Lab, Yongin University**, and teaching assistant for Samsung SDI's employee AI training. I build LLM systems end to end — retrieval pipelines, observability tooling, and MCP servers — and I write down what was verified and where the limits are.

<p>
  <a href="https://web-three-pi-34.vercel.app"><img alt="AgentLens live demo" src="https://img.shields.io/badge/AgentLens-live%20demo-000000?style=flat-square&amp;logo=vercel&amp;logoColor=white"></a>
  <a href="https://www.npmjs.com/package/claude-background-control"><img alt="npm: claude-background-control" src="https://img.shields.io/badge/npm-claude--background--control-CB3837?style=flat-square&amp;logo=npm&amp;logoColor=white"></a>
  <a href="https://github.com/lhwlhw0829-cmd"><img alt="GitHub: lhwlhw0829-cmd" src="https://img.shields.io/badge/GitHub-lhwlhw0829--cmd-181717?style=flat-square&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://www.linkedin.com/in/hye-won-lee-269a78458"><img alt="LinkedIn: Hyewon Lee" src="https://img.shields.io/badge/LinkedIn-Hyewon%20Lee-0A66C2?style=flat-square&amp;logo=linkedin&amp;logoColor=white"></a>
</p>

## About

- **Focus** — agentic systems, retrieval-augmented generation (RAG), LLM observability, AI agent security
- **Yongin University** — B.S. in AI, Big Data major, College of AI and Bio Convergence
- **AI Service Lab, Yongin University** — undergraduate researcher on the PAPI paper-analysis service (RAG ingestion and production backend)
- **Samsung SDI, Giheung Campus** — teaching assistant for the employee "AI Utilization" training, Lv.2

## Tech Stack

**Languages**
<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)

**AI / LLM**
<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-4B8BBE?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Backend &amp; Infrastructure**
<br>
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

## Featured Projects

### PAPI — RAG ingestion &amp; production backend
`Yongin University AI Service Lab` · `Spring Boot` `PostgreSQL/pgvector` `Docker` `GitHub Actions` · 7-person team · 2026.09 – present · private repository

Retrieval backend for a paper-analysis service. I own the ingestion pipeline and the production deployment.

- Five-stage pipeline: arXiv PDF collection → PDFBox parsing (page, coordinates, section path) → paragraph-preserving chunking → 1,536-dim embeddings → keyword extraction
- 6 APIs and a background worker with 6 failure classes and up to 3 retries, plus a sentence ↔ source matching API built on LCS
- PostgreSQL/pgvector (HNSW) search; Docker Compose stack (PostgreSQL 17 · Spring Boot · Caddy) deployed through GitHub Actions, with health checks covering status, DB, and LLM
- 10 merged PRs

### AgentLens — LLM agent observability &amp; regression diff
[![첫선 Verified Debut](https://cheotseon.com/expo/verified/entry-mxs94zg2-645cj.svg)](https://cheotseon.com/expo/cert/CS-R1-E0363?utm_source=creator&utm_medium=cert)

[`lhwlhw0829-cmd/agentlens`](https://github.com/lhwlhw0829-cmd/agentlens) · [live demo](https://web-three-pi-34.vercel.app) · `TypeScript` `Next.js` `Python SDK` `Vercel` · MIT · [첫선 Verified Debut CS-R1-E0363](https://cheotseon.com/expo/cert/CS-R1-E0363)

Instrument an agent with a two-line SDK wrapper and watch every step, tool call, token, and cost in a live dashboard.

- Trace timeline, cost tracking, and rule-based anomaly detection for tool-call loops, cost spikes, latency blowups, and silent errors
- **Regression diff** — compares two traces of the same agent with LCS to report added/removed/reordered steps, the cost and latency delta, and a 0–100 drift score

### claude-background-control — MCP server for macOS GUI control
[`lhwlhw0829-cmd/claude-background-control`](https://github.com/lhwlhw0829-cmd/claude-background-control) · [npm](https://www.npmjs.com/package/claude-background-control) · `TypeScript` `MCP` `macOS` · MIT

An MCP server (12 tools) that gives Claude Code real control of macOS apps: inspect the accessibility tree, click, set values, type, send shortcuts, wait, scroll, drag, and screenshot — with no native dependencies (`osascript`, `screencapture`, `sips`).

- Drives **background apps** without moving the mouse or stealing focus; real mouse and keyboard events are only the fallback
- IME-safe text entry for Korean and other input sources, with clipboard restore

### 적격 (Jeokgyeok) — eligibility-first opportunity agent
[`lhwlhw0829-cmd/jeokgyeok-agent`](https://github.com/lhwlhw0829-cmd/jeokgyeok-agent) · `Python` `LangGraph` `Deep Agents` · 2026 LangChain Personal Agent Hackathon (team `wonnnarii`)

An agent that judges whether you are actually eligible for an opportunity before doing anything else.

- A deterministic gate (21 predicates, three-valued logic, verdict hash) runs before the LLM agent; unchanged verdicts never reach the agent's context
- Collector, verifier, drafter, and scribe subagents draft briefs and schedules only when a verdict changes
- Calendar writes, applications, and emails execute only after human approval (`interrupt_on`), with SQLite checkpointing and resume

### SK mySUNI 써니C 5th — 3-vendor EDR monitoring + MCP agent backend
`SK mySUNI` · `Python` `MCP` `KQL` · 6-person team · 2026.06 – 2026.08 · private repository

- One common "active" verdict across three EDR vendors, with an adjustable reference time
- Natural-language hunting conditions translated to each vendor's query language (KQL, PowerQuery, Search API), executed concurrently and merged
- MCP-integrated agent backend; 4 merged PRs, 374 tests

### BlastRadius — ship-risk copilot
[`lhwlhw0829-cmd/blastradius`](https://github.com/lhwlhw0829-cmd/blastradius) · `TypeScript` `Next.js` · MIT

- Explainable, weighted risk score for every PR — each factor shows its weight and reasoning
- When an incident hits a flagged service, auto-drafts the postmortem from the reconstructed timeline and the causal PR's risk score
- Calibration view buckets 500 historical PRs by predicted risk and plots the actual incident rate per bucket

### 올팍 나우 (OlPark Now) — Olympic Park parking congestion forecast
[`lhwlhw0829-cmd/olpark-now`](https://github.com/lhwlhw0829-cmd/olpark-now) · `Python` `GitHub Actions` `GitHub Pages` · 2026 Korea Sports Industry Development public data contest

- 7-day, hourly parking forecast from 2025 entry/exit, event, and weather data — arrival-time and exit guidance for visitors, staffing and overflow-lot recommendations for operators
- Hourly mean model by day type × time slot × event; held-out MAE 306 cars vs. 350 for a last-week baseline (Oct–Dec)
- Static site rebuilt and deployed daily at 06:00 KST by GitHub Actions, with no server to run

### More on GitHub

| Repository | Description |
| --- | --- |
| [`law119-`](https://github.com/lhwlhw0829-cmd/law119-) | Citizen legal AI platform grounded in real statutes and precedents — six-area traffic-light assessment, direct links to the National Law Information Center, six auto-drafted legal documents |
| [`ResearchPath`](https://github.com/lhwlhw0829-cmd/ResearchPath-AI-Powered-Graduate-Research-Lab-Matching-and-Decision-Support) | Graduate lab matching and decision support for STEM undergraduates — keyword and priority matching, paper translation and Q&amp;A, contact-mail drafting (single HTML) |
| [`Paper-Translator-Version-1`](https://github.com/lhwlhw0829-cmd/Paper-Translator-Version-1) | AI academic paper translation with user instructions and follow-up feedback |
| [`youtube-comment-agent`](https://github.com/lhwlhw0829-cmd/youtube-comment-agent) | YouTube comment dashboard — video loading, AI context analysis, draft comment, posting from the official account |
| [`contest-verify`](https://github.com/lhwlhw0829-cmd/contest-verify) | Verification harness for contest submissions — savings closed-form vs. loop, a three-valued Rules-as-Code proof of concept |
| [`hana-understanding-ai`](https://github.com/lhwlhw0829-cmd/hana-understanding-ai) | Proof of concept for a youth finance idea contest — deterministic ELS risk engine and a teach-back grader |

## Research

**"Tests pass" claims vs. execution evidence in AI coding agent pull requests** — Submitted to KCSE 2027 (Korea Conference on Software Engineering), Undergraduate Track · 2026

- Simple random sample of 3,431 closed agent-authored PRs (1,773 repositories) from AIDev v5, measuring the report (PR text), change (test diff), and execution (CI) layers separately
- "Tests pass" is claimed in 19.8% [18.5, 21.2] of PRs; 15.9% [13.3, 18.8] of claiming PRs show a triple gap (18.7% [13.5, 24.2] after correcting detector misses)
- CI execution is associated with merge (OR 1.962 [1.424, 2.703]); the claim is not (OR 1.000 [0.778, 1.286])
- A completion gate cut false completion on unverifiable tasks from 62.2% to 4.4% (Fisher p = 3.3e-09), at the cost of withholding 37.8% of legitimate completions and 86% more tokens

## Certifications &amp; Badges

20 courses and badges completed in 2026 — AI agents, Model Context Protocol, LLM fundamentals, and machine learning.

| Issuer | Courses |
| --- | --- |
| **Anthropic Claude Academy** | [Claude 101](https://academy.claude.com/verify/14a44818c4c901dc304092d0e86ede33) · [Introduction to Model Context Protocol](https://academy.claude.com/verify/d2ffb0c89dd898f50f9c8549ab148927) · [Model Context Protocol: Advanced Topics](https://academy.claude.com/verify/f3a0dbeb17ca42b54a298a32667c8df7) · [AI Fluency: Framework &amp; Foundations](https://academy.claude.com/verify/5949569c5704165938144f0299e655b3) |
| **OpenAI Academy** | [AI Foundations](https://oaiacademy.credential.net/3d1dd112-b977-4ef2-a38e-e53e86a79c4b) |
| **Google Skills** | Introduction to Generative AI · Introduction to Large Language Models · Responsible AI for Digital Leaders with Google Cloud · Transformer Models and BERT Model · Introduction to Image Generation · Attention Mechanism · Encoder-Decoder Architecture |
| **NVIDIA Academy** | AI for All: From Basics to GenAI Practice |
| **Hugging Face** | [AI Agents Course — Unit 1: Fundamentals of Agents](https://huggingface.co/datasets/agents-course/certificates/resolve/main/certificates/wonnnarii/2026-12-25.png) · [The MCP Course — Unit 1: Fundamentals](https://huggingface.co/datasets/context-course/certificates/resolve/main/certificates/wonnnarii/2026-12-25.png) |
| **Kaggle Learn** | [Intro to Machine Learning](https://www.kaggle.com/learn/certification/wonnnarii/intro-to-machine-learning) · [Intermediate Machine Learning](https://www.kaggle.com/learn/certification/wonnnarii/intermediate-machine-learning) |
| **Stanford Medicine CME** | Nutrition Series: Essential Micronutrients · Nutrition Series: Micronutrients and Diet · AI Academy: Foundational Knowledge in Healthcare AI |

## GitHub at a Glance

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=lhwlhw0829-cmd&amp;theme=github_dark" alt="GitHub profile summary" />
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=lhwlhw0829-cmd&amp;theme=github_dark" alt="Top languages by repository" height="200" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=lhwlhw0829-cmd&amp;theme=github_dark" alt="Top languages by commit" height="200" />
</p>
