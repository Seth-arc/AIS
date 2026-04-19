# POST-STAGE AUDIT PROMPT — STAGE 3: ENGINE & VERTICAL SLICE (M4, M5)

> **Version:** v0.2
> **Aligned with:** `handbook_stage_3_engine_and_vertical_slice.md` v0.2 (2026-04-16)
> **Changes from v0.1:** Added SaaS extensibility working rule 12 compliance (Phase 10.4). Added `idx_decisions_user_computed` index verification for future usage metering (Phase 6.1). Added GDPR erasure compatibility check on decisions/audit_log (Phase 10.5). Added entitlements forward-compatibility constraint verification (Phase 8.3). Expanded frozen contracts to include SaaS extensibility commitments. Prior stage SaaS checks carried forward.

**Role:** Principal Engineer performing a line-level, zero-tolerance code quality and completeness audit of the Stage 3 (Engine & Vertical Slice) delivery before any Stage 4 conversation/UI work begins.

**Context:**
- Stage 3 covers M4 (Deterministic engine) and M5 (Decisions, audit, replay — VERTICAL SLICE COMPLETE).
- This is the most architecturally critical stage. The deterministic boundary becomes enforced, not just claimed.
- `EligibilityService.evaluate()` must produce byte-identical output for byte-identical input, forever.
- The hermetic context manager prevents network/clock/random access during evaluation.
- Replay reconstructs from `fact_set_snapshot`, never from live `case_facts`.
- The frozen contracts from this stage are permanent through Stages 4–5.
- Every schema marked `frozen=True` must actually be frozen in the Pydantic model.
- **New in v0.2:** Schema designs must accommodate future SaaS extensibility (entitlements, usage metering, GDPR erasure) without modifying Stage 3 frozen tables. The `decisions` table must have an index supporting usage metering queries. Append-only triggers on `decisions` must survive GDPR erasure of `users` table data.

**Audit timebox:** 90 minutes.

---

## PHASE 1: Prior Stage Contract Preservation

```
STAGE 1 CONTRACTS:
[ ] GET /api/v1/health/ → {"status":"ok"}
[ ] GET /api/v1/whoami (valid JWT) → 200 with email, supabase_user_id, display_name
[ ] GET /api/v1/whoami (no token) → 401
[ ] X-Request-Id echoed

STAGE 2 CONTRACTS:
[ ] GET /api/v1/hs/110311 → 200 with HS6 product data
[ ] GET /api/v1/rules?hs6=110311 → 200 with rules array
[ ] GET /api/v1/evidence?rule_type=CTH → 200 with requirements
[ ] GET /api/v1/tariffs?hs6=110311&exporter=GHA&importer=NGA&year=2026 → tier 2
[ ] GET /api/v1/tariffs?hs6=110311&exporter=ZAF&importer=NGA&year=2026 → tier 3
[ ] hs6_product count ≥ 5,200
[ ] psr_rule count ≥ 300 (non-GENERAL)
[ ] Zero HS6 orphans in applicability

STAGE 2 ATTRIBUTION (v0.2):
[ ] source_registry.citation_preferred non-empty for all active sources
[ ] PipelineReport.corpus_version field exists in ingestion code

STAGE 1 SAAS GROUNDWORK (v0.2):
[ ] Legal placeholder routes still live
[ ] BACKLOG.md SaaS gap checklist intact
```

If ANY core Stage 1/2 contract fails, STOP. Prior stage regression must be fixed first.
Attribution and SaaS groundwork failures are AMBER.

---

## PHASE 2: Deterministic Boundary Enforcement

This is the single most critical audit section. The deterministic boundary is the architectural cornerstone.

### 2.1 — Import-graph boundary test

```
Command: pytest tests/boundaries/test_no_llm_in_deterministic.py -v
Expected: ALL pass, no skips, no xfails
Result: ___

Verify the test covers these forbidden imports in app/services/deterministic/:
[ ] anthropic
[ ] openai
[ ] httpx
[ ] requests
[ ] urllib, urllib3
[ ] aiohttp
[ ] any module starting with llm_
[ ] app.services.llm, app.services.llm.*
[ ] random (from random import ...)
[ ] datetime.now() calls (AST-level check)
[ ] uuid.uuid4() / uuid.uuid1() in module scope

Manually verify the walker:
Command: pytest tests/boundaries/test_walker.py -v
Expected: Walker tests pass — correctly finds forbidden imports in synthetic files
Result: ___
```

