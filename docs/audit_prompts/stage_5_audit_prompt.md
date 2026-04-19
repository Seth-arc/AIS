# POST-STAGE AUDIT PROMPT — STAGE 5: BROADENING, HARDENING & LAUNCH (M11, M12, M13)

> **Version:** v0.2
> **Aligned with:** `handbook_stage_5_broadening_hardening_launch.md` v0.1 (2026-04-16) and all prior handbook v0.2 updates
> **Changes from v0.1:** Added SaaS launch readiness gate (Phase 10) covering the 14 pilot-blocking gap items from `saas_launch_gap_analysis.md`. Added T0 legal document verification, T2 ops maturity checks, T7 operational continuity checks. Expanded frozen contract regression to include all v0.2 SaaS extensibility and scaffolding contracts from Stages 1–4. Added monitoring/escalation plan verification. Added corpus version and attribution verification in production data. Prior stage SaaS checks consolidated into Phase 1.

**Role:** Principal Engineer performing the final pre-production audit of the complete AIS v0.1 system before pilot recruitment begins. This is the last gate. Nothing passes without evidence.

**Context:**
- Stage 5 covers M11 (National scrapers), M12 (Hardening), M13 (Demo readiness).
- This audit is the PRODUCTION GATE. After this, real users interact with the system.
- All 9 national tariff scrapers must be ingesting.
- Sentry must be wired for both backend and frontend.
- Rate limiting must be enforced.
- Security pass (CSP, CORS, IDOR review, auth pen-test) must be complete.
- Golden test suite must have ≥ 50 cases across all 5 pathways and all 13 corridors.
- The landing page and demo must be live and polished.
- Every frozen contract from Stages 1–4 must still hold.
- **New in v0.2:** 14 of 30 SaaS gap items block pilot recruitment. T0 legal documents (6 items), T2 ops maturity (4 items), and T7 operational continuity (3 items) are on the critical path. This audit now verifies their completion as a mandatory production gate.

**Audit timebox:** 120 minutes. This is the most thorough audit.

---

## Path Normalization

Source documents for this corpus live under `source_of_truth_docs/`, `derivative_reference_docs/`, `handbook_stages/`, and `saas_gap_analysis/`. The implementation repo topology is canonicalized to root-level `app/`, `alembic/`, `tests/`, `scripts/`, and `frontend/`; treat any legacy backend-prefixed audit path as the corresponding root-level path.

---

## PHASE 1: Full Frozen Contract Regression

This is non-negotiable. Every frozen contract from every stage must be verified.

### 1.1 — Stage 1 contracts

```
[ ] GET /api/v1/health/ → {"status":"ok"}
[ ] GET /api/v1/health/ready → {"status":"ok","database":"ok"}
[ ] GET /api/v1/whoami (valid JWT) → 200 with email, supabase_user_id, display_name
[ ] GET /api/v1/whoami (no token) → 401
[ ] X-Request-Id echoed
[ ] Docker entrypoint: alembic upgrade head && uvicorn ...
[ ] Alembic uses DATABASE_DIRECT_URL
[ ] Frontend API proxy returns 401 when unauthenticated
```

### 1.2 — Stage 2 contracts

```
[ ] hs6_product ≥ 5,200 rows
[ ] psr_rule ≥ 300 non-GENERAL rules
[ ] Zero HS6 orphans in applicability
[ ] GET /api/v1/tariffs GHA→NGA → tier 2
[ ] GET /api/v1/tariffs ZAF→NGA → tier 3, afcfta_preference_not_yet_usable
[ ] Expression grammar validates all promoted pathways
[ ] All Stage 2 API endpoint shapes unchanged
[ ] source_registry.citation_preferred non-empty for all active sources (v0.2)
[ ] source_registry.notes non-empty for all active sources (v0.2)
[ ] PipelineReport.corpus_version field exists (v0.2)
[ ] Storage path convention: sources/{source_group}/{source_id}/{retrieved_at_iso}/{filename} (v0.2)
```

### 1.3 — Stage 3 contracts

