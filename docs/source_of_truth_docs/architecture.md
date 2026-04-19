# AfCFTA Intelligence System — Architecture & Schema

**Version:** v0.1
**Status:** Approved for build
**Document date:** 2026-04-14
**Depends on:** `prd.md` v0.1, `data-strategy.md` v0.1
**Supersedes:** All legacy architecture and schema documentation in `/legacy/`

---

## 0. How to read this document

This document defines **how AIS is built**: how requests flow, what code lives where, how data is shaped, how services compose, how the deterministic guarantee is enforced, and how the whole thing is hosted.

The PRD answers *what* we're building and *why*. The Data Strategy answers *what data we need* and *how it gets in*. This document answers *how the running system fits together*.

If a build decision involves where code lives, what an endpoint returns, what a table looks like, or how two components talk, the answer lives here.

---

## 1. Architectural principles

Five principles govern every architectural choice. When two principles conflict, the earlier one wins.

### 1.1 Determinism is a hard boundary, not a guideline

The deterministic engine path — eligibility evaluation, tariff resolution, evidence lookup, rule resolution — must produce byte-identical output for byte-identical input, forever. This is enforced at three levels: code organization (Section 13), test gates (Section 13), and runtime guards (no LLM client may be imported by deterministic services).

### 1.2 Layered, with thin top and bottom

```
routes  →  services  →  repositories  →  database
```

Routes validate and dispatch. Services hold business logic. Repositories own SQL. The database holds state. Logic does not leak up or down. A route that does business logic is a bug. A repository that decides what rule to apply is a bug.

### 1.3 API-first, single source of truth

Every capability the chat UI exposes is served by `/api/v1/*`. The chat is one client. A bank is another. There are no chat-only endpoints. The Next.js layer proxies through to FastAPI without adding business logic.

### 1.4 Append-only over mutable for legal-weight data

Rules, schedules, decisions are versioned and append-only. Updates create new rows; old rows persist for audit. This is what makes decision replay possible.

### 1.5 Honest gaps over silent nulls

Every operational table that can plausibly be queried for missing data returns a structured "no data" response with a reason. The engine never throws on missing data, never returns `null` to the caller, never fabricates a default.

---

## 2. System topology (the bird's-eye view)

```
                                    Internet
                                       │
                                       ▼
                          Cloudflare DNS (afcfta.live)
                                       │
                                       ▼
                       ┌───────────────────────────────┐
                       │  Vercel (Next.js 15 App Router)│
                       │  - Landing page                │
                       │  - Chat UI                     │
                       │  - Case management UI          │
                       │  - Admin pages                 │
                       │  - /app/api proxy routes       │
                       └───────────────┬───────────────┘
                                       │ HTTPS, Bearer JWT
                                       ▼
                       ┌───────────────────────────────┐
                       │  FastAPI (Python 3.12)         │
                       │  Hosted: Render / Fly.io       │
                       │                                │
                       │  ┌──────────────────────────┐  │
                       │  │  Routes (api/v1/*)       │  │
                       │  ├──────────────────────────┤  │
                       │  │  Services                │  │
                       │  │  ├─ Router               │  │
                       │  │  ├─ Eligibility (det)    │  │
                       │  │  ├─ Tariff (det)         │  │
                       │  │  ├─ Evidence (det)       │  │
                       │  │  ├─ Rule resolution (det)│  │
                       │  │  ├─ Status overlay (det) │  │
                       │  │  ├─ Q&A (RAG)            │  │
                       │  │  └─ Cases / Facts        │  │
                       │  ├──────────────────────────┤  │
                       │  │  Repositories            │  │
                       │  ├──────────────────────────┤  │
                       │  │  SQLAlchemy 2.0 async    │  │
                       │  └──────────────────────────┘  │
                       └───────┬─────────────┬─────────┘
                               │             │
                               ▼             ▼
              ┌────────────────────┐  ┌────────────────────┐
              │ Supabase Postgres  │  │ Anthropic Claude   │
              │ + pgvector         │  │ API (router + Q&A) │
              │ + Auth             │  │                    │
              │ + Storage (PDFs)   │  │ Pay-as-you-go      │
              │                    │  │ (zero until used)  │
              │ EU (Frankfurt)     │  └────────────────────┘
              └────────────────────┘
                       ▲
                       │ Read-only / Append jobs
                       │
              ┌────────────────────┐
              │ Ingestion workers  │
              │ - WITS pulls       │
              │ - National scrapers│
              │ - Status pollers   │
              │ - PSR parser       │
              │                    │
              │ Run as: GitHub     │
              │ Actions cron jobs  │
              │ + manual CLI       │
              └────────────────────┘
```

**Free until pilot users:** Vercel free tier, Render free or Fly.io trial credits, Supabase free tier, Cloudflare DNS free, GitHub Actions free, Anthropic API only billed on calls (zero traffic = zero cost), domain already owned.

---

## 3. Hosting infrastructure (concrete)

### 3.1 Frontend — Vercel