### 2.2 — Hermetic context manager

```
[ ] app/core/hermetic.py exists
[ ] assert_hermetic() context manager defined
[ ] Patches: httpx, requests, urllib, aiohttp (all blocked inside context)
[ ] Patches: datetime.datetime.now → raises HermeticBoundaryViolation
[ ] Patches: random.random, random.randint → raises
[ ] HermeticBoundaryViolation exception class defined
[ ] Every call to EligibilityService.evaluate() is wrapped in assert_hermetic()

Verify with test:
Command: python -c "
import asyncio
from app.core.hermetic import assert_hermetic, HermeticBoundaryViolation
import httpx
async def test():
    with assert_hermetic():
        try:
            httpx.get('http://example.com')
            print('FAIL — httpx not blocked')
        except HermeticBoundaryViolation:
            print('PASS — httpx blocked')
asyncio.run(test())
"
Expected: PASS — httpx blocked
Result: ___
```

### 2.3 — No LLM contamination in service tree

```
Command: grep -rn "anthropic\|openai\|langchain\|llm\|gpt\|claude" app/services/deterministic/ --include="*.py" | grep -v "#\|docstring\|test"
Expected: 0 matches
Result: ___

Command: grep -rn "import httpx\|import requests\|from urllib" app/services/deterministic/ --include="*.py"
Expected: 0 matches
Result: ___
```

---

## PHASE 3: EligibilityDecision Schema Verification

```
3.1 — Schema exists and is frozen:
[ ] app/schemas/assessments.py (or equivalent) contains EligibilityDecision
[ ] EligibilityDecision has model_config with frozen=True
[ ] All 17 fields present (verify against architecture.md §9.5):
    [ ] eligible: bool
    [ ] pathway_used: str | None
    [ ] pathway_evaluations: list[PathwayEvaluation]
    [ ] rule_id: str | None
    [ ] rule_version_used: str | None
    [ ] rule_status: str
    [ ] tariff_outcome: TariffResolution | None
    [ ] evidence_required: list[EvidenceRequirement]
    [ ] confidence_class: str
    [ ] failure_codes: list[str]
    [ ] general_rules_applied: GeneralRulesResult | None
    [ ] fact_set_hash: str
    [ ] outcome_hash: str
    [ ] computation_ms: int
    [ ] computed_at: datetime
    [ ] hs6_code: str
    [ ] corridor: str (exporter-importer)

3.2 — Supporting schemas:
[ ] PathwayEvaluation — frozen=True
[ ] AtomicCheck — frozen=True
[ ] ExpressionResult — frozen=True
[ ] EvaluationResult — frozen=True
[ ] GeneralRulesResult — frozen=True
[ ] NormalizedFactSet — frozen=True

3.3 — No schema imports from services or repositories:
Command: grep -rn "from app.services\|from app.repositories" app/schemas/
Expected: 0
Result: ___
```

---

## PHASE 4: Canonical Hashing

```
4.1 — Canonical JSON helper:
[ ] app/core/canonical.py exists
[ ] canonical_json(payload) -> bytes — deterministic JSON serialization
[ ] sha256_canonical(payload) -> str — SHA-256 hex digest of canonical_json output

4.2 — Determinism test:
Command: python -c "
from app.core.canonical import canonical_json, sha256_canonical
import json

# Same data, different key order
a = {'z': 1, 'a': 2, 'nested': {'b': 3, 'a': 1}}
b = {'a': 2, 'z': 1, 'nested': {'a': 1, 'b': 3}}
assert canonical_json(a) == canonical_json(b), 'Key order not normalized'
assert sha256_canonical(a) == sha256_canonical(b), 'Hash differs for same data'
print('PASS — canonical hashing is deterministic')
"
Expected: PASS
Result: ___

4.3 — outcome_hash exclusion:
[ ] computation_ms is excluded from outcome_hash calculation
[ ] computed_at is excluded from outcome_hash calculation
[ ] Verify with test: two decisions with different computation_ms produce same outcome_hash
```

---

## PHASE 5: Nine-Step Engine Orchestration