```
[ ] EligibilityDecision schema frozen=True, 17 fields
[ ] Boundary test passes (all forbidden imports checked)
[ ] Hermetic context blocks I/O
[ ] Golden suite (original ≥ 10) all pass
[ ] Replay produces outcome_match: true
[ ] Append-only triggers on decisions + audit_log
[ ] Case + facts + decisions API shapes unchanged
[ ] idx_decisions_user_computed index exists (v0.2)
[ ] GDPR erasure compatible — triggers reference decision columns only (v0.2)
[ ] No premature entitlement columns on users/cases/decisions (v0.2)
```

### 1.4 — Stage 4 contracts

```
[ ] Extended boundary: deterministic ≠→ LLM import direction enforced
[ ] Intent enum: 11 values
[ ] INTENT_TO_COMPOSITION_STRATEGY covers all intents
[ ] QA_SYSTEM_PROMPT_V1 and ROUTER_SYSTEM_PROMPT_V1 constants exist
[ ] AFCFTA_LIVE_REFUSAL token present
[ ] case_messages limited-update trigger active
[ ] status_assertion append-only trigger active
[ ] BudgetExceededError → 503 + Retry-After mapping
[ ] Composer never paraphrases card (composition validator exists)
[ ] /settings page stub — email display + mailto delete link (v0.2)
[ ] useFirstVisit hook — ais_first_visit_dismissed localStorage key (v0.2)
[ ] FeedbackButton — bottom-right fixed, mailto in v0.1 (v0.2)
[ ] CookieConsent — ais_cookie_consent localStorage key (v0.2)
```

---

## PHASE 2: National Scrapers (M11)

### 2.1 — Scraper inventory

For EACH of the 9 national scrapers, verify:

```
| Country | Authority | Scraper File | Tests | CI Cron | Status |
|---------|-----------|-------------|-------|---------|--------|
| ZAF | SARS | [path] | [N] | YES/NO | WORKING/BROKEN |
| KEN | KRA | [path] | [N] | YES/NO | WORKING/BROKEN |
| TZA | TRA | [path] | [N] | YES/NO | WORKING/BROKEN |
| UGA | URA | [path] | [N] | YES/NO | WORKING/BROKEN |
| RWA | RRA | [path] | [N] | YES/NO | WORKING/BROKEN |
| NGA | NCS | [path] | [N] | YES/NO | WORKING/BROKEN |
| GHA | GRA/ICUMS | [path] | [N] | YES/NO | WORKING/BROKEN |
| CIV | DGD | [path] | [N] | YES/NO | WORKING/BROKEN |
| SEN | DGD | [path] | [N] | YES/NO | WORKING/BROKEN |
```

### 2.2 — Scraper code quality

For EACH scraper file:
```
[ ] Extends the base scraper class (common interface)
[ ] Has fixture-based tests (does not require live network to test)
[ ] Idempotent: re-running produces no duplicate rows
[ ] Error handling: network failures produce structured errors, not crashes
[ ] No hardcoded URLs outside of configuration
[ ] Respects the universal ingestion pipeline (acquire → land → validate → normalize → promote)
[ ] Boundary test: scraper does NOT import from app/services/deterministic/
[ ] Promoted rows carry resolvable source_id (v0.2 attribution rule)
```

### 2.3 — WTO TDF cross-check

```
[ ] WTO Tariff Download Facility ingestion implemented
[ ] Cross-check logic compares national data against WTO reference
[ ] Discrepancies logged or flagged (not silently ignored)
```

### 2.4 — Source quality

```
[ ] Admin endpoint or script to check data quality metrics exists
[ ] Tariff rate coverage after scraper ingestion:
    Command: SELECT importer_country, source_tier, count(DISTINCT hs6_code)
             FROM tariff_rate GROUP BY 1,2 ORDER BY 1,2;
    Result: ___
    Expected: Each country has Tier 1, 2, or 3 data across a wide HS6 range
```

### 2.5 — Scraper CI

```
[ ] CI cron jobs defined in .github/workflows/ (or equivalent)
[ ] Cron runs at least weekly
[ ] Failures produce alerts (Sentry or GitHub notification)
[ ] Manual-fix workflow documented
```

### 2.6 — Corpus version tracking (v0.2)

```
[ ] Each scraper run records a corpus_version in its PipelineReport
[ ] National source registry entries have citation_preferred and notes populated
[ ] Storage path follows convention: sources/national/{country_code}/{date}/{filename}
```

