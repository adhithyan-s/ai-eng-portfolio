# Decision log: P1 Document Q&A (RAG) MVP

Lightweight ADR format: each entry records the decision, the options considered, the choice and why.
Status: Accepted / Proposed / Superseded.

## Requirements (drive every design decision)

| Type | Requirement |
|---|---|
| Functional | Answer questions over ~100 "Working and living in Ireland" pages, returning the answer plus source passages (citations). |
| Non-functional | Single user, runs locally on MacBook Air M4 16 GB, EUR 0 running cost, answer in ~10-15 s, accuracy over speed. |
| Out of scope (P1) | Formal evals (P2); hybrid search, reranking, streaming, caching, auth (P3); agents (P4); cloud (P5). |

## Round 1: project and stack

| ID | Decision | Options considered | Choice | Why | Status |
|---|---|---|---|---|---|
| D1 | Corpus slice | Working and living in Ireland / Housing and renting / Social welfare | Working and living in Ireland (employment rights, PAYE/USC, PPS, student visas/residence) | Coherent topic so retrieval is testable; personally relevant so answers can be hand-checked; covers all three licensed sources (Citizens Information, Revenue, Irish Statute Book). | Accepted |
| D2 | LLM for answer generation | Claude API (paid per token) / Ollama local model (free) | Ollama now, Claude API added later via the provider interface | Budget: EUR 0 for P1. Claude is pay-per-token (no subscription), roughly EUR 0.005 per question on the cheapest tier, so add it in P2/P3 with a spend limit and compare local vs hosted. Exact local model chosen in Section 6 by testing two. | Accepted |
| D3 | Embedding model | Free local open-source model / paid hosted embedding API | Free local open-source model | Zero cost, runs fine on M4 for ~100 pages, teaches what embeddings are. Runtime (in-process vs via Ollama) decided in Section 4. | Accepted |
| D4 | Tooling | uv vs pip+venv; Postgres in Docker vs native install | uv + Postgres (pgvector) in Docker | Current industry defaults; Docker keeps the laptop clean and matches the P5 deployment. | Accepted |

## Round 2: system design

| ID | Decision | Options considered | Choice | Why | Status |
|---|---|---|---|---|---|
| SD1 | How ingestion runs | CLI against DB / scheduled or one-off container job / admin API endpoint that enqueues a job | Ingestion as a library with thin entry points; CLI now; container job in P5; admin endpoint (enqueue, 202 + job id, auth) only if user uploads become a requirement | Separate write path (slow, rare) from read path (fast, frequent). Long work does not belong in a request/response cycle (timeouts). Library design avoids lock-in; content_hash makes re-runs idempotent. | Accepted |
| SD2 | How the UI reaches the system | UI calls API / UI imports pipeline directly | UI calls the FastAPI API only | API is the product, UI is a thin replaceable client; auth, rate limiting and tracing (P3) live in one place; P4 agent can reuse the API. | Accepted |
| SD3 | Data model and raw storage | Two tables + raw cache / one flat chunks table | `documents` (url, title, source, fetched_at, content_hash) + `chunks` (document_id, position, heading, text, embedding); raw HTML cached in data/raw (gitignored) | Re-chunk without re-crawling (needed for P2 chunk-size experiments); content_hash makes re-runs idempotent; citations come from the documents table. | Accepted |
| SD4 | Model access | Swappable interfaces / call Ollama directly | `LLMProvider` and `Embedder` Protocols, implementation chosen by config | Switching to Claude is a config change; enables fair model comparisons in P2 and P6. | Accepted |
| SD5 | Request handling | Simple request/response / streaming + caching + async workers | Simple synchronous request/response for P1 | Add complexity only when a requirement needs it; streaming and caching are P3, where their benefit gets measured. | Accepted |

## Round 3: Section 1 setup

