# AfCFTA Intelligence System — Build Plan

**Version:** v0.1
**Status:** Approved for execution
**Document date:** 2026-04-14
**Depends on:** `prd.md` v0.1, `data-strategy.md` v0.1, `architecture.md` v0.1
**Supersedes:** All legacy build, milestone, and delivery documentation in `/legacy/`

---

## 0. How to read this document

This document defines **the order in which AIS gets built and how we know each step is done**. It is the input to the staged vibecoding handbooks in `handbook_stages/`, which translate each milestone into the execution prompts you feed to Claude Code or Cursor.

If a build decision involves *what to do next*, *what "done" means for a piece of work*, or *what depends on what*, the answer is here. If it involves *what to build*, the answer is in the PRD, Data Strategy, or Architecture docs.

This doc is opinionated about sequencing. Skipping ahead breaks dependencies. Reordering milestones invalidates the handbook.

---

## 1. Build philosophy

### 1.1 Vertical slice early, expansion late

The build front-loads a **vertical slice** through the architecture: by the end of M5, a single corridor (NGA-GHA) and a single product (HS 110311) work end-to-end through a real `POST /api/v1/decisions` call returning a verified eligibility decision with persistence and replay. Everything after M5 is broadening (more corridors, more products) or thickening (chat layer, UI, polish), not foundational.

Rationale: a solo founder cannot afford to discover an architectural flaw in week 16. The vertical slice surfaces every architectural commitment under load by week 6.

### 1.2 Depth before breadth

Each milestone goes to production-quality depth on its scope before the next milestone starts. We do not stub things "to come back to later" except where explicitly noted as deferred to a named later milestone.

### 1.3 Test gates are exit criteria

Every milestone exits on a verifiable test gate, not on subjective judgment. "Done" means a specific test passes, a specific endpoint returns a specific shape, a specific row count is in the database.

### 1.4 Solo founder cadence assumptions

- Working alone with AI assistance (Claude Code, Cursor)
- Aim: one milestone per 1–2 calendar weeks, with M0–M5 each potentially shorter, M11 (national scrapers) potentially longer
- Total wall-clock estimate: 14–22 weeks (3.5–5.5 months) at sustainable pace

### 1.5 Parallelism notes

Solo founders should generally work sequentially, but two parallel tracks are possible if attention permits:

- **M11 (national scrapers)** can run in parallel with M9–M10 (frontend) once M3 (tariff resolver) is complete. The scrapers are mechanical and don't need decisions about UI.
- **Documentation** is continuous, not a milestone.

---

## 2. Milestone map

### 2.1 The 15 milestones

| # | Name | Phase | Estimate | Vertical-slice marker |
|---|---|---|---|---|
| M0 | Foundation | Setup | 3–5 days | Hello-world end-to-end auth working |
| M1 | Data backbone | Data | 3–5 days | HS6 + source registry queryable |
| M2 | Rule corpus | Data | 5–10 days | PSRs queryable for in-scope HS chapters |
| M3 | Tariff corpus (WITS + resolver) | Data | 5–8 days | Three-tier resolver returns rates for NGA↔GHA |
| M4 | Deterministic engine | Engine | 5–8 days | Eligibility verdict for one product |
| **M5** | **Decisions, audit, replay** | **Engine** | **3–5 days** | **VERTICAL SLICE COMPLETE** |
| M6 | Q&A service | Conversation | 5–7 days | Cited narrative answer to a curated question |
| M7 | Router | Conversation | 4–6 days | Intent classified; facts extracted with ≥95% accuracy on test set |
| M8 | Chat orchestration | Conversation | 4–6 days | SSE chat turn end-to-end against eligibility + Q&A |
| M9 | Frontend foundation | UI | 4–6 days | Auth working, case sidebar, empty chat shell |
| M10 | Chat UI | UI | 6–10 days | Cards rendering inline, citations clickable, streaming smooth |
| M11 | National scrapers | Data (broadening) | 10–18 days | All 9 national sources ingesting into Tier 1 / Tier 2 |
| M12 | Hardening | Launch prep | 4–6 days | Observability, rate limits, security pass complete |
| M13 | Demo readiness | Launch prep | 3–5 days | Golden test set passes; landing page live; demo script rehearsed |
| M14 | SaaS readiness | Launch prep | 4–7 days | Legal docs live; incident response plan; GDPR workflow; SaaS product layer complete |

### 2.2 Dependency graph

```
M0 ──────────────────────────────────┐
 │                                   │
 ▼                                   │
M1 ──┬────────────────┐              │
     │                │              │
     ▼                ▼              │
    M2               M3              │
     │                │              │
     └───────┬────────┘              │
             ▼                       │
            M4                       │
             │                       │
             ▼                       │
            M5  (VERTICAL SLICE)     │
             │                       │
             ├──────────┐            │
             ▼          ▼            │
            M6         M9 ────┐      │
             │          │     │      │
             ▼          │     │      │
            M7          │     │      │
             │          │     │      │
             ▼          │     │      │
            M8 ─────────┴──► M10     │
                              │      │
                              ▼      │
                            M11 ◄────┘   (parallel after M3)
                              │
                              ▼
                             M12
                              │
                              ▼
                             M13
                              │
                              ▼
                             M14
                              │
                              ▼
                       PILOT RECRUITMENT
```

### 2.3 Critical path

The critical path runs M0 → M1 → M3 → M4 → M5 → M7 → M8 → M10 → M12 → M13 → M14. Approximately 54–77 working days.

---

## 3. Milestone definitions

Each milestone follows the same structure: **Goal · Entrance criteria · In scope · Out of scope · Exit criteria · Risks**. Exit criteria are written as verifiable assertions, not aspirations.

---

### M0 — Foundation

**Goal:** A working empty shell of the system: repo, CI, hosting, auth, one stub endpoint, frontend deployed at afcfta.live, hello-world end-to-end through the full request path.

**Entrance criteria:**
- Domain `afcfta.live` controlled and DNS-manageable
- GitHub account with private repo created
- Vercel, Render, Supabase, Anthropic accounts created (free tiers)

**In scope:**
- Initialize FastAPI project per `architecture.md` §4.1 layout
- Initialize Next.js 15 App Router project with Tailwind + shadcn/ui scaffold
- Supabase project provisioned in EU Frankfurt; Postgres + Auth + Storage + pgvector enabled
- Alembic configured with initial empty migration
- Dockerfile for backend, deploys to Render free
- Vercel project connected, deploys frontend
- DNS: `afcfta.live` → Vercel; `api.afcfta.live` → Render
- TLS via auto-provisioned certs
- Single stub endpoint: `GET /api/v1/health` (public) returning `{"status": "ok"}`
- Single stub endpoint: `GET /api/v1/whoami` (auth required) returning the authenticated user's email
- Frontend has `/` (landing placeholder) and `/login` (Supabase Auth UI) and `/app` (auth-required) pages
- Login flow works end-to-end: user signs up → email magic link → lands on `/app` → frontend calls `/api/v1/whoami` via proxy → renders user email
- GitHub Actions CI: on push, runs lint + unit tests + builds Docker image
- Structured JSON logging with `request_id` correlation in place
- `.env.example` complete; settings module reads from env via Pydantic
- README with local-dev setup instructions
- Boundary test stub: `tests/boundaries/test_no_llm_in_deterministic.py` exists and asserts trivially (real assertions added in M4)

