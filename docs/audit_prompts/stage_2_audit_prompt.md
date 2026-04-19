# POST-STAGE AUDIT PROMPT — STAGE 2: DATA SUBSTRATE (M1, M2, M3)

> **Version:** v0.2
> **Aligned with:** `handbook_stage_2_data_substrate.md` v0.2 (2026-04-16)
> **Changes from v0.1:** Added source attribution verification (Phase 2.6). Added corpus version tracking checks (Phase 3.2). Added working rules 11–14 compliance (Phase 7.4). Added GDPR system/user data separation check (Phase 7.5). Expanded frozen contracts to include attribution and corpus-version commitments. Added `PipelineReport.corpus_version` field check. Stage 1 SaaS groundwork preservation added to Phase 1.

**Role:** Principal Engineer performing a line-level, zero-tolerance code quality and completeness audit of the Stage 2 (Data Substrate) delivery before any Stage 3 engine work begins.

**Context:**
- Stage 2 covers M1 (Data backbone), M2 (Rule corpus), M3 (Tariff corpus + resolver).
- Stage 2 delivers the three interlocking corpora (HS6, rules, tariffs), each ingested through the universal five-stage pipeline, each provenance-stamped, each queryable via API.
- Stage 2 is fully deterministic — zero LLM calls, zero network calls at evaluation time.
- The expression grammar is defined and validated but nothing evaluates pathways against facts yet.
- Every data shortcut taken here becomes a replay-integrity bug in Stage 3.
- Stage 1 frozen contracts must remain intact.
- **New in v0.2:** Every operational row must carry resolvable provenance (`source_id`). Source registry entries must have non-empty `citation_preferred` and `notes`. `PipelineReport` must include `corpus_version`. All Stage 2 tables are system data with no `user_id` references — cleanly separated for GDPR erasure purposes. No table names or enum values may conflict with future entitlements/metering schema.

**Audit timebox:** 90 minutes.

---

## Path Normalization

Source documents for this corpus live under `source_of_truth_docs/`, `derivative_reference_docs/`, `handbook_stages/`, and `saas_gap_analysis/`. The implementation repo topology is canonicalized to root-level `app/`, `alembic/`, `tests/`, `scripts/`, and `frontend/`; treat any legacy backend-prefixed audit path as the corresponding root-level path.

---

## PHASE 1: Stage 1 Contract Preservation

Before auditing Stage 2 work, verify Stage 1 contracts are not broken.

```
STAGE 1 CORE CONTRACTS:
[ ] curl -sf http://localhost:8000/api/v1/health/ returns {"status":"ok"}
[ ] curl -sf http://localhost:8000/api/v1/health/ready returns {"status":"ok","database":"ok"}
[ ] curl with valid JWT to /api/v1/whoami returns email + supabase_user_id + display_name
[ ] curl without token to /api/v1/whoami returns 401
[ ] X-Request-Id header echoed in response
[ ] pytest tests/boundaries/test_no_llm_in_deterministic.py passes (still the stub from Stage 1)

STAGE 1 SAAS GROUNDWORK (v0.2):
[ ] Legal placeholder routes still live (/terms, /privacy, /sources, /acceptable-use)
[ ] docs/legal/README.md still exists and lists 6 T0 items
[ ] BACKLOG.md still contains 30-item SaaS gap checklist
```

If ANY core contract fails, STOP. Stage 1 regression must be fixed first.
SaaS groundwork failures are AMBER — record and continue.

---

## PHASE 2: Database Schema Completeness

### 2.1 — Migration inventory

List every Alembic migration file in `alembic/versions/`. For each, report:

```
| Revision | Message | Tables created | Tables altered | Indexes added |
|----------|---------|----------------|----------------|---------------|
```

Verify the chain:
```
Command: alembic history --verbose
Expected: Linear chain from base to head with no branches
Result: ___

Command: alembic downgrade base && alembic upgrade head
Expected: Both succeed, exit code 0
Result: ___
```

### 2.2 — Table existence (query the live DB)

For EACH table below, run `SELECT count(*) FROM {table}` and report the count. Flag MISSING tables as RED.