- **Project:** `afcfta-live` on Vercel free tier.
- **Domain:** `afcfta.live` mapped via Cloudflare DNS (CNAME to Vercel).
- **Builds:** triggered on push to `main` (production) and on PR (preview deploys).
- **Environment variables:** `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `BACKEND_API_URL`, `BACKEND_API_KEY` (used only by server-side proxy routes, never exposed to browser).
- **Edge runtime** for pages where possible; Node runtime for `/app/api/*` proxy routes that need to forward Bearer tokens.

### 3.2 Backend — Render free tier (v0.1) → migrate post-pilot

- **Service:** `afcfta-api` Web Service on Render free.
- **Container:** Dockerfile-based (Python 3.12 slim).
- **Spin-down:** Render free spins down after 15 minutes idle. Acceptable pre-pilot. **Migration trigger:** when a pilot user is invited, upgrade to a paid always-on tier.
- **Environment variables:** `DATABASE_URL` (Supabase pooler), `DATABASE_DIRECT_URL` (Supabase direct, used by Alembic only), `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_JWT_SECRET`, `ANTHROPIC_API_KEY`, `API_KEY_SALT`, `ENVIRONMENT`, `LOG_LEVEL`.
- **Health checks:** `/api/v1/health` (liveness, public), `/api/v1/health/ready` (readiness, public, returns 503 if DB unreachable).

### 3.3 Database — Supabase

- **Project:** `afcfta-prod` on Supabase free tier (500 MB DB, 1 GB Storage, 2 GB egress, 50,000 MAU).
- **Region:** EU Frankfurt (eu-central-1) — GDPR alignment + lowest latency to Africa among free regions.
- **Connection:** SQLAlchemy async via `asyncpg`. Two URLs:
  - **Pooler URL** (`DATABASE_URL`): used by the FastAPI app. Supabase pgbouncer in **transaction** mode. Notes: prepared statements off (`statement_cache_size=0` in asyncpg), no advisory locks per session.
  - **Direct URL** (`DATABASE_DIRECT_URL`): used by Alembic migrations only. Bypasses pooler.
- **Extensions enabled:** `pgcrypto` (UUIDs), `pgvector`, `uuid-ossp`.
- **Auth:** Supabase Auth (email + OAuth). Backend verifies JWTs against Supabase JWKS.
- **Storage:** Supabase Storage bucket `sources/` for source PDFs. Public-read with signed-URL access for protected items.

### 3.4 Ingestion workers — GitHub Actions

- **Why GHA:** Free for public repos (or 2,000 mins/month private). No additional infrastructure to manage.
- **Jobs:**
  - `wits-monthly-pull` — first of each month
  - `national-scrapers` — quarterly (one job per country source)
  - `status-poll` — weekly
  - `parser-run-on-source-update` — manually triggered
- **Workspace:** ephemeral runner, writes to staging tables in Supabase, never to operational tables directly.
- **Manual CLI parity:** every job is invokable as `python -m app.ingestion.<job_name>` for local dev and ad-hoc runs.

### 3.5 LLM — Anthropic Claude API

- **Models used in v0.1:**
  - `claude-haiku-4-5-20251001` for router intent classification and fact extraction (latency-sensitive, low complexity)
  - `claude-sonnet-4-6` for Q&A composition (quality-sensitive)
- **Budget guards:** per-request token cap, per-day spend cap (configurable, defaults to $5/day for v0.1).
- **No fallback to other providers in v0.1.**

> Model strings are stored in `app/core/config.py` as env vars: `ROUTER_MODEL` (default `claude-haiku-4-5-20251001`) and `QA_MODEL` (default `claude-sonnet-4-6`). Composer uses `QA_MODEL`. This allows model upgrades without code changes.

### 3.6 Domains and TLS

- `afcfta.live` → Vercel (frontend, root)
- `api.afcfta.live` → Render (FastAPI direct, bypassing Vercel proxy for partner API integrators)
- `app.afcfta.live` → Vercel (alias of root, for explicitness)
- All TLS via the host's auto-provisioned certificates (Vercel for app, Render for api).

### 3.7 Cost ceiling for v0.1 (pre-pilot)

| Line item | Cost |
|---|---|
| Vercel | $0 |
| Render | $0 |
| Supabase | $0 |
| GitHub Actions | $0 |
| Cloudflare DNS | $0 |
| Domain | already owned |
| Anthropic API (no traffic) | $0 |
| Anthropic API (build/test) | < $20 across the build |
| **Total** | **< $20 for the entire build** |

When pilot users come, Render upgrades to ~$7/mo (always-on), and Supabase paid is ~$25/mo if usage exceeds free. Total post-pilot floor is ~$35/mo.

---

## 4. Backend code structure

### 4.1 Repository layout

```
afcfta-live/
├── app/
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
│   │   │   ├── qa_service.py        # narrative Q&A
│   │   │   ├── router_service.py    # intent + fact extraction
│   │   │   └── composer_service.py  # wraps deterministic outputs in narrative
│   │   ├── audit_service.py         # decision persistence and replay
│   │   ├── cases_service.py         # case CRUD
│   │   ├── chat_service.py          # orchestrates a chat turn
│   │   └── ingestion/               # data pipeline services
│   │       ├── parsers/             # one per source
│   │       ├── scrapers/            # one per national source
│   │       ├── promoters/           # staging→operational
│   │       └── validators/
│   ├── main.py                      # FastAPI app factory
│   └── __init__.py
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

### 4.2 Layer responsibilities

| Layer | Owns | Forbidden |
|---|---|---|
| `api/v1/*` | Request validation, dependency injection, response shaping | Business logic, SQL, direct DB access |
| `services/deterministic/*` | Eligibility, tariff, evidence, rule logic | LLM calls, network I/O, randomness |
| `services/llm/*` | Router intent, Q&A composition | Eligibility verdicts, tariff math |
| `services/*` (top-level) | Orchestration across services | SQL |
| `repositories/*` | All SQL, all ORM use | Business decisions |
| `db/models/*` | Schema definition | Anything else |

---

## 5. Service inventory

### 5.1 Deterministic services

| Service | Public methods | Notes |
|---|---|---|
| `EligibilityService` | `evaluate(case_id, fact_set, hs6_id, exporter, importer) → EligibilityDecision` | Top-level deterministic call |
| `RuleResolutionService` | `resolve(hs6_id, hs_version) → list[PSRRule]` | Returns rules in priority order |
| `ExpressionEvaluator` | `evaluate(expression_ast, fact_set) → EvaluationResult` | Pure function over expression AST |
| `FactNormalizationService` | `normalize(raw_facts) → NormalizedFactSet` | Validates fact keys against registry |
| `GeneralOriginRulesService` | `apply_fallback(hs6_id, fact_set) → EligibilityDecision \| None` | Cross-cutting rules, used when no PSR matches |
| `TariffResolutionService` | `resolve(hs6_id, exporter, importer, year) → TariffResolution` | Implements three-tier algorithm. `lookup_applicable_rta` resolves dual-membership per Data Strategy §5.4 priority: EAC > SACU > WAEMU > ECOWAS. |
| `EvidenceService` | `requirements_for(rule_type, corridor) → list[EvidenceRequirement]` | Deterministic checklist lookup |
| `StatusService` | `overlay(decision, corridor) → DecisionWithStatus` | Adds rule_status, tariff_status, corridor_status |

### 5.2 LLM services

| Service | Public methods | Notes |
|---|---|---|
| `RouterService` | `classify(message, case_context) → RoutedTurn` | Returns intent + extracted facts + dispatch plan |
| `QAService` | `query(question, case_context) → QAAnswer` | RAG: retrieves chunks, composes cited answer, refuses eligibility questions |
| `AnthropicClient` | `complete(...)`, `stream(...)` | Wrapper around Anthropic SDK with budget guards |

### 5.3 Orchestration services

| Service | Public methods | Notes |
|---|---|---|
| `ChatService` | `process_turn(case_id, message, user_id) → AsyncIterator[TurnEvent]` | Streams events; coordinates router → deterministic/LLM services → composer |
| `CasesService` | `create()`, `list()`, `get()`, `close()`, `attach_document()` | Case lifecycle |
| `AuditService` | `persist_decision()`, `replay(decision_id) → ReplayResult` | Decision storage + replay verification |
| `ComposerService` | `compose(card, qa_context, case_context) → AsyncIterator[CompositionChunk]` | LLM-driven; wraps structured cards with natural language; constrained to never contradict, invent, or omit. Lives in `app/services/llm/composer_service.py`. |

---

## 6. Repository inventory

One repository per model file. Each repository exposes data access only — no business logic.

| Repository | Tables owned |
|---|---|
| `CasesRepository` | `cases`, `case_documents` |
| `FactsRepository` | `case_facts` |
| `MessagesRepository` | `case_messages` |
| `DecisionsRepository` | `decisions`, `decision_evaluations`, `tariff_resolution_log` |
| `RulesRepository` | `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability` |
| `EvidenceRepository` | `evidence_requirement` |
| `HSRepository` | `hs6_product`, `hs6_version_map` |
| `TariffsRepository` | `tariff_rate` |
| `StatusRepository` | `status_assertion` |
| `SourcesRepository` | `source_registry` |
| `QARepository` | `qa_chunk`, `qa_query_log` |
| `UsersRepository` | `users`, `user_profiles`, `api_keys` |
| `AuditRepository` | `audit_log` |

---

## 7. Full schema (operational tables)

Tables defined in Data Strategy (`hs6_product`, `hs6_version_map`, `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability`, `evidence_requirement`, `tariff_rate`, `tariff_resolution_log`, `status_assertion`, `source_registry`, `qa_chunk`, `qa_query_log`) are not repeated here. This section adds the tables specific to runtime, users, cases, and audit.

### 7.1 Users and auth

```sql
users (
  user_id UUID PRIMARY KEY,            -- mirrors Supabase auth.users.id
  email TEXT NOT NULL UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  last_seen_at TIMESTAMPTZ,
  status TEXT NOT NULL DEFAULT 'active' -- 'active' | 'suspended' | 'deleted'
)

user_profiles (
  user_id UUID PRIMARY KEY REFERENCES users(user_id) ON DELETE CASCADE,
  display_name TEXT,
  persona TEXT,                        -- 'officer' | 'analyst' | 'exporter' | 'broker' | null
  organization TEXT,
  country TEXT,                        -- ISO-3
  preferred_language TEXT NOT NULL DEFAULT 'en',
  default_corridor TEXT,               -- e.g. 'NGA-GHA'; UX convenience, no FK
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
)

api_keys (
  api_key_id UUID PRIMARY KEY,
  owner_user_id UUID REFERENCES users(user_id),
  owner_organization TEXT,             -- for partner integrations not tied to a user
  key_hash TEXT NOT NULL,              -- hashed key (never store plaintext)
  key_prefix TEXT NOT NULL,            -- first 8 chars for display ("ais_live_abcd1234")
  scopes JSONB NOT NULL,               -- list of scope strings
  rate_limit_override INT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at TIMESTAMPTZ,
  revoked_at TIMESTAMPTZ,
  last_used_at TIMESTAMPTZ
)
```

### 7.2 Cases (the container)

```sql
cases (
  case_id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
  title TEXT,                          -- user-set; null = "Untitled case"
  status TEXT NOT NULL DEFAULT 'open', -- 'open' | 'closed' | 'archived'
  exporter_country TEXT,               -- ISO-3, may be null until provided
  importer_country TEXT,               -- ISO-3, may be null until provided
  hs6_id TEXT REFERENCES hs6_product(hs6_id),
  product_summary TEXT,                -- user description of the product
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  closed_at TIMESTAMPTZ,
  deleted_at TIMESTAMPTZ               -- soft delete
)

case_documents (
  document_id UUID PRIMARY KEY,
  case_id UUID NOT NULL REFERENCES cases(case_id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(user_id),
  filename TEXT NOT NULL,
  mime_type TEXT NOT NULL,
  storage_path TEXT NOT NULL,          -- Supabase Storage path
  size_bytes BIGINT NOT NULL,
  document_role TEXT,                  -- 'invoice' | 'bill_of_lading' | 'coo' | 'supplier_decl' | 'other'
  uploaded_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  deleted_at TIMESTAMPTZ
)
```

### 7.3 Facts

```sql
case_facts (
  fact_id UUID PRIMARY KEY,
  case_id UUID NOT NULL REFERENCES cases(case_id) ON DELETE CASCADE,
  fact_key TEXT NOT NULL,              -- must exist in canonical fact_keys registry
  fact_value JSONB NOT NULL,           -- typed by fact_key (number/string/bool/object)
  provenance TEXT NOT NULL,            -- 'user_entered' | 'extracted_from_chat' | 'extracted_from_document' | 'inferred'
  source_message_id UUID,              -- if provenance is chat-derived
  source_document_id UUID REFERENCES case_documents(document_id),
  trust_level TEXT NOT NULL,           -- 'high' | 'medium' | 'low'
  effective_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  superseded_at TIMESTAMPTZ,           -- null = currently active
  superseded_by UUID REFERENCES case_facts(fact_id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

A `fact_set` for a case at a moment in time is `SELECT * FROM case_facts WHERE case_id = ? AND superseded_at IS NULL`. Updates do not mutate; they insert a new row and mark the old one superseded. This is how "what if the value is $75k instead of $50k" works without losing audit trail.

### 7.4 Decisions (persisted, replayable)

```sql
decisions (
  decision_id UUID PRIMARY KEY,
  case_id UUID NOT NULL REFERENCES cases(case_id),
  user_id UUID NOT NULL REFERENCES users(user_id),
  hs6_id TEXT NOT NULL REFERENCES hs6_product(hs6_id),
  exporter_country TEXT NOT NULL,
  importer_country TEXT NOT NULL,
  decision_type TEXT NOT NULL,         -- 'eligibility' | 'tariff' | 'evidence' | 'composite'
  fact_set_hash TEXT NOT NULL,         -- SHA-256 of canonical-serialized fact set used
  fact_set_snapshot JSONB NOT NULL,    -- the exact fact set used, frozen
  rule_version_used TEXT,              -- for eligibility decisions
  rule_id_used UUID REFERENCES psr_rule(rule_id),
  pathway_used TEXT,                   -- 'WO' | 'CTH' | etc.
  tariff_rate_id UUID REFERENCES tariff_rate(rate_id),  -- nullable; null when tariff resolution is no_data
  outcome JSONB NOT NULL,              -- the full structured decision output
  outcome_hash TEXT NOT NULL,          -- SHA-256 of canonical-serialized outcome
  confidence_class TEXT NOT NULL,      -- 'complete' | 'partial' | 'insufficient'
  failures JSONB,                      -- list of failure codes
  missing_facts JSONB,                 -- list of fact_keys
  evidence_required JSONB,             -- list of evidence_requirement IDs
  legal_basis JSONB,                   -- list of source_id references
  computed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  computation_ms INT,
  replay_verified_at TIMESTAMPTZ
)

decision_evaluations (
  evaluation_id UUID PRIMARY KEY,
  decision_id UUID NOT NULL REFERENCES decisions(decision_id) ON DELETE CASCADE,
  pathway_code TEXT NOT NULL,
  evaluation_result TEXT NOT NULL,     -- 'satisfied' | 'failed' | 'insufficient'
  failure_reasons JSONB,
  facts_consulted JSONB,
  trace JSONB,                         -- step-by-step expression evaluation trace
  evaluated_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

`decisions` is append-only. Replay reads `fact_set_snapshot` + `rule_version_used` + `tariff_rate_id` and re-runs the engine, then asserts byte-identical `outcome`.

### 7.5 Chat

```sql
case_messages (
  message_id UUID PRIMARY KEY,
  case_id UUID NOT NULL REFERENCES cases(case_id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(user_id),
  role TEXT NOT NULL,                  -- 'user' | 'assistant' | 'system'
  content_text TEXT,
  content_blocks JSONB,                -- structured cards, citations, fact updates
  router_intent TEXT,                  -- only on user turns
  router_extracted_facts JSONB,        -- only on user turns
  decision_id UUID REFERENCES decisions(decision_id), -- if turn produced a decision
  qa_query_id UUID REFERENCES qa_query_log(query_id), -- if turn produced a Q&A answer
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  parent_message_id UUID REFERENCES case_messages(message_id) -- for threaded follow-ups
)
```

### 7.6 Audit log

```sql
audit_log (
  audit_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  api_key_id UUID REFERENCES api_keys(api_key_id),
  request_id TEXT NOT NULL,
  action TEXT NOT NULL,                -- 'decision.created' | 'fact.superseded' | 'case.closed' | etc.
  resource_type TEXT NOT NULL,
  resource_id UUID NOT NULL,
  metadata JSONB,
  ip_address INET,
  user_agent TEXT,
  occurred_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

Append-only. Every state-changing API call writes one or more audit log rows.

### 7.7 Indexes that matter

| Table | Index | Reason |
|---|---|---|
| `tariff_rate` | `(hs6_id, exporter_country, importer_country, effective_year)` | Tariff resolution hot path |
| `psr_rule` | `(hs6_id, effective_from)` where `effective_to IS NULL` | Rule lookup hot path |
| `hs6_psr_applicability` | `(hs6_id, priority_rank)` | Rule resolution ordering |
| `case_facts` | `(case_id)` where `superseded_at IS NULL` | Active fact set retrieval |
| `case_messages` | `(case_id, created_at)` | Chat thread loading |
| `decisions` | `(case_id, computed_at DESC)` | Case decision history |
| `qa_chunk` | HNSW on `embedding` using `vector_cosine_ops` (m=16, ef_construction=64) | Vector retrieval (cosine distance) |
| `audit_log` | `(occurred_at)`, `(user_id, occurred_at)` | Audit queries |

---

## 8. The router (the new component)

The router is the only LLM-touching component on the chat hot path. Its sole job is dispatch and composition. It does not answer eligibility, tariff, or evidence questions itself.

### 8.1 Inputs

- The user's natural-language message
- The current case context (case_id, current fact set, recent message history)
- The user's profile (persona, language preference)

### 8.2 Outputs

A `RoutedTurn` object:

```python
class RoutedTurn:
    intent: Intent                      # one of the controlled vocabulary
    confidence: float                   # router self-confidence in classification
    extracted_facts: list[ExtractedFact]
    dispatch_plan: list[ServiceCall]    # ordered list of services to call
    composition_strategy: str           # how to assemble the response
    clarifying_question: str | None     # set if intent == 'ambiguous'
```

### 8.3 Intent taxonomy (controlled vocabulary)

| Intent | Trigger examples | Dispatch |
|---|---|---|
| `eligibility_query` | "does X qualify", "can I claim preference for Y" | EligibilityService → composer |
| `tariff_query` | "what's the tariff", "what rate would I pay" | TariffResolutionService → composer |
| `evidence_query` | "what documents do I need", "what proof is required" | EvidenceService → composer |
| `pathway_query` | "how can I qualify", "what's the rule for X" | RuleResolutionService → composer |
| `constraints_query` | "are there restrictions", "is this rule final" | StatusService → composer |
| `legal_qa` | "what does Article 4 mean", "how does cumulation work" | QAService → composer |
| `fact_provision` | "it's shea butter", "value is $50k" | FactNormalizationService → silent update + brief acknowledgment |
| `case_management` | "open new case", "show my cases", "rename this" | CasesService → composer |
| `classification_help` | "what's the HS code for X" | Polite refusal + redirect (out of v0.1 scope) |
| `meta` | "what can you do", "how does this work" | Static help response |
| `ambiguous` | unclear intent | Composer asks clarifying question |

### 8.4 Fact extraction

The router extracts the following candidate facts from any message:

| Fact key | Detection | Validation |
|---|---|---|
| `hs6_code` | 6-digit numeric or HS code mention | Must clean to exactly 6 digits. The router extracts `hs6_code` (the 6-digit string). The `FactNormalizationService` resolves this to `hs6_id` (composite PK, e.g. `"HS2017_151590"`) via `app/core/hs_utils.to_hs6_id()` before engine consumption. |
| `hs6_candidate_description` | Product name like "shea butter" | Stored as candidate; user must confirm HS6 |
| `exporter_country` | Country name or ISO code | Must be in pilot country set |
| `importer_country` | Country name or ISO code | Must be in pilot country set |
| `ex_works_value` | Currency amount | Numeric; currency captured separately |
| `currency` | USD, EUR, GHS, NGN, etc. | ISO-4217 |
| `transport_mode` | "by sea", "by air", "by truck" | Enum |
| `wholly_obtained` | "grown in", "harvested", "mined" | Boolean |
| `tariff_heading_change` | User asserts processing changed HS heading | Boolean |
| `value_added_percent` | User asserts X% value added | Numeric percent |
| `processing_steps` | User describes processing | Free text → matched against PROCESS rule patterns |

Extracted facts are added to the case's fact set with `provenance = 'extracted_from_chat'` and `trust_level = 'medium'`. The user can promote them to `'high'` by confirmation, or correct them.

### 8.5 Dispatch logic

```python
def dispatch_for(intent: Intent, case: Case) -> list[ServiceCall]:
    match intent:
        case eligibility_query | pathway_query:
            if not case.has_minimum_facts_for_eligibility():
                return [(FactNormalizationService, "list_missing"), (Composer, "ask_for_facts")]
            return [(EligibilityService, "evaluate"), (Composer, "render_eligibility_card")]

        case tariff_query:
            if not case.has_corridor_and_hs6():
                return [(Composer, "ask_for_corridor_and_hs6")]
            return [(TariffResolutionService, "resolve"), (Composer, "render_tariff_card")]

        case evidence_query:
            return [(EvidenceService, "requirements_for"), (Composer, "render_checklist")]

        case constraints_query:
            return [(StatusService, "current_status"), (Composer, "render_status_card")]

        case legal_qa:
            return [(QAService, "query"), (Composer, "render_cited_narrative")]

        case fact_provision:
            return [(FactNormalizationService, "ingest"), (Composer, "acknowledge_facts")]

        case case_management:
            return [(CasesService, "handle"), (Composer, "confirm")]

        case classification_help:
            return [(Composer, "polite_refusal_with_redirect")]

        case meta:
            return [(Composer, "static_help")]

        case ambiguous:
            return [(Composer, "ask_clarifying_question")]
```

### 8.6 Composition strategy

The composer (an LLM call) takes structured outputs from deterministic services and renders:

1. The structured card (passed through verbatim, never paraphrased — this is what makes the result deterministic to the *user*, not just to the engine)
2. A natural-language wrap-around that explains the card in user-friendly terms
3. Any cited Q&A context that supplements

**The composer is constrained:**
- It cannot invent facts not in the structured input
- It cannot soften or contradict the verdict
- It cannot omit citations
- Test gate: composition outputs are sample-validated against the underlying card to detect drift

### 8.7 Router observability

Every routed turn writes:

- `case_messages.router_intent`
- `case_messages.router_extracted_facts`
- `audit_log` entry with action `router.classified`

A debugging endpoint `/api/v1/admin/router/replay` lets operators re-classify a past message and compare results.

---

## 9. API surface

Every endpoint is versioned under `/api/v1/`. All request and response bodies are JSON.

### 9.1 Authentication endpoints

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/v1/auth/sync` | Bearer JWT (Supabase) | Sync Supabase user to `users` table on first login |

(All other auth flows happen client-side via Supabase Auth SDK.)

### 9.2 Chat (the main endpoint)

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/v1/chat/turn` | Bearer JWT | The orchestrated chat endpoint. Streams SSE. |
| GET | `/api/v1/chat/threads` | Bearer JWT | List user's chat threads (= cases) |
| GET | `/api/v1/chat/threads/{case_id}/messages` | Bearer JWT | Load messages for a case |

Request body for `POST /chat/turn`:
```json
{
  "case_id": "uuid | null",   // null = new untitled case
  "message": "string",
  "stream": true
}
```

SSE event stream:
```
event: turn_started
data: {"turn_id": "uuid", "case_id": "uuid"}

event: routed
data: {"intent": "eligibility_query", "extracted_facts": [...]}

event: facts_updated
data: {"added": [{"fact_key": "hs6_code", "value": "151590"}]}

event: deterministic_call_started
data: {"service": "EligibilityService"}

event: card
data: {"type": "eligibility_card", "card": { ... full structured decision ... }}

event: composition_chunk
data: {"text": "Yes, your shea butter from Ghana"}

event: composition_chunk
data: {"text": " qualifies under the CTH pathway because..."}

event: citations
data: {"citations": [{"source_id": "...", "section": "..."}]}

event: turn_completed
data: {"turn_id": "uuid", "decision_id": "uuid"}
```

### 9.3 Cases

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/v1/cases` | Bearer JWT | Create case |
| GET | `/api/v1/cases` | Bearer JWT | List user's cases |
| GET | `/api/v1/cases/{case_id}` | Bearer JWT | Get case |
| PATCH | `/api/v1/cases/{case_id}` | Bearer JWT | Update title, product summary, status |
| DELETE | `/api/v1/cases/{case_id}` | Bearer JWT | Soft delete |
| POST | `/api/v1/cases/{case_id}/documents` | Bearer JWT | Upload (multipart) |
| GET | `/api/v1/cases/{case_id}/documents` | Bearer JWT | List documents |

### 9.4 Facts

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api/v1/cases/{case_id}/facts` | Bearer JWT | Active fact set |
| POST | `/api/v1/cases/{case_id}/facts` | Bearer JWT | Add a fact |
| PATCH | `/api/v1/cases/{case_id}/facts/{fact_id}` | Bearer JWT | Supersede a fact (creates new row) |

### 9.5 Decisions

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/v1/cases/{case_id}/decisions` | Bearer JWT or API Key | Create a decision (form-style, partner API entrypoint) |
| GET | `/api/v1/cases/{case_id}/decisions` | Bearer JWT | List decisions for a case |
| GET | `/api/v1/decisions/{decision_id}` | Bearer JWT or API Key | Get a decision |
| POST | `/api/v1/decisions/{decision_id}/replay` | Bearer JWT or API Key | Re-run and verify byte-identical output |
| GET | `/api/v1/decisions/{decision_id}/trace` | Bearer JWT | Full evaluation trace |

`POST /cases/{case_id}/decisions` request:
```json
{
  "hs6_id": "HS2017_151590",
  "exporter_country": "GHA",
  "importer_country": "NGA",
  "facts": {
    "ex_works_value": 50000,
    "currency": "USD",
    "wholly_obtained": false,
    "tariff_heading_change": true
  },
  "year": 2026
}
```

Response:
```json
{
  "decision_id": "uuid",
  "eligible": true,
  "pathway_used": "CTH",
  "rule_status": "agreed",
  "tariff": {
    "rate_kind": "ad_valorem",
    "rate_percent": 5.0,
    "regime": "ecowas_cet",
    "source_tier": 2,
    "schedule_status": "deposited",
    "fallback_chain": [...],
    "source": {...},
    "implication": "regional_preference_active"
  },
  "evidence_required": [...],
  "constraints": {...},
  "missing_facts": [],
  "failures": [],
  "confidence_class": "complete",
  "legal_basis": [...]
}
```

### 9.6 Lookups (read-only reference endpoints)

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api/v1/rules?hs6={code}&hs_version={v}` | API Key or JWT | PSR lookup |
| GET | `/api/v1/tariffs?hs6={code}&exporter={iso}&importer={iso}&year={y}` | API Key or JWT | Tariff lookup |
| GET | `/api/v1/evidence?rule_type={t}&corridor={iso-iso}` | API Key or JWT | Evidence lookup |
| GET | `/api/v1/sources/{source_id}` | API Key or JWT | Source metadata |
| GET | `/api/v1/sources/{source_id}/file` | API Key or JWT | Signed URL for source PDF |

### 9.7 Q&A (callable directly)

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/v1/qa/query` | API Key or JWT | Direct Q&A bypass of router |

### 9.8 Health and meta

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api/v1/health` | Public | Liveness |
| GET | `/api/v1/health/ready` | Public | Readiness (checks DB) |
| GET | `/api/v1/openapi.json` | Public | OpenAPI schema |
| GET | `/api/v1/docs` | Public | Swagger UI |

### 9.9 Admin (auth + admin role)

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api/v1/admin/data-quality` | Admin JWT | Data quality dashboard data |
| POST | `/api/v1/admin/router/replay` | Admin JWT | Re-route a past message |
| GET | `/api/v1/admin/audit?...` | Admin JWT | Audit log query |

### 9.10 Error envelope (universal)

```json
{
  "error": {
    "code": "RULE_NOT_FOUND",
    "message": "No PSR found for hs_version 'HS2017' and hs6_code '999999'",
    "details": {...}
  },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2026-04-14T..."
  }
}
```

Error codes are a controlled vocabulary (see `app/core/failure_codes.py`).

---

## 10. Frontend architecture

### 10.1 Tech stack

- Next.js 15 (App Router)
- TypeScript (strict mode)
- Tailwind CSS
- shadcn/ui component library
- Supabase Auth client (`@supabase/ssr`)
- React Server Components where possible; client components only for interactivity
- SSE consumption via native EventSource or `eventsource-parser` for streamed chat

### 10.2 Page structure

```
app/
├── (marketing)/                 # public pages
│   ├── page.tsx                 # /  landing
│   ├── about/page.tsx
│   └── pilot/page.tsx           # pilot interest form
├── (auth)/
│   ├── login/page.tsx
│   └── callback/route.ts
├── (app)/                       # auth-required app
│   ├── layout.tsx               # case sidebar + main panel
│   ├── chat/page.tsx            # default chat view
│   ├── chat/[caseId]/page.tsx   # specific case
│   ├── cases/page.tsx
│   ├── cases/[caseId]/page.tsx  # case detail (facts, decisions, documents)
│   ├── decisions/[decisionId]/page.tsx
│   └── sources/[sourceId]/page.tsx
├── (admin)/
│   ├── data-quality/page.tsx
│   └── audit/page.tsx
└── api/                         # server-only proxy routes
    └── v1/[...path]/route.ts    # forwards to FastAPI with Bearer token
```

> **All backend calls route through the catch-all proxy.** React Server Components that need backend data call `fetch('/api/v1/...')` internally, which routes through the Next.js API layer. No RSC calls FastAPI directly. The proxy's sole job is JWT forwarding. This constraint simplifies auth to a single code path and avoids CORS issues between Vercel and Render.

### 10.3 Component library

| Component | Purpose |
|---|---|
| `ChatThread` | Renders messages as bubbles with embedded cards |
| `MessageBubble` | One user or assistant turn |
| `EligibilityCard` | The rich verdict card |
| `TariffCard` | Tariff card with `GapHonestVariant` for Tier 3-only states |
| `EvidenceChecklist` | Required documents list |
| `ConstraintsCard` | Status overlay |
| `CitationLink` | Inline citation pill, opens `SourceDrawer` |
| `SourceDrawer` | Side drawer showing source metadata + PDF viewer |
| `FactPanel` | Right-side panel showing accumulated facts for the case |
| `CaseSidebar` | Left sidebar listing cases |
| `NewCaseButton` | Creates an untitled case and navigates |
| `AdminDataQualityWidget` | Used on admin page only |

### 10.4 No business logic in frontend (enforcement)

- Frontend never computes eligibility, never resolves tariffs, never decides what documents are required.
- Frontend renders what the API returns.
- Lint rule + PR review enforce: no `eligibility`, `tariff`, `evidence`, `pathway`, `confidence` logic in `app/(app)/` or `components/`.

### 10.5 Streaming UX

- Chat turns consume SSE from `POST /api/v1/chat/turn`.
- The frontend renders `card` events as immediate component mounts.
- `composition_chunk` events stream into a text-stream component with token-by-token rendering.
- `citations` event populates citation pills retroactively into the streamed text by index.

---

## 11. Authentication and authorization

### 11.1 User auth (chat UI users)

- Email + OAuth (Google, GitHub) via Supabase Auth.
- On successful auth, frontend receives a JWT.
- Frontend stores JWT in Supabase SSR cookie (httpOnly, secure).
- All `/app/api/v1/*` proxy routes extract the JWT and forward as `Authorization: Bearer <jwt>` to FastAPI.
- FastAPI validates the JWT against Supabase JWKS on every request. Validated user_id flows through to services via DI.
- First-time login triggers `POST /auth/sync` to create the corresponding `users` and `user_profiles` rows.

### 11.2 Partner API auth (banks, future integrators)

- API key generated by an admin, stored hashed in `api_keys` table.
- Client sends `X-API-Key: ais_live_<keyid>_<secret>`.
- FastAPI middleware validates the key, scopes, and rate limits.
- Each API key is tied to either a user (personal use) or an organization (partner use).

### 11.3 Authorization rules

- A user can only read/write their own cases, facts, decisions, messages, documents.
- An API key inherits the scopes granted to it (e.g., `read:decisions`, `write:decisions`).
- Admin role is a flag on the user (managed via Supabase admin claims). Admin endpoints check the claim.
- Source registry, rules, tariffs, evidence are world-readable to any authenticated principal.

### 11.4 Rate limits

| Route group | Limit | Notes |
|---|---|---|
| `/api/v1/chat/turn` | 30 / min / user | Conversational pace |
| `/api/v1/cases/*/decisions` POST | 10 / min / principal | Heavy compute |
| `/api/v1/qa/query` | 30 / min / principal | LLM cost control |
| Other GET endpoints | 120 / min / principal | Standard |
| Public endpoints | 60 / min / IP | Abuse mitigation |

Implemented via in-memory limiter for v0.1 (single instance); Redis-backed when scaling.

---

## 12. Configuration management

### 12.1 Environments

| Env | Frontend | Backend | DB | Notes |
|---|---|---|---|---|
| local | localhost:3000 | localhost:8000 | local Postgres or Supabase local | dev |
| preview | Vercel preview URLs | shared staging Render | staging Supabase project | per PR |
| prod | afcfta.live | api.afcfta.live | prod Supabase project | live |

### 12.2 Secrets

- All secrets via env vars, never committed.
- `.env.example` lists every required env var with placeholder values.
- Vercel and Render manage their own env var stores; GitHub Actions uses encrypted secrets.
- Rotation: API keys can be rotated without downtime by issuing new ones and revoking old.

### 12.3 Settings discipline

- A single `app/core/config.py` reads env vars via Pydantic `BaseSettings`.
- All other modules import settings from this module — no `os.getenv` scattered through the code.
- Validation at app startup: missing required env vars cause crash-fast with a clear error.

---

## 13. The deterministic boundary (enforcement)

This is the architectural commitment that protects the determinism guarantee. Three enforcement layers.

### 13.1 Code organization

- Deterministic services live in `app/services/deterministic/`.
- LLM-touching services live in `app/services/llm/`.
- A deterministic service may import from: `app/core`, `app/db.models`, `app/repositories`, `app/schemas`, other deterministic services.
- A deterministic service **may not** import from: `app/services/llm/*`, `anthropic`, any HTTP client targeting external services.

### 13.2 Static enforcement

A test in `tests/boundaries/test_no_llm_in_deterministic.py` walks every module in `app/services/deterministic/` and asserts:

- No import of `anthropic`, `openai`, `httpx` (except whitelisted internal calls), `requests`, or any package starting with `llm_`.
- No import from `app/services/llm/*`.
- No import of `random`, `uuid` (except for ID generation in repository writes), or `datetime.now()` in evaluation logic (timestamps are passed in, not generated).

The test runs in CI on every PR. Failure blocks merge.

### 13.3 Runtime enforcement

The `EligibilityService.evaluate()` method runs inside an **assert hermetic** context manager that:

- Disables outbound HTTP egress (via a monkeypatched `httpx` and `socket`) for the duration of the call
- Logs and rejects any attempt to call into `app/services/llm/*`
- Verifies that the resulting decision's `outcome_hash` matches the input hash + rule version + tariff_rate_id (idempotency cross-check)

### 13.4 Replay test (the ultimate guarantee)

A daily scheduled job picks 100 random recent decisions and replays each. Any mismatch raises an alert. v0.1 success criterion includes 100% replay success.

---

## 14. Observability

### 14.1 Structured logging

- All logs are JSON via `app/core/logging.py`.
- Every log line carries: `timestamp`, `level`, `request_id`, `user_id` (if authenticated), `action`, plus event-specific fields.
- Logs ship to Render's built-in log viewer in v0.1; can pipe to Logtail / Better Stack later.

### 14.2 Request correlation

- Every incoming HTTP request gets an `X-Request-ID` (incoming or generated).
- The ID is bound to the request context via `contextvars`.
- Every log line and every audit_log row carries it.
- Errors return it in `meta.request_id`.

### 14.3 Error tracking

- Sentry free tier configured for backend + frontend.
- Errors include `request_id` as a tag.

### 14.4 Metrics

- Backend exposes Prometheus-style metrics at `/api/v1/metrics` (admin auth):
  - `http_requests_total{method, path, status}`
  - `decision_compute_seconds`
  - `tariff_resolution_tier{tier}`
  - `router_intent_total{intent}`
  - `replay_success_total`
- v0.1 surfaces these via a simple admin page; full Prometheus scrape post-pilot.

### 14.5 Audit access

- The full `audit_log` is queryable via `/api/v1/admin/audit`.
- Decision traces via `/api/v1/decisions/{decision_id}/trace` with full evaluation steps.

---

## 15. Failure modes and degradation

### 15.1 Database unreachable

- `/api/v1/health/ready` returns 503.
- All API calls return `503 SERVICE_UNAVAILABLE` with a friendly message.
- Frontend renders a maintenance banner.

### 15.2 LLM provider down or slow

- Router intent classification falls back to a rule-based classifier (regex on common phrasings) with `confidence: low`.
- Q&A returns a degraded response: "I'm having trouble retrieving sources right now. You can browse them directly at [source list link]."
- Deterministic engine is unaffected.

### 15.3 Source data stale

- If `tariff_rate.retrieved_at` exceeds the freshness threshold for its source, the response includes a `freshness_warning` field.
- Engine still returns a result; UI surfaces the warning.

### 15.4 Replay mismatch

- Critical alert.
- Decision is flagged in DB.
- Affected users get an in-app notice on next visit if their case included a flagged decision.
- Investigation playbook in `runbook.md` (post-build deliverable).

### 15.5 Rate limit hit

- 429 with `Retry-After` header.
- Frontend shows a polite throttle message.

---

## 16. Open questions parked for post-v0.1

1. **Multi-region deployment** for African user latency once usage justifies it (Render has no Africa region; Fly.io has Johannesburg).
2. **Real-time collaboration** on cases (multiple users editing one case) — not in v0.1; future when broker teams are pilot users.
3. **Webhooks** for partner API consumers (notify on decision computed) — defer to v0.2.
4. **GraphQL surface** alongside REST — no current need; evaluate if partners ask.
5. **Caching layer** (Redis) for heavily-queried tariff lookups — not needed at pilot scale.
6. **Frontend i18n** — French UI for Francophone corridors. v0.1 ships English-only.

---

## 17. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-14 | Initial approved draft. Companion to PRD v0.1 and Data Strategy v0.1. |
| v0.2 | 2026-04-18 | Errata applied: LLM model env vars documented (Issue 18). HNSW index operator class specified (Issue 19). Frontend proxy clarification added (Issue 17). Prior errata (Issues 1, 3, 5, 12, 15) verified already resolved. |

**Next document in sequence:** `build-plan.md` — milestone-by-milestone plan with entrance/exit criteria, dependency graph, sequencing.