**Out of scope (M0):**
- Any business endpoints
- Any data tables beyond `users` and `user_profiles`
- Sentry integration (M12)
- Rate limits (M12)

**Exit criteria:**
- [ ] `curl https://api.afcfta.live/api/v1/health` returns 200 with `{"status": "ok"}`
- [ ] `curl https://afcfta.live` returns the landing placeholder
- [ ] Login → `/app` → user email displayed flow works in production
- [ ] CI green on `main`
- [ ] `pytest -q` passes locally (≥ 5 unit tests including the boundary test stub)
- [ ] `alembic upgrade head` runs cleanly against a fresh DB
- [ ] Logs in Render show structured JSON with `request_id`
- [ ] No secrets in git (verified by `gitleaks` or equivalent)

**Risks:**
- Supabase pgbouncer transaction-mode quirks bite SQLAlchemy async setup. **Mitigation:** follow the documented `statement_cache_size=0` config; test session creation explicitly.
- Render free spin-down causes flaky CI smoke tests. **Mitigation:** add a 10s warmup ping before smoke tests.

---

### M1 — Data backbone

**Goal:** The HS6 nomenclature is loaded, the source registry exists, the validation infrastructure works, and the universal staging→operational ingestion pattern is functional with one source end-to-end.

**Entrance criteria:**
- M0 exit criteria met

**In scope:**
- Alembic migration: create `source_registry`, `hs6_product`, `hs6_version_map`, all `staging.*_raw` tables structure, `staging.validation_errors`
- Supabase Storage bucket `sources` created with appropriate policies
- Implement `SourcesRepository` and `HSRepository` with CRUD methods
- Implement the universal ingestion framework (`app/services/ingestion/`):
  - `base_acquirer.py`, `base_lander.py`, `base_validator.py`, `base_normalizer.py`, `base_promoter.py`
  - These define the contracts for the five-stage pipeline
- Build the **HS2017 ingestion pipeline** end-to-end:
  - Acquirer: download UN HS2017 nomenclature
  - Lander: hash, store in `sources/hs/`, register in `source_registry`, raw rows into `staging.hs2017_raw`
  - Validator: enforce 6-digit format, chapter/heading prefix consistency
  - Normalizer: produce rows shaped for `hs6_product`
  - Promoter: insert into `hs6_product`
- Salvage script: `scripts/salvage_legacy.py` that reads legacy `hs6_product.csv` and routes through the same pipeline as a verification check
- API endpoints (read-only):
  - `GET /api/v1/sources/{source_id}` — source metadata
  - `GET /api/v1/sources/{source_id}/file` — signed URL to source file
  - `GET /api/v1/hs/{hs6_code}` — HS6 product lookup
- CLI parity: `python -m app.ingestion.run --source hs2017` works locally

**Out of scope:**
- Rule corpus (M2)
- Tariff corpus (M3)
- Status corpus (M6 timing — minimal status types only when needed)

**Exit criteria:**
- [ ] `hs6_product` table contains ≥ 5,200 HS2017 rows
- [ ] `source_registry` contains the HS2017 source row with valid checksum and storage path
- [ ] `GET /api/v1/hs/110311` returns the wheat flour product record with provenance
- [ ] `GET /api/v1/sources/{hs2017_source_id}/file` returns a signed URL that downloads the source file
- [ ] Re-running the HS2017 ingestion is a no-op (idempotency verified by test)
- [ ] All ingestion validation rules covered by unit tests (≥ 10 tests)
- [ ] Legacy salvage script runs to completion and reports `n_promoted`, `n_to_review`, `n_discarded`
- [ ] Documentation: `docs/ingestion-pipeline.md` describes the five-stage pattern

**Risks:**
- HS2017 source format may not match expected schema. **Mitigation:** the lander is permissive; the validator is strict. If the source schema differs, fix the validator/normalizer, not the lander.

---

### M2 — Rule corpus

**Goal:** Product-Specific Rules from Appendix IV are parsed, validated, and queryable; the General Rules of Origin fallback is implemented; the evidence requirement catalog is loaded.

**Entrance criteria:**
- M1 exit criteria met
- Legacy Appendix IV CSVs identified and copied into `staging.legacy_appendix_iv_*` tables for re-validation

**In scope:**
- Alembic migration: create `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability`, `evidence_requirement`
- Implement `RulesRepository` and `EvidenceRepository`
- Define the **expression grammar** for rule pathways (formal spec in `docs/concepts/expression-grammar.md`):
  - Operators: `AND`, `OR`, `NOT`
  - Atoms: `WO`, `CTH(level)`, `VNM(threshold, basis)`, `VA(threshold, basis)`, `PROCESS(pattern_id)`
  - JSON-AST representation
  - Validator
- Build the **Appendix IV ingestion pipeline**:
  - Acquirer: download Appendix IV PDF (already stored from legacy)
  - Lander: register source, store text extraction in `staging.appendix_iv_text`
  - Parser: extract rows (HS code, description, rule text)
  - Decomposer: split rules into components
  - Pathway builder: construct expression ASTs
  - Validator: confidence scoring, expression grammar validation, HS6 cross-check
  - Promoter: insert into `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability`
  - Review queue: rows with confidence < 0.85 land in `psr_review_queue` table for human review
- Salvage gate: re-validate the legacy Appendix IV parse outputs against the new schema; promote rows that pass; flag rows that fail
- Hand-audit gate: sample 30 random promoted rules and manually verify against the source PDF; if pass rate < 90%, halt and re-parse
- Build the **General Rules of Origin loader**:
  - Manual encoding of Annex 2 cross-cutting rules (cumulation, tolerance, minimal operations) as deterministic logic in `general_origin_rules_service.py`
  - Each rule documented with source citation
- Build the **evidence requirement catalog**:
  - Manual encoding of evidence requirements per rule type per corridor (or null for universal)
  - Source citations for each requirement
- API endpoints:
  - `GET /api/v1/rules?hs6={code}` — PSR lookup
  - `GET /api/v1/evidence?rule_type={t}&corridor={iso-iso}` — evidence lookup

**Out of scope:**
- Status assertions (M6 — added when narrative Q&A needs them)
- Rule changes / amendments handling (post-v0.1)