```
OPERATIONAL TABLES (must have data):
[ ] source_registry           — expected: ≥ 3 rows (HS2017 + Appendix IV + WITS at minimum)
[ ] hs6_product               — expected: ≥ 5,200 rows (HS2017)
[ ] hs6_version_map           — expected: ≥ 1 row
[ ] psr_rule                  — expected: ≥ 300 rows (product-specific) + general rules
[ ] psr_rule_component        — expected: ≥ 300 rows
[ ] eligibility_rule_pathway  — expected: ≥ 300 rows
[ ] hs6_psr_applicability     — expected: ≥ 5,200 rows (every HS6 mapped)
[ ] evidence_requirement      — expected: ≥ 5 distinct rule_types
[ ] psr_review_queue          — expected: ≥ 46 rows (legacy queue)
[ ] tariff_rate               — expected: ≥ 1,000 rows across all corridors
[ ] tariff_resolution_log     — expected: ≥ 0 (populated by resolver calls)

STAGING TABLES (must exist, may have data):
[ ] staging.hs2017_raw
[ ] staging.appendix_iv_text
[ ] staging.appendix_iv_decomposed
[ ] staging.wits_raw
[ ] staging.validation_errors
```

### 2.3 — HS6 coverage integrity

```
ORPHAN CHECK — Every HS6 must have at least one applicability row:
Command: SELECT count(*) FROM hs6_product h WHERE NOT EXISTS (SELECT 1 FROM hs6_psr_applicability a WHERE a.hs6_id = h.hs6_id);
Expected: 0 (zero orphans)
Result: ___

PROVENANCE CHECK — Every HS6 row has a source_id that exists in source_registry:
Command: SELECT count(*) FROM hs6_product WHERE source_id NOT IN (SELECT source_id FROM source_registry);
Expected: 0
Result: ___

DUPLICATE CHECK — No duplicate HS6 codes within same version:
Command: SELECT hs6_code, hs_version, count(*) FROM hs6_product GROUP BY 1,2 HAVING count(*) > 1;
Expected: 0 rows returned
Result: ___
```

### 2.4 — Rule corpus integrity

```
EXPRESSION JSON VALIDITY — Every pathway has parseable expression_json:
Command: SELECT count(*) FROM eligibility_rule_pathway WHERE expression_json IS NOT NULL AND expression_json::text NOT LIKE '{%';
Expected: 0 (all valid JSON objects)
Result: ___

RULE-PATHWAY LINKAGE — Every rule has at least one pathway:
Command: SELECT count(*) FROM psr_rule r WHERE NOT EXISTS (SELECT 1 FROM eligibility_rule_pathway p WHERE p.psr_rule_id = r.psr_rule_id) AND rule_type != 'GENERAL';
Expected: 0
Result: ___

EVIDENCE COVERAGE — Every rule_type used in psr_rule has evidence requirements:
Command: SELECT DISTINCT r.rule_type FROM psr_rule r WHERE r.rule_type NOT IN (SELECT DISTINCT rule_type FROM evidence_requirement) AND r.rule_type != 'GENERAL';
Expected: 0 rows
Result: ___

COMPONENT CONSISTENCY — Every rule_component references a valid rule:
Command: SELECT count(*) FROM psr_rule_component c WHERE c.psr_rule_id NOT IN (SELECT psr_rule_id FROM psr_rule);
Expected: 0
Result: ___
```

### 2.5 — Tariff corpus integrity

```
MFN COVERAGE — All 9 v0.1 countries have MFN rates:
Command: SELECT importer_country, count(DISTINCT hs6_code) FROM tariff_rate WHERE source_tier = 3 GROUP BY 1 ORDER BY 1;
Expected: 9 rows (CIV, GHA, KEN, NGA, RWA, SEN, TZA, UGA, ZAF)
Result: ___

TIER-2 COVERAGE — Regional blocs present:
Command: SELECT regime, count(DISTINCT importer_country) FROM tariff_rate WHERE source_tier = 2 GROUP BY 1 ORDER BY 1;
Expected: ECOWAS (≥ 4 countries), EAC (≥ 4 countries), SACU (≥ 1)
Result: ___

RATE SANITY — No negative rates, no rates > 500%:
Command: SELECT count(*) FROM tariff_rate WHERE rate_percent < 0 OR rate_percent > 500;
Expected: 0
Result: ___

IDEMPOTENCY — Re-running WITS ingestion produces no new rows:
Command: Record current count, run ingestion, compare.
Expected: Identical count
Result: ___
```

### 2.6 — Source attribution completeness (NEW in v0.2)

