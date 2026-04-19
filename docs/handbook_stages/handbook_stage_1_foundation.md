# AIS v0.1 Vibecoding Handbook — Stage 1: Foundation

> **Version:** v0.2
> **Status:** Approved for execution
> **Document date:** 2026-04-16
> **Depends on:** `prd.md` v0.1, `data-strategy.md` v0.1, `architecture.md` v0.1, `build-plan.md` v0.1, `saas_launch_gap_analysis.md` v0.1
> **Covers:** Milestone M0 (Foundation) from `build-plan.md` §3
> **Output:** An empty but fully wired shell — repo, CI, hosting, auth, one stub endpoint, frontend deployed at afcfta.live, hello-world end-to-end through the full request path
> **Time estimate:** 3–7 calendar days at solo-founder pace

---

## 0. How to read this stage

This is **Stage 1 of 5** of the vibecoding handbook. Each stage is a strict sequence of micro-prompts. You copy each prompt into Claude Code or Cursor, let the agent do the work, then run the commands listed in the `You run` block yourself. Do not skip ahead. Do not reorder.

The 5 stages are:

| Stage | Milestones | Output |
|---|---|---|
| **1. Foundation** | M0 | Hello-world end-to-end auth working |
| 2. Data substrate | M1, M2, M3 | HS6 + rules + tariff resolver queryable |
| 3. Engine & vertical slice | M4, M5 | Replayable eligibility decision for one product |
| 4. Conversation & UI | M6–M10 | Chat-style frontend with cards and citations |
| 5. Broadening, hardening & launch | M11–M13 | Pilot-ready afcfta.live |

By the end of Stage 1, you have nothing business-relevant running yet. What you have is every deployment path, every seam, every contract point working end-to-end on a live domain. Everything after Stage 1 adds content; nothing after Stage 1 should require changing the deployment or auth topology.

---

## 0.1 Corpus path normalization

This repository stores source inputs under:

- `source_of_truth_docs/` — PRD, Data Strategy, Architecture, Build Plan
- `derivative_reference_docs/` — `FastAPI_layout.md`, `project-structure.md`, `conversation-design.md`
- `handbook_stages/` — staged vibecoding handbooks
- `saas_gap_analysis/saas_launch_gap_analysis.md` — SaaS gap analysis

Generated build outputs such as `docs/handbook.md`, `docs/concepts/*`, and `docs/dev/*` are created during execution and are not assumed to exist in this corpus unless a prior prompt created them.

Implementation paths are canonicalized to the Architecture/AGENTS layout: `app/`, `alembic/`, `tests/`, `scripts/`, `frontend/`, `.env.example`, `Dockerfile`, and `pyproject.toml`. Treat any leftover backend-prefixed reference as the corresponding root-level path.

---

## 1. Non-goals for Stage 1

Stage 1 ships the shell. It explicitly does **not** ship:

- Any business endpoints (rules, tariffs, decisions, eligibility, evidence, cases).
- Any data tables beyond `users` and `user_profiles`.
- Sentry integration (M12 / Stage 5).
- Rate limits (M12 / Stage 5).
- The polished landing page (M13 / Stage 5).
- The chat UI (M10 / Stage 4).
- Any expression grammar, parser, or rule decomposer code (Stage 2).
- Any SaaS operational infrastructure identified in `saas_launch_gap_analysis.md` — billing, entitlements, usage metering, incident response, analytics instrumentation, webhook infrastructure, or session recording. These are tracked in `BACKLOG.md` and scheduled per the gap analysis urgency tiers.
- Any legal document content (Terms of Service, Privacy Policy, Acceptable Use Policy). Stage 1 creates placeholder routes and directory structure only; content is authored separately and lands as M13 exit criteria or a new M14 milestone.

If the coding agent starts scaffolding any of the above during Stage 1, stop it and redirect to the next prompt.

**However**, Stage 1 **does** lay groundwork that later SaaS gaps depend on:

- The `docs/legal/` directory is created in Prompt 1 so that T0 legal documents have a home.
- The landing placeholder in Prompt 20 includes footer links to `/terms`, `/privacy`, and `/sources` pointing to stub pages, so that legal content can be dropped in without modifying the shell.
- The `BACKLOG.md` seeded in Prompt 1 includes the 30-item SaaS gap checklist from `saas_launch_gap_analysis.md` §Summary Checklist, organized by urgency tier.
- Prompt 28 (exit gate) includes a SaaS readiness awareness note in the handoff to Stage 2.

---

## 2. Primary references

The coding agent should read these before each prompt where they are named. They are the source of truth; nothing in this handbook overrides them.

- `source_of_truth_docs/prd.md` §1, §12
- `source_of_truth_docs/architecture.md` §3, §4.1, §10, §11, §12
- `source_of_truth_docs/data-strategy.md` §8 (only for the pgvector provisioning note)
- `source_of_truth_docs/build-plan.md` §3 M0 (entrance/in-scope/out-of-scope/exit)
- `derivative_reference_docs/FastAPI_layout.md` §1, §14
- `derivative_reference_docs/project-structure.md` (whole file)
- `derivative_reference_docs/conversation-design.md` (not used in Stage 1 — flagged for Stage 4)
- `saas_gap_analysis/saas_launch_gap_analysis.md` (not used in Stage 1 — referenced for BACKLOG seeding and legal placeholder awareness only)

---

## 3. Working rules

1. The coding agent creates and edits files. You run all shell commands yourself. This matches the established `AGENTS.md` convention used by every other prompt book in this repo.
2. After every prompt that changes code, you run the verification commands in the `You run` block before moving to the next prompt.
3. If a prompt changes a public contract (route shape, env var name, migration), the contract is frozen from the next prompt onward. You do not re-negotiate it inside Stage 1.
4. If the agent proposes additional dependencies beyond what a prompt names, it must justify each one in its summary. Reject speculative additions.
5. Every prompt that touches the database requires an Alembic migration. Ad-hoc DDL is never acceptable.
6. Every prompt that adds an env var must also add it to `.env.example` with a safe development default.
7. No secret of any kind is committed. `gitleaks` runs in CI from Prompt 24 onward.

---

## 4. Definition of Done per prompt

A prompt is only complete when all of the following are true:

1. The files named in the prompt exist with the specified content.
2. The commands in the `You run` block complete with exit code 0.
3. The agent's summary at the end of the prompt names every file it created or edited.
4. Any new env vars are documented in `.env.example`.
5. No regression: previously passing commands still pass.

---

## 5. Prompt status tracker

Copy this table into your working notes and tick as you go.

| Prompt | Title | Status | Completed |
|---|---|---|---|
| 0 | Prerequisites (user actions) | [ ] | |
| 1 | Monorepo bootstrap | [ ] | |
| 2 | Backend package structure and `pyproject.toml` | [ ] | |
| 3 | Pydantic settings module | [ ] | |
| 4 | Structured JSON logging and `request_id` middleware | [ ] | |
| 5 | SQLAlchemy async session and declarative base | [ ] | |
| 6 | Alembic initialization and first migration | [ ] | |
| 7 | Supabase JWT validator | [ ] | |
| 8 | `GET /api/v1/health` endpoint | [ ] | |
| 9 | Auth dependency | [ ] | |
| 10 | `GET /api/v1/whoami` endpoint and `main.py` wiring | [ ] | |
| 11 | Pytest setup and first unit tests | [ ] | |
| 12 | Boundary test stub | [ ] | |
| 13 | Backend Dockerfile | [ ] | |
| 14 | `docker-compose.dev.yml` for local dev | [ ] | |
| 15 | `render.yaml` for Render deploy | [ ] | |
| 16 | Next.js 15 App Router scaffold | [ ] | |
| 17 | Tailwind and shadcn/ui setup | [ ] | |
| 18 | Supabase SSR client helpers | [ ] | |
| 19 | Server-side API proxy route | [ ] | |
| 20 | `/` landing placeholder + legal stub routes | [ ] | |
| 21 | `/login` with Supabase Auth UI | [ ] | |
| 22 | `/app` protected route with `/whoami` call | [ ] | |
| 23 | DNS, TLS and Vercel wiring | [ ] | |
| 24 | GitHub Actions CI workflow | [ ] | |
| 25 | `gitleaks` configuration | [ ] | |
| 26 | `README.md` with local-dev setup | [ ] | |
| 27 | `.env.example` completeness audit | [ ] | |
| 28 | Exit gate verification and Stage 2 handoff | [ ] | |

---

## Prompt 0 — Prerequisites (user actions, no coding agent involvement)

Before Prompt 1, verify all of the following are true. These are your actions, not the coding agent's.

1. Domain `afcfta.live` is owned and its DNS is manageable (Cloudflare account linked).
2. A **private** GitHub repository exists at `<your-org>/afcfta-live`. You have push access from your workstation.
3. A Vercel account exists (free tier). No project created yet.
4. A Render account exists (free tier). No service created yet.
5. A Supabase account exists (free tier). **Create the project now**, in the **EU Frankfurt** region (`eu-central-1`), named `afcfta-prod`. Record these from the Supabase dashboard:
   - Project URL (`https://<ref>.supabase.co`)
   - `anon` public key
   - `service_role` key (keep secret)
   - `JWT secret`
   - Database pooler URL (transaction mode, port 6543)
   - Database direct URL (session mode, port 5432)
   In the Supabase SQL editor, run `create extension if not exists vector;` to enable pgvector now (you will not use it until Stage 2, but provisioning it early avoids a Stage 2 diversion).
6. An Anthropic API account exists. Generate one API key. Keep it out of git.
7. Your workstation has: Python 3.12, Node.js 20 LTS, Docker Desktop, `gh` CLI authenticated, `git` authenticated.

You now have one live Supabase project, one empty GitHub repo, four account logins, and one domain. That is the complete set of external prerequisites for Stage 1.

**SaaS launch awareness (non-blocking for Stage 1, but start now):**

