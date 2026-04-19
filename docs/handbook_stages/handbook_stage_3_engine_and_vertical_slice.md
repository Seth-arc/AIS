# AIS v0.1 Vibecoding Handbook — Stage 3: Engine & Vertical Slice

> **Version:** v0.2
> **Status:** Approved for execution
> **Document date:** 2026-04-16
> **Depends on:** `prd.md` v0.1, `data-strategy.md` v0.1, `architecture.md` v0.1, `build-plan.md` v0.1, `handbook_stage_1_foundation.md` v0.1, `handbook_stage_2_data_substrate.md` v0.1, `saas_launch_gap_analysis.md` v0.1
> **Covers:** Milestones M4 (Deterministic engine), M5 (Decisions, audit, replay — VERTICAL SLICE COMPLETE) from `build-plan.md` §3
> **Output:** `EligibilityService.evaluate()` returns a complete deterministic decision for any in-scope HS6 + corridor + fact set; every decision is persisted with a content-hashed fact-set snapshot and a content-hashed outcome; `POST /api/v1/decisions/{id}/replay` reconstructs the exact inputs and asserts byte-identical re-execution; the entire happy path for HS 110311 / GHA → NGA works end-to-end through `POST /api/v1/cases/{case_id}/decisions` with full persistence and audit
> **Time estimate:** 8–13 calendar days at solo-founder pace (5–8 days M4, 3–5 days M5)

---

## 0. How to read this stage

This is **Stage 3 of 5** of the vibecoding handbook. Every rule from Stages 1 and 2 still applies: you copy each prompt into Claude Code or Cursor, let the agent do the work, then run the commands in the `You run` block yourself. Do not skip ahead. Do not reorder.

| Stage | Milestones | Output |
|---|---|---|
| 1. Foundation | M0 | Hello-world end-to-end auth working |
| 2. Data substrate | M1, M2, M3 | HS6 + rules + tariff resolver queryable |
| **3. Engine & vertical slice** | **M4, M5** | **Replayable eligibility decision for one product** |
| 4. Conversation & UI | M6–M10 | Chat-style frontend with cards and citations |
| 5. Broadening, hardening & launch | M11–M13 | Pilot-ready afcfta.live |

By the end of Stage 3, the deterministic decision engine is real and the vertical slice is closed. The Stage 2 corpora (HS6, rules, tariffs) are no longer just queryable — they participate in a structured `EligibilityDecision` whose `outcome_hash` you can recompute on demand from a frozen `fact_set_snapshot`. This is the moment the architectural commitments stop being aspirational. If anything in PRD §10 (facts as first-class entities, decisions as first-class persisted entities, deterministic boundary, immutable provenance chain) is going to break, it breaks here. Stage 3 surfaces those defects under load on a real corpus, before the chat layer or UI introduces new degrees of freedom.

Stage 3 is also where determinism becomes a property the system enforces, not just a property it claims. The boundary test stub from Stage 1 (Prompt 12) is replaced with real import-graph assertions. The hermetic context manager from Architecture §13.3 is implemented and wraps every `EligibilityService.evaluate()` call. The replay endpoint re-runs persisted decisions and asserts byte-identical output. If any of these guards fail on day one, the engine never had the property in the first place — fix the leak, do not weaken the guard.

---

## 0.1 Corpus path normalization

This repository stores source inputs under:

- `source_of_truth_docs/` — PRD, Data Strategy, Architecture, Build Plan
- `derivative_reference_docs/` — `FastAPI_layout.md`, `project-structure.md`, `conversation-design.md`
- `handbook_stages/` — staged vibecoding handbooks
- `saas_gap_analysis/saas_launch_gap_analysis.md` — SaaS gap analysis

Generated build outputs such as `docs/handbook.md`, `docs/concepts/*`, and `docs/ingestion-pipeline.md` are created during execution and are not assumed to exist in this corpus unless a prior prompt created them.

Implementation paths are canonicalized to the Architecture/AGENTS layout: `app/`, `alembic/`, `tests/`, `scripts/`, `frontend/`, `.env.example`, `Dockerfile`, and `pyproject.toml`. Treat any leftover backend-prefixed reference as the corresponding root-level path.

---

## 1. Non-goals for Stage 3

Stage 3 ships the engine and the audit trail. It explicitly does **not** ship:

- Q&A chunking, embeddings, or any pgvector use (M6 / Stage 4). The pgvector extension was provisioned in Stage 1; it remains unused.
- The `status_assertion` table (M6 / Stage 4 timing). `StatusService` in Stage 3 reads `rule_status` directly from `psr_rule` and defaults to `agreed` when no row-level status applies.
- Router intent classification, fact extraction from chat, or any LLM-driven turn handling (M7 / Stage 4).
- Chat orchestration, SSE streaming, `case_messages` table (M8 / Stage 4).
- Any frontend work beyond the Stage 1 `/app` shell (M9–M10 / Stage 4).
- National scrapers (M11 / Stage 5). The tariff corpus consumed by the engine is the WITS-only corpus from Stage 2.
- Sentry, rate limits beyond the architecture defaults already wired in Stage 1, observability dashboards (M12 / Stage 5).
- The `case_counterfactual` table or counterfactual scenario logic (post-v0.1 in `build-plan.md`).
- Any extension of the expression grammar beyond what Stage 2 froze (PRD §10 commitment).
- Any ad-hoc evidence rendering — `EligibilityService` consumes the `EvidenceService` lookup interface frozen in Stage 2 Prompt 19. New evidence shapes require a new Stage 2 ingestion run, not a Stage 3 schema change.
- Any SaaS operational infrastructure identified in `saas_launch_gap_analysis.md` — billing, entitlements, usage metering, incident response, analytics instrumentation, webhook infrastructure, session recording, or payment integration. These are tracked in `BACKLOG.md` and scheduled per the gap analysis urgency tiers.
- Any legal document content (Terms of Service, Privacy Policy, Acceptable Use Policy, DPA template). Legal content is authored separately per `saas_launch_gap_analysis.md` T0; Stage 3 schemas are designed to be compatible with these obligations but do not implement them.

If the coding agent starts scaffolding any of the above during Stage 3, stop it and redirect to the next prompt in this stage.

**However**, Stage 3 **does** lay groundwork that later SaaS gaps depend on:

- The `users` / `user_profiles` / `api_keys` tables (Prompt 14) are designed for forward-compatible extension with entitlements. `saas_launch_gap_analysis.md` §1.2 identifies the need for `subscriptions` and `plans` tables with FKs to `api_keys` and `users`. Stage 3's schema does not include these, but the column types and constraints are chosen so that adding a `subscription_id FK` to `api_keys` or a `plan_id FK` to `users` in Stage 5 or post-v0.1 requires only an `ALTER TABLE ADD COLUMN` — no destructive migration.
- The `decisions` table (Prompt 22) is append-only and includes `user_id`, `case_id`, and `computed_at`. These fields are sufficient for per-user usage metering queries (`saas_launch_gap_analysis.md` §1.4) without schema changes. A future `usage_events` table can be derived from `decisions` via materialized view or async aggregation.
- Soft-delete on `cases` preserves decisions (`saas_launch_gap_analysis.md` §6.1 — GDPR DSR workflow). The append-only audit trail is permanent; GDPR erasure anonymizes user-linked fields in `users` and `user_profiles` but does not delete `decisions` or `audit_log` rows. This design is documented in `data-strategy.md` §14.5 and Stage 3 enforces it via `BEFORE UPDATE` triggers.
- Authorization is enforced at the service layer with IDOR-safe 404 responses (Prompts 20–21, 26–27), which is a prerequisite for the security model documentation required by `saas_launch_gap_analysis.md` §6.2.

---

## 2. Primary references

The coding agent should read these before each prompt where they are named. They are the source of truth; nothing in this handbook overrides them.

- `source_of_truth_docs/prd.md` §1, §8.1, §8.7, §8.8, §9.1, §10
- `source_of_truth_docs/architecture.md` §4.1, §4.2, §5, §6, §7.3, §7.4, §7.6, §9.4, §9.5, §11.1, §11.3, §13
- `source_of_truth_docs/data-strategy.md` §4.4 (applicability resolution), §5.4 (tariff resolution algorithm), §11 (data quality), §13 (immutability and replay)
- `source_of_truth_docs/build-plan.md` §3 M4, §3 M5 (entrance / in-scope / out-of-scope / exit)
- `docs/concepts/expression-grammar.md` (frozen by Stage 2 Prompt 11; the evaluator must conform to it exactly)
- `docs/concepts/rule-corpus.md` (frozen by Stage 2 Prompt 20; the resolver consumes the precedence rules documented there)
- `docs/concepts/tariff-resolution.md` (frozen by Stage 2 Prompt 28)
- `docs/ingestion-pipeline.md` (frozen by Stage 2 Prompt 10; Stage 3 does not change ingestion, only consumes its outputs)
- `handbook_stages/handbook_stage_1_foundation.md` §7 (frozen contracts: `whoami`, request_id middleware, JWT scheme — all carry forward unchanged)
- `handbook_stages/handbook_stage_2_data_substrate.md` §7 (frozen contracts: `psr_rule`, `eligibility_rule_pathway`, `hs6_psr_applicability`, `evidence_requirement`, `tariff_rate`, `tariff_resolution_log`, the four read-only API shapes)
- No legacy `docs/Concrete__Contract.md` input is required. Use `source_of_truth_docs/architecture.md` §7 plus the Stage 3 target schemas as the contract for `cases`, `case_facts`, and `decisions`.
- `saas_gap_analysis/saas_launch_gap_analysis.md` §1.2 (entitlements schema sketch — forward-compatibility context for `users` / `api_keys`), §1.4 (usage metering — the `decisions` table must support per-user aggregation), §6.1 (GDPR DSR workflow — soft-delete and anonymization design constraints)
- `derivative_reference_docs/conversation-design.md` (not used in Stage 3 — flagged for Stage 4)

If a prompt reads ambiguous against any of these, the prompt is wrong — raise it, do not silently interpret.

---

## 3. Working rules

The rules from Stages 1 and 2 carry forward unchanged. Three additions specific to engine and audit work:

1. The coding agent creates and edits files. You run all shell commands yourself.
2. After every prompt that changes code, you run the verification commands in the `You run` block before moving to the next prompt.
3. If a prompt changes a public contract (route shape, env var name, migration, decision response shape), the contract is frozen from the next prompt onward.
4. If the agent proposes additional dependencies beyond what a prompt names, it must justify each one in its summary. Reject speculative additions. Stage 3 should add zero runtime dependencies beyond what Stages 1 and 2 already pinned in `pyproject.toml`.
5. Every prompt that touches the database requires an Alembic migration. Ad-hoc DDL is never acceptable.
6. Every prompt that adds an env var must also add it to `.env.example` with a safe development default.
7. No secret of any kind is committed. `gitleaks` already runs in CI from Stage 1, Prompt 25.
8. Carried over from Stage 2 — No data promotion without provenance. No staging shortcuts. Confidence gates and hand-audits are not optional.
9. **New for Stage 3 — The deterministic boundary is enforced, not described.** Any module under `app/services/deterministic/` that imports `anthropic`, `openai`, `httpx` (other than for the test transport injection in Stage 2 Prompt 25, which is not in this directory), `requests`, `random`, `datetime.now()`, or anything from `app/services/llm/*` causes the boundary test to fail and the build to fail. The agent does not weaken the boundary test to pass; it removes the offending import.
10. **New for Stage 3 — Decisions are append-only.** The `decisions` table never gets `UPDATE` statements except for the single nullable `replay_verified_at` column. `case_facts` rows are never mutated; supersession creates a new row and links the predecessor via `superseded_by`. Migrations that add `UPDATE` capability to other columns of these tables are rejected.
11. **New for Stage 3 — Hashing is canonical.** `fact_set_hash` and `outcome_hash` are SHA-256 of a canonically serialized payload (sorted keys, fixed numeric formatting, UTF-8 NFC, no platform-specific newlines). The canonicalization helper lives in `app/core/canonical.py` and is the only path through which hashes are computed. Two runs that disagree on the hash by even one byte are a determinism leak — find the leak before continuing.
12. **New for Stage 3 — Schema designs accommodate SaaS extensibility.** Per `saas_launch_gap_analysis.md`, the `users`, `user_profiles`, and `api_keys` tables must be extensible with entitlement/subscription FKs without destructive migrations. The `decisions` table must support per-user usage aggregation queries. The agent must not add constraints, composite keys, or column types that would require `DROP COLUMN` or table rebuild when entitlements, usage metering, or GDPR erasure tooling are added in Stage 5 or post-v0.1. When in doubt, prefer nullable FKs and additive columns over tightly coupled schemas.

---

## 4. Definition of Done per prompt

A prompt is only complete when all of the following are true:

1. The files named in the prompt exist with the specified content.
2. The commands in the `You run` block complete with exit code 0.
3. The agent's summary at the end of the prompt names every file it created or edited.
4. Any new env vars are documented in `.env.example`.
5. Any new Alembic migration runs cleanly with both `alembic upgrade head` and `alembic downgrade -1`.
6. For prompts that change deterministic services, `pytest tests/boundaries -v` still passes.
7. For prompts that change the engine, `pytest tests/golden -v` still passes (after Prompt 13, when the golden suite first lights up).
8. No regression: `pytest -q` still passes and CI is still green on `main`.

---

## 5. Prompt status tracker

Copy this table into your working notes and tick as you go. M4 = Prompts 1–13; M5 = Prompts 14–28.

| # | Prompt | Milestone | Status |
|---|---|---|---|
| 1 | Eligibility schemas + canonical hashing helper | M4 | ☐ |
| 2 | `FactNormalizationService` | M4 | ☐ |
| 3 | `RuleResolutionService` | M4 | ☐ |
| 4 | `ExpressionEvaluator` — atoms | M4 | ☐ |
| 5 | `ExpressionEvaluator` — compounds + `every_non_originating_input` | M4 | ☐ |
| 6 | Variable resolution and derived variables | M4 | ☐ |
| 7 | `GeneralOriginRulesService` (cumulation, tolerance, minimal operations) | M4 | ☐ |
| 8 | `StatusService` overlay | M4 | ☐ |
| 9 | `EvidenceService` composition for eligibility | M4 | ☐ |
| 10 | Hermetic context manager | M4 | ☐ |
| 11 | `EligibilityService.evaluate()` top-level orchestration | M4 | ☐ |
| 12 | Boundary test — real import-graph assertions (replaces Stage 1 stub) | M4 | ☐ |
| 13 | M4 exit gate — golden case suite, hand-curated, ≥ 10 cases | M4 | ☐ |
| 14 | Alembic migration 4 — `users`, `user_profiles`, `api_keys` | M5 | ☐ |
| 15 | `UsersRepository` + `POST /auth/sync` endpoint | M5 | ☐ |
| 16 | Alembic migration 5 — `cases`, `case_documents`, `case_facts` | M5 | ☐ |
| 17 | Cases + facts models and schemas | M5 | ☐ |
| 18 | `CasesRepository` + `CasesService` CRUD | M5 | ☐ |
| 19 | `FactsRepository` with supersession semantics | M5 | ☐ |
| 20 | Cases API endpoints (CRUD + authorization) | M5 | ☐ |
| 21 | Facts API endpoints (GET, POST, PATCH supersede) | M5 | ☐ |
| 22 | Alembic migration 6 — `decisions`, `decision_evaluations`, `audit_log` | M5 | ☐ |
| 23 | Decisions + audit models, schemas, and repositories | M5 | ☐ |
| 24 | `AuditService.persist_decision()` — canonical hashing, transactional write | M5 | ☐ |
| 25 | `AuditService.replay()` — byte-identical verification | M5 | ☐ |
| 26 | `POST /api/v1/cases/{case_id}/decisions` — the headline endpoint | M5 | ☐ |
| 27 | Decision retrieval, replay, trace endpoints + daily replay CLI | M5 | ☐ |
| 28 | M5 exit gate — vertical slice end-to-end + Stage 4 handoff | M5 | ☐ |

---

## 6. Preflight — prerequisites from Stage 2

Before Prompt 1, confirm all of the following. These mirror the frozen contracts from `handbook_stage_2_data_substrate.md` §7. If any is not true, you are in Stage 2, not Stage 3.

1. `psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product where hs_version='HS2017';"` returns ≥ 5,200.
2. `psql "$DATABASE_DIRECT_URL" -c "select count(*) from psr_rule where rule_type != 'GENERAL';"` returns ≥ 300.
3. `psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product h where not exists (select 1 from hs6_psr_applicability a where a.hs6_id = h.hs6_id);"` returns 0 (every HS6 has at least one applicability row).
4. `psql "$DATABASE_DIRECT_URL" -c "select count(distinct rule_type) from evidence_requirement;"` returns ≥ 5.
5. `curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/tariffs?hs6=110311&exporter=GHA&importer=NGA&year=2026" | jq -e '.data.resolved_tier == 2'` succeeds.
6. `curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/tariffs?hs6=110311&exporter=ZAF&importer=NGA&year=2026" | jq -e '.data.resolved_tier == 3 and .data.implication == "afcfta_preference_not_yet_usable"'` succeeds.
7. `curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/rules?hs6=110311" | jq -e '.data.rules | length > 0'` succeeds.
8. `curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/evidence?rule_type=CTH" | jq -e '.data.requirements | length > 0'` succeeds.
9. `pytest -q` passes locally; CI green on `main`.
10. The hand-audit verdict CSV from Stage 2 Prompt 20 shows ≥ 90% pass rate.
11. `tests/boundaries/test_no_llm_in_deterministic.py` exists as a passing stub from Stage 1 Prompt 12 — Prompt 12 of this stage replaces it with real assertions.