---

## PHASE 3: Security Hardening (M12)

### 3.1 — Rate limiting

```
[ ] Rate limiter implemented (in-memory per-process, or Redis-backed)
[ ] Applied to ALL authenticated endpoints
[ ] Configuration: requests per minute/hour per user
[ ] Returns HTTP 429 with Retry-After header when exceeded
[ ] Health endpoints exempt from rate limiting

Test:
Command: for i in $(seq 1 200); do curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $DEV_JWT" http://localhost:8000/api/v1/whoami; done | sort | uniq -c
Expected: Some 429 responses after threshold hit
Result: ___
```

### 3.2 — Authorization audit

```
[ ] Every non-health endpoint requires auth (Bearer JWT)
[ ] IDOR review: no endpoint leaks data across users
    - User A cannot access User B's cases
    - User A cannot access User B's decisions
    - User A cannot access User B's chat messages
    - User A cannot replay User B's decisions
    - Returns 404 (not 403) to avoid leaking existence
[ ] ≥ 10 authorization tests exist across the full API surface
```

### 3.3 — Input sanitization

```
[ ] SQL injection: parameterized queries throughout (no f-string SQL)
    Command: grep -rn "f\".*SELECT\|f\".*INSERT\|f\".*UPDATE\|f\".*DELETE\|f'.*SELECT\|f'.*INSERT" app/ --include="*.py"
    Expected: 0 matches
    Result: ___

[ ] Prompt injection: user messages sanitized before inclusion in LLM prompts
    - Router system prompt separates user content from instructions
    - User content never interpolated into system prompt
    Command: grep -rn "f\".*{message}\|f\".*{user_input}\|f'.*{message}" app/services/llm/ --include="*.py" | grep -v "content.*message\|messages.*append"
    Result: ___ (flag any direct interpolation into prompt strings as RED)

[ ] XSS: frontend does not use dangerouslySetInnerHTML (or if it does, content is sanitized)
    Command: grep -rn "dangerouslySetInnerHTML\|innerHTML" frontend/src/ --include="*.tsx" --include="*.ts"
    Result: ___ (each use must be justified and sanitized)
```

### 3.4 — CSP, CORS, HTTPS

```
[ ] Content-Security-Policy header set on frontend responses
[ ] CORS configured: allowed origins restricted to afcfta.live (not *)
    Command: grep -rn "CORS\|allow_origin" app/main.py
    Result: ___ (verify origins are restricted)

[ ] HTTPS enforced: HTTP redirects to HTTPS
    Command: curl -sf http://afcfta.live -o /dev/null -w "%{http_code} %{redirect_url}"
    Expected: 301/302 redirect to https://
    Result: ___

[ ] Strict-Transport-Security header present
[ ] X-Content-Type-Options: nosniff
[ ] X-Frame-Options: DENY (or SAMEORIGIN)
[ ] Referrer-Policy set
```

---

## PHASE 4: Observability (M12)

### 4.1 — Sentry

```
[ ] Backend Sentry integration:
    - sentry-sdk installed
    - DSN configured via environment variable
    - Traces sample rate set
    - User context attached to events
    - Sensitive data scrubbed (API keys, JWT tokens)

[ ] Frontend Sentry integration:
    - @sentry/nextjs installed
    - Client and server-side initialization
    - Source maps uploaded for production builds
    - Error boundary wrapping critical components

Test: Force an error and verify it appears in Sentry dashboard
Result: ___
```

### 4.2 — Structured logging

```
[ ] All log lines are JSON
[ ] Every log line includes: request_id, timestamp, level, service
[ ] Auth events logged: login, token validation failure
[ ] Engine events logged: assessment start/complete, decision persisted
[ ] LLM events logged: router call, Q&A call, composer call (with latency)
[ ] No sensitive data in logs:
    Command: grep -rn "password\|secret\|api_key\|token" app/core/logging.py
    Expected: Only in scrubbing/filtering logic
    Result: ___
```

### 4.3 — Metrics