8. Read `saas_launch_gap_analysis.md` in full. You do not need to act on any of the 30 items during Stage 1, but you need to understand the gap between "the code works" and "this is a SaaS people pay for." In particular, note that 14 items block pilot recruitment and 6 of those are T0 legal/compliance items that require no code — they require documents you can begin drafting in parallel with Stage 1 execution.
9. If you plan to engage a lawyer for Terms of Service and Privacy Policy (gap items 0.1, 0.2), begin that process now. Legal review timelines often exceed the Stage 1 build timeline. The Supabase instance is EU Frankfurt, making GDPR compliance mandatory — your lawyer needs to know this.
10. Identify whether you will use Vercel Analytics, Umami, or both for product analytics (gap item 3.1). This choice affects cookie consent requirements (gap item 0.3). You do not implement either in Stage 1, but the choice informs the consent mechanism you will need before pilot launch.

---

## Prompt 1 — Monorepo bootstrap

```
Read source_of_truth_docs/architecture.md §3.1, §3.2, §4.1.
Read derivative_reference_docs/project-structure.md (whole file).
Read source_of_truth_docs/build-plan.md §3 M0 (In scope).
Read saas_gap_analysis/saas_launch_gap_analysis.md §Summary Checklist (table only).

Create the top-level monorepo structure for afcfta-live.

Work in the repository root.

Requirements:
1. Create two top-level directories: `app/` and `frontend/`. The FastAPI service lives at the repo root under `app/`; root-level `tests/`, `alembic/`, `scripts/`, and config files land in later prompts. Nothing else lives at the root except configuration, documentation, and CI.
2. Create `.gitignore` at the root that covers Python, Node, macOS, IDE, Docker, env files, build artifacts, and Supabase local state. Do not copy a generic template blindly — justify each category in a short inline comment block at the top of the file.
3. Create `.editorconfig` at the root: UTF-8, LF line endings, final newline, 2-space indent for JS/TS/JSON/YAML, 4-space indent for Python.
4. Create an empty `docs/` directory at the root with a placeholder `docs/README.md` that lists the six canonical documents: prd.md, data-strategy.md, architecture.md, build-plan.md, saas_launch_gap_analysis.md, and this handbook. Mark the handbook "Stage 1 in progress".
5. Create an empty `docs/legal/` directory with a placeholder `docs/legal/README.md` that lists the T0 legal documents required before pilot launch: Terms of Service, Privacy Policy, Cookie/Consent Notice, Data Processing Agreement template, Source Data Attribution page, and Acceptable Use Policy. Mark each as "Not yet drafted — required before pilot recruitment per saas_launch_gap_analysis.md §T0." This directory is the future home of legal document source files; no content is authored in Stage 1.
6. Create an empty `.github/` directory — the CI workflow lands later in Prompt 24.
7. Create a `BACKLOG.md` at the root with two sections:
   a. "Deferred from Stage 1" (empty for now — populated as prompts identify pull-forward temptations).
   b. "SaaS Launch Gap Items" — copy the 30-item summary checklist from `saas_launch_gap_analysis.md` §Summary Checklist verbatim, preserving the tier, blocks-launch, blocks-pilot, and status columns. Add a column "Target Milestone" populated as follows:
      - T0 items (0.1–0.6): `M13 exit criteria or M14`
      - T1 items (1.1–1.4): `Post-pilot (architecture decision now)`
      - T2 items (2.1–2.4): `M12 exit criteria`
      - T3 items (3.1–3.3): `Post-pilot backlog`
      - T4 items (4.1–4.3): `M13 or post-pilot`
      - T5 items (5.1–5.4): `Pre-Persona D onboarding`
      - T6 items (6.1–6.3): `M12 exit criteria`
      - T7 items (7.1–7.3): `Pre-pilot`

Do not create `app/api/`, `frontend/src/`, `tests/`, `alembic/`, or any source files yet — later prompts scaffold those with the right tooling.

When done, summarize:
- every file and directory created
- the exact `.gitignore` categories chosen and why
- the current `ls -la` output at the repo root
- the SaaS gap item count per target milestone
```

**You run:**

```bash
git init
git add -A
git status
git commit -m "chore: monorepo bootstrap (handbook stage 1, prompt 1)"
```

Confirm `git status` is clean and `.env` is not tracked.

---

## Prompt 2 — Backend package structure and `pyproject.toml`

```
Read source_of_truth_docs/architecture.md §4.1 (the repository layout block for `app/`).
Read derivative_reference_docs/FastAPI_layout.md §1 (repo structure) and §14 (main.py).
Read derivative_reference_docs/project-structure.md (What Each Area Contains).

Scaffold the backend Python package layout.

Work in the repository root.

Requirements:
1. Create the package tree exactly as specified in architecture.md §4.1, but only the directories — no source files yet. Include: `app/`, `app/api/`, `app/api/v1/`, `app/core/`, `app/db/`, `app/db/models/`, `app/schemas/`, `app/services/`, `app/repositories/`, `tests/`, `tests/unit/`, `tests/integration/`, `tests/fixtures/`, `tests/boundaries/`, `alembic/`, `alembic/versions/`, `scripts/`.
2. Each directory that is a Python package gets an empty `__init__.py`. The `alembic/` tree does not get `__init__.py` — Alembic manages its own structure.
3. Create `pyproject.toml` for Python 3.12 with the following dependencies and nothing else:
   - Runtime: fastapi, uvicorn[standard], sqlalchemy[asyncio], asyncpg, alembic, pydantic, pydantic-settings, python-jose[cryptography], httpx, python-json-logger
   - Dev (optional group): pytest, pytest-asyncio, pytest-cov, ruff, mypy, types-python-jose
   Pin no versions tighter than the minor; use `^` or `~` as appropriate for your package manager. If using `uv` or `poetry`, pick one and document the choice inline in a comment. Stage 1 never adds another dependency outside this list.
4. Configure `ruff` in `pyproject.toml`: target-version py312, line-length 100, extend-select E,F,I,UP,B,SIM.
5. Configure `mypy` in `pyproject.toml`: strict=true, python_version=3.12, no implicit Optional.
6. Configure `pytest` in `pyproject.toml`: testpaths=tests, asyncio_mode=auto, addopts includes `-q --strict-markers --cov=app --cov-report=term-missing`.
7. Do not create a backend-local README. The root `README.md` is authored later in this stage and is the only canonical setup document.

Do not import anything yet. Do not write any route handlers. The package must be importable but empty.

When done, summarize:
- every directory created
- the dependency list and the rationale for each
- the choice of package manager (uv vs poetry) and why
```

**You run:**

```bash
# Using uv (if chosen):
uv venv
source .venv/bin/activate
uv pip install -e ".[dev]"
python -c "import app"  # must succeed
```

Confirm `python -c "import app"` prints nothing and exits 0.

---

## Prompt 3 — Pydantic settings module

```
Read source_of_truth_docs/architecture.md §12.2 (Secrets) and §12.3 (Settings discipline).
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: `.env.example` complete; settings module reads from env via Pydantic).

Create the single source of truth for backend configuration.

Work in these files:
- app/core/config.py (new)
- .env.example (new)

Requirements:
1. `app/core/config.py` defines one `Settings` class using `pydantic_settings.BaseSettings`. It reads from env vars only — no defaults that mask missing secrets. Any variable that would be catastrophic if misconfigured (DB URL, JWT secret) has no default and raises on startup if missing.
2. Fields, in this order:
   - `ENVIRONMENT: Literal["local", "preview", "prod"]` — no default
   - `LOG_LEVEL: Literal["DEBUG", "INFO", "WARNING", "ERROR"]` — default "INFO"
   - `DATABASE_URL: str` — no default; pooler URL used by the app
   - `DATABASE_DIRECT_URL: str` — no default; direct URL used by Alembic only
   - `SUPABASE_URL: str` — no default
   - `SUPABASE_JWT_SECRET: str` — no default
   - `SUPABASE_SERVICE_ROLE_KEY: str` — no default
   - `ANTHROPIC_API_KEY: str | None` — default None; not yet used in Stage 1 but present for completeness
   - `ROUTER_MODEL: str` — default `claude-haiku-4-5-20251001`; model string for router intent classification and fact extraction
   - `QA_MODEL: str` — default `claude-sonnet-4-6`; model string for Q&A composition
   - `API_KEY_SALT: str` — no default; 32+ bytes; used later for partner API keys
   - `CORS_ALLOW_ORIGINS: list[str]` — default `["http://localhost:3000"]`; parsed from comma-separated env
3. A `model_config` uses `env_file=".env"` for local dev, case-sensitive, and forbids extras.
4. Expose a cached accessor: `@lru_cache def get_settings() -> Settings`.
5. `.env.example` contains every variable above, with placeholder values and an inline comment for each one describing what it is and where to get it. The file is safe to commit.
6. Add a ruff noqa comment policy: no `noqa` allowed in `config.py`.

Do not create `app/main.py` yet. Do not import settings from anywhere yet.

When done, summarize:
- the list of env vars with their source (Supabase dashboard vs generated vs chosen)
- the validation behavior when a required var is missing
- the exact content of .env.example
```

**You run:**

```bash
cp .env.example .env
# Fill in real Supabase values from Prompt 0 step 5
python -c "from app.core.config import get_settings; s = get_settings(); print(s.ENVIRONMENT, s.SUPABASE_URL[:30])"
```

Confirm the print statement shows `local` and your Supabase URL prefix.

---

## Prompt 4 — Structured JSON logging and `request_id` middleware