Verify the documented 9-step execution order in EligibilityService.evaluate():

```
Step 1 — Resolve HS6 → ClassificationService (or inline lookup)
[ ] Implemented
[ ] Returns HS6 product record or raises NotFoundException

Step 2 — Fetch PSR rules → RuleResolutionService.resolve()
[ ] Implemented
[ ] Returns rules in priority order (direct > heading > chapter > general)

Step 3 — Expand pathways → from resolved rules
[ ] Implemented
[ ] Each rule's pathways retrieved

Step 4 — Normalize facts → FactNormalizationService.normalize()
[ ] Implemented
[ ] Validates against FACT_KEYS registry
[ ] Returns NormalizedFactSet with type-checked values

Step 5 — Evaluate expressions → ExpressionEvaluator.evaluate()
[ ] Implemented for ALL atom types: WO, CTH, CTSH, CC, VNM, VA, PROCESS
[ ] Returns EvaluationResult with satisfied/failed/insufficient

Step 6 — Apply general rules → GeneralOriginRulesService
[ ] Cumulation logic implemented
[ ] Tolerance (de minimis) logic implemented
[ ] Minimal operations exclusions implemented

Step 7 — Apply status overlay → StatusService
[ ] rule_status overlay from status_assertion (or default "agreed")
[ ] tariff_status overlay
[ ] corridor_status overlay

Step 8 — Compute tariff → TariffResolutionService (already from Stage 2)
[ ] Called within engine orchestration
[ ] Result embedded in EligibilityDecision.tariff_outcome

Step 9 — Generate evidence → EvidenceService
[ ] Evidence requirements fetched for the resolved rule_type
[ ] Result embedded in EligibilityDecision.evidence_required

ORCHESTRATION INTEGRITY:
[ ] Steps execute in exactly this order
[ ] No step is skipped on any code path
[ ] Failure at any step produces a structured failure (not an unhandled exception)
[ ] The entire evaluate() call is wrapped in assert_hermetic()
```

---

## PHASE 6: Decision Persistence and Replay (M5)

### 6.1 — Database tables

```
[ ] decisions table exists with:
    - decision_id UUID PK
    - case_id UUID FK to cases
    - user_id UUID FK to users
    - fact_set_hash TEXT NOT NULL
    - fact_set_snapshot JSONB NOT NULL
    - outcome_hash TEXT NOT NULL
    - outcome JSONB NOT NULL
    - rule_version_used TEXT
    - computation_ms INT
    - computed_at TIMESTAMPTZ
    - created_at TIMESTAMPTZ

[ ] idx_decisions_user_computed index exists (NEW in v0.2):
    Command: psql "$DATABASE_DIRECT_URL" -c "\di" | grep "idx_decisions_user_computed"
    Expected: Index on (user_id, computed_at) for future usage metering queries
    Result: ___

[ ] decision_evaluations table exists (per-pathway evaluation records)

[ ] audit_log table exists with:
    - log_id UUID PK
    - decision_id UUID FK to decisions
    - actor_id UUID FK to users
    - action TEXT
    - payload JSONB
    - created_at TIMESTAMPTZ

[ ] cases table exists with:
    - case_id UUID PK
    - user_id UUID FK to users
    - title TEXT
    - hs6_code TEXT
    - exporter_country TEXT
    - importer_country TEXT
    - created_at TIMESTAMPTZ
    - updated_at TIMESTAMPTZ
    - deleted_at TIMESTAMPTZ (soft delete)

[ ] case_facts table exists with:
    - fact_id UUID PK
    - case_id UUID FK to cases
    - fact_key TEXT
    - fact_value JSONB
    - superseded_by UUID FK to case_facts (nullable)
    - created_at TIMESTAMPTZ
    - Partial unique index on (case_id, fact_key) WHERE superseded_by IS NULL
```

### 6.2 — Append-only triggers

```
[ ] decisions table has an append-only trigger (INSERT only, no UPDATE/DELETE)
    Verify: Attempt to UPDATE decisions SET outcome='{}' → trigger raises
    Result: ___

[ ] audit_log table has an append-only trigger
    Verify: Attempt to DELETE FROM audit_log → trigger raises
    Result: ___
```

### 6.3 — Replay mechanism