If any of these fail, do not start Stage 3. Stage 3 reads from the corpora Stage 2 produced; the engine has no value if its inputs are wrong.

---

## Prompt 1 — Eligibility schemas + canonical hashing helper

```
Read source_of_truth_docs/architecture.md §5.1 (deterministic services inventory — note the EligibilityDecision return type).
Read source_of_truth_docs/architecture.md §9.5 (decision response shape — the wire contract).
Read source_of_truth_docs/architecture.md §13 (deterministic boundary — schemas live in app/schemas, not app/services).
Read docs/concepts/expression-grammar.md §6 (ExpressionResult and AtomicCheck shapes).
Read source_of_truth_docs/build-plan.md §3 M4 (the EligibilityDecision is what evaluate() returns).
Read app/core/fact_keys.py (the canonical fact registry, frozen by Stage 2 Prompt 1).
Read app/core/failure_codes.py (the canonical failure code enum, frozen by Stage 2 Prompt 1).

Add the engine-facing Pydantic schemas and the canonical hashing helper that every Stage 3 module will use. No business logic in this prompt — schemas only.

Work in these files:
- app/schemas/__init__.py (edit if needed)
- app/schemas/eligibility.py (new)
- app/schemas/decisions.py (new)
- app/core/canonical.py (new)
- tests/unit/test_canonical.py (new)
- tests/unit/test_eligibility_schemas.py (new)

Requirements:
1. `eligibility.py` defines:
   - `NormalizedFactValue` — a discriminated-union helper that carries a typed value plus its `fact_value_type`.
   - `NormalizedFactSet` — frozen mapping of `fact_key: str` → `NormalizedFactValue`. Iteration is sorted by key for determinism.
   - `EvaluationResult(Enum)` — `SATISFIED | FAILED | INSUFFICIENT`.
   - `AtomicCheck` — `check_code`, `passed: bool | None`, `expected_value: str`, `observed_value: str`, `explanation: str`.
   - `ExpressionResult` — `result: bool | None`, `evaluated_expression: str`, `missing_variables: list[str]`, `atomic_checks: list[AtomicCheck]`.
   - `PathwayEvaluation` — `pathway_id: UUID`, `pathway_code: str`, `priority_rank: int`, `result: EvaluationResult`, `expression_result: ExpressionResult`, `failure_codes: list[FailureCode]`.
   - `EligibilityDecision` — the engine's full structured return value. Fields:
     - `hs6_code: str`, `hs_version: str`
     - `exporter_country: str`, `importer_country: str`, `year: int`
     - `eligible: bool`
     - `pathway_used: str | None`
     - `rule_id_used: UUID | None`
     - `rule_version_used: str | None`
     - `rule_status: str` (default `agreed` until M6 lights up `status_assertion`)
     - `pathway_evaluations: list[PathwayEvaluation]` (every pathway tried, in order)
     - `general_rules_applied: list[str]` (rule codes from Annex 2 that participated)
     - `tariff_outcome: TariffResolutionResponse` (re-export the Stage 2 schema, do not redefine)
     - `evidence_required: list[str]` (document names from `EvidenceService.requirements_for`)
     - `failures: list[FailureCode]`
     - `missing_facts: list[str]`
     - `confidence_class: str` (`complete | partial | insufficient`)
     - `legal_basis: list[UUID]` (list of `source_id` references resolved during evaluation)
     - `computed_at: datetime` (passed in by the caller; never `datetime.now()` inside the engine)
     - `computation_ms: int`
2. `decisions.py` defines the wire-shape `DecisionRequest` (matches Architecture §9.5 POST body) and `DecisionResponse` (matches §9.5 response, with `decision_id` populated post-persistence). Re-use `EligibilityDecision` internally; `DecisionResponse` is the public-facing shape.
3. `canonical.py` exposes a single function `canonical_json(payload: Any) -> bytes` that:
   - Serializes JSON with `sort_keys=True`, `ensure_ascii=False`, `separators=(",", ":")`, no trailing newline.
   - Encodes strings as UTF-8 NFC (`unicodedata.normalize("NFC", s)`).
   - Encodes floats via `format(value, ".10g")` (no platform-specific repr drift).
   - Encodes `Decimal` as its string form.
   - Encodes `datetime` as ISO 8601 with explicit UTC offset (`+00:00`, never `Z` — pick one and stick with it).
   - Encodes `UUID` as lowercase hex string.
   - Encodes `Enum` as its `.value`.
   - Raises `ValueError` on unknown types — never silently coerces.
   And a second function `sha256_canonical(payload: Any) -> str` that returns the lowercase hex SHA-256 of `canonical_json(payload)`.
4. `test_canonical.py` covers ≥ 12 cases:
   - `{"a": 1, "b": 2}` and `{"b": 2, "a": 1}` produce the same hash.
   - `{"x": 1.0}` and `{"x": 1.00}` produce the same hash (numeric normalization).
   - NFD vs NFC strings hash identically.
   - Datetime with `Z` suffix raises (we use `+00:00`).
   - UUIDs are normalized to lowercase.
   - Unknown types raise.
5. `test_eligibility_schemas.py` covers ≥ 8 cases including `NormalizedFactSet` immutability, sorted iteration, and `EligibilityDecision` round-trip serialization preserving the canonical hash.

Do not implement any service logic. Do not import any service module. The schemas and canonical helper are pure.

When done, summarize:
- every schema added with its field list
- the canonical encoding rules in one paragraph
- the test count and coverage
```

**You run:**

```bash
pytest tests/unit/test_canonical.py tests/unit/test_eligibility_schemas.py -v
mypy --strict app/schemas/eligibility.py app/schemas/decisions.py app/core/canonical.py
git add -A
git commit -m "schemas: eligibility + canonical hashing (handbook stage 3, prompt 1)"
```

Confirm all tests pass and `mypy --strict` is clean. The canonical helper is now the only sanctioned path for hashing in Stage 3 — every other prompt depends on this contract.

---

## Prompt 2 — `FactNormalizationService`

```
Read source_of_truth_docs/architecture.md §4.2 (services own business logic; no SQL here).
Read source_of_truth_docs/architecture.md §5.1 (FactNormalizationService signature).
Read source_of_truth_docs/architecture.md §13 (deterministic boundary: this service lives in app/services/deterministic/).
Read app/core/fact_keys.py (the registry — every fact_key the service accepts must be defined here).
Read docs/concepts/expression-grammar.md §5 ("Required Facts Per Rule Type" — these are the keys the engine will look up).

Implement FactNormalizationService.

Work in these files:
- app/services/deterministic/fact_normalization_service.py (new)
- tests/unit/test_fact_normalization_service.py (new)

Requirements:
1. `FactNormalizationService` is a plain class with one public method:
   `normalize(raw_facts: dict[str, Any]) -> NormalizedFactSet`.
2. The method:
   - Iterates `raw_facts` items.
   - For each `(key, value)`, looks up `key` in `app.core.fact_keys.FACT_KEYS`. Unknown keys raise `UnknownFactKeyError(key)`.
   - Type-checks `value` against the registry's declared `value_type` for that key. Type mismatches raise `FactTypeError(key, expected, observed)`.
   - For numeric facts with a unit constraint in the registry, validates the unit; missing units default per the registry.
   - For boolean facts, accepts only `True` / `False` — no truthy strings.
   - For HS-code facts (`tariff_heading_input`, `tariff_heading_output`, `tariff_subheading_input`, `tariff_subheading_output`), validates the digit length matches the level (4 for headings, 6 for subheadings) and the value is purely numeric.
   - For ISO country code facts, validates against `V01_COUNTRIES`.
   - Builds a `NormalizedFactValue` and inserts into the result map.
   - Returns the `NormalizedFactSet` (frozen, sorted-key iteration).
3. The service is pure: no DB calls, no I/O, no env reads. The fact registry is the only data source.
4. Strict architecture: imports ONLY from `app.core` and `app.schemas`. No repository imports; no LLM imports.
5. Tests (≥ 15):
   - Happy path: a CTH fact set with `tariff_heading_input="1001"`, `tariff_heading_output="1103"`, `direct_transport=True` normalizes cleanly.
   - Happy path: a VNM fact set with `ex_works=10000`, `non_originating=4500` normalizes cleanly.
   - Happy path: a WO fact set with `wholly_obtained=True` normalizes cleanly.
   - Unknown key raises `UnknownFactKeyError`.
   - Wrong type (string for boolean) raises `FactTypeError`.
   - HS heading "10" (too short) raises.
   - HS heading "10A1" (non-numeric) raises.
   - Country code "USA" not in `V01_COUNTRIES` raises (until `V01_COUNTRIES` is extended).
   - Empty input returns an empty `NormalizedFactSet` (not an error — missing-fact handling is the evaluator's job).
   - Iteration order is deterministic and sorted.

Do not implement the evaluator. Do not look up rules. Do not call repositories.

When done, summarize:
- the validation rules per fact category (boolean / numeric / HS code / country code)
- the exception hierarchy
- the test coverage
```

**You run:**

```bash
pytest tests/unit/test_fact_normalization_service.py -v
mypy --strict app/services/deterministic/fact_normalization_service.py
git add -A
git commit -m "service: fact normalization (handbook stage 3, prompt 2)"
```

All ≥ 15 tests must pass.

---

## Prompt 3 — `RuleResolutionService`

```
Read source_of_truth_docs/architecture.md §5.1 (RuleResolutionService signature).
Read source_of_truth_docs/data-strategy.md §4.4 (hs6_psr_applicability priority and applicability_type semantics).
Read docs/concepts/rule-corpus.md (the precedence rules: direct > inherited_from_heading > inherited_from_chapter > general_fallback).
Read app/repositories/rules_repository.py (frozen by Stage 2 Prompt 14 — do not change its contract; consume it).

Implement RuleResolutionService.

Work in these files:
- app/services/deterministic/rule_resolution_service.py (new)
- tests/unit/test_rule_resolution_service.py (new)

Requirements:
1. `RuleResolutionService` is a plain class constructed with `rules_repository: RulesRepository`. One public method:
   `async def resolve(self, hs6_code: str, hs_version: str) -> ResolvedRules`.
2. `ResolvedRules` (define in `app/schemas/eligibility.py` if not yet present) carries:
   - `psr_rules: list[PSRRule]` — the candidate PSR rules in priority order (most specific first).
   - `general_rules: list[GeneralRule]` — Annex 2 rules that may apply as fallback (loaded from `psr_rule` rows where `hs_level='GENERAL'`).
   - `applicability_chain: list[ApplicabilityEntry]` — each entry: `applicability_type`, `priority_rank`, `rule_id`, so the audit trail can show the precedence walk.
3. The algorithm:
   - Query `hs6_psr_applicability` for the given `hs6_id` (resolved via `HSRepository.get_by_hs6_code(hs6_code, hs_version)`), ordered by `priority_rank ASC`.
   - For each row, fetch the `psr_rule` with its pathways via `RulesRepository.get_with_pathways(rule_id)`.
   - Group rules by `applicability_type`: `direct` first, then `inherited_from_heading`, then `inherited_from_chapter`, then `general_fallback`.
   - Within a group, preserve `priority_rank` order.
   - If no `direct` rule exists, the next group becomes the candidate set; the engine still tries them in priority order.
   - General rules (`hs_level='GENERAL'`) are returned separately — they do not participate in pathway evaluation; `GeneralOriginRulesService` consumes them.
   - If the HS6 itself does not exist, raise `HS6NotFoundError(hs6_code)`.
4. Strict architecture: imports ONLY from `app.core`, `app.schemas`, `app.repositories.rules_repository`, `app.repositories.hs_repository`. No LLM, no `httpx`, no `random`, no `datetime.now()`.
5. Tests (≥ 12, against repository fixtures — no live DB):
   - HS 110311 returns the wheat flour direct rule first (single PSR; verify `applicability_type='direct'`).
   - An HS6 that has only a heading-level rule returns it with `applicability_type='inherited_from_heading'`.
   - An HS6 that has only a chapter-level rule returns it with `applicability_type='inherited_from_chapter'`.
   - An HS6 with neither direct, heading, nor chapter rules returns the general fallback chain (and `psr_rules` is non-empty only because of the `general_fallback` applicability rows seeded in Stage 2 Prompt 17).
   - HS 999999 (does not exist) raises `HS6NotFoundError`.
   - The `applicability_chain` always has at least one entry (Stage 2's coverage gate guarantees this).
   - General rules are returned in a separate field, not interleaved.
   - The order is stable: same input, same output, byte-identical (this is a determinism check — assert via `canonical_json`).

Do not evaluate any pathway. Do not look up tariffs or evidence.

When done, summarize:
- the precedence walk (order of applicability_type groups)
- where general rules live in the result
- the test fixture set
```

**You run:**

```bash
pytest tests/unit/test_rule_resolution_service.py -v
mypy --strict app/services/deterministic/rule_resolution_service.py
git add -A
git commit -m "service: rule resolution (handbook stage 3, prompt 3)"
```

All ≥ 12 tests must pass.

---

## Prompt 4 — `ExpressionEvaluator` — atoms

```
Read docs/concepts/expression-grammar.md §3 (atom operations) and §4 (pathway examples).
Read docs/concepts/expression-grammar.md §7 (safety constraints — no eval, whitelist ops, cap depth).
Read app/services/deterministic/expression_grammar.py (the validator, frozen by Stage 2 Prompt 11; the evaluator must accept whatever the validator accepts and reject everything else).
Read source_of_truth_docs/build-plan.md §3 M4 (≥ 10 evaluator tests, all five pathway types).

Implement the ExpressionEvaluator atom layer.

Work in these files:
- app/services/deterministic/expression_evaluator.py (new)
- tests/unit/test_expression_evaluator_atoms.py (new)

Requirements:
1. `ExpressionEvaluator` is a plain class with one public method:
   `evaluate(expression: dict, facts: NormalizedFactSet, *, max_depth: int = 10) -> ExpressionResult`.
2. Atom support in this prompt (compounds in Prompt 5):
   - `fact_eq`: `{"op": "fact_eq", "fact": <fact_key>, "value": <literal>}`.
     - Look up `fact_key` in `facts`. If missing, `result = None` and `fact_key` joins `missing_variables`.
     - Equality compared via the `NormalizedFactValue.value`. No coercion.
   - `fact_ne`: `{"op": "fact_ne", "fact": <fact_key>, "value": <literal>}` or `{"op": "fact_ne", "fact": <fact_key>, "ref_fact": <other_fact_key>}`.
     - The `ref_fact` form looks up both facts; either missing → `result = None`.
   - `formula_lte`: `{"op": "formula_lte", "formula": <name>, "value": <number>}`. The named formula must be either a registered derived variable (`vnom_percent`, `va_percent` — Prompt 6 implements derivation) or a fact directly. For Prompt 4, only direct fact lookups are supported; derived variables raise `UnsupportedFormulaError`. Prompt 6 lifts this restriction.
   - `formula_gte`: same shape, `>=`.
3. Each atom evaluation produces an `AtomicCheck` with:
   - `check_code`: the operator name uppercased (`FACT_EQ`, `FORMULA_LTE`, etc.).
   - `passed`: the boolean result, or `None` for insufficient.
   - `expected_value`: stringified expected.
   - `observed_value`: stringified observed (or `"<missing>"`).
   - `explanation`: a short human-readable phrase. Example: `"tariff_heading_input (1001) != tariff_heading_output (1103)"`.
4. The evaluator returns `ExpressionResult(result, evaluated_expression, missing_variables, atomic_checks)`.
   - `result`: `True | False | None`.
   - `evaluated_expression`: a single-line string with values substituted (for trace persistence in M5).
   - `missing_variables`: deduplicated, sorted.
   - `atomic_checks`: in evaluation order.
5. Safety constraints from §7:
   - Reject expressions where the AST exceeds `max_depth` levels (raise `ExpressionDepthExceededError`).
   - Reject unknown ops (`UnknownOperatorError`).
   - Never call `eval`, `exec`, or `compile`. The evaluator is a recursive `match` over the op string.
6. Strict architecture: imports ONLY from `app.core`, `app.schemas`, `app.services.deterministic.expression_grammar`. No LLM, no `httpx`, no `random`, no `datetime.now()`, no `uuid` (atomic check IDs are not generated here).
7. Tests (≥ 12) covering each atom with happy / fail / missing cases:
   - `fact_eq` happy: `wholly_obtained=True` matches `value=True`.
   - `fact_eq` fail: `wholly_obtained=False` does not match `value=True`.
   - `fact_eq` missing: `wholly_obtained` not in facts → `result=None`.
   - `fact_ne` value form: `tariff_heading_input="1001"` ne `value="1103"` → True.
   - `fact_ne` ref_fact form: `tariff_heading_input="1001"` ne `ref_fact=tariff_heading_output="1103"` → True.
   - `formula_lte` happy: facts contain `vnom_percent=50`, value=55 → True.
   - `formula_lte` fail: `vnom_percent=60`, value=55 → False.
   - `formula_gte` happy: `va_percent=45`, value=40 → True.
   - Unknown op raises.
   - Depth > max_depth raises.

Do not implement compounds or `every_non_originating_input`. Prompt 5 owns those.

When done, summarize:
- each atom's evaluation rule
- the AtomicCheck shape
- the safety constraints enforced
```

**You run:**

```bash
pytest tests/unit/test_expression_evaluator_atoms.py -v
mypy --strict app/services/deterministic/expression_evaluator.py
git add -A
git commit -m "evaluator: atom layer (handbook stage 3, prompt 4)"
```

---

## Prompt 5 — `ExpressionEvaluator` — compounds + `every_non_originating_input`