```
Read source_of_truth_docs/architecture.md §4.1 (app/core/logging.py) and §12.3.
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: Structured JSON logging with `request_id` correlation).
Read the python-json-logger usage docs if unfamiliar.

Add structured logging and request correlation.

Work in these files:
- app/core/logging.py (new)
- app/api/middleware/__init__.py (new)
- app/api/middleware/request_id.py (new)

Requirements:
1. `app/core/logging.py` defines `configure_logging(level: str) -> None` that:
   - Uses `python-json-logger.jsonlogger.JsonFormatter` with fields: `timestamp`, `level`, `logger`, `message`, `request_id`, `user_id`, `route`.
   - Installs on the root logger; removes any default handlers to avoid double output.
   - Emits UTC ISO-8601 timestamps.
   - Replaces uvicorn's access logger with the same JSON formatter.
2. `app/api/middleware/request_id.py` defines a Starlette/FastAPI middleware class `RequestIdMiddleware` that:
   - Reads an incoming `X-Request-Id` header if present; otherwise generates a `uuid4`.
   - Stores it in a `contextvars.ContextVar` called `request_id_ctx` exported from the same module.
   - Sets it on the response header `X-Request-Id`.
   - Makes it available to the logger via a filter that enriches every `LogRecord` with the current context value.
3. The log filter inserts `user_id` from another context var (declare it in the same module, default `None`) so that the auth dependency in Prompt 9 can populate it.
4. No route handlers yet. No `main.py` yet.

Do not log secrets. Do not log full request bodies. Do not log full response bodies.

When done, summarize:
- the JSON log record shape
- how request_id flows from middleware through logger
- the reserved context vars and their defaults
```

**You run:**

```bash
python -c "
from app.core.logging import configure_logging
import logging
configure_logging('INFO')
logging.getLogger('test').info('hello', extra={'route': '/x'})
"
```

Confirm the output is a single JSON line containing `"request_id": null` (context not set yet) and `"message": "hello"`.

---

## Prompt 5 — SQLAlchemy async session and declarative base

```
Read source_of_truth_docs/architecture.md §3.3 (Database — Supabase, connection notes about pgbouncer transaction mode and statement_cache_size=0).
Read derivative_reference_docs/FastAPI_layout.md (the app/db/ section).

Wire up the async database layer.

Work in these files:
- app/db/base.py (new)
- app/db/session.py (new)

Requirements:
1. `app/db/base.py` defines a single `Base = DeclarativeBase` class for SQLAlchemy 2.0 style models. It exposes `Base.metadata` with the naming convention:
   - `ix_%(column_0_label)s` for indexes
   - `uq_%(table_name)s_%(column_0_name)s` for unique constraints
   - `ck_%(table_name)s_%(constraint_name)s` for check constraints
   - `fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s` for foreign keys
   - `pk_%(table_name)s` for primary keys
   This is required for Alembic autogenerate to produce stable migration names.
2. `app/db/session.py` builds:
   - An `AsyncEngine` from `settings.DATABASE_URL`. Use `asyncpg` dialect. Pass `connect_args={"statement_cache_size": 0, "prepared_statement_cache_size": 0}` to work with Supabase pgbouncer transaction mode.
   - An `async_sessionmaker` with `expire_on_commit=False`.
   - A FastAPI dependency `get_session() -> AsyncGenerator[AsyncSession, None]` that yields a session and closes on exit. It must roll back on any exception before re-raising.
3. No models yet. Do not import from `app/db/models/` — that directory stays empty until Stage 2.
4. The engine must tolerate a missing database gracefully on module import (engine creation is lazy or wrapped). The first actual connection failure must raise a clear error, not a stack trace deep in asyncpg.

Do not add RLS policies. Do not add any Supabase-specific extensions here.

When done, summarize:
- the naming convention rationale (Alembic stability)
- why statement_cache_size=0 matters for Supabase pgbouncer
- the dependency's error-handling behavior
```

**You run:**

```bash
python -c "
import asyncio
from app.db.session import AsyncSessionLocal
async def main():
    async with AsyncSessionLocal() as s:
        r = await s.execute_scalar('select 1') if False else None
        print('session ok')
asyncio.run(main())
"
```

Confirm `session ok` prints. If the import fails because `AsyncSessionLocal` is named differently, have the agent reconcile.

---

## Prompt 6 — Alembic initialization and first migration

```
Read source_of_truth_docs/architecture.md §4.1 (alembic/ directory).
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: `alembic upgrade head` runs cleanly against a fresh DB).

Initialize Alembic and create the first migration containing only the `users` and `user_profiles` tables. Everything else is deferred to Stage 2 or later.

Work in these files:
- alembic.ini (new)
- alembic/env.py (new or edited from `alembic init` output)
- alembic/script.py.mako (as produced by `alembic init`)
- alembic/versions/<auto>_initial_users.py (new)
- app/db/models/user.py (new — minimal model)

Requirements:
1. Run `alembic init alembic` in the repository root. Commit the generated scaffolding after edits below.
2. `alembic.ini`: `sqlalchemy.url = ` left blank. The URL is injected from `env.py`, using `settings.DATABASE_DIRECT_URL` (not the pooler), because Alembic needs session mode and prepared statements.
3. `alembic/env.py`:
   - Imports `Base` from `app.db.base` and binds `target_metadata = Base.metadata`.
   - In both offline and online mode, pulls the URL from `get_settings().DATABASE_DIRECT_URL`.
   - Sets `compare_type=True` and `compare_server_default=True` on context configure.
   - Uses `include_schemas=False` for v0.1.
4. `app/db/models/user.py` defines:
   - `User(Base)` mapped to table `users`:
     - `id: Mapped[UUID]` primary key (default generated server-side via `gen_random_uuid()`)
     - `supabase_user_id: Mapped[UUID]` unique not-null (the auth.users id from Supabase)
     - `email: Mapped[str]` unique not-null, max 320
     - `created_at: Mapped[datetime]` server default `now()`
     - `updated_at: Mapped[datetime]` server default `now()`, auto-updated
   - `UserProfile(Base)` mapped to table `user_profiles`:
     - `user_id: Mapped[UUID]` primary key, FK to `users.id`, on delete cascade
     - `display_name: Mapped[str | None]` nullable, max 120
     - `persona: Mapped[str | None]` nullable — `'officer' | 'analyst' | 'exporter' | 'broker' | null`
     - `organization: Mapped[str | None]` nullable, max 200
     - `country: Mapped[str | None]` nullable — ISO-3 country code
     - `preferred_language: Mapped[str]` not null, default `'en'`
     - `default_corridor: Mapped[str | None]` nullable, 7 chars (e.g. "NGA-GHA"); no FK yet — corridor registry is Stage 2
     - `created_at`, `updated_at` as above
5. Generate the migration with `alembic revision --autogenerate -m "initial users and user_profiles"`. Review the generated migration; ensure it creates both tables and references `gen_random_uuid()` for the id defaults (Supabase has `pgcrypto` enabled by default, so the function is available).
6. Do not create any other tables. Do not enable pgvector in a migration — that was done manually in Prompt 0.

Do not rename `alembic/versions/<hash>_initial_users.py` after generation — Alembic's revision chain depends on the filename.

When done, summarize:
- the generated revision id
- the two tables and their columns
- why DATABASE_DIRECT_URL is used for Alembic, not DATABASE_URL
```

**You run:**

```bash
alembic upgrade head
# Verify in Supabase dashboard: tables `users` and `user_profiles` exist
alembic downgrade base
alembic upgrade head
```

Confirm `alembic upgrade head` is idempotent: running it twice in succession is a no-op the second time. Confirm the two tables show in the Supabase Table Editor.

---

## Prompt 7 — Supabase JWT validator

```
Read source_of_truth_docs/architecture.md §11.1 (User auth) and §11.3 (Authorization rules).
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: single stub endpoint `/api/v1/whoami` auth required).

Add the JWT validation path.

Work in these files:
- app/core/auth.py (new)
- app/core/exceptions.py (new)

Requirements:
1. `app/core/exceptions.py` defines a minimal exception hierarchy used across the backend:
   - `AISException(Exception)` base class with `code: str` and `http_status: int`
   - `AuthException(AISException)` default `http_status=401`, `code="auth_error"`
   - `ForbiddenException(AISException)` default `http_status=403`, `code="forbidden"`
   - `NotFoundException(AISException)` default `http_status=404`, `code="not_found"`
   - `ValidationException(AISException)` default `http_status=422`, `code="validation_error"`
   Each subclass accepts an optional `detail: str` argument used as the user-visible message.
2. `app/core/auth.py` defines:
   - A dataclass `AuthenticatedUser` with fields `supabase_user_id: UUID`, `email: str`, `raw_claims: dict`.
   - A function `decode_supabase_jwt(token: str) -> AuthenticatedUser` that:
     - Uses `python-jose` with HMAC (HS256) and the shared `SUPABASE_JWT_SECRET`. (Supabase's default is HS256; if your project uses RS256 + JWKS, the function must be adapted, but for v0.1 with the shared secret, HS256 is correct.)
     - Validates `aud == "authenticated"` and `exp` not expired.
     - Extracts `sub` as the Supabase user id and `email` from claims.
     - Raises `AuthException("invalid_token")` on any failure. Never leaks the underlying exception.
3. The function must not issue any network calls. The JWT secret is pre-shared via `SUPABASE_JWT_SECRET`; there is no JWKS fetch in v0.1.
4. Write a small docstring on `decode_supabase_jwt` explaining the algorithm choice and a link to the Supabase docs section.

Do not add FastAPI integration yet — that is Prompt 9.

When done, summarize:
- the exception hierarchy and each one's http_status
- the JWT algorithm and the validation checks performed
- the failure mode for expired, malformed, or wrong-audience tokens
```

**You run:**

```bash
python -c "
from app.core.auth import decode_supabase_jwt, AuthException
try:
    decode_supabase_jwt('not-a-jwt')
except AuthException as e:
    print('correctly rejected:', e)
"
```

Confirm the `correctly rejected` line prints. Do not manually craft a valid JWT here — the integration test in Prompt 11 uses the real Supabase flow.

---

## Prompt 8 — `GET /api/v1/health` endpoint

