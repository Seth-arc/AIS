# Project Structure Reference

**Version:** v0.1
**Status:** Derived from `architecture.md` v0.1
**Document date:** 2026-04-17
**Source of truth:** `architecture.md` — if any conflict exists, architecture.md wins.

---

## What This Document Is

A standalone guide to where every piece of the AIS codebase lives, what each area contains, and what rules govern it. This is the file you consult when you need to know "where does X go?" or "what lives in that directory?"

---

## Top-Level Repository Layout

```
afcfta-live/
├── app/                   # Python FastAPI application package
├── frontend/              # Next.js 15 application (the chat UI)
├── tests/                 # Backend test suites
├── alembic/               # Database migrations
├── scripts/               # Utility and operational scripts
├── docs/                  # Generated build docs and runbooks
├── .github/workflows/     # CI/CD pipeline definitions
├── Dockerfile             # Backend container image
├── pyproject.toml         # Python dependencies and tooling
├── .env.example           # Shared backend env contract
├── BACKLOG.md             # SaaS gap checklist and future work
└── README.md              # Local-dev setup instructions
```

---

## What Each Area Contains

### `app/` — The Application Package

The core Python package. Everything the server does lives here.

#### `app/api/` — HTTP Layer

Route handlers only. Each file maps to a URL namespace. Routes validate input, call services, and shape responses. **No business logic, no SQL, no direct DB access.**

- `api/deps.py` — FastAPI dependency injection (auth, db session, current user).
- `api/v1/health.py` — Liveness and readiness probes.
- `api/v1/chat.py` — `POST /chat/turn` (SSE streaming), thread listing, message loading.
- `api/v1/cases.py` — Case CRUD, document upload.
- `api/v1/facts.py` — Fact set management for a case.
- `api/v1/decisions.py` — Decision creation (partner API), replay, trace.
- `api/v1/rules.py` — PSR rule lookup.
- `api/v1/tariffs.py` — Tariff lookup.
- `api/v1/evidence.py` — Evidence requirements lookup.
- `api/v1/qa.py` — Direct Q&A (RAG) bypass of router.
- `api/v1/sources.py` — Source metadata and file access.
- `api/v1/auth.py` — JWT validation helpers, user sync.

#### `app/core/` — Locked Reference Files

Constants, configuration, and registries that the rest of the codebase depends on. These files are defined early and rarely change.

- `config.py` — Pydantic Settings loading env vars. Every configurable value lives here.
- `countries.py` — ISO-3 country registry, RTA membership mappings. The single source of truth for country codes.
- `enums.py` — All enums in one place: intent types, confidence classes, rate kinds, etc.
- `exceptions.py` — Custom exception types and FastAPI exception handlers.
- `fact_keys.py` — Canonical fact key registry. Every fact the engine accepts is listed here.
- `failure_codes.py` — Eligibility failure code registry. Every failure reason is a controlled vocabulary entry.
- `logging.py` — Structured JSON logging configuration.

#### `app/db/` — Database Layer

- `base.py` — SQLAlchemy declarative base class.
- `session.py` — Async session factory and context manager.
- `models/` — ORM models, one file per domain. Each file defines the SQLAlchemy model classes for its domain tables (e.g., `models/cases.py` defines `Case` and `CaseDocument`).

#### `app/schemas/` — Pydantic Models

Request and response schemas. All use `ConfigDict(from_attributes=True)`. Organized by domain to mirror `db/models/`.

#### `app/repositories/` — Data Access

One repository per model file. Repositories own all SQL and ORM use. **No business decisions.** A repository that decides what rule to apply is a bug.

Conventions:
- Every repository method is `async`.
- Every repository takes a `session: AsyncSession` parameter.
- Repositories return ORM model instances or raise domain-specific exceptions.
- `ON CONFLICT` patterns are used for idempotency where needed.

#### `app/services/deterministic/` — The Deterministic Engine

**ENFORCED BOUNDARY:** No LLM imports allowed. No network I/O. No randomness. No `datetime.now()` calls in evaluation logic (timestamps are passed in).

A test in `tests/boundaries/test_no_llm_in_deterministic.py` enforces this statically on every CI run.

Services in this directory:
- `eligibility_service.py` — Top-level orchestrator. Produces `EligibilityDecision`.
- `rule_resolution_service.py` — Resolves applicable PSR rules for an HS6 code.
- `expression_evaluator.py` — Evaluates pathway expression ASTs against a fact set. Pure function.
- `fact_normalization_service.py` — Validates and normalizes raw facts against the canonical registry.
- `general_origin_rules_service.py` — Applies cross-cutting fallback rules (cumulation, tolerance).
- `tariff_resolution_service.py` — Implements the three-tier tariff resolution algorithm.
- `evidence_service.py` — Looks up required evidence documents for a given rule type and corridor.
- `status_service.py` — Overlays rule/tariff/corridor status onto a decision.

#### `app/services/llm/` — LLM-Using Services

Services that call the Anthropic API. These may **not** make eligibility verdicts or do tariff math.