**Exit criteria:**
- [ ] `psr_rule` contains ≥ 300 rules covering chapters 01–24, 25–40, 41–43, 50–63, 72–83, 84–85 (the realistic pilot product range)
- [ ] Every promoted rule has at least one valid `eligibility_rule_pathway` row with a parseable expression AST
- [ ] Every HS6 in the pilot product set has an applicable rule (direct or via fallback)
- [ ] `evidence_requirement` covers all 5 rule types with at least one entry per type
- [ ] `GET /api/v1/rules?hs6=110311` returns the wheat flour PSR with verbatim text and source citation
- [ ] Hand-audit pass rate ≥ 90%
- [ ] Expression grammar validator unit tests cover all operator combinations (≥ 25 tests)
- [ ] Sample of 5 known-correct golden cases (HS6 + facts → expected pathway match) pass

**Risks:**
- Legacy parse quality below salvage threshold. **Mitigation:** plan calls for re-parse from PDF if salvage rate < 70%. Budget extra 5 days for this contingency.
- Expression grammar misses a real-world rule shape. **Mitigation:** start with the 5 most common patterns, extend as encountered.

---

### M3 — Tariff corpus (WITS + resolver)

**Goal:** WITS data is ingested for all pilot countries, the three-tier tariff resolver is implemented, and tariff lookups work for at least the NGA↔GHA corridor end-to-end.

**Entrance criteria:**
- M1 exit criteria met
- (M2 not strictly required, but rule corpus is useful for end-to-end validation)

**In scope:**
- Alembic migration: create `tariff_rate`, `tariff_resolution_log`
- Implement `TariffsRepository`
- Build the **WITS ingestion pipeline**:
  - Acquirer: SDMX API client for WITS (one Python module)
  - Lander: per-corridor pull, store raw response in `sources/wits/{date}/`, raw rows into `staging.wits_raw`
  - Validator: HS6 format, country code ISO-3, rate range, year sanity
  - Normalizer: produce rows shaped for `tariff_rate` with correct `source_tier` and `regime`
  - Promoter: insert into `tariff_rate`
- Implement the **three-tier resolver** in `tariff_resolution_service.py`:
  - The algorithm from Data Strategy §5.4
  - The `lookup_applicable_rta` helper using the country/RTA mapping in `app/core/countries.py`
  - Returns `TariffResolution` with full fallback chain
- Implement `RtaService` / country-RTA mapping from PRD §7.2 and Data Strategy §5.4
- API endpoint: `GET /api/v1/tariffs?hs6={code}&exporter={iso}&importer={iso}&year={year}`
- Resolution logging: every resolution writes a row to `tariff_resolution_log`

**Out of scope:**
- National scrapers (M11)
- WTO TDF cross-check (M11)
- Status assertions overlay (M6)

**Exit criteria:**
- [ ] `tariff_rate` contains MFN rates for all 9 v0.1 countries (NGA, GHA, CIV, SEN, KEN, TZA, UGA, RWA, ZAF)
- [ ] `tariff_rate` contains ECOWAS CET rates for all 4 ECOWAS pilot members
- [ ] `tariff_rate` contains EAC CU rates for all 5 EAC pilot members
- [ ] `tariff_rate` contains SACU rates for ZAF
- [ ] `GET /api/v1/tariffs?hs6=110311&exporter=GHA&importer=NGA&year=2026` returns a Tier 2 ECOWAS CET response with full fallback_chain
- [ ] `GET /api/v1/tariffs?hs6=110311&exporter=ZAF&importer=NGA&year=2026` returns a Tier 3 MFN response with `implication: "afcfta_preference_not_yet_usable"`
- [ ] Idempotency: re-running WITS ingestion is a no-op
- [ ] Resolver unit tests: ≥ 20 tests covering all 13 corridors with at least one case each
- [ ] Resolver fallback chain assertions: 100% of responses include a non-null `fallback_chain` array

**Risks:**
- WITS SDMX API rate limits or schema variance per country. **Mitigation:** retry with backoff; per-country pull granularity isolates failures.
- Some pilot countries' regional preferences are not in WITS. **Mitigation:** acceptable; resolver falls back to MFN with honest annotation.

---

### M4 — Deterministic engine

**Goal:** The eligibility engine evaluates a complete deterministic decision: rule resolution, expression evaluation against facts, status overlay, full structured response. No LLM calls. Boundary enforced.

**Entrance criteria:**
- M2 exit criteria met
- M3 exit criteria met

**In scope:**
- Implement `FactNormalizationService`:
  - Validates raw facts against `app/core/fact_keys.py` registry
  - Returns `NormalizedFactSet` with type-checked values
- Implement `RuleResolutionService`:
  - Returns applicable rules for an HS6 in priority order (direct > inherited from heading > inherited from chapter > general fallback)
- Implement `ExpressionEvaluator`:
  - Pure function over expression AST + fact set
  - Returns `EvaluationResult` with satisfied/failed/insufficient and reason codes
  - Handles all atom types and operators
- Implement `GeneralOriginRulesService`:
  - Cumulation logic (originating materials from other AfCFTA members count as originating)
  - Tolerance (de minimis) logic
  - Minimal operations exclusions
- Implement `StatusService`:
  - Reads `status_assertion` and overlays `rule_status`, `tariff_status`, `corridor_status` on a decision
  - For M4, since `status_assertion` may be sparsely populated, default to `rule_status: "agreed"` where no assertion exists
- Implement `EligibilityService.evaluate()`:
  - Top-level orchestration: normalize facts → resolve rules → evaluate pathways in priority order → apply general rules fallback if needed → overlay status → return structured result
  - Returns `EligibilityDecision` with full audit trail (which rule, which pathway, which facts consulted, which failed)
- **Activate the deterministic boundary enforcement** (`tests/boundaries/test_no_llm_in_deterministic.py`):
  - Walks every module in `app/services/deterministic/`
  - Asserts no forbidden imports
  - CI fails on violation

**Out of scope:**
- Decision persistence (M5)
- Replay (M5)
- Tariff embedded in eligibility response (already from M3, just composed in)
- Evidence embedded in eligibility response (composed from `EvidenceService` in M2)

**Exit criteria:**
- [ ] `EligibilityService.evaluate()` returns a structured decision for HS 110311 + GHA exporter + NGA importer + minimal facts
- [ ] All five pathway types (WO, CTH, VNM, VA, PROCESS) have ≥ 2 unit tests each (≥ 10 evaluator tests minimum)
- [ ] Combined expressions (AND, OR) tested with ≥ 5 tests
- [ ] General rules fallback tested with ≥ 3 tests
- [ ] Cumulation tested with ≥ 2 tests
- [ ] Tolerance tested with ≥ 2 tests
- [ ] Boundary test passes: `pytest tests/boundaries -v` shows no LLM imports in deterministic services
- [ ] Hermetic context test: a deliberate `httpx.get()` call inside `EligibilityService.evaluate()` raises an assertion failure
- [ ] **End-to-end smoke**: a Python script that constructs a minimal fact set, calls `EligibilityService.evaluate()`, and asserts a specific verdict for a curated case passes