```
Read source_of_truth_docs/architecture.md §3.2 (Health checks: /api/v1/health liveness, public).
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: curl /api/v1/health returns 200).

Add the public health endpoint.

Work in these files:
- app/api/v1/health.py (new)
- app/api/router.py (new)

Requirements:
1. `app/api/v1/health.py` defines an APIRouter at prefix `/health` with two routes:
   - `GET /` → returns `{"status": "ok"}` immediately. Public; no dependencies. Liveness only — does not touch the database.
   - `GET /ready` → returns `{"status": "ok", "database": "ok"}` on success; returns HTTP 503 with `{"status": "degraded", "database": "unreachable"}` if a `SELECT 1` against the session fails. Readiness; public.
2. `app/api/router.py` defines the versioned `api_router = APIRouter(prefix="/api/v1")` and includes `health.router`. No other routers yet.
3. Both endpoints emit one structured log line at INFO level on success, at WARNING on readiness failure. Logs carry `route` in the extra payload.
4. Add an OpenAPI summary and a short description to each route — Stage 4 regenerates the public API docs from OpenAPI, so the metadata matters.

Do not add the auth-required route yet. Do not wire this into `main.py` yet — Prompt 10 does that.

When done, summarize:
- the two routes and their behavior contract
- the exact log lines emitted
- the OpenAPI summary text for each route
```

**You run:**

```bash
# No server running yet; this prompt's behavior is validated after Prompt 10.
python -c "from app.api.router import api_router; print([r.path for r in api_router.routes])"
```

Confirm the print output includes `/api/v1/health/` and `/api/v1/health/ready`.

---

## Prompt 9 — Auth dependency

```
Read source_of_truth_docs/architecture.md §11.1.
Read derivative_reference_docs/FastAPI_layout.md (api/deps.py section).

Add the FastAPI dependency that turns an Authorization header into an AuthenticatedUser.

Work in these files:
- app/api/deps.py (new)

Requirements:
1. `app/api/deps.py` exposes:
   - `get_current_user(request: Request) -> AuthenticatedUser` — a FastAPI dependency that:
     a. Reads the `Authorization` header.
     b. Requires a `Bearer ` prefix; otherwise raises `AuthException("missing_bearer")`.
     c. Delegates to `decode_supabase_jwt(token)` from Prompt 7.
     d. On success, populates the `user_id_ctx` context var from Prompt 4 with the Supabase user id so subsequent log lines are correlated.
     e. Returns the `AuthenticatedUser` for injection into route handlers.
   - `get_session` re-exported from `app.db.session` for convenience; handlers depend on `deps.get_session`, not the module directly.
2. The dependency never hits the database; JWT validation is pure crypto.
3. On `AuthException`, do not emit a full traceback to logs — log at WARNING with `reason` field set to the exception code.
4. Add a docstring clarifying that this dependency validates user JWTs only. Partner API keys (X-API-Key) are a separate dependency that arrives in Stage 4 / M8 and will not conflict.

Do not add rate limiting. Do not add RLS enforcement. Stage 1 ships the auth contract only.

When done, summarize:
- the dependency signature
- the exact failure modes and their log lines
- how the user_id context var is populated
```

**You run:**

```bash
python -c "from app.api.deps import get_current_user; print(get_current_user.__doc__[:120])"
```

Confirm the docstring prints. No integration yet.

---

## Prompt 10 — `GET /api/v1/whoami` endpoint and `main.py` wiring

```
Read source_of_truth_docs/architecture.md §11.1 (first-time login triggers creating users and user_profiles rows).
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: /api/v1/whoami auth required; Exit criteria: Login → /app → email displayed).
Read derivative_reference_docs/FastAPI_layout.md §14 (main.py).

Add the authenticated whoami endpoint and wire the full FastAPI app.

Work in these files:
- app/api/v1/whoami.py (new)
- app/repositories/users_repository.py (new — minimal)
- app/main.py (new)

Requirements:
1. `app/repositories/users_repository.py` exposes one coroutine:
   - `ensure_user(session, supabase_user_id, email) -> User` — selects by supabase_user_id; if not found, inserts a new `users` row and a matching empty `user_profiles` row in the same transaction; returns the `User` row. Idempotent.
   This is the "first-time login" sync called out in architecture.md §11.1.
2. `app/api/v1/whoami.py` defines:
   - `GET /whoami` (no trailing slash; FastAPI handles both) that depends on `get_current_user` and `get_session`.
   - On every request, calls `ensure_user(session, user.supabase_user_id, user.email)`. Commits once at the end.
   - Returns `{"email": str, "supabase_user_id": UUID, "display_name": str | None}`.
3. `app/main.py`:
   - Calls `configure_logging(settings.LOG_LEVEL)` at import.
   - Creates `app = FastAPI(title="AfCFTA Intelligence API", version="0.1.0")`.
   - Mounts `RequestIdMiddleware` first, then CORS middleware permitting `settings.CORS_ALLOW_ORIGINS` with `allow_credentials=True`, methods `GET, POST, PATCH, DELETE`, headers `Authorization, Content-Type, X-Request-Id`.
   - Registers an exception handler for `AISException` that returns a JSON body `{"error": {"code", "message"}}` with the exception's `http_status`.
   - Includes `api_router` from `app/api/router.py`.
   - Includes the `whoami` router inside `api_router` before `api_router` is registered on the app.
4. Add a single `scripts/dev.sh` (executable) that runs `uvicorn app.main:app --reload --port 8000`.

Do not add any other middleware. Do not add Sentry, Prometheus, or OpenTelemetry — those are Stage 5.

When done, summarize:
- the exact response shape of /whoami
- the middleware order and why request_id must come before CORS
- the three log lines a successful /whoami call produces (request_id, auth, handler)
```

**You run:**

```bash
chmod +x scripts/dev.sh
./scripts/dev.sh &
sleep 3
curl -s http://localhost:8000/api/v1/health/ | jq .
curl -s -w "\n%{http_code}\n" http://localhost:8000/api/v1/whoami
kill %1 || true
```

Confirm `/health/` returns `{"status": "ok"}` and `/whoami` returns HTTP 401 with a JSON body `{"error": {"code": "auth_error", "message": "..."}}`.

---

## Prompt 11 — Pytest setup and first unit tests

```
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: pytest -q passes locally with ≥ 5 unit tests).
Read docs/testing.md (for testing conventions).

Add the first five unit tests and the test infrastructure.

Work in these files:
- tests/conftest.py (new)
- tests/unit/test_config.py (new)
- tests/unit/test_logging.py (new)
- tests/unit/test_auth.py (new)
- tests/unit/test_request_id_middleware.py (new)
- tests/unit/test_users_repository.py (new)

Requirements:
1. `tests/conftest.py` provides:
   - A `monkeypatch_env` autouse fixture that loads a minimal synthetic `.env` for tests (fake Supabase URL, deterministic JWT secret, a throwaway DATABASE_URL pointing at a SQLite in-memory URL for this stage).
   - A `jwt_secret` fixture returning the synthetic secret so tests can sign a matching token.
   - Do NOT require the live Supabase project to run unit tests.
2. Each test file contains at least one test; together the files cover:
   - `test_config.py`: settings load, missing-required-var raises, extras forbidden.
   - `test_logging.py`: JSON log record shape, request_id appears when context is set, is null otherwise.
   - `test_auth.py`: decode_supabase_jwt accepts a hand-signed token with correct aud and email; rejects wrong aud; rejects expired; rejects malformed.
   - `test_request_id_middleware.py`: generated id on missing header; preserved on present header; response echoes the header.
   - `test_users_repository.py`: ensure_user inserts on first call, is idempotent on second call with the same supabase_user_id. Use a SQLite in-memory engine created per-test.
3. Tests run in parallel-safe fashion — no shared global state beyond `contextvars`.
4. `pytest -q` from the repository root must show exactly 5 or more passing tests.

Do not add integration tests yet — those require the live Supabase JWT secret and arrive in Stage 2.

When done, summarize:
- the five test files and what each asserts
- how the JWT test signs a synthetic token
- the test isolation strategy (SQLite in-memory per test)
```

**You run:**

```bash
pytest -q
```

Confirm at least 5 tests pass. No warnings about deprecation should be ignored — if any appear, the agent fixes them before marking the prompt done.

---

## Prompt 12 — Boundary test stub

```
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: Boundary test stub tests/boundaries/test_no_llm_in_deterministic.py exists and asserts trivially; real assertions added in M4).
Read source_of_truth_docs/prd.md §1.4 (determinism), §12.1 (LLM-free determinism path).

Add the boundary test stub that Stage 3 fills out. For Stage 1, it just needs to exist and pass.

Work in these files:
- tests/boundaries/conftest.py (new — empty, marker registration)
- tests/boundaries/test_no_llm_in_deterministic.py (new)

Requirements:
1. The file declares a pytest marker `boundary` and collects under `tests/boundaries/`.
2. The stub contains one test, `test_boundary_suite_exists`, with a single trivial assertion `assert True`.
3. A module-level docstring explains:
   - The purpose of the boundary tests: to assert that no service module under `app/services/` that is part of the deterministic engine (to be identified in Stage 3) imports any LLM or external inference client at module scope.
   - That Stage 3 (milestone M4) replaces the trivial assertion with real import-graph assertions using `importlib` and AST walks.
4. The test passes on `pytest tests/boundaries -q`.
5. Add `boundary` to the `markers` section in `pyproject.toml` so running `pytest -m boundary` works without warnings.

Do not write the real import-graph check now. Stage 3 owns that work and must not be pre-empted here.

When done, summarize:
- the test marker registration
- the docstring explaining what Stage 3 adds
- the exact command that runs only this suite
```

**You run:**

```bash
pytest tests/boundaries -q
pytest -m boundary -q
```

Both commands must pass.

---

## Prompt 13 — Backend Dockerfile

