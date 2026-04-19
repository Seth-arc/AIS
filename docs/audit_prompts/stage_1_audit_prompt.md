# POST-STAGE AUDIT PROMPT — STAGE 1: FOUNDATION (M0)

> **Version:** v0.2
> **Aligned with:** `handbook_stage_1_foundation.md` v0.2 (2026-04-16)
> **Changes from v0.1:** Added SaaS launch gap analysis groundwork verification (Phase 8). Legal placeholder routes, `docs/legal/` directory, and BACKLOG.md 30-item checklist are now audited. Docs README updated from 5 to 6 canonical documents. No changes to frozen contracts or prompt count.

**Role:** Principal Engineer performing a line-level, zero-tolerance code quality and completeness audit of the Stage 1 (Foundation) delivery before any Stage 2 work begins.

**Context:**
- Stage 1 covers Milestone M0 only: repo bootstrap, CI, hosting, auth, health endpoints, frontend scaffold, deployment wiring.
- Stage 1 delivers zero business logic. It delivers the shell that every subsequent stage builds on.
- If Stage 1 has dead code, dangling imports, broken wiring, or incomplete contracts, every downstream stage inherits the debt.
- The frozen contracts from Stage 1 §7 are permanent — they cannot change without re-running this audit.
- **New in v0.2:** Stage 1 also lays SaaS operational groundwork — legal directory structure, BACKLOG seeding with SaaS gap checklist, and legal placeholder routes — that later stages and the SaaS launch gap analysis depend on.

**Audit timebox:** 60 minutes. If you exceed this, Stage 1 was not complete — return to it.

---

## PHASE 1: Repository Structure — File-by-File Existence Check

Walk the entire repository tree. For EACH path below, report one of: `EXISTS` | `MISSING` | `WRONG_LOCATION` | `EMPTY_STUB_ONLY`.

Do not skip any line. Do not summarize. Report every single path.

```
ROOT:
├── .gitignore                          # Covers Python, Node, macOS, IDE, Docker, .env, Supabase
├── .editorconfig                       # UTF-8, LF, 2-space JS/TS, 4-space Python
├── .gitleaks.toml                      # Custom rules for Supabase + Anthropic keys
├── .pre-commit-config.yaml             # gitleaks hook
├── .github/workflows/ci.yml            # 4 jobs: lint, test, frontend-build, docker-build
├── docker-compose.dev.yml              # Single api service, no DB, no Redis
├── render.yaml                         # Single web service, frankfurt, free tier
├── BACKLOG.md                          # Must contain 30-item SaaS gap checklist (see Phase 8)
├── README.md                           # Local-dev setup instructions
├── docs/
│   ├── README.md                       # Lists 6 canonical documents (prd, data-strategy, architecture, build-plan, saas_launch_gap_analysis, handbook)
│   └── legal/
│       └── README.md                   # Lists 6 T0 legal documents (ToS, Privacy, Cookie/Consent, DPA, Source Attribution, AUP)

BACKEND (ROOT-LEVEL):
├── pyproject.toml                      # Python 3.12, ruff, mypy strict, pytest config
├── Dockerfile                          # Multi-stage, <500MB target
├── .env.example                        # Every env var documented
├── scripts/
│   └── dev.sh                          # Executable, runs uvicorn --reload
├── app/
│   ├── __init__.py
│   ├── main.py                         # FastAPI app, middleware, exception handlers
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py                   # Pydantic Settings module
│   │   ├── auth.py                     # decode_supabase_jwt, AuthenticatedUser
│   │   ├── exceptions.py               # AISException hierarchy (5 classes)
│   │   └── logging.py                  # JSON logging, request_id context var
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py                     # SQLAlchemy declarative base
│   │   ├── session.py                  # async session factory
│   │   └── models/
│   │       ├── __init__.py
│   │       └── user.py                 # User + UserProfile
│   ├── api/
│   │   ├── __init__.py
│   │   ├── router.py                   # api_router prefix=/api/v1
│   │   ├── deps.py                     # get_current_user, get_session
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── health.py               # GET /, GET /ready
│   │       └── whoami.py               # GET /whoami
│   ├── repositories/
│   │   ├── __init__.py
│   │   └── users_repository.py         # ensure_user()
│   ├── schemas/                        # (may be empty at Stage 1)
│   │   └── __init__.py
│   └── services/                       # (must be empty at Stage 1)
│       └── __init__.py
├── alembic/
│   ├── env.py
│   └── versions/
│       └── <hash>_initial_users.py     # Migration 1: users + user_profiles
└── tests/
    ├── conftest.py                     # Synthetic env, jwt_secret fixture
    ├── unit/
    │   ├── test_config.py
    │   ├── test_logging.py
    │   ├── test_auth.py
    │   ├── test_request_id_middleware.py
    │   └── test_users_repository.py
    ├── integration/                    # (may be empty at Stage 1)
    ├── fixtures/                       # (may be empty at Stage 1)
    └── boundaries/
        └── test_no_llm_in_deterministic.py  # Trivial stub

FRONTEND:
├── frontend/
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── next.config.ts (or .mjs)
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   ├── .env.example
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx              # Root layout
│   │   │   ├── page.tsx                # Landing placeholder
│   │   │   ├── login/
│   │   │   │   └── page.tsx            # Supabase Auth UI
│   │   │   ├── app/
│   │   │   │   └── page.tsx            # Protected route, calls /whoami
│   │   │   ├── terms/
│   │   │   │   └── page.tsx            # Legal placeholder: Terms of Service
│   │   │   ├── privacy/
│   │   │   │   └── page.tsx            # Legal placeholder: Privacy Policy
│   │   │   ├── sources/
│   │   │   │   └── page.tsx            # Legal placeholder: Source Attribution
│   │   │   ├── acceptable-use/
│   │   │   │   └── page.tsx            # Legal placeholder: Acceptable Use Policy
│   │   │   └── api/
│   │   │       └── v1/
│   │   │           └── [...path]/
│   │   │               └── route.ts    # Server-side API proxy
│   │   ├── lib/
│   │   │   └── supabase/               # SSR client helpers
│   │   └── components/
│   │       └── ui/                     # shadcn/ui components
```

