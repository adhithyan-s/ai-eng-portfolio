# CLAUDE.md: instructions for Claude Code in this repo

## Who I am and what this repo is
I am an MSc Data Science student (TU Dublin) with 2 years of SDE experience, learning AI engineering through a project ladder (P1-P7). This monorepo (`ai-eng-portfolio`) holds those projects. `docqa/` is the system that evolves from P1 to P5. Current project: **P1 Document Q&A (RAG) MVP**.

I am here to LEARN and to build industry-standard work. I make the decisions; you implement and explain.

## Rules (most important first)
1. **Never decide silently.** Before any choice an interviewer could ask "why?" about (library, architecture, schema, API shape, parameter, folder layout, trade-off), stop and present 2-3 options, trade-offs, your recommendation and why. Wait for my answer. Trivial mechanics (naming, formatting) don't need a vote.
2. **Consult me before any system design** (components, data flow, data model, API contracts, sync vs async, storage, caching, failure handling, security, cost). Name the requirement each choice serves.
3. **Check `docs/decisions.md` first.** Anything marked Accepted is settled: follow it. Anything Proposed or missing: ask me. After I agree, add or update the entry (ADR style: decision, options, choice, why, status).
4. **Explain as you go.** After each meaningful chunk: what it does, how it fits the architecture, the key concept, and the 2-3 lines that matter most. Explain Git and Docker commands briefly as you use them.
5. **Teach for interviews.** You write the code; I must be able to defend every line of it. At the end of each section, give me: the files in reading order (follow the flow, not the folder tree), likely interview questions with short model answers, and a few small experiments that break things on purpose. Quiz me and check my answers before we start the next section.
6. **Flag anything that costs money** (API calls, cloud) before doing it. P1 budget is EUR 0.
7. **Never commit secrets.** Keys live in `.env` (gitignored); `.env.example` lists variable names only. Do NOT set ANTHROPIC_API_KEY globally in my shell.

## How we work
- Work comes as section briefs in `docs/sections/NN-*.md` (kept local, gitignored). Implement one section at a time.
- **I do all Git myself** (commits, pushes, PRs). Don't run them. When the code is ready, give me the exact commands: branch `feat/p1-sNN-<slug>`, small commits grouped by file with Conventional Commit messages (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `ci:`), push, and opening the PR to `main`.
- A section is done only when its acceptance criteria pass, `make lint` / `make typecheck` / `make test` are green, and the PR is open.
- If a brief is ambiguous or conflicts with decisions.md, ask rather than guess.

## Engineering conventions
- Python 3.12 managed by uv (`.python-version`), `src/` layout, type hints everywhere, Pydantic models for every request/response/LLM structured output, pydantic-settings for config.
- ruff (lint + format), mypy, pytest, pre-commit (incl. gitleaks). Logging via the `logging` module, no bare `print` in library code. Explicit error handling at boundaries (HTTP, DB, model calls).
- Architecture (accepted): ingestion is a library with thin entry points (CLI now); the API is read-only; the UI talks only to the API; `LLMProvider` and `Embedder` are Protocols chosen by config; Postgres + pgvector with `documents` + `chunks` tables; raw pages cached in `docqa/data/raw/` (gitignored).
- Corpus attribution (CC BY 4.0) must stay in the README and UI footer. Crawl politely: slow rate, cache locally, respect robots.txt.

## Commands (once Section 1 exists)
- `make db-up` / `make db-down`: start/stop Postgres in Docker
- `make lint`, `make typecheck`, `make test`, `make run`

## End-of-section handoff (always produce this)
Finish every section with a summary I can paste into my planning chat:
```
HANDOFF: P1 Section NN <name>
Built: <bullets>
Decisions made (and logged): <ids or none>
Deviations from brief: <none / what and why>
How to run / verify: <commands>
Open questions / risks: <bullets>
PR: <link>
```
