# AIS v0.1 Vibecoding Handbook — Stage 2: Data Substrate

> **Version:** v0.2
> **Status:** Approved for execution
> **Document date:** 2026-04-16
> **Depends on:** `prd.md` v0.1, `data-strategy.md` v0.1, `architecture.md` v0.1, `build-plan.md` v0.1, `handbook_stage_1_foundation.md` v0.1, `saas_launch_gap_analysis.md` v0.1
> **Covers:** Milestones M1 (Data backbone), M2 (Rule corpus), M3 (Tariff corpus + resolver) from `build-plan.md` §3
> **Output:** `hs6_product` loaded end-to-end through the universal ingestion pipeline, Appendix IV PSRs queryable, Annex 2 general rules encoded, evidence catalog populated, WITS ingested, three-tier tariff resolver returning structured fallback chains for NGA↔GHA and all pilot corridors
> **Time estimate:** 13–21 calendar days at solo-founder pace (3–5 days M1, 5–10 days M2, 5–8 days M3)

---

## 0. How to read this stage

This is **Stage 2 of 5** of the vibecoding handbook. Every rule from Stage 1 still applies: you copy each prompt into Claude Code or Cursor, let the agent do the work, then run the commands in the `You run` block yourself. Do not skip ahead. Do not reorder.

| Stage | Milestones | Output |
|---|---|---|
| 1. Foundation | M0 | Hello-world end-to-end auth working |
| **2. Data substrate** | **M1, M2, M3** | **HS6 + rules + tariff resolver queryable** |
| 3. Engine & vertical slice | M4, M5 | Replayable eligibility decision for one product |
| 4. Conversation & UI | M6–M10 | Chat-style frontend with cards and citations |
| 5. Broadening, hardening & launch | M11–M13 | Pilot-ready afcfta.live |

By the end of Stage 2, you still have no eligibility engine. What you have is three interlocking corpora (HS6, rules, tariffs), each ingested through the same five-stage pipeline (acquire → land → validate → normalize → promote), each provenance-stamped, each queryable via read-only API endpoints. Every data commitment the PRD and Data Strategy make must be achievable on the foundation Stage 2 lays. If it isn't, the defect surfaces here — not in M4 when the engine lights up.

Stage 2 is where the data strategy becomes real code. Every shortcut you take here is a replay-integrity bug later. Prefer the slower, audited path every time.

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

## 1. Non-goals for Stage 2

Stage 2 ships the data. It explicitly does **not** ship:

- The eligibility engine (M4 / Stage 3). The expression grammar is *defined* and *validated* in Stage 2, but nothing evaluates a pathway against facts yet.
- Decision persistence, audit, or replay (M5 / Stage 3).
- Q&A chunking, embeddings, or pgvector use (M6 / Stage 4). The pgvector extension was provisioned in Stage 1 but remains unused.
- Status assertions overlay (M6 / Stage 4 timing). The `status_assertion` table is not created in Stage 2; `rule_status` on `psr_rule` is sufficient for M2.
- Router, intent classification, fact extraction (M7 / Stage 4).
- Case persistence, chat orchestration, SSE (M8 / Stage 4).
- Any frontend work beyond what already ships from Stage 1 (M9–M10 / Stage 4).
- National customs scrapers — SARS, NCS, GRA, KRA, DGD CIV, DGD SEN, TRA, URA, RRA (M11 / Stage 5). Stage 2 relies on WITS as the single tariff source.
- WTO Tariff Download Facility cross-check (M11 / Stage 5).
- Rate limits (M12 / Stage 5).
- Sentry, error tracking beyond structured logs (M12 / Stage 5).
- Legal documents — ToS, privacy policy, cookie consent, AUP, DPA template (SaaS gap T0 — pre-pilot, not code). Stage 2 lays the attribution data foundation for gap item 0.5 but does not draft the legal text.
- Entitlements, subscriptions, or payment schema (SaaS gap T1). Stage 2 only ensures schema non-collision per working rule 12.
- Incident response plans, SLA definitions, or monitoring escalation runbooks (SaaS gap T2). Stage 2 focuses on data correctness; operational maturity is a Stage 5 / post-build concern.
- Product analytics instrumentation, in-app feedback, or session recording (SaaS gap T3). No frontend work in Stage 2.
- User-facing help center, onboarding flows, or account management UI (SaaS gap T4). No frontend work in Stage 2.
- API changelog, rate limit documentation, sandbox environment, or webhook design (SaaS gap T5). Read-only endpoints ship; partner-readiness is post-v0.1.
- GDPR erasure tooling (SaaS gap T6 §6.1). Stage 2 creates system data only; erasure tooling targets user data in Stage 3+ tables.
- Security model documentation, penetration test records (SaaS gap T6 §6.2–6.3). Documented in Stage 5 / M12.
- Bus factor documentation, secret rotation procedures, backup verification schedules (SaaS gap T7). Operational continuity is a pre-pilot concern, not a Stage 2 code concern.

If the coding agent starts scaffolding any of the above during Stage 2, stop it and redirect to the next prompt. If the agent reaches for an LLM library, a scraping library, or anything that talks to Anthropic, that is a red flag — Stage 2 is fully deterministic.

---

## 2. Primary references

The coding agent should read these before each prompt where they are named. They are the source of truth; nothing in this handbook overrides them.

- `source_of_truth_docs/prd.md` §5 (Core Features), §11 (Data strategy summary), §12 (design principles)
- `source_of_truth_docs/data-strategy.md` §3 (HS nomenclature), §4 (Rule corpus), §5 (Tariff corpus), §7 (Source registry), §9 (Ingestion workflow), §12 (Salvage plan), §13 (Versioning)
- `source_of_truth_docs/architecture.md` §4.1 (repo layout), §4.2 (layer responsibilities), §5 (service inventory), §7 (runtime tables — not relevant to Stage 2), §13 (deterministic boundary)
- `source_of_truth_docs/build-plan.md` §3 M1, M2, M3 (entrance / in-scope / out-of-scope / exit for all three)
- `derivative_reference_docs/FastAPI_layout.md` §5–§8 (schemas), §2 (service boundaries)
- `derivative_reference_docs/project-structure.md` (whole file — reference for where things go)
- `handbook_stages/handbook_stage_1_foundation.md` §7 (frozen contracts — Stage 2 must not break these)
- `saas_gap_analysis/saas_launch_gap_analysis.md` §T0 (0.5 — source attribution), §T1 (1.2, 1.4 — entitlements and metering awareness), §T2 (2.4 — corpus update notifications design), §T6 (6.1 — GDPR erasure forward-compatibility)

The PRD, Data Strategy, and Architecture are final. If a prompt reads ambiguous against them, the prompt is wrong — raise it, don't silently interpret.

---

## 3. Working rules

The rules from Stage 1 §3 carry forward unchanged. Two additions specific to data work:

1. The coding agent creates and edits files. You run all shell commands yourself.
2. After every prompt that changes code, you run the verification commands in the `You run` block before moving to the next prompt.
3. If a prompt changes a public contract (route shape, env var name, migration), the contract is frozen from the next prompt onward.
4. If the agent proposes additional dependencies beyond what a prompt names, it must justify each one in its summary. Reject speculative additions.
5. Every prompt that touches the database requires an Alembic migration. Ad-hoc DDL is never acceptable.
6. Every prompt that adds an env var must also add it to `.env.example` with a safe development default.
7. No secret of any kind is committed. `gitleaks` already runs in CI from Stage 1, Prompt 25.
8. **New for Stage 2 — No data promotion without provenance.** Every row that lands in an operational table (`hs6_product`, `psr_rule`, `tariff_rate`, `evidence_requirement`, etc.) must carry a resolvable `source_id` pointing at a `source_registry` row. Agents are not permitted to insert operational rows with a null or placeholder `source_id`. If a prompt appears to require a `source_id` but none has been registered, the earlier prompt in the chain is broken — stop and fix it upstream.
9. **New for Stage 2 — Staging is non-negotiable.** No acquired artifact lands directly in an operational table. Every source flows: acquire → `staging.*_raw` → validate → normalize → promote. Short-circuiting this path to "save time" defeats replay and is rejected.
10. **New for Stage 2 — Confidence gates and hand-audits are not optional.** M2 has a hand-audit gate (sample 30 rules; ≥ 90% pass rate). M3 has a resolver coverage gate. If a gate fails, the prompt's exit criteria are not met. Continuing anyway produces bad data that will surface as eligibility defects in Stage 3.
11. **New for Stage 2 — Source attribution metadata is mandatory (SaaS gap 0.5).** Every `source_registry` row must have `citation_preferred` populated with a human-readable attribution string, and the `notes` field must record the license type (e.g., `CC-BY-4.0`, `government-work`, `AU-publication`, `copyright-derived-only`). This is a legal obligation per `saas_launch_gap_analysis.md` §0.5 — WITS data requires CC-BY-4.0 attribution, and national customs publications carry attribution requirements. Stage 5 will render these at `afcfta.live/sources`; Stage 2 ensures the data exists.
12. **New for Stage 2 — Schema must not preclude future entitlements or metering (SaaS gap 1.2, 1.4).** Stage 2 creates data-substrate tables and read-only API endpoints. No entitlements or metering tables are created in Stage 2, but migrations must not use table names, column names, or enum values that would conflict with the `subscriptions`, `plans`, or `usage_events` tables described in `saas_launch_gap_analysis.md` §1.2–1.4. If the agent proposes a column or enum name that collides with the entitlements sketch, rename to avoid the collision and note it in the summary.
13. **New for Stage 2 — Corpus version identifier must be tracked (SaaS gap 2.4).** The ingestion pipeline's `PipelineReport` must include a `corpus_version` field — an ISO-8601 timestamp string (e.g., `2026-04-16T03:00:00Z`) representing the point-in-time state of the corpus after this ingestion run. This field is not consumed by Stage 2 code but is persisted in pipeline reports. Stage 5 will expose it as an `X-Corpus-Version` API response header and a changelog endpoint per `saas_launch_gap_analysis.md` §2.4.
14. **New for Stage 2 — System data vs. user data distinction (SaaS gap 6.1).** All tables created in Stage 2 are system data (HS6, rules, tariffs, evidence, sources). No user-submitted data lands in any Stage 2 table. This distinction matters for GDPR erasure per `saas_launch_gap_analysis.md` §6.1 — system data is exempt from per-user deletion. Stage 2 tables must not introduce any `user_id` foreign key or per-user ownership column. If the agent proposes adding a user reference to a system table, reject it — user-scoped data belongs to Stage 3+ tables (`cases`, `decisions`, `facts`).

---

## 4. Definition of Done per prompt

A prompt is only complete when all of the following are true:

1. The files named in the prompt exist with the specified content.
2. The commands in the `You run` block complete with exit code 0.
3. The agent's summary at the end of the prompt names every file it created or edited.
4. Any new env vars are documented in `.env.example`.
5. Any new Alembic migration runs cleanly with both `alembic upgrade head` and `alembic downgrade -1`.
6. For prompts that insert data into operational tables, the inserted rowcount matches the prompt's stated minimum.
7. No regression: `pytest -q` still passes and CI is still green on `main`.

---

## 5. Prompt status tracker

Copy this table into your working notes and tick as you go. M1 = Prompts 1–10; M2 = Prompts 11–20; M3 = Prompts 21–28.

| # | Prompt | Milestone | Status |
|---|---|---|---|
| 1 | Core reference data — `countries.py`, `fact_keys.py`, `entity_keys.py`, `failure_codes.py` | M1 | ☐ |
| 2 | Alembic migration 1 — `source_registry`, `hs6_product`, `hs6_version_map`, `staging.hs2017_raw`, `staging.validation_errors` | M1 | ☐ |
| 3 | Sources + HS models and schemas | M1 | ☐ |
| 4 | `SourcesRepository` + `HSRepository` | M1 | ☐ |
| 5 | Universal ingestion framework — base acquirer, lander, validator, normalizer, promoter | M1 | ☐ |
| 6 | Supabase Storage bucket `sources` + signed URL helper | M1 | ☐ |
| 7 | HS2017 ingestion pipeline end-to-end | M1 | ☐ |
| 8 | Sources + HS read-only API endpoints | M1 | ☐ |
| 9 | Legacy salvage script for `hs6_product.csv` | M1 | ☐ |
| 10 | M1 exit gate — ≥ 5,200 HS6 rows, idempotency test, docs | M1 | ☐ |
| 11 | Expression grammar spec + validator | M2 | ☐ |
| 12 | Alembic migration 2 — rules, pathways, applicability, evidence, review queue, staging for Appendix IV | M2 | ☐ |
| 13 | Rules + evidence models and schemas | M2 | ☐ |
| 14 | `RulesRepository` + `EvidenceRepository` | M2 | ☐ |
| 15 | Appendix IV acquirer + lander + parser + decomposer | M2 | ☐ |
| 16 | Pathway builder + validator + promoter + review queue routing | M2 | ☐ |
| 17 | General Rules of Origin loader (Annex 2 encoded as data, not logic) | M2 | ☐ |
| 18 | Evidence requirement catalog loader | M2 | ☐ |
| 19 | Rules + evidence read-only API endpoints | M2 | ☐ |
| 20 | M2 exit gate — hand-audit 30 rules, ≥ 300 rules promoted, all pilot HS6 covered | M2 | ☐ |
| 21 | RTA mappings in `countries.py` | M3 | ☐ |
| 22 | Alembic migration 3 — `tariff_rate`, `tariff_resolution_log`, `staging.wits_raw` | M3 | ☐ |
| 23 | Tariff models and schemas | M3 | ☐ |
| 24 | `TariffsRepository` | M3 | ☐ |
| 25 | WITS ingestion pipeline (SDMX client + lander + validator + normalizer + promoter) | M3 | ☐ |
| 26 | Three-tier `TariffResolutionService` | M3 | ☐ |
| 27 | Tariffs read-only API endpoint | M3 | ☐ |
| 28 | M3 exit gate + Stage 3 handoff | M3 | ☐ |

---

## 6. Preflight — prerequisites from Stage 1

Before Prompt 1, confirm all of the following. These mirror the frozen contracts from `handbook_stage_1_foundation.md` §7. If any is not true, you are in Stage 1, not Stage 2.

1. `https://api.afcfta.live/api/v1/health/` returns `{"status": "ok"}`. `curl -sf https://api.afcfta.live/api/v1/health/ | jq -e '.status == "ok"'` exits 0.
2. `https://api.afcfta.live/api/v1/health/ready` returns 200 with `{"status": "ok", "database": "ok"}`.
3. `https://api.afcfta.live/api/v1/whoami` requires Bearer JWT and returns caller's email.
4. `https://afcfta.live` renders the placeholder landing page.
5. Signed-in user on `/app` sees their email via the browser-proxy → FastAPI round trip.
6. CI green on `main`; `gitleaks` clean; `pytest -q` passes locally with ≥ 5 tests.
7. `alembic upgrade head` and `alembic downgrade base` both complete on a fresh DB.
8. The Supabase pgvector extension was enabled in the Stage 1 prereqs (Prompt 0). Confirm: `select * from pg_extension where extname = 'vector';` returns one row. Stage 2 does not use pgvector, but verifying now means Stage 4 cannot blame a Stage-2 regression.
9. `docs/handbook.md` exists with a "Stage 1 — Complete" header and the frozen contracts list.

Additionally, you need two things before Prompt 7 (HS2017 ingestion) and Prompt 15 (Appendix IV ingestion):