---

## PHASE 2: Dead Code and Spaghetti Detection

For each file that EXISTS, perform these checks. Flag violations as RED.

### 2.1 — Import hygiene (every .py file under app/)

```
For EACH Python file:
[ ] Count total imports. Count how many imported names are actually used in the file body.
    Flag any unused import as RED: "DEAD IMPORT: {file}:{line} imports {name} but never uses it"
[ ] Flag any wildcard import (from X import *) as RED.
[ ] Flag any circular import (A imports B which imports A) as RED.
    Test: run `python -c "import app.main"` — if it fails with ImportError, there is a cycle.
[ ] Flag any import of a module that does not exist in the repo as RED.
```

### 2.2 — Unreachable code detection

```
For EACH Python file:
[ ] Identify any function or class that is defined but never called/referenced from any other file.
    Use: `grep -rn "function_name" app/ tests/ | wc -l`
    If count == 1 (only the definition), flag as AMBER: "POTENTIALLY DEAD: {file}.{function_name}"
[ ] Identify any `if False:`, `if 0:`, or `# TODO` blocks containing actual code. Flag as RED.
[ ] Identify any commented-out function bodies (more than 3 consecutive commented lines of code). Flag as AMBER.
```

### 2.3 — Spaghetti detection

```
[ ] ROUTE HANDLERS: Open every file in app/api/v1/.
    For each handler function, count lines of business logic (excluding validation, dependency injection, and return).
    If any handler has > 10 lines of logic, flag as AMBER: "FAT HANDLER: {file}.{function} has {N} logic lines — extract to service"
[ ] REPOSITORY METHODS: Open app/repositories/users_repository.py.
    If any method contains conditional business logic (if/else beyond null checks), flag as RED: "LOGIC LEAK: {method} contains business logic in repository layer"
[ ] CROSS-LAYER IMPORTS:
    - Does any file in app/api/ import directly from app/db/? Flag RED (must go through deps.py or services).
    - Does any file in app/repositories/ import from app/api/? Flag RED.
    - Does app/main.py import from app/repositories/ directly? Flag RED (should go through api/router).