```
[ ] Metrics endpoint or admin dashboard exists
[ ] Prometheus text exposition at GET /api/v1/metrics
[ ] Data quality metrics tracked:
    - HS6 coverage percentage
    - Tariff rate freshness
    - PSR rule confidence distribution
[ ] Assessment metrics tracked:
    - Success/failure rates per corridor
    - Average computation_ms
    - LLM cost per day
```

### 4.4 — Circuit breakers and resilience

```
[ ] Database timeout configuration explicit
[ ] LLM call timeout configuration explicit
[ ] Graceful degradation: if LLM is down, deterministic endpoints still work
[ ] Graceful shutdown: inflight requests complete before process exits
```

---

## PHASE 5: Golden Test Suite (M13)

```
5.1 — Case count:
Command: pytest tests/golden/ --collect-only -q 2>&1 | tail -1
Expected: ≥ 50 tests
Result: ___

5.2 — All pass:
Command: pytest tests/golden/ -v
Expected: ALL pass
Result: ___

5.3 — Corridor coverage:
[ ] All 13 corridors represented:
    GHA→NGA, NGA→CIV, NGA→SEN, GHA→CIV, GHA→SEN,
    SEN→CIV, KEN→RWA, TZA→RWA, UGA→RWA,
    TZA→KEN, TZA→UGA, ZAF→NGA, ZAF→KEN

5.4 — Pathway coverage:
[ ] WO — ≥ 5 cases
[ ] CTH — ≥ 10 cases
[ ] CTSH — ≥ 5 cases
[ ] VNM — ≥ 5 cases
[ ] VA — ≥ 5 cases
[ ] PROCESS — ≥ 3 cases
[ ] Combined AND/OR — ≥ 5 cases

5.5 — Edge case coverage:
[ ] Cumulation — ≥ 5 cases
[ ] Tolerance — ≥ 5 cases
[ ] Insufficient facts → failure codes present
[ ] General-rules-only product → general fallback
```

---

## PHASE 6: Demo Readiness (M13)

```
6.1 — Landing page:
[ ] https://afcfta.live loads in < 3 seconds
[ ] Professional design, no placeholder copy
[ ] Value proposition clear to all 4 personas
[ ] "Try a demo" or "Sign up for pilot" CTA present
[ ] Pilot interest form works (POST /api/v1/pilot/interest)
[ ] Legal footer links:
    - /terms → Terms of Service content (v0.2: must be real content, not placeholder)
    - /privacy → Privacy Policy content (v0.2: must be real content, not placeholder)
    - /sources → Source Attribution content
    - /acceptable-use → Acceptable Use Policy content

6.2 — Demo script:
[ ] docs/demo/ or equivalent contains a written demo script
[ ] Script covers: product explanation, HS6 lookup, eligibility query, tariff check, Q&A
[ ] Demo script rehearsed (sign-off from founder)

6.3 — Demo recording:
[ ] Video or walkthrough recording exists
[ ] Covers the complete demo script flow
[ ] Professional quality (not a raw screen capture with cursor bouncing)

6.4 — Always-on hosting:
[ ] api.afcfta.live responds 24/7 (not sleeping)
[ ] afcfta.live serves frontend 24/7
[ ] Both domains on Render paid plan or equivalent always-on tier
```

---

## PHASE 7: Performance and Operations

```
7.1 — Connection pooling:
[ ] SQLAlchemy pool configured (pool_size, max_overflow, pool_timeout)
[ ] Alembic does NOT go through the pool (uses DATABASE_DIRECT_URL)

7.2 — Response times (under no load):
Command: pytest tests/performance/ -v 2>&1 | tail -10
Expected: p95 < 500ms for deterministic endpoints
Result: ___

7.3 — LLM latency:
Command: Check llm_call_log for average latency by service
Expected: router < 3s, qa < 5s, composer < 5s
Result: ___

7.4 — Admin endpoints:
[ ] GET /api/v1/admin/data-quality → scraper status + coverage
[ ] GET /api/v1/admin/pilot-interests → list of interests
[ ] Both require admin auth (not regular user)

7.5 — Load test (measured, not necessarily passing):
    - Concurrent users: ___
    - p50 latency: ___ ms
    - p95 latency: ___ ms
    - Error rate: ___%
    - Throughput: ___ req/s

7.6 — Daily replay cron:
[ ] Cron job exists that replays recent decisions and alerts on drift
[ ] Or: script exists that can be run manually
    Command: python -m scripts.replay_decisions --sample 10
    Expected: All pass
    Result: ___
```

