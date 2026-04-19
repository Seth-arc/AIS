# AIS v0.1 Vibecoding Handbook — Stage 5: Broadening, Hardening & Launch

> **Version:** v0.2
> **Status:** Approved for execution
> **Document date:** 2026-04-17
> **Depends on:** `prd.md` v0.1, `data-strategy.md` v0.1, `architecture.md` v0.1, `build-plan.md` v0.1, `handbook_stage_1_foundation.md` v0.1, `handbook_stage_2_data_substrate.md` v0.1, `handbook_stage_3_engine_and_vertical_slice.md` v0.1, `handbook_stage_4_conversation_and_ui.md` v0.1, `saas_launch_gap_analysis.md` v0.1
> **Covers:** Milestones M11 (National scrapers), M12 (Hardening), M13 (Demo readiness), M14 (SaaS readiness — pilot-blocking) from `build-plan.md` §3 and `saas_launch_gap_analysis.md`
> **Output:** All 9 national tariff scrapers ingesting into Tier 1 / Tier 2; WTO TDF cross-check live; Sentry wired for backend + frontend; rate limiting enforced; security pass complete with CSP, CORS, IDOR review, and auth pen-test; observability dashboard rendering data-quality metrics; golden test suite expanded to ≥ 50 cases across all 5 pathways and all 13 corridors; polished landing page at `afcfta.live` with hero, explainer, demo CTA, and pilot interest form; 10-minute demo script rehearsed and recorded; hosting upgraded to always-on paid tier; pilot recruitment list compiled; legal documents (ToS, Privacy Policy, AUP, cookie consent) published; source data attribution page live; incident response plan and monitoring escalation runbook written; in-app feedback mechanism wired; bus factor documentation and secret rotation procedure completed. **v0.1 declared complete. Pilot recruitment begins.**
> **Time estimate:** 21–36 calendar days at solo-founder pace (10–18 days M11, 4–6 days M12, 3–5 days M13, 4–7 days M14)

---

## 0. How to read this stage

This is **Stage 5 of 5** — the final stage of the vibecoding handbook. Every rule from Stages 1, 2, 3 and 4 still applies: you copy each prompt into Claude Code or Cursor, let the agent do the work, then run the commands listed in the `You run` block yourself. Do not skip ahead. Do not reorder.

| Stage | Milestones | Output |
|---|---|---|
| 1. Foundation | M0 | Hello-world end-to-end auth working |
| 2. Data substrate | M1, M2, M3 | HS6 + rules + tariff resolver queryable |
| 3. Engine & vertical slice | M4, M5 | Replayable eligibility decision for one product |
| 4. Conversation & UI | M6–M10 | Chat-style frontend with cards and citations |
| **5. Broadening, hardening & launch** | **M11–M14** | **Pilot-ready afcfta.live with SaaS readiness** |

By the end of Stage 5, the system that Stage 4 delivered to the chat surface is broadened from WITS-only tariff data to multi-source national customs data, hardened with observability, rate limiting, and a full security pass, polished into a demo-ready artifact, and made SaaS-ready with the legal, operational, and continuity foundations required before pilot users touch the product.

Stage 5 is where the system earns its right to be shown to strangers. Everything in Stages 1–4 was built for the builder: the contracts, the replay guarantees, the boundary tests. Stage 5 is built for the user: the data they need is actually there (M11), the system stays up and responds politely under pressure (M12), the first impression is credible (M13), and the legal and operational foundations exist for a real SaaS product (M14). The architectural commitments are unchanged. The deterministic boundary still holds. The engine is untouched. What changes is coverage, resilience, presentation, and commercial readiness.

Stage 5 has a distinctive structure compared to Stages 2–4. M11 (national scrapers) is the longest milestone and is highly parallelizable — each scraper is independent. M12 (hardening) is a rapid sweep across security, observability, and operational readiness. M13 (demo readiness) is mostly non-code work: curating test cases, writing a demo script, polishing the landing page, and rehearsing. M14 (SaaS readiness) is a mix of legal drafting, ops documentation, and lightweight frontend/backend work to close the gap between "the code works" and "this is a product people can safely use." The prompts reflect this: M11 is methodical and repetitive (one scraper per prompt, same pattern each time), M12 is a mix of code and configuration, M13 is a mix of code, copy, and human work, and M14 is a mix of legal documents, ops runbooks, and small code changes.

---

## 0.1 Corpus path normalization

This repository stores source inputs under:

- `source_of_truth_docs/` — PRD, Data Strategy, Architecture, Build Plan
- `derivative_reference_docs/` — `FastAPI_layout.md`, `project-structure.md`, `conversation-design.md`
- `handbook_stages/` — staged vibecoding handbooks
- `saas_gap_analysis/saas_launch_gap_analysis.md` — SaaS gap analysis

Generated build outputs such as `docs/handbook.md`, `docs/concepts/*`, `docs/dev/*`, and demo/runbook artifacts are created during execution and are not assumed to exist in this corpus unless a prior prompt created them.

Implementation paths are canonicalized to the Architecture/AGENTS layout: `app/`, `alembic/`, `tests/`, `scripts/`, `frontend/`, `.env.example`, `Dockerfile`, and `pyproject.toml`. Treat any leftover backend-prefixed reference as the corresponding root-level path.

---

## 1. Non-goals for Stage 5

Stage 5 ships national scrapers, hardening, demo readiness, and SaaS readiness for pilot. It explicitly does **not** ship:

- Any change to the deterministic engine (`app/services/deterministic/*`). The `EligibilityService.evaluate()` contract, the `EligibilityDecision` schema, the `fact_set_hash`/`outcome_hash` algorithms, the append-only triggers on `decisions`, and the replay contract are all frozen by Stage 3 §8. Stage 5 adds test cases that exercise the engine; it does not modify the engine.
- Any change to the expression grammar or the `FACT_KEYS` registry beyond what Stage 2 and Stage 3 froze.
- Any change to the router, composer, or Q&A service contracts frozen by Stage 4 §8.
- Any change to the SSE wire protocol, card payload shapes, or citation shape.
- French-language UI, French-language router prompts, or French composition (post-pilot). The scrapers for DGD CIV and DGD SEN parse French PDFs but the data lands in English-labelled `tariff_rate` rows using the same schema.
- Voice input, real-time multi-user collaboration, or chat thread full-text search (post-v0.1).
- Adjacent decision modules (trade finance readiness, insurance, logistics scoring) — post-v0.1.
- Non-AfCFTA regimes (EU-Africa EPAs, AGOA, GSP) — post-v0.1.
- Corridors beyond the 13 pilot corridors defined in PRD §7.1 (any COMESA, SADC-internal beyond ZAF, North African corridors).
- `case_counterfactual` table or counterfactual scenario logic (post-v0.1).
- Multi-region deployment or Redis-backed rate limiting (post-pilot). The v0.1 rate limiter is in-memory per-process.
- Webhook notifications for partner API consumers (post-pilot).
- Performance optimization beyond reasonable defaults. Stage 5 does not set p99 targets; it sets availability and correctness targets.
- Payment integration, subscription schema, or usage metering (T1 — architecture decisions documented in M14, implementation post-pilot; see §10).
- Data Processing Agreement template (T0 but pre-Persona D; see §10).
- API changelog policy, rate limit docs by tier, sandbox environment, or webhook design (T5 — post-pilot; see §10).
- Session recording or behavioral analytics beyond Umami (T3 — post-pilot; see §10).
- Guided first-run onboarding, user help center, or account management UI (T4 — during or immediately after pilot; see §10).
- Penetration test record (T6 — documented as M12 deliverable, manual founder-conducted test accepted; formal record post-pilot; see §10).
- Recurring backup verification schedule (T7 — one-time drill in M12; recurring schedule post-pilot; see §10).

If the coding agent starts scaffolding any of the above during Stage 5, stop it and redirect to the next prompt.

---

## 2. Primary references

The coding agent should read these before each prompt where they are named. They are the source of truth; nothing in this handbook overrides them.