Per handbook v0.2 working rule 8 and SaaS gap 0.5, every active source must have attribution metadata.

```
CITATION CHECK — Every source_registry row has non-empty citation_preferred:
Command: SELECT source_id, title FROM source_registry WHERE citation_preferred IS NULL OR citation_preferred = '';
Expected: 0 rows
Result: ___

NOTES CHECK — Every source_registry row has non-empty notes:
Command: SELECT source_id, title FROM source_registry WHERE notes IS NULL OR notes = '';
Expected: 0 rows
Result: ___

PROVENANCE COMPLETENESS — Every operational table row has a resolvable source_id:
Command: SELECT 'hs6_product' AS tbl, count(*) FROM hs6_product WHERE source_id IS NULL
         UNION ALL
         SELECT 'psr_rule', count(*) FROM psr_rule WHERE source_id IS NULL
         UNION ALL
         SELECT 'tariff_rate', count(*) FROM tariff_rate WHERE source_id IS NULL;
Expected: All counts = 0
Result: ___
```

---

## PHASE 3: Code Quality — File-by-File Analysis

### 3.1 — Core reference data files

```
app/core/countries.py:
[ ] V01_COUNTRIES list contains exactly the pilot countries
[ ] RTA_MEMBERSHIP dict maps each country to its regional blocs
[ ] lookup_applicable_rta(exporter, importer) returns correct RTA codes
[ ] No hardcoded tariff rates or business logic
[ ] ≥ 3 unit tests for lookup_applicable_rta

app/core/fact_keys.py:
[ ] FACT_KEYS registry is a dict or frozenset
[ ] Each key has a type annotation (str, float, bool, etc.)
[ ] No derived variable computation here (that belongs in services)
[ ] File is treated as reference data — no function definitions beyond the registry

app/core/failure_codes.py:
[ ] FailureCode is an Enum or similar
[ ] Each code has a machine-readable name and a human-readable message
[ ] No business logic
```

### 3.2 — Universal ingestion framework

```
app/services/ingestion/ (or scripts/ingestion/):
[ ] base_acquirer.py — abstract class with acquire() method
[ ] base_lander.py — abstract class with land() method
[ ] base_validator.py — abstract class with validate() method
[ ] base_normalizer.py — abstract class with normalize() method
[ ] base_promoter.py — abstract class with promote() method
[ ] IngestionPipeline class that chains all five
[ ] PipelineReport dataclass returned by run()
[ ] PipelineReport includes corpus_version field (NEW in v0.2 — per SaaS gap 2.4)
[ ] Each abstract has docstrings explaining the contract
[ ] No concrete implementation in base classes
[ ] ≥ 5 unit tests for the pipeline orchestrator

For each concrete pipeline (HS2017, Appendix IV, WITS):
[ ] Implements all 5 stages
[ ] Has ≥ 3 unit tests per stage
[ ] Idempotency tested
```

### 3.3 — Repositories

For EACH repository file under `app/repositories/`, verify:

```
[ ] File exists and is non-empty
[ ] Contains ONLY database queries — no business logic, no HTTP behavior
[ ] Uses SQLAlchemy async session (not raw SQL strings with f-strings)
[ ] No SELECT * — all queries specify columns
[ ] Every method has a type-annotated return
[ ] No method exceeds 30 lines (flag as AMBER if > 30)
[ ] No imports from app/api/ or app/services/ (wrong direction)

Repository checklist:
[ ] sources_repository.py — get_by_id, list_sources, create
[ ] hs_repository.py — get_by_code, search, bulk_insert
[ ] rules_repository.py — get_rules_for_hs6, get_pathways, get_applicability
[ ] evidence_repository.py — get_requirements_for_rule_type
[ ] tariffs_repository.py — get_rate, get_rates_for_corridor, bulk_insert
```

### 3.4 — API endpoints

For EACH endpoint file under `app/api/v1/`, verify:

```
[ ] Handler is thin (≤ 10 lines of logic, excluding validation and dependency injection)
[ ] Returns a typed Pydantic response model (not raw dicts)
[ ] Has OpenAPI summary and description
[ ] Auth dependency present where required (all non-health endpoints)
[ ] Error responses use the AISException hierarchy
[ ] No direct database access — goes through repository or service
[ ] ≥ 3 integration tests per endpoint

Endpoint checklist:
[ ] GET /api/v1/sources/{source_id} → 200 ApiResponse[SourceOut], 404
[ ] GET /api/v1/sources/{source_id}/file → 200 signed URL, 404, 503
[ ] GET /api/v1/hs/{hs6_code} → 200 ApiResponse[HS6WithProvenance], 400, 404
[ ] GET /api/v1/rules?hs6=... → 200 ApiResponse[RuleLookupResponse], 400, 404
[ ] GET /api/v1/evidence?rule_type=...&corridor=... → 200 ApiResponse[EvidenceLookupResponse], 400
[ ] GET /api/v1/tariffs?hs6=...&exporter=...&importer=...&year=... → 200 ApiResponse[TariffResolutionResponse], 400
```

---

## PHASE 4: Expression Grammar

```
4.1 — Grammar specification:
[ ] docs/concepts/expression-grammar.md exists (or equivalent)
[ ] Defines operator types: AND, OR, ALTERNATIVE
[ ] Defines atom types: WO, CTH, CTSH, CC, VNM, VA, PROCESS
[ ] Defines threshold fields: threshold_percent, threshold_basis
[ ] Pathway codes: WO, CTH, CTSH, CC, VNM, VA, PROCESS (at minimum)
[ ] Each atom type has a worked example

4.2 — Expression validator:
[ ] A validator function/class exists that parses expression_json and rejects malformed ASTs
[ ] ≥ 10 unit tests for the validator covering:
    - Valid single-atom expression
    - Valid AND/OR compound expression
    - Missing required fields → rejection
    - Unknown operator → rejection
    - Threshold out of range → rejection
    - Empty expression → rejection

4.3 — Every promoted pathway has been validated:
Command: Run the validator against all expression_json in eligibility_rule_pathway
Expected: 0 failures
Result: ___
```

---

## PHASE 5: Tariff Resolution Service

```
5.1 — Three-tier algorithm:
[ ] TariffResolutionService.resolve() exists
[ ] Tier 1 (AfCFTA preference) → Tier 2 (regional) → Tier 3 (MFN) fallback order implemented
[ ] Every response includes fallback_chain (never null, never empty)
[ ] implication field uses exactly: preferential_available | afcfta_preference_not_yet_usable | no_data

5.2 — Corridor coverage:
Test each of the 13 pilot corridors. For each, call the resolver and verify:
[ ] Returns a non-null response
[ ] resolved_tier is 1, 2, or 3
[ ] fallback_chain has ≥ 1 entry
[ ] implication is one of the three valid values

Command template:
curl -sf -H "Authorization: Bearer $DEV_JWT" \
  "http://localhost:8000/api/v1/tariffs?hs6=110311&exporter={EXP}&importer={IMP}&year=2026" | jq '{resolved_tier, implication}'

Corridors to test:
GHA→NGA, NGA→CIV, NGA→SEN, GHA→CIV, GHA→SEN,
SEN→CIV, KEN→RWA, TZA→RWA, UGA→RWA,
TZA→KEN, TZA→UGA, ZAF→NGA, ZAF→KEN

5.3 — Unit test count:
Command: pytest tests/unit/test_tariff_resolution_service.py -v 2>&1 | tail -5
Expected: ≥ 20 tests, all passing
Result: ___
```

---

## PHASE 6: Test Suite Health

```
6.1 — Full suite:
Command: pytest -q --tb=short 2>&1 | tail -10
Expected: All pass, 0 failures, 0 errors
Result: ___

6.2 — Coverage:
Command: pytest --cov=app --cov-report=term-missing -q 2>&1 | grep TOTAL
Result: ___% (record and compare against Stage 1 baseline — should be higher)

6.3 — Specific test areas:
Command: pytest tests/unit/test_hs_repository.py -v 2>&1 | tail -5
         pytest tests/unit/test_rules_repository.py -v 2>&1 | tail -5
         pytest tests/unit/test_tariff_resolution_service.py -v 2>&1 | tail -5
         pytest tests/unit/test_expression_validator.py -v 2>&1 | tail -5
Expected: All pass
Result: ___

6.4 — Integration tests:
Command: pytest tests/integration/ -v 2>&1 | tail -10
Expected: All pass, covers sources, hs, rules, evidence, tariffs endpoints
Result: ___

6.5 — No test pollution:
Command: grep -rn "import os" tests/ | grep -v "conftest\|fixture"
Expected: Tests should not read real environment — all env from fixtures
Result: ___
```