- `anthropic_client.py` — Wrapper around the Anthropic SDK with budget guards and retry logic.
- `composer_service.py` — Wraps structured deterministic outputs in natural language. Constrained to never contradict, invent, or omit card content.
- `router_service.py` — Classifies user intent, extracts facts, produces a dispatch plan.
- `qa_service.py` — RAG-based narrative Q&A. Retrieves chunks, composes cited answers.

#### `app/services/` (top-level) — Orchestration

- `chat_service.py` — Orchestrates a full chat turn: router → deterministic/LLM services → composer → SSE stream.
- `cases_service.py` — Case lifecycle CRUD.
- `audit_service.py` — Decision persistence and replay verification.

#### `app/services/ingestion/` — Data Pipeline

- `parsers/` — One parser per source document type (Appendix IV, WTO TDF, national schedules).
- `scrapers/` — One scraper per national customs source.
- `promoters/` — Staging-to-operational promotion logic.
- `validators/` — Validation rules for ingested data.

### `tests/` — Test Suite

- `unit/` — Unit tests. No external dependencies, no live DB.
- `integration/` — Integration tests. Require live Supabase/DB connection.
- `e2e/` — End-to-end tests. Full request lifecycle.
- `golden/` — Deterministic golden test set. YAML case fixtures replayed for byte-identical output.
- `boundaries/` — Boundary enforcement tests (e.g., no LLM imports in deterministic services).

### `alembic/` — Database Migrations

- `env.py` — Alembic environment configuration.
- `versions/` — Migration scripts, auto-generated or hand-written.

### `scripts/` — Utility Scripts

- `seed_data.py` — Seeds reference data (HS codes, countries, source registry).
- `salvage_legacy.py` — One-time migration from legacy data formats.

---

## Frontend Structure

The frontend is a Next.js 15 App Router application in `frontend/`:

```
frontend/
├── app/
│   ├── (marketing)/                 # public pages
│   │   ├── page.tsx                 # /  landing
│   │   ├── about/page.tsx
│   │   └── pilot/page.tsx           # pilot interest form
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── callback/route.ts
│   ├── (app)/                       # auth-required app shell
│   │   ├── layout.tsx               # case sidebar + main panel
│   │   ├── chat/page.tsx            # default chat view
│   │   ├── chat/[caseId]/page.tsx   # specific case
│   │   ├── cases/page.tsx
│   │   ├── cases/[caseId]/page.tsx  # case detail (facts, decisions, documents)
│   │   ├── decisions/[decisionId]/page.tsx
│   │   └── sources/[sourceId]/page.tsx
│   ├── (admin)/
│   │   ├── data-quality/page.tsx
│   │   └── audit/page.tsx
│   └── api/                         # server-only proxy routes
│       └── v1/[...path]/route.ts    # forwards to FastAPI with Bearer token
├── components/                      # shared React components
├── lib/                             # utility functions, API client, hooks
└── public/                          # static assets
```

**No business logic in frontend.** The frontend never computes eligibility, never resolves tariffs, never decides what documents are required. It renders what the API returns.

---

## Deterministic Engine Execution Order

The canonical 9-step order for `EligibilityService.evaluate()`:

1. **Normalize facts** — `FactNormalizationService.normalize(raw_facts)`. Validates against the canonical fact key registry.
2. **Resolve HS6 + rules** — `RuleResolutionService.resolve(hs6_code, hs_version)`. Returns applicable PSR rules in priority order. If HS6 not found, return early with `HS6_NOT_FOUND` failure.
3. **Resolve tariff** — `TariffResolutionService.resolve(...)`. Tariff result is needed up front but is not a blocker for eligibility evaluation (honest gaps principle).
4. **Try pathways in priority order** — For each rule, iterate its pathways by `priority_rank`. Evaluate each pathway's `expression_json` against the normalized fact set using `ExpressionEvaluator`. First pathway with `result=True` wins. Record every attempted pathway in `pathway_evaluations` for audit.
5. **Apply general rules** — `GeneralOriginRulesService.apply(decision_so_far, normalized_facts)`. If general rules (cumulation, tolerance) unblock a previously failed pathway, mark eligibility True.
6. **Status overlay** — `StatusService.overlay(decision)`. Adds `rule_status`, `tariff_status`, `corridor_status`.
7. **Compose evidence** — `EvidenceService.compose_for_decision(decision, general_rules_result)`. Sets `decision.evidence_required`.
8. **Compute confidence class** — Side-effect of `StatusService.overlay`, then finalize.
9. **Set legal basis** — Sorted, deduplicated list of `source_id` UUIDs collected from all consulted rules and pathways. Set `computation_ms` from elapsed wall time.

The entire `evaluate()` body runs inside `assert_hermetic()`. If a `HermeticBoundaryViolation` is raised, it propagates to the API route handler.

---

## Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-17 | Initial creation. Extracted from `architecture.md` v0.1 §4, §5, §10, §13. Created to resolve Issue 7 in `project_errata_and_resolutions.md`. |
| v0.2 | 2026-04-18 | Added composer_service.py to LLM services (Issue 15). Aligned with architecture.md v0.2. |