- **HS2017 source file.** Either the WCO HS2017 nomenclature CSV (preferred) or the UN Statistics Division HS2017 publication. Place it anywhere on your workstation; Prompt 7 uploads it to Supabase Storage under the pipeline's control. If you only have the legacy `hs6_product.csv` (5,205 rows from the previous build), Prompt 9's salvage script can bootstrap from it — but the preferred v0.1 source is the authoritative WCO/UN publication.
- **Appendix IV PDF.** The AfCFTA Appendix IV — Product-Specific Rules document. Place it on your workstation. Prompt 15 registers and uploads it. The legacy CSVs under `/staging/legacy/` (from the previous build's parse — `appendix_iv_raw.csv`, `appendix_iv_classified.csv`, `appendix_iv_hs_normalized.csv`, `appendix_iv_decomposed.csv`, `appendix_iv_pathways.csv`, `appendix_iv_applicability.csv`, `psr_review_queue.csv`) are your salvage inputs per Data Strategy §12.

You do not need WITS credentials. The WITS SDMX API is public and unauthenticated.

---

## Prompt 1 — Core reference data (countries, fact keys, entity keys, failure codes)

```
Read derivative_reference_docs/project-structure.md (the `app/core/` section — the list of locked reference files).
Read source_of_truth_docs/prd.md §2, §7.2 (pilot countries and RTA membership).
Read source_of_truth_docs/data-strategy.md §5.4 (lookup_applicable_rta table — ECOWAS / EAC / WAEMU / SACU mappings).
Read source_of_truth_docs/architecture.md §4.2 (core is a reference-data layer, not an ordinary code layer).

Create the locked reference-data files in app/core/.

Work in these files:
- app/core/countries.py (new)
- app/core/fact_keys.py (new)
- app/core/entity_keys.py (new)
- app/core/failure_codes.py (new)

Requirements:
1. `countries.py` exposes:
   - `V01_COUNTRIES: frozenset[str]` — exactly the 9 v0.1 ISO-3 codes from PRD §7.1: NGA, GHA, CIV, SEN, KEN, TZA, UGA, RWA, ZAF. Do not add auxiliary or speculative countries.
   - `COUNTRY_NAMES: dict[str, str]` mapping ISO-3 → human-readable name.
   - `RTA_MEMBERSHIP: dict[str, frozenset[str]]` keyed by RTA code (`ecowas`, `eac`, `waemu`, `sacu`) with ISO-3 members per Data Strategy §5.4. RTA codes are the lowercase identifiers already used elsewhere in the docs (`ecowas_cet`, `eac_cu`, `waemu`, `sacu` are the *regime* codes; the RTA codes here are `ecowas`, `eac`, `waemu`, `sacu`).
   - `RTA_PRIORITY: tuple[str, ...]` — the order the resolver checks RTAs when a pair is in more than one (WAEMU > ECOWAS; EAC > COMESA but COMESA is out of scope in v0.1).
   - No function implementations yet — Prompt 21 adds `lookup_applicable_rta()`. This file is reference data.
2. `fact_keys.py` exposes:
   - A frozen registry of fact keys. Each entry declares `key`, `type` (`bool`, `str`, `float`, `list[hs6]`), `unit` (where relevant), `description`, `required_for_pathways` (list of pathway codes that consult it). Start with the keys the expression grammar references: `wholly_obtained`, `non_originating_inputs`, `output_hs6_code`, `ex_works_value`, `non_originating_value`, `specific_process_performed`, plus the derived variable names `vnom_percent`, `va_percent`. Mark `vnom_percent` and `va_percent` as derived, not inputs.
   - `FACT_KEYS: dict[str, FactKeyDef]` — use a simple dataclass `FactKeyDef` for each entry.
   - Module-level guard: no I/O, no env var reads, no sideways imports. This file is pure static data.
3. `entity_keys.py` exposes the polymorphic key formats: `HS6_PRODUCT:{hs6_code}`, `HS6_RULE:{psr_id}`, `CORRIDOR:{exporter}:{importer}:{hs6_code}`, `SOURCE:{source_id}`, `PATHWAY:{pathway_id}`. Export `build_entity_key(entity_type, **parts)` and `parse_entity_key(key) -> (entity_type, parts)` helpers with strict validation.
4. `failure_codes.py` exposes canonical machine-readable failure codes as an enum `FailureCode(str, Enum)` plus a `FAILURE_CODE_DESCRIPTIONS: dict[FailureCode, str]` lookup. Start with at least: `HS6_NOT_FOUND`, `NO_APPLICABLE_RULE`, `PATHWAY_CONDITION_UNMET`, `TARIFF_SHIFT_NOT_ACHIEVED`, `VNM_THRESHOLD_EXCEEDED`, `VA_THRESHOLD_NOT_MET`, `WHOLLY_OBTAINED_FACT_MISSING`, `SPECIFIC_PROCESS_NOT_PERFORMED`, `GENERAL_RULES_INSUFFICIENT_OPERATIONS`, `TARIFF_NO_DATA`, `TARIFF_RTA_NOT_FOUND`, `EVIDENCE_REQUIREMENT_UNKNOWN`. The agent may propose additional codes but must justify each in its summary.
5. Add `tests/unit/test_core_reference_data.py` with at least:
   - `V01_COUNTRIES` size matches PRD (agent flags if different).
   - Every ISO-3 in `RTA_MEMBERSHIP.values()` is in `V01_COUNTRIES`.
   - `build_entity_key` / `parse_entity_key` roundtrip for each polymorphic type.
   - Each `FailureCode` has a description.

Do not implement `lookup_applicable_rta()`. Prompt 21 owns it.

When done, summarize:
- every file created
- the exact V01_COUNTRIES set
- any failure codes added beyond the baseline, with justification
```

**You run:**

```bash
pytest tests/unit/test_core_reference_data.py -v
git add -A
git commit -m "core: locked reference data for v0.1 (handbook stage 2, prompt 1)"
```

Confirm all tests pass.

---

## Prompt 2 — Alembic migration 1: source registry, HS backbone, staging skeleton

```
Read source_of_truth_docs/data-strategy.md §3.3 (hs6_product + hs6_version_map schema).
Read source_of_truth_docs/data-strategy.md §9 (five-stage pipeline; staging tables pattern).
Read source_of_truth_docs/data-strategy.md §7.2 (source_registry schema — the canonical column list) and §3.3 (hs6_product schema).

Create the first data-substrate Alembic migration.

Work in these files:
- alembic/versions/{timestamp}_001_data_backbone.py (new)

Requirements:
1. The migration creates a dedicated schema `staging` first: `CREATE SCHEMA IF NOT EXISTS staging;`. All `staging.*` tables go in that schema. Operational tables stay in `public`.
2. Create the following enums for use across Stage 2 and later migrations: `source_type_enum`, `authority_tier_enum`, `source_status_enum`, `staging_type_enum`, `rate_status_enum`, `status_type_enum`, `persona_mode_enum`, `requirement_type_enum`, `decision_outcome_enum`, `confidence_level_enum`. Stage 2 only uses the first few; the rest are pre-declared so later migrations don't collide.
3. Create `source_registry` per Data Strategy §7.2, including all indexes (`idx_source_registry_type`, `_tier`, `_status`, `_country`) and the self-referential FKs `supersedes_source_id` / `superseded_by_source_id`. Per working rule 11 (SaaS gap 0.5), add a CHECK constraint or comment on `citation_preferred` and `notes` documenting that both fields are mandatory for promoted sources: `citation_preferred` must contain a human-readable attribution string, and `notes` must record the license type. The constraint is not enforced at the DB level (too rigid for staging), but the promoter must reject any source row missing these fields.
4. Create `hs6_product` per Data Strategy §3.3. Include `description_en`, `description_fr`, and add `section` and `section_name` as nullable TEXT for forward compatibility. Include the composite unique `(hs_version, hs6_code)` and the `idx_hs6_product_ver_code`, `idx_hs6_product_chapter`, `idx_hs6_product_heading` indexes. Add a `pg_trgm` GIN index on `description_en` (`idx_hs6_product_desc_trgm`). If `pg_trgm` is not enabled, the migration runs `CREATE EXTENSION IF NOT EXISTS pg_trgm;` first.
5. Create `hs6_version_map` per Data Strategy §3.3.
6. Create `staging.hs2017_raw` — a permissive text-heavy landing table:
   - `staging_row_id UUID PRIMARY KEY`
   - `source_id UUID NOT NULL REFERENCES source_registry(source_id)`
   - `retrieved_at TIMESTAMPTZ NOT NULL`
   - `raw_hs_code TEXT`, `raw_description TEXT`, `raw_chapter TEXT`, `raw_heading TEXT`, `raw_section TEXT`, `raw_record JSONB NOT NULL`
   - `row_index INT NOT NULL` (position in source file, for traceability)
   - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
   - No foreign key to `hs6_product` — staging is permissive.
7. Create `staging.validation_errors`:
   - `error_id UUID PRIMARY KEY`
   - `source_id UUID NOT NULL REFERENCES source_registry(source_id)`
   - `staging_table TEXT NOT NULL` (e.g. `staging.hs2017_raw`)
   - `staging_row_id UUID NOT NULL`
   - `rule_code TEXT NOT NULL` (e.g. `HS6_FORMAT`, `HS6_CHAPTER_MISMATCH`)
   - `severity TEXT NOT NULL` (`critical` | `warning`)
   - `message TEXT NOT NULL`
   - `detected_at TIMESTAMPTZ NOT NULL DEFAULT now()`
   - Index on `(source_id, severity)`.
8. `downgrade()` must cleanly reverse everything including the `staging` schema and the enums.
9. The migration must run on a fresh DB AND must reverse cleanly. Alembic round-trip is a hard requirement.

Do not create rules, tariffs, evidence, or cases tables. Those belong to later migrations.

When done, summarize:
- every table and enum created
- the indexes
- any additional columns added for forward compatibility (section, section_name)
```

**You run:**

```bash
alembic upgrade head
# Sanity checks
psql "$DATABASE_DIRECT_URL" -c "\d source_registry" | head -30
psql "$DATABASE_DIRECT_URL" -c "\d hs6_product" | head -30
psql "$DATABASE_DIRECT_URL" -c "\dn staging"
psql "$DATABASE_DIRECT_URL" -c "\d staging.hs2017_raw" | head -20
# Round-trip
alembic downgrade -1
alembic upgrade head
git add -A
git commit -m "db: source registry, hs6 backbone, staging skeleton (handbook stage 2, prompt 2)"
```

Confirm the tables exist, the round-trip is clean, and no warnings about the `staging` schema.

---

## Prompt 3 — Sources + HS SQLAlchemy models and Pydantic schemas

```
Read source_of_truth_docs/architecture.md §4.1 (backend repo layout; models per domain file).
Read derivative_reference_docs/FastAPI_layout.md §5 (HS schemas), §6 (no rule schemas yet — skip).

Create ORM models and response schemas for sources and HS.

Work in these files:
- app/db/models/sources.py (new)
- app/db/models/hs.py (new)
- app/schemas/sources.py (new)
- app/schemas/hs.py (new)
- app/schemas/common.py (edit — add `ApiResponse`, `Meta`, `ErrorResponse` if not already present from Stage 1)

Requirements:
1. `db/models/sources.py` defines `SourceRegistry` mapped to `source_registry` with every column from the Prompt-2 migration, using SQLAlchemy 2.0 declarative style with full type annotations. Enum columns map to Python `str` + `sqlalchemy.Enum`. Self-referential FKs use `remote_side`.
2. `db/models/hs.py` defines `HS6Product` (mapped to `hs6_product`) and `HS6VersionMap` (mapped to `hs6_version_map`). Add a relationship `HS6Product.source: Mapped["SourceRegistry"]` via `source_id`.
3. `schemas/sources.py` defines:
   - `SourceOut`: every column except internal timestamps (`created_at`, `updated_at`) exposed; `citation_preferred` is human-facing.
   - `SourceFileResponse`: `{ signed_url: str, expires_at: datetime, filename: str, mime_type: str, size_bytes: int | None }`.
4. `schemas/hs.py` defines:
   - `HS6Out`: `hs6_id`, `hs_version`, `hs6_code`, `hs6_display`, `chapter`, `heading`, `subheading`, `description_en`, `description_fr`, `section`, `section_name`, `source_id`, `retrieved_at`.
   - `HS6WithProvenance`: extends `HS6Out` with nested `source: SourceOut`.
5. Every schema uses `model_config = ConfigDict(from_attributes=True)` (Pydantic v2) so repositories can return ORM rows directly.
6. Do not add `HS6SearchQuery` or any search input schema — Stage 2 ships point lookups only; search comes in Stage 4.

Do not register these in the API router yet — Prompt 8 does that.

When done, summarize:
- every model and schema created
- confirmation that `mypy --strict app/db/models app/schemas` passes
```

**You run:**

```bash
mypy --strict app/db/models app/schemas
pytest tests/unit -q
git add -A
git commit -m "models: sources + hs orm and schemas (handbook stage 2, prompt 3)"
```

Confirm mypy is clean.

---

## Prompt 4 — Sources and HS repositories

```
Read source_of_truth_docs/architecture.md §4.2 (repositories own SQL; no business policy).
Read docs/Join_Strategy.md if it exists; otherwise use these join conventions: HS joins use composite `(hs_version, hs6_id)`; corridor joins filter on `exporter_country` + `importer_country`; all FKs trace through `hs6_product.hs6_id` as the canonical anchor.
Read derivative_reference_docs/project-structure.md (`app/repositories/` conventions).

Create the first data-substrate repositories.

Work in these files:
- app/repositories/sources_repository.py (new)
- app/repositories/hs_repository.py (new)
- tests/unit/test_sources_repository.py (new)
- tests/unit/test_hs_repository.py (new)

Requirements:
1. `SourcesRepository` exposes async methods:
   - `get_by_id(source_id: UUID) -> SourceRegistry | None`
   - `get_by_checksum(checksum_sha256: str) -> SourceRegistry | None`  — used by lander for idempotency.
   - `register(source_dto: SourceRegistryCreate) -> SourceRegistry`  — inserts a new row; raises `DuplicateChecksumError` if checksum already registered.
   - `list_by_group(source_group: str, status: str | None = None) -> list[SourceRegistry]`
   - `supersede(old_source_id: UUID, new_source_id: UUID) -> None`  — sets `superseded_by_source_id` on old, `supersedes_source_id` on new, and flips old's status to `superseded`.
2. `HSRepository` exposes async methods:
   - `get_by_code(hs_version: str, hs6_code: str) -> HS6Product | None`  — the canonical point lookup.
   - `get_by_id(hs6_id: UUID) -> HS6Product | None`
   - `list_by_chapter(hs_version: str, chapter: str) -> list[HS6Product]`
   - `list_by_heading(hs_version: str, heading: str) -> list[HS6Product]`
   - `bulk_insert(rows: list[HS6ProductCreate]) -> int` — idempotent via ON CONFLICT (hs_version, hs6_code) DO NOTHING; returns inserted count.
   - `count(hs_version: str) -> int`
3. Every method uses SQLAlchemy 2.0 async session, no raw SQL strings unless a comment explicitly justifies it (bulk insert may use `insert(HS6Product).values(...).on_conflict_do_nothing()`).
4. Custom exceptions live in `app/core/exceptions.py`: `DuplicateChecksumError`, `HS6NotFoundError`. Add that file if it does not exist.
5. Tests use an in-memory SQLite engine with a stripped-down metadata subset OR a scratch Postgres test DB via `pytest-postgresql`. Choose whichever the existing Stage-1 test conftest already established; do not introduce a new test-db pattern.
6. Every repository method has at least one happy-path test and one edge-case test (not-found, duplicate, etc.). Minimum 10 tests across the two files.

Do not add search-by-description or full-text queries. Stage 2 only serves point lookups.

When done, summarize:
- each repository method and its query shape
- the exceptions added
- the test count per repository
```

**You run:**

```bash
pytest tests/unit/test_sources_repository.py tests/unit/test_hs_repository.py -v
mypy --strict app/repositories
git add -A
git commit -m "repos: sources + hs (handbook stage 2, prompt 4)"
```

Confirm all repository tests pass and mypy is clean.

---

## Prompt 5 — Universal ingestion framework (base classes)

```
Read source_of_truth_docs/data-strategy.md §9.1, §9.2, §9.3, §9.4, §9.5 (the five-stage pipeline and promotion gates).
Read source_of_truth_docs/architecture.md §4.1 (`app/services/ingestion/` layout).

Create the base classes and contracts for the universal ingestion pipeline.

Work in these files:
- app/services/ingestion/__init__.py (new)
- app/services/ingestion/base_acquirer.py (new)
- app/services/ingestion/base_lander.py (new)
- app/services/ingestion/base_validator.py (new)
- app/services/ingestion/base_normalizer.py (new)
- app/services/ingestion/base_promoter.py (new)
- app/services/ingestion/pipeline.py (new)
- app/services/ingestion/types.py (new)
- tests/unit/test_ingestion_base.py (new)

Requirements:
1. `types.py` defines the shared dataclasses:
   - `AcquisitionResult(file_path: Path, checksum_sha256: str, retrieved_at: datetime, provenance_url: str | None, raw_bytes_len: int)`
   - `LandingResult(source_id: UUID, storage_path: str, n_raw_rows: int)`
   - `ValidationReport(n_checked: int, n_critical: int, n_warning: int, errors: list[ValidationError])` and `ValidationError(staging_row_id: UUID, rule_code: str, severity: Literal["critical","warning"], message: str)`.
   - `NormalizationResult(n_normalized: int, n_skipped: int)`
   - `PromotionResult(n_promoted: int, n_updated: int, n_skipped: int)`
   - `PipelineReport` — aggregates the five above plus `source_id`, `pipeline_started_at`, `pipeline_completed_at`, `status` (`success` | `halted` | `partial`), and `corpus_version` (ISO-8601 string, set to `pipeline_completed_at` formatted as `YYYY-MM-DDTHH:MM:SSZ` — per working rule 13 / SaaS gap 2.4, this field enables downstream corpus-version tracking for update notifications).
2. Each base class is an abstract async class with exactly one public method:
   - `BaseAcquirer.acquire() -> AcquisitionResult`
   - `BaseLander.land(acquisition: AcquisitionResult) -> LandingResult`
   - `BaseValidator.validate(source_id: UUID) -> ValidationReport`
   - `BaseNormalizer.normalize(source_id: UUID) -> NormalizationResult`
   - `BasePromoter.promote(source_id: UUID) -> PromotionResult`
3. `pipeline.py` exposes `IngestionPipeline` with a single `run()` method that calls the five stages in order, respecting the promotion gates from Data Strategy §9.3:
   - If `ValidationReport.n_critical > 0`, halt and return `PipelineReport(status="halted", ...)`.
   - If `NormalizationResult.n_normalized == 0` after a successful validation, halt.
   - Otherwise promote and return `status="success"`.
   - `partial` status is reserved for the "≤ 5% row validation failure but promote what passes" case from Data Strategy §9.5.
4. The pipeline is idempotent: if the lander detects the checksum is already registered (`SourcesRepository.get_by_checksum` returns non-null), it returns the existing `source_id` with `n_raw_rows=0` and the pipeline skips to promotion's idempotency check.
5. All errors propagate through the dataclass results — do not raise mid-pipeline unless a stage itself fails. Log every stage transition at INFO with the `source_id`.
6. `test_ingestion_base.py` stubs out the abstract classes with tiny in-memory implementations and asserts:
   - A clean run produces `status="success"`.
   - A critical validation error produces `status="halted"` and skips normalization + promotion.
   - Re-running an already-registered source produces a no-op path.

Do not implement any source-specific acquirer/lander/etc. in this prompt — Prompt 7 (HS2017) is the first concrete implementation.

When done, summarize:
- the five base classes and their contracts
- the three pipeline outcomes
- the stub test scenarios
```

**You run:**

```bash
pytest tests/unit/test_ingestion_base.py -v
mypy --strict app/services/ingestion
git add -A
git commit -m "ingestion: universal five-stage framework (handbook stage 2, prompt 5)"
```

Confirm the stub tests pass — the framework is correct before any real source uses it.

---

## Prompt 6 — Supabase Storage bucket and signed URL helper

```
Read source_of_truth_docs/data-strategy.md §9.2 (storage path pattern: `sources/{source_group}/{source_id}/{retrieved_at_iso}/{filename}`).
Read source_of_truth_docs/architecture.md §12 (deployment; env vars).

Provision the `sources` storage bucket and add the storage helper.

Work in these files:
- app/services/storage/__init__.py (new)
- app/services/storage/supabase_storage.py (new)
- scripts/create_storage_bucket.py (new)
- .env.example (edit — add SUPABASE_SERVICE_ROLE_KEY if not present; add SOURCES_BUCKET_NAME=sources)
- tests/unit/test_supabase_storage.py (new)

Requirements:
1. `supabase_storage.py` exposes `SupabaseStorage` with async methods:
   - `upload(bucket: str, path: str, file_bytes: bytes, mime_type: str) -> UploadedObject` — returns `{path, size_bytes, etag}`.
   - `signed_url(bucket: str, path: str, expires_in_seconds: int = 3600) -> SignedUrl` — returns `{url, expires_at}`.
   - `exists(bucket: str, path: str) -> bool`
   - `delete(bucket: str, path: str) -> None` — gated behind `__debug__` or a `DEV_MODE` flag so production can't accidentally delete.
   - Uses `httpx.AsyncClient` against the Supabase Storage REST API with the service-role key for uploads and the anon key for reads where policy allows. The client is created once at module scope and reused.
2. `build_source_storage_path(source_group: str, source_id: UUID, retrieved_at: datetime, filename: str) -> str` helper that produces `sources/{source_group}/{source_id}/{retrieved_at.isoformat()}/{filename}` with URL-safe components.
3. `scripts/create_storage_bucket.py` is a one-off admin script that:
   - Reads `SOURCES_BUCKET_NAME` from env.
   - Creates the bucket if it does not exist (idempotent).
   - Applies RLS policies: authenticated users can read; only service role can write. Policy SQL inline, documented.
   - Exits 0 on success; non-zero with a clear error on failure.
4. Tests mock the `httpx.AsyncClient` — no live Supabase calls in unit tests. Cover: upload success, upload idempotency, signed URL shape, exists true/false, delete in dev mode.
5. Add `SupabaseStorageError` to `app/core/exceptions.py`.

Do not upload any files yet — Prompt 7 (HS2017 lander) is the first real use.

When done, summarize:
- the storage path convention with a worked example
- the RLS policy applied
- the tests added
```

**You run:**

```bash
# One-time: create the bucket. Idempotent, so running again is safe.
python scripts/create_storage_bucket.py
pytest tests/unit/test_supabase_storage.py -v
git add -A
git commit -m "storage: supabase sources bucket + signed url helper (handbook stage 2, prompt 6)"
```

In the Supabase dashboard (Storage → Buckets), confirm `sources` exists with the expected policies. No files are uploaded yet.

---

## Prompt 7 — HS2017 ingestion pipeline end-to-end

```
Read source_of_truth_docs/data-strategy.md §3 (HS nomenclature domain).
Read docs/corpus_parsing_guide.md (PART 2: L1 — HS6 BACKBONE) if it exists in the repo; otherwise follow the cleaning approach described inline below.
Do not depend on any legacy quick-slice handbook or one-off loader script. Use the Stage 2 ingestion framework and `source_of_truth_docs/data-strategy.md` §9 as the only source for pipeline behavior.

Implement the first concrete ingestion pipeline: HS2017 nomenclature.

Work in these files:
- app/services/ingestion/hs2017/__init__.py (new)
- app/services/ingestion/hs2017/acquirer.py (new)
- app/services/ingestion/hs2017/lander.py (new)
- app/services/ingestion/hs2017/validator.py (new)
- app/services/ingestion/hs2017/normalizer.py (new)
- app/services/ingestion/hs2017/promoter.py (new)
- app/ingestion/__init__.py (new — lightweight CLI entrypoint)
- app/ingestion/run.py (new)
- tests/unit/test_hs2017_pipeline.py (new)
- tests/fixtures/hs2017_sample.csv (new — 20-row fixture covering chapters 01, 11, 15, 25, 61, 72, 85)

Requirements:
1. `HS2017Acquirer` takes a local file path (from `HS2017_SOURCE_PATH` env var — add to `.env.example`) or a URL. For v0.1 we operate on a local file you've already downloaded; the URL branch is stubbed for M11 and raises `NotImplementedError` with a message pointing to Stage 5. The acquirer computes SHA-256, records `retrieved_at`, reads the whole file into memory (nomenclature files are < 5 MB).
2. `HS2017Lander`:
   - Uploads the raw file to `sources/hs/{source_id}/{retrieved_at}/{filename}` via Prompt 6's `SupabaseStorage`.
   - Registers a `source_registry` row with `source_type='reference'`, `authority_tier='authoritative'`, `issuing_body='WCO'` (or `UN Statistics Division` depending on the file), `hs_version='HS2017'`. Per working rule 11 (SaaS gap 0.5), `citation_preferred` must be set to the authoritative citation string (e.g., `"World Customs Organization, Harmonized System 2017 Nomenclature"`) and `notes` must include `license:government-standard` or the applicable license type. The promoter must verify both fields are non-empty before promoting any rows from this source.
   - Parses the CSV using the `csv` standard-library module (no pandas — per PRD / project conventions). Yields rows into `staging.hs2017_raw` with `raw_hs_code`, `raw_description`, `raw_chapter`, `raw_heading`, `raw_record` (full row as JSON), `row_index`.
   - Idempotent: if a source with the same checksum already exists, returns `LandingResult(source_id=existing, n_raw_rows=0)`.
3. `HS2017Validator` runs these checks against `staging.hs2017_raw` rows for a given `source_id`:
   - `HS6_FORMAT`: `raw_hs_code` cleans to exactly 6 digits (strip dots, spaces, dashes; zfill to 6). Rows that do not clean to 6 digits → warning (chapter/heading rows are expected in raw input).
   - `HS6_CHAPTER_PREFIX`: cleaned code's first 2 digits match `raw_chapter` when present. Warning if mismatch.
   - `HS6_HEADING_PREFIX`: cleaned code's first 4 digits match `raw_heading` when present. Warning if mismatch.
   - `HS6_DESCRIPTION_PRESENT`: non-null `raw_description` of length ≥ 3 after strip. Critical if missing.
   - `HS6_CHAPTER_RANGE`: chapter in [01, 97]. Critical if outside.
4. `HS2017Normalizer` selects staging rows that pass validation (no `critical` errors for that `staging_row_id`) and are 6-digit, producing `HS6ProductCreate` shaped rows. Deduplicates on `(hs_version, hs6_code)` — first row wins per Data Strategy §3.4. Derives `chapter`, `heading`, `subheading` from the cleaned code; copies `description` into both `description_en` and (for now) null `description_fr`. Writes nothing to operational tables here — only an in-memory list plus a count.
5. `HS2017Promoter` takes the normalized list and calls `HSRepository.bulk_insert` with ON CONFLICT DO NOTHING. Returns `PromotionResult(n_promoted=inserted, n_updated=0, n_skipped=conflicts)`.
6. `app/ingestion/run.py` is a thin CLI: `python -m app.ingestion.run --source hs2017 --file path/to/file.csv`. Uses `argparse`. Wires the four stages into `IngestionPipeline` and prints the `PipelineReport`.
7. `test_hs2017_pipeline.py` uses the 20-row fixture and:
   - Runs the full pipeline against an in-memory or scratch DB.
   - Asserts `source_registry` has one row, `staging.hs2017_raw` has 20, `hs6_product` has exactly the count of valid rows in the fixture, `staging.validation_errors` has the expected number of warnings.
   - Re-runs the pipeline and asserts `n_raw_rows=0` and `n_promoted=0` (idempotency).

Do not bake any URLs into the code beyond placeholders. Do not fetch over the network from tests.

When done, summarize:
- each stage's implementation and the validation rules
- the CLI usage
- the test assertions and the idempotency result
```

**You run:**

```bash
# Put your HS2017 CSV somewhere accessible; set HS2017_SOURCE_PATH in .env.
pytest tests/unit/test_hs2017_pipeline.py -v
# Run against your real HS2017 file:
python -m app.ingestion.run --source hs2017 --file "$HS2017_SOURCE_PATH"
# Verify
psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product where hs_version='HS2017';"
psql "$DATABASE_DIRECT_URL" -c "select hs6_code, description_en from hs6_product where hs6_code in ('110311','010121','720839') order by hs6_code;"
# Idempotency
python -m app.ingestion.run --source hs2017 --file "$HS2017_SOURCE_PATH"
git add -A
git commit -m "ingest: hs2017 pipeline end-to-end (handbook stage 2, prompt 7)"
```

Confirm the row count is ≥ 5,200 after the first run, and the second run promotes 0.

---

## Prompt 8 — Sources and HS read-only API endpoints

```
Read source_of_truth_docs/build-plan.md §3 M1 In scope (api endpoints: `/api/v1/sources/{source_id}`, `/api/v1/sources/{source_id}/file`, `/api/v1/hs/{hs6_code}`).
Read source_of_truth_docs/architecture.md §4.2 (handlers are thin — validate input, call service/repo, return response).
Read derivative_reference_docs/FastAPI_layout.md §5 (HS schemas).

Wire the first business endpoints.

Work in these files:
- app/api/v1/sources.py (new)
- app/api/v1/hs.py (new)
- app/api/router.py (edit — include the two new routers)
- app/schemas/common.py (edit if needed)
- tests/integration/test_sources_api.py (new)
- tests/integration/test_hs_api.py (new)

Requirements:
1. `GET /api/v1/sources/{source_id}`:
   - Requires Bearer JWT (reuse the Stage-1 auth dependency).
   - 200 returns `ApiResponse[SourceOut]`.
   - 404 if not found, with `ErrorResponse { code: "SOURCE_NOT_FOUND", message, details: { source_id } }`.
2. `GET /api/v1/sources/{source_id}/file`:
   - Requires Bearer JWT.
   - Returns `ApiResponse[SourceFileResponse]` with a signed URL valid for 1 hour.
   - 404 if the source row is missing; 503 `STORAGE_UNAVAILABLE` if the storage client errors.
3. `GET /api/v1/hs/{hs6_code}`:
   - Requires Bearer JWT.
   - Query param `?hs_version=HS2017` (default `HS2017`).
   - Validates `hs6_code` is exactly 6 digits; 400 `INVALID_HS6_FORMAT` otherwise.
   - Returns `ApiResponse[HS6WithProvenance]` — the HS6 row plus its source.
   - 404 if not found.
4. Every endpoint echoes `X-Request-Id` and emits structured logs with the request id.
5. OpenAPI descriptions are real sentences, not placeholders. Examples are included for 200 responses.
6. Integration tests hit the live app through `httpx.AsyncClient(app=app)`:
   - Happy path for each endpoint.
   - 400 for a malformed HS6.
   - 404 for a missing source and a missing HS6.
   - 401 for a missing token.
   - At least 10 tests total.
7. Tests seed a minimal `source_registry` row + one `hs6_product` row via repository fixtures — do not depend on the real HS2017 ingestion having run.

Do not add list/search endpoints (`/sources`, `/hs`). Point lookups only.

When done, summarize:
- each route, its verb, auth, status codes, and response shape
- the test coverage
```

**You run:**

```bash
pytest tests/integration/test_sources_api.py tests/integration/test_hs_api.py -v
# Live smoke (requires a dev JWT from the Stage 1 supabase project; put it in $DEV_JWT):
curl -sf -H "Authorization: Bearer $DEV_JWT" https://api.afcfta.live/api/v1/hs/110311 | jq .
git add -A
git commit -m "api: sources + hs read-only endpoints (handbook stage 2, prompt 8)"
git push
```

Confirm `curl` returns the HS 110311 row with a `source` subobject.

---

## Prompt 9 — Legacy salvage script for `hs6_product.csv`

```
Read source_of_truth_docs/data-strategy.md §12 (Salvage plan from legacy artifacts).
Read source_of_truth_docs/data-strategy.md §12.2 (Salvage workflow).

Add the salvage script that treats the legacy HS6 CSV as a verification input — not the authoritative ingest.

Work in these files:
- scripts/salvage_legacy.py (edit or create)
- scripts/README.md (new or edit — document every script's purpose and invocation)
- tests/unit/test_salvage_legacy.py (new)

Requirements:
1. `salvage_legacy.py` takes `--legacy-csv` pointing at `hs6_product.csv` from the previous build and `--mode {verify|promote}`:
   - `verify` (default): runs the legacy CSV rows through the same Prompt-7 validator logic (adapted to work on an in-memory list, not `staging.hs2017_raw`) and prints a salvage report:
     - `n_rows_in_legacy`
     - `n_pass_validation`
     - `n_fail_validation` with breakdown by rule
     - `n_match_operational` (rows where cleaned code + description matches the `hs6_product` row loaded by Prompt 7)
     - `n_disagree_with_operational` (same code, different description)
     - `n_unique_to_legacy` (code not present in operational table)
     - `n_unique_to_operational` (code present in operational but not legacy)
   - `promote` (only if `--mode=promote` and `--i-know-what-im-doing` is passed): for rows unique to legacy that pass validation, registers a synthetic `source_registry` row with `source_type='legacy_salvage'` and promotes them into `hs6_product`. This is an escape hatch for the case where Prompt 7's source file is less complete than the legacy CSV. Requires the `--i-know-what-im-doing` flag to be explicit about the decision.
2. The salvage report is written to stdout as a pretty table and also as JSON to `data/reports/salvage_hs6_{timestamp}.json`. The JSON shape is stable — future salvage scripts for Appendix IV and WITS follow the same pattern.
3. `scripts/README.md` lists every script (`create_storage_bucket.py`, `salvage_legacy.py`, and any others from Stage 1) with a one-line purpose and the exact invocation.
4. Tests cover the validation reuse path and the report-JSON shape. Do not test actual DB promotion in unit tests; that is an integration concern gated on a real DB fixture.

Do not auto-run in CI. Salvage is a one-off operation a human decides to run.

When done, summarize:
- the two modes and the escape-hatch flag
- the salvage report fields
- where the report is written
```

**You run:**

```bash
pytest tests/unit/test_salvage_legacy.py -v
# Run against the project's legacy file
python scripts/salvage_legacy.py --legacy-csv ../legacy_csvs/hs6_product.csv --mode verify
cat data/reports/salvage_hs6_*.json | jq '{n_rows_in_legacy, n_pass_validation, n_disagree_with_operational, n_unique_to_legacy, n_unique_to_operational}'
git add -A
git commit -m "scripts: legacy hs6 salvage with verify/promote modes (handbook stage 2, prompt 9)"
```

Review the salvage report. If `n_disagree_with_operational` is non-zero, investigate before moving on — the legacy file and the authoritative source disagree, and one of them is wrong.

---

## Prompt 10 — M1 exit gate verification and documentation

```
Read source_of_truth_docs/build-plan.md §3 M1 Exit criteria (all 8 bullets).

Verify M1 exit criteria and write the exit note.

Work in these files:
- docs/ingestion-pipeline.md (new — the five-stage pattern walkthrough)
- docs/handbook.md (edit — append M1 exit section)

Requirements:
1. `docs/ingestion-pipeline.md` documents:
   - The five stages (acquire → land → validate → normalize → promote) with their contracts.
   - The promotion gates.
   - The idempotency mechanism (checksum-based).
   - A walkthrough of the HS2017 pipeline as the reference implementation.
   - The `IngestionPipeline.run()` API and the `PipelineReport` shape.
   - A "Adding a new source" checklist that Appendix IV (Prompt 15) and WITS (Prompt 25) will follow.
2. In `docs/handbook.md`, append `## Stage 2 — Milestone M1 — Complete` with:
   - UTC completion timestamp.
   - The exit-criteria verification table (each bullet from build-plan.md §3 M1 Exit, the command run, the observed result).
   - The frozen contracts added by M1 (see list below).
3. Verify each M1 exit criterion:
   - [ ] `hs6_product` contains ≥ 5,200 rows.
   - [ ] `source_registry` has the HS2017 row with a valid checksum and a retrievable storage path.
   - [ ] The HS2017 `source_registry` row has a non-empty `citation_preferred` and `notes` containing a license type (SaaS gap 0.5 verification).
   - [ ] `GET /api/v1/hs/110311` returns the wheat flour record with provenance.
   - [ ] `GET /api/v1/sources/{hs2017_source_id}/file` returns a working signed URL.
   - [ ] Re-running `python -m app.ingestion.run --source hs2017` is a no-op.
   - [ ] `pytest -q` shows ≥ 10 ingestion-framework / HS2017-pipeline unit tests passing.
   - [ ] Legacy salvage script ran and produced a report.
   - [ ] `docs/ingestion-pipeline.md` exists.

Frozen contracts added by M1 (must not change without re-running M1):
- `source_registry` schema (columns and enums).
- `hs6_product` schema.
- `staging.hs2017_raw` schema.
- `staging.validation_errors` schema.
- `GET /api/v1/sources/{source_id}` shape.
- `GET /api/v1/sources/{source_id}/file` shape.
- `GET /api/v1/hs/{hs6_code}?hs_version=...` shape.
- The `AcquisitionResult` / `LandingResult` / `ValidationReport` / `NormalizationResult` / `PromotionResult` / `PipelineReport` dataclasses.
- Storage path convention `sources/{source_group}/{source_id}/{retrieved_at_iso}/{filename}`.

Do not start M2 work in this prompt.

When done, summarize:
- each exit-criterion result (pass/fail)
- the frozen contracts documented
```

**You run:**

```bash
# Exit gate
curl -sf -H "Authorization: Bearer $DEV_JWT" https://api.afcfta.live/api/v1/hs/110311 | jq -e '.data.hs6_code == "110311"'
psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product where hs_version='HS2017';" | grep -E "[5-9][0-9]{3,}|[0-9]{5,}"
python -m app.ingestion.run --source hs2017 --file "$HS2017_SOURCE_PATH" | tee /tmp/reingest.log
grep -E "n_promoted=0" /tmp/reingest.log || echo "WARN: reingest was not a no-op"
pytest -q
git add -A
git commit -m "docs: m1 exit note + ingestion pipeline walkthrough (handbook stage 2, prompt 10)"
git push
```

If every gate passes, **M1 is complete**. Do not touch `source_registry`, `hs6_product`, or the ingestion base classes during M2.

---

## Prompt 11 — Expression grammar spec and validator

```
Read docs/concepts/expression-grammar.md (whole file — the operator set and pathway AST). This is created by Prompt 11 of this stage.
Read docs/afcfta_corpus_parsing_agent_spec.md (Test Vectors 1–7) if it exists in the repo; otherwise derive test vectors from the expression grammar and the inline examples below.
Read source_of_truth_docs/data-strategy.md §4.5 (validation rules; the grammar validator is one of them).

Create the expression grammar module that Stage 3's evaluator will consume.

Work in these files:
- app/services/deterministic/__init__.py (new)
- app/services/deterministic/expression_grammar.py (new)
- docs/concepts/expression-grammar.md (new — canonical doc under /docs)
- tests/unit/test_expression_grammar.py (new)

Requirements:
1. `expression_grammar.py` defines:
   - Allowed operator names as an enum: `all`, `any`, `not`, `fact_eq`, `fact_ne`, `formula_lte`, `formula_gte`, `every_non_originating_input`, `heading_ne_output`, `subheading_ne_output`.
   - Allowed pathway codes as an enum: `WO`, `CTH`, `CTSH`, `VNM`, `VA`, `PROCESS`, `CTH_VNM`, `CTH_VA`, `CTH+VNM` (support both with and without `+` separator since the test vectors use both forms), and a few more as the test vectors dictate.
   - Allowed atom fact names must be a subset of `app.core.fact_keys.FACT_KEYS`.
   - A `validate_expression(expression_json: dict) -> ValidationReport` function that walks the AST and asserts:
     - Top-level has `pathway_code` in the allowed set.
     - `expression` key is present (may be null for `PROCESS` per test vector 7).
     - Every `op` is in the operator enum.
     - `fact` / `ref_fact` reference known fact keys.
     - `formula_lte` / `formula_gte` formula names are `vnom_percent`, `va_percent`, or a declared variable from the `variables` list.
     - No unknown keys at any node.
     - Nesting depth ≤ 6.
   - A `validate_pathway(pathway_dict)` that additionally checks `priority_rank`, `pathway_code` uniqueness within a rule, and that `variables` declarations are referenced by the expression.
2. `docs/concepts/expression-grammar.md` is the authoritative spec. It is a rewrite of `docs/Expression_grammar.md` into the v0.1 doc tree with the additions Stage 2 has made. The two files do not both live forever — `docs/Expression_grammar.md` becomes a legacy pointer.
3. Tests cover every one of Test Vectors 1–7 from `docs/afcfta_corpus_parsing_agent_spec.md` (if available) as positive cases, plus at least 10 negative cases (unknown op, unknown fact, missing pathway_code, deep nesting, dangling variable, etc.). If the spec file does not exist, derive positive test vectors from the expression grammar atoms (WO, CTH, VNM, VA, PROCESS) and their compound combinations.
4. The validator is pure — no DB, no I/O. It runs in microseconds on any reasonable AST.

Do not implement the evaluator. Stage 3 / M4 owns `ExpressionEvaluator`.

When done, summarize:
- the enum contents
- the validation rules
- a list of the 7+ positive and 10+ negative test cases
```

**You run:**

```bash
pytest tests/unit/test_expression_grammar.py -v
mypy --strict app/services/deterministic
git add -A
git commit -m "grammar: expression spec + validator (handbook stage 2, prompt 11)"
```

Confirm all 17+ tests pass.

---

## Prompt 12 — Alembic migration 2: rules, pathways, applicability, evidence, review queue, staging

```
Read source_of_truth_docs/data-strategy.md §4.4 (full schema — psr_rule, psr_rule_component, eligibility_rule_pathway, hs6_psr_applicability, evidence_requirement).
Read source_of_truth_docs/data-strategy.md §4.4 (DDL for psr_rule, psr_rule_component, eligibility_rule_pathway, hs6_psr_applicability — the authoritative column lists and constraints).

Create the second data-substrate Alembic migration.

Work in these files:
- alembic/versions/{timestamp}_002_rule_corpus.py (new)

Requirements:
1. `psr_rule` per Data Strategy §4.4 with all columns, the `rule_version` + `hs6_id` + `effective_from` UNIQUE constraint, and indexes on `hs6_id`, `rule_status`, `effective_from/effective_to` range. Add `threshold_basis_enum` and `hs_level_enum` if not already declared — add any missing enums to the migration.
2. `psr_rule_component` per Data Strategy §4.4 with FK to `psr_rule(rule_id)` CASCADE on delete, with the confidence check `confidence_score BETWEEN 0 AND 1`.
3. `eligibility_rule_pathway` per Data Strategy §4.4. Include the `idx_eligibility_rule_pathway_psr` multi-column index. Use `rule_id` consistently as the FK column name, tracing through the other tables for FK consistency.
4. `hs6_psr_applicability` per Data Strategy §4.4. `applicability_type` uses a CHECK constraint on the value set `{'direct','range','inherited_heading','inherited_chapter','general_fallback'}`. Include `priority_rank` and the composite index.
5. `evidence_requirement` per Data Strategy §4.4. `required_fields` is JSONB. `rule_type` uses a CHECK constraint on `{'WO','CTH','CTSH','VNM','VA','PROCESS','GENERAL'}`.
6. `psr_review_queue`:
   - `review_id UUID PRIMARY KEY`
   - `source_id UUID NOT NULL REFERENCES source_registry(source_id)`
   - `staging_row_id UUID NOT NULL` (no FK — staging row may be in any of several staging tables)
   - `hs_code TEXT`, `hs_level TEXT`, `raw_description TEXT`, `raw_rule_text TEXT`
   - `component_type TEXT`, `confidence_score NUMERIC(4,3)`
   - `review_reason TEXT NOT NULL` (free text)
   - `review_status TEXT NOT NULL DEFAULT 'pending'` (`pending` | `accepted` | `rejected` | `superseded`)
   - `reviewed_by TEXT`, `reviewed_at TIMESTAMPTZ`, `review_notes TEXT`
   - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
   - Index on `(review_status, created_at)`.
7. `staging.appendix_iv_text`:
   - `staging_row_id UUID PRIMARY KEY`
   - `source_id UUID NOT NULL REFERENCES source_registry(source_id)`
   - `page_num INT`, `row_index INT`, `raw_hs_code TEXT`, `raw_description TEXT`, `raw_rule_text TEXT`
   - `raw_record JSONB NOT NULL`
   - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
8. `staging.appendix_iv_decomposed`:
   - Mirrors the columns of `appendix_iv_decomposed.csv` (legacy format) but allows null fields. Used by the decomposer stage (Prompt 15) before pathway building.
   - FK to `source_id` required.
9. `downgrade()` reverses everything cleanly, including any new enums and CHECK constraints.

Do not create `tariff_rate`, `tariff_resolution_log`, or `status_assertion` tables — those belong to M3 and post-M3 respectively.

When done, summarize:
- every table, index, enum, and CHECK created
- any additional index or constraint decisions beyond what Data Strategy §4.4 specifies
- the Alembic round-trip result
```

**You run:**

```bash
alembic upgrade head
psql "$DATABASE_DIRECT_URL" -c "\d psr_rule"
psql "$DATABASE_DIRECT_URL" -c "\d eligibility_rule_pathway"
psql "$DATABASE_DIRECT_URL" -c "\d psr_review_queue"
psql "$DATABASE_DIRECT_URL" -c "\d staging.appendix_iv_text"
alembic downgrade -1
alembic upgrade head
git add -A
git commit -m "db: rule corpus + staging (handbook stage 2, prompt 12)"
```

Round-trip must be clean.

---

## Prompt 13 — Rules and evidence models and schemas

```
Read derivative_reference_docs/FastAPI_layout.md §6 (rule schemas).
Read source_of_truth_docs/architecture.md §4.1 (models per domain file).

Create ORM models and Pydantic schemas for rules, pathways, applicability, evidence, and review queue.

Work in these files:
- app/db/models/rules.py (new)
- app/db/models/evidence.py (new)
- app/db/models/review.py (new)
- app/schemas/rules.py (new)
- app/schemas/evidence.py (new)

Requirements:
1. `db/models/rules.py` defines `PsrRule`, `PsrRuleComponent`, `EligibilityRulePathway`, `HS6PsrApplicability`. Relationships:
   - `PsrRule.components -> list[PsrRuleComponent]` (cascade delete orphan).
   - `PsrRule.pathways -> list[EligibilityRulePathway]` (cascade delete orphan).
   - `PsrRule.source -> SourceRegistry`.
   - `HS6PsrApplicability.hs6 -> HS6Product`, `HS6PsrApplicability.rule -> PsrRule`.
2. `db/models/evidence.py` defines `EvidenceRequirement` with FK to `source_registry`.
3. `db/models/review.py` defines `PsrReviewQueue` with FK to `source_registry`.
4. `schemas/rules.py` defines, following FastAPI_layout.md §6 with Data Strategy's terminology:
   - `PSRComponentOut` per FastAPI_layout.md with `component_text_verbatim` renamed to `raw_text` to match Data Strategy.
   - `RulePathwayOut` with `expression_json` as `dict` (the validated AST).
   - `RuleOut`: the complete rule object including all components, all pathways, and the resolved source subobject.
   - `RuleLookupResponse`: what `GET /api/v1/rules?hs6=...` returns — a list of `RuleOut` with top-level `hs6_id`, `hs_version`, `applicability_type`, sorted by `priority_rank`.
5. `schemas/evidence.py` defines `EvidenceRequirementOut` and `EvidenceLookupResponse` (for `GET /api/v1/evidence?rule_type=...&corridor=...`).
6. Every schema uses `ConfigDict(from_attributes=True)`.

Do not add write schemas (`RuleCreate`, etc.) other than the minimum needed by the Prompt-16 promoter.

When done, summarize:
- each model and schema
- mypy status
```

**You run:**

```bash
mypy --strict app/db/models app/schemas
pytest tests/unit -q
git add -A
git commit -m "models: rules + evidence + review (handbook stage 2, prompt 13)"
```

---

## Prompt 14 — Rules and evidence repositories

```
Read docs/Join_Strategy.md if it exists; otherwise use this join convention: rule resolution queries `hs6_psr_applicability` filtered by `hs6_id`, ordered by `priority_rank` ASC (1 = most specific direct match; higher = broader inherited/fallback).
Read source_of_truth_docs/architecture.md §4.2 (no business logic in repositories).

Create `RulesRepository` and `EvidenceRepository`.

Work in these files:
- app/repositories/rules_repository.py (new)
- app/repositories/evidence_repository.py (new)
- app/repositories/review_repository.py (new)
- tests/unit/test_rules_repository.py (new)
- tests/unit/test_evidence_repository.py (new)
- tests/unit/test_review_repository.py (new)

Requirements:
1. `RulesRepository`:
   - `get_rule_by_id(rule_id: UUID) -> PsrRule | None` — eager-loads components, pathways, source.
   - `list_applicable_rules(hs6_id: UUID, as_of: date) -> list[tuple[PsrRule, str, int]]` — returns rules ordered by `hs6_psr_applicability.priority_rank` ascending (1 = direct, higher = broader fallback). `as_of` filters to rules where `effective_from <= as_of` and (`effective_to` is null or `effective_to > as_of`). The tuple element 2 is `applicability_type`, element 3 is `priority_rank`.
   - `insert_rule(rule_dto) -> PsrRule` — inserts the rule and all its components + pathways in a single transaction. Used by the Prompt-16 promoter.
   - `insert_applicability(applicability_dto) -> HS6PsrApplicability`.
   - `count_by_hs_range(hs_code_start: str, hs_code_end: str) -> int` — used for coverage checks.
2. `EvidenceRepository`:
   - `list_requirements(rule_type: str, corridor: tuple[str,str] | None) -> list[EvidenceRequirement]` — returns universal (null corridor) + corridor-specific, universal first.
   - `insert_requirement(req_dto) -> EvidenceRequirement`.
3. `ReviewRepository`:
   - `enqueue(review_dto) -> PsrReviewQueue` — idempotent on `(staging_row_id, review_reason)` — duplicate inserts no-op.
   - `list_pending() -> list[PsrReviewQueue]`.
   - `mark_accepted(review_id: UUID, reviewer: str, notes: str | None) -> PsrReviewQueue`.
   - `mark_rejected(review_id: UUID, reviewer: str, reason: str) -> PsrReviewQueue`.
4. All repositories use SQLAlchemy 2.0 async, no raw SQL except where idempotency patterns require `ON CONFLICT`.
5. Each has ≥ 4 tests; minimum 15 across the three.

Do not implement rule evaluation. The repository returns rules; Stage 3 evaluates them.

When done, summarize:
- each repository method and its SQL shape
- the test count
```

**You run:**

```bash
pytest tests/unit/test_rules_repository.py tests/unit/test_evidence_repository.py tests/unit/test_review_repository.py -v
mypy --strict app/repositories
git add -A
git commit -m "repos: rules + evidence + review (handbook stage 2, prompt 14)"
```

---

## Prompt 15 — Appendix IV acquirer, lander, parser, decomposer

```
Read source_of_truth_docs/data-strategy.md §4 (Rule corpus — sources, salvage, schema, validation).
Read docs/corpus_parsing_guide.md (STAGE 1–5 — parsing approach) if it exists; otherwise follow the inline parsing instructions below.
Read docs/afcfta_corpus_parsing_agent_spec.md (Test Vectors 1–7) if available; otherwise derive test vectors from expression grammar atoms and the inline examples.

Implement the first four stages of the Appendix IV pipeline: acquire, land, parse (into `staging.appendix_iv_text`), decompose (into `staging.appendix_iv_decomposed`).

Work in these files:
- app/services/ingestion/appendix_iv/__init__.py (new)
- app/services/ingestion/appendix_iv/acquirer.py (new)
- app/services/ingestion/appendix_iv/lander.py (new)
- app/services/ingestion/appendix_iv/parser.py (new)
- app/services/ingestion/appendix_iv/decomposer.py (new)
- app/ingestion/run.py (edit — add `--source appendix_iv` branch)
- tests/fixtures/appendix_iv_sample.csv (new — 20 rule rows covering each test vector)
- tests/unit/test_appendix_iv_parser.py (new)
- tests/unit/test_appendix_iv_decomposer.py (new)

Requirements:
1. `AppendixIVAcquirer` takes `--appendix-iv-path` (PDF or pre-extracted CSV). v0.1 accepts the legacy `appendix_iv_raw.csv` as an already-parsed salvage input — see Data Strategy §12.1. The acquirer computes SHA-256 and records `retrieved_at`.
2. `AppendixIVLander`:
   - Uploads raw to `sources/afcfta/appendix_iv/{source_id}/{retrieved_at}/{filename}`.
   - Registers `source_registry` with `source_type='regulation'`, `authority_tier='binding'`, `issuing_body='AU Secretariat'`, `jurisdiction_scope='afcfta'`, `hs_version='HS2017'`, `citation_preferred='AfCFTA Appendix IV — Product-Specific Rules'`. Per working rule 11 (SaaS gap 0.5), `notes` must include `license:AU-publication-freely-redistributable`.
   - Writes rows into `staging.appendix_iv_text` with `raw_hs_code`, `raw_description`, `raw_rule_text`, `raw_record`, `page_num`, `row_index`.
   - Idempotent by checksum.
3. `AppendixIVParser` extracts structured rows from the staging text table. It implements the standard parsing stages: row classification (pending / transition / regular), HS normalization (6-digit vs range vs heading vs chapter). Emits rows into `staging.appendix_iv_decomposed` with `row_type`, `hs_level`, `hs_code_start`, `hs_code_end`, `ex_prefix_flag`.
4. `AppendixIVDecomposer` takes the parsed rows and decomposes the rule text into components (WO / CTH / CTSH / VNM / VA / PROCESS / NOTE). For each component, emit: `component_order`, `component_type`, `operator_type` (`and` | `or` | `standalone`), `threshold_percent`, `threshold_basis`, `tariff_shift_level`, `specific_process_text`, `normalized_expression` (the JSON snippet that the pathway builder in Prompt 16 will wrap), `confidence_score`. Writes results back into `staging.appendix_iv_decomposed`.
5. The decomposer must produce correct outputs for the 5 pathway atom types (WO, CTH, VNM, VA, PROCESS) and their compound combinations. If `docs/afcfta_corpus_parsing_agent_spec.md` exists, unit tests load Test Vectors 1–7 and assert the output component list. Otherwise, construct equivalent test cases from the expression grammar.
6. No operational table writes in this prompt. The decomposer stops at staging.

Do not build pathways. Prompt 16 does. Do not write to `psr_rule`. Prompt 16 does.

When done, summarize:
- the four stages' implementations
- the test vectors covered
- row counts after running against the full sample
```

**You run:**

```bash
pytest tests/unit/test_appendix_iv_parser.py tests/unit/test_appendix_iv_decomposer.py -v
# Run against your Appendix IV source (legacy CSV if that's what you have):
python -m app.ingestion.run --source appendix_iv --file /path/to/appendix_iv_raw.csv --stop-after decompose
psql "$DATABASE_DIRECT_URL" -c "select row_type, count(*) from staging.appendix_iv_decomposed group by row_type;"
psql "$DATABASE_DIRECT_URL" -c "select component_type, count(*) from staging.appendix_iv_decomposed where component_type is not null group by component_type order by 2 desc;"
git add -A
git commit -m "ingest: appendix iv acquire/land/parse/decompose (handbook stage 2, prompt 15)"
```

Confirm the component breakdown is sensible — hundreds of CTH, a significant VNM tail, and a handful of PROCESS/NOTE rows with low confidence.

---

## Prompt 16 — Pathway builder, validator, promoter, review queue routing

```
Read docs/corpus_parsing_guide.md (STAGE 6: Pathway Construction) if it exists; otherwise follow the inline pathway construction rules below.
Read docs/concepts/expression-grammar.md §4 (Complete Pathway Examples) — this is created by Stage 2 Prompt 11.
Read source_of_truth_docs/data-strategy.md §4.5 (validation rules, confidence threshold 0.85).
Read docs/afcfta_corpus_parsing_agent_spec.md (Test Vectors 1–7 — pathway outputs) if available; otherwise derive test cases from the expression grammar.

Complete the Appendix IV pipeline: build pathways, validate against the grammar, promote into operational tables, route low-confidence rows to the review queue.

Work in these files:
- app/services/ingestion/appendix_iv/pathway_builder.py (new)
- app/services/ingestion/appendix_iv/validator.py (new)
- app/services/ingestion/appendix_iv/promoter.py (new)
- tests/unit/test_appendix_iv_pathway_builder.py (new)
- tests/unit/test_appendix_iv_promoter.py (new)

Requirements:
1. `AppendixIVPathwayBuilder` reads decomposed components for a `source_id` and produces `eligibility_rule_pathway` rows:
   - AND-joined components → one pathway with `{"op":"all","args":[...]}`.
   - OR-joined components → multiple pathways with increasing `priority_rank`.
   - Standalone → one pathway.
   - PROCESS / NOTE components with `normalized_expression is null` → pathway with `expression_json = null` AND routed to review queue.
2. `AppendixIVValidator` runs each constructed pathway's `expression_json` through Prompt-11's `validate_expression`. Validation failures are logged as `staging.validation_errors` with `rule_code='EXPRESSION_GRAMMAR'` (critical) and the rule is not promoted.
3. `AppendixIVPromoter`:
   - For each decomposed rule that has (a) at least one valid pathway and (b) confidence ≥ 0.85: inserts `psr_rule` + components + pathways atomically.
   - Creates `hs6_psr_applicability` rows based on `hs_level`:
     - `hs_level='HS6'`: one row per exact HS6, `applicability_type='direct'`, `priority_rank=1`.
     - `hs_level='HS4'` (heading): expand to every `hs6_product` in that heading, `applicability_type='inherited_heading'`, `priority_rank=2`.
     - `hs_level='HS2'` (chapter): expand to every `hs6_product` in that chapter, `applicability_type='inherited_chapter'`, `priority_rank=3`.
     - `hs_level='HS_RANGE'`: expand over the range, `applicability_type='range'`, `priority_rank=2`.
   - For each decomposed rule with confidence < 0.85 OR no valid pathway: routes to `psr_review_queue` with the appropriate `review_reason`.
   - Idempotent via `(rule_version, hs6_id, effective_from)` unique constraint on `psr_rule` plus the review-queue idempotency key.
4. `PsrReviewQueue` is seeded with the 46 rows from the legacy `psr_review_queue.csv` on first run — Data Strategy §12.1 requires they remain flagged.
5. Tests:
   - Each of Test Vectors 1–7 runs end-to-end (decompose → build → validate → promote-in-transaction) and produces the expected `psr_rule` + pathway rows.
   - Low-confidence rows go to review queue, not operational.
   - Pathway expressions with grammar errors halt promotion for that rule only.

Do not touch tariffs. Do not add any status logic.

When done, summarize:
- the applicability expansion logic
- the promotion gate behavior
- the legacy review queue seeding result (should be 46 rows)
```

**You run:**

```bash
pytest tests/unit/test_appendix_iv_pathway_builder.py tests/unit/test_appendix_iv_promoter.py -v
# Full pipeline
python -m app.ingestion.run --source appendix_iv --file /path/to/appendix_iv_raw.csv
psql "$DATABASE_DIRECT_URL" -c "select count(*) from psr_rule;"
psql "$DATABASE_DIRECT_URL" -c "select count(*) from eligibility_rule_pathway;"
psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_psr_applicability;"
psql "$DATABASE_DIRECT_URL" -c "select count(*) from psr_review_queue;"
psql "$DATABASE_DIRECT_URL" -c "select pathway_code, count(*) from eligibility_rule_pathway group by pathway_code order by 2 desc;"
git add -A
git commit -m "ingest: appendix iv pathways + promoter + review queue (handbook stage 2, prompt 16)"
```

Confirm the review queue contains at least 46 rows and the pathway-code distribution matches the spec's test vectors.

---

## Prompt 17 — General Rules of Origin loader (Annex 2)

```
Read source_of_truth_docs/data-strategy.md §4.4 (general_fallback applicability_type).
Read source_of_truth_docs/prd.md §11.1 (General Rules of Origin — cumulation, tolerance, minimal operations).
Read source_of_truth_docs/build-plan.md §3 M2 (In scope: manual encoding of Annex 2 cross-cutting rules).

Encode the AfCFTA General Rules of Origin (Annex 2) as data, not logic. The engine in Stage 3 reads these rows; no Python logic is committed in Stage 2 for cumulation, tolerance, or minimal operations.

Work in these files:
- app/services/ingestion/general_rules/__init__.py (new)
- app/services/ingestion/general_rules/loader.py (new)
- data/seed/general_rules_annex_2.yaml (new — the canonical encoding)
- app/ingestion/run.py (edit — add `--source general_rules` branch)
- tests/unit/test_general_rules_loader.py (new)

Requirements:
1. `general_rules_annex_2.yaml` encodes every Annex 2 provision relevant to origin determination. Each entry has:
   - `rule_code` (machine-readable, e.g. `CUMULATION_DIAGONAL`, `TOLERANCE_DE_MINIMIS_10`, `INSUFFICIENT_OPERATIONS_PACKAGING`).
   - `title` (human-readable).
   - `legal_text_verbatim` (quoted from Annex 2).
   - `article_ref` (e.g. "Annex 2, Article 6(2)").
   - `kind` (`cumulation` | `tolerance` | `minimal_operations` | `direct_transport` | `territoriality` | `other`).
   - `applies_when` (structured conditions — what makes this rule relevant to an evaluation).
   - `effect` (structured effect — what the engine does when the rule triggers).
   - `evidence_requirements_ref` (list of evidence requirements this rule implies, for Prompt 18 to seed).
   - `source_ref` (citation to the source_registry row for Annex 2 — added by the loader).
2. The content must be authored manually from the AfCFTA Annex 2 text. The agent does not invent rules. If it cannot locate the text for a specific provision, it flags the entry with `needs_verification: true` and does not promote it.
3. `GeneralRulesLoader`:
   - Registers `source_registry` for Annex 2 (if not already registered) with `source_type='regulation'`, `authority_tier='binding'`, `citation_preferred='AfCFTA Agreement Annex 2 — Rules of Origin'`.
   - For each YAML entry, inserts a `psr_rule` with `hs_level='GENERAL'` (extend the `hs_level` CHECK constraint in a small Alembic migration if needed), `rule_type` mapped from `kind`, `legal_text_verbatim` from YAML, `expression_json = null` (general rules do not participate in expression evaluation — Stage 3 handles them separately in `GeneralOriginRulesService`), `rule_status='agreed'`, `effective_from=AfCFTA entry into force date (2019-05-30)`.
   - Creates `hs6_psr_applicability` rows with `applicability_type='general_fallback'`, `priority_rank=99`, covering every HS6 in `hs6_product` that does not already have a direct rule. This makes the fallback queryable via the same repository interface.
4. The migration that adds `'GENERAL'` to the `hs_level` CHECK constraint (if the Prompt-12 migration did not anticipate it) is `{timestamp}_003_general_rules.py`. If Prompt 12 already allowed `'GENERAL'`, no new migration is needed — the agent states this in its summary.
5. Tests cover:
   - YAML roundtrip (parse, schema-validate each entry).
   - Loader inserts correctly and is idempotent.
   - Every HS6 has at least one applicability row after loading (direct or general_fallback) — this is a Data Strategy §4.5 requirement.

Do not encode Annex 2 provisions into Python logic. Any `if rule.kind == "cumulation"` code belongs in Stage 3's `GeneralOriginRulesService`.

When done, summarize:
- the number of rules encoded, by kind
- any entries flagged `needs_verification`
- the applicability coverage result (should be 100% of HS6 codes after this prompt)
```

**You run:**

```bash
# If a migration was needed:
alembic upgrade head
pytest tests/unit/test_general_rules_loader.py -v
python -m app.ingestion.run --source general_rules
psql "$DATABASE_DIRECT_URL" -c "select kind, count(*) from psr_rule r join ... ;"
# Coverage: every HS6 should have at least one applicability row.
psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product h where not exists (select 1 from hs6_psr_applicability a where a.hs6_id = h.hs6_id);" | grep -E '^\s*0\s*$'
git add -A
git commit -m "rules: annex 2 general origin rules encoded as data (handbook stage 2, prompt 17)"
```

The final query must return 0 — no HS6 code is unreachable by any rule.

---

## Prompt 18 — Evidence requirement catalog

```
Read source_of_truth_docs/data-strategy.md §4.4 (evidence_requirement schema).
Read source_of_truth_docs/build-plan.md §3 M2 (Exit: evidence_requirement covers all 5 rule types with at least one entry per type).

Seed the evidence requirement catalog — manual encoding per rule type and per corridor where procedurally different.

Work in these files:
- app/services/ingestion/evidence/__init__.py (new)
- app/services/ingestion/evidence/loader.py (new)
- data/seed/evidence_requirements.yaml (new)
- app/ingestion/run.py (edit — add `--source evidence` branch)
- tests/unit/test_evidence_loader.py (new)

Requirements:
1. `evidence_requirements.yaml` contains entries for every combination of:
   - rule_type ∈ {WO, CTH, CTSH, VNM, VA, PROCESS, GENERAL}
   - corridor_scope (null for universal, or ISO-ISO for corridor-specific; Stage 2 ships universal + zero corridor-specific unless the AfCFTA Operational Procedures explicitly require procedural differences we can cite).
   Each entry has `document_name`, `issuing_authority`, `required_fields` (JSON list), `is_mandatory`, `notes`, and `source_ref` (pointing at Appendix III Operational Procedures, which the loader registers as a `source_registry` row).
2. Minimum entries per rule type: 3. Example for CTH: (a) Certificate of Origin with HS-classification line, (b) Bill of Materials showing non-originating input HS codes, (c) Supplier declarations for claimed originating inputs.
3. `EvidenceLoader`:
   - Registers Appendix III in `source_registry` if not already present.
   - Inserts `evidence_requirement` rows via `EvidenceRepository.insert_requirement`.
   - Idempotent on `(rule_type, corridor_scope, document_name)`.
4. Tests: YAML schema validation, loader idempotency, per-rule-type coverage (≥ 3 entries each).

Do not invent procedural variations that are not documented. If a specific corridor genuinely has a different evidentiary requirement, cite the source or omit the entry.

When done, summarize:
- the entry count by rule_type
- whether any corridor-specific entries were added
- the sources referenced
```

**You run:**

```bash
pytest tests/unit/test_evidence_loader.py -v
python -m app.ingestion.run --source evidence
psql "$DATABASE_DIRECT_URL" -c "select rule_type, count(*) from evidence_requirement group by rule_type order by rule_type;"
git add -A
git commit -m "rules: evidence requirement catalog seeded (handbook stage 2, prompt 18)"
```

Confirm every rule_type has ≥ 3 entries.

---

## Prompt 19 — Rules and evidence read-only API endpoints

```
Read source_of_truth_docs/build-plan.md §3 M2 In scope (api endpoints: `/api/v1/rules?hs6=...`, `/api/v1/evidence?rule_type=...&corridor=...`).

Add the rules and evidence endpoints.

Work in these files:
- app/api/v1/rules.py (new)
- app/api/v1/evidence.py (new)
- app/api/router.py (edit)
- tests/integration/test_rules_api.py (new)
- tests/integration/test_evidence_api.py (new)

Requirements:
1. `GET /api/v1/rules`:
   - Query params: `hs6` (required, 6 digits), `hs_version=HS2017` (default), `as_of=<today>` (default).
   - Auth: Bearer JWT.
   - Returns `ApiResponse[RuleLookupResponse]` — all applicable rules in priority order (direct → heading → chapter → general fallback), each with components, pathways, and source subobject.
   - 400 for malformed HS6.
   - 404 for unknown HS6.
   - 200 with empty `rules: []` is impossible after Prompt 17 (general fallback covers every HS6). If observed, the integration test flags it as a data defect.
2. `GET /api/v1/evidence`:
   - Query params: `rule_type` (required, one of the catalog values), `corridor` (optional, `ISO-ISO`).
   - Auth: Bearer JWT.
   - Returns `ApiResponse[EvidenceLookupResponse]` — universal entries + corridor-specific (if corridor provided), in that order.
   - 400 for invalid `rule_type` or malformed `corridor`.
3. Both endpoints emit structured logs with `request_id`, `hs6`, and (for rules) `applicability_types_returned`.
4. Integration tests use repository fixtures to seed a small dataset:
   - At minimum, test cases for HS 110311 (wheat flour), HS 180610 (chocolate — the test vector set), plus one case that exercises the `general_fallback` path (an HS6 with no direct rule).
   - Tests cover happy path, 400 cases, 401 cases.
   - ≥ 10 tests total.

Do not include pathway evaluation in the response. Stage 3's eligibility endpoint composes those answers.

When done, summarize:
- each route, its params, status codes, response shape
- the test coverage
```

**You run:**

```bash
pytest tests/integration/test_rules_api.py tests/integration/test_evidence_api.py -v
# Live smoke
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/rules?hs6=110311" | jq '.data.rules[0] | {psr_id, applicability_type, pathways: [.pathways[].pathway_code]}'
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/evidence?rule_type=CTH" | jq '.data.requirements | length'
git add -A
git commit -m "api: rules + evidence endpoints (handbook stage 2, prompt 19)"
git push
```

Confirm both endpoints return data for the seeded examples.

---

## Prompt 20 — M2 exit gate: hand-audit 30 rules, coverage check, documentation

```
Read source_of_truth_docs/build-plan.md §3 M2 Exit criteria (all 7 bullets, including the hand-audit ≥ 90% pass rate gate).
Read source_of_truth_docs/data-strategy.md §11.2 (what "good" looks like — all pilot HS6 have at least one applicable rule).

Run the M2 exit gate. This prompt includes a manual hand-audit step — it is not a code-only gate.

Work in these files:
- scripts/hand_audit_sample.py (new)
- docs/concepts/rule-corpus.md (new)
- docs/handbook.md (edit — append M2 exit section)

Requirements:
1. `hand_audit_sample.py`:
   - Takes `--seed` (for reproducibility) and `--n 30` (default).
   - Selects 30 random `psr_rule` rows where `confidence_score IS NULL OR confidence_score >= 0.85` (promoted rules only) and the rule came from the Appendix IV pipeline (exclude general rules).
   - Emits a CSV with one row per sample: `rule_id`, `hs_code_start`, `hs_code_end`, `legal_text_verbatim`, `source_page_ref`, `pathway_codes`, `pathway_expressions`, a `verdict: [correct|incorrect|uncertain]` column (empty for you to fill), a `notes` column (empty).
   - Also emits a companion Markdown summary with the same rules for easy reading side-by-side with the Appendix IV source.
2. You (the human) open the CSV, compare each row against the Appendix IV PDF, and fill the `verdict` column. This takes 2–4 hours. Do not skip it.
3. Re-run `hand_audit_sample.py --verify audit_results.csv` and it prints the pass rate. **The gate is ≥ 90% correct.** If below, the rule corpus is not good enough for M2 exit — re-run the decomposer with refinements, or promote fewer rules by tightening the confidence threshold.
4. `docs/concepts/rule-corpus.md` explains:
   - The pipeline (acquire → land → parse → decompose → build pathways → validate → promote / review queue).
   - The confidence threshold and review queue semantics.
   - How `hs6_psr_applicability` resolves priority (direct → heading → chapter → general fallback).
   - How the general rules layer (Annex 2) interacts with PSR rules — Stage 3 will consume this, so the doc is the contract.
5. Append `## Stage 2 — Milestone M2 — Complete` to `docs/handbook.md` with:
   - The hand-audit pass rate.
   - The coverage check (every pilot HS6 has at least one applicability row — use the Prompt-17 coverage query).
   - The frozen contracts added by M2 (below).
6. Verify each M2 exit criterion:
   - [ ] `psr_rule` ≥ 300 promoted rules covering the pilot chapters (01–24, 25–40, 41–43, 50–63, 72–83, 84–85).
   - [ ] Every promoted rule has ≥ 1 pathway with a parseable expression AST.
   - [ ] Every HS6 has an applicable rule (direct or fallback).
   - [ ] `evidence_requirement` covers all 5 (or 7 with CTSH, GENERAL) rule types.
   - [ ] `GET /api/v1/rules?hs6=110311` returns wheat flour PSR with verbatim text and source citation.
   - [ ] The Appendix IV `source_registry` row has a non-empty `citation_preferred` and `notes` containing a license type (SaaS gap 0.5 verification).
   - [ ] Hand-audit pass rate ≥ 90%.
   - [ ] `docs/concepts/expression-grammar.md` validator unit tests cover all operator combinations (≥ 25 tests from Prompt 11).

Frozen contracts added by M2:
- `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability`, `evidence_requirement`, `psr_review_queue` schemas.
- `GET /api/v1/rules` shape.
- `GET /api/v1/evidence` shape.
- The expression grammar operator and pathway-code enums from Prompt 11.
- The `expression_json` AST shape — Stage 3 evaluator depends on it.

Do not start M3 work in this prompt.

When done, summarize:
- the hand-audit pass rate
- the coverage query result
- the promoted rule count by chapter
- any review queue additions beyond the 46 legacy rows
```

**You run:**

```bash
python scripts/hand_audit_sample.py --seed 42 --n 30
# --- Now you do the manual audit against Appendix IV. Take your time. ---
python scripts/hand_audit_sample.py --verify audit_results.csv
# Coverage
psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product h where not exists (select 1 from hs6_psr_applicability a where a.hs6_id = h.hs6_id);" | grep -E '^\s*0\s*$'
# Rule count by chapter
psql "$DATABASE_DIRECT_URL" -c "select substring(hs_code_start from 1 for 2) as chapter, count(*) from psr_rule where rule_type != 'GENERAL' group by 1 order by 1;"
# Live smoke
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/rules?hs6=110311" | jq '.data.rules | length' | grep -E '^[1-9][0-9]*$'
pytest -q
git add -A
git commit -m "docs: m2 exit note + rule corpus doc (handbook stage 2, prompt 20)"
git push
```

If the hand-audit pass rate is < 90%, **M2 is not complete**. Fix the decomposer or tighten promotion before proceeding. Do not rationalize past a failing audit.

---

## Prompt 21 — RTA mappings in `countries.py`

```
Read source_of_truth_docs/data-strategy.md §5.4 (lookup_applicable_rta — ECOWAS / EAC / WAEMU / SACU rules).
Read source_of_truth_docs/prd.md §7.2 (country-RTA mapping for pilot).

Extend `countries.py` with the RTA lookup function. This is the last piece of reference data before the resolver.

Work in these files:
- app/core/countries.py (edit — add `lookup_applicable_rta` and tests)
- tests/unit/test_countries_rta_lookup.py (new)

Requirements:
1. Add `lookup_applicable_rta(exporter: str, importer: str) -> str | None` returning the RTA regime code (`ecowas_cet` | `eac_cu` | `waemu` | `sacu`) or `None` if no common RTA.
2. The implementation follows `RTA_PRIORITY` from Prompt 1 — WAEMU takes precedence over ECOWAS for pairs where both apply (CIV, SEN are in both; WAEMU wins).
3. The function is pure, no I/O.
4. Tests cover every pilot corridor (pilot pairs are: NGA-GHA, NGA-CIV, NGA-SEN, GHA-CIV, GHA-SEN, SEN-CIV, KEN-RWA, TZA-RWA, UGA-RWA, TZA-KEN, TZA-UGA, ZAF-KEN, ZAF-NGA) and asserts the expected RTA per Data Strategy §5.6 table. At least 13 tests, one per corridor.
5. Tests also cover: same exporter = importer (returns None with a clear reason), unknown country (raises `UnknownCountryError`), non-pilot pair (returns None).

Do not add `UnknownCountryError` if it's already present from Prompt 1 — reuse.

When done, summarize:
- the RTA priority decision for WAEMU-ECOWAS overlap
- the 13+ corridor assertions and what they return
```

**You run:**

```bash
pytest tests/unit/test_countries_rta_lookup.py -v
git add -A
git commit -m "core: rta lookup for tariff resolver (handbook stage 2, prompt 21)"
```

All 13 corridor tests must assert the expected regime.

---

## Prompt 22 — Alembic migration 3: tariff tables and WITS staging

```
Read source_of_truth_docs/data-strategy.md §5.3 (tariff_rate + tariff_resolution_log schemas).
Read source_of_truth_docs/data-strategy.md §9.2 (staging table pattern for new source types).

Create the tariff-substrate Alembic migration.

Work in these files:
- alembic/versions/{timestamp}_004_tariff_corpus.py (new)

Requirements:
1. `tariff_rate` per Data Strategy §5.3 exactly:
   - All columns including `raw_record JSONB NOT NULL`.
   - UNIQUE `(hs6_id, exporter_country, importer_country, effective_year, regime, source_id)`.
   - CHECK `rate_percent BETWEEN 0 AND 1000 OR rate_percent IS NULL`.
   - CHECK `regime IN ('afcfta','ecowas_cet','eac_cu','sacu','waemu','mfn')`.
   - CHECK `source_tier IN (1,2,3)`.
   - CHECK `rate_type IN ('preferential','mfn_applied','mfn_bound')`.
   - CHECK `rate_kind IN ('ad_valorem','specific','mixed','free','prohibited')`.
   - CHECK `schedule_status IN ('deposited','provisional','pending','mfn_fallback','no_data')`.
   - CHECK regime/tier consistency (regime='mfn' ⇔ tier=3; regime='afcfta' ⇔ tier=1; regional regimes ⇔ tier=2) — enforced as a multi-column CHECK or a TRIGGER; prefer CHECK.
   - Self-referential `superseded_by`.
   - Indexes on `(hs6_id, importer_country, effective_year, source_tier)` and `(exporter_country, importer_country, effective_year)`.
2. `tariff_resolution_log` per Data Strategy §5.3 with `fallback_chain JSONB NOT NULL`. Index on `(hs6_id, exporter_country, importer_country, query_year, resolved_at)`.
3. `staging.wits_raw`:
   - `staging_row_id UUID PRIMARY KEY`
   - `source_id UUID NOT NULL REFERENCES source_registry(source_id)`
   - `retrieved_at TIMESTAMPTZ NOT NULL`
   - `raw_hs_code TEXT`, `raw_reporter TEXT`, `raw_partner TEXT`, `raw_year TEXT`, `raw_rate TEXT`, `raw_regime TEXT`, `raw_rate_type TEXT`, `raw_record JSONB NOT NULL`, `row_index INT NOT NULL`
   - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
4. `downgrade()` reverses cleanly.

Do not include `status_assertion`. That table is created in Stage 4 Prompt TBD.

When done, summarize:
- every table, index, and CHECK
- the regime/tier consistency constraint implementation
```

**You run:**

```bash
alembic upgrade head
psql "$DATABASE_DIRECT_URL" -c "\d tariff_rate"
psql "$DATABASE_DIRECT_URL" -c "\d tariff_resolution_log"
psql "$DATABASE_DIRECT_URL" -c "\d staging.wits_raw"
# Sanity: try to insert a bad regime/tier combo and confirm the CHECK rejects it.
psql "$DATABASE_DIRECT_URL" -c "insert into tariff_rate (rate_id, hs6_id, exporter_country, importer_country, effective_year, effective_from, rate_type, regime, source_tier, rate_kind, source_id, retrieved_at, schedule_status, raw_record) values (gen_random_uuid(), (select hs6_id from hs6_product limit 1), 'NGA','GHA',2026,'2026-01-01','mfn_applied','mfn',1,'free', (select source_id from source_registry limit 1), now(),'deposited','{}'::jsonb);" 2>&1 | grep -i "violates check"
alembic downgrade -1
alembic upgrade head
git add -A
git commit -m "db: tariff corpus + wits staging (handbook stage 2, prompt 22)"
```

Round-trip must be clean. The CHECK must reject the bad insert.

---

## Prompt 23 — Tariff models and schemas

```
Read derivative_reference_docs/FastAPI_layout.md §7 (tariff schemas).
Read source_of_truth_docs/data-strategy.md §5.7 (the "no preference deposited yet" data contract — the engine must expose the fallback chain).

Create tariff ORM models and Pydantic schemas.

Work in these files:
- app/db/models/tariffs.py (new)
- app/schemas/tariffs.py (new)

Requirements:
1. `db/models/tariffs.py` defines `TariffRate` and `TariffResolutionLog`. Relationships:
   - `TariffRate.source -> SourceRegistry`.
   - `TariffRate.hs6 -> HS6Product`.
2. `schemas/tariffs.py` defines:
   - `TariffQueryParams`: `exporter`, `importer`, `hs6_code`, `hs_version='HS2017'`, `year=<current_year>`.
   - `TariffRateOut`: every non-trivial column plus the resolved `source: SourceOut`.
   - `FallbackChainEntry`: `{ tier: int, regime: str | null, found: bool, reason: str | null }`.
   - `TariffResolutionResponse`:
     - `query: TariffQueryParams` echoed back.
     - `resolved_rate: TariffRateOut | null`.
     - `resolved_tier: 1 | 2 | 3 | null`.
     - `fallback_chain: list[FallbackChainEntry]` — always non-empty, always ordered from tier 1 to last-attempted.
     - `implication: str` — one of `preferential_available` | `afcfta_preference_not_yet_usable` | `no_data`. This is the string the UI shows the user.
     - `resolved_at: datetime`.
3. Every schema uses `ConfigDict(from_attributes=True)`.

Do not add tariff mutation schemas. Tariffs are ingest-only in v0.1.

When done, summarize:
- each model and schema
- the `implication` enum values and when each fires
```

**You run:**

```bash
mypy --strict app/db/models/tariffs.py app/schemas/tariffs.py
pytest tests/unit -q
git add -A
git commit -m "models: tariffs orm + schemas (handbook stage 2, prompt 23)"
```

---

## Prompt 24 — `TariffsRepository`

```
Read source_of_truth_docs/data-strategy.md §5.4 (tariff resolution algorithm — the query pattern the repository must support).

Create `TariffsRepository`.

Work in these files:
- app/repositories/tariffs_repository.py (new)
- tests/unit/test_tariffs_repository.py (new)

Requirements:
1. Methods:
   - `get_rate(hs6_id: UUID, exporter: str, importer: str, year: int, regime: str, tier: int) -> TariffRate | None` — the primitive the resolver uses for each tier probe.
   - `get_mfn_rate(hs6_id: UUID, importer: str, year: int) -> TariffRate | None` — tier-3 convenience.
   - `bulk_insert(rows: list[TariffRateCreate]) -> int` — ON CONFLICT on the unique constraint, DO NOTHING. Returns inserted count.
   - `log_resolution(log_dto) -> TariffResolutionLog` — always inserts.
   - `count_coverage(importer: str, regime: str, year: int) -> int`.
2. Queries avoid the N+1 pattern — use single-query joins where the resolver will need source subobjects.
3. Tests cover: get returns None vs row, bulk_insert idempotency, log_resolution always succeeds, count_coverage.

Do not implement resolution logic. Prompt 26 does.

When done, summarize:
- each method and its query shape
```

**You run:**

```bash
pytest tests/unit/test_tariffs_repository.py -v
mypy --strict app/repositories/tariffs_repository.py
git add -A
git commit -m "repos: tariffs (handbook stage 2, prompt 24)"
```

---

## Prompt 25 — WITS ingestion pipeline (SDMX)

```
Read source_of_truth_docs/data-strategy.md §5.2.1 (WITS as anchor source; SDMX public API).
Read source_of_truth_docs/data-strategy.md §5.5 (tariff validation rules).
Read source_of_truth_docs/data-strategy.md §9 (five-stage pipeline contract).

Implement the WITS ingestion pipeline.

Work in these files:
- app/services/ingestion/wits/__init__.py (new)
- app/services/ingestion/wits/sdmx_client.py (new)
- app/services/ingestion/wits/acquirer.py (new)
- app/services/ingestion/wits/lander.py (new)
- app/services/ingestion/wits/validator.py (new)
- app/services/ingestion/wits/normalizer.py (new)
- app/services/ingestion/wits/promoter.py (new)
- app/ingestion/run.py (edit — add `--source wits` branch)
- tests/fixtures/wits_sample_responses/ (new — canned SDMX responses for tests)
- tests/unit/test_wits_pipeline.py (new)

Requirements:
1. `SdmxClient` is a tiny `httpx.AsyncClient` wrapper around the WITS SDMX API, with:
   - `fetch_mfn(reporter: str, year: int) -> dict` — pulls MFN applied rates for one reporter for one year.
   - `fetch_preferential(reporter: str, partner: str, year: int) -> dict` — pulls preferential rates for one corridor.
   - Retries with exponential backoff (3 attempts, 2^n seconds). Timeouts (10s connect, 30s read). No pagination in v0.1 — WITS MFN responses fit in one call per reporter-year.
   - A circuit breaker: if 5 consecutive failures, halt and return a structured error — do not DOS the API.
2. `WitsAcquirer`:
   - Iterates: every pilot importer × `{2024, 2025, 2026}` for MFN. Every pilot pair that has a common RTA × the current year for preferential.
   - Writes each raw JSON response to disk under `data/staged/wits/{retrieved_at}/` keyed by `{reporter}_{partner}_{year}_{regime}.json`.
   - Computes a combined SHA-256 over all response files for the run.
3. `WitsLander`:
   - Uploads the bundle to `sources/wits/{source_id}/{retrieved_at}/` — each corridor file preserved verbatim.
   - Registers `source_registry` with `source_type='dataset'`, `authority_tier='cross_reference'`, `issuing_body='World Bank — WITS'`, `citation_preferred='World Bank WITS (TRAINS)'`. Per working rule 11 (SaaS gap 0.5), `notes` must include `license:CC-BY-4.0` — this is a legal obligation; WITS data requires CC-BY-4.0 attribution per `saas_launch_gap_analysis.md` §0.5.
   - Parses each JSON response into `staging.wits_raw` rows with `raw_reporter`, `raw_partner`, `raw_year`, `raw_hs_code`, `raw_rate`, `raw_regime` (mapped from the response's `regime` or inferred from the fetch method), `raw_rate_type`, `raw_record`, `row_index`.
4. `WitsValidator` runs these checks:
   - `HS6_FORMAT`: `raw_hs_code` cleans to exactly 6 digits and exists in `hs6_product` for `hs_version='HS2017'`. Critical if fails.
   - `COUNTRY_ISO3`: `raw_reporter` / `raw_partner` are ISO-3 (3 uppercase letters). Warning if lowercase (normalize later).
   - `YEAR_RANGE`: `raw_year` in [2019, current_year + 5]. Critical if outside.
   - `RATE_RANGE`: rate parses as a number and is in [0, 1000]. Warning if outside (some rows legitimately have no rate; they are skipped during normalization, not rejected).
5. `WitsNormalizer` produces `TariffRateCreate` rows:
   - `regime` mapped: fetch was MFN → `mfn`, tier 3; fetch was preferential + `raw_regime='ECOWAS'` → `ecowas_cet`, tier 2; `EAC` → `eac_cu`, tier 2; `WAEMU` → `waemu`, tier 2; `SACU` → `sacu`, tier 2; `AFCFTA` → `afcfta`, tier 1.
   - `rate_kind`: inferred from rate text — if numeric, `ad_valorem`; if text contains unit (`USD`, `per kg`, etc.), `specific`. If unparseable, `mixed` with the specific text preserved.
   - `rate_percent`: parsed numeric for ad_valorem only; null otherwise.
   - `schedule_status`: for tier 3, always `mfn_fallback`; for tier 2, `deposited`; for tier 1, depends on the response's status field (usually `deposited` or `provisional`).
6. `WitsPromoter`:
   - Bulk-inserts via `TariffsRepository.bulk_insert`.
   - Idempotent via the unique constraint.
   - Returns `PromotionResult`.
7. Tests use canned SDMX responses in `wits_sample_responses/`:
   - One MFN pull for NGA/2026 covering ~50 HS6 codes.
   - One ECOWAS preferential pull for NGA-GHA/2026 covering ~10 HS6 codes.
   - Assert the full pipeline lands, validates, normalizes, promotes the expected counts.
   - Assert re-running promotes 0.
   - Assert a deliberately bad canned response (unknown HS6) produces a critical validation error and no promotion for those rows.
8. No live network calls in tests. The `SdmxClient` is injected with a test transport.

Do not pull the WTO TDF cross-check data. That lands in M11 (Stage 5).

When done, summarize:
- the country × regime × year pull matrix
- the validation rule outcomes on the sample data
- any unexpected SDMX quirks the agent discovered
```

**You run:**

```bash
pytest tests/unit/test_wits_pipeline.py -v
# Live run — this takes 10–30 minutes depending on WITS responsiveness.
python -m app.ingestion.run --source wits
# Verify coverage
psql "$DATABASE_DIRECT_URL" -c "select source_tier, regime, count(*) from tariff_rate group by 1,2 order by 1,2;"
psql "$DATABASE_DIRECT_URL" -c "select importer_country, count(distinct hs6_id) from tariff_rate where source_tier=3 group by 1;"
# Re-run — idempotency
python -m app.ingestion.run --source wits | tee /tmp/wits_reingest.log
grep -E "n_promoted=0" /tmp/wits_reingest.log
git add -A
git commit -m "ingest: wits pipeline end-to-end (handbook stage 2, prompt 25)"
```

Confirm MFN rates exist for all 9 v0.1 countries, and the re-run is a no-op.

---

## Prompt 26 — Three-tier `TariffResolutionService`

```
Read source_of_truth_docs/data-strategy.md §5.4 (the deterministic resolution algorithm verbatim).
Read source_of_truth_docs/data-strategy.md §5.7 (the gap-honest fallback chain contract).
Read source_of_truth_docs/architecture.md §4.2 (services are where business logic lives; no SQL here — use the repository).
Read source_of_truth_docs/architecture.md §13 (deterministic boundary: this service lives in app/services/deterministic/).

Implement the three-tier tariff resolver.

Work in these files:
- app/services/deterministic/tariff_resolution_service.py (new)
- tests/unit/test_tariff_resolution_service.py (new)

Requirements:
1. `TariffResolutionService` is a plain class with `async def resolve(self, query: TariffQueryParams) -> TariffResolutionResponse`.
2. The algorithm follows Data Strategy §5.4 exactly:
   ```
   fallback_chain = []
   # Tier 1: AfCFTA-deposited
   t1 = repo.get_rate(..., regime='afcfta', tier=1)
   chain.append({tier:1, regime:'afcfta', found: t1 is not None})
   if t1: return build_response(t1, tier=1, chain, implication='preferential_available')

   # Tier 2: Regional RTA
   rta = lookup_applicable_rta(exporter, importer)
   if rta:
     t2 = repo.get_rate(..., regime=regime_for_rta(rta), tier=2)
     chain.append({tier:2, regime:..., found: t2 is not None})
     if t2: return build_response(t2, tier=2, chain, implication='preferential_available', fallback_reason='tier_1_not_deposited')
   else:
     chain.append({tier:2, regime:null, found:false, reason:'no_common_rta'})

   # Tier 3: MFN floor
   t3 = repo.get_mfn_rate(...)
   chain.append({tier:3, regime:'mfn', found: t3 is not None})
   if t3:
     implication = 'afcfta_preference_not_yet_usable' if not t1 else 'preferential_available'
     return build_response(t3, tier=3, chain, implication)

   # No data anywhere
   return build_response(None, tier=None, chain, implication='no_data')
   ```
3. The service writes a `tariff_resolution_log` row for every resolution. `decision_id` is null at this stage (Stage 3 fills it).
4. The service does NOT catch exceptions from the repository — let them propagate. The API route (Prompt 27) translates them.
5. Strict architecture: imports ONLY from `app.core`, `app.repositories.tariffs_repository`, `app.schemas.tariffs`. No LLM imports; no `httpx`; no `random`; no `datetime.now()` — timestamp for the log is passed in by the caller or produced by the repository row default.
6. Tests (≥ 20, covering every pilot corridor):
   - NGA-GHA (ECOWAS) returns tier 2 with a sensible rate.
   - SEN-CIV (WAEMU) returns tier 2 WAEMU (not ECOWAS — the priority rule).
   - KEN-RWA (EAC) returns tier 2 EAC.
   - ZAF-NGA returns tier 3 MFN with `implication='afcfta_preference_not_yet_usable'`.
   - ZAF-KEN: same.
   - A corridor where tier 1 exists (if your WITS pull included any): returns tier 1 with `implication='preferential_available'`.
   - A fabricated corridor where all three tiers miss: returns `implication='no_data'` with a three-entry chain.
7. Every test asserts the `fallback_chain` has the expected shape — never empty, never null.

Do not call this service from any route yet. Prompt 27 does.

When done, summarize:
- the algorithm control flow (the agent may paste a condensed walk of its implementation)
- the 20+ test cases and which corridor each covers
- any quirks: corridors where tier 1 was unexpectedly present or absent
```

**You run:**

```bash
pytest tests/unit/test_tariff_resolution_service.py -v
mypy --strict app/services/deterministic/tariff_resolution_service.py
git add -A
git commit -m "service: three-tier tariff resolver (handbook stage 2, prompt 26)"
```

All 20+ tests must pass. If any corridor assertion is wrong, the data is wrong or the resolver is wrong — diagnose before moving on.

---

## Prompt 27 — Tariffs read-only API endpoint

```
Read source_of_truth_docs/build-plan.md §3 M3 In scope (`GET /api/v1/tariffs?hs6=...&exporter=...&importer=...&year=...`).
Read source_of_truth_docs/data-strategy.md §5.7 (fallback chain in the response contract).

Wire the tariffs endpoint.

Work in these files:
- app/api/v1/tariffs.py (new)
- app/api/router.py (edit)
- tests/integration/test_tariffs_api.py (new)

Requirements:
1. `GET /api/v1/tariffs`:
   - Query params: `hs6` (required, 6 digits), `exporter` (required, ISO-3), `importer` (required, ISO-3), `year` (optional, default current year), `hs_version=HS2017` (default).
   - Auth: Bearer JWT.
   - Returns `ApiResponse[TariffResolutionResponse]` — full resolver output with `fallback_chain` always present.
   - 400 for malformed inputs. 404 for unknown HS6. If the resolver returns `implication='no_data'`, that is still a 200 — this is a data-completeness signal, not an error.
2. The route validates inputs, instantiates `TariffResolutionService` via DI, calls `resolve()`, returns the result.
3. Integration tests cover:
   - All 13 pilot corridors — expected `resolved_tier` and `implication` per Data Strategy §5.6 table.
   - A `year=2028` query for a tier 2 corridor (should still resolve; WITS data covers 2024–2026 only, so this test asserts the service returns `no_data` for a future year unless data exists).
   - A malformed input (`exporter=XX`) → 400.
   - A missing token → 401.
   - ≥ 15 tests total.

Do not surface the `tariff_resolution_log.log_id` in the API. It is an internal audit record.

When done, summarize:
- the route shape
- the 15+ test assertions
```

**You run:**

```bash
pytest tests/integration/test_tariffs_api.py -v
# Live smoke
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/tariffs?hs6=110311&exporter=GHA&importer=NGA&year=2026" | jq '{resolved_tier, implication, chain: .data.fallback_chain}'
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/tariffs?hs6=110311&exporter=ZAF&importer=NGA&year=2026" | jq '{resolved_tier, implication, chain: .data.fallback_chain}'
git add -A
git commit -m "api: tariffs endpoint with fallback chain (handbook stage 2, prompt 27)"
git push
```

The GHA-NGA query must return tier 2. The ZAF-NGA query must return tier 3 with `implication='afcfta_preference_not_yet_usable'` and a three-entry chain. If either is wrong, do not proceed to Prompt 28.

---

## Prompt 28 — Stage 2 exit gate and Stage 3 handoff

```
Read source_of_truth_docs/build-plan.md §3 M3 Exit criteria (all 7 bullets).

Run the Stage 2 exit gate and write the handoff note.

Work in these files:
- docs/handbook.md (edit — append Stage 2 completion summary)
- docs/concepts/tariff-resolution.md (new — the contract doc Stage 3 consumes)

Requirements:
1. `docs/concepts/tariff-resolution.md` documents:
   - The three tiers and their sources.
   - The resolution algorithm with the exact fallback chain shape.
   - The `implication` values and what they mean to a user.
   - The coverage commitments per corridor (reproduce the Data Strategy §5.6 table with actual observed coverage from your ingestion).
   - The "no preference deposited yet" contract (Data Strategy §5.7).
2. Perform every M3 exit check. For each, record the command and the result:
   - [ ] `tariff_rate` contains MFN rates for all 9 v0.1 countries.
   - [ ] `tariff_rate` contains ECOWAS CET rates for all 4 ECOWAS pilot members (NGA, GHA, CIV, SEN).
   - [ ] `tariff_rate` contains EAC CU rates for all 4 EAC pilot members (KEN, TZA, UGA, RWA).
   - [ ] `tariff_rate` contains SACU rates for ZAF.
   - [ ] `GET /api/v1/tariffs?hs6=110311&exporter=GHA&importer=NGA&year=2026` returns tier 2 ECOWAS with full fallback_chain.
   - [ ] `GET /api/v1/tariffs?hs6=110311&exporter=ZAF&importer=NGA&year=2026` returns tier 3 MFN with `implication='afcfta_preference_not_yet_usable'`.
   - [ ] WITS re-ingestion is idempotent.
   - [ ] Resolver unit tests ≥ 20, one per corridor.
   - [ ] 100% of resolver responses include a non-null `fallback_chain`.
   - [ ] **SaaS gap 0.5 verification:** Every `source_registry` row with `status='active'` has non-empty `citation_preferred` and `notes` containing a recognized license type. Run: `select source_id, citation_preferred, notes from source_registry where status='active' and (citation_preferred is null or citation_preferred = '' or notes is null or notes = '');` — must return 0 rows.
   - [ ] **SaaS gap 2.4 verification:** At least one `PipelineReport` from each pipeline (HS2017, Appendix IV, WITS) includes a non-null `corpus_version` timestamp.
3. Produce the Stage 2 completion summary in `docs/handbook.md`:
   - A `## Stage 2 — Complete` header with UTC timestamp.
   - The exit-criteria verification table for M1, M2, M3 combined (copy from earlier M1/M2 sections and append M3).
   - A "Deferred to Stage 3" list of anything that came up but was not in scope.
   - The full frozen contracts list (see below).
4. End the file with the single line: `Next: Stage 3 — Engine & vertical slice (milestones M4, M5). See stage-3 handbook.`
5. Do NOT start Stage 3 work. Do NOT write M4 / M5 prompts. Do NOT implement `ExpressionEvaluator`, `FactNormalizationService`, `RuleResolutionService`, `GeneralOriginRulesService`, `StatusService`, `EligibilityService`, or the boundary import-graph assertions.

Frozen contracts after Stage 2 — do not change without re-running Stage 2:

- All M1 frozen contracts (see Prompt 10).
- `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability`, `evidence_requirement`, `psr_review_queue` schemas.
- `tariff_rate`, `tariff_resolution_log` schemas (including the regime/tier consistency CHECK).
- `staging.appendix_iv_text`, `staging.appendix_iv_decomposed`, `staging.wits_raw` schemas.
- Expression grammar operator and pathway-code enums.
- `expression_json` AST shape.
- `GET /api/v1/rules`, `GET /api/v1/evidence`, `GET /api/v1/tariffs` shapes.
- `TariffResolutionResponse.fallback_chain` shape (always present, always ordered).
- `TariffResolutionResponse.implication` enum values.
- `app.core.countries.lookup_applicable_rta` return codes.
- `FACT_KEYS` registry (Stage 3 will expand — but not rename — keys).
- `FailureCode` enum values (Stage 3 will expand — but not rename).
- Universal ingestion pipeline contract (`IngestionPipeline.run()`, the five `BaseXxx` abstracts).
- `PipelineReport.corpus_version` field (ISO-8601 string; Stage 5 exposes as `X-Corpus-Version` header per SaaS gap 2.4).
- `source_registry.citation_preferred` and `source_registry.notes` as mandatory-for-active-sources fields (SaaS gap 0.5).
- Storage path conventions.

When done, summarize:
- every exit-criterion result (pass/fail)
- the deferred items
- the full frozen contracts list
```

**You run:**

```bash
# Stage 2 exit gate — run these in order:

# 1. HS6 backbone
psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product where hs_version='HS2017';" | grep -E '[5-9][0-9]{3,}|[0-9]{5,}'

# 2. Rule corpus
psql "$DATABASE_DIRECT_URL" -c "select count(*) from psr_rule where rule_type != 'GENERAL';" | grep -E '[3-9][0-9]{2,}|[0-9]{4,}'

# 3. Every HS6 has at least one applicability row (no orphans)
psql "$DATABASE_DIRECT_URL" -c "select count(*) from hs6_product h where not exists (select 1 from hs6_psr_applicability a where a.hs6_id = h.hs6_id);" | grep -E '^\s*0\s*$'

# 4. Evidence requirements by type
psql "$DATABASE_DIRECT_URL" -c "select rule_type, count(*) from evidence_requirement group by rule_type;"

# 5. Tariff coverage: per-country MFN presence
psql "$DATABASE_DIRECT_URL" -c "select importer_country, count(*) from tariff_rate where source_tier=3 and effective_year=2026 group by 1 order by 1;"

# 6. Tariff coverage: per-regime tier-2 presence
psql "$DATABASE_DIRECT_URL" -c "select regime, count(distinct importer_country) from tariff_rate where source_tier=2 group by 1;"

# 7. API smoke — the two headline corridors
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/tariffs?hs6=110311&exporter=GHA&importer=NGA&year=2026" | jq -e '.data.resolved_tier == 2'
curl -sf -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/tariffs?hs6=110311&exporter=ZAF&importer=NGA&year=2026" | jq -e '.data.resolved_tier == 3 and .data.implication == "afcfta_preference_not_yet_usable"'

# 7a. SaaS gap 0.5 — source attribution completeness
psql "$DATABASE_DIRECT_URL" -c "select count(*) from source_registry where status='active' and (citation_preferred is null or citation_preferred = '' or notes is null or notes = '');" | grep -E '^\s*0\s*$'

# 8. CI
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion' | grep -q "success"

# 9. Local tests
pytest -q

# 10. Alembic round-trip
alembic downgrade base && alembic upgrade head

# 11. Secret scan
gitleaks detect --config .gitleaks.toml --redact

# If every check passes:
git add docs/handbook.md docs/concepts/tariff-resolution.md
git commit -m "docs: close handbook stage 2 (data substrate)"
git push
```

If every gate passes, **Stage 2 is complete**. Do not touch `source_registry`, `hs6_product`, `psr_rule`, `tariff_rate`, the ingestion framework, the expression grammar, or the `TariffResolutionService` until Stage 3 is active and those files are inside Stage 3's scope.

---

## 7. Summary of what Stage 2 ships

By the end of Prompt 28, the following are live and reproducible:

- `hs6_product` contains ≥ 5,200 HS2017 rows with full provenance via `source_registry`.
- `psr_rule` contains ≥ 300 promoted Product-Specific Rules from Appendix IV, with at least one parseable `expression_json` pathway each, plus the full Annex 2 General Rules of Origin encoded as data.
- Every HS6 in the backbone has at least one applicability row — direct, inherited, or general fallback.
- `evidence_requirement` covers every rule type with ≥ 3 entries.
- `tariff_rate` contains MFN rates for all 9 v0.1 countries and regional rates for every pilot RTA.
- `TariffResolutionService` resolves every pilot corridor with a structured fallback chain and a human-readable `implication`.
- Four read-only API endpoints are live: `GET /api/v1/sources/{id}`, `GET /api/v1/sources/{id}/file`, `GET /api/v1/hs/{hs6}`, `GET /api/v1/rules?hs6=…`, `GET /api/v1/evidence?rule_type=…`, `GET /api/v1/tariffs?hs6=…&exporter=…&importer=…&year=…`.
- The universal ingestion pipeline — acquire, land, validate, normalize, promote — has three concrete implementations (HS2017, Appendix IV, WITS) that all share one framework and one report shape.
- Staging tables retain every raw row for replay.
- 46 legacy review-queue rows plus any new low-confidence rules are in `psr_review_queue` awaiting human review.
- Hand-audit of 30 random promoted rules has a ≥ 90% pass rate.
- Every active `source_registry` row carries complete attribution metadata: `citation_preferred` (human-readable string) and `notes` (including license type) — satisfying the data foundation for SaaS gap 0.5 (Source Data Attribution Page). Stage 5 renders these at `afcfta.live/sources`.
- Every `PipelineReport` includes a `corpus_version` ISO-8601 timestamp — satisfying the data foundation for SaaS gap 2.4 (Corpus Update Notifications). Stage 5 exposes this as an `X-Corpus-Version` API response header.
- All Stage 2 tables are system data with no `user_id` references — cleanly separated from user-scoped data (Stage 3+) for GDPR erasure purposes per SaaS gap 6.1.
- No table names, column names, or enum values conflict with the future entitlements/metering schema sketched in SaaS gap 1.2–1.4.

No eligibility decision has been evaluated yet. But every piece of data the engine needs — rules, pathways, tariffs, evidence requirements, the general-rules layer — is queryable, provenance-stamped, and immutable-enough to survive replay.

---

## 8. Frozen contracts after Stage 2

These cannot be changed in Stages 3–5 without re-running Stage 2 verification:

| Contract | Shape |
|---|---|
| All Stage 1 frozen contracts | (see `handbook_stage_1_foundation.md` §7) |
| `source_registry` schema | As per Data Strategy §7.2 + Stage 2 index additions |
| `hs6_product` schema | `hs6_id`, `hs_version`, `hs6_code`, `chapter`, `heading`, `subheading`, `description_en`, `description_fr`, `section`, `section_name`, `source_id`, `retrieved_at` |
| `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability` schemas | Per migration 002 |
| `evidence_requirement` schema | Per migration 002 |
| `psr_review_queue` schema | Per migration 002 |
| `tariff_rate`, `tariff_resolution_log` schemas | Per migration 004, including the regime/tier CHECK |
| Staging tables (`staging.hs2017_raw`, `staging.appendix_iv_text`, `staging.appendix_iv_decomposed`, `staging.wits_raw`, `staging.validation_errors`) | Per migrations 001, 002, 004 |
| `app.core.countries` — `V01_COUNTRIES`, `RTA_MEMBERSHIP`, `lookup_applicable_rta` | Per Prompts 1, 21 |
| `app.core.fact_keys.FACT_KEYS` | Stage 3 may add keys, not rename |
| `app.core.failure_codes.FailureCode` | Stage 3 may add codes, not rename |
| Expression grammar operator set and pathway-code set | Per Prompt 11 |
| `expression_json` AST shape | Per `docs/concepts/expression-grammar.md` |
| `IngestionPipeline.run()` contract and `PipelineReport` shape | Per Prompt 5, including `corpus_version` field (SaaS gap 2.4) |
| Five base ingestion abstracts | Per Prompt 5 |
| `source_registry.citation_preferred` and `source_registry.notes` | Mandatory non-empty for active sources (SaaS gap 0.5) |
| Storage path convention | `sources/{source_group}/{source_id}/{retrieved_at_iso}/{filename}` |
| `GET /api/v1/sources/{source_id}` shape | 200 `ApiResponse[SourceOut]`, 404 `SOURCE_NOT_FOUND` |
| `GET /api/v1/sources/{source_id}/file` shape | 200 `ApiResponse[SourceFileResponse]`, 404, 503 |
| `GET /api/v1/hs/{hs6_code}` shape | 200 `ApiResponse[HS6WithProvenance]`, 400, 404 |
| `GET /api/v1/rules?hs6=...` shape | 200 `ApiResponse[RuleLookupResponse]`, 400, 404 |
| `GET /api/v1/evidence?rule_type=...&corridor=...` shape | 200 `ApiResponse[EvidenceLookupResponse]`, 400 |
| `GET /api/v1/tariffs?hs6=...&exporter=...&importer=...&year=...` shape | 200 `ApiResponse[TariffResolutionResponse]` with `fallback_chain` always present, 400 |
| `TariffResolutionResponse.implication` values | `preferential_available` \| `afcfta_preference_not_yet_usable` \| `no_data` |

---

## 9. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-15 | Initial approved draft. Companion to PRD, Data Strategy, Architecture, Build Plan, Stage 1 handbook. Covers M1, M2, M3. |
| v0.2 | 2026-04-16 | Integrated SaaS launch gap analysis (`saas_launch_gap_analysis.md` v0.1). Added: dependency on gap analysis doc; working rules 11–14 (source attribution, schema non-collision, corpus version tracking, system/user data separation); non-goals expanded with deferred SaaS gap items by tier; attribution metadata requirements in Prompts 2, 7, 15, 25; `PipelineReport.corpus_version` field in Prompt 5; exit-gate checks for attribution completeness in Prompts 10, 20, 28; frozen contracts expanded with attribution and corpus-version commitments; summary expanded with SaaS gap deliverables. |

**Previous document in sequence:** `handbook_stage_1_foundation.md` — Stage 1 Foundation (M0).
**Next document in sequence:** Stage 3 — Engine & vertical slice (milestones M4, M5).