---

## PHASE 7: Cross-Layer Integrity

### 7.1 — Layer violations

```
Command: grep -rn "from app.api" app/repositories/ app/services/ app/db/
Expected: 0 matches (repositories/services/db must never import from api)
Result: ___

Command: grep -rn "from app.repositories" app/api/v1/
Expected: OK if going through deps.py; RED if direct repository import in a handler
Result: ___

Command: grep -rn "from app.db" app/api/v1/ | grep -v "deps"
Expected: 0 (handlers must not import DB directly)
Result: ___
```

### 7.2 — Schema isolation

```
Command: grep -rn "from app.services\|from app.repositories" app/schemas/
Expected: 0 (schemas must be self-contained)
Result: ___
```

### 7.3 — No LLM contamination

```
Command: grep -rn "anthropic\|openai\|langchain\|llm\|gpt" app/ --include="*.py" | grep -v "test\|boundary\|#"
Expected: 0 (Stage 2 is fully deterministic)
Result: ___
```

### 7.4 — Working rules 11–14 compliance (NEW in v0.2)

Per handbook v0.2 working rules added for SaaS gap integration:

```
RULE 11 — Source attribution:
[ ] Every operational table row carries a resolvable source_id (verified in Phase 2.6)
[ ] source_registry.citation_preferred is non-empty for all active sources
[ ] source_registry.notes is non-empty for all active sources

RULE 12 — Schema non-collision:
Command: grep -rn "subscriptions\|plans\|usage_events\|webhook_subscriptions\|entitlements\|billing" alembic/ --include="*.py" | grep -v "#"
Expected: 0 (no table/column names that collide with future SaaS schema)
Result: ___

RULE 13 — Corpus version tracking:
[ ] PipelineReport dataclass includes corpus_version field
[ ] Ingestion pipeline run() populates corpus_version in return value
[ ] Corpus version is formatted as ISO timestamp or equivalent version string

RULE 14 — System/user data separation:
Command: grep -rn "user_id" alembic/versions/ --include="*.py" | grep -v "Stage 1\|users\|user_profiles\|#"
Expected: 0 references in Stage 2 migrations (all Stage 2 tables are system data)
Result: ___
```

### 7.5 — GDPR erasure compatibility (NEW in v0.2)

```
[ ] No Stage 2 operational table has a user_id column or FK to users
[ ] All Stage 2 tables contain system-scoped data only
[ ] Stage 2 tables can be preserved intact during a GDPR user data erasure
    (erasure targets users and user_profiles, not hs6_product/psr_rule/tariff_rate)
```

---

## DELIVERABLE FORMAT