**Risks:**
- Expression evaluator complexity creep. **Mitigation:** the grammar is closed (5 atoms, 3 operators); refuse to extend it without a real-world rule that requires it.
- General rules logic ambiguity (cumulation interpretation varies). **Mitigation:** encode the literal text of Annex 2; defer interpretive edge cases to documented review queue.

---

### M5 — Decisions, audit, replay (VERTICAL SLICE COMPLETE)

**Goal:** Every eligibility evaluation is persisted; every decision is byte-replayable; audit trail is queryable. **End of M5: a single corridor + product works end-to-end through `POST /api/v1/decisions` with full persistence and replay verification.**

**Entrance criteria:**
- M4 exit criteria met

**In scope:**
- Alembic migration: create `cases`, `case_facts`, `case_documents`, `decisions`, `decision_evaluations`, `audit_log`, `api_keys` (the `users` and `user_profiles` tables already exist from M0)
- Implement `UsersRepository`, `CasesRepository`, `FactsRepository`, `DecisionsRepository`, `AuditRepository`
- Implement `CasesService` with CRUD: create, list, get, update title/summary, soft delete
- Implement `AuditService`:
  - `persist_decision(decision)` writes `decisions` + `decision_evaluations` rows + `audit_log` entry
  - `replay(decision_id)` retrieves the decision, reconstructs the exact fact set + rule version + tariff_rate, re-runs the engine, asserts byte-identical `outcome_hash`
- API endpoints:
  - `POST /api/v1/cases` — create
  - `GET /api/v1/cases` — list user's cases
  - `GET /api/v1/cases/{case_id}` — get
  - `PATCH /api/v1/cases/{case_id}` — update
  - `DELETE /api/v1/cases/{case_id}` — soft delete
  - `GET /api/v1/cases/{case_id}/facts` — active fact set
  - `POST /api/v1/cases/{case_id}/facts` — add fact (creates row)
  - `PATCH /api/v1/cases/{case_id}/facts/{fact_id}` — supersede (creates new row)
  - `POST /api/v1/cases/{case_id}/decisions` — **the headline endpoint**: takes a decision request, runs the engine, persists, returns
  - `GET /api/v1/decisions/{decision_id}` — get
  - `POST /api/v1/decisions/{decision_id}/replay` — re-run and verify
  - `GET /api/v1/decisions/{decision_id}/trace` — full evaluation trace
- Daily replay job (manual-trigger CLI in v0.1; scheduled later): picks 100 random recent decisions, replays each, alerts on mismatch
- `POST /auth/sync` endpoint for first-time user setup

**Out of scope:**
- Chat orchestration (M8)
- Q&A (M6)
- Frontend (M9–M10)

**Exit criteria:**
- [ ] **Vertical slice end-to-end**: a curl script signs in (Supabase magic link via test endpoint), creates a case, adds facts, posts a decision, retrieves the decision, replays it, and verifies byte-identical output
- [ ] `POST /api/v1/cases/{case_id}/decisions` for HS 110311 / GHA→NGA returns the structured eligibility + tariff + evidence response per Architecture §9.5
- [ ] `decisions` table contains the persisted decision with non-null `fact_set_hash`, `outcome_hash`, `rule_version_used`
- [ ] `POST /api/v1/decisions/{id}/replay` returns `{"replay_status": "success", "outcome_match": true}` for the persisted decision
- [ ] `audit_log` row written for the decision
- [ ] Soft-deleting a case does not delete its decisions; decisions remain queryable via decision ID
- [ ] Fact supersession: PATCHing a fact inserts a new row; the **old** row is updated with `superseded_at = now()` and `superseded_by` pointing to the **new** row's `fact_id`. The new row has `superseded_at IS NULL` and `superseded_by IS NULL`. The old row remains queryable for audit
- [ ] Authorization tests: user A cannot access user B's case (≥ 5 tests)
- [ ] Test coverage on `services/` ≥ 80%

**Risks:**
- Replay byte-mismatch from non-determinism leak (e.g., `datetime.now()` in evaluation). **Mitigation:** the boundary test catches `datetime.now()` in deterministic services; replay test catches anything missed.
- Soft-delete semantics get confusing. **Mitigation:** explicit policy in `cases_service.py` documented inline; integration test covers all CRUD permutations with delete.

**🎯 Vertical slice marker:** At end of M5, a non-frontend test suite proves the entire deterministic path works for a single corridor and product through the partner-API entrypoint. From here, every subsequent milestone broadens or thickens, but the architecture is proven.

---

### M6 — Q&A service

**Goal:** The narrative Q&A service ingests legal documents, retrieves relevant chunks, composes cited answers, and refuses eligibility questions.

**Entrance criteria:**
- M5 exit criteria met

**In scope:**
- Alembic migration: create `qa_chunk`, `qa_query_log`, `status_assertion` (now needed for context)
- Implement `QARepository`, `StatusRepository`
- Choose embedding model: `BAAI/bge-m3` (multilingual, 1024-dim) for v0.1
- Build the **Q&A corpus ingestion pipeline**:
  - Acquirer: list of source PDFs from Data Strategy §8.2
  - Lander: store PDFs, register sources
  - Chunker: ≈500-token chunks with 100-token overlap, respecting document structure
  - Embedder: generate vectors using `bge-m3`
  - Promoter: insert into `qa_chunk` with `embedding`, `source_id`, `document_section`, context
- Implement `AnthropicClient` wrapper in `app/services/llm/`:
  - Streaming and non-streaming
  - Per-request token cap
  - Per-day spend cap (env-configured, default $5/day for v0.1)
  - Logging of every call with cost estimate
- Implement `QAService.query(question, case_context)`:
  - Embed the question
  - Retrieve top-K chunks via pgvector cosine similarity (K=8 default)
  - Compose answer via Claude Sonnet 4.6 with system prompt enforcing:
    - Cite every claim with `[source_id:section]` notation
    - Refuse eligibility / tariff / evidence questions with explicit redirect text
    - Stay within retrieved chunks; do not invent
  - Log query + retrieved chunks + answer to `qa_query_log`
- Status corpus ingestion (basic):
  - Manual seeding of `status_assertion` for ≥ 50 high-importance assertions (rule statuses, schedule deposit statuses for pilot corridors)
  - Full automated polling deferred to post-pilot
- API endpoints:
  - `POST /api/v1/qa/query` — direct Q&A (non-streamed first, streamed in M8)
  - `GET /api/v1/qa/chunks/{chunk_id}` — retrieve a chunk by ID for citation rendering

**Out of scope:**
- Router (M7) — Q&A is callable directly in M6; routing comes in M7
- Streaming (M8 adds it on top)