```
[ ] POST /api/v1/decisions/{id}/replay exists
[ ] Replay reconstructs from fact_set_snapshot (NEVER live case_facts)
[ ] Replay re-runs evaluate() with the snapshotted facts
[ ] Replay compares outcome_hash (new vs original)
[ ] Response includes outcome_match: bool

Verify replay works:
Command: Create a decision via the API, then replay it.
Expected: outcome_match: true
Result: ___
```

### 6.4 — Fact supersession

```
[ ] Posting a new value for an existing fact_key marks the old fact as superseded
[ ] Only the latest (non-superseded) fact for each key is used in evaluation
[ ] Superseded facts are preserved (not deleted) for audit trail
```

---

## PHASE 7: Golden Test Suite

```
7.1 — Golden tests exist:
Command: pytest tests/golden/ --collect-only -q 2>&1 | tail -1
Expected: ≥ 10 tests collected
Result: ___

7.2 — All golden tests pass:
Command: pytest tests/golden/ -v
Expected: ALL pass, 0 failures
Result: ___

7.3 — Golden cases cover all pathway types:
[ ] WO (wholly obtained) — at least 2 cases
[ ] CTH (change of tariff heading) — at least 2 cases
[ ] VNM (value of non-originating materials) — at least 2 cases
[ ] VA (value added) — at least 1 case
[ ] PROCESS (specific processing) — at least 2 cases

7.4 — Golden cases cover edge scenarios:
[ ] Cumulation — at least 2 tests
[ ] Tolerance — at least 2 tests
[ ] Combined expressions (AND/OR) — at least 5 tests
[ ] General rules fallback — at least 3 tests
```

---

## PHASE 8: Authorization and Isolation

```
8.1 — User isolation (IDOR protection):
[ ] User A cannot access User B's case (returns 404, not 403)
[ ] User A cannot access User B's decision
[ ] User A cannot access User B's facts
[ ] ≥ 5 authorization tests exist

8.2 — Soft-delete isolation:
[ ] Soft-deleted case not returned in GET /cases list
[ ] Soft-deleted case's decisions still accessible by decision_id
[ ] Soft-deleted case's audit_log entries preserved

8.3 — Entitlements forward-compatibility (NEW in v0.2):
Per handbook v0.2 Prompt 14 and SaaS gap §1.2, verify:
[ ] No plan/tier field exists on users or cases table (deferred to post-pilot)
[ ] API rate limits are not user-tier-aware yet (that is Stage 5 / post-pilot)
[ ] The schema design does NOT foreclose adding a subscriptions or plans table later
    (i.e., no enum values or CHECK constraints that would conflict)
```

---

## PHASE 9: Code Quality Deep Dive

### 9.1 — Service files

For each service under `app/services/deterministic/`:

```
[ ] eligibility_service.py
    - evaluate() is the only public entry point
    - Wrapped in assert_hermetic()
    - Returns EligibilityDecision (frozen schema)
    - No direct DB access (goes through repositories)
    - ≤ 100 lines for the orchestration method
    - Every error path produces a structured failure code

[ ] rule_resolution_service.py
    - resolve() returns rules in priority order
    - No network calls

[ ] expression_evaluator.py
    - evaluate() is a pure function
    - Handles all atom types
    - Returns EvaluationResult with clear satisfied/failed/insufficient

[ ] fact_normalization_service.py
    - normalize() validates against FACT_KEYS
    - Returns typed NormalizedFactSet
    - Derived variables (vnom_percent, va_percent) computed here

[ ] general_origin_rules_service.py
    - Cumulation, tolerance, minimal operations
    - No network calls

[ ] status_service.py
    - overlay() reads from status_assertion table
    - Defaults to "agreed" when no assertion exists

[ ] evidence_service.py
    - requirements_for() returns list of requirements
    - No side effects

[ ] audit_service.py
    - persist_decision() writes to decisions + audit_log
    - replay() reconstructs from fact_set_snapshot (NEVER live case_facts)
    - replay asserts byte-identical outcome_hash
```

### 9.2 — Dead code scan

```
Command: ruff check app/ --select F401,F841
Expected: 0 violations
Result: ___

Command: mypy --strict app/services/deterministic/
Expected: 0 errors
Result: ___

Command: grep -rn "pass$" app/services/deterministic/ | grep -v "__init__\|abstract"
Expected: 0 empty function bodies
Result: ___
```

