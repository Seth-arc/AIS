# FastAPI Layout Reference

**Version:** v0.1
**Status:** Derived from `architecture.md` v0.1
**Document date:** 2026-04-17
**Source of truth:** `architecture.md` — if any conflict exists, architecture.md wins.

---

## §1 — Repository structure

The FastAPI service follows the canonical root-level layout from `source_of_truth_docs/architecture.md` §4.1.

```
afcfta-live/
├── app/
│   ├── __init__.py
│   ├── main.py                      # FastAPI app factory
│   ├── api/
│   │   ├── deps.py                  # FastAPI dependencies (auth, db session)
│   │   └── v1/
│   │       ├── auth.py              # JWT validation helpers
│   │       ├── cases.py             # /cases endpoints
│   │       ├── chat.py              # /chat/turn (the routed endpoint)
│   │       ├── decisions.py         # /decisions endpoints (replay)
│   │       ├── evidence.py          # /evidence lookup
│   │       ├── facts.py             # /cases/{id}/facts
│   │       ├── health.py            # health/readiness
│   │       ├── qa.py                # /qa/query (RAG, callable directly)
│   │       ├── rules.py             # /rules lookup
│   │       ├── sources.py           # /sources metadata
│   │       └── tariffs.py           # /tariffs lookup
│   ├── core/
│   │   ├── config.py                # env vars and settings
│   │   ├── countries.py             # ISO-3 country registry, RTA mappings
│   │   ├── enums.py                 # all enums in one place
│   │   ├── exceptions.py            # exception types + handlers
│   │   ├── fact_keys.py             # canonical fact key registry
│   │   ├── failure_codes.py         # eligibility failure code registry
│   │   └── logging.py               # structured JSON logging
│   ├── db/
│   │   ├── base.py                  # SQLAlchemy declarative base
│   │   ├── session.py               # async session management
│   │   └── models/                  # SQLAlchemy ORM models, one file per domain
│   │       ├── cases.py
│   │       ├── decisions.py
│   │       ├── evidence.py
│   │       ├── facts.py
│   │       ├── hs.py
│   │       ├── messages.py
│   │       ├── qa.py
│   │       ├── rules.py
│   │       ├── sources.py
│   │       ├── status.py
│   │       ├── tariffs.py
│   │       └── users.py
│   ├── repositories/                # one repository per model file
│   ├── schemas/                     # Pydantic request/response models
│   ├── services/
│   │   ├── deterministic/           # ENFORCED: no LLM imports allowed
│   │   │   ├── __init__.py
│   │   │   ├── eligibility_service.py
│   │   │   ├── evidence_service.py
│   │   │   ├── expression_evaluator.py
│   │   │   ├── fact_normalization_service.py
│   │   │   ├── general_origin_rules_service.py
│   │   │   ├── rule_resolution_service.py
│   │   │   ├── status_service.py
│   │   │   └── tariff_resolution_service.py
│   │   ├── llm/                     # LLM-using services live here
│   │   │   ├── __init__.py
│   │   │   ├── anthropic_client.py
│   │   │   ├── composer_service.py  # wraps deterministic outputs in narrative
│   │   │   ├── qa_service.py        # narrative Q&A
│   │   │   └── router_service.py    # intent + fact extraction
│   │   ├── audit_service.py         # decision persistence and replay
│   │   ├── cases_service.py         # case CRUD
│   │   ├── chat_service.py          # orchestrates a chat turn
│   │   └── ingestion/               # data pipeline services
│   │       ├── parsers/             # one per source
│   │       ├── scrapers/            # one per national source
│   │       ├── promoters/           # staging→operational
│   │       └── validators/
├── alembic/
│   ├── env.py
│   └── versions/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   ├── golden/                      # the deterministic golden test set
│   │   ├── cases/                   # YAML fixtures
│   │   └── test_golden_replay.py
│   └── boundaries/
│       └── test_no_llm_in_deterministic.py
├── scripts/
│   ├── seed_data.py
│   └── salvage_legacy.py
├── pyproject.toml
├── alembic.ini
├── Dockerfile
└── .env.example
```