**Exit criteria:**
- [ ] `qa_chunk` contains ≥ 3,000 chunks across the indexed pilot corpus
- [ ] `POST /api/v1/qa/query` with question "How does cumulation work under AfCFTA?" returns an answer with ≥ 2 inline citations resolving to real chunks
- [ ] Refusal test: query "Does my shea butter qualify?" returns the standard refusal-and-redirect response, not an eligibility verdict
- [ ] 20 curated test questions return acceptable answers (manual eval, scored by hand-written rubric in `tests/qa/golden_questions.yaml`)
- [ ] Daily cost cap honored: a forced overrun test triggers a graceful 503 with message
- [ ] Retrieval latency p95 < 500 ms (excluding LLM composition)

**Risks:**
- Embedding model performance variable on French content. **Mitigation:** `bge-m3` is multilingual; if quality is poor, swap to OpenAI text-embedding-3-large later (model swap is a re-embed, not a schema change).
- LLM hallucinates citations. **Mitigation:** post-composition validator verifies every cited `source_id:section` resolves; invalid citations trigger retry with stricter prompt.

---

### M7 — Router

**Goal:** Natural-language input is classified to intent and dispatched to the right service(s) with correct fact extraction.

**Entrance criteria:**
- M5 exit criteria met (deterministic services available to dispatch to)
- M6 exit criteria met (Q&A available to dispatch to)

**In scope:**
- Implement `RouterService.classify(message, case_context)` in `app/services/llm/router_service.py`
- Intent taxonomy frozen per Architecture §8.3
- Fact extraction per Architecture §8.4 (12 fact keys for v0.1)
- Use Claude Haiku 4.5 for classification (low latency, low cost)
- Output: `RoutedTurn` Pydantic model
- Build a **router test set** in `tests/router/golden_turns.yaml`:
  - ≥ 60 turns covering all 11 intents
  - Each turn labeled with expected intent + expected extracted facts
- Test gates:
  - Classification accuracy ≥ 95% on the test set
  - Fact extraction precision ≥ 90% (no false positives that contaminate fact set)
  - Fact extraction recall ≥ 80% (most intended facts caught)
- Implement fallback rule-based classifier in `router_fallback.py`:
  - Regex patterns for common phrasings
  - Used when Claude API is unavailable or returns low confidence
- Implement dispatch logic per Architecture §8.5
- Logging: every routed turn writes to a router-specific log including raw input, extracted intent, dispatch plan

**Out of scope:**
- Composition (M8)
- Chat endpoint (M8)
- Multilingual routing (English only in v0.1; French routing post-pilot)

**Exit criteria:**
- [ ] Router classifies all 60 test turns with ≥ 95% accuracy
- [ ] Fact extraction precision ≥ 90% on the test set
- [ ] Fact extraction recall ≥ 80% on the test set
- [ ] Fallback classifier covers ≥ 70% of common phrasings (tested separately)
- [ ] Router latency p95 < 1.5 s (Claude Haiku call)
- [ ] Refusal test: classification_help intent ("what's the HS code for shea butter?") routes to polite refusal, not eligibility

**Risks:**
- Intent classification quality varies on phrasings not in test set. **Mitigation:** the test set evolves; M13 hardening expands it before pilot.
- LLM call cost or latency degrades chat UX. **Mitigation:** Haiku is cheap and fast; fallback to rule-based if Haiku is down.

---

### M8 — Chat orchestration

**Goal:** A user can POST a chat turn and receive a streamed SSE response orchestrating router → deterministic service(s) and/or Q&A → composer, with all turns persisted to `case_messages`.

**Entrance criteria:**
- M5 exit criteria met
- M6 exit criteria met
- M7 exit criteria met

**In scope:**
- Alembic migration: create `case_messages`
- Implement `MessagesRepository`
- Implement `ComposerService` in `app/services/llm/composer_service.py`
- Implement `ChatService.process_turn(case_id, message, user_id) -> AsyncIterator[TurnEvent]`:
  - Persist user message
  - Call `RouterService.classify`
  - Update fact store with extracted facts (with provenance `extracted_from_chat`)
  - Execute dispatch plan: call deterministic services and/or Q&A
  - For deterministic results: emit `card` event with structured payload
  - For Q&A: stream `composition_chunk` events
  - Use Claude Sonnet 4.6 for composition wrap-around with strict prompt: never paraphrase the card, never contradict the verdict, always preserve citations
  - Persist assistant message with structured `content_blocks` and references to `decision_id` / `qa_query_id`
  - Emit `turn_completed` event
- API endpoint: `POST /api/v1/chat/turn` returning SSE stream per Architecture §9.2
- API endpoints:
  - `GET /api/v1/chat/threads` — list user's threads (= cases)
  - `GET /api/v1/chat/threads/{case_id}/messages` — load messages
- Composition validator: a post-stream check that asserts the composed text does not contradict the structured card (sample-tested, alerts on drift)
- New-case auto-creation: if `POST /chat/turn` is called with `case_id: null`, create an untitled case and bind the turn to it
- Multi-turn fact accumulation tested: across 5 turns, facts accumulate correctly into the case

**Out of scope:**
- Frontend chat UI (M10)
- Chat thread history search (post-pilot)

**Exit criteria:**
- [ ] `POST /api/v1/chat/turn` with "does my wheat flour from Ghana qualify for preferential entry to Nigeria?" returns an SSE stream containing: `routed`, `facts_updated`, `card` (eligibility), `composition_chunk` (multiple), `citations`, `turn_completed`
- [ ] The `card` event payload matches the response shape from `POST /cases/{id}/decisions`
- [ ] User message + assistant message + facts persisted; subsequent `GET /chat/threads/{case_id}/messages` returns them in order
- [ ] 5-turn integration test: each turn correctly accumulates facts; final turn shows complete fact set
- [ ] SSE stream ends within 8 seconds for a typical eligibility query (router < 1.5s + engine < 0.5s + composition stream)
- [ ] Chat-related tests ≥ 15

**Risks:**
- Composition LLM contradicts the card (e.g., says "doesn't qualify" when card says eligible). **Mitigation:** composition validator + strict system prompt + post-stream sample check.
- SSE buffering issues on Render or Vercel proxy. **Mitigation:** test SSE end-to-end in production-equivalent environment before declaring exit.

---

### M9 — Frontend foundation

**Goal:** The Next.js app has authentication working, a case sidebar, an empty chat shell, and case management UI. No chat content yet — that's M10.

**Entrance criteria:**
- M5 exit criteria met (cases API exists)

**In scope:**
- Next.js App Router structure per Architecture §10.2
- Supabase Auth integration (`@supabase/ssr`) with magic-link email + OAuth (Google)
- Layout structure: `(app)/layout.tsx` with `CaseSidebar` (left) + main panel
- Pages:
  - `/` landing (placeholder, polished version in M13)
  - `/login` Supabase Auth UI
  - `/app` default landing for authenticated users (redirects to `/chat`)
  - `/chat` empty chat shell
  - `/chat/[caseId]` case-bound chat shell
  - `/cases` case list
  - `/cases/[caseId]` case detail page (facts, decisions, documents)