```

### 2.4 — Frontend dead code

```
For EACH .tsx/.ts file in frontend/src/:
[ ] Are there any exported components/functions that are never imported by any other file?
    Use: `grep -rn "ComponentName" frontend/src/ | wc -l`
[ ] Are there any unused npm packages in package.json?
    Run: `cd frontend && npx depcheck --ignores="@types/*,postcss,autoprefixer"` or equivalent.
    Flag each unused package as AMBER.
```

---

## PHASE 3: Frozen Contract Verification

Test every contract from Stage 1 §7. Each must pass exactly. No approximations.

```
CONTRACT 1 — Health liveness:
Command: curl -sf http://localhost:8000/api/v1/health/ | python -c "import sys,json; d=json.load(sys.stdin); assert d=={'status':'ok'}, f'WRONG: {d}'; print('PASS')"
Expected: PASS
Result: ___

CONTRACT 2 — Health readiness (DB up):
Command: curl -sf http://localhost:8000/api/v1/health/ready | python -c "import sys,json; d=json.load(sys.stdin); assert d=={'status':'ok','database':'ok'}, f'WRONG: {d}'; print('PASS')"
Expected: PASS
Result: ___

CONTRACT 3 — Health readiness (DB down):
Command: [Stop DB or corrupt DATABASE_URL, then call /health/ready]
Expected: HTTP 503, body contains {"status":"degraded","database":"unreachable"}
Result: ___

CONTRACT 4 — Whoami (valid JWT):
Command: curl -sf -H "Authorization: Bearer $DEV_JWT" http://localhost:8000/api/v1/whoami | python -c "import sys,json; d=json.load(sys.stdin); assert 'email' in d and 'supabase_user_id' in d and 'display_name' in d; print('PASS')"
Expected: PASS
Result: ___

CONTRACT 5 — Whoami (no token):
Command: curl -s -w "%{http_code}" http://localhost:8000/api/v1/whoami
Expected: 401, body matches {"error": {"code": "auth_error", "message": "..."}}
Result: ___

CONTRACT 6 — Whoami (malformed token):
Command: curl -s -w "%{http_code}" -H "Authorization: Bearer garbage.token.here" http://localhost:8000/api/v1/whoami
Expected: 401
Result: ___

CONTRACT 7 — Whoami (Bearer prefix missing):
Command: curl -s -w "%{http_code}" -H "Authorization: $DEV_JWT" http://localhost:8000/api/v1/whoami
Expected: 401 with code "missing_bearer"
Result: ___

CONTRACT 8 — Request correlation:
Command: curl -sf -D- http://localhost:8000/api/v1/health/ | grep -i "x-request-id"
Expected: X-Request-Id header present in response
Result: ___

CONTRACT 9 — Request correlation (forwarded):
Command: curl -sf -D- -H "X-Request-Id: test-1234" http://localhost:8000/api/v1/health/ | grep "test-1234"
Expected: Same X-Request-Id echoed back
Result: ___

CONTRACT 10 — Docker entrypoint:
Command: grep -E "alembic upgrade head.*uvicorn" Dockerfile
Expected: Both commands present in CMD or entrypoint
Result: ___

CONTRACT 11 — Alembic uses DATABASE_DIRECT_URL:
Command: grep "DATABASE_DIRECT_URL" alembic/env.py
Expected: Found
Result: ___
```

---

## PHASE 4: Test Suite Integrity

```
4.1 — Test count:
Command: pytest --collect-only -q 2>&1 | tail -1
Expected: ≥ 5 tests collected
Result: ___

4.2 — All tests pass:
Command: pytest -q --tb=short
Expected: All pass, 0 failures, 0 errors
Result: ___

4.3 — Boundary stub exists and passes:
Command: pytest tests/boundaries/ -v
Expected: test_no_llm_in_deterministic passes (even if trivially)
Result: ___

4.4 — Coverage:
Command: pytest --cov=app --cov-report=term-missing -q 2>&1 | grep TOTAL
Result: ___% (record as Stage 1 baseline)