### 9.3 — Test coverage on services

```
Command: pytest --cov=app/services --cov-report=term-missing -q 2>&1 | grep -E "TOTAL|services/"
Expected: ≥ 80% on app/services/
Result: ___
```

---

## PHASE 10: Frozen Contracts and SaaS Extensibility

### 10.1 — Core frozen contracts inventory

List every frozen contract from Stage 3 §8 and verify it exists and is correct:

```
[ ] EligibilityDecision schema — all 17 fields, frozen=True
[ ] canonical_json + sha256_canonical — functions exist with correct signatures
[ ] assert_hermetic() — context manager exists and blocks I/O
[ ] Boundary test forbidden-imports list — test file covers all listed modules
[ ] 9-step engine orchestration — order matches docs/concepts/eligibility-engine.md
[ ] users/user_profiles/api_keys schemas — Migration 4 (or equivalent)
[ ] cases/case_documents/case_facts schemas — Migration 5 with partial unique index
[ ] decisions/decision_evaluations/audit_log — Migration 6 with append-only triggers
[ ] POST /api/v1/auth/sync shape
[ ] POST/GET/PATCH/DELETE /api/v1/cases — five-route CRUD
[ ] GET/POST/PATCH /api/v1/cases/{case_id}/facts — supersession-aware
[ ] POST /api/v1/cases/{case_id}/decisions — with three response headers
[ ] GET /api/v1/decisions/{id} shape
[ ] POST /api/v1/decisions/{id}/replay — returns ReplayResult with outcome_match
[ ] GET /api/v1/decisions/{id}/trace — returns DecisionTraceResponse
[ ] Replay snapshot rule — fact_set_snapshot, not live case_facts
[ ] outcome_hash exclusion rule — computation_ms and computed_at excluded
[ ] First ≥ 10 golden case YAMLs — immutable
```

### 10.2 — SaaS extensibility frozen contracts (NEW in v0.2)

```
[ ] idx_decisions_user_computed index exists on decisions(user_id, computed_at)
    Purpose: supports future usage metering materialized views (SaaS gap §1.4)
[ ] decisions and audit_log append-only triggers do NOT reference users table data
    Purpose: GDPR erasure of users.email does not violate triggers (SaaS gap §6.1)
[ ] No plan, tier, subscription, or entitlement columns on users, cases, or decisions
    Purpose: these are deferred to post-pilot; adding them later via new tables + FK is the approved path
[ ] API route shapes and response bodies are frozen; adding response headers is permitted
    Purpose: rate-limit headers (SaaS gap §5.2) can be added without breaking contracts
```

### 10.3 — Schema non-collision check (v0.2)

```
Command: grep -rn "subscriptions\|plans\|usage_events\|webhook_subscriptions\|entitlements\|billing" alembic/ --include="*.py" | grep -v "#"
Expected: 0 (no premature SaaS schema in Stage 3 migrations)
Result: ___
```

### 10.4 — GDPR erasure compatibility (v0.2)

```
[ ] Append-only triggers on decisions reference decision columns only, not users
[ ] A hypothetical UPDATE users SET email='[redacted]' would NOT trigger any cascade
    that violates decisions or audit_log integrity
[ ] audit_log preserves actor_id (UUID) but does not join to users.email at write time
```

---

## DELIVERABLE FORMAT