- Components:
  - `CaseSidebar` — list cases, "new case" button, active case highlight
  - `NewCaseButton` — creates untitled case, navigates to it
  - `FactPanel` — renders fact set
  - `EmptyState` — placeholder for empty chat
- Server-side proxy routes: `/app/api/v1/[...path]/route.ts` forwards to FastAPI with Bearer token from Supabase cookie
- Lint rule: no business logic in `app/(app)/` or `components/` (manual review for now; ESLint rule deferred)
- Tailwind theme tokens defined (colors, typography per shadcn defaults; brand customization in M13)
- Mobile responsive: sidebar collapses to drawer on < 768px

**Out of scope:**
- Chat thread rendering (M10)
- Cards (M10)
- Citations UI (M10)
- Polished landing page (M13)

**Exit criteria:**
- [ ] User signs in via magic link, lands on `/app` → `/chat` → sees empty case sidebar
- [ ] Clicking "New Case" creates an untitled case, navigates to `/chat/{caseId}`, shows in sidebar
- [ ] `/cases/{caseId}` shows the case's fact panel (empty initially) and an empty decisions list
- [ ] PATCHing case title from UI updates the sidebar entry
- [ ] Soft-deleting a case removes it from sidebar
- [ ] Mobile responsive at 375px, 768px, 1280px
- [ ] No business logic in frontend (manual review checklist filled out)
- [ ] Frontend deployed to Vercel preview on every PR; production deploy on `main`

**Risks:**
- Supabase Auth SSR cookie patterns are tricky with App Router. **Mitigation:** follow the Supabase docs verbatim; isolate auth in `lib/supabase/` with documented patterns.

---

### M10 — Chat UI

**Goal:** The chat interface renders SSE streams from `/chat/turn`, displays rich cards inline, supports interactive citations, and feels smooth.

**Entrance criteria:**
- M8 exit criteria met (SSE chat endpoint working)
- M9 exit criteria met (frontend shell exists)

**In scope:**
- Components:
  - `ChatThread` — renders messages in order
  - `MessageBubble` — user vs assistant styling
  - `EligibilityCard` — verdict header, pathway block, evidence block, constraints block, audit footer
  - `TariffCard` — standard variant + `GapHonestVariant` for Tier 3-only states
  - `EvidenceChecklist` — required + optional documents with download/preview
  - `ConstraintsCard` — status overlay
  - `CitationLink` — inline pill, clickable
  - `SourceDrawer` — side drawer with source metadata + PDF iframe
  - `StreamedText` — token-by-token streaming with citation pill insertion at end
  - `ChatInputBar` — multiline input with Enter-to-send, Shift+Enter for newline
- SSE consumption logic in `lib/chat/stream.ts`:
  - Connect to `/api/v1/chat/turn` SSE
  - Dispatch events to React state updates
  - Handle reconnection on network blips
  - Render cards as components mount-on-event
- Multi-turn UX:
  - New facts added via chat reflect immediately in `FactPanel`
  - Facts can be edited from the panel; updates POST to `/cases/{id}/facts/{fact_id}` with PATCH
- Decision history: `/cases/{caseId}` page shows all decisions on the case with replay button
- Empty state: helpful prompt suggestions ("Try asking about a product", with 3 example chips)
- Loading states: skeleton card while engine runs
- Error states: friendly messages with retry

**Out of scope:**
- French language UI (post-pilot)
- Real-time multi-user collaboration (post-v0.1)
- Voice input (out of vision scope)

**Exit criteria:**
- [ ] User types "does my wheat flour from Ghana qualify for entry to Nigeria?" → eligibility card renders inline within 5 seconds → composition text streams beneath → citations appear as clickable pills
- [ ] Clicking a citation opens `SourceDrawer` with source metadata and PDF preview
- [ ] Multi-turn: typing "what about $50,000 value?" updates facts and re-runs eligibility automatically
- [ ] ZAF-NGA test: typing "tariff for HS 110311 from South Africa to Nigeria" renders `TariffCard.GapHonestVariant` showing Tier 3 MFN with explanatory copy
- [ ] Streaming feels smooth: no visible jitter, tokens render at < 200ms intervals
- [ ] Mobile usable at 375px width
- [ ] Decisions list on `/cases/{caseId}` renders all decisions with timestamps, verdicts, replay button
- [ ] Replay button on a past decision shows success indicator on byte-identical match

**Risks:**
- SSE rendering complexity. **Mitigation:** start with non-streamed proof, add streaming once basic flow works.
- Card design takes longer than expected. **Mitigation:** shadcn/ui defaults + Tailwind; resist custom design polish until M13.

---

### M11 — National scrapers (data broadening)

**Goal:** Tariff coverage for the 13 corridors is broadened beyond WITS by ingesting national customs publications. **This milestone can run in parallel with M9–M10.**

**Entrance criteria:**
- M3 exit criteria met (tariff schema and resolver in place)