---

## PHASE 8: Final Code Quality Sweep

### 8.1 — Dead code (backend)

```
Command: ruff check app/ --select F401,F841
Expected: 0 violations
Result: ___

Command: grep -rn "# TODO\|# FIXME\|# HACK\|# XXX" app/ | wc -l
Result: ___ (each must be triaged — AMBER if > 10 total)

Command: grep -rn "pass$" app/ --include="*.py" | grep -v "__init__\|abstract\|protocol\|except"
Result: ___ (flag non-abstract empty function bodies as RED)

Command: python -c "import app.main; print('Import OK')"
Expected: No ImportError
Result: ___
```

### 8.2 — Dead code (frontend)

```
Command: cd frontend && pnpm lint
Expected: 0 errors
Result: ___

Command: cd frontend && pnpm build
Expected: 0 TypeScript errors
Result: ___

Command: grep -rn "console\.log\|console\.debug" frontend/src/ --include="*.ts" --include="*.tsx" | grep -v "// debug\|eslint-disable"
Result: ___ (each must be removed for production — RED if > 3)
```

### 8.3 — Dependency audit

```
Backend:
Command: pip audit 2>/dev/null || safety check 2>/dev/null || echo "No audit tool installed"
Result: ___

Frontend:
Command: cd frontend && pnpm audit --production 2>&1 | tail -10
Result: ___ (critical/high vulnerabilities are RED)
```

### 8.4 — Secret scan

```
Command: gitleaks detect --config .gitleaks.toml --redact
Expected: No leaks
Result: ___
```

### 8.5 — Configuration completeness

```
Backend .env.example:
[ ] Every env var used in code is documented
[ ] Sentry DSN var present
[ ] Rate limit config vars present
[ ] All new M11-M13 vars present

Frontend .env.example:
[ ] Sentry DSN var present
[ ] All new M9-M10 vars present
```

---

## PHASE 9: Production Readiness Scorecard

Score each category 0–10. Justify any score below 8.

```
| Category | Score | Rationale |
|----------|-------|-----------|
| Security | /10 | Rate limiting, auth, IDOR, CSP, CORS, input sanitization |
| Observability | /10 | Sentry, structured logs, metrics, alerting |
| Scalability | /10 | Connection pooling, async p95, cache strategy, horizontal scaling |
| Data Quality | /10 | HS6 coverage, tariff freshness, rule confidence, scraper reliability |
| Test Coverage | /10 | Unit, integration, golden, load, boundary, replay |
| Deployment | /10 | Docker, CI/CD, rollback, always-on hosting |
| UX/Demo | /10 | Landing page, chat UI, accessibility, demo script |
| Documentation | /10 | API docs, runbook, deploy docs, demo script |
| SaaS Readiness | /10 | Legal docs, ops maturity, operational continuity (NEW in v0.2) |
```

---

## PHASE 10: SaaS Launch Readiness Gate (NEW in v0.2)

Per `saas_launch_gap_analysis.md`, 14 of 30 items block pilot recruitment. This phase verifies completion of the pilot-critical items.

### 10.1 — T0: Legal & Compliance (blocks launch)

```
[ ] 0.1 Terms of Service — content authored, live at /terms
    NOT a placeholder. Must contain: informational decision-support disclaimer, no-legal-advice clause,
    data handling statement, limitation of liability.
[ ] 0.2 Privacy Policy — content authored, live at /privacy
    Must cover: data collection, storage (Supabase location), processing purposes, user rights.
[ ] 0.3 Cookie/Consent Notice — content authored or integrated into CookieConsent banner
    Banner must link to privacy policy. Analytics gating implemented (or analytics not yet active).
[ ] 0.4 Data Processing Agreement (DPA) template — drafted in docs/legal/
    Available for institutional pilot users (Persona D) who require it.
[ ] 0.5 Source Data Attribution page — content authored, live at /sources
    Lists all data sources with citation_preferred from source_registry.
[ ] 0.6 Acceptable Use Policy — content authored, live at /acceptable-use
    Covers: no automated scraping, no misleading use of AIS outputs, no circumvention of rate limits.

Verification:
Command: curl -sf https://afcfta.live/terms | wc -w
Expected: > 200 words (real content, not a placeholder)
Result: ___

Command: curl -sf https://afcfta.live/privacy | wc -w
Expected: > 200 words
Result: ___

Command: curl -sf https://afcfta.live/sources | wc -w
Expected: > 100 words
Result: ___

Command: curl -sf https://afcfta.live/acceptable-use | wc -w
Expected: > 100 words
Result: ___

Command: test -f docs/legal/dpa-template.md && echo "EXISTS" || echo "MISSING"
Expected: EXISTS
Result: ___
```