```markdown
# STAGE 2 AUDIT REPORT: [UTC TIMESTAMP]

## STAGE 1 CONTRACT PRESERVATION
| Contract | Status |
|----------|--------|
| Health liveness | PASS/FAIL |
| Health readiness | PASS/FAIL |
| Whoami (valid) | PASS/FAIL |
| Whoami (no token) | PASS/FAIL |
| Request correlation | PASS/FAIL |
| Boundary stub | PASS/FAIL |
| Legal placeholder routes (v0.2) | PASS/FAIL/AMBER |
| docs/legal/ directory (v0.2) | PASS/FAIL/AMBER |
| BACKLOG.md SaaS checklist (v0.2) | PASS/FAIL/AMBER |

## DATABASE SCHEMA
| Table | Row Count | Expected | Status |
|-------|-----------|----------|--------|
| source_registry | [N] | ≥ 3 | OK/LOW/MISSING |
| hs6_product | [N] | ≥ 5,200 | OK/LOW/MISSING |
| ... | ... | ... | ... |

## DATA INTEGRITY
| Check | Expected | Actual | Status |
|-------|----------|--------|--------|
| HS6 orphans | 0 | [N] | PASS/FAIL |
| HS6 provenance | 0 invalid | [N] | PASS/FAIL |
| Rule-pathway linkage | 0 orphans | [N] | PASS/FAIL |
| Expression JSON valid | 100% | [N]% | PASS/FAIL |
| MFN coverage | 11 countries | [N] | PASS/FAIL |
| Tariff rate sanity | 0 invalid | [N] | PASS/FAIL |

## SOURCE ATTRIBUTION (v0.2)
| Check | Expected | Actual | Status |
|-------|----------|--------|--------|
| citation_preferred non-empty | All sources | [N]/[N] | PASS/FAIL |
| notes non-empty | All sources | [N]/[N] | PASS/FAIL |
| All operational rows have source_id | 0 NULL | [N] NULL | PASS/FAIL |
| PipelineReport.corpus_version present | YES | YES/NO | PASS/FAIL |

## CODE QUALITY
### RED findings
- [file:line] — [description]
### AMBER findings
- [file:line] — [description]

## TARIFF RESOLVER COVERAGE
| Corridor | Tier | Implication | Status |
|----------|------|-------------|--------|
| GHA→NGA | [N] | [value] | PASS/FAIL |
| ... | ... | ... | ... |

## TEST SUITE
| Metric | Value |
|--------|-------|
| Total tests | [N] |
| Pass rate | [N]/[N] |
| Coverage | [X]% |
| Expression validator tests | [N] |
| Tariff resolver tests | [N] |
| Integration tests | [N] |

## SAAS COMPATIBILITY (v0.2)
| Check | Status |
|-------|--------|
| No schema name collisions | PASS/FAIL |
| Corpus version tracking | PASS/FAIL |
| System/user data separation | PASS/FAIL |
| GDPR erasure compatible | PASS/FAIL |

## FROZEN CONTRACTS AFTER STAGE 2
[List every frozen contract from handbook §8, including v0.2 additions:
- source_registry.citation_preferred and notes mandatory
- PipelineReport.corpus_version field
- Storage path convention]

## BLOCKING ISSUES
1. [RED finding — description, fix estimate]

## WARNINGS
1. [AMBER finding — description]

## STAGE 3 READINESS VERDICT
[ ] Stage 1 contracts preserved
[ ] ≥ 5,200 HS6 rows loaded
[ ] ≥ 300 PSR rules promoted
[ ] Zero HS6 orphans
[ ] All 13 corridors return tariff data
[ ] Expression grammar validated
[ ] All tests pass
[ ] Zero dead imports
[ ] Migration round-trip clean
[ ] Source attribution complete (v0.2)
[ ] Corpus version tracking functional (v0.2)
[ ] System/user data cleanly separated (v0.2)

**VERDICT: READY / NOT READY for Stage 3**
```

---

## EXECUTION COMMANDS

```bash
# 1. Migration round-trip
alembic downgrade base && alembic upgrade head

# 2. Full test suite
pytest -q --tb=short

# 3. Coverage
pytest --cov=app --cov-report=term-missing -q 2>&1 | tail -20

# 4. Dead imports
ruff check app/ --select F401,F841

# 5. Type checking
mypy --strict app/

# 6. Import sanity
python -c "import app.main; print('Import OK')"

# 7. Start server
uvicorn app.main:app --port 8000 &
sleep 3

# 8. Contract tests (Phase 1 + Phase 5)
# [paste curl commands]

# 9. Database integrity queries (Phase 2)
# [paste psql commands]

# 10. Source attribution queries (Phase 2.6 — v0.2)
psql "$DATABASE_DIRECT_URL" -c "SELECT source_id, title FROM source_registry WHERE citation_preferred IS NULL OR citation_preferred = '';"
psql "$DATABASE_DIRECT_URL" -c "SELECT 'hs6_product', count(*) FROM hs6_product WHERE source_id IS NULL UNION ALL SELECT 'psr_rule', count(*) FROM psr_rule WHERE source_id IS NULL UNION ALL SELECT 'tariff_rate', count(*) FROM tariff_rate WHERE source_id IS NULL;"

# 11. Schema collision check (v0.2)
grep -rn "subscriptions\|plans\|usage_events\|webhook_subscriptions\|entitlements\|billing" alembic/ --include="*.py" | grep -v "#"

# 12. System/user data separation (v0.2)
grep -rn "user_id" alembic/versions/ --include="*.py" | grep -v "Stage 1\|users\|user_profiles\|#"

# 13. Stop server
kill %1

# 14. Secret scan
cd .. && gitleaks detect --config .gitleaks.toml --redact

# 15. CI status
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion'

# 16. SaaS groundwork preservation (v0.2)
curl -sf https://afcfta.live/terms | head -1
test -f docs/legal/README.md && echo "EXISTS" || echo "MISSING"
grep -c "T0\|T1\|T2" BACKLOG.md
```