```
Read docs/concepts/expression-grammar.md §3 (compound operations and the `every_non_originating_input` shape).
Read docs/concepts/expression-grammar.md §4 (CTH+VNM compound example, alternative pathways at the pathway level).
Read app/services/deterministic/expression_evaluator.py (the atom layer from Prompt 4).

Extend the ExpressionEvaluator with compound operators and the per-input quantifier.

Work in these files:
- app/services/deterministic/expression_evaluator.py (edit)
- tests/unit/test_expression_evaluator_compounds.py (new)

Requirements:
1. New operators:
   - `all`: `{"op": "all", "args": [<expr>, ...]}`. Evaluates every arg.
     - All `True` → `True`.
     - Any `False` → `False`.
     - Any `None` and no `False` → `None`.
   - `any`: `{"op": "any", "args": [<expr>, ...]}`. Evaluates every arg.
     - Any `True` → `True`.
     - All `False` → `False`.
     - Otherwise → `None`.
   - `not`: `{"op": "not", "expr": <expr>}`. Inverts; `None` stays `None`.
   - `every_non_originating_input`: `{"op": "every_non_originating_input", "test": <test_op>}` where `test_op` is one of `heading_ne_output` or `subheading_ne_output`.
     - Reads `non_originating_inputs: list[{"hs4_code": str, "hs6_code": str}]` and `output_hs6_code: str` from facts.
     - For each input, runs the test against the output.
     - If any test fails → `False`.
     - If `non_originating_inputs` is missing or empty → `None` (the engine cannot decide CTH on no inputs).
     - The test sub-op produces one `AtomicCheck` per input, named `HEADING_NE` or `SUBHEADING_NE`.
2. The compound operators recurse through the same `evaluate` method. Recursion increments depth; the existing `max_depth` guard from Prompt 4 applies.
3. The `evaluated_expression` string for compounds uses parenthesized infix notation:
   - `all` → `(<arg1> AND <arg2> AND ...)`.
   - `any` → `(<arg1> OR <arg2> OR ...)`.
   - `not` → `NOT (<expr>)`.
   - `every_non_originating_input` → `for every non-originating input: <test substituted with input>`.
4. The `atomic_checks` list aggregates checks from all sub-evaluations in evaluation order.
5. The `missing_variables` set unions across sub-evaluations; deduplicated and sorted in the result.
6. Tests (≥ 15):
   - `all([True, True])` → True.
   - `all([True, False])` → False.
   - `all([True, None])` → None.
   - `any([False, True])` → True.
   - `any([False, False])` → False.
   - `any([False, None])` → None.
   - `not(True)` → False; `not(False)` → True; `not(None)` → None.
   - CTH via `every_non_originating_input`: inputs `[{hs4: "1001"}]`, output `hs6=110311` → True.
   - CTH fail: inputs `[{hs4: "1103"}]`, output `hs6=110311` → False (heading 1103 == 1103).
   - CTH partial-pass: inputs `[{hs4: "1001"}, {hs4: "1103"}]` → False (one fails).
   - CTH+VNM compound (the M2 Test Vector 5 expression) with passing facts → True.
   - CTH+VNM compound with VNM failing → False.
   - Compound with one missing variable → None and the variable surfaces in `missing_variables`.
   - Empty `args` list raises `EmptyArgsError`.
   - `every_non_originating_input` with missing list → None.

When done, summarize:
- each compound operator's truth table
- the `every_non_originating_input` semantics
- the test count
```

**You run:**

```bash
pytest tests/unit/test_expression_evaluator_atoms.py tests/unit/test_expression_evaluator_compounds.py -v
mypy --strict app/services/deterministic/expression_evaluator.py
git add -A
git commit -m "evaluator: compounds + per-input quantifier (handbook stage 3, prompt 5)"
```

The build-plan §3 M4 exit criterion of "≥ 10 evaluator tests minimum, ≥ 5 compound tests" is now met by Prompts 4 + 5 together.

---

## Prompt 6 — Variable resolution and derived variables

```
Read docs/concepts/expression-grammar.md §5 (variable resolution order, derived variables, division-by-zero policy).
Read app/services/deterministic/expression_evaluator.py (the evaluator, which currently raises UnsupportedFormulaError on derived variables — Prompt 4 deferred this).

Add variable resolution and derived variable computation.

Work in these files:
- app/services/deterministic/expression_evaluator.py (edit)
- app/services/deterministic/variable_resolution.py (new — extracted helper for clarity and testability)
- tests/unit/test_variable_resolution.py (new)

Requirements:
1. `variable_resolution.py` exposes `resolve_variable(name: str, facts: NormalizedFactSet) -> tuple[Decimal | None, list[str]]` returning `(value, missing_facts_for_derivation)`.
2. The resolution order (matching grammar §5):
   - Direct fact lookup: if `name` is in `facts`, return its numeric value.
   - Derived variable computation:
     - `vnom_percent = non_originating / ex_works * 100`.
     - `va_percent = (ex_works - non_originating) / ex_works * 100`.
   - If a derived variable's source facts are missing, return `(None, [missing_keys])`.
3. Division-by-zero policy:
   - If `ex_works` is present and `== 0`, raise `ExpressionEvaluationError("Division by zero: ex_works is 0")`. This is a hard error; it does not become `None`.
4. All arithmetic uses `Decimal` for monetary precision. Conversions from int/float facts go through `Decimal(str(value))` to avoid float-binary-repr surprises.
5. The evaluator's `formula_lte` and `formula_gte` now delegate to `resolve_variable`:
   - If the variable resolves, compare to `value` and produce an `AtomicCheck`.
   - If `(None, missing)` is returned, produce an insufficient `AtomicCheck` and add `missing` to `missing_variables`.
6. Tests (≥ 10):
   - Direct fact: `name="vnom_percent"` already in facts → returns it directly, no derivation.
   - Derived `vnom_percent` from `ex_works=10000, non_originating=4500` → `Decimal("45.0000000000")`.
   - Derived `va_percent` from same inputs → `Decimal("55.0000000000")`.
   - Derived `vnom_percent` with missing `non_originating` → `(None, ["non_originating"])`.
   - Derived `vnom_percent` with `ex_works=0` raises `ExpressionEvaluationError`.
   - Derived `va_percent` with `ex_works=0` raises.
   - `formula_lte` end-to-end with derivation passes when `vnom_percent=45 <= 55`.
   - `formula_gte` end-to-end with derivation passes when `va_percent=55 >= 40`.
   - Unknown formula name → `(None, [name])` and the name surfaces in `missing_variables`.
   - `Decimal` equality is exact (no float drift).

Do not change the operator set. Do not introduce new fact keys.

When done, summarize:
- the resolution order in two lines
- the division-by-zero policy
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_variable_resolution.py tests/unit/test_expression_evaluator_atoms.py tests/unit/test_expression_evaluator_compounds.py -v
mypy --strict app/services/deterministic/expression_evaluator.py app/services/deterministic/variable_resolution.py
git add -A
git commit -m "evaluator: variable resolution and derived variables (handbook stage 3, prompt 6)"
```

All Prompt 4 / 5 / 6 tests pass together. If any earlier test breaks, the resolution change has a regression — fix it before continuing.

---

## Prompt 7 — `GeneralOriginRulesService` (cumulation, tolerance, minimal operations)

```
Read source_of_truth_docs/build-plan.md §3 M4 (GeneralOriginRulesService scope: cumulation, tolerance, minimal operations).
Read source_of_truth_docs/data-strategy.md §4.4 (how general rules participate as fallback).
Read data/seed/general_rules_annex_2.yaml (the encoded Annex 2 rules from Stage 2 Prompt 17 — this is the input).
Read handbook_stages/handbook_stage_2_data_substrate.md §"Prompt 17 — General Rules of Origin loader" (the contract with this prompt: rules are data, logic lives here).

Implement GeneralOriginRulesService.

Work in these files:
- app/services/deterministic/general_origin_rules_service.py (new)
- tests/unit/test_general_origin_rules_service.py (new)

Requirements:
1. `GeneralOriginRulesService` is a plain class constructed with `rules_repository: RulesRepository`. Public methods:
   - `async def applicable_rules(self, hs6_code: str) -> list[GeneralRule]` — returns the Annex 2 rules associated with this HS6 via the `general_fallback` applicability rows. Sorted by `rule_code` for determinism.
   - `async def apply(self, decision_so_far: EligibilityDecision, facts: NormalizedFactSet) -> GeneralRulesResult` — runs cumulation, tolerance, and minimal-operations checks against the in-progress decision and returns a structured result.
2. `GeneralRulesResult` (define in `app/schemas/eligibility.py`) carries:
   - `cumulation_applied: bool`
   - `cumulation_rule_codes: list[str]`
   - `tolerance_applied: bool`
   - `tolerance_rule_codes: list[str]`
   - `minimal_operations_blocked: bool`
   - `minimal_operations_rule_codes: list[str]`
   - `general_rules_atomic_checks: list[AtomicCheck]`
   - `failures: list[FailureCode]`
3. Cumulation logic:
   - Triggered when the fact `cumulation_claimed=True` is present and a cumulation rule (`kind: cumulation`) is in the applicable set.
   - Reads `non_originating_inputs` for input origin countries; any input with `origin_country` in `V01_COUNTRIES` and a different `iso_code` than the exporter is reclassified as originating for the cumulation calculation.
   - Recomputes `vnom_percent` against the post-cumulation input set; if the recomputed value satisfies the active VNM threshold, `cumulation_applied=True`.
   - Atomic check: `CUMULATION_DIAGONAL` with the pre/post percentages.
4. Tolerance (de minimis) logic:
   - Triggered when a tolerance rule (`kind: tolerance`) is applicable and the failing pathway is CTH (or a CTH-bearing compound).
   - The threshold (e.g. 10%, 15%) comes from the Annex 2 rule's structured `effect`.
   - If the value of non-originating inputs that fail the CTH test is ≤ threshold% of `ex_works`, tolerance applies and the original failure flips to pass.
   - Atomic check: `TOLERANCE_DE_MINIMIS_<n>` with computed percent and threshold.
5. Minimal-operations logic:
   - Triggered if any minimal-operations rule (`kind: minimal_operations`) is applicable.
   - Reads `processing_steps` (free text) and matches against the rule's structured patterns. If only minimal operations are recorded, the decision is blocked regardless of pathway evaluation.
   - Atomic check: `MINIMAL_OPERATIONS_<rule_code>` with the matched pattern.
   - On block, `failures` includes `FailureCode.GENERAL_RULES_INSUFFICIENT_OPERATIONS`.
6. Strict architecture: imports ONLY from `app.core`, `app.schemas`, `app.repositories.rules_repository`. No LLM. No `httpx`. No `random`. No `datetime.now()`.
7. Tests (≥ 12):
   - Cumulation flips a failing VNM to passing when an input originates in another AfCFTA member and `cumulation_claimed=True` (build-plan §3 M4: ≥ 2 cumulation tests).
   - Cumulation does not apply when `cumulation_claimed=False`.
   - Cumulation rule absent for the HS6 → no effect even if claimed.
   - Tolerance flips a CTH failure when the offending non-originating input is ≤ 10% of `ex_works` (≥ 2 tolerance tests).
   - Tolerance does not flip a CTH failure when the offending input exceeds the threshold.
   - Minimal-operations block triggers when only "labelling" or "packaging" appears in `processing_steps`.
   - Minimal-operations block does not trigger on substantive transformation steps.
   - The atomic checks list is populated in evaluation order.
   - Empty applicable rules produces a no-op `GeneralRulesResult` with all booleans `False`.

Do not encode legal text into Python. The only legal text in this file is in the `AtomicCheck.explanation` strings, which quote the `legal_text_verbatim` field of the consulted rule.

When done, summarize:
- each general rule's trigger condition and effect
- the failure codes added
- the test coverage
```

**You run:**

```bash
pytest tests/unit/test_general_origin_rules_service.py -v
mypy --strict app/services/deterministic/general_origin_rules_service.py
git add -A
git commit -m "service: general origin rules (handbook stage 3, prompt 7)"
```

All ≥ 12 tests must pass. If cumulation or tolerance behavior diverges from the Annex 2 text, the YAML seed in Stage 2 Prompt 17 is wrong — fix the data, not the logic.

---

## Prompt 8 — `StatusService` overlay

```
Read source_of_truth_docs/architecture.md §5.1 (StatusService signature).
Read source_of_truth_docs/build-plan.md §3 M4 (for M4, default to rule_status='agreed' where no assertion exists; status_assertion table is M6).
Read app/db/models/rules.py (psr_rule.rule_status from Stage 2 Prompt 13).
Read app/db/models/tariffs.py (tariff_rate.schedule_status from Stage 2 Prompt 23).

Implement StatusService — a thin overlay that adds rule_status, tariff_status, and corridor_status to a decision.

Work in these files:
- app/services/deterministic/status_service.py (new)
- tests/unit/test_status_service.py (new)

Requirements:
1. `StatusService` is a plain class. One public method:
   `async def overlay(self, decision: EligibilityDecision) -> EligibilityDecision`.
2. Behavior:
   - Reads the `rule_status` from the `psr_rule` referenced by `decision.rule_id_used`. Sets `decision.rule_status` to that value (`agreed | provisional | pending`). If `rule_id_used` is None (general fallback only), defaults to `agreed`.
   - Reads the `schedule_status` from the `tariff_rate` referenced by `decision.tariff_outcome.tariff_rate_id`. Sets `decision.tariff_outcome.status` accordingly (`in_force | provisional | pending | mfn_fallback | no_data`). If the tariff outcome is `no_data`, propagates that without overlay.
   - The `status_assertion` table is **not consulted** in M4. A TODO comment in the code points to M6 where the overlay extends.
   - Recomputes `confidence_class`:
     - `incomplete` if `decision.missing_facts` is non-empty OR `decision.tariff_outcome.implication == "no_data"`.
     - `provisional` if `rule_status` is `provisional` or `pending`, OR `tariff_status` is `provisional` or `pending`.
     - `complete` otherwise.
3. Strict architecture: imports ONLY from `app.core`, `app.schemas`, `app.repositories.rules_repository`, `app.repositories.tariffs_repository`. No LLM. No `httpx`. No `random`. No `datetime.now()`.
4. The method does not mutate the input `EligibilityDecision`; it returns a new one (the schema is frozen).
5. Tests (≥ 8):
   - `agreed` rule + `in_force` tariff + complete facts → `confidence_class='complete'`.
   - `provisional` rule + `in_force` tariff → `confidence_class='provisional'`.
   - `agreed` rule + `provisional` tariff → `confidence_class='provisional'`.
   - `agreed` rule + missing facts → `confidence_class='incomplete'`.
   - `agreed` rule + `no_data` tariff → `confidence_class='incomplete'`.
   - General fallback only (no `rule_id_used`) → `rule_status='agreed'`.
   - `pending` rule status surfaces correctly.
   - The input `EligibilityDecision` is unchanged after the call (immutability check).

When done, summarize:
- the confidence_class precedence (incomplete > provisional > complete)
- what M4 defers to M6 (the status_assertion overlay)
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_status_service.py -v
mypy --strict app/services/deterministic/status_service.py
git add -A
git commit -m "service: status overlay (handbook stage 3, prompt 8)"
```

---

## Prompt 9 — `EvidenceService` composition for eligibility

```
Read source_of_truth_docs/architecture.md §5.1 (EvidenceService signature).
Read app/services/deterministic/evidence_service.py (frozen by Stage 2 Prompt 19 — the lookup interface).
Read app/repositories/evidence_repository.py (frozen by Stage 2 Prompt 14).
Read docs/concepts/rule-corpus.md (evidence_requirement keys on rule_type and corridor).

Stage 2 implemented `EvidenceService.requirements_for(rule_type, corridor)` for the standalone /api/v1/evidence endpoint. Stage 3 needs a thin composer that turns a resolved decision (with its pathway, corridor, and any general rules that fired) into the `evidence_required` list that `EligibilityDecision` carries.

Work in these files:
- app/services/deterministic/evidence_service.py (edit — add composition method; do not change existing lookup method)
- tests/unit/test_evidence_service_composition.py (new)

Requirements:
1. Add one new method to `EvidenceService`:
   `async def compose_for_decision(self, decision: EligibilityDecision, general_rules_result: GeneralRulesResult) -> list[str]`.
2. The composition logic:
   - If `decision.pathway_used` is not None, look up `requirements_for(rule_type=<pathway-derived rule type>, corridor=<exporter-importer>)`. The pathway code maps to a rule_type via a small in-module table:
     - `WO` → `WO`
     - `CTH` → `CTH`
     - `CTSH` → `CTSH`
     - `VNM` → `VNM`
     - `VA` → `VA`
     - `PROCESS` → `PROCESS`
     - Compound codes like `CTH+VNM` use the *first* component's rule_type for evidence (CTH evidence dominates).
   - If `general_rules_result.cumulation_applied`, append the `evidence_requirements_ref` items from the consulted cumulation rule.
   - If `general_rules_result.tolerance_applied`, append the tolerance rule's evidence refs.
   - Always append the universal evidence requirements (where `corridor_scope IS NULL`).
   - Deduplicate by `document_name`, preserve insertion order so cumulation/tolerance specifics appear after the pathway base.
   - Return a list of `document_name` strings (not the full `EvidenceRequirement` rows — those are surfaced via the standalone /evidence endpoint when needed).
3. Strict architecture: same as Stage 2 — imports ONLY from `app.core`, `app.schemas`, `app.repositories.evidence_repository`. No LLM, no `httpx`.
4. Tests (≥ 8):
   - CTH pathway + GHA-NGA corridor → returns CTH-specific docs + universal docs, deduplicated.
   - WO pathway + KEN-RWA → returns WO-specific docs.
   - VNM pathway + cumulation applied → CTH-style docs (since cumulation typically supports a CTH-with-cumulation claim) plus the cumulation evidence overlay; verify the order.
   - PROCESS pathway → returns the PROCESS evidence list.
   - Compound `CTH+VNM` pathway with both components passing → returns CTH evidence (the first component's rule_type).
   - General-fallback decision (`pathway_used=None`) → returns the universal docs only.
   - Tolerance applied → tolerance overlay appended.
   - Result is a deduplicated list (no duplicate document_name strings).

Do not change the existing `requirements_for` method. Do not change the `/api/v1/evidence` route handler.

When done, summarize:
- the pathway-to-rule-type table
- the order of composition (pathway → cumulation → tolerance → universal)
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_evidence_service_composition.py tests/integration/test_evidence_api.py -v
mypy --strict app/services/deterministic/evidence_service.py
git add -A
git commit -m "service: evidence composition for eligibility (handbook stage 3, prompt 9)"
```