**In scope:**
- Build 9 scrapers (one per pilot country source per Data Strategy §5.2.3):
  1. SARS (South Africa) — XML-based, easiest
  2. KRA (Kenya) — web search
  3. RRA (Rwanda) — web lookup
  4. URA (Uganda) — PDF + web
  5. TRA (Tanzania) — PDF
  6. NCS (Nigeria) — PDF (hardest; budget extra time)
  7. GRA / ICUMS (Ghana) — web lookup
  8. DGD (Côte d'Ivoire) — French PDF
  9. DGD (Senegal) — French PDF
- Each scraper:
  - Lives in `app/services/ingestion/scrapers/{country}.py`
  - Follows the universal acquire→land→validate→normalize→promote pattern
  - Promotes into `tariff_rate` with `source_tier=1` for AfCFTA-implemented rates and `source_tier=2` for regional regime cross-checks
  - Has its own unit tests (≥ 5 per scraper) using fixture HTML/PDF samples
  - Has its own GitHub Actions cron job (quarterly initially)
- WTO TDF cross-check ingestion (added here for completeness):
  - Quarterly pull of WTO MFN data
  - Cross-validate against WITS Tier 3 rates
  - Deltas above 2% logged as `source_quality_log` rows
- Source quality dashboard data: aggregate cross-check metrics surfaced via admin endpoint

**Out of scope:**
- Real-time scraper monitoring (post-pilot)
- Auto-recovery from source schema changes (post-pilot — manual fix workflow for v0.1)

**Exit criteria:**
- [ ] All 9 national scrapers complete at least one successful production run
- [ ] `tariff_rate` contains ≥ 1,000 HS6 lines per pilot importer country (combining WITS + national)
- [ ] Tier 1 coverage achieved for at least 3 corridors (any 3)
- [ ] WTO TDF ingestion completes; cross-check report shows < 2% disagreement with WITS on overlapping lines (or documented exceptions)
- [ ] Each scraper has ≥ 5 unit tests covering happy path + 2 failure modes
- [ ] Salvage report generated showing per-source row counts and validation pass rates

**Risks:**
- Source format changes mid-build. **Mitigation:** scrapers are isolated; one failure does not block others. Manual-fix workflow documented.
- Anti-bot measures on some sites. **Mitigation:** respect robots.txt; rate-limit requests; if blocked, document and accept WITS-only Tier 2 for that country in v0.1.
- Time overrun. **Mitigation:** the milestone is parallelizable with frontend; budget 18 days but accept partial completion if 7 of 9 scrapers ship cleanly. Missing scrapers degrade gracefully to WITS Tier 2/3.

---

### M12 — Hardening

**Goal:** The system is observable, secure, rate-limited, and resilient to common failure modes. Pre-pilot polish.

**Entrance criteria:**
- M10 exit criteria met
- M11 sufficiently complete (≥ 7 of 9 scrapers shipped)

**In scope:**
- Sentry integration (frontend + backend) per Architecture §14.3
- Rate limiting per Architecture §11.4 (in-memory limiter for v0.1)
- Security pass:
  - All endpoints reviewed for authorization (no IDOR vulnerabilities)
  - SQL injection audit (parameterized queries everywhere — verify by review + bandit)
  - Secret scan in CI (gitleaks)
  - HTTPS enforced everywhere
  - CORS policy explicitly configured
  - Content Security Policy headers
  - Auth flow penetration test (manual: try expired tokens, malformed JWTs, IDOR)
- Observability:
  - `request_id` correlation verified in all log paths
  - Metrics endpoint live at `/api/v1/metrics`
  - Admin data-quality dashboard built
- Error envelope verified consistent across all endpoints
- Backup & restore tested:
  - Supabase auto-backup verified
  - Restore-from-backup runbook documented
- Migration safety:
  - All migrations tested with rollback
  - Production deploy includes migrate-then-deploy sequence
- Hosting upgrade preparation:
  - Cost projection for paid tier
  - Render paid plan or Fly.io paid plan selected
  - Migration runbook for Supabase paid (when needed)
- Documentation:
  - `docs/runbook.md` — common ops scenarios
  - `docs/security.md` — security model
  - `docs/observability.md` — what to look at when something breaks
  - `docs/api/` — auto-generated OpenAPI + curated examples

**Out of scope:**
- Multi-region deployment (post-pilot)
- Webhook notifications (post-pilot)
- Performance optimization beyond reasonable defaults (no p99 targets in v0.1)

**Exit criteria:**
- [ ] Sentry receives a deliberately triggered error with full context including `request_id` and user_id
- [ ] Rate limit test: 11 rapid requests to `/cases/{id}/decisions` triggers 429 with `Retry-After`
- [ ] Authorization test: user A's session cannot retrieve user B's case (verified for all endpoints)
- [ ] CSP headers present on all frontend responses
- [ ] CORS rejects requests from unconfigured origins
- [ ] Daily decision replay job triggered manually; reports 100% success on a sample of 100
- [ ] Admin data-quality dashboard renders metrics from Architecture §14.4
- [ ] Backup restore drill: restore last night's backup to a scratch DB, verify data integrity
- [ ] Migration rollback drill: apply a test migration, roll back, verify schema and data unchanged
- [ ] All runbook scenarios documented and reviewed

**Risks:**
- Hardening reveals architectural gaps requiring rework. **Mitigation:** the boundary tests and replay machinery from M4–M5 catch most issues earlier; M12 should mostly find peripheral issues.

---

### M13 — Demo readiness

**Goal:** AIS is presentable, the demo runs cleanly, the landing page is polished, and pilot recruitment is unblocked.

**Entrance criteria:**
- M12 exit criteria met

**In scope:**
- **Golden test set**:
  - ≥ 50 hand-curated cases spanning all 5 pathways and all 13 corridors
  - Each case: HS6 + facts + expected verdict + expected pathway + expected tariff tier
  - Stored in `tests/golden/cases/*.yaml`
  - CI runs the full golden suite on every PR; failures block merge
- **Demo script**: `docs/demo-script.md`
  - 10-minute guided demo
  - Covers exporter happy path, officer audit path, analyst scenario query, ZAF-NGA gap-honest moment, multi-turn case
  - Specific clicks, specific text-to-type, specific outcomes to highlight
  - Rehearsed by the founder in a recording
- **Landing page polish**:
  - Hero: clear value proposition
  - 3-section explainer: what it does, who it's for, how it works
  - Sample card visualization
  - "Try a demo case" call-to-action (pre-seeded case loads in chat)
  - Pilot interest form (`/pilot`) with corridor selector and persona selector
  - Footer: about, contact, sources, privacy
- **Hosting upgrade**: migrate Render free → paid always-on; migrate Supabase free → paid if usage trends require
- **Demo data preparation**:
  - Pre-seeded "demo case" with realistic facts that walks through a happy path
  - Curated example questions visible in empty chat state
- **Recruitment materials**:
  - 5-minute demo video recorded and embedded on landing page
  - 1-page PDF brief for cold outreach
  - Outreach list: 30 SME exporters, 15 customs brokers, 5 policy contacts (compiled, not contacted yet)
- **Final polish**:
  - Visual design pass on all rendered cards
  - Copy review on all user-facing text
  - Empty states polished
  - Error messages reviewed for clarity
  - Loading states feel intentional

**Out of scope:**
- Actual pilot user recruitment (next phase, after v0.1 declared done)
- French translation (post-pilot)
- Marketing campaign (post-pilot)

**Exit criteria:**
- [ ] Golden test suite (≥ 50 cases) passes 100% in CI
- [ ] Demo script rehearsed in a recorded run; full 10-min flow works without intervention
- [ ] Landing page live at `afcfta.live` with hero, explainer, sample card, demo CTA, pilot form
- [ ] Demo video (5 min) embedded on landing page
- [ ] Hosting on always-on tier; production health check stable for 7 consecutive days
- [ ] Pilot interest form captures submissions to a database table
- [ ] All three personas can complete their core journey end-to-end without engineer support (verified by walkthroughs with a non-engineer reviewer)
- [ ] No P0 or P1 bugs in the issue tracker
- [ ] Status page published at `status.afcfta.live` (or equivalent)
- [ ] Recruitment outreach list compiled (30 + 15 + 5 contacts with channel and pitch noted)

**Risks:**
- Demo script reveals UX gaps requiring re-work. **Mitigation:** dry-run the demo at end of M10, not just M13; backlog UX issues earlier.
- Cost ramp on hosting upgrade exceeds expectations. **Mitigation:** the projected ~$35/mo floor is well within budget; if Anthropic API costs spike during demo prep, tighten daily caps.

---

### M14 — SaaS readiness (pilot-blocking)

**Goal:** Close the gap between "the code works" and "this is a SaaS product people can safely use." Add the legal, operational, and continuity layer required before real users sign up.

**Entrance criteria:**
- M13 exit criteria met (demo-ready system live at `afcfta.live`)
- All M11 and M12 exit criteria met
- The system is functionally complete for pilot use — M14 adds the legal, operational, and continuity layer

**In scope:**
- **Legal documents** (draft quality — legal review flagged as human action):
  - Terms of Service rendered at `afcfta.live/terms`
  - Privacy Policy rendered at `afcfta.live/privacy`
  - Acceptable Use Policy rendered at `afcfta.live/acceptable-use` (or incorporated into ToS)
  - Cookie/consent banner functional on all pages
  - Source data attribution page rendered at `afcfta.live/sources`
- **User feedback**:
  - In-app feedback button wired in chat UI with context-rich payload (case ID, message ID, user persona)
- **Operational readiness**:
  - Incident response plan documented
  - SLA definition published
  - Monitoring escalation runbook documented
  - Corpus update notification design documented
  - Bus factor emergency operations guide written (stored outside git)
  - Secret inventory and rotation procedure documented
- **Data protection**:
  - GDPR data subject request (DSR) workflow documented
  - Admin erasure script functional

**Out of scope:**
- Payment integration, subscription schema, or usage metering (post-pilot)
- Formal legal review (human action, not code)
- Multi-region data residency (post-pilot)

**Exit criteria:**
- [ ] Terms of Service rendered at `afcfta.live/terms`
- [ ] Privacy Policy rendered at `afcfta.live/privacy`
- [ ] Acceptable Use Policy rendered at `afcfta.live/acceptable-use` or incorporated into ToS
- [ ] Cookie/consent banner functional on all pages
- [ ] Source data attribution page rendered at `afcfta.live/sources`
- [ ] In-app feedback button wired in chat UI with context-rich payload
- [ ] Incident response plan documented
- [ ] SLA definition published
- [ ] Monitoring escalation runbook documented
- [ ] Corpus update notification design documented
- [ ] Bus factor emergency operations guide written (stored outside git)
- [ ] Secret inventory and rotation procedure documented
- [ ] GDPR DSR workflow documented with admin erasure script functional

**Risks:**
- Legal documents require professional review before pilot launch. **Mitigation:** draft documents early in M14; flag legal review as a parallel human workstream that must complete before pilot users are onboarded.
- Scope creep from SaaS checklist items that are not pilot-blocking. **Mitigation:** non-pilot-blocking items are explicitly deferred to post-pilot backlog; only items from `saas_launch_gap_analysis.md` classified as pilot-blocking are in scope.

---

## 4. Cross-cutting workstreams

These are not milestones but continuous activities that span the build.

### 4.1 Documentation

- Every milestone updates relevant docs as part of its definition of done.
- API docs are auto-generated from OpenAPI; curated examples maintained in `docs/api/examples/`.
- Concept docs (`docs/concepts/`) explain expression grammar, tariff resolution, fact registry, etc.
- Setup docs (`docs/dev/`) maintain local-dev parity with prod.

### 4.2 Test coverage

- Target: ≥ 85% on `services/`, ≥ 70% overall.
- New code without tests does not merge.
- Integration tests use Supabase local containers (or scratch project) for realism.
- The boundary test (`tests/boundaries/`) and the golden test set (`tests/golden/`) gate every PR after their respective milestones.

### 4.3 Cost monitoring

- Weekly check on Anthropic API spend during build (likely < $5/week pre-pilot).
- Monthly Supabase, Vercel, Render usage check.
- Hard daily LLM cap (configurable; default $5/day in v0.1).

### 4.4 Backlog discipline

- A `BACKLOG.md` at repo root captures items that are explicitly deferred from the current milestone.
- Items get tagged with the milestone they should be addressed in (or "post-v0.1").
- Reviewed at start of each milestone.

---

## 5. Schedule estimate

| Phase | Milestones | Optimistic | Realistic | Pessimistic |
|---|---|---|---|---|
| Setup | M0 | 3 days | 5 days | 7 days |
| Data substrate | M1, M2, M3 | 13 days | 21 days | 30 days |
| Engine | M4, M5 | 8 days | 13 days | 18 days |
| Conversation | M6, M7, M8 | 13 days | 19 days | 26 days |
| UI | M9, M10 | 10 days | 16 days | 22 days |
| Coverage broadening | M11 (parallel) | parallel +0 | parallel +5 | parallel +10 |
| Hardening | M12 | 4 days | 6 days | 9 days |
| Demo readiness | M13 | 3 days | 5 days | 7 days |
| SaaS readiness | M14 | 4 days | 6 days | 7 days |
| **Total (sequential)** | | **58 days** | **91 days** | **126 days** |
| **Total (with parallelism)** | | **~11 weeks** | **~17 weeks** | **~23 weeks** |

At 4 working days per week sustainable pace: **2.75–5.75 calendar months** to pilot-ready v0.1.

---

## 6. Definition of "v0.1 done"

v0.1 is **declared complete** when:

1. All 15 milestones have met their exit criteria.
2. The golden test suite (≥ 50 cases) passes 100%.
3. All three personas have completed an end-to-end journey on the live system without engineer intervention.
4. The demo script has been rehearsed and recorded.
5. afcfta.live is live, polished, and stable for 7 consecutive days.
6. The PRD's success criteria (PRD §13) are all satisfied.

At that point, **v0.1 is done and pilot recruitment begins**.

---

## 7. What happens next (out of scope for this build plan)

After v0.1 is declared done:

1. **Pilot recruitment phase** — execute outreach against the compiled list; onboard 5–10 pilot users.
2. **Pilot feedback loop** — weekly call with pilot users; backlog of fixes and small features.
3. **v0.2 planning** — informed by pilot feedback; likely includes French UI, expanded corridors (COMESA), wedge+stub financing-readiness signal.
4. **Partner outreach** — Persona D recruitment (banks, DFIs) using the working API as the demonstration.

---

## 8. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-14 | Initial approved draft. Companion to PRD, Data Strategy, Architecture v0.1. |
| v0.2 | 2026-04-18 | Added M14 (SaaS readiness) per errata Issue 13. Milestone count updated from 14 to 15. Schedule estimates updated. |
| v0.3 | 2026-04-18 | Errata applied: M5 scope corrected to exclude users/user_profiles tables already created in M0 (Issue 6). ISO-3 codes corrected in M3 exit criteria (Issue 8). Issue 11 (fact supersession wording) verified already correct. |

**Next document in sequence:** `handbook_stages/handbook_stage_1_foundation.md` — the first staged vibecoding handbook derived mechanically from this build plan.