- `source_of_truth_docs/prd.md` §5 (Core Features), §6 (UX model — gap-honest design), §7 (Corridor scope and coverage expectations), §12 (Design principles), §13 (Success criteria), §14 (Pilot recruitment plan)
- `source_of_truth_docs/data-strategy.md` §5.2.2 (WTO TDF), §5.2.3 (National customs sources — the per-country table), §5.2.5 (Status/policy trackers), §5.4 (Resolution algorithm — the three-tier resolver that scrapers feed into), §5.5 (Validation rules), §9 (Ingestion workflow — the universal five-stage pipeline), §11 (Data quality), §12 (Salvage plan)
- `source_of_truth_docs/architecture.md` §4.1 (repo layout), §11 (security), §12 (secrets), §13 (deterministic boundary), §14 (observability — structured logging, request correlation, error tracking, metrics, audit access), §15 (failure modes and degradation)
- `source_of_truth_docs/build-plan.md` §3 M11, §3 M12, §3 M13 (entrance / in-scope / out-of-scope / exit for all three), §4 (cross-cutting workstreams), §6 (definition of "v0.1 done")
- `docs/ingestion-pipeline.md` (frozen by Stage 2 Prompt 10 — every scraper follows the same five-stage pattern)
- `docs/concepts/tariff-resolution.md` (frozen by Stage 2 Prompt 28 — scrapers feed the resolver, they don't change it)
- `derivative_reference_docs/conversation-design.md` (for M13 demo script alignment with the assistant persona)
- `derivative_reference_docs/project-structure.md` (where `app/services/ingestion/scrapers/` sits in the tree)
- `handbook_stages/handbook_stage_1_foundation.md` §7 (Stage 1 frozen contracts)
- `handbook_stages/handbook_stage_2_data_substrate.md` §8 (Stage 2 frozen contracts — includes `tariff_rate` schema, `TariffResolutionResponse` shape, and ingestion pipeline contract)
- `handbook_stages/handbook_stage_3_engine_and_vertical_slice.md` §8 (Stage 3 frozen contracts — includes `EligibilityDecision`, golden case schema)
- `handbook_stages/handbook_stage_4_conversation_and_ui.md` §8 (Stage 4 frozen contracts — includes SSE event shapes, card payloads, router intent enum, composer system prompt)
- Generated outputs, when present: `docs/dev/setup.md` and `docs/dev/production_runbook.md` (update them in Stage 5, but do not treat either as a prerequisite source input in this corpus)
- `saas_gap_analysis/saas_launch_gap_analysis.md` (SaaS readiness gaps — T0 through T7 tier structure, pilot-blocking items, post-pilot backlog)

If a prompt reads ambiguous against any of these, the prompt is wrong — raise it, do not silently interpret. In particular, if a prompt seems to ask for any change to the deterministic engine, the tariff resolution algorithm, the router, or the composer, it is wrong.

---

## 3. Working rules

The rules from Stages 1, 2, 3, and 4 carry forward unchanged. Five additions specific to broadening, hardening, and launch work:

1. The coding agent creates and edits files. You run all shell commands yourself.
2. After every prompt that changes code, you run the verification commands in the `You run` block before moving to the next prompt.
3. If a prompt changes a public contract (route shape, env var name, migration, response shape), the contract is frozen from the next prompt onward.
4. If the agent proposes additional dependencies beyond what a prompt names, it must justify each one in its summary. Reject speculative additions. Stage 5 adds exactly these backend runtime dependencies: `sentry-sdk` (optional extra), `beautifulsoup4` and `lxml` (scraper HTML parsing), `pdfplumber` (scraper PDF parsing). No others without explicit justification.
5. Every prompt that touches the database requires an Alembic migration. Ad-hoc DDL is never acceptable.
6. Every prompt that adds an env var must also add it to `.env.example` with a safe development default.
7. No secret of any kind is committed. `gitleaks` already runs in CI from Stage 1 Prompt 25.
8. Carried over from Stages 2–4 — the deterministic boundary is *enforced*, not described. The boundary test from Stage 3 still gates every PR. Stage 5 does not touch deterministic services.
9. **New for Stage 5 — Scrapers are isolated.** Each national scraper lives in its own module (`app/services/ingestion/scrapers/{country_code}.py`). One scraper failing does not block another. One scraper being blocked by anti-bot measures does not block the milestone. The `tariff_rate` table's three-tier fallback guarantees that any corridor with WITS data still works even if the national scraper for that corridor fails. When a scraper fails, the fallback is WITS Tier 2/3 — not an error state.
10. **New for Stage 5 — Customs union consolidation.** The EAC CET is uniform across KEN, TZA, UGA, RWA. One successful EAC scraper (KRA recommended as most structured) provides Tier 2 coverage for all EAC corridors. Similarly, the WAEMU TEC is uniform across CIV and SEN. One successful WAEMU scraper provides Tier 2 for both. Scrapers for the other union members are cross-checks, not primary data sources. If only one EAC scraper ships cleanly, that is acceptable.
11. **New for Stage 5 — Hardening does not change behavior.** M12 adds observability, security headers, and rate limits. It does not change any API response shape, any decision outcome, or any UI rendering. The only new user-visible behavior is the `429 Too Many Requests` response and the CSP/CORS headers. Everything else is operator-facing.
12. **New for Stage 5 — Golden cases are additive only.** M13 expands the golden test set from ≥ 10 (frozen in Stage 3) to ≥ 50. New cases are added; existing cases are never modified. The Stage 3 cases are the regression anchor. Any new case that fails indicates a data gap or a test error — not an engine bug.
13. **New for Stage 5 — Non-code work is real work.** M13 includes writing a demo script, recording a video, curating a recruitment list, and polishing copy. These are not afterthoughts. The prompts include explicit deliverables and verification steps for each. Do not skip the human verification steps because they feel less technical.
14. **New for Stage 5 — Legal documents are foundational, not decorative.** M14 adds Terms of Service, Privacy Policy, Acceptable Use Policy, cookie consent, and source attribution. AIS outputs carry legal weight (PRD §5.1: "an officer can defend an AIS-informed decision in an administrative appeal"). Every legal document must be reviewed by a qualified professional before going live. The prompts produce draft documents; the human must arrange legal review before exposing them to users.
15. **New for Stage 5 — Operational readiness precedes user exposure.** M14 adds incident response, monitoring escalation, bus factor documentation, and secret rotation procedures. These are not post-launch improvements — they must be in place before any pilot user relies on the system for a real trade decision. A solo founder with no incident response plan is a solo founder who will handle the first incident by improvising under pressure.

---

## 4. Definition of Done per prompt

A prompt is only complete when all of the following are true:

1. The files named in the prompt exist with the specified content.
2. The commands in the `You run` block complete with exit code 0.
3. The agent's summary at the end of the prompt names every file it created or edited.
4. Any new env vars are documented in `.env.example`.
5. Any new Alembic migration runs cleanly with both `alembic upgrade head` and `alembic downgrade -1`.
6. For prompts that touch ingestion code, `pytest tests/boundaries -v` still passes (scrapers do not import deterministic services).
7. For prompts that add golden cases, `pytest tests/golden -v` still passes.
8. No regression: `pytest -q` still passes and CI is still green on `main`.

---

## 5. Prompt status tracker

Copy this table into your working notes and tick as you go. M11 = Prompts 1–16; M12 = Prompts 17–27; M13 = Prompts 28–38; M14 = Prompts 39–48.

| # | Prompt | Milestone | Status |
|---|---|---|---|
| 1 | National scraper base class + fixture harness | M11 | ☐ |
| 2 | SARS scraper (South Africa — XML) | M11 | ☐ |
| 3 | KRA scraper (Kenya — web/PDF, EAC reference) | M11 | ☐ |
| 4 | TRA scraper (Tanzania — PDF, EAC cross-check) | M11 | ☐ |
| 5 | URA scraper (Uganda — PDF + web, EAC cross-check) | M11 | ☐ |
| 6 | RRA scraper (Rwanda — web lookup, EAC cross-check) | M11 | ☐ |
| 7 | NCS scraper (Nigeria — PDF, hardest) | M11 | ☐ |
| 8 | GRA / ICUMS scraper (Ghana — web lookup) | M11 | ☐ |
| 9 | DGD scraper (Côte d'Ivoire — French PDF, WAEMU reference) | M11 | ☐ |
| 10 | DGD scraper (Senegal — French PDF, WAEMU cross-check) | M11 | ☐ |
| 11 | WTO TDF cross-check ingestion | M11 | ☐ |
| 12 | Source quality dashboard data + admin endpoint | M11 | ☐ |
| 13 | Scraper CI cron jobs | M11 | ☐ |
| 14 | Scraper manual-fix workflow documentation | M11 | ☐ |
| 15 | Salvage report + coverage analysis | M11 | ☐ |
| 16 | M11 exit gate verification | M11 | ☐ |
| 17 | Sentry backend integration | M12 | ☐ |
| 18 | Sentry frontend integration | M12 | ☐ |
| 19 | Rate limiter (in-memory, per-process) | M12 | ☐ |
| 20 | Security audit: authorization + IDOR review | M12 | ☐ |
| 21 | Security audit: SQL injection + input sanitization | M12 | ☐ |
| 22 | CSP + CORS + HTTPS enforcement | M12 | ☐ |
| 23 | Observability: metrics endpoint + admin dashboard | M12 | ☐ |
| 24 | Backup/restore drill + migration rollback drill | M12 | ☐ |
| 25 | Runbook, security doc, observability doc | M12 | ☐ |
| 26 | Daily decision replay cron job | M12 | ☐ |
| 27 | M12 exit gate verification | M12 | ☐ |
| 28 | Golden test set expansion (≥ 50 cases) | M13 | ☐ |
| 29 | Demo script | M13 | ☐ |
| 30 | Landing page: hero + explainer + sample card | M13 | ☐ |
| 31 | Pilot interest form + submissions table | M13 | ☐ |
| 32 | Demo data seeding + starter questions refresh | M13 | ☐ |
| 33 | Hosting upgrade (always-on paid tier) | M13 | ☐ |
| 34 | Final visual polish pass | M13 | ☐ |
| 35 | Copy review + error message review | M13 | ☐ |
| 36 | Recruitment materials (PDF brief + outreach list) | M13 | ☐ |
| 37 | Demo recording + landing page embed | M13 | ☐ |
| 38 | M13 exit gate + v0.1 completion declaration | M13 | ☐ |
| 39 | Terms of Service + Acceptable Use Policy | M14 | ☐ |
| 40 | Privacy Policy + cookie consent component | M14 | ☐ |
| 41 | Source data attribution page | M14 | ☐ |
| 42 | In-app feedback mechanism | M14 | ☐ |
| 43 | Incident response plan | M14 | ☐ |
| 44 | SLA definition + monitoring escalation runbook | M14 | ☐ |
| 45 | Corpus update notification design | M14 | ☐ |
| 46 | Bus factor documentation + secret rotation procedure | M14 | ☐ |
| 47 | GDPR data subject request workflow + admin tooling | M14 | ☐ |
| 48 | M14 exit gate + SaaS readiness declaration | M14 | ☐ |

---

## 6. Prompts

### Milestone M11 — National scrapers (data broadening)

**Entrance criteria (verify before starting Prompt 1):**
- M3 exit criteria met (tariff schema and resolver in place — verified in Stage 2).
- M10 exit criteria met (chat UI live — verified in Stage 4).
- M11 can start any time after M3; it ran in parallel with M9–M10 if you chose to. If it did not, it starts now.
- The `tariff_rate` table has WITS data for all pilot corridors.
- `TariffResolutionService.resolve()` works end-to-end for all 13 corridors.

---

#### Prompt 1 — National scraper base class + fixture harness

```
Read docs/ingestion-pipeline.md (the five-stage pattern and the base abstracts).
Read source_of_truth_docs/data-strategy.md §5.2.3 (the per-country national customs sources table).
Read source_of_truth_docs/data-strategy.md §9 (universal ingestion workflow).
Read derivative_reference_docs/project-structure.md (where app/services/ingestion/scrapers/ goes).
Read source_of_truth_docs/build-plan.md §3 M11 (in-scope, exit criteria).

Create the base scraper class and fixture harness that all 9 national scrapers
will extend. This prompt produces no scraper — only the shared infrastructure.

Work in these files:
- app/services/ingestion/scrapers/__init__.py (new)
- app/services/ingestion/scrapers/base.py (new)
- tests/unit/scrapers/__init__.py (new)
- tests/unit/scrapers/conftest.py (new)
- tests/unit/scrapers/test_base_scraper.py (new)
- tests/fixtures/scraper_samples/ (new directory)

Requirements:
1. `base.py` defines `NationalTariffScraper(IngestionPipeline)`:
   - Inherits from the universal `IngestionPipeline` base (Stage 2 Prompt 5).
   - Adds scraper-specific attributes: `country_code: str` (ISO-3), `authority_name: str`,
     `source_url: str`, `source_format: str` (one of 'xml', 'html', 'pdf', 'web_api'),
     `customs_union: str | None` (e.g. 'ecowas', 'eac', 'waemu', 'sacu', or None),
     `build_difficulty: str` (metadata from data-strategy §5.2.3).
   - The `acquire()` stage returns a `RawAcquisitionResult` containing the raw bytes,
     MIME type, retrieval timestamp, HTTP status, and any anti-bot detection signal.
     If the site returns a CAPTCHA or 403, `acquire()` returns a structured failure
     (not an exception) and the pipeline logs it and halts gracefully.
   - The `land()` stage stores the raw response in `sources/national/{country_code}/{date}/`
     and inserts into `staging.national_{country_code}_raw`.
   - The `validate()` stage checks: HS6 format against `hs6_product`, rate range [0, 1000],
     year sanity, country code consistency, no duplicate HS6 within a single pull.
   - The `normalize()` stage maps source-specific columns to the `tariff_rate` shape with
     `source_tier` set per the country's role (Tier 1 for AfCFTA-deposited rates,
     Tier 2 for regional regime rates).
   - The `promote()` stage upserts into `tariff_rate` using the standard ingestion promotion
     pattern: checksum-match skips re-insert, new rows get new `tariff_rate_id`.
   - Includes `respect_robots_txt()` helper and `rate_limit_delay_seconds` (default 2.0).
   - Anti-bot detection: if the response body is HTML and contains common CAPTCHA markers
     ('captcha', 'cf-challenge', 'verify you are human'), the scraper reports failure
     with `blocked_reason='anti_bot'` and does not attempt retry.
2. `conftest.py` provides:
   - `sample_html(country_code: str, filename: str) -> str` — reads from
     `tests/fixtures/scraper_samples/{country_code}/{filename}`.
   - `sample_pdf(country_code: str, filename: str) -> bytes` — same pattern for PDFs.
   - `mock_tariff_rate_repo()` — a mock repository that captures promoted rows.
   - `mock_source_registry()` — a mock that returns a valid source_id on register.
   - `mock_hs6_lookup()` — returns True for any HS6 in `hs6_product`.
3. `test_base_scraper.py` tests:
   - That a subclass must implement `acquire`, `parse_raw`, `map_to_tariff_rate`.
   - That `respect_robots_txt()` returns True for a permissive robots.txt fixture.
   - That anti-bot detection correctly classifies a CAPTCHA page as blocked.
   - That `rate_limit_delay_seconds` is respected (mock time).
   - That `promote()` is a no-op when checksums match.
4. Create `tests/fixtures/scraper_samples/` directory with a `README.md` explaining
   that each country subdirectory will contain fixture HTML/PDF files for unit tests.
   These fixtures are small excerpts (10–20 rows) of real page structures, not full
   production downloads. They are committed to the repo for test determinism.
5. Alembic migration: create `staging.national_{template}_raw` staging table pattern.
   This is a template — each country scraper prompt will create its own staging table
   following this pattern. For now, document the pattern in the migration and create
   `staging.national_scraper_log` to track per-scraper run history (scraper_name,
   started_at, completed_at, status, rows_acquired, rows_promoted, error_message).

When done, summarize:
- the base class API surface (methods subclasses must implement)
- the fixture harness helpers
- the staging table pattern
```

**You run:**

```bash
pytest tests/unit/scrapers -v
pytest tests/boundaries -v
alembic upgrade head
alembic downgrade -1
alembic upgrade head
pytest -q
git add -A
git commit -m "feat(m11): national scraper base class and fixture harness (handbook stage 5, prompt 1)"
git push
```

---

#### Prompt 2 — SARS scraper (South Africa — XML)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (SARS row: XML + PDF, medium difficulty, SACU CET).
Read app/services/ingestion/scrapers/base.py (the base class from Prompt 1).
Read docs/concepts/tariff-resolution.md §3 (how tariff_rate.source_tier and regime interact).

Build the SARS scraper. South Africa is the easiest source — XML-structured,
publicly accessible. Start here to validate the scraper pattern before tackling
harder sources.

Work in these files:
- app/services/ingestion/scrapers/zaf.py (new)
- tests/unit/scrapers/test_zaf_scraper.py (new)
- tests/fixtures/scraper_samples/zaf/ (new directory with fixture files)
- app/services/ingestion/scrapers/__init__.py (register)

Requirements:
1. `zaf.py` implements `SARSScraper(NationalTariffScraper)`:
   - `country_code = 'ZAF'`, `authority_name = 'SARS'`, `customs_union = 'sacu'`.
   - `source_url = 'https://www.sars.gov.za/customs-and-excise/tariff/'`.
   - `source_format = 'xml'`.
   - `acquire()`: fetches the Schedule 1 XML feed. If SARS publishes both XML and PDF,
     prefer XML. If no XML is available at the documented URL, fall back to PDF parsing
     and note the deviation in the scraper log. Use `httpx` with a 30-second timeout
     and a polite `User-Agent` string identifying the scraper.
   - `parse_raw(raw: bytes) -> list[RawTariffRow]`: parses the XML structure. Each row
     maps to `RawTariffRow(hs6_code, rate_percent, rate_type, effective_year, regime, raw_description)`.
     Handle SACU-specific fields: the CET rate is the baseline; any AfCFTA-deposited
     schedule overlay is a separate row with `regime='afcfta'` and `source_tier=1`.
     Regional rates use `regime='sacu'` and `source_tier=2`.
   - `map_to_tariff_rate(row: RawTariffRow) -> TariffRateInsert`: maps to the production
     schema. `source_id` comes from the `source_registry` entry created at landing.
   - Validates against the base-class validation rules. Additional ZAF-specific rule:
     SACU rates must be consistent across ZAF (and would be identical for BW, LS, NA, SZ
     if those countries were in scope — note this for future expansion).
2. Fixture files in `tests/fixtures/scraper_samples/zaf/`:
   - `schedule_1_sample.xml` — 15 rows of realistic SARS XML structure covering
     3 HS chapters, with correct SACU CET rates.
   - `captcha_page.html` — a minimal CAPTCHA page to test anti-bot detection.
3. `test_zaf_scraper.py` with ≥ 5 tests:
   - `test_parse_xml_happy_path` — 15 rows parse correctly from fixture.
   - `test_parse_xml_missing_rate` — rows with missing rate fields are logged as
     validation errors, not crashes.
   - `test_anti_bot_detection` — CAPTCHA fixture triggers graceful failure.
   - `test_normalize_maps_to_tariff_rate` — one parsed row normalizes to correct
     `tariff_rate` shape with `source_tier=2`, `regime='sacu'`.
   - `test_promote_idempotent` — promoting the same data twice produces no duplicates.
4. Alembic migration: create `staging.national_zaf_raw` table following the pattern.

When done, summarize:
- the XML parsing approach
- the rate/regime classification logic
- the test results (5/5)
```

**You run:**

```bash
pytest tests/unit/scrapers/test_zaf_scraper.py -v
pytest tests/boundaries -v
alembic upgrade head
pytest -q
git add -A
git commit -m "feat(m11): SARS scraper for South Africa (handbook stage 5, prompt 2)"
git push
```

---

#### Prompt 3 — KRA scraper (Kenya — web/PDF, EAC reference)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (KRA row: web search + PDF, medium difficulty, EAC CET).
Read app/services/ingestion/scrapers/base.py.
Read app/services/ingestion/scrapers/zaf.py (the pattern from Prompt 2).

Build the KRA scraper. Kenya is the EAC reference scraper — because the EAC
customs union has a uniform CET, one successful EAC scraper provides Tier 2
coverage for all 5 EAC corridors (KEN-RWA, TZA-RWA, UGA-RWA, TZA-KEN, TZA-UGA).

Work in these files:
- app/services/ingestion/scrapers/ken.py (new)
- tests/unit/scrapers/test_ken_scraper.py (new)
- tests/fixtures/scraper_samples/ken/ (new directory with fixture files)

Requirements:
1. `ken.py` implements `KRAScraper(NationalTariffScraper)`:
   - `country_code = 'KEN'`, `authority_name = 'KRA'`, `customs_union = 'eac'`.
   - `source_url = 'https://www.kra.go.ke/business/customs/customs-tariff'`.
   - `source_format = 'html'` (primary), with PDF fallback.
   - `acquire()`: first attempts to scrape the structured web search page. If the web
     page returns unstructured or paginated results, falls back to downloading the
     EAC CET PDF linked from the page. Respects robots.txt. Rate-limits at 2 seconds
     between page fetches.
   - `parse_raw()`: if HTML, uses BeautifulSoup to extract the tariff table rows.
     If PDF, uses pdfplumber to extract tabular data. Each row maps to `RawTariffRow`.
   - EAC CET rates get `regime='eac_cu'`, `source_tier=2`. The EAC CET is uniform
     for all EAC members, so one successful pull covers KEN, TZA, UGA, RWA.
   - After promote, the scraper optionally generates cross-check rows for the other
     EAC members (TZA, UGA, RWA) by duplicating the promoted rows with the same
     `regime='eac_cu'` and flagging `cross_check_source_country='KEN'` in the
     raw_record metadata. These are not authoritative — they are convenience rows
     that later per-country scrapers (Prompts 4–6) can verify and upgrade.
2. Fixture files:
   - `tariff_search_results.html` — 15 rows of realistic KRA web structure.
   - `eac_cet_sample.pdf` — a 2-page PDF excerpt with 20 rows.
3. ≥ 5 tests:
   - HTML happy path, PDF fallback, anti-bot detection, normalize, idempotent promote.
4. Alembic migration: `staging.national_ken_raw`.

When done, summarize:
- HTML vs PDF parsing strategy
- EAC cross-check row generation logic
- test results
```

**You run:**

```bash
pytest tests/unit/scrapers/test_ken_scraper.py -v
pytest tests/boundaries -v
alembic upgrade head
pytest -q
git add -A
git commit -m "feat(m11): KRA scraper for Kenya / EAC CET reference (handbook stage 5, prompt 3)"
git push
```

---

#### Prompt 4 — TRA scraper (Tanzania — PDF, EAC cross-check)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (TRA row: PDF, medium difficulty, EAC CET).
Read app/services/ingestion/scrapers/ken.py (the EAC reference pattern).

Build the TRA scraper. Tanzania is an EAC cross-check — the KRA scraper already
provides Tier 2 EAC CET coverage. This scraper validates and may upgrade those
cross-check rows.

Work in these files:
- app/services/ingestion/scrapers/tza.py (new)
- tests/unit/scrapers/test_tza_scraper.py (new)
- tests/fixtures/scraper_samples/tza/ (new directory)

Requirements:
1. `tza.py` implements `TRAScraper(NationalTariffScraper)`:
   - `country_code = 'TZA'`, `authority_name = 'TRA'`, `customs_union = 'eac'`.
   - `source_format = 'pdf'`.
   - PDF-only parsing via pdfplumber.
   - On promote, if a KRA cross-check row exists for the same HS6 and the rates agree,
     the TRA row upgrades the `cross_check_verified=True` flag on the existing row's
     raw_record metadata. If rates disagree by > 2%, a `source_quality_log` entry is
     written noting the discrepancy.
2. Fixture: `tza_tariff_sample.pdf` (10 rows).
3. ≥ 5 tests: parse happy path, malformed PDF row handling, EAC rate cross-check
   agreement, EAC rate cross-check disagreement (> 2% delta -> quality log), idempotent.
4. Alembic migration: `staging.national_tza_raw`.

When done, summarize:
- PDF parsing approach
- cross-check verification logic
- test results
```

**You run:**

```bash
pytest tests/unit/scrapers/test_tza_scraper.py -v
pytest -q
git add -A
git commit -m "feat(m11): TRA scraper for Tanzania / EAC cross-check (handbook stage 5, prompt 4)"
git push
```

---

#### Prompt 5 — URA scraper (Uganda — PDF + web, EAC cross-check)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (URA row: PDF + web lookup, medium difficulty, EAC CET).
Read app/services/ingestion/scrapers/tza.py (the EAC cross-check pattern).

Build the URA scraper. Same cross-check pattern as TRA.

Work in these files:
- app/services/ingestion/scrapers/uga.py (new)
- tests/unit/scrapers/test_uga_scraper.py (new)
- tests/fixtures/scraper_samples/uga/ (new directory)

Requirements:
1. `uga.py` implements `URAScraper(NationalTariffScraper)`:
   - `country_code = 'UGA'`, `authority_name = 'URA'`, `customs_union = 'eac'`.
   - `source_format = 'pdf'` primary, with web lookup fallback.
   - Same EAC cross-check pattern as TRA scraper.
2. Fixture: `uga_tariff_sample.pdf` (10 rows).
3. ≥ 5 tests.
4. Alembic migration: `staging.national_uga_raw`.

When done, summarize: parsing approach, cross-check results, test results.
```

**You run:**

```bash
pytest tests/unit/scrapers/test_uga_scraper.py -v
pytest -q
git add -A
git commit -m "feat(m11): URA scraper for Uganda / EAC cross-check (handbook stage 5, prompt 5)"
git push
```

---

#### Prompt 6 — RRA scraper (Rwanda — web lookup, EAC cross-check)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (RRA row: web tariff lookup, medium difficulty, EAC CET).

Build the RRA scraper. Final EAC cross-check.

Work in these files:
- app/services/ingestion/scrapers/rwa.py (new)
- tests/unit/scrapers/test_rwa_scraper.py (new)
- tests/fixtures/scraper_samples/rwa/ (new directory)

Requirements:
1. `rwa.py` implements `RRAScraper(NationalTariffScraper)`:
   - `country_code = 'RWA'`, `authority_name = 'RRA'`, `customs_union = 'eac'`.
   - `source_format = 'html'` (web tariff lookup).
   - Tactful crawling: per-line lookup with 2s delay. Batch queries into groups
     of 50 HS6 codes (prioritizing pilot chapters) to avoid excessive requests.
   - Same EAC cross-check pattern.
2. Fixture: `rra_tariff_lookup.html` (10 rows of web lookup result).
3. ≥ 5 tests.
4. Alembic migration: `staging.national_rwa_raw`.

When done, summarize: web lookup crawling strategy, cross-check results, test results.
```

**You run:**

```bash
pytest tests/unit/scrapers/test_rwa_scraper.py -v
pytest -q
git add -A
git commit -m "feat(m11): RRA scraper for Rwanda / EAC cross-check (handbook stage 5, prompt 6)"
git push
```

---

#### Prompt 7 — NCS scraper (Nigeria — PDF, hardest)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (NCS row: PDF annual CET, hard difficulty, ECOWAS CET).
Read app/services/ingestion/scrapers/base.py.

Build the NCS scraper. Nigeria is the hardest source — PDFs are inconsistent
year-to-year, table structures vary between publications, and the CET is published
alongside national exceptions. Budget extra time for this one.

Work in these files:
- app/services/ingestion/scrapers/nga.py (new)
- tests/unit/scrapers/test_nga_scraper.py (new)
- tests/fixtures/scraper_samples/nga/ (new directory)

Requirements:
1. `nga.py` implements `NCSScraper(NationalTariffScraper)`:
   - `country_code = 'NGA'`, `authority_name = 'NCS'`, `customs_union = 'ecowas'`.
   - `source_url = 'https://customs.gov.ng/?page_id=3'`.
   - `source_format = 'pdf'`.
   - `acquire()`: fetches the CET PDF from the customs.gov.ng portal. If the direct
     download URL has changed (common for NCS), the scraper first fetches the
     tariff landing page, extracts PDF links via BeautifulSoup, and downloads the
     most recent CET publication. If no PDF is found, logs the failure and halts.
   - `parse_raw()`: uses pdfplumber with multiple table-detection strategies:
     - Strategy 1: `extract_tables()` with default settings.
     - Strategy 2: if Strategy 1 yields < 100 rows, try `extract_tables()` with
       custom `table_settings` (wider word tolerance, adjusted row detection).
     - Strategy 3: if both fail, fall back to `extract_text()` and regex parsing
       of the line-delimited tariff structure.
     - The parser must handle: multi-line descriptions, merged cells, header rows
       that repeat on each page, footnote rows.
   - ECOWAS CET rates get `regime='ecowas_cet'`, `source_tier=2`. National exceptions
     (Nigeria-specific surcharges or levies) are recorded in `raw_record` metadata
     but do not override the CET rate in `tariff_rate`.
   - Validation: cross-check at least 20 random rows against WITS ECOWAS CET data.
     Discrepancies > 5% are logged in `source_quality_log`.
2. Fixtures:
   - `ncs_cet_sample.pdf` — a 3-page excerpt with 20 rows including edge cases
     (multi-line description, footnote row, repeated header).
   - `ncs_portal_page.html` — the tariff landing page with PDF download links.
3. ≥ 7 tests (extra for the hardest scraper):
   - Strategy 1 happy path, Strategy 2 fallback, Strategy 3 regex fallback,
     multi-line description handling, repeated header skipping,
     ECOWAS CET regime mapping, idempotent promote.
4. Alembic migration: `staging.national_nga_raw`.

When done, summarize:
- which parsing strategy worked on the fixture
- the ECOWAS CET mapping logic
- the edge cases handled
- test results
```

**You run:**

```bash
pytest tests/unit/scrapers/test_nga_scraper.py -v
pytest -q
git add -A
git commit -m "feat(m11): NCS scraper for Nigeria / ECOWAS CET (handbook stage 5, prompt 7)"
git push
```

---

#### Prompt 8 — GRA / ICUMS scraper (Ghana — web lookup)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (GRA / ICUMS row: web tariff lookup, medium difficulty).

Build the GRA scraper.

Work in these files:
- app/services/ingestion/scrapers/gha.py (new)
- tests/unit/scrapers/test_gha_scraper.py (new)
- tests/fixtures/scraper_samples/gha/ (new directory)

Requirements:
1. `gha.py` implements `GRAScraper(NationalTariffScraper)`:
   - `country_code = 'GHA'`, `authority_name = 'GRA / ICUMS'`, `customs_union = 'ecowas'`.
   - `source_url = 'https://icums.gra.gov.gh'`.
   - `source_format = 'html'` (per-line web lookup).
   - Tactful crawling: 2s delay between lookups. Prioritize pilot HS chapters.
     Batch in groups of 50. If rate-limited or blocked, stop and log.
   - ECOWAS CET rates -> `regime='ecowas_cet'`, `source_tier=2`.
   - Cross-check promoted rows against NCS ECOWAS CET data. Discrepancies logged.
2. Fixture: `icums_lookup_result.html` (10 rows).
3. ≥ 5 tests.
4. Alembic migration: `staging.national_gha_raw`.

When done, summarize: web lookup strategy, ECOWAS cross-check approach, test results.
```

**You run:**

```bash
pytest tests/unit/scrapers/test_gha_scraper.py -v
pytest -q
git add -A
git commit -m "feat(m11): GRA/ICUMS scraper for Ghana / ECOWAS CET (handbook stage 5, prompt 8)"
git push
```

---

#### Prompt 9 — DGD scraper (Côte d'Ivoire — French PDF, WAEMU reference)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (DGD CIV row: French PDF, medium-hard, WAEMU TEC).

Build the Côte d'Ivoire DGD scraper. This is the WAEMU reference scraper —
the TEC UEMOA is uniform across CIV and SEN, so one successful pull provides
Tier 2 for both WAEMU corridors.

Work in these files:
- app/services/ingestion/scrapers/civ.py (new)
- tests/unit/scrapers/test_civ_scraper.py (new)
- tests/fixtures/scraper_samples/civ/ (new directory)

Requirements:
1. `civ.py` implements `DGDCIVScraper(NationalTariffScraper)`:
   - `country_code = 'CIV'`, `authority_name = 'DGD'`, `customs_union = 'waemu'`.
   - `source_url = 'https://www.douanes.ci/'`.
   - `source_format = 'pdf'`.
   - PDF is in French. The parser handles French numeric formatting (comma as decimal
     separator -> normalize to period), French column headers (e.g. "Code SH",
     "Droits de douane", "Description"), and accented characters.
   - WAEMU TEC rates -> `regime='waemu'`, `source_tier=2`.
   - After promote, generate cross-check rows for SEN (same pattern as KRA for EAC).
2. Fixture: `tec_uemoa_sample.pdf` (15 rows, French, with comma decimals).
3. ≥ 5 tests including French numeric parsing and accent handling.
4. Alembic migration: `staging.national_civ_raw`.

When done, summarize: French PDF parsing approach, WAEMU cross-check generation, test results.
```

**You run:**

```bash
pytest tests/unit/scrapers/test_civ_scraper.py -v
pytest -q
git add -A
git commit -m "feat(m11): DGD scraper for Côte d'Ivoire / WAEMU TEC reference (handbook stage 5, prompt 9)"
git push
```

---

#### Prompt 10 — DGD scraper (Senegal — French PDF, WAEMU cross-check)

```
Read source_of_truth_docs/data-strategy.md §5.2.3 (DGD SEN row: French PDF, medium-hard, WAEMU TEC).
Read app/services/ingestion/scrapers/civ.py (the WAEMU reference pattern).

Build the Senegal DGD scraper. WAEMU cross-check against CIV data.

Work in these files:
- app/services/ingestion/scrapers/sen.py (new)
- tests/unit/scrapers/test_sen_scraper.py (new)
- tests/fixtures/scraper_samples/sen/ (new directory)

Requirements:
1. `sen.py` implements `DGDSENScraper(NationalTariffScraper)`:
   - `country_code = 'SEN'`, `authority_name = 'DGD'`, `customs_union = 'waemu'`.
   - Same French PDF parsing as CIV scraper.
   - On promote, cross-check against CIV WAEMU TEC rows. Discrepancies -> quality log.
2. Fixture: `tec_uemoa_sen_sample.pdf` (10 rows, French).
3. ≥ 5 tests.
4. Alembic migration: `staging.national_sen_raw`.

When done, summarize: cross-check results, test results.
```

**You run:**

```bash
pytest tests/unit/scrapers/test_sen_scraper.py -v
pytest -q
git add -A
git commit -m "feat(m11): DGD scraper for Senegal / WAEMU cross-check (handbook stage 5, prompt 10)"
git push
```

---

#### Prompt 11 — WTO TDF cross-check ingestion

```
Read source_of_truth_docs/data-strategy.md §5.2.2 (WTO TDF: quarterly CSV/Excel, MFN cross-check).
Read source_of_truth_docs/build-plan.md §3 M11 (WTO TDF is in-scope for M11).

Build the WTO TDF ingestion. This is not a national scraper — it is a cross-check
for Tier 3 MFN rates already in the system from WITS.

Work in these files:
- app/services/ingestion/wto_tdf.py (new)
- tests/unit/test_wto_tdf.py (new)
- tests/fixtures/scraper_samples/wto/ (new directory)

Requirements:
1. `wto_tdf.py` implements `WTOTDFIngestion(IngestionPipeline)`:
   - Not a scraper — it processes bulk CSV/Excel downloads from WTO Tariff
     Download Facility (http://tariffdata.wto.org).
   - `acquire()`: reads from a local file path (the human downloads the CSV
     manually from WTO TDF's free registration portal and places it at
     `data/sources/wto_tdf/{date}/wto_mfn_applied.csv`). This is intentional —
     WTO TDF requires login, so we don't automate the download.
   - `validate()`: HS6 format, rate sanity, country code against pilot set.
   - The cross-check compares each WTO TDF MFN rate against the corresponding
     WITS MFN rate in `tariff_rate`. Deltas above 2% are logged as
     `source_quality_log` rows with `check_type='wto_wits_mfn_divergence'`.
   - Generates a cross-check summary report: `data/reports/wto_tdf_cross_check_{date}.json`
     with total rows compared, agreement count, disagreement count, disagreement rows.
   - Does NOT promote into `tariff_rate` — the WTO data is a check, not a source.
2. Fixture: `wto_mfn_sample.csv` (30 rows spanning 3 pilot countries).
3. ≥ 5 tests: happy path cross-check, delta detection, report generation,
   non-pilot-country rows skipped, validation rejects malformed HS6.

When done, summarize: manual acquire workflow, cross-check logic, test results.
```

**You run:**

```bash
pytest tests/unit/test_wto_tdf.py -v
pytest -q
git add -A
git commit -m "feat(m11): WTO TDF cross-check ingestion (handbook stage 5, prompt 11)"
git push
```

---

#### Prompt 12 — Source quality dashboard data + admin endpoint

```
Read source_of_truth_docs/architecture.md §14.4 (metrics: admin data-quality dashboard).
Read source_of_truth_docs/build-plan.md §3 M11 (source quality dashboard data is in-scope).

Create the source quality data layer and a read-only admin endpoint.

Work in these files:
- app/db/models/source_quality_log.py (new or extend)
- app/repositories/source_quality_repo.py (new)
- app/api/v1/admin/data_quality.py (new)
- app/schemas/admin.py (new or extend)
- tests/unit/test_source_quality.py (new)

Requirements:
1. Alembic migration: create `source_quality_log` if it does not already exist.
   Columns: `id`, `check_type` (enum: 'wto_wits_mfn_divergence', 'eac_internal_divergence',
   'waemu_internal_divergence', 'ecowas_internal_divergence', 'scraper_validation_failure'),
   `source_a` (source_id), `source_b` (source_id, nullable), `hs6_code`, `country_code`,
   `value_a`, `value_b`, `delta_percent`, `severity` (enum: 'info', 'warning', 'critical'),
   `details` (JSONB), `created_at`.
2. `SourceQualityRepository` with methods:
   - `log_quality_event(...)` — inserts a row.
   - `get_summary(date_from, date_to)` — returns aggregate counts by check_type x severity.
   - `get_scraper_status()` — returns latest run per scraper from `staging.national_scraper_log`.
3. `GET /api/v1/admin/data-quality` (admin-auth required):
   - Returns `{ scraper_status: [...], quality_summary: {...}, coverage: {...} }`.
   - `coverage` includes per-pilot-country tariff_rate row counts and per-corridor
     best available tier.
4. ≥ 5 tests for the repository and the endpoint.

When done, summarize: quality log schema, admin endpoint shape, test results.
```

**You run:**

```bash
pytest tests/unit/test_source_quality.py -v
alembic upgrade head
pytest -q
git add -A
git commit -m "feat(m11): source quality dashboard data + admin endpoint (handbook stage 5, prompt 12)"
git push
```

---

#### Prompt 13 — Scraper CI cron jobs

```
Read source_of_truth_docs/build-plan.md §3 M11 (each scraper has its own GitHub Actions cron job, quarterly).

Create the CI cron workflows for all 9 scrapers + the WTO TDF cross-check.

Work in these files:
- .github/workflows/scraper-zaf.yml (new)
- .github/workflows/scraper-ken.yml (new)
- .github/workflows/scraper-tza.yml (new)
- .github/workflows/scraper-uga.yml (new)
- .github/workflows/scraper-rwa.yml (new)
- .github/workflows/scraper-nga.yml (new)
- .github/workflows/scraper-gha.yml (new)
- .github/workflows/scraper-civ.yml (new)
- .github/workflows/scraper-sen.yml (new)
- .github/workflows/scraper-wto-tdf-check.yml (new)
- .github/workflows/_scraper-base.yml (new — reusable workflow)

Requirements:
1. Each workflow triggers on `schedule` (quarterly: `0 6 1 */3 *`) and `workflow_dispatch`.
2. A shared reusable workflow `_scraper-base.yml` handles setup/run/report.
3. On failure: open a GitHub Issue with error details.
4. WTO TDF is `workflow_dispatch` only (manual trigger, manual download).
5. Document in `docs/dev/scrapers.md`.

When done, summarize: reusable workflow structure, cron schedule, failure notification.
```

**You run:**

```bash
cd .github/workflows
for f in scraper-*.yml _scraper-base.yml; do
  echo "Checking $f..."
  python -c "import yaml; yaml.safe_load(open('$f'))" && echo "  OK" || echo "  FAIL"
done
cd ../..
git add -A
git commit -m "ci(m11): scraper cron workflows (handbook stage 5, prompt 13)"
git push
```

---

#### Prompt 14 — Scraper manual-fix workflow documentation

```
Read source_of_truth_docs/build-plan.md §3 M11 (manual-fix workflow for v0.1).

Document the manual-fix workflow for when a scraper breaks.

Work in these files:
- docs/dev/scrapers.md (extend from Prompt 13)
- docs/dev/scraper-fix-playbook.md (new)

Requirements:
1. Step-by-step playbook: identify break -> download source -> diff -> fix parser ->
   add fixture -> test -> redeploy.
2. Decision tree (ASCII art) for the operator.
3. Graceful degradation rule: broken scraper -> accept WITS Tier 2/3 -> mark degraded.
4. Operator-focused language. Direct and procedural.

When done, summarize: playbook structure, graceful degradation path.
```

**You run:**

```bash
git add docs/dev/scrapers.md docs/dev/scraper-fix-playbook.md
git commit -m "docs(m11): scraper manual-fix playbook (handbook stage 5, prompt 14)"
git push
```

---

#### Prompt 15 — Salvage report + coverage analysis

```
Read source_of_truth_docs/build-plan.md §3 M11 exit criteria (salvage report, row counts, Tier 1 coverage).

Generate the salvage report and coverage analysis after all scrapers have run.

Work in these files:
- scripts/scraper_coverage_report.py (new)
- docs/data-quality/m11-coverage-report.md (new — generated by the script)

Requirements:
1. `scraper_coverage_report.py` queries production DB and produces a Markdown report:
   - Per-scraper status table.
   - Per-country coverage table (total rows, tier breakdown).
   - Per-corridor coverage table (best tier, HS6 coverage percent).
   - Quality cross-check summary.
   - "Tier 1 corridors" list.
2. Point-in-time snapshot. The human runs it after M11 scraper runs.
3. Include `--compare-wits` flag for national-vs-WITS agreement rate.

When done, summarize: report sections, how to run it.
```

**You run:**

```bash
python scripts/scraper_coverage_report.py | tee ../docs/data-quality/m11-coverage-report.md
git add -A
git commit -m "feat(m11): scraper coverage report (handbook stage 5, prompt 15)"
git push
```

---

#### Prompt 16 — M11 exit gate verification

```
Read source_of_truth_docs/build-plan.md §3 M11 exit criteria (all 6 bullets).

Verify M11 exit criteria and write the exit note.

Work in these files:
- docs/handbook.md (edit — append M11 exit section)

Requirements:
1. Verify each M11 exit criterion:
   - [ ] All 9 national scrapers complete at least one successful production run.
   - [ ] `tariff_rate` contains >= 1,000 HS6 lines per pilot importer country.
   - [ ] Tier 1 coverage achieved for at least 3 corridors.
   - [ ] WTO TDF cross-check shows < 2% disagreement with WITS (or documented exceptions).
   - [ ] Each scraper has >= 5 unit tests covering happy path + 2 failure modes.
   - [ ] Salvage report generated.
   If >= 7 of 9 scrapers succeed, document failures and verify WITS fallback.
2. Append `## Stage 5 — Milestone M11 — Complete` to `docs/handbook.md`.

Frozen contracts added by M11:
- `staging.national_{country}_raw` table schemas.
- `staging.national_scraper_log` schema.
- `source_quality_log` schema.
- `GET /api/v1/admin/data-quality` shape.
- `NationalTariffScraper` abstract methods.
- Storage path: `sources/national/{country_code}/{date}/{filename}`.

Do not start M12 work in this prompt.

When done, summarize: each exit-criterion result, coverage matrix, frozen contracts.
```

**You run:**

```bash
psql "$DATABASE_DIRECT_URL" -c "SELECT scraper_name, status, rows_promoted FROM staging.national_scraper_log ORDER BY completed_at DESC LIMIT 20;"
psql "$DATABASE_DIRECT_URL" -c "SELECT importer_country, count(*) FROM tariff_rate GROUP BY importer_country ORDER BY count(*) DESC;"
pytest tests/unit/scrapers -v --tb=short
pytest -q
pytest tests/boundaries -v
pytest tests/golden -v
git add docs/handbook.md
git commit -m "docs: close m11 — national scrapers complete (handbook stage 5, prompt 16)"
git push
```

If every gate passes, **M11 is complete**. Move on to M12 — Hardening.

---

### Milestone M12 — Hardening

**Entrance criteria (verify before starting Prompt 17):**
- M10 exit criteria met (verified in Stage 4).
- M11 sufficiently complete (>= 7 of 9 scrapers shipped).

---

#### Prompt 17 — Sentry backend integration

```
Read source_of_truth_docs/architecture.md §14.3 (Sentry free tier for backend + frontend).
If `docs/dev/setup.md` or `docs/dev/production_runbook.md` already exist from earlier Stage 5 work, read their Sentry/error-tracking sections and update them in the same change. Otherwise use `source_of_truth_docs/architecture.md` §14.3 and `source_of_truth_docs/build-plan.md` §3 M12 as the source inputs and create/update those runbooks as outputs.
Read app/main.py (_configure_error_tracker if it exists).

Wire Sentry into the backend for production error tracking.

Work in these files:
- pyproject.toml (add sentry-sdk as optional extra if not already present)
- app/main.py (wire Sentry initialization)
- app/core/config.py (ensure SENTRY_DSN, SENTRY_TRACES_SAMPLE_RATE settings)
- .env.example (update Sentry section)
- tests/unit/test_sentry_integration.py (new)

Requirements:
1. If the Sentry seam already exists, verify and complete it. If not, create it.
2. Initialization reads `ERROR_TRACKING_BACKEND` (default 'none'). When 'sentry':
   import sentry_sdk, init with DSN and FastAPI integration, tag with request_id,
   user_id, environment. When 'none': no-op.
3. `sentry-sdk[fastapi]>=1.40.0` as optional extra named 'sentry'.
4. Tests: noop when disabled, captures exception when enabled, request_id tag present.
5. `.env.example` with clear activation instructions.

When done, summarize: Sentry wiring approach, optional-dependency pattern, test results.
```

**You run:**

```bash
pip install -e ".[sentry]" --break-system-packages
pytest tests/unit/test_sentry_integration.py -v
pytest -q
git add -A
git commit -m "feat(m12): sentry backend integration (handbook stage 5, prompt 17)"
git push
```

---

#### Prompt 18 — Sentry frontend integration

```
Read source_of_truth_docs/architecture.md §14.3 (Sentry for frontend).

Wire Sentry into the Next.js frontend.

Work in these files:
- frontend/package.json (add @sentry/nextjs)
- frontend/sentry.client.config.ts (new)
- frontend/sentry.server.config.ts (new)
- frontend/next.config.mjs (wrap with withSentryConfig if needed)
- frontend/.env.local.example (add NEXT_PUBLIC_SENTRY_DSN)

Requirements:
1. Install `@sentry/nextjs`. Initialize with `NEXT_PUBLIC_SENTRY_DSN` (empty = disabled).
2. `tracesSampleRate: 0.05`, environment from `NEXT_PUBLIC_ENV`.
3. Disabled when DSN is empty — no errors, no network calls.
4. Test: verify no throw when DSN is empty.

When done, summarize: Next.js Sentry wiring, disabled-by-default behavior.
```

**You run:**

```bash
cd frontend
pnpm install
pnpm lint
pnpm test -- --run
git add -A
git commit -m "feat(m12): sentry frontend integration (handbook stage 5, prompt 18)"
git push
```

---

#### Prompt 19 — Rate limiter (in-memory, per-process)

```
Read source_of_truth_docs/architecture.md §11.4 (in-memory limiter for v0.1).
If `docs/dev/production_runbook.md` already exists, read its rate-limit section and update it in the same change. Otherwise use `source_of_truth_docs/architecture.md` §11.4 and `source_of_truth_docs/build-plan.md` §3 M12 as the source inputs and create/update the runbook section as output.

Implement the in-memory rate limiter.

Work in these files:
- app/middleware/rate_limit.py (new or extend)
- app/core/config.py (rate limit settings)
- .env.example (rate limit settings)
- tests/unit/test_rate_limiter.py (new)
- tests/integration/test_rate_limit_endpoint.py (new)

Requirements:
1. If an in-memory rate limiter already exists, verify it meets M12 requirements.
2. `InMemoryRateLimiter`: sliding window per principal (user_id or IP). Two tiers:
   `RATE_LIMIT_ASSESSMENTS_MAX_REQUESTS` (10/60s) for decisions,
   `RATE_LIMIT_DEFAULT_MAX_REQUESTS` (120/60s) for everything else.
3. Returns 429 with `Retry-After` and standard error envelope.
4. Startup guard: `UVICORN_WORKERS > 1` without `REDIS_URL` -> RuntimeError.
5. Tests: under limit passes, over limit 429, Retry-After present, principals independent,
   integration test on decisions endpoint.

When done, summarize: limiter design, two-tier config, test results.
```

**You run:**

```bash
pytest tests/unit/test_rate_limiter.py -v
pytest tests/integration/test_rate_limit_endpoint.py -v
pytest -q
git add -A
git commit -m "feat(m12): in-memory rate limiter (handbook stage 5, prompt 19)"
git push
```

---

#### Prompt 20 — Security audit: authorization + IDOR review

```
Read source_of_truth_docs/architecture.md §11 (security model).
Read source_of_truth_docs/build-plan.md §3 M12 (security pass: authorization, IDOR).

Conduct the authorization and IDOR security review.

Work in these files:
- tests/security/test_authorization.py (new)
- tests/security/test_idor.py (new)
- docs/dev/security-audit-m12.md (new)

Requirements:
1. `test_authorization.py`: every authenticated endpoint tested with unauthenticated,
   expired JWT, and malformed JWT -> 401.
2. `test_idor.py`: two users, resources owned by A accessed by B -> 404 (not 403).
   Cover cases, facts, decisions, messages, trace, replay.
3. `security-audit-m12.md`: endpoint inventory, findings, remediations, sign-off.
4. Fix any findings in the same commit.

When done, summarize: endpoint inventory count, findings and fixes, test results.
```

**You run:**

```bash
pytest tests/security -v
pytest -q
git add -A
git commit -m "sec(m12): authorization + IDOR security audit (handbook stage 5, prompt 20)"
git push
```

---

#### Prompt 21 — Security audit: SQL injection + input sanitization

```
Read source_of_truth_docs/build-plan.md §3 M12 (SQL injection audit, bandit).

Conduct the SQL injection and input sanitization review.

Work in these files:
- tests/security/test_sql_injection.py (new)
- docs/dev/security-audit-m12.md (extend)
- .github/workflows/ci.yml (add bandit step if not present)

Requirements:
1. Scan all `.py` files under `app/` for raw string concatenation in SQL.
2. `test_sql_injection.py`: injection on HS6, country code, case name, long string.
3. Add `bandit -r app/ -ll` to CI (blocking).
4. Update security audit doc.

When done, summarize: findings, bandit results, test results.
```

**You run:**

```bash
bandit -r app/ -ll
pytest tests/security/test_sql_injection.py -v
pytest -q
git add -A
git commit -m "sec(m12): SQL injection audit + bandit CI (handbook stage 5, prompt 21)"
git push
```

---

#### Prompt 22 — CSP + CORS + HTTPS enforcement

```
Read source_of_truth_docs/architecture.md §11 (HTTPS, CORS).
Read source_of_truth_docs/build-plan.md §3 M12 (CSP, CORS, HTTPS).

Harden HTTP security headers.

Work in these files:
- app/middleware/security_headers.py (new or extend)
- app/core/config.py (CORS settings)
- frontend/next.config.mjs (CSP headers)
- tests/unit/test_security_headers.py (new)

Requirements:
1. Backend CORS: explicit `CORS_ALLOW_ORIGINS`, never `*` in production.
2. Security headers: X-Content-Type-Options, X-Frame-Options, HSTS, Referrer-Policy.
3. Frontend CSP via next.config.mjs: default-src, script-src, style-src, connect-src,
   img-src, frame-ancestors.
4. Tests: headers present, CORS rejects unconfigured origin, CSP present.

When done, summarize: CORS config, CSP policy, test results.
```

**You run:**

```bash
pytest tests/unit/test_security_headers.py -v
cd frontend
pnpm test -- --run
git add -A
git commit -m "sec(m12): CSP + CORS + HTTPS enforcement (handbook stage 5, prompt 22)"
git push
```

---

#### Prompt 23 — Observability: metrics endpoint + admin dashboard

```
Read source_of_truth_docs/architecture.md §14.4 (metrics).
Read source_of_truth_docs/build-plan.md §3 M12 (metrics endpoint, admin dashboard).

Build the metrics endpoint and admin dashboard page.

Work in these files:
- app/api/v1/admin/metrics.py (new or extend)
- app/middleware/metrics.py (new or extend)
- app/core/config.py (METRICS_ENABLED)
- frontend/app/admin/page.tsx (new or extend)
- tests/unit/test_metrics.py (new)

Requirements:
1. Metrics middleware tracks: http_requests_total, decision_compute_seconds,
   tariff_resolution_tier, router_intent_total, replay_success_total.
   In-memory counters, Prometheus text format output.
2. `GET /api/v1/metrics`: admin-auth or METRICS_ENABLED gate. 404 when disabled.
3. Admin dashboard at `/admin`: scraper status, coverage matrix, quality events,
   request volume, decision compute time, replay rate. Table-based layout.
4. Tests: counters increment, Prometheus format valid, 404 when disabled.

When done, summarize: metrics tracked, admin dashboard layout, test results.
```

**You run:**

```bash
pytest tests/unit/test_metrics.py -v
pytest -q
cd frontend
pnpm lint
pnpm test -- --run
git add -A
git commit -m "feat(m12): metrics endpoint + admin dashboard (handbook stage 5, prompt 23)"
git push
```

---

#### Prompt 24 — Backup/restore drill + migration rollback drill

```
Read source_of_truth_docs/build-plan.md §3 M12 (backup/restore tested, migration rollback drill).

Execute the backup/restore and migration rollback drills.

Work in these files:
- docs/dev/backup-restore-drill.md (new)
- docs/dev/migration-rollback-drill.md (new)

Requirements:
1. Backup/restore drill: verify Supabase backup, restore to scratch, verify row counts.
   Document results with timestamps. If free tier limits apply, document the limitation.
2. Migration rollback drill: create test migration, upgrade, downgrade, re-upgrade,
   delete test migration. Document results.
3. Both documents: date, steps, results, pass/fail verdict, issues encountered.

When done, summarize: both drill results (pass/fail).
```

**You run:**

```bash
alembic revision -m "test_rollback_drill" --autogenerate
alembic upgrade head
alembic downgrade -1
alembic upgrade head
rm alembic/versions/*test_rollback_drill*.py
alembic upgrade head
git add docs/dev/backup-restore-drill.md docs/dev/migration-rollback-drill.md
git commit -m "docs(m12): backup/restore + migration rollback drills (handbook stage 5, prompt 24)"
git push
```

---

#### Prompt 25 — Runbook, security doc, observability doc

```
Read source_of_truth_docs/build-plan.md §3 M12 (documentation: runbook, security, observability).
Read source_of_truth_docs/architecture.md §14 (observability), §15 (failure modes).

Create the operational documentation suite.

Work in these files:
- docs/dev/runbook.md (new or major extension)
- docs/dev/security.md (new)
- docs/dev/observability.md (new)

Requirements:
1. `runbook.md`: site down, scraper failing, replay mismatch, rate limits too aggressive,
   LLM provider down, user reports wrong answer, rollback deploy, migration failure.
2. `security.md`: auth, authorization, IDOR, API keys, secrets, HTTPS/HSTS/CSP/CORS,
   rate limiting, input validation, deterministic boundary as security property.
3. `observability.md`: structured logging, request correlation, metrics, Sentry,
   decision trace, scraper monitoring.
4. Operator-focused. Direct, procedural, specific.

When done, summarize: runbook scenarios, security model, observability sections.
```

**You run:**

```bash
git add docs/dev/runbook.md docs/dev/security.md docs/dev/observability.md
git commit -m "docs(m12): runbook + security + observability guides (handbook stage 5, prompt 25)"
git push
```

---

#### Prompt 26 — Daily decision replay cron job

```
Read source_of_truth_docs/architecture.md §13.4 (daily replay job).
Read scripts/replay_decisions.py.

Wire the replay script as a daily cron job.

Work in these files:
- .github/workflows/daily-replay.yml (new)
- scripts/replay_decisions.py (extend if needed)

Requirements:
1. Daily at 03:00 UTC + workflow_dispatch. Runs `--sample 100`.
2. On mismatch: open GitHub Issue with decision IDs, hashes, trace link.
3. Updates `replay_verified_at` on success.
4. Exit codes: 0 = all pass, 1 = mismatch.

When done, summarize: cron schedule, mismatch alert behavior, exit code convention.
```

**You run:**

```bash
python -m scripts.replay_decisions --sample 10
echo "Exit code: $?"
git add -A
git commit -m "ci(m12): daily decision replay cron job (handbook stage 5, prompt 26)"
git push
```

---

#### Prompt 27 — M12 exit gate verification

```
Read source_of_truth_docs/build-plan.md §3 M12 exit criteria (all 10 bullets).

Verify M12 exit criteria and write the exit note.

Work in these files:
- docs/handbook.md (edit — append M12 exit section)

Requirements:
1. Verify each M12 exit criterion:
   - [ ] Sentry receives deliberately triggered error with request_id and user_id.
   - [ ] 11 rapid requests to decisions endpoint -> 429 with Retry-After.
   - [ ] User A cannot retrieve user B's case (all endpoints).
   - [ ] CSP headers on all frontend responses.
   - [ ] CORS rejects unconfigured origins.
   - [ ] Manual replay of 100 decisions -> 100% success.
   - [ ] Admin data-quality dashboard renders.
   - [ ] Backup restore drill verified (or documented limitation).
   - [ ] Migration rollback drill passed.
   - [ ] All runbook scenarios documented.
2. Append `## Stage 5 — Milestone M12 — Complete`.

Frozen contracts added by M12:
- Rate limit config pattern (two-tier, per-principal).
- 429 error envelope shape.
- Metrics exposition format.
- Security headers set.
- Daily replay cron schedule and exit-code convention.
- Runbook scenario inventory.

Do not start M13 work in this prompt.

When done, summarize: each exit-criterion result, frozen contracts.
```

**You run:**

```bash
pytest tests/security -v
python -m scripts.replay_decisions --sample 100
pytest -q
pytest tests/boundaries -v
pytest tests/golden -v
cd frontend
pnpm lint
pnpm test -- --run
gitleaks detect --config .gitleaks.toml --redact
git add docs/handbook.md
git commit -m "docs: close m12 — hardening complete (handbook stage 5, prompt 27)"
git push
```

If every gate passes, **M12 is complete**. Move on to M13 — Demo readiness.

---

### Milestone M13 — Demo readiness

**Entrance criteria (verify before starting Prompt 28):**
- M12 exit criteria met.

---

#### Prompt 28 — Golden test set expansion (>= 50 cases)

```
Read source_of_truth_docs/build-plan.md §3 M13 (golden test set: >= 50 cases, all 5 pathways, all 13 corridors).
Read tests/golden/cases/ (existing >= 10 cases from Stage 3).
Read source_of_truth_docs/prd.md §7.1 (the 13 corridors).

Expand the golden test set from >= 10 to >= 50 hand-curated cases.

Work in these files:
- tests/golden/cases/*.yaml (add >= 40 new cases)
- tests/golden/test_golden_replay.py (verify discovery)
- docs/data-quality/golden-test-coverage.md (new)

Requirements:
1. The 50+ cases must collectively cover:
   - All 5 pathway types (WO, CTH, VNM, VA, PROCESS): >= 5 per type.
   - All 13 corridors: >= 2 per corridor (one pass, one fail).
   - All 3 tariff tiers: >= 3 per tier.
   - >= 3 gap-honest cases (ZAF-NGA, ZAF-KEN).
   - >= 2 cumulation cases.
   - >= 2 PROCESS cases (confidence_class='incomplete').
   - >= 3 insufficient-facts cases.
   - >= 2 HS6_NOT_FOUND cases.
   - >= 2 multi-pathway compound cases.
2. Existing Stage 3 cases NOT modified.
3. Coverage matrix in `golden-test-coverage.md`.

When done, summarize: total count, coverage matrix, any gaps.
```

**You run:**

```bash
pytest tests/golden -v
echo "Total golden cases: $(ls tests/golden/cases/*.yaml | wc -l)"
pytest -q
git add -A
git commit -m "test(m13): golden test set expanded to 50+ cases (handbook stage 5, prompt 28)"
git push
```

---

#### Prompt 29 — Demo script

```
Read source_of_truth_docs/build-plan.md §3 M13 (demo script: 10-minute guided demo).
Read source_of_truth_docs/prd.md §13.4 (exporter happy path, officer audit, analyst query, gap-honest, multi-turn).
Read derivative_reference_docs/conversation-design.md (assistant persona).

Write the demo script.

Work in these files:
- docs/demo-script.md (new)

Requirements:
1. 10-minute, 6-scene script:
   - Scene 1: Introduction (30s) — landing page.
   - Scene 2: Exporter happy path (3 min) — shea butter GHA->NGA.
   - Scene 3: Officer audit (2 min) — replay + trace.
   - Scene 4: Analyst Q&A (1.5 min) — cumulation rules question.
   - Scene 5: Gap-honest (1.5 min) — iron ZAF->NGA.
   - Scene 6: Multi-turn (1.5 min) — change destination to Kenya.
2. Each scene: timing, SAY, TYPE, CLICK, HIGHLIGHT, expected RESPONSE.
3. Pre-demo checklist. Recovery plan per scene.

When done, summarize: 6 scenes with timing, total runtime, recovery plans.
```

**You run:**

```bash
git add docs/demo-script.md
git commit -m "docs(m13): demo script (handbook stage 5, prompt 29)"
git push
```

---

#### Prompt 30 — Landing page: hero + explainer + sample card

```
Read source_of_truth_docs/build-plan.md §3 M13 (landing page polish).
Read source_of_truth_docs/prd.md §14.3.

Build the polished landing page.

Work in these files:
- frontend/app/page.tsx (replace Stage 1 placeholder)
- frontend/components/landing/ (new: hero.tsx, explainer.tsx, sample-card.tsx, footer.tsx)

Requirements:
1. Hero: "Navigate AfCFTA trade rules with confidence". Primary CTA: "Try a demo case"
   -> /chat with pre-seeded case. Secondary: "Join the pilot" -> /pilot.
2. Explainer: "What it does", "Who it's for" (3 personas), "How it works" (4 steps).
3. Sample card: static eligibility card (HS 110311, GHA->NGA, eligible CTH, ECOWAS 5%).
4. Footer: About, Sources, Privacy, Contact. "Not legal advice." Version v0.1.
5. Responsive (375px, 1440px). WCAG AA. No marketing fluff.

When done, summarize: section structure, responsive breakpoints, CTA destinations.
```

**You run:**

```bash
cd frontend
pnpm lint
pnpm test -- --run
pnpm build
git add -A
git commit -m "feat(m13): polished landing page (handbook stage 5, prompt 30)"
git push
```

---

#### Prompt 31 — Pilot interest form + submissions table

```
Read source_of_truth_docs/build-plan.md §3 M13 (pilot interest form at /pilot).
Read source_of_truth_docs/prd.md §14.2.

Build the pilot interest form.

Work in these files:
- frontend/app/pilot/page.tsx (new)
- frontend/components/pilot/interest-form.tsx (new)
- app/db/models/pilot_interest.py (new)
- app/api/v1/pilot.py (new)
- app/schemas/pilot.py (new)

Requirements:
1. Alembic migration: `pilot_interest` (id, email, name, organization, persona enum,
   corridors JSONB, message text, created_at).
2. `POST /api/v1/pilot/interest`: unauthenticated, rate-limited 5/IP/hour, validates
   email + persona + corridors. Returns 201.
3. Frontend form: name, email, org, persona dropdown, corridors multi-select, message.
   Success/error states.
4. `GET /api/v1/admin/pilot-interests`: admin-auth, returns all submissions.

When done, summarize: form fields, validation rules, admin access.
```

**You run:**

```bash
alembic upgrade head
pytest -q
cd frontend
pnpm lint
pnpm test -- --run
git add -A
git commit -m "feat(m13): pilot interest form + submissions table (handbook stage 5, prompt 31)"
git push
```

---

#### Prompt 32 — Demo data seeding + starter questions refresh

```
Read docs/demo-script.md (demo scenes).

Seed demo data and refresh starter questions.

Work in these files:
- scripts/seed_demo_data.py (new)
- frontend/components/chat/starter-suggestions.tsx (edit)

Requirements:
1. `seed_demo_data.py`: create demo user, two demo cases (shea butter GHA->NGA,
   iron ZAF->NGA). Idempotent.
2. Refresh 3 starter chips: shea butter export, CoO documents, cumulation rules.
3. Landing page "Try a demo case" CTA -> `/chat?demo=shea-butter`.

When done, summarize: demo accounts/cases, starter chips, demo CTA routing.
```

**You run:**

```bash
python -m scripts.seed_demo_data
pytest -q
git add -A
git commit -m "feat(m13): demo data seeding + starter questions refresh (handbook stage 5, prompt 32)"
git push
```

---

#### Prompt 33 — Hosting upgrade (always-on paid tier)

```
Read source_of_truth_docs/build-plan.md §3 M13 (hosting upgrade).
Read source_of_truth_docs/prd.md §14.3.

Document and execute the hosting upgrade.

Work in these files:
- docs/dev/hosting-upgrade.md (new)

Requirements:
1. Document: current state, target state, Render upgrade steps, Supabase upgrade
   steps (if needed), cost projection ($12-47/mo), verification after upgrade.
2. Human executes the upgrade manually.

When done, summarize: upgrade plan, cost projection, verification steps.
```

**You run:**

```bash
# After upgrading Render to paid tier:
curl -sf https://api.afcfta.live/api/v1/health | jq .
for i in $(seq 1 4); do
  sleep 300
  curl -sf -o /dev/null -w "Minute $((i*5)): HTTP %{http_code}, time %{time_total}s\n" \
    https://api.afcfta.live/api/v1/health
done
bash scripts/vertical_slice_e2e.sh
git add docs/dev/hosting-upgrade.md
git commit -m "docs(m13): hosting upgrade plan (handbook stage 5, prompt 33)"
git push
```

---

#### Prompt 34 — Final visual polish pass

```
Read source_of_truth_docs/build-plan.md §3 M13 (visual design pass).

Conduct the visual polish pass.

Work in these files:
- frontend/components/chat/cards/*.tsx (touch as needed)
- frontend/components/chat/empty-state.tsx (touch as needed)
- frontend/components/chat/loading.tsx (touch as needed)

Requirements:
1. Cards: consistent spacing/typography/color, gap-honest distinct visual, citations distinct.
2. Empty states: chat, sidebar, fact panel — clean and inviting.
3. Loading states: smooth SSE streaming indicator, skeleton cards, no FOUC.
4. Mobile (< 768px): full-width cards, no overlap, stacked chips.
5. Minimal targeted fixes, not a redesign.

When done, summarize: fixes applied (itemized), components touched.
```

**You run:**

```bash
cd frontend
pnpm lint
pnpm test -- --run
pnpm build
git add -A
git commit -m "style(m13): final visual polish pass (handbook stage 5, prompt 34)"
git push
```

---

#### Prompt 35 — Copy review + error message review

```
Read derivative_reference_docs/conversation-design.md (assistant persona).
Read handbook_stages/handbook_stage_4_conversation_and_ui.md §8 (error_code copy table).

Review and refine all user-facing copy and error messages.

Work in these files:
- frontend/lib/copy.ts or equivalent
- frontend/components/chat/error-display.tsx
- docs/copy-review-m13.md (new)

Requirements:
1. Audit every user-facing string: landing page, chat, cards, errors, pilot form, loading.
2. Verify: grammar, consistent voice, no jargon, no superlatives, persona-aligned.
3. Polish the 8 error messages to their final copy.
4. Document all changes with before/after.

When done, summarize: strings reviewed count, changes made.
```

**You run:**

```bash
cd frontend
pnpm lint
pnpm build
git add -A
git commit -m "copy(m13): copy review + error message polish (handbook stage 5, prompt 35)"
git push
```

---

#### Prompt 36 — Recruitment materials (PDF brief + outreach list)

```
Read source_of_truth_docs/build-plan.md §3 M13 (recruitment materials).
Read source_of_truth_docs/prd.md §14.

Create the recruitment materials.

Work in these files:
- docs/pilot/one-pager.md (new)
- docs/pilot/outreach-list.md (new)

Requirements:
1. `one-pager.md`: title, what, who, how, what we need, what you get, contact, disclaimer.
   Human converts to designed PDF later.
2. `outreach-list.md`: template table (Name, Org, Role, Persona, Corridors, Channel,
   Status, Notes) with category headers (30 exporters, 15 brokers, 5 policy contacts)
   and suggested LinkedIn search queries and cities.
3. No personal data. Template and strategy only.

When done, summarize: one-pager sections, outreach structure, search strategies.
```

**You run:**

```bash
git add docs/pilot/one-pager.md docs/pilot/outreach-list.md
git commit -m "docs(m13): recruitment materials (handbook stage 5, prompt 36)"
git push
```

---

#### Prompt 37 — Demo recording + landing page embed

```
Read docs/demo-script.md.

Document the demo recording workflow and prepare the landing page embed.

Work in these files:
- docs/pilot/demo-recording-guide.md (new)
- frontend/components/landing/demo-video.tsx (new)
- frontend/app/page.tsx (add demo video section)

Requirements:
1. Recording guide: 5-min condensed version (4 scenes), tool options, resolution,
   hosting (YouTube unlisted or Supabase Storage), embed format.
2. `DemoVideo` component: accepts videoUrl prop, responsive 16:9, falls back to
   "Demo video coming soon" when empty.
3. Landing page: "See it in action" section between explainer and sample card.
4. `NEXT_PUBLIC_DEMO_VIDEO_URL` env var (empty default).

When done, summarize: recording guide, embed component, fallback behavior.
```

**You run:**

```bash
cd frontend
pnpm lint
pnpm build
git add -A
git commit -m "feat(m13): demo video embed + recording guide (handbook stage 5, prompt 37)"
git push
```

Human records the demo video, uploads it, sets `NEXT_PUBLIC_DEMO_VIDEO_URL` in Vercel.

---

#### Prompt 38 — M13 exit gate + v0.1 completion declaration

```
Read source_of_truth_docs/build-plan.md §3 M13 exit criteria (all 10 bullets).
Read source_of_truth_docs/build-plan.md §6 (definition of "v0.1 done").
Read source_of_truth_docs/prd.md §13 (success criteria).

This is the final prompt. Verify M13, Stage 5, and v0.1 completion.

Work in these files:
- docs/handbook.md (edit — append M13, Stage 5, and v0.1 completion)

Requirements:
1. Verify each M13 exit criterion (10 bullets from build-plan).
2. Verify v0.1 "done" definition (6 criteria from build-plan §6).
3. Verify PRD §13 success criteria (functional, quality, operational, demo-readiness).
4. Append to `docs/handbook.md`:
   - `## Stage 5 — Milestone M13 — Complete` with exit-criteria table.
   - `## Stage 5 — Complete` with full-stage table (M11, M12, M13).
   - Frozen contracts added by Stage 5.
   - `## v0.1 — Complete` with:
     - UTC completion timestamp.
     - v0.1 done verification table.
     - PRD §13 verification table.
     - "What happens next": pilot recruitment, onboarding, feedback calls, v0.2 planning.
     - "Post-v0.1 deferred items": French UI, COMESA corridors, financing signal,
       Redis rate limiting, multi-region, real-time collab, webhooks, services trade,
       adjacent decision modules.

When done, summarize:
- every M13 criterion (pass/fail)
- every v0.1 done criterion (pass/fail)
- every PRD §13 criterion (pass/fail)
- post-v0.1 deferred items
```

**You run:**

```bash
# Final verification gate:

pytest tests/golden -v
echo "Golden cases: $(ls tests/golden/cases/*.yaml | wc -l)"
pytest -q
pytest tests/boundaries -v
pytest tests/security -v
python -m scripts.replay_decisions --sample 100
pytest tests/qa/test_golden_questions.py -v
pytest tests/router/test_golden_turns.py -v
bash scripts/vertical_slice_e2e.sh

cd frontend
pnpm lint
pnpm test -- --run
npx playwright test

gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion' | grep -q "success"
gitleaks detect --config .gitleaks.toml --redact
curl -sf https://api.afcfta.live/api/v1/health | jq .
curl -sf -o /dev/null -w "%{http_code}" https://afcfta.live

psql "$DATABASE_DIRECT_URL" -c "SELECT SUM(cost_usd_cents)/100.0 AS total_usd FROM llm_call_log WHERE called_at > '2026-04-01';"

# If every check passes:
git add docs/handbook.md
git commit -m "docs: close handbook stage 5 — v0.1 complete"
git push
```

If every gate passes, **Stage 5 milestones M11–M13 are complete. Proceed to M14 (SaaS readiness).**

---

### Milestone M14 — SaaS readiness (pilot-blocking)

**Entrance criteria (verify before starting Prompt 39):**
- M13 exit criteria met (demo-ready system live at `afcfta.live`).
- All M11 and M12 exit criteria met.
- The system is functionally complete for pilot use — M14 adds the legal, operational, and continuity layer required before real users sign up.

**Context:** This milestone closes the gap between "the code works" and "this is a SaaS product people can safely use." Every item in M14 is derived from `saas_launch_gap_analysis.md` and is classified as pilot-blocking (items that block pilot recruitment if missing). Non-pilot-blocking items from the gap analysis are tracked in §10 for post-pilot work.

**Exit criteria for M14:**
- Terms of Service rendered at `afcfta.live/terms` (draft — legal review flagged as human action).
- Privacy Policy rendered at `afcfta.live/privacy`.
- Acceptable Use Policy rendered at `afcfta.live/acceptable-use` or incorporated into ToS.
- Cookie/consent banner functional on all pages.
- Source data attribution page rendered at `afcfta.live/sources`.
- In-app feedback button wired in chat UI with context-rich payload.
- Incident response plan documented.
- SLA definition published.
- Monitoring escalation runbook documented.
- Corpus update notification design documented.
- Bus factor emergency operations guide written (stored outside git).
- Secret inventory and rotation procedure documented.
- GDPR DSR workflow documented with admin erasure script functional.

---

#### Prompt 39 — Terms of Service + Acceptable Use Policy

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §0.1 (Terms of Service) and §0.6 (Acceptable Use Policy).
Read source_of_truth_docs/prd.md §5.1 (Persona A success signal — "defend an AIS-informed decision").

Draft the Terms of Service and Acceptable Use Policy.

Work in these files:
- docs/legal/terms-of-service.md (new)
- docs/legal/acceptable-use-policy.md (new)
- frontend/app/terms/page.tsx (new)
- frontend/app/acceptable-use/page.tsx (new)

Requirements:
1. ToS must address all items from gap analysis §0.1:
   - AIS provides decision-support information, not legal rulings
   - Limitation of liability for decisions made using AIS outputs
   - Data accuracy disclaimer (rule corpus may contain pending/provisional rules)
   - IP ownership of AIS outputs vs. user-submitted case data
   - Service availability expectations (no guaranteed uptime in v0.1)
   - Termination and account suspension conditions
   - Governing law and dispute resolution
2. AUP must address all items from gap analysis §0.6:
   - Prohibited uses (sanctions evasion, fraudulent CoO preparation, circumvention)
   - Compliance with applicable trade laws
   - Responsibility for accuracy of user-submitted facts
   - Right to suspend accounts
   - Reporting mechanism for suspected misuse
3. Frontend pages: render markdown content, consistent with landing page design.
   Minimal layout — header, content, footer.
4. Landing page footer "Terms" and "Acceptable Use" links point to these pages.
5. Add `LEGAL_REVIEW_REQUIRED` comment at top of each legal doc.

When done, summarize: ToS sections, AUP sections, page routes, footer links updated.
```

**You run:**

```bash
cd frontend
pnpm lint
pnpm build
git add -A
git commit -m "docs(m14): terms of service + acceptable use policy (handbook stage 5, prompt 39)"
git push
```

**Human action required:** Arrange legal review of both documents before pilot recruitment. These are drafts, not final legal documents.

---

#### Prompt 40 — Privacy Policy + cookie consent component

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §0.2 (Privacy Policy) and §0.3 (Cookie/Consent Notice).
Read source_of_truth_docs/data-strategy.md §14.1–14.5 (data collection and residency).
Read source_of_truth_docs/prd.md §12.1 (Vercel Analytics + Umami).

Draft the Privacy Policy and build the cookie consent component.

Work in these files:
- docs/legal/privacy-policy.md (new)
- frontend/app/privacy/page.tsx (new)
- frontend/components/common/cookie-consent.tsx (new)
- frontend/app/layout.tsx (add cookie consent)

Requirements:
1. Privacy Policy must address all items from gap analysis §0.2:
   - Personal data collected (email, case data, query history, analytics)
   - Legal basis for processing (consent for account creation, legitimate interest for analytics)
   - Data residency (Frankfurt, EU — per data-strategy.md §14.3)
   - Data retention periods (decisions append-only; user data soft-deletable)
   - Third-party processors (Supabase, Vercel, Render/Fly.io, Anthropic, Sentry)
   - User rights under GDPR (access, rectification, erasure, portability, objection)
   - How to exercise data subject rights (contact method, 30-day response timeline)
   - Cookie and tracking disclosure
2. Cookie consent component:
   - Non-blocking banner at bottom of viewport
   - Three categories: essential (always on), analytics (opt-in), preferences (opt-in)
   - "Accept all" / "Reject non-essential" / "Customize" options
   - Persists choice in a cookie (not localStorage)
   - Blocks analytics scripts until consent given
   - Link to full privacy policy
3. Frontend privacy page: render markdown, consistent layout.
4. Landing page footer "Privacy" link points to /privacy.
5. Add `LEGAL_REVIEW_REQUIRED` comment at top of privacy policy.

When done, summarize: privacy policy sections, consent categories, persistence mechanism.
```

**You run:**

```bash
cd frontend
pnpm lint
pnpm build
git add -A
git commit -m "docs(m14): privacy policy + cookie consent (handbook stage 5, prompt 40)"
git push
```

**Human action required:** Arrange legal review of Privacy Policy. Verify cookie consent correctly blocks analytics before consent.

---

#### Prompt 41 — Source data attribution page

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §0.5 (Source Data Attribution).
Read source_of_truth_docs/data-strategy.md §14.4 (license obligations per source).

Build the source data attribution page.

Work in these files:
- frontend/app/sources/page.tsx (new)
- frontend/components/sources/attribution-table.tsx (new)

Requirements:
1. Page at /sources listing every data source used by AIS with:
   - Source name and issuing body
   - License type (CC-BY-4.0, restricted, public domain, copyrighted)
   - How AIS uses it (verbatim text, derived data, derived assertions with citation)
   - Link to original source where available
2. Specific attributions required:
   - WITS: CC-BY-4.0 full attribution with link
   - WTO TDF: redistribution restriction noted, AIS stores only derived values
   - AfCFTA agreement texts: AU publications, freely redistributable with citation
   - tralac / TradeMark Africa: copyrighted, AIS stores only derived assertions
   - National customs publications: per-country attribution
3. Responsive table or card layout. Consistent with landing page design.
4. Landing page footer "Sources" link points to /sources (link exists but had no content).

When done, summarize: sources listed, license types, attribution compliance.
```

**You run:**

```bash
cd frontend
pnpm lint
pnpm build
git add -A
git commit -m "feat(m14): source data attribution page (handbook stage 5, prompt 41)"
git push
```

---

#### Prompt 42 — In-app feedback mechanism

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §3.2 (In-App Feedback).
Read source_of_truth_docs/prd.md §14.3 (pre-launch checklist: "Feedback capture loop").

Build the in-app feedback mechanism.

Work in these files:
- frontend/components/common/feedback-button.tsx (new)
- frontend/components/common/feedback-modal.tsx (new)
- frontend/components/chat/chat-layout.tsx (edit — add feedback button)
- app/api/v1/feedback.py (new)
- app/schemas/feedback.py (new)
- app/db/models/feedback.py (new)

Requirements:
1. Alembic migration: `user_feedback` table (id, user_id FK, message text,
   case_id FK nullable, decision_id FK nullable, current_url text,
   browser_metadata JSONB, created_at).
2. `POST /api/v1/feedback`: authenticated, rate-limited 10/user/hour.
   Accepts message + optional case_id + decision_id.
   Auto-captures current_url from referer header.
   Returns 201 with thank-you message.
3. Persistent "Send feedback" button in chat UI — fixed position, unobtrusive.
   Opens modal with textarea. Pre-fills case_id and decision_id from current context.
4. `GET /api/v1/admin/feedback`: admin-auth, returns all submissions with user email.
5. Tests: submission with/without case context, rate limit, admin retrieval.

When done, summarize: table schema, endpoint routes, button placement, context capture.
```

**You run:**

```bash
alembic upgrade head
pytest tests/unit/test_feedback.py -v
pytest -q
cd frontend
pnpm lint
pnpm build
git add -A
git commit -m "feat(m14): in-app feedback mechanism (handbook stage 5, prompt 42)"
git push
```

---

#### Prompt 43 — Incident response plan

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §2.1 (Incident Response Plan).
If `docs/dev/production_runbook.md` already exists, read its deployment and rollback sections and update them in the same change. Otherwise use `source_of_truth_docs/architecture.md` §12 and §15 plus `source_of_truth_docs/build-plan.md` §3 M14 as the source inputs and create/update the runbook as output.
Read source_of_truth_docs/architecture.md §15.4 (failure modes and user notification).

Write the incident response plan.

Work in these files:
- docs/ops/incident-response.md (new)

Requirements:
1. Detection: how incidents are identified (Sentry alert, user report via feedback
   mechanism, replay mismatch from daily cron, scraper failure from CI).
2. Severity classification:
   - P0: incorrect eligibility verdict acted upon by a user
   - P1: data staleness affecting live corridors (scraper failure + WITS fallback stale)
   - P2: degraded performance (LLM provider outage, elevated latency)
   - P3: cosmetic or non-blocking issues
3. Triage: solo founder context — personal phone alert for P0/P1, email for P2/P3.
4. Communication matrix: who is notified, through what channel, within what timeframe.
5. User notification: in-app banner for affected decisions (reference architecture §15.4).
6. Resolution and rollback decision tree (reference production_runbook.md).
7. Post-mortem template: timeline, root cause, impact scope, remediation, prevention.
8. Specific playbooks for:
   - Replay mismatch detected
   - Corpus update regression (PSR rules produce different verdicts)
   - LLM provider outage (deterministic engine unaffected; Q&A degraded)
   - Database corruption or unavailability
   - Scraper producing bad data (wrong tariff rates ingested)

When done, summarize: severity levels, escalation paths, playbook count, post-mortem template.
```

**You run:**

```bash
git add docs/ops/incident-response.md
git commit -m "docs(m14): incident response plan (handbook stage 5, prompt 43)"
git push
```

---

#### Prompt 44 — SLA definition + monitoring escalation runbook

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §2.2 (SLA Definition) and §2.3 (Monitoring Escalation).
Read source_of_truth_docs/prd.md §9.3 (99% monthly uptime target).
Read source_of_truth_docs/architecture.md §15 (failure modes and degradation).

Write the SLA definition and monitoring escalation runbook.

Work in these files:
- docs/legal/sla.md (new)
- docs/ops/monitoring-escalation.md (new)
- frontend/app/sla/page.tsx (new — optional, can be deferred to post-pilot)

Requirements:
1. SLA definition:
   - Uptime target: 99% monthly (~7.3 hours downtime/month)
   - Explicitly "service-level expectation" not contractual SLA with financial penalties
   - Scheduled maintenance windows (if any)
   - Degradation modes: LLM down -> deterministic engine still works; database down -> full outage
   - Exclusions: force majeure, planned maintenance, third-party provider outages
   - Status page: mention plan (e.g., GitHub status page, Instatus, or simple /status endpoint)
2. Monitoring escalation runbook:
   - Alert routing: which Sentry alerts -> email, which -> phone (PagerDuty, Opsgenie, or personal)
   - Escalation timeline: unacknowledged after 15 min (P0/P1) -> phone; 1 hour (P2) -> email repeat
   - Per-job failure responses:
     * Replay cron failure -> immediate investigation
     * Scraper failure -> flag affected corridors as stale, degrade to WITS Tier 2/3
     * Health check failure -> restart per production runbook
     * LLM provider failure -> verify deterministic engine unaffected, degrade Q&A
   - On-call: solo founder always on-call; document backup plan (trusted engineer contact)

When done, summarize: uptime commitment, degradation modes, escalation timelines, per-job responses.
```

**You run:**

```bash
git add docs/legal/sla.md docs/ops/monitoring-escalation.md
git commit -m "docs(m14): SLA definition + monitoring escalation (handbook stage 5, prompt 44)"
git push
```

---

#### Prompt 45 — Corpus update notification design

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §2.4 (Corpus Update Notification System).
Read source_of_truth_docs/data-strategy.md §13 (immutability and versioning).

Design the corpus update notification system.

Work in these files:
- docs/architecture/corpus-versioning.md (new)

Requirements:
1. Corpus version identifier: `corpus:{ISO-8601-timestamp}` derived from latest
   `source_registry.updated_at` or latest `tariff_rate` ingestion timestamp.
2. API response header: `X-Corpus-Version` on every eligibility and tariff response.
3. Notification channels (design only — implementation deferred except header):
   - In-app banner when corpus version changes since user's last decision
   - Email digest (opt-in) when rules affecting user's saved corridors change
   - Changelog endpoint `GET /api/v1/corpus/changelog` (design only)
4. Per-update summary format: which HS chapters changed, which corridors affected.
5. Backend implementation (header only):
   - Middleware or response hook that adds `X-Corpus-Version` header.
   - Value cached in-memory, refreshed on ingestion completion.

When done, summarize: version identifier format, header implementation, deferred channels.
```

**You run:**

```bash
pytest -q
git add -A
git commit -m "feat(m14): corpus version header + notification design (handbook stage 5, prompt 45)"
git push
```

---

#### Prompt 46 — Bus factor documentation + secret rotation procedure

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §7.1 (Bus Factor) and §7.2 (Secret Rotation).

Write the emergency operations guide and secret rotation procedure.

Work in these files:
- docs/ops/emergency-operations.md (new — NOTE: this file should be encrypted or
  stored in a password manager after creation, not left in git long-term)
- docs/ops/secret-rotation.md (new)

Requirements:
1. Emergency operations guide ("If I'm unavailable"):
   - Ordered list of critical systems: GitHub, Render/Fly.io, Supabase, Vercel, Anthropic, Sentry, DNS
   - Pointer to password manager (do NOT include actual credentials)
   - Deployment procedure (summarized from production runbook, self-contained)
   - Rollback procedure (summarized from rollback runbook)
   - Contact list for hosting providers (support URLs and account identifiers, not passwords)
   - Who has access to what (GitHub org members, hosting dashboard, DNS registrar)
   - "First 30 minutes" checklist for an emergency responder
2. Secret rotation procedure:
   - Complete inventory: DATABASE_URL, DATABASE_DIRECT_URL, API_AUTH_KEY,
     SUPABASE_SERVICE_ROLE_KEY, SUPABASE_JWT_SECRET, ANTHROPIC_API_KEY,
     SENTRY_DSN, any OAuth secrets, NEXT_PUBLIC_* keys
   - Where each is stored (Render env vars, Vercel env vars, local .env, CI secrets)
   - Per-secret rotation steps (which require a deploy, which are hot-swappable)
   - Rotation schedule: API keys quarterly, database password on suspicion of compromise,
     JWT secret annually
   - Post-rotation verification steps

When done, summarize: systems inventoried, secrets inventoried, rotation procedures documented.
```

**You run:**

```bash
git add docs/ops/emergency-operations.md docs/ops/secret-rotation.md
git commit -m "docs(m14): bus factor + secret rotation (handbook stage 5, prompt 46)"
git push
```

**Human action required:** Move `docs/ops/emergency-operations.md` to a password manager or encrypted storage. Remove from git history if sensitive details were included.

---

#### Prompt 47 — GDPR data subject request workflow + admin tooling

```
Read saas_gap_analysis/saas_launch_gap_analysis.md §6.1 (GDPR DSR Workflow).
Read source_of_truth_docs/data-strategy.md §14.5 (hard deletion / GDPR erasure).

Build the GDPR data subject request workflow and admin erasure script.

Work in these files:
- docs/ops/gdpr-dsr-workflow.md (new)
- scripts/gdpr_erasure.py (new)
- tests/unit/test_gdpr_erasure.py (new)

Requirements:
1. DSR workflow document:
   - Request intake: email to designated privacy contact
   - Identity verification: user must prove account ownership (email confirmation)
   - Scope of erasure: email, cases, facts, decisions (anonymized per data-strategy.md §14.5,
     not deleted — decision audit trail preserved with user_id nullified), messages, feedback,
     pilot interest submissions
   - Response timeline: 30 days per GDPR
   - Audit log: erasure requests logged separately for compliance (retained independently)
2. Admin erasure script (`gdpr_erasure.py`):
   - CLI: `python -m scripts.gdpr_erasure --user-email user@example.com --dry-run`
   - Dry-run mode: prints what would be deleted/anonymized, does not execute
   - Execute mode: requires `--confirm` flag
   - Anonymizes decisions (nullifies user_id, preserves outcome for audit)
   - Deletes: cases, facts, messages, feedback, user profile, auth account
   - Logs erasure event to `gdpr_erasure_log` table
3. Alembic migration: `gdpr_erasure_log` table (id, user_email_hash, requested_at,
   executed_at, executor text, items_affected JSONB).
4. Tests: dry-run produces correct plan, execute mode deletes/anonymizes correctly,
   decision audit trail preserved, erasure logged.

When done, summarize: workflow steps, script modes, anonymization vs. deletion scope, test results.
```

**You run:**

```bash
alembic upgrade head
pytest tests/unit/test_gdpr_erasure.py -v
pytest -q
git add -A
git commit -m "feat(m14): GDPR DSR workflow + erasure script (handbook stage 5, prompt 47)"
git push
```

---

#### Prompt 48 — M14 exit gate + SaaS readiness declaration

```
Read saas_gap_analysis/saas_launch_gap_analysis.md (full document — summary checklist at bottom).
Read source_of_truth_docs/build-plan.md §6 (definition of "v0.1 done").
Read source_of_truth_docs/prd.md §13 (success criteria).
Read source_of_truth_docs/prd.md §14.3 (pre-launch checklist).

This is the final prompt. Verify M14, Stage 5, and v0.1 completion including SaaS readiness.

Work in these files:
- docs/handbook.md (edit — append M14, Stage 5, and v0.1 completion with SaaS readiness)

Requirements:
1. Verify each M14 exit criterion (13 bullets above).
2. Verify each pilot-blocking item from gap analysis summary checklist is addressed:
   - 0.1 ToS, 0.2 Privacy Policy, 0.3 Cookie Consent, 0.5 Source Attribution,
     0.6 AUP — all rendered at their URLs
   - 2.1 Incident Response Plan — documented
   - 2.2 SLA Definition — documented
   - 2.3 Monitoring Escalation — documented
   - 2.4 Corpus Update Notifications — design documented, header implemented
   - 3.2 In-App Feedback — wired and functional
   - 6.1 GDPR DSR Workflow — documented with functional admin script
   - 7.1 Bus Factor Doc — written
   - 7.2 Secret Rotation — documented
3. Re-verify v0.1 "done" definition (6 criteria from build-plan §6).
4. Re-verify PRD §13 success criteria.
5. Append to `docs/handbook.md`:
   - `## Stage 5 — Milestone M14 — Complete` with exit-criteria table.
   - Updated `## Stage 5 — Complete` with full-stage table (M11, M12, M13, M14).
   - Frozen contracts added by M14.
   - Gap analysis items addressed vs. deferred (reference §10 of this handbook).
   - Updated `## v0.1 — Complete` with:
     - UTC completion timestamp.
     - v0.1 done verification table.
     - PRD §13 verification table.
     - SaaS readiness verification table (pilot-blocking items from gap analysis).
     - "What happens next": pilot recruitment, onboarding, feedback calls, v0.2 planning.
     - "Post-v0.1 deferred items" updated to include gap analysis T1, T3, T4, T5 items.
     - "Legal review required" reminder for ToS, Privacy Policy, AUP.

When done, summarize:
- every M14 criterion (pass/fail)
- every pilot-blocking gap item (pass/fail)
- every v0.1 done criterion (pass/fail)
- every PRD §13 criterion (pass/fail)
- deferred items count and reference to §10
```

**You run:**

```bash
# Final verification gate (updated to include M14):

pytest tests/golden -v
echo "Golden cases: $(ls tests/golden/cases/*.yaml | wc -l)"
pytest -q
pytest tests/boundaries -v
pytest tests/security -v
python -m scripts.replay_decisions --sample 100
python -m scripts.gdpr_erasure --user-email test-erasure@example.com --dry-run
pytest tests/qa/test_golden_questions.py -v
pytest tests/router/test_golden_turns.py -v
bash scripts/vertical_slice_e2e.sh

cd frontend
pnpm lint
pnpm test -- --run
npx playwright test

gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion' | grep -q "success"
gitleaks detect --config .gitleaks.toml --redact
curl -sf https://api.afcfta.live/api/v1/health | jq .
curl -sf -o /dev/null -w "%{http_code}" https://afcfta.live
curl -sf -o /dev/null -w "%{http_code}" https://afcfta.live/terms
curl -sf -o /dev/null -w "%{http_code}" https://afcfta.live/privacy
curl -sf -o /dev/null -w "%{http_code}" https://afcfta.live/sources
curl -sf -o /dev/null -w "%{http_code}" https://afcfta.live/acceptable-use

psql "$DATABASE_DIRECT_URL" -c "SELECT SUM(cost_usd_cents)/100.0 AS total_usd FROM llm_call_log WHERE called_at > '2026-04-01';"

# If every check passes:
git add docs/handbook.md
git commit -m "docs: close handbook stage 5 — v0.1 complete (with SaaS readiness)"
git push
```

If every gate passes, **Stage 5 is complete. v0.1 is done. SaaS readiness verified. Pilot recruitment begins.**

---

## 7. Summary of what Stage 5 ships

By the end of Prompt 48, the following are live and reproducible at `https://afcfta.live`:

- **9 national tariff scrapers** (SARS, KRA, TRA, URA, RRA, NCS, GRA, DGD-CIV, DGD-SEN) each following the universal five-stage ingestion pipeline, each with >= 5 unit tests, each with a quarterly GitHub Actions cron job. The EAC CET is unified across KEN/TZA/UGA/RWA; the WAEMU TEC is unified across CIV/SEN. Failures degrade gracefully to WITS Tier 2/3 — no corridor breaks because a scraper fails.
- **WTO TDF cross-check** validates WITS MFN data; divergences > 2% are logged in `source_quality_log`.
- **Source quality dashboard** at `/admin` showing per-scraper status, per-country coverage, per-corridor best-available-tier, and quality event summary.
- **`tariff_rate` contains >= 1,000 HS6 lines per pilot importer country** (combining WITS + national sources). Tier 1 coverage achieved for >= 3 corridors.
- **Sentry** wired for backend (FastAPI) and frontend (Next.js), capturing errors with `request_id` and `user_id` tags. Disabled by default; activated by setting `SENTRY_DSN`.
- **In-memory rate limiter** enforcing 10 req/60s on decision endpoints and 120 req/60s on all others, per-principal (user_id or IP). Returns 429 with `Retry-After`.
- **Security pass complete**: all endpoints reviewed for authorization and IDOR (404 not 403); SQL injection audit clean (bandit in CI); CSP, CORS, HSTS, X-Content-Type-Options, X-Frame-Options headers on every response; gitleaks enforced on every commit.
- **Observability**: Prometheus-compatible metrics at `/api/v1/metrics` (when enabled); structured JSON logging with request correlation; admin dashboard rendering data-quality metrics.
- **Operational documentation**: runbook (7 scenarios), security model doc, observability guide, scraper fix playbook, hosting upgrade plan, incident response plan, monitoring escalation runbook, bus factor emergency operations guide, secret rotation procedure, GDPR DSR workflow.
- **Backup/restore drill** completed. **Migration rollback drill** completed.
- **Daily decision replay cron job** running at 03:00 UTC, sampling 100 decisions, opening a GitHub Issue on any mismatch.
- **Golden test suite: >= 50 hand-curated cases** spanning all 5 pathway types, all 13 corridors, all 3 tariff tiers, gap-honest scenarios, cumulation cases, insufficient-facts cases, and invalid-HS6 cases.
- **Polished landing page** at `afcfta.live` with hero, 3-section explainer, sample eligibility card, demo video section, and footer. Responsive. WCAG AA.
- **Pilot interest form** at `/pilot` capturing submissions into `pilot_interest` table.
- **Demo data seeded**: two pre-populated cases and refreshed starter suggestion chips.
- **Hosting upgraded** to Render paid tier (always-on). Health check stable.
- **Demo script** (10-minute, 6 scenes) and **demo recording guide** written. **Demo video** recorded and embedded.
- **Recruitment materials**: one-pager content and outreach list template ready.
- **Copy reviewed**: all user-facing strings polished for consistency and clarity.
- **Terms of Service** rendered at `afcfta.live/terms`. Decision-support disclaimer prominent. Legal review flagged as required human action.
- **Privacy Policy** rendered at `afcfta.live/privacy`. GDPR-compliant. Data residency (Frankfurt EU), processor list, user rights documented.
- **Acceptable Use Policy** rendered at `afcfta.live/acceptable-use`. Sanctions evasion, fraudulent CoO, and circumvention prohibited.
- **Cookie consent banner** functional on all pages. Blocks analytics until consent given. Three categories (essential, analytics, preferences).
- **Source data attribution page** rendered at `afcfta.live/sources`. WITS CC-BY-4.0 attribution, WTO TDF restriction noted, per-source license and usage documented.
- **In-app feedback mechanism**: persistent button in chat UI, context-rich payload (case_id, decision_id, URL), admin retrieval endpoint.
- **Incident response plan**: P0–P3 severity classification, escalation paths, 5 specific playbooks (replay mismatch, corpus regression, LLM outage, database corruption, bad scraper data), post-mortem template.
- **SLA definition**: 99% monthly uptime expectation (not contractual), degradation modes documented.
- **Monitoring escalation runbook**: per-job failure responses, alert routing, escalation timelines.
- **Corpus update notification**: `X-Corpus-Version` header on eligibility/tariff responses. Full notification system design documented for post-pilot implementation.
- **Bus factor documentation**: emergency operations guide for handoff to backup engineer.
- **Secret rotation procedure**: full inventory, per-secret rotation steps, schedule.
- **GDPR DSR workflow**: intake, verification, erasure scope, 30-day timeline. Admin erasure script functional with dry-run mode. Erasure log table.
- **All 15 milestones have met their exit criteria. The PRD §13 success criteria are satisfied. SaaS readiness pilot-blocking items from gap analysis are addressed. v0.1 is declared complete.**

---

## 8. Frozen contracts after Stage 5

These are the final frozen contracts for v0.1. Post-v0.1 work may change any of these, but must document the change and re-run the affected verification gates.

| Contract | Shape |
|---|---|
| All Stage 1, 2, 3, 4 frozen contracts | Unchanged |
| `staging.national_{country}_raw` table schemas | Per M11 migrations |
| `staging.national_scraper_log` schema | `scraper_name, started_at, completed_at, status, rows_acquired, rows_promoted, error_message` |
| `source_quality_log` schema | Per Prompt 12 migration |
| `pilot_interest` table schema | Per Prompt 31 migration |
| `NationalTariffScraper` base class API | `acquire()`, `parse_raw()`, `map_to_tariff_rate()`, `respect_robots_txt()` |
| `GET /api/v1/admin/data-quality` shape | `{ scraper_status, quality_summary, coverage }` |
| `GET /api/v1/admin/pilot-interests` shape | List of `PilotInterest` |
| `POST /api/v1/pilot/interest` shape | 201 with thank-you message |
| `GET /api/v1/metrics` format | Prometheus text exposition |
| Rate limit response shape | `429` with `Retry-After` and standard error envelope |
| Security headers set | CSP, CORS, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy |
| Storage path convention (national) | `sources/national/{country_code}/{date}/{filename}` |
| Golden test suite (>= 50 cases) | Content and schema; v0.2 may add, must not modify v0.1 cases |
| Daily replay cron schedule | `0 3 * * *` UTC, 100 random decisions |
| Scraper cron schedule | `0 6 1 */3 *` UTC (quarterly), per-scraper workflows |
| `user_feedback` table schema | Per Prompt 42 migration |
| `gdpr_erasure_log` table schema | Per Prompt 47 migration |
| `POST /api/v1/feedback` shape | 201 with thank-you message; accepts message + optional case_id + decision_id |
| `GET /api/v1/admin/feedback` shape | List of feedback submissions with user email |
| `X-Corpus-Version` response header | Present on all eligibility and tariff responses; format `corpus:{ISO-8601}` |
| Legal page routes | `/terms`, `/privacy`, `/acceptable-use`, `/sources`, `/sla` (if rendered) |
| Cookie consent categories | Essential (always on), Analytics (opt-in), Preferences (opt-in) |
| GDPR erasure script CLI | `python -m scripts.gdpr_erasure --user-email {email} [--dry-run] [--confirm]` |

---

## 9. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-16 | Initial approved draft. Companion to PRD, Data Strategy, Architecture, Build Plan, Stage 1-4 handbooks. Covers M11, M12, M13. Final stage. |
| v0.2 | 2026-04-17 | Integrated SaaS launch gap analysis. Added M14 (SaaS readiness — pilot-blocking) with Prompts 39–48. Added §10 (post-pilot SaaS gap backlog). Updated non-goals, working rules, summary, frozen contracts. |

**Previous document in sequence:** `handbook_stage_4_conversation_and_ui.md` — Stage 4 Conversation & UI (M6, M7, M8, M9, M10).
**Next document in sequence:** None. This is the final stage. v0.1 is complete. Pilot recruitment begins.
**Companion document:** `saas_launch_gap_analysis.md` — source analysis for M14 and §10 backlog.

---

## 10. SaaS launch gap backlog (post-pilot)

The following items are derived from `saas_launch_gap_analysis.md` but are **not pilot-blocking**. They are tracked here as the post-pilot backlog. Each item references its gap analysis section for full context.

### T0 — Legal (deferred, pre-Persona D)

| # | Item | Gap ref | Target | Notes |
|---|---|---|---|---|
| 0.4 | Data Processing Agreement template | §0.4 | Pre-Persona D onboarding | Required before any institutional API partner integrates. Template at `docs/legal/dpa-template.md`. |

### T1 — Billing & Monetization

| # | Item | Gap ref | Target | Notes |
|---|---|---|---|---|
| 1.1 | Revenue model decision | §1.1 | Architecture decision during pilot; implementation post-pilot | PRD §16.3 explicitly defers. Seat-based for Persona C, usage-based for Persona D likely. |
| 1.2 | Entitlements / subscription schema | §1.2 | Post-pilot | `subscriptions` + `plans` tables. Design before implementation to avoid audit trail disruption. |
| 1.3 | Payment integration | §1.3 | Post-pilot | Stripe default; Paystack for African payment methods (mobile money). |
| 1.4 | Usage metering infrastructure | §1.4 | Post-pilot | Per-user/API-key: decisions, API calls, corridors, LLM tokens. `usage_events` table. |

### T3 — Product Instrumentation (deferred)

| # | Item | Gap ref | Target | Notes |
|---|---|---|---|---|
| 3.1 | Product analytics instrumentation plan | §3.1 | During pilot | Define events for acquisition funnel, feature usage, engagement, friction points. |
| 3.3 | Session recording / behavioral analytics | §3.3 | During pilot | PostHog (self-hostable) or Umami extended with custom events. |

### T4 — User Experience

| # | Item | Gap ref | Target | Notes |
|---|---|---|---|---|
| 4.1 | Guided first-run experience | §4.1 | During pilot | First-login detection, progressive disclosure ("Tell me what you're shipping"), contextual tooltips. Critical for Persona C activation. |
| 4.2 | User-facing help center / FAQ | §4.2 | During pilot | Rendered at `afcfta.live/help`. "What do the results mean?" plain-language explainers for each persona. |
| 4.3 | Account management UI | §4.3 | During pilot | Profile edit, password change, active sessions, account deletion (triggers GDPR erasure), API key management. |

### T5 — API & Partner Readiness (pre-Persona D)

| # | Item | Gap ref | Target | Notes |
|---|---|---|---|---|
| 5.1 | API changelog and versioning strategy | §5.1 | Pre-Persona D | Deprecation policy, breaking change notification (30-day minimum). |
| 5.2 | API rate limit documentation by tier | §5.2 | Pre-Persona D | Per-tier limits, rate limit headers, 429 response documentation, limit increase process. |
| 5.3 | Sandbox / staging environment | §5.3 | Pre-Persona D | `sandbox.afcfta.live` with seed data, separate API keys, documented differences from prod. |
| 5.4 | Webhook infrastructure design | §5.4 | Pre-Persona D | Event types (decision.computed, corpus.updated), registration endpoint, retry policy, signature verification. |

### T6 — Security & Compliance Hardening (deferred items)

| # | Item | Gap ref | Target | Notes |
|---|---|---|---|---|
| 6.2 | Security model documentation | §6.2 | Post-pilot (M12 deliverable partially addresses) | Full published security model for institutional partners. |
| 6.3 | Penetration test record | §6.3 | Post-pilot | Documented results of manual auth flow testing. Even a founder-conducted test should be recorded. |

### T7 — Operational Continuity (deferred item)

| # | Item | Gap ref | Target | Notes |
|---|---|---|---|---|
| 7.3 | Backup verification schedule | §7.3 | Post-pilot (recurring) | Monthly verification cadence. Restore to scratch database + integrity checks. Alert if overdue. |

### Sequencing guidance

The gap analysis recommends this integration sequence for post-pilot work:

1. **During pilot (weeks 1–4):** T3.1 (analytics plan), T4.1 (first-run experience), T4.2 (help center), T4.3 (account management). These affect activation and retention of pilot users and generate the data needed for v0.2 prioritization.
2. **End of pilot / pre-public launch:** T1.1 (revenue model decision), T6.2 (security model doc), T6.3 (pen test record), T7.3 (backup verification schedule).
3. **Pre-Persona D onboarding:** T0.4 (DPA template), T5.1–5.4 (API partner readiness suite). These block institutional integration.
4. **Post-pilot implementation:** T1.2–1.4 (billing infrastructure). Schema changes are easier before significant data accumulation.