The Stage 2 evidence integration tests must still pass — the lookup method is untouched.

---

## Prompt 10 — Hermetic context manager

```
Read source_of_truth_docs/architecture.md §13.3 (runtime enforcement: assert_hermetic context manager).
Read source_of_truth_docs/prd.md §9.1 (determinism: identical inputs produce byte-identical outputs).
Read source_of_truth_docs/build-plan.md §3 M4 Exit ("Hermetic context test: a deliberate httpx.get() call inside EligibilityService.evaluate() raises an assertion failure").

Implement the assert_hermetic context manager that the engine wraps every evaluate() call with.

Work in these files:
- app/core/hermetic.py (new)
- tests/unit/test_hermetic.py (new)

Requirements:
1. `hermetic.py` exposes:
   - `class HermeticBoundaryViolation(RuntimeError)`.
   - `@contextmanager def assert_hermetic()`. On enter:
     - Patches `httpx.AsyncClient.send` and `httpx.Client.send` to raise `HermeticBoundaryViolation` when called.
     - Patches `socket.socket.connect` to raise `HermeticBoundaryViolation` for any non-loopback target. Loopback is allowed because the test DB and engine fixtures use it; production runs on a managed Postgres connection that goes through the connection pool established before the context opens, so the actual evaluate() call should not open new sockets.
     - Patches `random.random`, `random.randint`, `random.choice` to raise `HermeticBoundaryViolation`.
     - Patches `datetime.datetime.now` to raise `HermeticBoundaryViolation`. (`datetime.datetime.fromisoformat` is allowed — it's deterministic.)
     - Refuses to import or call anything from `app.services.llm.*` — a sentinel `sys.modules` check at enter time, and a forbidden-imports guard active during the context.
   - On exit: restores all patches, even on exception.
2. The patches are scoped to the current thread/coroutine via `contextvars` — concurrent `evaluate()` calls do not interfere.
3. The hermetic context records a small `HermeticReport` (entered_at, exited_at, exit_reason) for observability; the report is returned via the context manager's yield value.
4. Strict architecture: this module lives in `app.core` (not `app.services.deterministic`), because services consume it. It imports only standard library modules.
5. Tests (≥ 10):
   - A no-op block inside `assert_hermetic()` exits cleanly.
   - `httpx.AsyncClient().send(...)` inside the context raises `HermeticBoundaryViolation`.
   - `socket.socket().connect(("8.8.8.8", 53))` raises.
   - `socket.socket().connect(("127.0.0.1", 5432))` is allowed (loopback exception).
   - `random.random()` raises.
   - `datetime.datetime.now()` raises.
   - On `HermeticBoundaryViolation`, the patches are still rolled back after the context exits.
   - Concurrent contexts in two `asyncio.gather` tasks each see their own patches (no leakage).
   - `import app.services.llm.qa_service` outside the context succeeds; calling something from that module inside the context raises.
   - The `HermeticReport` records the exit reason (`clean | violation`).

Do not import anything from `app.services.deterministic` here — that would create a circular import.

When done, summarize:
- the patched surface
- the loopback exception rationale
- the test count
```

**You run:**

```bash
pytest tests/unit/test_hermetic.py -v
mypy --strict app/core/hermetic.py
git add -A
git commit -m "core: hermetic context manager (handbook stage 3, prompt 10)"
```

All ≥ 10 tests must pass. The hermetic boundary is a runtime safety net; if any test depends on it being relaxed, the test is wrong, not the boundary.

---

## Prompt 11 — `EligibilityService.evaluate()` top-level orchestration

```
Read source_of_truth_docs/architecture.md §5.1 (EligibilityService signature).
Read source_of_truth_docs/architecture.md §13 (the deterministic boundary; the hermetic context wraps evaluate()).
Read source_of_truth_docs/build-plan.md §3 M4 (the orchestration order: normalize → resolve → evaluate pathways → general rules → status → return).
Read derivative_reference_docs/project-structure.md "Deterministic Engine Execution Order" (the canonical 9-step order).
Read app/services/deterministic/{fact_normalization_service,rule_resolution_service,expression_evaluator,general_origin_rules_service,status_service,evidence_service}.py (the services this orchestrates — frozen by Prompts 2–9).

Implement EligibilityService.evaluate() — the top-level orchestrator that produces a complete EligibilityDecision.

Work in these files:
- app/services/deterministic/eligibility_service.py (new)
- tests/unit/test_eligibility_service.py (new)

Requirements:
1. `EligibilityService` is a plain class constructed with all six deterministic dependencies plus `tariff_resolution_service: TariffResolutionService` (frozen by Stage 2 Prompt 26). One public method:
   ```
   async def evaluate(
       self,
       *,
       hs6_code: str,
       hs_version: str,
       exporter_country: str,
       importer_country: str,
       year: int,
       raw_facts: dict[str, Any],
       computed_at: datetime,
   ) -> EligibilityDecision
   ```
   - `computed_at` is passed in by the caller (the API route or the audit replay). The engine never calls `datetime.now()`.
2. The orchestration order, exactly as project-structure.md prescribes:
   1. **Normalize facts** via `FactNormalizationService.normalize(raw_facts)`.
   2. **Resolve HS6 + rules** via `RuleResolutionService.resolve(hs6_code, hs_version)`. If `HS6NotFoundError`, return early with `failures=[FailureCode.HS6_NOT_FOUND]`, `eligible=False`, `confidence_class='insufficient'`.
   3. **Resolve tariff** via `TariffResolutionService.resolve(...)`. The tariff outcome is needed up front because a `no_data` tariff still produces a complete eligibility verdict (PRD §11 commitment to honest gaps). Tariff is *not* a blocker for eligibility evaluation in v0.1.
   4. **Try pathways in priority order**:
      - For each `psr_rule` returned by `RuleResolutionService`, iterate its `eligibility_rule_pathway` rows in `priority_rank` order.
      - For each pathway, run `ExpressionEvaluator.evaluate(pathway.expression_json, normalized_facts)`.
      - First pathway with `result=True` wins. Set `pathway_used`, `rule_id_used`, `rule_version_used`.
      - Record every attempted pathway in `pathway_evaluations` (PRD §10 audit trail commitment).
      - If all pathways fail or are insufficient, proceed to general rules.
   5. **Apply general rules** via `GeneralOriginRulesService.apply(decision_so_far, normalized_facts)`. If general rules unblock a previously failed pathway (cumulation, tolerance), mark eligibility True.
   6. **Status overlay** via `StatusService.overlay(decision)`.
   7. **Compose evidence** via `EvidenceService.compose_for_decision(decision, general_rules_result)`. Set `decision.evidence_required`.
   8. **Compute confidence_class** as a side-effect of `StatusService.overlay`, then finalize.
   9. Set `legal_basis` to a sorted, deduplicated list of `source_id` UUIDs collected from all consulted rules and rule pathways.
   10. Set `computation_ms` from the elapsed wall time.
3. The entire `evaluate()` body runs inside `assert_hermetic()`. If a `HermeticBoundaryViolation` is raised, it propagates — the API route handler (Prompt 26) translates it.
4. Strict architecture: `eligibility_service.py` imports ONLY from `app.core`, `app.schemas`, and other modules in `app.services.deterministic.*`. No repositories — every DB access goes through the injected sub-services.
5. Tests (≥ 12, using the standard `golden_fixtures` repository fixtures pattern from Stage 2):
   - HS 110311 / GHA-NGA / CTH passes with `tariff_heading_input="1001", tariff_heading_output="1103"` → `eligible=True, pathway_used="CTH"`.
   - HS 110311 / GHA-NGA / CTH fails with `tariff_heading_input="1103", tariff_heading_output="1103"` → `eligible=False, failures=[FailureCode.PATHWAY_CONDITION_UNMET]`.
   - HS 010121 / wholly_obtained=True → `eligible=True, pathway_used="WO"`.
   - HS 721049 / VNM passes with ex_works=10000, non_originating=5000 → `eligible=True, pathway_used="VNM"` (vnom 50 ≤ 55).
   - HS 180631 / CTH fails but VNM passes → `eligible=True, pathway_used="VNM"` (priority fallthrough to second pathway).
   - HS 999999 (unknown) → `eligible=False, failures=[FailureCode.HS6_NOT_FOUND]`.
   - Missing facts produce `confidence_class='insufficient'` and `missing_facts` populated.
   - The `pathway_evaluations` list contains an entry for every pathway tried, in order, with the right result.
   - Cumulation flips a failing VNM to passing (build-plan ≥ 2 cumulation tests; one here, one in Prompt 7 = 2 total covering different orchestration depths).
   - The `legal_basis` list is sorted and deduplicated.
   - The same input produces byte-identical output across two runs (canonical_json hash check).
   - `computed_at` is whatever the caller passed in — the engine never calls `datetime.now()` (verify by patching it to raise and confirming the test still passes).

Do not persist anything. Do not call repositories outside of the injected sub-services. Do not return a wire-shaped DecisionResponse — that is M5's API layer concern.

When done, summarize:
- the orchestration order with the early-exit conditions
- the hermetic wrapping
- the determinism check (byte-identical hash) and how the test asserts it
```

**You run:**

```bash
pytest tests/unit/test_eligibility_service.py -v
mypy --strict app/services/deterministic/eligibility_service.py
git add -A
git commit -m "service: eligibility top-level orchestration (handbook stage 3, prompt 11)"
```

All ≥ 12 tests must pass. Critically, the byte-identical-output test must pass — if it does not, find the determinism leak (a float repr, an unsorted set, an unstable dict iteration) before continuing.

---

## Prompt 12 — Boundary test — real import-graph assertions (replaces Stage 1 stub)

```
Read source_of_truth_docs/architecture.md §13.2 (static enforcement: import-graph assertions).
Read source_of_truth_docs/build-plan.md §3 M4 Exit ("Boundary test passes: pytest tests/boundaries -v shows no LLM imports in deterministic services").
Read tests/boundaries/test_no_llm_in_deterministic.py (the trivial stub from Stage 1 Prompt 12).

Replace the Stage 1 stub with real import-graph assertions. The boundary test is the static counterpart to the runtime hermetic context — together they guarantee the deterministic property.

Work in these files:
- tests/boundaries/test_no_llm_in_deterministic.py (replace the entire file)
- tests/boundaries/_walker.py (new — the import walker, kept private to the test package)

Requirements:
1. `_walker.py` exposes `iter_module_imports(module_path: pathlib.Path) -> Iterator[ImportRecord]` that uses `ast.parse` and walks every `Import` and `ImportFrom` node, yielding `ImportRecord(module_name, imported_name, lineno)`.
2. The boundary test:
   - Walks every `.py` file under `app/services/deterministic/`.
   - For each file, asserts no import of any of the following module prefixes:
     - `anthropic`
     - `openai`
     - `httpx`
     - `requests`
     - `urllib`
     - `urllib3`
     - `aiohttp`
     - any module starting with `llm_`
     - `app.services.llm`
     - `app.services.llm.*`
   - Asserts no `from random import ...` and no `import random`.
   - Asserts no top-level `from datetime import datetime, ...; datetime.now()` patterns. The check is for any `datetime.now` attribute access in module-scope or function-scope source — done via an AST walk for `Attribute(value=Name(id='datetime'), attr='now')`. (Class attribute access is fine; the runtime hermetic context catches actual calls.)
   - Asserts no `uuid.uuid4()` / `uuid.uuid1()` calls in module-scope source. Repositories that need IDs use `uuid.uuid4()` at row-construction time, but those live in `app.repositories.*`, not here. Service-level UUIDs are passed in by the caller.
3. The boundary test runs in CI on every PR. Failure blocks merge. The test does NOT have an opt-out flag.
4. The test produces a clear failure message naming:
   - The offending file and line.
   - The forbidden module or pattern.
   - The remediation: "Move this import to app/services/llm/* or app/services/orchestration/*, or refactor to receive the value as a parameter."
5. Tests-of-the-test (in a separate `tests/boundaries/test_walker.py`):
   - The walker correctly finds an `import httpx` in a synthetic file.
   - The walker correctly finds a `from anthropic import Anthropic` in a synthetic file.
   - The walker does not flag `from typing import Any`.
6. Run the boundary test against the current `app/services/deterministic/` tree from Prompts 2–11. It must pass. If it does not, the offending service has a leak — fix the service, not the test.

Do not weaken any assertion. Do not add an opt-out env var.

When done, summarize:
- the forbidden-imports list
- the AST patterns checked
- the run result against the current deterministic tree (must be PASS; if FAIL, name the file)
```

**You run:**

```bash
pytest tests/boundaries -v
mypy --strict tests/boundaries/_walker.py
git add -A
git commit -m "boundary: real import-graph assertions (handbook stage 3, prompt 12)"
```

The boundary test must pass. From this prompt onward, every PR will run it. Any future deterministic service that introduces a forbidden import is a build-blocker.

---

## Prompt 13 — M4 exit gate — golden case suite, hand-curated, ≥ 10 cases

