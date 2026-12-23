.DEFAULT_GOAL := help
.PHONY: help check install db-up db-down lint format typecheck test run

help: ## List available commands
	@grep -E '^[a-z-]+:.*##' $(MAKEFILE_LIST) | awk -F ':.*## ' '{printf "%-10s %s\n", $$1, $$2}'

install: ## Install dependencies, git hooks and a local .env
	uv sync --locked
	uv run pre-commit install
	test -f .env || cp .env.example .env

db-up: ## Start Postgres and wait until it is healthy
	docker compose up -d --wait

db-down: ## Stop Postgres (data is kept in the volume)
	docker compose down

lint: ## Check lint rules and formatting
	uv run ruff check .
	uv run ruff format --check .

format: ## Fix lint issues and format code
	uv run ruff check --fix .
	uv run ruff format .

typecheck: ## Check types
	uv run mypy

test: ## Run tests
	uv run pytest

run: ## Run the API on http://localhost:8000
	uv run uvicorn docqa.api.main:app --reload

check: lint typecheck test ## Run every quality check