### 10.2 — T2: Incident Response & Ops Maturity (blocks pilot)

```
[ ] 2.1 Incident response plan exists
    - docs/ops/incident-response.md or equivalent
    - Covers: severity levels, response timelines, communication templates
    - Emergency contact information documented

[ ] 2.2 SLA definition exists
    - docs/ops/sla.md or equivalent
    - Availability target documented (e.g., 99% monthly)
    - Deterministic endpoint response time commitment
    - LLM endpoint response time commitment (best-effort)
    - Data freshness commitment

[ ] 2.3 Monitoring escalation runbook exists
    - docs/ops/monitoring-escalation.md or equivalent
    - Alert routing: which Sentry alerts go to email, which to phone
    - Per-job failure response documented:
      [ ] Replay cron failure → immediate investigation
      [ ] Scraper failure → flag corridors as stale, degrade to Tier 2/3
      [ ] Health check failure → restart sequence per production runbook
      [ ] LLM provider failure → verify deterministic engine unaffected

[ ] 2.4 Corpus update notification system
    - Mechanism exists to notify when rule or tariff corpus changes
    - X-Corpus-Version header or equivalent on API responses
    - Or: changelog endpoint documenting corpus updates
```

### 10.3 — T7: Operational Continuity (blocks pilot)

```
[ ] 7.1 Bus factor documentation
    - docs/ops/bus-factor.md or equivalent
    - Documents: where all credentials are, who has access, recovery procedure
    - Covers: Supabase, Render, Vercel, Cloudflare, Sentry, GitHub, Anthropic accounts

[ ] 7.2 Secret rotation procedure
    - docs/ops/secret-rotation.md or equivalent
    - Covers: SUPABASE_JWT_SECRET, ANTHROPIC_API_KEY, DATABASE_URL rotation steps
    - Zero-downtime rotation documented

[ ] 7.3 Backup verification schedule
    - Database backup configuration documented
    - Backup restoration procedure tested
    - Schedule for periodic backup verification (monthly recommended)
```

### 10.4 — SaaS gap checklist reconciliation

```
Command: grep -c "DONE\|COMPLETE\|✓\|✅" BACKLOG.md
Expected: ≥ 14 items marked as complete
Result: ___

Verify each pilot-blocking item is addressed:
[ ] T0 items (0.1–0.6): All 6 legal documents live
[ ] T2 items (2.1–2.4): All 4 ops maturity items documented
[ ] T7 items (7.1–7.3): All 3 continuity items documented
[ ] Remaining 1 item: FeedbackButton functional (T3.2 scaffolded in Stage 4)
```

---

## DELIVERABLE FORMAT