4.5 — Migration round-trip:
Command: alembic downgrade base && alembic upgrade head
Expected: Both succeed, exit code 0
Result: ___
```

---

## PHASE 5: CI Pipeline

```
5.1 — Workflow file:
Command: cat .github/workflows/ci.yml | grep "jobs:" -A 100 | grep -E "^\s+\w+:" | head -10
Expected: 4 jobs: lint, test, frontend-build, docker-build (names may vary)
Result: ___

5.2 — gitleaks:
Command: gitleaks detect --config .gitleaks.toml --redact
Expected: No leaks
Result: ___

5.3 — Latest CI run:
Command: gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion'
Expected: "success"
Result: ___
```

---

## PHASE 6: Configuration Completeness

```
6.1 — .env.example coverage:
Command: grep -rn "settings\.\|os\.environ\|os\.getenv" app/ | grep -oP '(?:settings\.)[A-Z_]+|(?:environ\.get\(|getenv\()["\x27]([A-Z_]+)' | sort -u > /tmp/code_vars.txt
         grep -oP '^[A-Z_]+' .env.example | sort -u > /tmp/example_vars.txt
         comm -23 /tmp/code_vars.txt /tmp/example_vars.txt
Expected: Empty (every env var used in code is documented in .env.example)
Result: ___

6.2 — No hardcoded values:
Command: grep -rn "localhost\|127\.0\.0\.1\|5432\|6543" app/ --include="*.py" | grep -v "test\|#\|docstring"
Expected: Zero matches in non-test, non-comment code
Result: ___

6.3 — Pydantic Settings strict:
[ ] app/core/config.py uses pydantic-settings with model_config
[ ] Every field has a type annotation
[ ] No field has a hardcoded default for a secret (DATABASE_URL, JWT_SECRET, etc.)
[ ] Fields with safe defaults (LOG_LEVEL, ENVIRONMENT) are documented
```

---

## PHASE 7: Deployment Readiness

```
7.1 — Dockerfile:
[ ] Multi-stage build (builder + runtime)
[ ] Runtime image does NOT contain pip, gcc, or build tools
[ ] HEALTHCHECK instruction present pointing to /api/v1/health/
[ ] No COPY of .env or secrets
[ ] Final image target < 500MB:
    Command: docker build -t stage1-audit . && docker images stage1-audit --format "{{.Size}}"
    Result: ___

7.2 — docker-compose.dev.yml:
[ ] Single service 'api'
[ ] Mounts app/ read-only
[ ] No database service (uses remote Supabase)
[ ] No Redis

7.3 — render.yaml:
[ ] type: web, plan: free, region: frankfurt
[ ] healthCheckPath: /api/v1/health/
[ ] All secret env vars marked sync: false
[ ] autoDeploy: true on main

7.4 — DNS and TLS (manual check):
[ ] curl -sf https://api.afcfta.live/api/v1/health/ returns 200
[ ] curl -sf https://afcfta.live returns landing placeholder HTML
[ ] Both use HTTPS (TLS valid)
```

---

## PHASE 8: Frontend Scaffold Integrity

```
8.1 — Build succeeds:
Command: cd frontend && pnpm install --frozen-lockfile && pnpm build
Expected: Exit code 0, no TypeScript errors
Result: ___

8.2 — Landing page renders:
[ ] frontend/src/app/page.tsx is a Server Component (no "use client")
[ ] Contains "afcfta.live" as h1
[ ] Contains "Sign in" link to /login
[ ] Footer contains links to /terms, /privacy, /sources (per handbook v0.2 Prompt 20)
[ ] No fetch calls, no Supabase client imports
[ ] Metadata export with title and description

8.3 — API proxy:
[ ] frontend/src/app/api/v1/[...path]/route.ts exists
[ ] Returns 401 for unauthenticated requests
[ ] Never forwards cookies or Host header
[ ] Never logs Authorization header (grep for console.log.*auth)
[ ] 15-second timeout configured