```
Read source_of_truth_docs/architecture.md §3.2 (Backend — Render free tier; Container: Dockerfile-based Python 3.12 slim).
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: Dockerfile for backend, deploys to Render free).

Add the production Dockerfile.

Work in these files:
- Dockerfile (new)
- .dockerignore (new)

Requirements:
1. Multi-stage build:
   - Stage `builder`: `python:3.12-slim`. Install build deps (gcc, libpq-dev). Copy `pyproject.toml` and the chosen lockfile only. Install runtime deps into a virtualenv at `/opt/venv`. Do NOT install `--dev` dependencies.
   - Stage `runtime`: `python:3.12-slim`. Create a non-root user `app`. Copy `/opt/venv` from `builder`. Copy the `app/` package and the `alembic/` directory. Set `PATH=/opt/venv/bin:$PATH`. `USER app`. `EXPOSE 8000`.
2. Entrypoint: `sh -c "alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000} --workers ${UVICORN_WORKERS:-1}"`. Workers default to 1 — Stage 5 / M12 revisits worker count once a Redis rate limiter is in place.
3. `.dockerignore` excludes: `.git`, `.venv`, `.env`, `.env.*`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `tests/`, `docs/`, `*.md`.
4. Container must build with no network access to PyPI after the `pip install` step (buildkit caches).
5. The final image size should be < 300 MB. If the agent reports a larger size, it identifies what's bloating and proposes a fix in the summary rather than silently accepting it.

Do not pre-fetch any Supabase artifacts. Do not bake any secrets into the image — all configuration is via env vars injected by Render.

When done, summarize:
- the two-stage structure and why the runtime stage is slim
- the entrypoint and why alembic runs at boot
- the final image size
```

**You run:**

```bash
docker build -t afcfta-api:stage1 .
docker images afcfta-api:stage1
# Smoke test locally (not against prod DB; uses your .env)
docker run --rm -p 8000:8000 --env-file .env afcfta-api:stage1 &
sleep 8
curl -s http://localhost:8000/api/v1/health/ | jq .
kill %1 || true
```

Confirm `/health/` returns `{"status": "ok"}` from inside the container.

---

## Prompt 14 — `docker-compose.dev.yml` for local dev

```
Read source_of_truth_docs/architecture.md §12.1 (local env).

Add a local development compose file that brings up the backend only. Frontend runs on the host via `pnpm dev` — it does not need to be containerized for v0.1.

Work in these files:
- docker-compose.dev.yml (new, at repo root)

Requirements:
1. One service `api`:
   - Builds from `.`.
   - Mounts `./app` into `/app/app` read-only, and `./alembic` into `/app/alembic` read-only, so `--reload` picks up changes.
   - Env file: `./.env`.
   - Ports: `8000:8000`.
   - `command: uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`.
   - No database service — local dev targets the live Supabase dev schema via `DATABASE_URL`.
2. Do not add Redis. Stage 5 / M12 adds Redis when the rate limiter arrives.
3. Do not add an nginx or traefik proxy.
4. The file at the repo root is named `docker-compose.dev.yml` (not `docker-compose.yml`) to avoid being picked up by default in production contexts.

When done, summarize:
- the single service and its mounts
- the explicit choice not to containerize the frontend
- the command to bring it up
```

**You run:**

```bash
docker compose -f docker-compose.dev.yml up --build -d
sleep 5
curl -s http://localhost:8000/api/v1/health/ | jq .
docker compose -f docker-compose.dev.yml down
```

Confirm the health endpoint responds.

---

## Prompt 15 — `render.yaml` for Render deploy

```
Read source_of_truth_docs/architecture.md §3.2 (Backend — Render free tier; env vars list).
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: deploys to Render free; DNS: api.afcfta.live → Render).

Add the Render infrastructure-as-code file.

Work in these files:
- render.yaml (new, at repo root)

Requirements:
1. One service block:
   - `type: web`
   - `name: afcfta-api`
   - `env: docker`
   - `dockerfilePath: ./Dockerfile`
   - `dockerContext: .`
   - `plan: free`
   - `region: frankfurt`
   - `healthCheckPath: /api/v1/health/`
   - `autoDeploy: true` on push to `main`.
2. `envVars` block lists every variable the app needs — `ENVIRONMENT=prod`, `LOG_LEVEL=INFO`, and sync-only placeholders (`sync: false`) for every secret: `DATABASE_URL`, `DATABASE_DIRECT_URL`, `SUPABASE_URL`, `SUPABASE_JWT_SECRET`, `SUPABASE_SERVICE_ROLE_KEY`, `ANTHROPIC_API_KEY`, `API_KEY_SALT`, `CORS_ALLOW_ORIGINS`.
3. Add a top-of-file comment block describing the post-deploy manual steps: add custom domain `api.afcfta.live`, configure Cloudflare CNAME, verify TLS issuance.
4. Do not enable `numInstances > 1` — the free plan is single-instance and the app is not horizontally safe until Redis is in place (Stage 5).

Do not commit any real secret values. `sync: false` means Render will prompt on first deploy.

When done, summarize:
- the service config
- the full env var list and which are sync:false
- the post-deploy manual steps
```

**You run:**

```bash
# Manual actions — the coding agent does not run these:
# 1. Commit and push to main
# 2. In Render dashboard: New → Blueprint → pick this repo → deploy
# 3. Fill the sync:false env vars with real values from your .env (do not paste into git)
# 4. Wait for green deploy
# 5. curl https://<your-render-subdomain>.onrender.com/api/v1/health/
# 6. In Render: Settings → Custom Domain → add api.afcfta.live → copy CNAME target
# 7. In Cloudflare: DNS → add CNAME api → <render-target> → proxy OFF for first TLS issuance
# 8. Wait for TLS cert to issue; then turn proxy ON if desired
curl -s https://api.afcfta.live/api/v1/health/ | jq .
```

Confirm the final `curl` returns `{"status": "ok"}` from the production URL.

---

## Prompt 16 — Next.js 15 App Router scaffold