```markdown
# PRODUCTION GATE AUDIT REPORT: [UTC TIMESTAMP]
# AIS v0.1 — AfCFTA Intelligence System

## ALL FROZEN CONTRACTS
| Stage | Contract Count | All Pass |
|-------|---------------|----------|
| 1 | [N] | YES/NO |
| 1 (SaaS groundwork v0.2) | [N] | YES/NO |
| 2 | [N] | YES/NO |
| 2 (attribution v0.2) | [N] | YES/NO |
| 3 | [N] | YES/NO |
| 3 (extensibility v0.2) | [N] | YES/NO |
| 4 | [N] | YES/NO |
| 4 (scaffolding v0.2) | 4 | YES/NO |

## NATIONAL SCRAPERS
| Country | Scraper | Tests | CI Cron | Working | Attribution (v0.2) |
|---------|---------|-------|---------|---------|-------------------|
| ZAF | [file] | [N] | YES/NO | YES/NO | source_id present |
| ... | ... | ... | ... | ... | ... |

## SECURITY
| Check | Status | Detail |
|-------|--------|--------|
| Rate limiting | PASS/FAIL | [threshold] |
| IDOR protection | PASS/FAIL | [N] tests |
| SQL injection | PASS/FAIL | 0 f-string SQL |
| Prompt injection | PASS/FAIL | |
| CSP/CORS/HTTPS | PASS/FAIL | |
| Security headers | PASS/FAIL | CSP, HSTS, X-Content-Type, X-Frame, Referrer |

## OBSERVABILITY
| Check | Status |
|-------|--------|
| Sentry backend | WIRED/NOT |
| Sentry frontend | WIRED/NOT |
| Structured logging | PASS/FAIL |
| Metrics (Prometheus) | AVAILABLE/NOT |

## GOLDEN SUITE
| Metric | Value |
|--------|-------|
| Total cases | [N] (≥ 50 required) |
| Pass rate | [N]/[N] |
| Corridors covered | [N]/13 |
| Pathways covered | [N]/7 |

## DEMO READINESS
| Check | Status |
|-------|--------|
| Landing page live | YES/NO |
| Pilot form works | YES/NO |
| Demo script exists | YES/NO |
| Demo recording exists | YES/NO |
| Always-on hosting | YES/NO |

## SAAS LAUNCH READINESS (v0.2)
### T0 — Legal & Compliance
| Document | Live | Real Content | Word Count |
|----------|------|-------------|------------|
| Terms of Service | YES/NO | YES/PLACEHOLDER | [N] |
| Privacy Policy | YES/NO | YES/PLACEHOLDER | [N] |
| Cookie Notice | YES/NO | YES/PLACEHOLDER | [N] |
| DPA Template | EXISTS/MISSING | N/A | [N] |
| Source Attribution | YES/NO | YES/PLACEHOLDER | [N] |
| Acceptable Use | YES/NO | YES/PLACEHOLDER | [N] |

### T2 — Ops Maturity
| Document | Exists | Key Content |
|----------|--------|-------------|
| Incident response plan | YES/NO | Severity levels, timelines |
| SLA definition | YES/NO | Availability target |
| Monitoring escalation | YES/NO | Alert routing, failure response |
| Corpus update notification | YES/NO | X-Corpus-Version or equivalent |

### T7 — Operational Continuity
| Document | Exists | Key Content |
|----------|--------|-------------|
| Bus factor doc | YES/NO | Credential inventory, recovery |
| Secret rotation procedure | YES/NO | Zero-downtime steps |
| Backup verification | YES/NO | Schedule, restoration test |

### Pilot-Blocking Items Summary
| Tier | Items | Complete | Blocking |
|------|-------|----------|----------|
| T0 | 6 | [N]/6 | YES if any incomplete |
| T2 | 4 | [N]/4 | YES if any incomplete |
| T7 | 3 | [N]/3 | YES if any incomplete |
| Other pilot-blocking | 1 | [N]/1 | FeedbackButton |
| **Total** | **14** | **[N]/14** | |

## PRODUCTION READINESS SCORES
| Category | Score |
|----------|-------|
| Security | /10 |
| Observability | /10 |
| Scalability | /10 |
| Data Quality | /10 |
| Test Coverage | /10 |
| Deployment | /10 |
| UX/Demo | /10 |
| Documentation | /10 |
| SaaS Readiness (v0.2) | /10 |
| **OVERALL** | **/90** |

## BLOCKING ISSUES (must fix before pilot)
1. [description, severity, fix estimate]

## WARNINGS (fix within first pilot week)
1. [description]

## v0.1 COMPLETION VERDICT
[ ] ALL frozen contracts pass (Stages 1–4, including v0.2 additions)
[ ] ALL 9 scrapers working
[ ] Rate limiting active
[ ] Security audit clean
[ ] Security headers set (CSP, CORS, HSTS, X-Content-Type, X-Frame, Referrer)
[ ] Sentry wired
[ ] ≥ 50 golden cases, all pass
[ ] All 13 corridors covered
[ ] Landing page live and polished
[ ] Demo script rehearsed
[ ] Always-on hosting
[ ] No critical/high dependency vulnerabilities
[ ] Zero dead imports
[ ] Daily replay script works
[ ] Load test measured
[ ] T0 legal documents live with real content (v0.2)
[ ] T2 ops maturity documents exist (v0.2)
[ ] T7 operational continuity documents exist (v0.2)
[ ] 14/14 pilot-blocking SaaS gap items complete (v0.2)

**VERDICT: PRODUCTION READY / NOT PRODUCTION READY**

**If PRODUCTION READY:**
> AIS v0.1 declared complete on [date]. Pilot recruitment may begin.
> All 14 pilot-blocking SaaS gap items verified. Legal documents live.
> Ops maturity and continuity documentation in place.

**If NOT PRODUCTION READY:**
> Blocking issues must be resolved. Re-run this audit after fixes.
> SaaS gap items incomplete: [list specific items]
```