```
Read source_of_truth_docs/build-plan.md §3 M4 Exit criteria (all 9 bullets).
Read source_of_truth_docs/build-plan.md §3 M13 (the golden test set — Stage 5 will expand to ≥ 50; M4 lays the foundation with ≥ 10).
Read source_of_truth_docs/architecture.md §4.1 (the tests/golden directory).

Run the M4 exit gate. The headline deliverable is the first cut of the golden case suite.

Work in these files:
- tests/golden/__init__.py (new)
- tests/golden/cases/*.yaml (new — at least 10 hand-curated cases, file per case)
- tests/golden/test_golden_replay.py (new — the runner)
- scripts/golden_case_template.py (new — utility to scaffold a new golden case YAML)
- docs/concepts/eligibility-engine.md (new — the engine reference doc, written against the v0.1 implementation)
- docs/handbook.md (edit — append M4 exit section)

Requirements:
1. Each `cases/*.yaml` carries:
   - `case_name: str`
   - `description: str` (1–3 sentences explaining what this case proves)
   - `inputs:`
     - `hs6_code`, `hs_version`, `exporter_country`, `importer_country`, `year`, `raw_facts: dict`
   - `expected:`
     - `eligible: bool`
     - `pathway_used: str | null`
     - `failures: list[str]` (failure code names)
     - `missing_facts: list[str]`
     - `confidence_class: str`
     - `tariff_resolved_tier: int | null`
   - `notes:` (optional, free text — provenance of the test, AfCFTA reference, etc.)
2. The 10+ cases must cover (at minimum):
   - HS 110311 / GHA-NGA / CTH pass.
   - HS 110311 / GHA-NGA / CTH fail (same heading).
   - HS 010121 / GHA-NGA / WO pass.
   - HS 721049 / GHA-NGA / VNM pass.
   - HS 180631 / CIV-GHA / CTH-fails-VNM-passes.
   - HS 110311 / ZAF-NGA / CTH pass + Tier-3 MFN tariff with `implication='afcfta_preference_not_yet_usable'`.
   - HS 110311 / GHA-NGA / missing tariff_heading_input → `confidence_class='insufficient'`.
   - HS 999999 / GHA-NGA → `failures=['HS6_NOT_FOUND']`.
   - One PROCESS pathway case from Stage 2 Test Vector 7 (verifies non-executable pathways get `confidence_class='incomplete'` and surface in `failures` with a non-blocking marker — the engine returns a structured "needs human" outcome, not a crash).
   - One cumulation case where cumulation flips a VNM failure (covers build-plan §3 M4 cumulation tests at engine level).
3. `test_golden_replay.py`:
   - Discovers all YAML files under `cases/`.
   - For each, instantiates `EligibilityService` against a real DB connection (the integration fixture pattern from Stage 2 — uses the operational tables, not mocks).
   - Calls `evaluate()` with the YAML inputs and a fixed `computed_at = "2026-04-15T00:00:00+00:00"`.
   - Asserts every `expected.*` field matches.
   - On mismatch, prints a side-by-side diff of expected vs. observed, with the YAML filename in the failure header.
4. The runner is part of CI. From this prompt onward, golden suite green-on-main is part of the merge gate.
5. `golden_case_template.py` scaffolds a new YAML from prompts (case_name, hs6_code, exporter, importer, year) and a stub `expected` block — used when adding cases in Stage 5 / M13.
6. `docs/concepts/eligibility-engine.md` documents:
   - The 9-step orchestration order (with a small flow diagram in ASCII).
   - The hermetic guarantee (link to `app/core/hermetic.py`).
   - The boundary guarantee (link to `tests/boundaries/test_no_llm_in_deterministic.py`).
   - How to add a new pathway code to the grammar (and the rule that no extension lands without a real-world AfCFTA rule citation).
   - The determinism contract: same fact set + same rule version + same tariff_rate_id ⇒ byte-identical output, verified by `canonical_json` hash.
7. Append `## Stage 3 — Milestone M4 — Complete` to `docs/handbook.md` with:
   - UTC completion timestamp.
   - The exit-criteria verification table.
   - The golden suite results (10/10 pass).
   - The frozen contracts added by M4 (below).
8. Verify each M4 exit criterion:
   - [ ] `EligibilityService.evaluate()` returns a structured decision for HS 110311 + GHA exporter + NGA importer + minimal facts.
   - [ ] All five pathway types (WO, CTH, VNM, VA, PROCESS) have ≥ 2 unit tests each (tally across Prompts 4–11).
   - [ ] Combined expressions (AND, OR) tested with ≥ 5 tests (Prompt 5).
   - [ ] General rules fallback tested with ≥ 3 tests (Prompt 7 + Prompt 11 cumulation case).
   - [ ] Cumulation tested with ≥ 2 tests.
   - [ ] Tolerance tested with ≥ 2 tests.
   - [ ] Boundary test passes: `pytest tests/boundaries -v` shows no LLM imports.
   - [ ] Hermetic context test: a deliberate `httpx.get()` inside `evaluate()` raises (covered by Prompt 10's tests + a fresh assertion in this prompt).
   - [ ] End-to-end smoke: a Python script that builds a minimal fact set, calls `evaluate()`, and asserts a specific verdict for HS 110311 / GHA-NGA passes.

Frozen contracts added by M4:
- `EligibilityDecision` schema.
- `NormalizedFactSet`, `EvaluationResult`, `AtomicCheck`, `ExpressionResult`, `PathwayEvaluation`, `GeneralRulesResult` schemas.
- `app/core/canonical.py` API: `canonical_json`, `sha256_canonical`.
- `app/core/hermetic.py` API: `assert_hermetic`, `HermeticBoundaryViolation`.
- The 9-step orchestration order documented in `docs/concepts/eligibility-engine.md`.
- The boundary-test forbidden-imports list.
- The `tests/golden/cases/*.yaml` schema.

Do not start M5 work in this prompt.

When done, summarize:
- each exit-criterion result (pass/fail)
- the golden case count and pass rate (must be 10/10)
- the frozen contracts
```

**You run:**

```bash
# Exit gate
pytest tests/boundaries -v
pytest tests/golden -v
pytest -q
# End-to-end smoke
python -c "
import asyncio, datetime
from app.services.deterministic.eligibility_service import EligibilityService
from app.di import build_eligibility_service
async def main():
    svc = await build_eligibility_service()
    decision = await svc.evaluate(
        hs6_code='110311', hs_version='HS2017',
        exporter_country='GHA', importer_country='NGA', year=2026,
        raw_facts={'tariff_heading_input': '1001', 'tariff_heading_output': '1103', 'direct_transport': True},
        computed_at=datetime.datetime(2026, 4, 15, tzinfo=datetime.timezone.utc),
    )
    assert decision.eligible is True
    assert decision.pathway_used == 'CTH'
    print('SMOKE PASS')
asyncio.run(main())
"
git add -A
git commit -m "docs: m4 exit note + golden case suite (handbook stage 3, prompt 13)"
git push
```

If every gate passes, **M4 is complete**. Do not touch the deterministic service tree, the schemas added by Prompt 1, the canonical helper, or the hermetic context until M5 is active and the file is inside M5's scope.

---

## Prompt 14 — Alembic migration 4 — `users`, `user_profiles`, `api_keys`

```
Read source_of_truth_docs/architecture.md §11.1, §11.2 (user auth and partner API auth — these schemas).
Read source_of_truth_docs/architecture.md §7 (general schema conventions — UUID PKs, append-only, timestamps).
Read saas_gap_analysis/saas_launch_gap_analysis.md §1.2 (entitlements schema sketch — these tables will later gain subscription/plan FKs).
Read alembic/versions/* (the prior three migrations from Stages 1 and 2 — match the naming convention).

Add the M5 migration that creates user-management tables.

Work in these files:
- alembic/versions/{timestamp}_004_users_and_api_keys.py (new)

Requirements:
1. The migration creates three tables in `public`:
   - `users`:
     - `user_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `supabase_user_id UUID NOT NULL UNIQUE` (the JWT `sub` claim)
     - `email TEXT NOT NULL UNIQUE`
     - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `last_seen_at TIMESTAMPTZ`
     - `is_admin BOOLEAN NOT NULL DEFAULT false`
   - `user_profiles`:
     - `user_id UUID PRIMARY KEY REFERENCES users(user_id) ON DELETE CASCADE`
     - `display_name TEXT`
     - `organization TEXT`
     - `country_iso3 TEXT` (validated against `V01_COUNTRIES` at the application layer; no FK to a country table yet)
     - `default_persona_mode TEXT NOT NULL DEFAULT 'exporter'` (CHECK constraint over `persona_mode_enum`)
     - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`
   - `api_keys`:
     - `api_key_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `user_id UUID REFERENCES users(user_id)` — null when scoped to an organization (future)
     - `organization TEXT` — null when scoped to a user
     - `key_hash TEXT NOT NULL UNIQUE` (Argon2id hash of the secret)
     - `key_prefix TEXT NOT NULL` (the public `ais_live_<keyid>_` portion, indexed for lookup)
     - `scopes JSONB NOT NULL DEFAULT '[]'::jsonb` (list of scope strings)
     - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `last_used_at TIMESTAMPTZ`
     - `revoked_at TIMESTAMPTZ`
     - CHECK that exactly one of `user_id` or `organization` is set.
2. Indexes:
   - `idx_users_email` on `users(email)`.
   - `idx_users_supabase_user_id` on `users(supabase_user_id)` (already unique, but needed for fast lookups).
   - `idx_api_keys_key_prefix` on `api_keys(key_prefix)`.
   - `idx_api_keys_user_id` on `api_keys(user_id)` WHERE `user_id IS NOT NULL`.
3. Downgrade reverses cleanly. Test it.
4. The migration revision identifier is ≤ 32 characters (the AGENTS.md rule from Stage 1 carries forward).
5. **Forward-compatibility constraint (from `saas_launch_gap_analysis.md` §1.2):** Do not add any column-level constraints or composite unique keys that would prevent a future migration from adding a nullable `subscription_id UUID REFERENCES subscriptions(subscription_id)` column to `api_keys` or a nullable `plan_id UUID` column to `users`. The current schema must accept additive-only extension for entitlements.

Do not seed users. Do not create RLS policies (Stage 5 / M12 may add them after authorization tests prove the model).

When done, summarize:
- the three table shapes
- the index list
- the upgrade/downgrade SQL counts
```

**You run:**

```bash
alembic upgrade head
alembic downgrade -1
alembic upgrade head
psql "$DATABASE_DIRECT_URL" -c "\d users"
psql "$DATABASE_DIRECT_URL" -c "\d user_profiles"
psql "$DATABASE_DIRECT_URL" -c "\d api_keys"
git add -A
git commit -m "migration: users + user_profiles + api_keys (handbook stage 3, prompt 14)"
```

---

## Prompt 15 — `UsersRepository` + `POST /auth/sync` endpoint

```
Read source_of_truth_docs/architecture.md §11.1 (first-time login triggers POST /auth/sync).
Read app/repositories/users_repository.py (the Stage 1 stub — extend it).
Read app/api/v1/whoami.py (Stage 1 Prompt 10 — the existing auth-bound route, do not change its contract).

Implement UsersRepository CRUD and the /auth/sync endpoint.

Work in these files:
- app/repositories/users_repository.py (edit — extend with profile + api key methods)
- app/services/users_service.py (new — orchestrates user + profile creation transactionally)
- app/schemas/users.py (new)
- app/api/v1/auth_sync.py (new)
- app/api/router.py (edit — register the route)
- tests/integration/test_auth_sync_api.py (new)

Requirements:
1. `UsersRepository` (extending the Stage 1 stub) gains:
   - `async def get_by_supabase_user_id(supabase_user_id: UUID) -> User | None`.
   - `async def upsert_from_jwt(supabase_user_id: UUID, email: str) -> User` — inserts on first call; updates `last_seen_at` on subsequent calls. Idempotent.
   - `async def get_profile(user_id: UUID) -> UserProfile | None`.
   - `async def upsert_profile(user_id: UUID, **fields) -> UserProfile` — creates if missing, updates otherwise.
   - `async def list_api_keys(user_id: UUID) -> list[ApiKey]` (returns metadata only — never the hash).
2. `UsersService.sync_from_jwt(decoded_jwt: SupabaseJWT) -> SyncResult`:
   - Wraps user upsert + profile creation in a single transaction.
   - On first sync, creates a default profile with `display_name = email.split("@")[0]`.
   - Returns `SyncResult(user, profile, was_created: bool)`.
3. `POST /api/v1/auth/sync`:
   - Auth: Bearer JWT (the standard middleware from Stage 1).
   - Returns `ApiResponse[SyncResponse]` — `{user_id, email, display_name, was_created}`.
   - Idempotent: a second call returns `was_created=False`.
4. Frozen rules carried over from Stage 1: every endpoint emits structured JSON logs with `request_id`. The new endpoint adds `was_created` to the log.
5. Strict architecture: `UsersService` lives in `app/services/` (not `deterministic/` — it is an orchestration service, and it will be touched by LLM-side flows in Stage 4). It does not import LLM code, but it does not need to be on the deterministic boundary.
6. Tests (≥ 8):
   - First sync creates user + profile, returns `was_created=True`.
   - Second sync with the same JWT returns `was_created=False`.
   - Concurrent first syncs (two requests with the same JWT in `asyncio.gather`) result in exactly one user row.
   - Missing JWT → 401.
   - Malformed JWT → 401.
   - The created profile has `default_persona_mode='exporter'`.
   - `last_seen_at` updates on the second sync.
   - The user row's `email` matches the JWT claim exactly.

Do not change the existing `/whoami` route. Do not introduce API key issuance — that is a Stage 5 / M11 concern when partner outreach starts.

When done, summarize:
- the new repository methods
- the /auth/sync request/response shape
- the test cases
```

**You run:**

```bash
pytest tests/integration/test_auth_sync_api.py -v
# Live smoke
curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" https://api.afcfta.live/api/v1/auth/sync | jq -e '.data.user_id'
git add -A
git commit -m "api: users + auth sync (handbook stage 3, prompt 15)"
git push
```

---

## Prompt 16 — Alembic migration 5 — `cases`, `case_documents`, `case_facts`

```
Read source_of_truth_docs/architecture.md §7.1 (cases) and §7.2 (case_documents) and §7.3 (case_facts).
Read source_of_truth_docs/prd.md §10.1 (facts as first-class entities).
Read app/core/fact_keys.py (the registry — every fact_key written into case_facts must exist here; enforced at the service layer in Prompt 19).

Add the case + facts + documents migration.

Work in these files:
- alembic/versions/{timestamp}_005_cases_facts_documents.py (new)

Requirements:
1. The migration creates three tables in `public`:
   - `cases`:
     - `case_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `user_id UUID NOT NULL REFERENCES users(user_id)`
     - `title TEXT NOT NULL`
     - `summary TEXT`
     - `status TEXT NOT NULL DEFAULT 'open'` (CHECK in `('open', 'closed', 'archived')`)
     - `hs6_code TEXT` (denormalized for list filtering; nullable until the case has a product)
     - `exporter_country TEXT`
     - `importer_country TEXT`
     - `year INT`
     - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `deleted_at TIMESTAMPTZ` (soft delete; `IS NULL` means active)
   - `case_documents`:
     - `document_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `case_id UUID NOT NULL REFERENCES cases(case_id) ON DELETE CASCADE`
     - `user_id UUID NOT NULL REFERENCES users(user_id)`
     - `storage_path TEXT NOT NULL`
     - `original_filename TEXT NOT NULL`
     - `mime_type TEXT`
     - `size_bytes BIGINT NOT NULL`
     - `document_role TEXT` (CHECK in `('invoice', 'bill_of_lading', 'coo', 'supplier_decl', 'other')`)
     - `uploaded_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `deleted_at TIMESTAMPTZ`
   - `case_facts`:
     - `fact_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `case_id UUID NOT NULL REFERENCES cases(case_id) ON DELETE CASCADE`
     - `fact_key TEXT NOT NULL`
     - `fact_value JSONB NOT NULL`
     - `provenance TEXT NOT NULL` (CHECK in `('user_entered', 'extracted_from_chat', 'extracted_from_document', 'inferred')`)
     - `source_message_id UUID` (no FK yet — `case_messages` is M8)
     - `source_document_id UUID REFERENCES case_documents(document_id)`
     - `trust_level TEXT NOT NULL` (CHECK in `('high', 'medium', 'low')`)
     - `effective_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `superseded_at TIMESTAMPTZ`
     - `superseded_by UUID REFERENCES case_facts(fact_id)`
     - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
2. Indexes:
   - `idx_cases_user_id` on `cases(user_id)` WHERE `deleted_at IS NULL`.
   - `idx_cases_user_status` on `cases(user_id, status)` WHERE `deleted_at IS NULL`.
   - `idx_case_documents_case_id` on `case_documents(case_id)`.
   - `idx_case_facts_case_active` on `case_facts(case_id)` WHERE `superseded_at IS NULL`.
   - `idx_case_facts_case_key_active` on `case_facts(case_id, fact_key)` WHERE `superseded_at IS NULL`.
3. Constraint: `case_facts` enforces at most one active row per `(case_id, fact_key)` via a partial unique index `WHERE superseded_at IS NULL`. This makes "current value" lookups O(1) and prevents duplicate active facts.
4. Downgrade reverses cleanly.

Do not create the decisions tables here (Prompt 22). Do not create case_messages (M8).

When done, summarize:
- the three table shapes
- the partial unique index on case_facts
- the upgrade/downgrade SQL counts
```

**You run:**

```bash
alembic upgrade head
alembic downgrade -1
alembic upgrade head
psql "$DATABASE_DIRECT_URL" -c "\d cases"
psql "$DATABASE_DIRECT_URL" -c "\d case_documents"
psql "$DATABASE_DIRECT_URL" -c "\d case_facts"
git add -A
git commit -m "migration: cases + facts + documents (handbook stage 3, prompt 16)"
```

---

## Prompt 17 — Cases + facts models and schemas

```
Read alembic/versions/{timestamp}_005_cases_facts_documents.py (Prompt 16's migration — match the column shapes exactly).
Read app/db/models/* (the existing model conventions from Stages 1 and 2).
Read app/schemas/* (the existing schema conventions).

Add SQLAlchemy models and Pydantic schemas for cases, case_facts, and case_documents.

Work in these files:
- app/db/models/cases.py (new)
- app/db/models/facts.py (new)
- app/schemas/cases.py (new)
- app/schemas/facts.py (new)
- tests/unit/test_cases_models.py (new)
- tests/unit/test_facts_models.py (new)

Requirements:
1. `cases.py` declares `Case`, `CaseDocument` (case documents live here, not in a separate file — they are tightly coupled and only ever queried in the case scope).
2. `facts.py` declares `CaseFact`. Note: this file is named `facts.py`, not `case_facts.py`, to match the existing repository naming pattern.
3. Pydantic schemas:
   - `CaseCreateRequest` — `title`, optional `summary`, `hs6_code`, `exporter_country`, `importer_country`, `year`.
   - `CaseUpdateRequest` — all fields optional; `status` allowed but soft-delete is via DELETE not PATCH.
   - `CaseResponse` — full case shape including `created_at`, `updated_at`.
   - `CaseListResponse` — `items: list[CaseResponse]`, `total: int`.
   - `FactAddRequest` — `fact_key`, `fact_value: Any`, `provenance` (default `user_entered`), `trust_level` (default `high`), optional `source_document_id`.
   - `FactSupersedeRequest` — `fact_value: Any`, `provenance`, `trust_level`, optional `source_document_id`. Creates a new row, does not mutate.
   - `FactResponse` — full fact shape including supersession metadata.
   - `FactSetResponse` — `case_id`, `facts: list[FactResponse]` (active only), `as_of: datetime`.
4. Validation:
   - `CaseCreateRequest.title` non-empty, ≤ 200 chars.
   - `FactAddRequest.fact_key` must exist in `app.core.fact_keys.FACT_KEYS` (validator runs at the schema layer for fast rejection; the service layer also enforces, for defense in depth).
   - `FactAddRequest.provenance` must be one of the four enum values.
5. Tests cover schema validation and model round-trip (insert + select via SQLAlchemy session against a SQLite in-memory engine), ≥ 8 tests total.

Do not implement repositories or services here. Do not write API routes.

When done, summarize:
- the model fields per table
- the schema set
- any gotchas about the `superseded_by` self-reference
```

**You run:**

```bash
pytest tests/unit/test_cases_models.py tests/unit/test_facts_models.py -v
mypy --strict app/db/models/cases.py app/db/models/facts.py app/schemas/cases.py app/schemas/facts.py
git add -A
git commit -m "models: cases + facts + documents (handbook stage 3, prompt 17)"
```

---

## Prompt 18 — `CasesRepository` + `CasesService` CRUD

```
Read source_of_truth_docs/architecture.md §6 (one repository per model file).
Read source_of_truth_docs/architecture.md §11.3 (authorization: a user can only read/write their own cases).

Implement CasesRepository and CasesService for case CRUD with authorization.

Work in these files:
- app/repositories/cases_repository.py (new)
- app/services/cases_service.py (new)
- app/core/exceptions.py (edit — add CaseNotFoundError, CaseAccessDeniedError)
- tests/unit/test_cases_repository.py (new)
- tests/unit/test_cases_service.py (new)

Requirements:
1. `CasesRepository` exposes:
   - `async def create(case: CaseCreate) -> Case`
   - `async def list_by_user(user_id: UUID, *, status: str | None = None, limit: int = 50, offset: int = 0) -> tuple[list[Case], int]` (returns rows + total count for pagination)
   - `async def get(case_id: UUID) -> Case | None`
   - `async def update(case_id: UUID, fields: dict) -> Case`
   - `async def soft_delete(case_id: UUID) -> Case` — sets `deleted_at = now()`, does not cascade.
   - All queries that read cases filter `WHERE deleted_at IS NULL` by default. A separate `get_including_deleted` method exists for audit replay scenarios.
2. `CasesService` exposes the same methods but all of them:
   - Accept a `caller_user_id: UUID` parameter.
   - Enforce that the caller owns the case (or is admin). If not, raise `CaseAccessDeniedError`.
   - On `get`/`update`/`delete` of a non-existent or already-deleted case (for non-admin callers), raise `CaseNotFoundError` (do not leak the existence of other users' cases).
3. Strict architecture: `CasesService` imports `CasesRepository` only. No deterministic services. No LLM. The audit_log entry for case mutations is written by the API layer in Prompt 20 (or the service layer if cleaner — agent's call, but justify in the summary).
4. Tests (≥ 12):
   - Create returns a case with a fresh UUID.
   - List filters by user_id and excludes deleted cases.
   - List with `status='closed'` returns only closed cases.
   - Get returns the case to its owner.
   - Get raises `CaseAccessDeniedError` for a non-owner.
   - Get raises `CaseNotFoundError` for a missing case.
   - Update from owner succeeds.
   - Update from non-owner raises `CaseAccessDeniedError`.
   - Soft delete sets `deleted_at` and the case no longer appears in list.
   - Soft delete twice is idempotent (no error, `deleted_at` not changed on the second call).
   - Admin can read any case (verify the `is_admin=true` path).
   - Pagination returns the correct slice and total count.

When done, summarize:
- the authorization rule (owner OR admin)
- the soft-delete semantics
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_cases_repository.py tests/unit/test_cases_service.py -v
mypy --strict app/repositories/cases_repository.py app/services/cases_service.py
git add -A
git commit -m "service: cases CRUD with authorization (handbook stage 3, prompt 18)"
```

---

## Prompt 19 — `FactsRepository` with supersession semantics

```
Read source_of_truth_docs/architecture.md §7.3 (the supersession invariant: updates do not mutate; insert + mark old superseded).
Read source_of_truth_docs/prd.md §10.1 ("the same fact set" semantics for what-if scenarios).
Read alembic/versions/{timestamp}_005_cases_facts_documents.py (the partial unique index on (case_id, fact_key) WHERE superseded_at IS NULL).

Implement FactsRepository with append-only supersession.

Work in these files:
- app/repositories/facts_repository.py (new)
- app/services/facts_service.py (new)
- tests/unit/test_facts_repository.py (new)
- tests/unit/test_facts_service.py (new)

Requirements:
1. `FactsRepository` exposes:
   - `async def add(case_id: UUID, fact_key: str, fact_value: Any, provenance: str, trust_level: str, source_document_id: UUID | None) -> CaseFact`. Inserts a new row. If an active row with the same (case_id, fact_key) exists, raises `ActiveFactExistsError(fact_key)` — the caller must use `supersede` instead.
   - `async def supersede(case_id: UUID, fact_key: str, new_value: Any, provenance: str, trust_level: str, source_document_id: UUID | None) -> CaseFact`. In a single transaction:
     - Finds the active row for `(case_id, fact_key)`.
     - Inserts the new row first (unique index would block this — see below).
     - Sets the old row's `superseded_at = now()` and `superseded_by = new_row.fact_id`.
     - Returns the new row.
     - To satisfy the partial unique index, the implementation either (a) does the supersession in two statements within the transaction with the old row updated first, or (b) uses `WITH insert AS ... UPDATE ...` CTE — the agent picks one and documents the choice.
   - `async def list_active(case_id: UUID) -> list[CaseFact]` — returns active rows sorted by `fact_key`.
   - `async def list_history(case_id: UUID, fact_key: str) -> list[CaseFact]` — returns the full chain (active and superseded), sorted by `created_at`.
   - `async def get_active(case_id: UUID, fact_key: str) -> CaseFact | None`.
2. `FactsService` exposes the same methods but:
   - Accepts a `caller_user_id: UUID` and verifies ownership of the case via `CasesService.get` (which already raises if the caller doesn't own it).
   - Re-validates `fact_key` against `app.core.fact_keys.FACT_KEYS` even though the schema layer also validates — defense in depth.
   - Enforces `fact_value` type compatibility with the registry (numeric values are not silently stringified).
3. The supersession semantics produce a fact_set snapshot that is deterministic: for any case at any moment, `list_active(case_id)` returns the exact set the engine would consume.
4. Tests (≥ 14):
   - Add a fact creates an active row.
   - Adding the same `fact_key` twice without supersession raises `ActiveFactExistsError`.
   - Supersede creates a new active row and marks the old one superseded.
   - Supersede with no prior active row falls back to add (or raises — agent picks; whichever, document it).
   - `superseded_by` on the old row points to the new row's `fact_id`.
   - `list_active` returns only the latest version for each key.
   - `list_history` returns both rows in created order.
   - The partial unique index is exercised: a manual SQL insert that bypasses the repository violates and raises (verifies the DB-level guarantee).
   - Type validation: setting `wholly_obtained = "yes"` raises (boolean only).
   - Authorization: a non-owner cannot add or supersede.
   - Concurrent supersession: two simultaneous `supersede` calls produce exactly one new active row (use a serializable transaction or proper locking; the agent justifies the approach in the summary).
   - Source-document linkage: `source_document_id` is preserved on the new row.
   - `provenance='extracted_from_chat'` is allowed; `'extracted_from_random'` raises.
   - Trust level normalizes lowercase.

When done, summarize:
- the supersession transaction shape
- how concurrent supersessions are made safe
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_facts_repository.py tests/unit/test_facts_service.py -v
mypy --strict app/repositories/facts_repository.py app/services/facts_service.py
git add -A
git commit -m "service: facts repo + service with supersession (handbook stage 3, prompt 19)"
```

The concurrent-supersession test is critical. If it fails, the supersession path has a race that will corrupt fact-set snapshots in production — fix it now.

---

## Prompt 20 — Cases API endpoints (CRUD + authorization)

```
Read source_of_truth_docs/architecture.md §9 (case endpoints contract).
Read source_of_truth_docs/architecture.md §11.3 (authorization rules — owner only, except admin).
Read app/api/v1/whoami.py (the existing route shape — match the pattern).

Wire the case CRUD endpoints.

Work in these files:
- app/api/v1/cases.py (new)
- app/api/router.py (edit — register the routes)
- tests/integration/test_cases_api.py (new)

Requirements:
1. Routes (all behind Bearer JWT, all under `/api/v1`):
   - `POST /cases` → `CaseCreateRequest` → `ApiResponse[CaseResponse]` (201).
   - `GET /cases?status=&limit=&offset=` → `ApiResponse[CaseListResponse]` (200). Lists the caller's cases.
   - `GET /cases/{case_id}` → `ApiResponse[CaseResponse]` (200) or 404.
   - `PATCH /cases/{case_id}` → `CaseUpdateRequest` → `ApiResponse[CaseResponse]` (200).
   - `DELETE /cases/{case_id}` → 204 (empty body) on success; 404 if missing.
2. Error mapping:
   - `CaseNotFoundError` → 404 with `{detail, request_id}`.
   - `CaseAccessDeniedError` → 404 (do NOT leak existence — return as if missing).
   - Validation errors → 422 with field-level detail.
3. The route handlers do not call repositories directly — they call `CasesService` only.
4. Every state-changing route writes one `audit_log` row (Prompt 23 implements `AuditRepository`; for Prompt 20, use a thin local helper that the Prompt 23 implementation will replace cleanly).
5. Tests (≥ 18, integration against the real test DB):
   - All five endpoints' happy paths.
   - 404 on missing case.
   - 404 on accessing another user's case (the IDOR test — critical).
   - 401 on missing JWT.
   - 422 on empty title.
   - List with status filter returns only matching cases.
   - List with pagination returns correct slice and total.
   - Soft delete removes from list but not from get-by-id-with-admin.
   - Admin can list any user's cases via an explicit query param (deferred to a separate prompt; for now, just verify admin can GET any case).
   - Concurrent create from same user produces two distinct cases (different UUIDs).
   - The `audit_log` row is written for create / update / delete (assuming Prompt 23's table exists; if not, this assertion is staged behind a fixture flag).

When done, summarize:
- each route's wire contract
- the IDOR mitigation (404 not 403)
- the test count
```

**You run:**

```bash
pytest tests/integration/test_cases_api.py -v
# Live smoke
curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" -H "Content-Type: application/json" \
  -d '{"title": "Wheat flour to NGA", "hs6_code": "110311", "exporter_country": "GHA", "importer_country": "NGA", "year": 2026}' \
  https://api.afcfta.live/api/v1/cases | jq -e '.data.case_id'
git add -A
git commit -m "api: cases CRUD endpoints (handbook stage 3, prompt 20)"
git push
```

---

## Prompt 21 — Facts API endpoints (GET, POST, PATCH supersede)

```
Read source_of_truth_docs/architecture.md §9 (facts endpoints).
Read app/api/v1/cases.py (Prompt 20 — the route pattern).

Wire the facts endpoints under cases.

Work in these files:
- app/api/v1/facts.py (new — separate file even though routes are nested under cases, for clarity)
- app/api/router.py (edit — register the routes)
- tests/integration/test_facts_api.py (new)

Requirements:
1. Routes (all behind Bearer JWT, all under `/api/v1/cases/{case_id}`):
   - `GET /facts` → `ApiResponse[FactSetResponse]` (200). Returns active facts only.
   - `GET /facts/history?fact_key=` → `ApiResponse[list[FactResponse]]` (200). Full supersession chain for one key.
   - `POST /facts` → `FactAddRequest` → `ApiResponse[FactResponse]` (201). Adds a new fact.
   - `PATCH /facts/{fact_id}` → `FactSupersedeRequest` → `ApiResponse[FactResponse]` (200). Supersedes an active fact. The path UUID identifies the fact being superseded; if it is not active or belongs to a different case, return 404.
2. The handlers always go through `FactsService` (which goes through `CasesService` for ownership). No direct repository access.
3. Error mapping:
   - `FactNotFoundError` → 404.
   - `ActiveFactExistsError` on POST → 409 with a hint `{detail, suggested_action: "use PATCH /facts/{fact_id} to supersede"}`.
   - `UnknownFactKeyError` → 422.
   - `FactTypeError` → 422.
4. Tests (≥ 14):
   - POST a new fact returns 201 with the new fact_id.
   - POST a duplicate fact_key returns 409.
   - PATCH supersedes correctly; the response is the new fact, with `superseded_by` field on the old fact populated.
   - GET returns active facts sorted by fact_key.
   - GET history returns the full chain.
   - PATCH on a non-active fact returns 404.
   - PATCH on another user's case returns 404.
   - POST with unknown fact_key returns 422.
   - POST with wrong type (string for boolean) returns 422.
   - POST on another user's case returns 404.
   - The supersede chain renders correctly in the API response (the `superseded_by` UUID round-trips).
   - GET facts on an empty case returns `{facts: [], as_of: <timestamp>}`.
   - Pagination is not exposed on facts GET (active set is bounded by the partial unique index).
   - Concurrent supersedes from the API surface result in exactly one new active row.

When done, summarize:
- each route's wire contract
- the 409-vs-404 distinction (duplicate vs missing)
- the test count
```

**You run:**

```bash
pytest tests/integration/test_facts_api.py -v
# Live smoke (case_id from Prompt 20)
CASE_ID=$(curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" -H "Content-Type: application/json" \
  -d '{"title": "Smoke test", "hs6_code": "110311", "exporter_country": "GHA", "importer_country": "NGA", "year": 2026}' \
  https://api.afcfta.live/api/v1/cases | jq -r '.data.case_id')
curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" -H "Content-Type: application/json" \
  -d '{"fact_key": "tariff_heading_input", "fact_value": "1001"}' \
  "https://api.afcfta.live/api/v1/cases/$CASE_ID/facts" | jq -e '.data.fact_id'
git add -A
git commit -m "api: facts endpoints with supersession (handbook stage 3, prompt 21)"
git push
```

---

## Prompt 22 — Alembic migration 6 — `decisions`, `decision_evaluations`, `audit_log`

```
Read source_of_truth_docs/architecture.md §7.4 (decisions, decision_evaluations).
Read source_of_truth_docs/architecture.md §7.6 (audit_log).
Read source_of_truth_docs/prd.md §10.2 (decisions as first-class persisted entities).
Read source_of_truth_docs/data-strategy.md §13 (immutability and replay).
Read saas_gap_analysis/saas_launch_gap_analysis.md §1.4 (usage metering — decisions table must support per-user aggregation), §6.1 (GDPR DSR workflow — anonymization, not deletion, of decision rows).

Add the M5 migration that creates the persistence tables for decisions and audit.

Work in these files:
- alembic/versions/{timestamp}_006_decisions_and_audit.py (new)

Requirements:
1. The migration creates three tables in `public`:
   - `decisions`:
     - `decision_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `case_id UUID NOT NULL REFERENCES cases(case_id)`
     - `user_id UUID NOT NULL REFERENCES users(user_id)`
     - `hs6_id TEXT NOT NULL REFERENCES hs6_product(hs6_id)`
     - `exporter_country TEXT NOT NULL`
     - `importer_country TEXT NOT NULL`
     - `decision_type TEXT NOT NULL` (CHECK in `('eligibility', 'tariff', 'evidence', 'composite')`)
     - `fact_set_hash TEXT NOT NULL`
     - `fact_set_snapshot JSONB NOT NULL`
     - `rule_version_used TEXT`
     - `rule_id_used UUID REFERENCES psr_rule(rule_id)`
     - `pathway_used TEXT`
     - `tariff_rate_id UUID REFERENCES tariff_rate(rate_id)`  -- nullable; null when tariff resolution is no_data
     - `outcome JSONB NOT NULL`
     - `outcome_hash TEXT NOT NULL`
     - `confidence_class TEXT NOT NULL` (CHECK in `('complete', 'provisional', 'incomplete')`)
     - `failures JSONB`
     - `missing_facts JSONB`
     - `evidence_required JSONB`
     - `legal_basis JSONB`
     - `computed_at TIMESTAMPTZ NOT NULL DEFAULT now()`
     - `computation_ms INT`
     - `replay_verified_at TIMESTAMPTZ`
   - `decision_evaluations`:
     - `evaluation_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `decision_id UUID NOT NULL REFERENCES decisions(decision_id) ON DELETE CASCADE`
     - `pathway_code TEXT NOT NULL`
     - `evaluation_result TEXT NOT NULL` (CHECK in `('satisfied', 'failed', 'insufficient')`)
     - `failure_reasons JSONB`
     - `facts_consulted JSONB`
     - `trace JSONB`
     - `evaluated_at TIMESTAMPTZ NOT NULL DEFAULT now()`
   - `audit_log`:
     - `audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
     - `user_id UUID REFERENCES users(user_id)`
     - `api_key_id UUID REFERENCES api_keys(api_key_id)`
     - `request_id TEXT NOT NULL`
     - `action TEXT NOT NULL`
     - `resource_type TEXT NOT NULL`
     - `resource_id UUID NOT NULL`
     - `metadata JSONB`
     - `ip_address INET`
     - `user_agent TEXT`
     - `occurred_at TIMESTAMPTZ NOT NULL DEFAULT now()`
2. Indexes:
   - `idx_decisions_case_id` on `decisions(case_id)`.
   - `idx_decisions_user_id` on `decisions(user_id)`.
   - `idx_decisions_outcome_hash` on `decisions(outcome_hash)` (for replay duplicate detection).
   - `idx_decisions_computed_at` on `decisions(computed_at DESC)` (for "recent decisions" replay job).
   - `idx_decisions_user_computed` on `decisions(user_id, computed_at DESC)` (for per-user usage metering queries — see `saas_launch_gap_analysis.md` §1.4; a future `usage_events` materialized view or async aggregation will use this index to count decisions per user per billing period without a full table scan).
   - `idx_decision_evaluations_decision_id` on `decision_evaluations(decision_id)`.
   - `idx_audit_log_user_id` on `audit_log(user_id)`.
   - `idx_audit_log_resource` on `audit_log(resource_type, resource_id)`.
   - `idx_audit_log_occurred_at` on `audit_log(occurred_at DESC)`.
3. Append-only enforcement: a `BEFORE UPDATE` trigger on `decisions` raises an exception unless the only changed column is `replay_verified_at`. Same trigger on `decision_evaluations` and `audit_log` (no updates allowed at all on the latter two — full append-only). The agent writes the trigger functions in PL/pgSQL and includes them in the migration.
4. **GDPR erasure compatibility (from `saas_launch_gap_analysis.md` §6.1):** The `decisions` and `audit_log` tables reference `user_id` via FK. GDPR erasure does NOT delete these rows — it anonymizes the `users` row (see `data-strategy.md` §14.5). The append-only triggers must therefore NOT prevent updates to the `users` table itself. Verify that the trigger functions are scoped to `decisions`, `decision_evaluations`, and `audit_log` only, and that `ON DELETE` behavior on the `user_id` FK is `SET NULL` (not `CASCADE`) so that user deletion orphans decisions rather than destroying the audit trail. If `user_id` on `decisions` is `NOT NULL`, add a comment in the migration noting that the GDPR erasure script will anonymize the `users` row rather than delete it, preserving referential integrity.
5. Downgrade reverses cleanly, including the triggers.

Do not start writing services or repositories yet. The migration is the contract.

When done, summarize:
- the three table shapes
- the trigger logic
- the index list
```

**You run:**

```bash
alembic upgrade head
alembic downgrade -1
alembic upgrade head
psql "$DATABASE_DIRECT_URL" -c "\d decisions"
psql "$DATABASE_DIRECT_URL" -c "\d decision_evaluations"
psql "$DATABASE_DIRECT_URL" -c "\d audit_log"
# Verify the trigger blocks an unauthorized update
psql "$DATABASE_DIRECT_URL" -c "
do \$\$ begin
  insert into users (supabase_user_id, email) values (gen_random_uuid(), 'trigger-test@example.com');
end \$\$;
" || true
git add -A
git commit -m "migration: decisions + decision_evaluations + audit_log + append-only triggers (handbook stage 3, prompt 22)"
```

---

## Prompt 23 — Decisions + audit models, schemas, and repositories

```
Read alembic/versions/{timestamp}_006_decisions_and_audit.py (Prompt 22 — match shapes).
Read source_of_truth_docs/architecture.md §6 (one repository per model file).

Add models, schemas, and repositories for decisions and audit.

Work in these files:
- app/db/models/decisions.py (new)
- app/db/models/audit.py (new)
- app/schemas/audit.py (new)
- app/repositories/decisions_repository.py (new)
- app/repositories/audit_repository.py (new)
- tests/unit/test_decisions_repository.py (new)
- tests/unit/test_audit_repository.py (new)

Requirements:
1. `decisions.py` declares `Decision` and `DecisionEvaluation`.
2. `audit.py` declares `AuditLog`.
3. `audit.py` schemas:
   - `AuditLogEntry` — full row shape.
   - `AuditLogListResponse` — paginated list.
4. `DecisionsRepository` exposes:
   - `async def insert(decision_record: DecisionRecord) -> Decision` — single transactional write of `decisions` + N `decision_evaluations`. The repository is the only sanctioned writer; service code does not bypass it.
   - `async def get(decision_id: UUID) -> Decision | None`.
   - `async def list_by_case(case_id: UUID, limit: int = 50, offset: int = 0) -> tuple[list[Decision], int]`.
   - `async def list_recent_for_replay(limit: int) -> list[Decision]` — sampled by random ordering for the daily replay job (Prompt 27). Uses `ORDER BY random() LIMIT n` against the index.
   - `async def get_evaluations(decision_id: UUID) -> list[DecisionEvaluation]`.
   - `async def mark_replay_verified(decision_id: UUID, verified_at: datetime) -> None` — the only sanctioned update path; uses the trigger-allowed column.
5. `AuditRepository` exposes:
   - `async def insert(entry: AuditLogEntry) -> AuditLog`.
   - `async def list_by_user(user_id: UUID, limit: int = 50, offset: int = 0) -> tuple[list[AuditLog], int]`.
   - `async def list_by_resource(resource_type: str, resource_id: UUID) -> list[AuditLog]`.
6. The decision insert is transactional — partial writes are impossible. If the `decision_evaluations` insert fails, the `decisions` insert rolls back.
7. Tests (≥ 14):
   - Insert decision + 1 evaluation succeeds.
   - Insert decision + 3 evaluations succeeds.
   - Inserting a decision with a `decision_evaluations` constraint violation rolls the decision back (no orphan rows).
   - Get returns the decision with all fields.
   - List by case returns ordered by `computed_at DESC`.
   - List recent for replay returns at most N rows.
   - Mark replay verified updates only `replay_verified_at`.
   - The append-only trigger blocks any other update (verified by attempting `UPDATE decisions SET pathway_used='X'` and asserting the trigger raises).
   - Audit log insert succeeds.
   - Audit log list filters correctly by user_id and resource.
   - Concurrent decision inserts produce two distinct rows.
   - The `outcome` JSONB round-trips losslessly (Decimals, UUIDs, datetimes — verified via `canonical_json`).
   - The `fact_set_snapshot` round-trips losslessly.
   - `list_recent_for_replay` returns a different sample on different calls (probabilistic test with a high N).

When done, summarize:
- the repository methods
- the transactional insert shape
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_decisions_repository.py tests/unit/test_audit_repository.py -v
mypy --strict app/db/models/decisions.py app/db/models/audit.py app/repositories/decisions_repository.py app/repositories/audit_repository.py
git add -A
git commit -m "repo: decisions + audit (handbook stage 3, prompt 23)"
```

---

## Prompt 24 — `AuditService.persist_decision()` — canonical hashing, transactional write

```
Read source_of_truth_docs/architecture.md §5.3 (AuditService signature).
Read source_of_truth_docs/architecture.md §13.4 (replay test is the ultimate guarantee — persist must capture exactly what replay will reconstruct).
Read source_of_truth_docs/prd.md §10.2 (every eligibility evaluation writes to decisions with a content hash of inputs).
Read app/core/canonical.py (the canonical hashing helper from Prompt 1).

Implement AuditService.persist_decision(). This is the inverse of the engine: where evaluate() is read-only, persist_decision() is write-only. Together they form the round-trip that replay verifies.

Work in these files:
- app/services/audit_service.py (new)
- tests/unit/test_audit_service_persist.py (new)

Requirements:
1. `AuditService` is constructed with `decisions_repo: DecisionsRepository`, `audit_repo: AuditRepository`, `facts_repo: FactsRepository`. One method in this prompt:
   `async def persist_decision(self, decision: EligibilityDecision, *, case_id: UUID, user_id: UUID, request_id: str, ip_address: str | None = None, user_agent: str | None = None) -> Decision`.
2. The method:
   - Snapshots the active fact set: `facts = await facts_repo.list_active(case_id)` and serializes to a sorted dict `{fact_key: fact_value}`. This is `fact_set_snapshot`.
   - Computes `fact_set_hash = sha256_canonical(fact_set_snapshot)`.
   - Computes `outcome_hash = sha256_canonical(decision_outcome_payload)` where `decision_outcome_payload` is the canonical projection of `EligibilityDecision` minus `computation_ms` and minus `computed_at` (those are not part of the determinism contract — they are observability metadata).
   - Builds a `DecisionRecord` with all 21 columns from the schema.
   - Builds N `DecisionEvaluationRecord` rows from `decision.pathway_evaluations`.
   - Calls `decisions_repo.insert(record)` — the repo handles the transaction.
   - Calls `audit_repo.insert(AuditLogEntry(action='decision.created', resource_type='decision', resource_id=decision_id, ...))`.
   - Returns the persisted `Decision` row.
3. The hashing is the only place where `canonical_json` interacts with DB writes. If the engine produces a payload that does not round-trip through `canonical_json` losslessly, that is a bug in the schemas (Prompt 1) — fix it there, not here.
4. The persist operation is idempotent on the level of the API contract: a second call with the same inputs produces a different `decision_id` (decisions are append-only event-style records), but the `outcome_hash` is the same. Tests verify both.
5. Tests (≥ 12):
   - Persist a known decision; the row exists in `decisions` with the right `fact_set_hash` and `outcome_hash`.
   - The N pathway evaluations are persisted in order.
   - The `audit_log` row is written with `action='decision.created'`.
   - Persisting twice produces two rows with the same `outcome_hash`.
   - The `fact_set_snapshot` JSONB is exactly the active fact set at the moment of the call.
   - The `outcome` JSONB round-trips through `canonical_json` to the same hash.
   - A decision for a non-existent case raises (the FK fires).
   - The transaction holds: a deliberate failure injected after the decisions insert but before the audit_log insert leaves zero decision rows.
   - Hashes are stable across runs (determinism check).
   - `computation_ms` is stored but excluded from the `outcome_hash` computation.
   - `computed_at` is stored but excluded from the `outcome_hash` computation.
   - `request_id` is propagated to the `audit_log` row.

Do not implement replay. Prompt 25 owns it.

When done, summarize:
- the `outcome_hash` exclusion rules (computation_ms, computed_at)
- the transactional shape (decisions + evaluations + audit_log all-or-nothing)
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_audit_service_persist.py -v
mypy --strict app/services/audit_service.py
git add -A
git commit -m "service: audit persist_decision (handbook stage 3, prompt 24)"
```

---

## Prompt 25 — `AuditService.replay()` — byte-identical verification

```
Read source_of_truth_docs/architecture.md §13.4 (replay test is the ultimate guarantee).
Read source_of_truth_docs/prd.md §9.1 (identical inputs produce byte-identical outputs).
Read source_of_truth_docs/build-plan.md §3 M5 Exit ("POST /api/v1/decisions/{id}/replay returns {replay_status: 'success', outcome_match: true}").

Implement AuditService.replay(). The replay reconstructs the exact inputs from the persisted snapshot and re-runs the engine, then asserts byte-identical output.

Work in these files:
- app/services/audit_service.py (edit — add replay method)
- app/schemas/audit.py (edit — add ReplayResult schema)
- tests/unit/test_audit_service_replay.py (new)
- tests/integration/test_audit_replay_e2e.py (new)

Requirements:
1. `ReplayResult` schema:
   - `decision_id: UUID`
   - `replay_status: str` (`success | mismatch | error`)
   - `outcome_match: bool`
   - `original_outcome_hash: str`
   - `replayed_outcome_hash: str`
   - `mismatched_fields: list[str]` (only populated on mismatch — the diff)
   - `replayed_at: datetime`
   - `replay_mode: str` (`snapshot_frozen` for v0.1 — Stage 5 may extend with `legacy_live_fallback` per the assistant_replay schema in `endpoints.md`, but not in this prompt)
2. `AuditService.replay(decision_id: UUID, *, eligibility_service: EligibilityService) -> ReplayResult`:
   - Loads the persisted `Decision` row. If missing, raise `DecisionNotFoundError`.
   - Reconstructs the inputs:
     - `hs6_code`, `hs_version`, `exporter_country`, `importer_country`, `year` from the row.
     - `raw_facts`: from `fact_set_snapshot` directly — not from `case_facts`. The snapshot is the source of truth for replay; `case_facts` may have been superseded since.
     - `computed_at`: the original `computed_at`. Replay uses the same timestamp so the engine's behavior under any future time-dependent logic is bounded.
   - Runs `eligibility_service.evaluate(...)` with the reconstructed inputs.
   - Recomputes `outcome_hash` from the new decision via `sha256_canonical`.
   - Compares against the persisted `outcome_hash`.
   - On match: writes `replay_verified_at = now()` to the persisted row (the only allowed update path) and returns `replay_status='success'`.
   - On mismatch: returns `replay_status='mismatch'` with the field-level diff. Does NOT update `replay_verified_at`. Does write an `audit_log` row with `action='decision.replay_mismatch'` for alerting.
3. The replay does NOT use the case's current fact set. The whole point is that supersession of facts post-decision must not change the historical decision's replay result.
4. Tests (≥ 10 unit + 4 integration):
   - **Unit:** Replay of a known decision returns `outcome_match=True`.
   - Replay sets `replay_verified_at`.
   - Replay of a non-existent decision raises.
   - Replay of a decision whose underlying rule was deleted post-decision still succeeds because `rule_version_used` and `fact_set_snapshot` are frozen (the engine reads the rule via `RuleResolutionService`; the test scenario is constructed by superseding the rule in `psr_rule` between persist and replay — the engine should still find it via `rule_version_used`. If your schema does not yet support rule versioning at this granularity, the test asserts the documented limitation, and a TODO marker for Stage 5 is added).
   - Replay with a deliberately mismatched outcome (achieved by patching the engine to return a different `pathway_used`) returns `replay_status='mismatch'` with `pathway_used` in `mismatched_fields`.
   - On mismatch, an `audit_log` row is written.
   - The hash comparison ignores `computation_ms` and `computed_at` (the persist-side exclusion is mirrored here).
   - **Integration:** Persist a decision via `evaluate()` + `persist_decision()`, then replay via `replay()` — outcome_match True.
   - Same scenario but with the case's facts superseded between persist and replay → still match (proves the snapshot is the source of truth).
   - Replay of HS 110311 / GHA-NGA / CTH pass works end-to-end.
   - Replay of HS 110311 / GHA-NGA / CTH fail works end-to-end.

The replay is the final guarantee. If it fails on the happy path, find and fix the determinism leak before continuing.

When done, summarize:
- the input reconstruction rules (snapshot, not live facts)
- the mismatch diff shape
- the test cases
```

**You run:**

```bash
pytest tests/unit/test_audit_service_replay.py tests/integration/test_audit_replay_e2e.py -v
mypy --strict app/services/audit_service.py
git add -A
git commit -m "service: audit replay with byte-identical verification (handbook stage 3, prompt 25)"
```

The integration tests must pass. If `outcome_match=False` shows up on the happy path, do not move on — the engine has a non-determinism that will fail the M5 exit gate.

---

## Prompt 26 — `POST /api/v1/cases/{case_id}/decisions` — the headline endpoint

```
Read source_of_truth_docs/architecture.md §9.5 (the wire shape of POST /cases/{case_id}/decisions).
Read source_of_truth_docs/build-plan.md §3 M5 Exit ("POST /api/v1/cases/{case_id}/decisions for HS 110311 / GHA→NGA returns the structured eligibility + tariff + evidence response").
Read source_of_truth_docs/prd.md §8.1 F-E-07 (every decision persists with a content hash).

Wire the headline decision endpoint — the public-facing entry into the engine.

Work in these files:
- app/api/v1/decisions.py (new)
- app/api/router.py (edit — register the routes)
- tests/integration/test_decisions_api.py (new)

Requirements:
1. `POST /api/v1/cases/{case_id}/decisions`:
   - Auth: Bearer JWT (or API Key — but the API key path is Stage 5 / M11, not M5; for now, JWT only is fine).
   - Request: `DecisionRequest` (the schema from Prompt 1).
   - Response: `ApiResponse[DecisionResponse]` (200) — the wire shape includes `decision_id` and the architecture §9.5 fields.
   - Sets response headers: `X-AIS-Case-Id`, `X-AIS-Decision-Id`, `X-AIS-Audit-URL` (the audit URL is `/api/v1/decisions/{decision_id}/trace`).
2. The handler:
   - Verifies case ownership via `CasesService.get(case_id, caller_user_id)`.
   - If the request includes `facts` inline, those facts are added to the case via `FactsService.add` (or supersede if active rows exist) before evaluation. This is the "form-style" entry point per architecture §9.5.
   - Calls `EligibilityService.evaluate(...)` with `computed_at = datetime.now(timezone.utc)`. The route is the *only* sanctioned caller of `datetime.now()` in this entire request path; the engine and downstream services receive the timestamp as a parameter.
   - Calls `AuditService.persist_decision(...)`.
   - Returns the wire-shaped `DecisionResponse` — built from the persisted `Decision` row (so the `decision_id` is real).
3. Error mapping:
   - `CaseNotFoundError` / `CaseAccessDeniedError` → 404.
   - `HS6NotFoundError` from the engine → 404 (because the case may be malformed).
   - `UnknownFactKeyError` / `FactTypeError` from inline facts → 422.
   - `HermeticBoundaryViolation` → 500 with a redacted `request_id` reference. Logged at ERROR level. This must never reach the user as a 200.
   - Validation errors → 422.
4. Tests (≥ 12, integration):
   - HS 110311 / GHA-NGA / CTH happy path returns `eligible=True, pathway_used='CTH'` and a persisted `decision_id`.
   - The same request twice produces two `decision_id`s with the same `outcome_hash`.
   - HS 110311 with same-heading inputs returns `eligible=False, failures=['PATHWAY_CONDITION_UNMET']`.
   - HS 999999 returns 404.
   - Missing tariff data returns `tariff_outcome.implication='no_data'` but `eligible=True/False` per the rule (PRD §11 honest-gap commitment).
   - The `audit_log` row is written with `action='decision.created'`.
   - Inline facts are added to the case and visible in subsequent `GET /facts`.
   - 401 on missing JWT.
   - 404 on another user's case.
   - 422 on unknown fact_key.
   - The `X-AIS-Decision-Id` header matches the response body's `decision_id`.
   - Replay the just-created decision → `outcome_match=True`.

When done, summarize:
- the wire contract additions (the three response headers)
- where datetime.now() is allowed (the route, nowhere else)
- the test cases
```

**You run:**

```bash
pytest tests/integration/test_decisions_api.py -v
# Live smoke — the headline command
CASE_ID=$(curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" -H "Content-Type: application/json" \
  -d '{"title": "Wheat flour vertical slice", "hs6_code": "110311", "exporter_country": "GHA", "importer_country": "NGA", "year": 2026}' \
  https://api.afcfta.live/api/v1/cases | jq -r '.data.case_id')
DECISION=$(curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" -H "Content-Type: application/json" \
  -d '{"hs6_id": "110311", "exporter_country": "GHA", "importer_country": "NGA", "year": 2026, "facts": {"tariff_heading_input": "1001", "tariff_heading_output": "1103", "direct_transport": true}}' \
  "https://api.afcfta.live/api/v1/cases/$CASE_ID/decisions")
echo "$DECISION" | jq -e '.data.eligible == true and .data.pathway_used == "CTH" and .data.decision_id != null'
echo "$DECISION" | jq -r '.data.decision_id' > /tmp/decision_id
git add -A
git commit -m "api: POST decisions — the headline endpoint (handbook stage 3, prompt 26)"
git push
```

If the headline endpoint returns the correct shape with `decision_id` populated, the vertical slice is one prompt away from closed.

---

## Prompt 27 — Decision retrieval, replay, trace endpoints + daily replay CLI

```
Read source_of_truth_docs/architecture.md §9.5 (decision endpoints — GET, replay, trace).
Read source_of_truth_docs/build-plan.md §3 M5 In scope ("Daily replay job (manual-trigger CLI in v0.1; scheduled later): picks 100 random recent decisions, replays each, alerts on mismatch").

Wire the rest of the decision-side surface: GET, replay, trace endpoints, plus the manual-trigger replay CLI.

Work in these files:
- app/api/v1/decisions.py (edit — add three more routes)
- app/schemas/decisions.py (edit — add DecisionTraceResponse)
- scripts/replay_decisions.py (new — the manual-trigger CLI)
- tests/integration/test_decisions_api_retrieval.py (new)
- tests/integration/test_replay_cli.py (new)

Requirements:
1. New routes (all under `/api/v1`, all behind Bearer JWT or API Key — for now, JWT only):
   - `GET /cases/{case_id}/decisions?limit=&offset=` → `ApiResponse[list[DecisionResponse]]` (200). Lists case's decisions, ownership-checked.
   - `GET /decisions/{decision_id}` → `ApiResponse[DecisionResponse]` (200). Anyone with case access can read; admin can read any.
   - `POST /decisions/{decision_id}/replay` → `ApiResponse[ReplayResult]` (200).
   - `GET /decisions/{decision_id}/trace` → `ApiResponse[DecisionTraceResponse]` (200). Includes:
     - The `Decision` row.
     - All `DecisionEvaluation` rows in evaluated order.
     - The original `fact_set_snapshot`.
     - The `legal_basis` resolved into source citation strings (joins to `source_registry`).
2. `DecisionTraceResponse` is a fat read-side projection. The agent picks whether to compose it in the route or in a thin `DecisionsService.get_trace()` — either is fine; document the choice in the summary.
3. `replay_decisions.py`:
   - CLI invocation: `python -m scripts.replay_decisions --sample 100 [--since-hours 24] [--dry-run]`.
   - Picks N random recent decisions via `DecisionsRepository.list_recent_for_replay`.
   - Calls `AuditService.replay(decision_id, eligibility_service=...)` for each.
   - Prints a summary report: `n_attempted, n_success, n_mismatch, n_error`.
   - On any mismatch, exits non-zero and prints the decision_ids and mismatch diffs.
   - Writes a JSON report to `data/reports/replay_{utc_isoformat}.json`.
   - Idempotent: rerunning is safe; `replay_verified_at` is updated on success but the persistence row is unchanged.
4. The CLI is not in CI in v0.1. It is meant to be invoked manually nightly until M12 wires up scheduling. The build-plan §3 M12 picks this up.
5. Tests (≥ 10):
   - GET decision returns the persisted shape.
   - GET decision for a non-owner returns 404.
   - POST replay returns `outcome_match=True` on a known good decision.
   - POST replay returns 404 for missing decision.
   - GET trace returns the full audit object with N evaluations.
   - GET trace for a decision that exists but whose case the user does not own returns 404.
   - List by case returns ordered DESC by `computed_at`.
   - Pagination on list works.
   - **CLI:** `replay_decisions.py --sample 5` against a seeded set of 5 decisions reports `n_success=5`.
   - **CLI:** with one deliberately mismatched persisted outcome, the CLI exits non-zero.

When done, summarize:
- each route's wire contract
- the CLI flags and report shape
- the test count
```

**You run:**

```bash
pytest tests/integration/test_decisions_api_retrieval.py tests/integration/test_replay_cli.py -v
# Live smoke
DECISION_ID=$(cat /tmp/decision_id)
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/decisions/$DECISION_ID" | jq -e '.data.decision_id'
curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/decisions/$DECISION_ID/replay" | jq -e '.data.outcome_match == true'
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/decisions/$DECISION_ID/trace" | jq -e '.data.evaluations | length > 0'
# CLI smoke
python -m scripts.replay_decisions --sample 5
git add -A
git commit -m "api+cli: decision retrieval + replay + trace + replay CLI (handbook stage 3, prompt 27)"
git push
```

The replay endpoint and the trace endpoint together make the "every decision is auditable" PRD commitment real. If any of these checks fail, the audit guarantee is theoretical, not actual.

---

## Prompt 28 — M5 exit gate — vertical slice end-to-end + Stage 4 handoff

```
Read source_of_truth_docs/build-plan.md §3 M5 Exit criteria (all 8 bullets).
Read source_of_truth_docs/build-plan.md §1.1 ("vertical slice marker: at end of M5, a non-frontend test suite proves the entire deterministic path works for a single corridor and product through the partner-API entrypoint").

Run the M5 exit gate. The headline deliverable is a vertical-slice end-to-end script that exercises the full path from "user signs in" to "decision is persisted, retrieved, and replayed byte-identical".

Work in these files:
- scripts/vertical_slice_e2e.sh (new — the curl-based proof that build-plan §3 M5 Exit demands)
- scripts/vertical_slice_e2e.py (new — Python equivalent for CI)
- docs/concepts/audit-and-replay.md (new — the audit + replay reference doc)
- docs/handbook.md (edit — append M5 + Stage 3 exit section)

Requirements:
1. `vertical_slice_e2e.sh`:
   - Accepts `BASE_URL` (default `http://localhost:8000`) and `JWT` (required) env vars.
   - Steps (each must succeed; any failure exits non-zero):
     1. `POST /api/v1/auth/sync` → captures `user_id`.
     2. `POST /api/v1/cases` with title "Vertical slice — wheat flour" → captures `case_id`.
     3. `POST /api/v1/cases/{case_id}/facts` for `tariff_heading_input=1001`.
     4. `POST /api/v1/cases/{case_id}/facts` for `tariff_heading_output=1103`.
     5. `POST /api/v1/cases/{case_id}/facts` for `direct_transport=true`.
     6. `POST /api/v1/cases/{case_id}/decisions` with HS 110311 / GHA-NGA / 2026 → captures `decision_id`. Asserts `eligible=true, pathway_used='CTH'`.
     7. `GET /api/v1/decisions/{decision_id}` → asserts the same shape.
     8. `POST /api/v1/decisions/{decision_id}/replay` → asserts `outcome_match=true`.
     9. `GET /api/v1/decisions/{decision_id}/trace` → asserts ≥ 1 evaluation row.
     10. Prints `VERTICAL SLICE PASS` on success.
2. `vertical_slice_e2e.py`: Python `httpx`-based equivalent, runnable in CI.
3. `docs/concepts/audit-and-replay.md` documents:
   - The `fact_set_hash` and `outcome_hash` shapes.
   - The append-only invariant (and the trigger that enforces it).
   - The replay contract (snapshot is the source of truth, not live facts).
   - The replay CLI usage.
   - The eventual scheduled replay (M12 will pick this up).
4. Append `## Stage 3 — Milestone M5 — Complete` and `## Stage 3 — Complete` to `docs/handbook.md` with:
   - UTC completion timestamp.
   - The exit-criteria verification table.
   - The vertical-slice script output.
   - The frozen contracts added by M5 (below).
   - A "Deferred to Stage 4" list — anything the agent wanted to pull forward but did not (status_assertion overlay, chat orchestration, etc.).
5. Verify each M5 exit criterion:
   - [ ] **Vertical slice end-to-end**: the curl/Python script signs in, creates a case, adds facts, posts a decision, retrieves the decision, replays it, and verifies byte-identical output.
   - [ ] `POST /api/v1/cases/{case_id}/decisions` for HS 110311 / GHA→NGA returns the structured eligibility + tariff + evidence response per Architecture §9.5.
   - [ ] `decisions` table contains the persisted decision with non-null `fact_set_hash`, `outcome_hash`, `rule_version_used`.
   - [ ] `POST /api/v1/decisions/{id}/replay` returns `{"replay_status": "success", "outcome_match": true}` for the persisted decision.
   - [ ] `audit_log` row written for the decision.
   - [ ] Soft-deleting a case does not delete its decisions; decisions remain queryable via decision ID.
   - [ ] Fact supersession: PATCHing a fact inserts a new row; the **old** row is updated with `superseded_at = now()` and `superseded_by` pointing to the **new** row's `fact_id`. The new row has `superseded_at IS NULL` and `superseded_by IS NULL`. The old row remains queryable for audit.
   - [ ] Authorization tests: user A cannot access user B's case (≥ 5 tests).
   - [ ] Test coverage on `services/` ≥ 80%.

Frozen contracts added by M5:
- `users`, `user_profiles`, `api_keys`, `cases`, `case_documents`, `case_facts`, `decisions`, `decision_evaluations`, `audit_log` schemas.
- The append-only triggers on `decisions`, `decision_evaluations`, `audit_log`.
- The case + facts API surface (Prompts 20, 21).
- The decision API surface (Prompts 26, 27).
- `POST /auth/sync` shape (Prompt 15).
- The `fact_set_hash` and `outcome_hash` algorithm (Prompt 1's `canonical_json` + `sha256_canonical`).
- The replay contract (Prompt 25 — snapshot-frozen, not live-facts).
- The replay CLI report shape (Prompt 27).

The file ends with the single line: `Next: Stage 4 — Conversation & UI (milestones M6, M7, M8, M9, M10). See stage-4 handbook.`

Do not start any Stage 4 work. Do not create M6 / M7 / M8 prompts.

When done, summarize:
- every exit-criterion result (pass/fail)
- the vertical-slice script result (must be PASS)
- the deferred items
- the full frozen contracts list
```

**You run:**

```bash
# Stage 3 exit gate — run these in order:

# 1. Engine + boundary + golden suite
pytest tests/boundaries -v
pytest tests/golden -v
pytest tests/unit/test_eligibility_service.py tests/unit/test_audit_service_persist.py tests/unit/test_audit_service_replay.py -v
pytest tests/integration/test_audit_replay_e2e.py tests/integration/test_decisions_api.py tests/integration/test_decisions_api_retrieval.py -v

# 2. Coverage gate
pytest --cov=app/services --cov-report=term-missing | grep -E "TOTAL.*[8-9][0-9]%|TOTAL.*100%"

# 3. Vertical slice — the headline exit criterion
export JWT="$DEV_JWT"
export BASE_URL="https://api.afcfta.live"
bash scripts/vertical_slice_e2e.sh
python -m scripts.vertical_slice_e2e

# 4. Migration round-trip
alembic downgrade base && alembic upgrade head

# 5. Daily replay CLI smoke
python -m scripts.replay_decisions --sample 10

# 6. CI green
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion' | grep -q "success"

# 7. Secret scan
gitleaks detect --config .gitleaks.toml --redact

# If every check passes:
git add docs/handbook.md docs/concepts/audit-and-replay.md docs/concepts/eligibility-engine.md
git commit -m "docs: close handbook stage 3 (engine and vertical slice)"
git push
```

If every gate passes, **Stage 3 is complete**. The vertical slice is closed. The deterministic engine is real, persistent, and byte-replayable. Do not touch `app/services/deterministic/`, `app/services/audit_service.py`, the persistence schemas, or the boundary test until Stage 4 is active and those files are inside Stage 4's scope.

---

## 7. Summary of what Stage 3 ships

By the end of Prompt 28, the following are live and reproducible:

- `EligibilityService.evaluate()` returns a complete deterministic decision for any in-scope HS6 + corridor + fact set. The orchestration walks the documented 9-step order: normalize → resolve rules → resolve tariff → try pathways in priority order → apply general rules → status overlay → compose evidence → finalize → hash.
- The deterministic boundary is enforced by both static import-graph analysis (`tests/boundaries/test_no_llm_in_deterministic.py`) and runtime hermetic context (`app/core/hermetic.py`). Any service that imports `httpx`, `random`, `datetime.now`, or anything from `app/services/llm/*` fails the build.
- The expression evaluator handles all five pathway types (WO, CTH, VNM, VA, PROCESS), the four compound operators (`all`, `any`, `not`, `every_non_originating_input`), and derived variables (`vnom_percent`, `va_percent`) — exactly the surface the Stage 2 grammar froze.
- `GeneralOriginRulesService` reads the YAML-encoded Annex 2 rules from Stage 2 and applies cumulation, tolerance, and minimal-operations checks. No legal logic is hard-coded; the YAML is the source of truth.
- The first cut of the golden case suite (≥ 10 hand-curated cases) runs in CI on every PR. Failure blocks merge.
- Every decision is persisted with a canonically-hashed `fact_set_snapshot` and `outcome_hash`. The `decisions`, `decision_evaluations`, and `audit_log` tables are append-only, enforced by `BEFORE UPDATE` triggers.
- `POST /api/v1/decisions/{id}/replay` reconstructs the exact inputs from the snapshot and re-runs the engine, asserting byte-identical output. The integration test for HS 110311 / GHA-NGA / CTH passes end-to-end.
- The vertical-slice script — sign in, create case, add facts, post decision, retrieve, replay, trace — runs against the live API and prints `VERTICAL SLICE PASS`.
- Authorization is enforced at the service layer, not the route layer. A user cannot access another user's case, facts, decisions, or trace. IDOR-style attacks return 404, not 403, to avoid leaking existence.
- Soft-deleting a case does not delete its decisions; the audit trail is permanent regardless of case lifecycle.

The system now has a working, replayable, auditable decision engine on top of the Stage 2 corpora. Every architectural commitment in PRD §10 is implemented and tested. Stage 4 can build the chat layer and UI on top of this substrate without changing any of its contracts.

---

## 8. Frozen contracts after Stage 3

These cannot be changed in Stages 4–5 without re-running Stage 3 verification:

| Contract | Shape |
|---|---|
| `EligibilityDecision` schema | All 17 fields, `frozen=True` Pydantic model |
| `app/core/canonical.py` | `canonical_json(payload) -> bytes`, `sha256_canonical(payload) -> str` |
| `app/core/hermetic.py` | `assert_hermetic()` context manager with the patched surface from Prompt 10 |
| Boundary test forbidden-imports list | The list in Prompt 12 — no removals |
| 9-step engine orchestration | The order documented in `docs/concepts/eligibility-engine.md` |
| `users` / `user_profiles` / `api_keys` schemas | Migration 4 |
| `cases` / `case_documents` / `case_facts` schemas | Migration 5; partial unique index on (case_id, fact_key) WHERE superseded_at IS NULL |
| `decisions` / `decision_evaluations` / `audit_log` schemas | Migration 6 with append-only triggers |
| `POST /api/v1/auth/sync` | Returns `{user_id, email, display_name, was_created}` |
| `POST/GET/PATCH/DELETE /api/v1/cases` | The five-route CRUD surface from Prompt 20 |
| `GET/POST/PATCH /api/v1/cases/{case_id}/facts` | The supersession-aware surface from Prompt 21 |
| `POST /api/v1/cases/{case_id}/decisions` | The headline endpoint from Prompt 26, including the three response headers |
| `GET /api/v1/decisions/{id}` | Returns persisted shape |
| `POST /api/v1/decisions/{id}/replay` | Returns `ReplayResult` with `outcome_match` |
| `GET /api/v1/decisions/{id}/trace` | Returns `DecisionTraceResponse` |
| Replay snapshot rule | Replay reconstructs from `fact_set_snapshot`, never from live `case_facts` |
| `outcome_hash` exclusion rule | `computation_ms` and `computed_at` are excluded from the hash |
| The first ≥ 10 golden case YAMLs | Schema and content; Stage 5 may add cases but must not modify these |

**SaaS extensibility commitments (from `saas_launch_gap_analysis.md`):**

The frozen contracts above are additive-only: they lock the current columns, constraints, and API shapes but explicitly permit the following future extensions without re-running Stage 3 verification:

- Adding nullable FK columns to `users` or `api_keys` for entitlements/subscriptions (`saas_launch_gap_analysis.md` §1.2). These are `ALTER TABLE ADD COLUMN` operations that do not modify existing columns.
- Creating new tables (`subscriptions`, `plans`, `usage_events`, `webhook_subscriptions`) that reference Stage 3 tables via FK. Stage 3 tables do not gain new NOT NULL constraints from these additions.
- Creating materialized views or read-only aggregation queries over `decisions` for usage metering (`saas_launch_gap_analysis.md` §1.4). The `idx_decisions_user_computed` index exists to support this.
- Adding a GDPR erasure admin script that anonymizes `users.email` and `user_profiles` fields while preserving `decisions` and `audit_log` rows intact (`saas_launch_gap_analysis.md` §6.1). The append-only triggers on `decisions` are not affected because erasure modifies `users`, not `decisions`.
- Adding API rate-limit headers or tier-aware rate limiting at the middleware layer (`saas_launch_gap_analysis.md` §5.2). The route shapes and response bodies are frozen; response headers beyond the three specified in Prompt 26 may be added.

---

## 9. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-15 | Initial approved draft. Companion to PRD, Data Strategy, Architecture, Build Plan, Stage 1 + 2 handbooks. Covers M4 and M5. |
| v0.2 | 2026-04-16 | Integrated `saas_launch_gap_analysis.md` v0.1. Added SaaS exclusions to §1 non-goals with forward-compatibility groundwork notes. Added `saas_launch_gap_analysis.md` to §2 primary references. Added working rule 12 (schema designs accommodate SaaS extensibility). Updated Prompt 14 with entitlements forward-compatibility constraint (§1.2). Updated Prompt 22 with usage metering index and GDPR erasure compatibility notes (§1.4, §6.1). Added SaaS extensibility commitments to §8 frozen contracts. No prompts added, removed, or reordered; no existing contracts modified. |

**Previous document in sequence:** `handbook_stage_2_data_substrate.md` — Stage 2 Data Substrate (M1, M2, M3).
**Next document in sequence:** Stage 4 — Conversation & UI (milestones M6, M7, M8, M9, M10).