```
Read source_of_truth_docs/architecture.md §10.1 (Tech stack) and §10.2 (Page structure).
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: Initialize Next.js 15 App Router project with Tailwind + shadcn/ui scaffold).

Scaffold the frontend.

Work in the `frontend/` directory.

Requirements:
1. Run `pnpm create next-app@latest` (or `npx create-next-app@latest` if pnpm is not available), answering:
   - TypeScript: Yes
   - ESLint: Yes
   - Tailwind CSS: Yes
   - `src/` directory: Yes
   - App Router: Yes
   - Turbopack: Yes (default for Next 15)
   - import alias: `@/*`
2. Immediately after scaffold, edit `tsconfig.json` to set `"strict": true` if not already set, and add `"noUncheckedIndexedAccess": true`.
3. Delete the auto-generated home page content in `src/app/page.tsx` and replace it with a minimal `<main><h1>afcfta.live</h1></main>` placeholder — Prompt 20 replaces this with the proper landing placeholder, but leaving the default Next.js demo page around between prompts is unacceptable.
4. Add these exact dependencies and nothing else:
   - `@supabase/ssr`, `@supabase/supabase-js`
   - `@radix-ui/react-slot`, `class-variance-authority`, `clsx`, `tailwind-merge`, `lucide-react`
   - Dev: `@types/node` (should already be there), no others.
5. Add `.nvmrc` pinning Node 20 LTS.
6. `frontend/README.md`: 5-line pointer — "cd frontend && pnpm install && cp .env.local.example .env.local && pnpm dev".
7. `frontend/.env.local.example` with the frontend-visible vars: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and the server-only `BACKEND_API_URL` (default `http://localhost:8000`).

Do not run `pnpm add shadcn-ui` yet. Do not create `components/` yet.

When done, summarize:
- the exact scaffolding answers given
- the package.json final dependency list
- the .env.local.example content
```

**You run:**

```bash
cd frontend
pnpm install
cp .env.local.example .env.local
# Fill NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY from Prompt 0 step 5
pnpm dev &
sleep 5
curl -s http://localhost:3000 | head -20
kill %1 || true
```

Confirm the page loads and contains `afcfta.live`.

---

## Prompt 17 — Tailwind and shadcn/ui setup

```
Read source_of_truth_docs/architecture.md §10.1 (styling choices).
Read source_of_truth_docs/architecture.md §10.3 (component library list — informational only; Stage 1 ships zero components beyond primitives).

Add shadcn/ui primitives. No chat components yet.

Work in `frontend/`.

Requirements:
1. Run `pnpm dlx shadcn@latest init` with these answers:
   - Style: Default
   - Base color: Slate
   - CSS variables: Yes
2. Add exactly these shadcn primitives via `pnpm dlx shadcn@latest add`:
   - `button`
   - `card`
   - `input`
   - `label`
3. Verify the `components/ui/` folder now contains those four files and that `src/app/globals.css` has shadcn variables injected.
4. Do not add `toast`, `dialog`, `sheet`, `dropdown-menu` — those land in Stage 4 when they are first used.
5. Update `src/app/layout.tsx` to use the default shadcn font (Inter) and apply `className="min-h-screen bg-background text-foreground"` on the body.

Do not build any components. Do not change the typography scale. Brand theming is Stage 5.

When done, summarize:
- the four primitives added
- the verified file list under components/ui/
- a confirmation that globals.css was updated
```

**You run:**

```bash
cd frontend
pnpm dev &
sleep 5
curl -s http://localhost:3000 | head -10
kill %1 || true
```

Confirm the page still loads.

---

## Prompt 18 — Supabase SSR client helpers

```
Read source_of_truth_docs/architecture.md §11.1 (Supabase Auth SSR cookie patterns).
Read the `@supabase/ssr` official cookbook for App Router (the agent should search docs if uncertain — use the most recent stable example).

Add the Supabase auth helpers isolated in one place.

Work in these files:
- frontend/src/lib/supabase/server.ts (new)
- frontend/src/lib/supabase/client.ts (new)
- frontend/src/lib/supabase/middleware.ts (new)

Requirements:
1. `server.ts` exports `createClient()` that builds a Supabase client using `createServerClient` from `@supabase/ssr`, reading cookies via `cookies()` from `next/headers`. Get/set/remove cookie handlers must be correctly wired so refresh tokens round-trip.
2. `client.ts` exports `createClient()` that builds a browser client using `createBrowserClient` — used only in Client Components that need to subscribe to auth changes.
3. `middleware.ts` exports `updateSession(request)` that refreshes the session cookie on every request; it is called from the root Next.js `middleware.ts` (create that too, at `frontend/middleware.ts`) which matches all paths except `/_next/*` and static assets.
4. All three files sit under `src/lib/supabase/` and are the ONLY place that constructs Supabase clients in the entire frontend. A comment at the top of each file says so explicitly.
5. Type the `Database` generic as `any` for now — Stage 4 replaces it with a generated type once real tables are in use.

Do not add any business logic here. Do not handle errors beyond what Supabase itself emits.

When done, summarize:
- the three files and their responsibilities
- the exact matcher pattern in middleware.ts
- a confirmation that no other frontend file constructs a Supabase client
```

**You run:**

```bash
cd frontend
pnpm dev &
sleep 5
curl -s http://localhost:3000 | head -5
kill %1 || true
```

Confirm the server still starts with no errors in the console about missing Supabase env vars.

---

## Prompt 19 — Server-side API proxy route

```
Read source_of_truth_docs/architecture.md §3.1 (Vercel env var: BACKEND_API_URL; proxy routes).
Read source_of_truth_docs/architecture.md §10.2 (api/v1/[...path]/route.ts forwards to FastAPI with Bearer token).

Add the server-only proxy that forwards authenticated requests to the FastAPI backend.

Work in these files:
- frontend/src/app/api/v1/[...path]/route.ts (new)

Requirements:
1. The route handler supports GET, POST, PATCH, DELETE. For each method:
   a. Get the Supabase session via `createClient()` from `src/lib/supabase/server.ts`.
   b. If no session, return 401 with `{"error": {"code": "auth_required", "message": "Sign in to continue"}}`. Never reveal whether the upstream would have accepted.
   c. Extract the user's `access_token` from the session.
   d. Build the upstream URL as `${process.env.BACKEND_API_URL}/api/v1/${params.path.join('/')}${request.nextUrl.search}`.
   e. Forward the request body verbatim for non-GET methods.
   f. Set headers: `Authorization: Bearer <access_token>`, `Content-Type: application/json` (unless the incoming request was multipart, in which case passthrough), `X-Request-Id: <incoming or generated>`.
   g. Use `fetch` with `cache: 'no-store'`.
   h. Return the upstream response body with its status code. Do not rewrite the body.
2. The route must never forward cookies, must never forward the `Host` header, and must never forward Supabase session information beyond the access token.
3. The route must never log the Authorization header or access token.
4. Add a 15-second timeout on the upstream fetch. On timeout, return 504 with a structured error.

Do not add retries. Do not add a circuit breaker. Stage 5 owns resilience.

When done, summarize:
- the exact header transformation
- the error surface (401, 504, passthrough)
- a confirmation that tokens are never logged
```

**You run:**

```bash
cd frontend
pnpm dev &
sleep 5
# Without auth:
curl -s -w "\n%{http_code}\n" http://localhost:3000/api/v1/health/
# Should return 401 from the proxy (proxy requires auth), NOT the 200 from the underlying /health
kill %1 || true
```

Confirm: the proxy returns 401 even though `/health/` on the FastAPI side is public. The proxy is an auth wall for browser-initiated traffic; public endpoints are accessed only by direct curl or by backend-to-backend callers — never by browsers via this proxy.

---

## Prompt 20 — `/` landing placeholder

```
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: curl https://afcfta.live returns the landing placeholder).
Read source_of_truth_docs/build-plan.md §3 M13 (landing page is polished in Stage 5 — DO NOT polish it here).
Read saas_gap_analysis/saas_launch_gap_analysis.md §T0 (legal pages that need routes).

Build the minimal landing placeholder with legal page stubs.

Work in these files:
- frontend/src/app/page.tsx (replace the Prompt 16 stub)
- frontend/src/app/terms/page.tsx (new)
- frontend/src/app/privacy/page.tsx (new)
- frontend/src/app/sources/page.tsx (new)
- frontend/src/app/acceptable-use/page.tsx (new)

Requirements:
1. Server Component. No client-side JS unless strictly needed.
2. Shows:
   - The text "afcfta.live" as an h1.
   - A one-sentence tagline: "Deterministic decision-support for African trade compliance."
   - A `Sign in` button (shadcn Button) linking to `/login`.
   - A footer section with two lines:
     - "v0.1 — in build". Stage 5 replaces this.
     - A row of text links: Terms · Privacy · Sources · Acceptable Use. These link to `/terms`, `/privacy`, `/sources`, `/acceptable-use` respectively.
3. Style with Tailwind utility classes only. No custom CSS files. Center everything. Use the shadcn Slate palette already in place. Footer links should be small, muted text (e.g. `text-sm text-muted-foreground`).
4. No animations, no gradients, no hero images. This is a placeholder, not a marketing page.
5. Add `export const metadata = { title: "afcfta.live", description: "Deterministic decision-support for African trade compliance." }`.
6. Each of the four legal stub pages (`/terms`, `/privacy`, `/sources`, `/acceptable-use`) is a Server Component with:
   - An h1 matching the page title (e.g. "Terms of Service").
   - A single paragraph: "This page is under preparation. Content will be published before pilot launch."
   - A link back to `/`.
   - Appropriate `metadata` exports.
   These are pure placeholders. The gap analysis (items 0.1, 0.2, 0.5, 0.6) requires the content to exist before pilot recruitment; the routes need to exist now so the shell is complete.

Do not fetch any data. Do not import any Supabase client here. Do not author legal content — that is a non-goal for Stage 1.

When done, summarize:
- the DOM tree for the landing page
- the Tailwind classes used on each element
- the metadata object
- the four legal stub routes and their content
```

**You run:**

```bash
cd frontend
pnpm dev &
sleep 5
curl -s http://localhost:3000 | grep -i "afcfta"
# Verify legal stub routes exist:
curl -s http://localhost:3000/terms | grep -i "Terms of Service"
curl -s http://localhost:3000/privacy | grep -i "Privacy"
curl -s http://localhost:3000/sources | grep -i "Sources"
curl -s http://localhost:3000/acceptable-use | grep -i "Acceptable Use"
# Verify footer links exist on landing page:
curl -s http://localhost:3000 | grep -i "terms"
kill %1 || true
```

Confirm the response body contains `afcfta.live` and the tagline, and that all four legal stub routes return their placeholder content.

---

## Prompt 21 — `/login` with Supabase Auth UI

```
Read source_of_truth_docs/architecture.md §11.1 (Email + OAuth magic-link via Supabase Auth).
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: Login → /app → user email displayed flow works in production).

Build the login page.

Work in these files:
- frontend/src/app/login/page.tsx (new)
- frontend/src/app/login/login-form.tsx (new, Client Component)
- frontend/src/app/auth/callback/route.ts (new)

Requirements:
1. `login/page.tsx` is a Server Component; it renders a heading "Sign in" and embeds `<LoginForm />`.
2. `login/login-form.tsx` is a Client Component that:
   - Uses `createClient()` from `src/lib/supabase/client.ts`.
   - Renders an email input and a submit button.
   - On submit, calls `supabase.auth.signInWithOtp({ email, options: { emailRedirectTo: '<origin>/auth/callback' }})`.
   - Shows "Check your email for a magic link." on success.
   - Shows the Supabase error message verbatim on failure.
3. `/auth/callback/route.ts`:
   - GET handler.
   - Reads `code` from query string.
   - Exchanges code for session via `supabase.auth.exchangeCodeForSession(code)`.
   - On success, redirects to `/app`.
   - On failure, redirects to `/login?error=<urlencoded-message>`.
4. Do not add OAuth providers yet. M9 / Stage 4 adds Google.
5. Do not add password-based login. Magic link is the only flow in v0.1.

Use shadcn Input, Label, Button only.

When done, summarize:
- the full auth flow sequence from email submit to /app redirect
- the failure branches
- the Supabase configuration needed (Email auth enabled, redirect URL allowlisted)
```

**You run:**

```bash
cd frontend
pnpm dev &
sleep 5
curl -s http://localhost:3000/login | grep -i "sign in"
kill %1 || true

# Also: in the Supabase dashboard → Authentication → URL Configuration
# Add `http://localhost:3000/auth/callback` and `https://afcfta.live/auth/callback`
# to the Redirect URLs allowlist. Without this, the magic link will fail silently.
```

Confirm the login page renders. Confirm Supabase redirect URLs are allowlisted.

---

## Prompt 22 — `/app` protected route with `/whoami` call

```
Read source_of_truth_docs/architecture.md §10.2 (pages structure).
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: Login → /app → user email displayed flow works in production).

Build the authenticated landing page that proves the end-to-end path works.

Work in these files:
- frontend/src/app/app/page.tsx (new)
- frontend/src/app/app/layout.tsx (new)

Requirements:
1. `app/layout.tsx` is a Server Component that:
   - Uses `createClient()` from `src/lib/supabase/server.ts`.
   - If no session, redirects to `/login`.
   - Otherwise renders children inside a minimal shell — no sidebar, no chrome. Stage 4 adds the case sidebar here.
2. `app/page.tsx` is a Server Component that:
   - Fetches from `/api/v1/whoami` via absolute URL built from the request's origin (use `headers()` to read `x-forwarded-host` / `host`).
   - Renders the returned email inside an h2: "Signed in as {email}".
   - Renders a `<a href="#" onclick="...">Sign out</a> — wait, no: sign-out must be a Client Component snippet since it needs to call the Supabase client. Create a tiny `SignOutButton` Client Component in `frontend/src/components/SignOutButton.tsx` that calls `supabase.auth.signOut()` and navigates to `/`.
3. If the `/whoami` call returns non-200, render "Unable to load profile" with a button linking back to `/login`.
4. No other content on this page. No chat UI. No case sidebar. Stage 4 adds those.

When done, summarize:
- the auth gate in app/layout.tsx
- the data flow: session → whoami → rendered email
- the sign-out interaction
```

**You run:**

```bash
# Manual end-to-end test with the real Supabase project:
cd frontend
pnpm dev &
sleep 5
# Open browser to http://localhost:3000
# Click "Sign in" → submit your email → open magic link from inbox
# Land on /app → see your email
# Click Sign out → back to /
kill %1 || true
```

Confirm the full manual loop works locally against the real Supabase project.

---

## Prompt 23 — DNS, TLS and Vercel wiring

```
Read source_of_truth_docs/architecture.md §3.1 (Vercel project; domain mapped via Cloudflare DNS).
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: curl https://afcfta.live returns the landing placeholder; DNS: afcfta.live → Vercel; api.afcfta.live → Render).

Add Next.js config needed for production, and document the manual Vercel + Cloudflare steps. The coding agent writes config and docs; you click through dashboards.

Work in these files:
- frontend/next.config.mjs (edit)
- docs/dev/deploy.md (new)

Requirements:
1. `next.config.mjs` sets:
   - `reactStrictMode: true`
   - `output: 'standalone'` (optional for Vercel but required if you later mirror to another host)
   - `experimental.serverActions.allowedOrigins` including `afcfta.live` and `localhost:3000`.
   - No `rewrites` — the proxy route from Prompt 19 replaces the need for a config-level rewrite, and rewrites would silently bypass auth.
2. `docs/dev/deploy.md` documents the exact Vercel + Cloudflare setup:
   - Create Vercel project from the `frontend/` subdirectory of this monorepo. Root directory = `frontend`. Build command = `pnpm build`. Install command = `pnpm install`.
   - Environment variables (three): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `BACKEND_API_URL=https://api.afcfta.live`. The last one is server-only; do NOT prefix with NEXT_PUBLIC_.
   - Domain: add `afcfta.live` and `www.afcfta.live` in Vercel domain settings. Vercel gives you an A record target.
   - Cloudflare DNS:
     - `afcfta.live` → A record, Vercel's IP, proxy OFF during cert issuance, ON once cert shows valid.
     - `www.afcfta.live` → CNAME to `afcfta.live`.
     - `api.afcfta.live` → CNAME to the Render subdomain (already set up in Prompt 15).
   - Verify in this order: `dig afcfta.live`, `curl -I https://afcfta.live` shows TLS, `curl https://afcfta.live` returns the landing placeholder, `curl https://api.afcfta.live/api/v1/health/` returns `{"status":"ok"}`.

Do not add any Cloudflare Workers. Do not add Cloudflare caching rules beyond defaults.

When done, summarize:
- the next.config.mjs diff
- the full Cloudflare DNS record list (three records)
- the Vercel project root-directory setting (critical: frontend, not repo root)
```

**You run:**

```bash
# Manual actions:
# 1. Vercel dashboard: New Project → Import → select repo → Root Directory = frontend
# 2. Add the three env vars above; deploy
# 3. Add afcfta.live and www.afcfta.live as custom domains
# 4. Cloudflare: set the three DNS records per deploy.md
# 5. Wait for Vercel to report TLS issued
# 6. Verify:
curl -s https://afcfta.live | grep "afcfta.live"
curl -s https://api.afcfta.live/api/v1/health/ | jq .
# 7. Sign in on https://afcfta.live → land on /app → see your email
```

Confirm both curls succeed and the live sign-in flow works against production.

---

## Prompt 24 — GitHub Actions CI workflow

```
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: GitHub Actions CI: on push, runs lint + unit tests + builds Docker image).

Add the CI workflow.

Work in these files:
- .github/workflows/ci.yml (new)

Requirements:
1. Trigger on: push to any branch, pull_request to main.
2. Concurrency group per branch; cancel-in-progress true.
3. Three jobs:
   - `backend-lint`:
     - Python 3.12.
     - Install dev deps.
     - Run `ruff check app/ tests/` and `mypy app/`.
   - `backend-test`:
     - Python 3.12.
     - Install dev deps.
     - Export synthetic env for tests (matches tests/conftest.py in Prompt 11).
     - Run `pytest -q` from the repository root with coverage.
     - Upload `coverage.xml` as an artifact.
   - `frontend-build`:
     - Node 20 LTS.
     - `cd frontend && pnpm install --frozen-lockfile && pnpm lint && pnpm build`.
     - `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` come from GitHub secrets (set to the dev project values).
4. A fourth job `docker-build` depends on `backend-test`. It runs only on push to main:
   - Build `Dockerfile`, tag as `afcfta-api:ci-${{ github.sha }}`.
   - No push anywhere — Render pulls from the repo, not from a registry.
5. All jobs run on `ubuntu-latest`. No matrix.
6. No Slack, Discord, or email notifications. The GitHub UI is sufficient for Stage 1.

Do not add deploy jobs. Deploys are Vercel-on-push and Render-on-push; CI does not push.

When done, summarize:
- the four jobs and their triggers
- the GitHub secrets required
- the average expected runtime
```

**You run:**

```bash
# In GitHub repo settings → Secrets and variables → Actions, add:
#   NEXT_PUBLIC_SUPABASE_URL
#   NEXT_PUBLIC_SUPABASE_ANON_KEY
# (pointing at the dev Supabase project created in Prompt 0)

git add -A
git commit -m "ci: add github actions workflow (handbook stage 1, prompt 24)"
git push

# Watch the run in the Actions tab. All four jobs must be green on main.
```

Confirm all CI jobs are green on `main`.

---

## Prompt 25 — `gitleaks` configuration

```
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria: No secrets in git — verified by gitleaks or equivalent).

Add secret scanning.

Work in these files:
- .gitleaks.toml (new, at repo root)
- .github/workflows/ci.yml (edit — add a job)
- .pre-commit-config.yaml (new, at repo root)

Requirements:
1. `.gitleaks.toml` starts from the gitleaks default ruleset. Extend with two custom rules:
   - Supabase service role key: regex matching `sbp_v0_[a-zA-Z0-9_-]{20,}` (if Supabase's current key format differs, use the correct current prefix; the agent searches for the current format before writing the rule).
   - Anthropic API key: regex matching `sk-ant-[a-zA-Z0-9-]{32,}`.
2. Allowlist: `.env.example`, `*.md`, `docs/**`. Secrets in these paths are placeholders.
3. Add a new `secret-scan` CI job that runs `gitleaks detect --config .gitleaks.toml --redact`. It is blocking on all branches.
4. `.pre-commit-config.yaml` wires the `gitleaks/gitleaks` hook at the `pre-commit` stage so local commits also scan.
5. Document installation in `docs/dev/deploy.md`: `pre-commit install` after cloning.

If gitleaks flags any existing file, the agent reports the finding and stops — it never rewrites history silently.

When done, summarize:
- the custom rules added and how they were validated
- the allowlist entries
- the pre-commit hook setup
```

**You run:**

```bash
pre-commit install
gitleaks detect --config .gitleaks.toml --redact

git add -A
git commit -m "security: add gitleaks config and pre-commit hook (handbook stage 1, prompt 25)"
git push
```

Confirm gitleaks reports no findings and CI passes the new `secret-scan` job.

---

## Prompt 26 — `README.md` with local-dev setup

```
Read source_of_truth_docs/build-plan.md §3 M0 (In scope: README with local-dev setup instructions).

Write the root README.

Work in these files:
- README.md (new or replace existing placeholder, at repo root)

Requirements:
1. Sections in this order:
   - Project name and one-sentence description.
   - Status badge row: CI status, license (choose `All rights reserved` for v0.1 pre-pilot — Stage 5 revisits once open-sourcing decisions are made).
   - `What this is` — 3–5 lines pointing to `source_of_truth_docs/prd.md`.
   - `Documentation index` — a table linking to the canonical docs: prd, data-strategy, architecture, build-plan, handbook. Mark handbook as "Stage 1 (current) · Stages 2–5 TBD".
   - `Local development` — prerequisites, then exact commands:
     - Backend: `uv venv && source .venv/bin/activate && uv pip install -e ".[dev]" && cp .env.example .env && <fill .env> && alembic upgrade head && ./scripts/dev.sh`
     - Frontend: `cd frontend && pnpm install && cp .env.local.example .env.local && <fill .env.local> && pnpm dev`
     - Full stack via compose: `docker compose -f docker-compose.dev.yml up`
   - `Testing` — `pytest -q`
   - `Deployment` — link to `source_of_truth_docs/build-plan.md` until `docs/dev/production_runbook.md` exists.
   - `Contributing` — "See AGENTS.md" (even if AGENTS.md arrives later in Stage 2).
2. No screenshots. No marketing copy. This is a dev-facing README.
3. No secrets, no URLs that include keys.

When done, summarize:
- the final section list
- a confirmation that both local-dev command sequences were verified manually
```

**You run:**

```bash
# Test the README by following it on a freshly cloned checkout:
mkdir /tmp/afcfta-smoke && cd /tmp/afcfta-smoke
git clone <your-repo-url> .
# Follow README backend steps exactly; ensure each command works
# Follow README frontend steps exactly; ensure each command works
cd -
```

Confirm a cold-clone developer could get the stack running using only the README.

---

## Prompt 27 — `.env.example` completeness audit

```
Read every file in app/ and every file in frontend/src/ that uses process.env or os.getenv.

Audit env vars for completeness.

Work in these files:
- .env.example (edit)
- frontend/.env.local.example (edit)

Requirements:
1. Grep the `app/` codebase for every `os.getenv`, `settings.`, or `getenv` reference. Ensure every referenced env var appears in `.env.example` with a placeholder, a comment describing what it is, and where to get it.
2. Grep the frontend codebase for every `process.env.*` reference. Ensure every referenced env var appears in `frontend/.env.local.example` with the same level of documentation.
3. Ensure no env var is present in `.env.example` / `.env.local.example` that is not actually used anywhere. Dead env vars invite drift.
4. Group env vars with section comments: `# --- Supabase ---`, `# --- Database ---`, `# --- Backend API ---`, etc.
5. Add a top-of-file comment to each example file: "Copy to .env / .env.local and fill in real values. Never commit the real file."

When done, summarize:
- a full env var inventory table: name, file, who reads it, source
- any vars removed as dead
- any vars added from code that weren't previously documented
```

**You run:**

```bash
# Backend:
grep -rn "getenv\|settings\." app/ | grep -v ".pyc" > /tmp/backend-env.txt
wc -l /tmp/backend-env.txt

# Frontend:
cd frontend
grep -rn "process\.env\." src/ > /tmp/frontend-env.txt
wc -l /tmp/frontend-env.txt

# Manually cross-check /tmp/*-env.txt against the two .env.example files.
```

Confirm every variable referenced in code is documented in the example file.

---

## Prompt 28 — Exit gate verification and Stage 2 handoff

```
Read source_of_truth_docs/build-plan.md §3 M0 (Exit criteria — all 8 bullets).
Read saas_gap_analysis/saas_launch_gap_analysis.md §Summary Checklist (for handoff note).

Run the Stage 1 exit gate and write the handoff note.

Work in these files:
- docs/handbook.md (new, or edit if partial)

Requirements:
1. Perform every exit-criteria check from build-plan.md §3 M0 Exit criteria. For each, record the command run and the observed result. The checks are:
   - `curl https://api.afcfta.live/api/v1/health/` returns 200 with `{"status": "ok"}`.
   - `curl https://afcfta.live` returns the landing placeholder.
   - Login → /app → user email displayed flow works in production.
   - CI green on `main`.
   - `pytest -q` passes locally with ≥ 5 unit tests including the boundary test stub.
   - `alembic upgrade head` runs cleanly against a fresh DB.
   - Logs in Render show structured JSON with `request_id`.
   - No secrets in git (gitleaks detect clean).
2. Perform the Stage 1 SaaS readiness spot-checks (non-blocking — record status only):
   - `curl https://afcfta.live/terms` returns the placeholder page.
   - `curl https://afcfta.live/privacy` returns the placeholder page.
   - `curl https://afcfta.live/sources` returns the placeholder page.
   - `curl https://afcfta.live/acceptable-use` returns the placeholder page.
   - `BACKLOG.md` contains the 30-item SaaS gap checklist with target milestones.
   - `docs/legal/README.md` exists and lists the six T0 legal documents.
3. Produce a short `docs/handbook.md` Stage 1 completion summary with:
   - A `Stage 1 — Complete` header and the UTC completion timestamp.
   - The exit-criteria verification table.
   - A "Deferred to Stage 2" list — anything the agent wanted to pull forward but did not.
   - A "Do not change without re-running Stage 1" contract list: the `/api/v1/health/` shape, the `/api/v1/whoami` shape, the request_id middleware, the Supabase JWT HS256 choice, the Dockerfile entrypoint, the Cloudflare DNS triple.
   - A "SaaS Launch Readiness — Stage 1 Baseline" section that records:
     - Legal placeholder routes: deployed (yes/no for each of the four).
     - `docs/legal/` directory: exists with README listing T0 items.
     - `BACKLOG.md` SaaS gap checklist: seeded with 30 items and target milestones.
     - Parallel workstream status: note whether legal drafting (ToS, Privacy Policy) has been initiated outside the codebase.
     - A reminder: "14 of 30 SaaS gap items block pilot recruitment. T0 legal items (6) and T2 ops items (4) are on the critical path to pilot. Begin legal drafting and incident response planning in parallel with Stage 2 execution."
4. The file ends with the single line: `Next: Stage 2 — Data substrate (milestones M1, M2, M3). See stage-2 handbook.`
5. Do not start any Stage 2 work. Do not create M1 / M2 / M3 prompts.

When done, summarize:
- the exit-criteria results (pass/fail for each)
- the SaaS readiness spot-check results
- the deferred items
- the frozen contracts
```

**You run:**

```bash
# Stage 1 exit gate — run these in order, from a clean checkout:

# 1. Backend health on prod
curl -sf https://api.afcfta.live/api/v1/health/ | jq -e '.status == "ok"'

# 2. Frontend landing on prod
curl -sf https://afcfta.live | grep -q "afcfta.live"

# 3. CI status
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion' | grep -q "success"

# 4. Local tests
pytest -q

# 5. Alembic round-trip on the dev DB
alembic downgrade base && alembic upgrade head

# 6. Logs (manual check in Render dashboard — JSON format, request_id present)

# 7. Secret scan
gitleaks detect --config .gitleaks.toml --redact

# 8. Manual end-to-end: browser to https://afcfta.live → sign in → /app shows email

# 9. SaaS readiness spot-checks (non-blocking):
curl -sf https://afcfta.live/terms | grep -qi "terms"
curl -sf https://afcfta.live/privacy | grep -qi "privacy"
curl -sf https://afcfta.live/sources | grep -qi "sources"
curl -sf https://afcfta.live/acceptable-use | grep -qi "acceptable"
test -f docs/legal/README.md && echo "docs/legal/README.md exists"
grep -q "SaaS Launch Gap" BACKLOG.md && echo "BACKLOG.md seeded with SaaS gap items"

# If every core check (1-8) passes, commit the handbook update:
git add docs/handbook.md
git commit -m "docs: close handbook stage 1 (foundation)"
git push
```

If every core check (1–8) passes, **Stage 1 is complete**. The SaaS readiness spot-checks (9) are informational — they confirm that the groundwork for legal and operational items is in place, but they do not gate Stage 2 entry. Do not touch `app/services/`, `app/repositories/` (beyond `users_repository`), or `app/db/models/` (beyond `user`) until Stage 2.

---

## 6. Summary of what Stage 1 ships

By the end of Prompt 28, the following are live and reproducible:

- `https://afcfta.live` serves a minimal landing page with a Sign in link and footer links to legal placeholder pages.
- `https://afcfta.live/terms`, `/privacy`, `/sources`, `/acceptable-use` each serve a placeholder page indicating content is under preparation.
- `https://api.afcfta.live/api/v1/health/` returns `{"status": "ok"}`.
- `https://api.afcfta.live/api/v1/whoami` requires a Supabase-issued Bearer token and returns the caller's email.
- A signed-in user on `afcfta.live` lands on `/app` and sees their email rendered from a browser-proxy → FastAPI `/whoami` round trip.
- Every push to `main` runs lint, tests, Docker build, and secret scan in CI.
- Local developers can reproduce the stack with two commands (`pnpm dev`, `./scripts/dev.sh`) or one (`docker compose -f docker-compose.dev.yml up`).
- Every deployment path (Vercel, Render, Cloudflare DNS, Supabase Auth redirect URLs) is documented in `docs/dev/deploy.md`.
- No secrets are in git. Every env var is documented in a `.env.example` file.
- `docs/legal/README.md` lists the six T0 legal documents required before pilot recruitment with their drafting status.
- `BACKLOG.md` contains the full 30-item SaaS launch gap checklist with target milestones assigned per urgency tier.

The system has no business value yet. But every seam, every contract point, every hosting decision, and every auth path is proven. The SaaS operational groundwork — legal page routes, gap item tracking, and documentation scaffolding — ensures that the path from "code works" to "product people pay for" is visible and trackable from day one. Stage 2 can load the HS6 backbone, rule corpus, and tariff resolver on top of a shell that is known to work.

---

## 7. Frozen contracts after Stage 1

These cannot be changed in Stages 2–5 without re-running Stage 1 verification:

| Contract | Shape |
|---|---|
| `GET /api/v1/health/` | `{"status": "ok"}` 200; public |
| `GET /api/v1/health/ready` | `{"status": "ok", "database": "ok"}` 200 / `{"status": "degraded", "database": "unreachable"}` 503; public |
| `GET /api/v1/whoami` | `{"email": str, "supabase_user_id": UUID, "display_name": str | null}` 200; Bearer JWT required |
| Auth scheme | Supabase HS256 JWT via `Authorization: Bearer <token>` |
| Request correlation | `X-Request-Id` header, generated if missing, echoed in response |
| DNS | `afcfta.live` → Vercel; `api.afcfta.live` → Render; both TLS |
| Docker entrypoint | `alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port $PORT --workers $UVICORN_WORKERS` |
| Migration tool | Alembic using `DATABASE_DIRECT_URL` only |
| Frontend API proxy | `/api/v1/[...path]` forwards with Bearer token; returns 401 if unauthenticated |

---

## 8. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-15 | Initial approved draft. Companion to PRD, Data Strategy, Architecture, Build Plan. Covers M0 only. |
| v0.2 | 2026-04-16 | Integrated SaaS launch gap analysis. Added: `saas_launch_gap_analysis.md` as dependency; SaaS non-goals and groundwork awareness to §1; `docs/legal/` directory and BACKLOG seeding to Prompt 1; legal/compliance awareness to Prompt 0 prerequisites; legal placeholder routes (`/terms`, `/privacy`, `/sources`, `/acceptable-use`) to Prompt 20; SaaS readiness spot-checks and handoff note to Prompt 28; updated §6 summary. No change to prompt count, frozen contracts, or exit gate criteria. |

**Next document in sequence:** Stage 2 — Data substrate (milestones M1, M2, M3).