---

## EXECUTION COMMANDS

```bash
# === FULL REGRESSION ===

# 1. Migration round-trip
alembic downgrade base && alembic upgrade head

# 2. All tests
pytest -q --tb=short

# 3. Boundary tests
pytest tests/boundaries/ -v

# 4. Golden suite
pytest tests/golden/ -v

# 5. Coverage
pytest --cov=app --cov-report=term-missing -q 2>&1 | tail -20

# 6. Dead imports
ruff check app/ --select F401,F841

# 7. Type checking
mypy --strict app/

# 8. Import sanity
python -c "import app.main; print('Import OK')"

# === SECURITY ===
# 9. SQL injection scan
grep -rn "f\".*SELECT\|f\".*INSERT\|f'.*SELECT\|f'.*INSERT" app/ --include="*.py"

# 10. Rate limit test
uvicorn app.main:app --port 8000 &
sleep 3
for i in $(seq 1 200); do curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $DEV_JWT" http://localhost:8000/api/v1/whoami; done | sort | uniq -c
kill %1

# === FRONTEND ===
cd frontend

# 11. Build
pnpm install --frozen-lockfile && pnpm lint && pnpm build

# 12. Console.log audit
grep -rn "console\.log" src/ --include="*.ts" --include="*.tsx"

# === SAAS READINESS (v0.2) ===
# 13. Legal content verification
curl -sf https://afcfta.live/terms | wc -w
curl -sf https://afcfta.live/privacy | wc -w
curl -sf https://afcfta.live/sources | wc -w
curl -sf https://afcfta.live/acceptable-use | wc -w

# 14. Ops documentation existence
test -f docs/ops/incident-response.md && echo "EXISTS" || echo "MISSING"
test -f docs/ops/sla.md && echo "EXISTS" || echo "MISSING"
test -f docs/ops/monitoring-escalation.md && echo "EXISTS" || echo "MISSING"
test -f docs/ops/bus-factor.md && echo "EXISTS" || echo "MISSING"
test -f docs/ops/secret-rotation.md && echo "EXISTS" || echo "MISSING"
test -f docs/legal/dpa-template.md && echo "EXISTS" || echo "MISSING"

# 15. SaaS gap checklist reconciliation
grep -c "DONE\|COMPLETE\|✓\|✅" BACKLOG.md

# 16. Source attribution verification
psql "$DATABASE_DIRECT_URL" -c "SELECT source_id, title FROM source_registry WHERE citation_preferred IS NULL OR citation_preferred = '';"

# === PRODUCTION ===
# 17. Live site
time curl -sf https://api.afcfta.live/api/v1/health/
curl -sf https://afcfta.live | head -20

# 18. Security headers
curl -sf -D- https://afcfta.live | grep -iE "content-security-policy|strict-transport|x-content-type|x-frame|referrer-policy"

# 19. Secret scan
cd .. && gitleaks detect --config .gitleaks.toml --redact

# 20. CI status
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion'

# 21. Replay
python -m scripts.replay_decisions --sample 10

# 22. Dependency audit
pip audit 2>/dev/null || echo "Install pip-audit for vulnerability scanning"
cd frontend && pnpm audit --production
```