8.4 — No business logic in frontend:
Command: grep -rn "eligib\|tariff\|pathway\|evidence\|confidence\|hs6_\|psr_" frontend/src/ --include="*.ts" --include="*.tsx"
Expected: Zero matches (all business logic is backend-only at Stage 1)
Result: ___
```

---

## PHASE 9: SaaS Launch Groundwork (NEW in v0.2)

This phase verifies the SaaS operational scaffolding added by the v0.2 handbook integration of `saas_launch_gap_analysis.md`.

### 9.1 — Legal placeholder routes

```
[ ] /terms route exists: frontend/src/app/terms/page.tsx
    Content: placeholder page indicating ToS is not yet drafted
[ ] /privacy route exists: frontend/src/app/privacy/page.tsx
    Content: placeholder page indicating Privacy Policy is not yet drafted
[ ] /sources route exists: frontend/src/app/sources/page.tsx
    Content: placeholder page indicating Source Data Attribution is not yet drafted
[ ] /acceptable-use route exists: frontend/src/app/acceptable-use/page.tsx
    Content: placeholder page indicating AUP is not yet drafted

Live verification:
Command: curl -sf https://afcfta.live/terms | head -5
Expected: Returns HTML (not 404)
Result: ___

Command: curl -sf https://afcfta.live/privacy | head -5
Expected: Returns HTML (not 404)
Result: ___

Command: curl -sf https://afcfta.live/sources | head -5
Expected: Returns HTML (not 404)
Result: ___

Command: curl -sf https://afcfta.live/acceptable-use | head -5
Expected: Returns HTML (not 404)
Result: ___
```

### 9.2 — Legal documentation directory

```
[ ] docs/legal/README.md exists
[ ] Lists all 6 T0 legal documents:
    [ ] Terms of Service — marked as "Not yet drafted"
    [ ] Privacy Policy — marked as "Not yet drafted"
    [ ] Cookie/Consent Notice — marked as "Not yet drafted"
    [ ] Data Processing Agreement template — marked as "Not yet drafted"
    [ ] Source Data Attribution page — marked as "Not yet drafted"
    [ ] Acceptable Use Policy — marked as "Not yet drafted"
[ ] Each item references saas_launch_gap_analysis.md §T0
```

### 9.3 — BACKLOG.md SaaS gap checklist

```
[ ] BACKLOG.md exists at repo root
[ ] Contains "SaaS Launch Gap Items" section (or equivalent)
[ ] Contains the 30-item checklist from saas_launch_gap_analysis.md §Summary Checklist
[ ] Preserves tier, blocks-launch, blocks-pilot, and status columns
[ ] Includes "Target Milestone" column with assignments:
    - T0 items (0.1–0.6): M13 exit criteria or M14
    - T1 items (1.1–1.4): Post-pilot (architecture decision now)
    - T2 items (2.1–2.4): M12 exit criteria
    - T3 items (3.1–3.3): Post-pilot backlog
    - T4 items (4.1–4.3): M13 or post-pilot
    - T5 items (5.1–5.4): Pre-Persona D onboarding
    - T6 items (6.1–6.3): M12 exit criteria
    - T7 items (7.1–7.3): Pre-pilot

Verification:
Command: grep -c "T0\|T1\|T2\|T3\|T4\|T5\|T6\|T7" BACKLOG.md
Expected: ≥ 30 tier references
Result: ___
```

### 9.4 — Docs README canonical document count

```
[ ] docs/README.md lists 6 canonical documents (not 5):
    1. prd.md
    2. data-strategy.md
    3. architecture.md
    4. build-plan.md
    5. saas_launch_gap_analysis.md
    6. handbook (or equivalent reference)
```

---

## DELIVERABLE FORMAT

Return exactly this structure. Do not omit any section.

```markdown
# STAGE 1 AUDIT REPORT: [UTC TIMESTAMP]

## REPOSITORY STRUCTURE
| Path | Status | Notes |
|------|--------|-------|
| .gitignore | EXISTS | [or MISSING / issue] |
| ... | ... | ... |
[Complete table — every path from Phase 1, including new legal placeholder routes]

## DEAD CODE FINDINGS
### RED (must fix before Stage 2)
- [file:line] — [description]
### AMBER (fix within 24 hours)
- [file:line] — [description]
### GREEN
- No dead code detected in [N] files scanned