```markdown
# STAGE 3 AUDIT REPORT: [UTC TIMESTAMP]

## PRIOR STAGE CONTRACTS
| Stage | Contract | Status |
|-------|----------|--------|
| 1 | Health endpoints | PASS/FAIL |
| 1 | Auth | PASS/FAIL |
| 2 | HS6 data | PASS/FAIL |
| 2 | Rules API | PASS/FAIL |
| 2 | Tariffs API | PASS/FAIL |
| 2 | Source attribution (v0.2) | PASS/FAIL/AMBER |

## DETERMINISTIC BOUNDARY
| Check | Status | Detail |
|-------|--------|--------|
| Import-graph test | PASS/FAIL | [N] assertions |
| Hermetic context | PASS/FAIL | Blocks httpx/requests/datetime.now |
| No LLM in services | PASS/FAIL | [N] files scanned |
| Walker tests | PASS/FAIL | |

## ENGINE ORCHESTRATION
| Step | Implemented | Tested | Notes |
|------|-------------|--------|-------|
| 1. HS6 resolve | YES/NO | YES/NO | |
| 2. PSR fetch | YES/NO | YES/NO | |
| ... | ... | ... | ... |
| 9. Evidence | YES/NO | YES/NO | |

## DECISION PERSISTENCE
| Feature | Status | Detail |
|---------|--------|--------|
| decisions table | EXISTS/MISSING | append-only trigger |
| audit_log table | EXISTS/MISSING | append-only trigger |
| idx_decisions_user_computed (v0.2) | EXISTS/MISSING | usage metering support |
| Replay works | PASS/FAIL | outcome_match: [true/false] |
| Fact supersession | PASS/FAIL | |

## GOLDEN SUITE
| Metric | Value |
|--------|-------|
| Total cases | [N] |
| Pass rate | [N]/[N] |
| WO coverage | [N] tests |
| CTH coverage | [N] tests |
| VNM/VA coverage | [N] tests |
| Cumulation tests | [N] |
| Tolerance tests | [N] |

## AUTHORIZATION
| Test | Status |
|------|--------|
| IDOR protection | PASS/FAIL |
| Soft-delete isolation | PASS/FAIL |
| Auth test count | [N] |
| Entitlements forward-compatible (v0.2) | PASS/FAIL |

## CODE QUALITY
| Metric | Value |
|--------|-------|
| Dead imports | [N] |
| mypy strict errors | [N] |
| Service coverage | [X]% |
| Empty function bodies | [N] |

## SAAS EXTENSIBILITY (v0.2)
| Check | Status |
|-------|--------|
| idx_decisions_user_computed | EXISTS/MISSING |
| GDPR erasure compatible | PASS/FAIL |
| No schema name collisions | PASS/FAIL |
| No premature entitlement columns | PASS/FAIL |

## FROZEN CONTRACTS VERIFICATION
[List all 18+ core contracts with VERIFIED / NOT FOUND]
[List 4 SaaS extensibility contracts with VERIFIED / NOT FOUND]

## BLOCKING ISSUES
1. [description, fix estimate]

## STAGE 4 READINESS VERDICT
[ ] Deterministic boundary enforced
[ ] Engine produces correct decisions for all golden cases
[ ] Replay is byte-identical
[ ] Append-only triggers active on decisions + audit_log
[ ] ≥ 10 golden cases, all pass
[ ] IDOR protection tested
[ ] All frozen contracts verified
[ ] Zero dead imports
[ ] mypy strict clean on deterministic services
[ ] Usage metering index present (v0.2)
[ ] GDPR erasure compatible (v0.2)
[ ] Entitlements forward-compatible (v0.2)

**VERDICT: READY / NOT READY for Stage 4**
```

---

## EXECUTION COMMANDS

```bash
# 1. Migration round-trip
alembic downgrade base && alembic upgrade head

# 2. Boundary tests
pytest tests/boundaries/ -v

# 3. Golden suite
pytest tests/golden/ -v

# 4. Full suite
pytest -q --tb=short

# 5. Coverage on services
pytest --cov=app/services --cov-report=term-missing -q

# 6. Dead imports
ruff check app/ --select F401,F841

# 7. Type checking
mypy --strict app/services/deterministic/

# 8. Hermetic test
python -c "[hermetic boundary test from Phase 2.2]"

# 9. Canonical hash test
python -c "[canonical hash test from Phase 4.2]"

# 10. Start server
uvicorn app.main:app --port 8000 &
sleep 3

# 11. Replay test
# [curl commands from Phase 6.3]

# 12. Authorization tests
pytest tests/integration/ -k "auth" -v

# 13. Usage metering index check (v0.2)
psql "$DATABASE_DIRECT_URL" -c "\di" | grep "idx_decisions_user_computed"

# 14. Schema collision check (v0.2)
grep -rn "subscriptions\|plans\|usage_events\|entitlements\|billing" alembic/ --include="*.py" | grep -v "#"

# 15. Stop server
kill %1

# 16. CI status
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion'
```
