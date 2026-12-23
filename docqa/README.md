# docqa

Ask questions about working and living in Ireland and get an answer with links to the official pages it came from. docqa is a retrieval-augmented generation (RAG) system: it finds relevant passages in a local corpus of about 100 public-information pages and gives them to a language model to answer from. It runs entirely on a laptop at no cost.

**Status:** repository and tooling are in place; ingestion, retrieval and answering are not built yet.

## Prerequisites

- [uv](https://docs.astral.sh/uv/) (installs Python 3.12 for you)
- Docker with Compose, running
- `make` and `git`

## Quickstart

From this directory:

```sh
make install   # dependencies, git hooks, local .env
make db-up     # Postgres + pgvector in Docker
make check     # lint, type check, tests
make run       # API on http://localhost:8000
```

In another terminal, `curl localhost:8000/health` returns `{"status":"ok"}`. API docs are at `/docs`.

The database listens on `localhost:5433`, not the usual 5432, so it can run next to another local Postgres. To change it, set `POSTGRES_PORT` in `.env` before `make db-up`.

Run `make` to list every command. `make db-down` stops the database and keeps its data.

## Corpus attribution

The corpus will contain material from Citizens Information, Revenue and the Irish Statute Book, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Exact sources and attribution wording will be added with ingestion. The MIT licence covers this repository's code only.