## FROZEN CONTRACT RESULTS
| Contract | Command | Expected | Actual | Status |
|----------|---------|----------|--------|--------|
| Health liveness | curl ... | {"status":"ok"} | ... | PASS/FAIL |
| ... | ... | ... | ... | ... |
[All 11 contracts]

## TEST SUITE INTEGRITY
| Check | Result |
|-------|--------|
| Test count | [N] tests |
| Pass rate | [N]/[N] |
| Boundary stub | PASS/FAIL |
| Coverage | [X]% |
| Migration round-trip | PASS/FAIL |

## CI PIPELINE
| Check | Status |
|-------|--------|
| ci.yml exists | YES/NO |
| 4 jobs present | YES/NO |
| gitleaks clean | YES/NO |
| Latest CI run | PASS/FAIL |

## CONFIGURATION
| Check | Status | Detail |
|-------|--------|--------|
| .env.example complete | YES/NO | [missing vars if any] |
| No hardcoded secrets | YES/NO | [violations if any] |
| Pydantic strict | YES/NO | |

## DEPLOYMENT
| Check | Status | Detail |
|-------|--------|--------|
| Docker image size | [N]MB | |
| Render config valid | YES/NO | |
| HTTPS live | YES/NO | |

## FRONTEND
| Check | Status |
|-------|--------|
| Build succeeds | YES/NO |
| No business logic | YES/NO |
| API proxy secure | YES/NO |
| Footer legal links present | YES/NO |

## SAAS LAUNCH GROUNDWORK (v0.2)
| Check | Status |
|-------|--------|
| /terms placeholder live | YES/NO |
| /privacy placeholder live | YES/NO |
| /sources placeholder live | YES/NO |
| /acceptable-use placeholder live | YES/NO |
| docs/legal/README.md exists | YES/NO |
| docs/legal/README.md lists 6 T0 items | YES/NO |
| BACKLOG.md has 30-item SaaS checklist | YES/NO |
| docs/README.md lists 6 canonical docs | YES/NO |

## BLOCKING ISSUES (must fix before Stage 2)
1. [RED finding — file, line, description, fix estimate]
2. ...

## WARNINGS (fix within 24 hours)
1. [AMBER finding — file, line, description]
2. ...

## STAGE 2 READINESS VERDICT
[ ] ALL frozen contracts pass
[ ] ALL tests pass
[ ] ZERO dead imports
[ ] CI green
[ ] DNS/TLS live
[ ] .env.example complete
[ ] Legal placeholder routes deployed
[ ] docs/legal/ directory seeded
[ ] BACKLOG.md SaaS gap checklist present

**VERDICT: READY / NOT READY for Stage 2**
```

---

## EXECUTION COMMANDS

Run these in order. Do not skip any.

```bash
# 1. Start fresh
git stash  # if needed

# 2. Full test suite
pytest -q --tb=short

# 3. Coverage
pytest --cov=app --cov-report=term-missing -q 2>&1 | tail -20

# 4. Boundary test
pytest tests/boundaries/ -v

# 5. Migration round-trip
alembic downgrade base && alembic upgrade head

# 6. Linting
ruff check app/
mypy --strict app/

# 7. Import check
python -c "import app.main; print('Import OK')"

# 8. Dead import scan
ruff check app/ --select F401

# 9. Start server for contract tests
uvicorn app.main:app --port 8000 &
sleep 3

# 10. Run all contract tests from Phase 3
# [paste each curl command]

# 11. Stop server
kill %1

# 12. Frontend
cd frontend
pnpm install --frozen-lockfile
pnpm lint
pnpm build

# 13. Legal placeholder routes (Phase 9)
curl -sf https://afcfta.live/terms | head -5
curl -sf https://afcfta.live/privacy | head -5
curl -sf https://afcfta.live/sources | head -5
curl -sf https://afcfta.live/acceptable-use | head -5

# 14. SaaS groundwork checks
test -f docs/legal/README.md && echo "EXISTS" || echo "MISSING"
grep -c "T0\|T1\|T2\|T3\|T4\|T5\|T6\|T7" BACKLOG.md

# 15. Secret scan
gitleaks detect --config .gitleaks.toml --redact

# 16. CI status
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion'
```