---

## §2 — Service boundaries

| Layer | Owns | Forbidden |
|---|---|---|
| `api/v1/*` | Request validation, dependency injection, response shaping | Business logic, SQL, direct DB access |
| `services/deterministic/*` | Eligibility, tariff, evidence, rule logic | LLM calls, network I/O, randomness |
| `services/llm/*` | Router intent, Q&A composition | Eligibility verdicts, tariff math |
| `services/*` (top-level) | Orchestration across services | SQL |
| `repositories/*` | All SQL, all ORM use | Business decisions |
| `db/models/*` | Schema definition | Anything else |

The request flow is always:

```
routes  →  services  →  repositories  →  database
```

Logic does not leak up or down. A route that does business logic is a bug. A repository that decides what rule to apply is a bug.

---

## §3 — Deterministic services inventory

| Service | Public methods | Notes |
|---|---|---|
| `EligibilityService` | `evaluate(case_id, fact_set, hs6_id, exporter, importer) → EligibilityDecision` | Top-level deterministic call |
| `RuleResolutionService` | `resolve(hs6_id, hs_version) → list[PSRRule]` | Returns rules in priority order |
| `ExpressionEvaluator` | `evaluate(expression_ast, fact_set) → EvaluationResult` | Pure function over expression AST |
| `FactNormalizationService` | `normalize(raw_facts) → NormalizedFactSet` | Validates fact keys against registry |
| `GeneralOriginRulesService` | `apply_fallback(hs6_id, fact_set) → EligibilityDecision \| None` | Cross-cutting rules |
| `TariffResolutionService` | `resolve(hs6_id, exporter, importer, year) → TariffResolution` | Implements three-tier algorithm |
| `EvidenceService` | `requirements_for(rule_type, corridor) → list[EvidenceRequirement]` | Deterministic checklist lookup |
| `StatusService` | `overlay(decision, corridor) → DecisionWithStatus` | Adds rule_status, tariff_status, corridor_status |

---

## §4 — LLM services inventory

| Service | Public methods | Notes |
|---|---|---|
| `RouterService` | `classify(message, case_context) → RoutedTurn` | Returns intent + extracted facts + dispatch plan |
| `QAService` | `query(question, case_context) → QAAnswer` | RAG: retrieves chunks, composes cited answer, refuses eligibility questions |
| `ComposerService` | `compose(card, qa_context, case_context) → AsyncIterator[CompositionChunk]` | LLM-driven; wraps structured cards with natural language; constrained to never contradict, invent, or omit |
| `AnthropicClient` | `complete(...)`, `stream(...)` | Wrapper around Anthropic SDK with budget guards |

---

## §5 — HS schemas

Schemas for HS product lookup are defined in `app/schemas/hs.py`. These follow `ConfigDict(from_attributes=True)` and mirror the `hs6_product` and `hs6_version_map` ORM models. See `architecture.md` §7 for the full table definitions.

---

## §6 — Rule schemas

Schemas for rules, pathways, and applicability are defined in `app/schemas/rules.py`:

- `PSRComponentOut` — a single component of a PSR rule, with `raw_text` (the verbatim source text).
- `RulePathwayOut` — a pathway with `expression_json` as `dict` (the validated AST).
- `RuleOut` — the complete rule object including all components, all pathways, and the resolved source subobject.
- `RuleLookupResponse` — what `GET /api/v1/rules?hs6=...` returns: a list of `RuleOut` with top-level `hs6_id`, `hs_version`, `applicability_type`, sorted by `priority_rank`.

---

## §7 — Tariff schemas

Schemas for tariff resolution are defined in `app/schemas/tariffs.py`. The key response schema `TariffResolutionResponse` includes `rate_kind`, `rate_percent`, `regime`, `source_tier`, `schedule_status`, `fallback_chain`, `source`, and `implication`. See `architecture.md` §9.5 for the full response shape.

---

## §8 — Evidence schemas

Schemas for evidence requirements are defined in `app/schemas/evidence.py`:

- `EvidenceRequirementOut` — a single evidence requirement.
- `EvidenceLookupResponse` — what `GET /api/v1/evidence?rule_type=...&corridor=...` returns.

---

## §9 — Router layout for chat and Q&A endpoints

Chat and Q&A endpoints live in `app/api/v1/chat.py` and `app/api/v1/qa.py`:

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/v1/chat/turn` | Bearer JWT | The orchestrated chat endpoint. Streams SSE. |
| GET | `/api/v1/chat/threads` | Bearer JWT | List user's chat threads (= cases) |
| GET | `/api/v1/chat/threads/{case_id}/messages` | Bearer JWT | Load messages for a case |
| POST | `/api/v1/qa/query` | API Key or JWT | Direct Q&A bypass of router |

Request body for `POST /chat/turn`:

```json
{
  "case_id": "uuid | null",
  "message": "string",
  "stream": true
}
```

---

## §10 — Full API surface

Every endpoint is versioned under `/api/v1/`. All request and response bodies are JSON. See `architecture.md` §9 for the complete endpoint table including cases, facts, decisions, lookups, admin, and health endpoints.

---

## §11 — SSE response handling

`POST /api/v1/chat/turn` returns a Server-Sent Events stream with the following event types:

| Event | Data shape | Purpose |
|---|---|---|
| `turn_started` | `{"turn_id": "uuid", "case_id": "uuid"}` | Marks the beginning of a turn |
| `routed` | `{"intent": "...", "extracted_facts": [...]}` | Router classification result |
| `facts_updated` | `{"added": [...]}` | New facts extracted and stored |
| `deterministic_call_started` | `{"service": "..."}` | Signals which engine is running |
| `card` | `{"type": "...", "card": {...}}` | Structured decision card |
| `composition_chunk` | `{"text": "..."}` | Streamed narrative text token |
| `citations` | `{"citations": [...]}` | Citation links for the turn |
| `turn_completed` | `{"turn_id": "uuid", "decision_id": "uuid"}` | End of turn |

The frontend renders `card` events as immediate component mounts. `composition_chunk` events stream into a text-stream component with token-by-token rendering. `citations` event populates citation pills retroactively into the streamed text by index.

---

## §12 — Error envelope

All error responses use a universal envelope:

```json
{
  "error": {
    "code": "RULE_NOT_FOUND",
    "message": "No PSR found for hs_version 'HS2017' and hs6_code '999999'",
    "details": {}
  },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2026-04-14T..."
  }
}
```

Error codes are a controlled vocabulary defined in `app/core/failure_codes.py`.

---

## §13 — Dependencies (`api/deps.py`)

The `api/deps.py` module provides FastAPI dependency injection:

- `get_db_session` — yields an async SQLAlchemy session, auto-commits on success, auto-rollbacks on exception.
- `get_current_user` — decodes and validates the Supabase JWT from the `Authorization: Bearer` header, syncs user to the local `users` table if first login.
- `require_admin` — wraps `get_current_user` and asserts the `admin` role claim.
- `get_api_key_user` — validates `X-API-Key` header against the `api_keys` table for partner API access.

---

## §14 — `main.py` (FastAPI app factory)

`app/main.py` constructs the FastAPI application:

1. Creates the `FastAPI` instance with title, version, and OpenAPI URL.
2. Registers middleware in order: CORS, request ID injection, structured logging.
3. Mounts the v1 router under `/api/v1`.
4. Registers exception handlers for custom exception types (`AppException`, `HermeticBoundaryViolation`, generic 500).
5. Exposes the `/api/v1/health` and `/api/v1/health/ready` endpoints directly (no auth).
6. Configures Sentry SDK integration (DSN from env, disabled in dev).

The app factory pattern allows tests to import and configure the app without side effects.

---

## Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-17 | Initial creation. Extracted from `architecture.md` v0.1 §4, §5, §9, §10, §13. Created to resolve Issue 7 in `project_errata_and_resolutions.md`. |
| v0.2 | 2026-04-18 | Added ComposerService to LLM services inventory and repo tree (Issue 15). Aligned with architecture.md v0.2. |