| ID | Decision | Options considered | Choice | Why | Status |
|---|---|---|---|---|---|
| S1-a | Docker runtime on macOS | Docker Desktop / OrbStack / Colima | Docker Desktop (already installed) | Visual dashboard helps learning; what most tutorials assume. | Accepted |
| S1-b | Repo visibility | Public from day 1 / private until polished | Public from day 1 | Visible commit history is a recruiter signal; mitigated by secret scanning (S1-g). | Accepted |
| S1-c | Licence | MIT / none | MIT for code; corpus keeps its own CC BY 4.0 attribution | Portfolio norm; without a licence nobody may legally reuse the code. Raw data is never committed. | Accepted |
| S1-d | Python version | 3.11 (existing) / 3.12 (PDF default) / 3.13 (existing) | 3.12, installed and pinned per project by uv | ML libraries lag newest Python; uv-managed version isolates the project from system Pythons and matches CI exactly. | Accepted (user may override to 3.11) |
| S1-e | Git workflow | Commit to main / branch + PR per section | Branch + PR per section, Conventional Commits | Team-standard flow; each PR documents a section; CI runs on PRs. | Accepted |
| S1-f | Type checker | mypy / pyright / none | mypy | Most common in Python teams; catches type errors before runtime. | Accepted |
| S1-g | Secret scanner | gitleaks / detect-secrets | gitleaks (pre-commit hook) | Fast, widely used; essential with a public repo. | Accepted |
| S1-h | Command shortcuts | Makefile / just / README commands | Makefile | Preinstalled on macOS, universally recognised. | Accepted |
| S1-i | CI in P1 | Minimal GitHub Actions now / wait for P5 | minimal workflow now (lint, typecheck, tests on PRs) | PDF definition of done requires tests passing in CI; ~20 lines, free for public repos. Full CI/CD stays in P5. | Accepted |
| S1-j | Local database port | Docker on 5433 / stop Homebrew Postgres and use 5432 | Docker on 5432, Homebrew `postgresql@15` stopped | Two servers on one port means the app could silently reach the wrong database; 5432 is the standard port and matches the brief. `POSTGRES_PORT` in `.env` can override it. | Superseded by S1-p |
| S1-k | Postgres image | `0.8.6-pg18` / `1.0.0-pg18` / floating `pg18` | `pgvector/pgvector:0.8.6-pg18` | Postgres 18 is the newest major RDS supports in production (19 is preview only, checked 2026-12-14) and RDS 18 ships pgvector 0.8.6, so local matches P5. A pinned tag keeps clones reproducible. | Accepted |
| S1-l | Local repo location | New sibling folder / convert `AI-engg` itself | New folder `AI-engg/ai-eng-portfolio` | Folder name matches the repo; personal files in the parent folder cannot be committed to a public repo. | Accepted |
| S1-m | HTTP client for tests | `httpx` (as in the brief) / `httpx2` | `httpx2` | FastAPI's TestClient (via Starlette) deprecates `httpx` and asks for `httpx2`; following it removes the warning and avoids a later break. | Accepted |
| S1-n | Section briefs in the repo | Commit `docs/sections/` / keep local (gitignored) | Keep local for now | The repo stays focused on code and decisions; `decisions.md` already records the reasons behind each choice. Easy to reverse later by removing the `.gitignore` line. | Accepted |
| S1-o | How code gets written | Claude writes, I review and explain it back / I write first drafts, Claude reviews | Claude writes; at the end of each section Claude walks me through the code, gives interview questions and quizzes me | Keeps progress fast while making sure I can defend every line in interviews. Recorded in CLAUDE.md rule 5. | Accepted |
| S1-p | Port clash with Homebrew Postgres 15 | Stop Homebrew PG / map Docker to 5433 / leave as is | Docker Postgres on host port 5433 (container still uses 5432) | Prevents the "connected to the wrong database" bug class while letting Homebrew Postgres run for other projects. Supersedes S1-j. | Accepted |
