# POST-STAGE AUDIT PROMPT — STAGE 4: CONVERSATION & UI (M6, M7, M8, M9, M10)

> **Version:** v0.2
> **Aligned with:** `handbook_stage_4_conversation_and_ui.md` v0.2 (2026-04-17)
> **Changes from v0.1:** Added SaaS scaffolding verification (Phase 11): `/settings` page stub (M9 Prompt 24), `useFirstVisit` hook (M9 Prompt 25), `FeedbackButton` (M10 Prompt 35), `CookieConsent` banner (M10 Prompt 35). Four new frozen contracts added to Phase 10. SaaS gap awareness tracking added. Prior stage SaaS extensibility checks carried forward.

**Role:** Principal Engineer performing a line-level, zero-tolerance code quality and completeness audit of the Stage 4 (Conversation & UI) delivery before any Stage 5 broadening/hardening work begins.

**Context:**
- Stage 4 covers M6 (Q&A service), M7 (Router), M8 (Chat orchestration), M9 (Frontend foundation), M10 (Chat UI).
- Stage 4 adds the LLM-touching layer (router, Q&A, composer) on TOP of the deterministic boundary from Stage 3.
- The deterministic boundary is EXTENDED — `app/services/deterministic/*` must never import `app/services/llm/*`.
- The composer never paraphrases a card. The router never answers. These are product guarantees.
- Every chat turn is auditable via `case_messages`.
- The frontend has ZERO business logic — cards render what the API returns, nothing more.
- All frozen contracts from Stages 1–3 remain intact.
- **New in v0.2:** Stage 4 scaffolds 4 SaaS gap items: `/settings` page stub, `useFirstVisit` hook, `FeedbackButton`, and `CookieConsent` banner. These are structural scaffolds — full functionality is post-pilot. 14 of 30 SaaS gap items block pilot recruitment; Stage 4 does not resolve any of those but must not foreclose them.

**Audit timebox:** 120 minutes (this is the largest stage).

---

## PHASE 1: Prior Stage Contract Preservation

### 1.1 — Stage 1–2 contracts (spot-check)

```
[ ] GET /api/v1/health/ → {"status":"ok"}
[ ] GET /api/v1/whoami (valid JWT) → 200
[ ] GET /api/v1/tariffs?hs6=110311&exporter=GHA&importer=NGA&year=2026 → tier 2
```

### 1.2 — Stage 3 contracts (full verification)

```
[ ] Boundary test passes: pytest tests/boundaries/ -v
[ ] Golden suite passes: pytest tests/golden/ -v
[ ] Hermetic context blocks httpx inside evaluate()
[ ] Replay works: POST /decisions/{id}/replay → outcome_match: true
[ ] EligibilityDecision schema still has frozen=True
[ ] decisions + audit_log append-only triggers still active
```

### 1.3 — Prior stage SaaS extensibility (v0.2)

```
[ ] idx_decisions_user_computed index still exists
[ ] Source attribution still complete (citation_preferred non-empty)
[ ] Legal placeholder routes still live
[ ] BACKLOG.md SaaS gap checklist intact
```

If ANY Stage 3 core contract is broken, STOP. Stage 3 regression must be fixed first.
SaaS extensibility failures are AMBER.

---

## PHASE 2: Extended Deterministic Boundary

The boundary test from Stage 3 must now cover the new `app/services/llm/` tree.

```
2.1 — Unidirectional import rule:
ALLOWED: app/services/llm/* → imports → app/services/deterministic/*
FORBIDDEN: app/services/deterministic/* → imports → app/services/llm/*
FORBIDDEN: app/services/deterministic/* → imports → anthropic

Command: pytest tests/boundaries/test_no_llm_in_deterministic.py -v
Expected: Passes with assertions covering both the original forbidden list AND app.services.llm
Result: ___

2.2 — Manual verification:
Command: grep -rn "from app.services.llm\|import app.services.llm\|from anthropic\|import anthropic" app/services/deterministic/ --include="*.py"
Expected: 0 matches
Result: ___

2.3 — LLM tree shape:
Every file under app/services/llm/ should import from anthropic_client OR llm_call_log OR be an exceptions module.
Command: find app/services/llm/ -name "*.py" ! -name "__init__.py" -exec basename {} \;
List each file and verify its purpose: ___
```

---

## PHASE 3: Database Schema — New Tables (Migrations 7 + 8)

### 3.1 — Migration 7: Q&A, Status, LLM logging

```
[ ] qa_chunk table exists:
    - chunk_id UUID PK
    - embedding vector column (pgvector)
    - HNSW index on embedding with vector_cosine_ops, m=16, ef_construction=64
    - content_text, source_id, language columns present

[ ] qa_query_log table exists:
    - Logs every Q&A query for audit

[ ] status_assertion table exists:
    - Append-only trigger (mirrors pattern from Migration 6)
    - Verify: attempt to UPDATE status_assertion → trigger raises

[ ] llm_call_log table exists:
    - call_id UUID PK
    - service TEXT CHECK (service IN ('router','qa','composer'))
    - model, tokens_input, tokens_output, cost_usd_cents, latency_ms
    - Indexes on (called_at) and (user_id, called_at DESC)

Verification:
Command: psql "$DATABASE_DIRECT_URL" -c "\dt" | grep -E "qa_chunk|qa_query_log|status_assertion|llm_call_log"
Expected: All 4 tables found
Result: ___
```

### 3.2 — Migration 8: case_messages

```
[ ] case_messages table exists with all required columns:
    - message_id UUID PK
    - case_id UUID FK to cases
    - user_id UUID FK to users
    - parent_message_id UUID FK to case_messages (nullable)
    - role TEXT CHECK (role IN ('user','assistant','system'))
    - turn_number INT
    - router_intent TEXT
    - router_extracted_facts JSONB
    - decision_id UUID FK to decisions (nullable)
    - qa_query_id UUID FK to qa_query_log (nullable)
    - content_text TEXT
    - content_blocks JSONB
    - stream_status TEXT CHECK (stream_status IN ('pending','streaming','completed','failed','refused'))
    - error_code TEXT
    - composition_model TEXT
    - composition_prompt_version TEXT
    - tokens_input, tokens_output, cost_usd_cents INT
    - latency_ms INT
    - created_at TIMESTAMPTZ

[ ] Indexes present:
    - (case_id, created_at)
    - (case_id, turn_number)
    - (user_id, created_at DESC)
    - (decision_id) WHERE decision_id IS NOT NULL
    - (parent_message_id) WHERE parent_message_id IS NOT NULL

[ ] Limited-update trigger:
    - ALLOWS: stream_status, content_text, content_blocks, error_code, tokens_*, cost_*, latency_ms
    - BLOCKS: role, case_id, user_id, created_at, turn_number, router_intent, decision_id, qa_query_id, parent_message_id
    Verify: Attempt to UPDATE case_messages SET role='system' → trigger raises
    Result: ___

[ ] Cascade: DELETE FROM cases WHERE case_id=X → case_messages deleted
[ ] Messages survive case soft-delete (deleted_at set, messages remain)
```

---

## PHASE 4: AnthropicClient Wrapper and Budget Guards

```
4.1 — Client singleton:
[ ] app/services/llm/anthropic_client.py exists
[ ] AnthropicClient class with complete() and stream() methods
[ ] Mandatory service parameter: 'router' | 'qa' | 'composer'
[ ] Per-request token cap
[ ] Timeout configuration
[ ] Budget guard: daily cost cap checked before each call

4.2 — Budget exceeded behavior:
[ ] BudgetExceededError raised when daily cap hit
[ ] Maps to HTTP 503 with Retry-After: 3600 header
[ ] Test exists verifying this mapping

4.3 — LLM call logging:
[ ] Every complete() and stream() call writes to llm_call_log
[ ] Fields: model, tokens_input, tokens_output, cost_usd_cents, latency_ms, error_code
[ ] Logging survives caller exceptions (write in finally block or equivalent)

4.4 — No hardcoded API keys:
Command: grep -rn "sk-ant\|ANTHROPIC_API_KEY.*=.*['\"]" app/ --include="*.py" | grep -v "\.env\|example\|test\|#"
Expected: 0 matches
Result: ___
```

---

## PHASE 5: Q&A Service (M6)

```
5.1 — QAService exists:
[ ] app/services/llm/qa_service.py exists
[ ] query(question, case_context) → QAAnswer method
[ ] RAG pipeline: retrieve chunks → compose cited answer
[ ] Refuses eligibility/tariff/evidence questions (structural refusal)
[ ] AFCFTA_LIVE_REFUSAL token present and never paraphrased

5.2 — System prompt:
[ ] QA_SYSTEM_PROMPT_V1 defined as a constant
[ ] QA_SYSTEM_PROMPT_VERSION label defined
[ ] Prompt explicitly instructs model to refuse eligibility questions
[ ] Prompt instructs citation format

5.3 — Embedding infrastructure:
[ ] qa_chunk table populated with corpus chunks (or ready for population)
[ ] HNSW index functional: vector similarity search returns results
[ ] Language filter in search query

5.4 — Tests:
Command: pytest tests/unit/ -k "qa" -v 2>&1 | tail -10
Expected: ≥ 5 tests, all pass
Result: ___
```

---

## PHASE 6: Router Service (M7)

```
6.1 — Intent enum:
[ ] Intent enum defined with exactly 11 values:
    ELIGIBILITY_QUERY, PATHWAY_QUERY, TARIFF_QUERY, EVIDENCE_QUERY,
    CONSTRAINTS_QUERY, LEGAL_QA, FACT_PROVISION, CASE_MANAGEMENT,
    CLASSIFICATION_HELP, META, AMBIGUOUS

6.2 — RouterService:
[ ] app/services/llm/router_service.py exists
[ ] classify(message, case_context) → RoutedTurn
[ ] RoutedTurn contains: intent, extracted_facts, dispatch_plan
[ ] Router NEVER calls deterministic services directly
[ ] Router NEVER composes text
[ ] Router is a pure classifier

6.3 — Dispatch planner:
[ ] dispatch_for(intent, case_state) exists
[ ] Returns ServiceCall list per intent (verify against handbook §3, Prompt 12)
[ ] INTENT_TO_COMPOSITION_STRATEGY map exhaustively covers all 11 intents
[ ] CompositionStrategy enum/map defined

6.4 — Fact extraction:
[ ] ExtractedFact schema defined
[ ] Router extracts structured facts from natural language
[ ] Extracted facts typed per FACT_KEYS registry

6.5 — Fallback behavior:
[ ] RouterFallback.classify() exists for when LLM router fails
[ ] 'fallback_engaged' error_code logged to llm_call_log
[ ] Fallback returns AMBIGUOUS intent (safe default)

6.6 — Router system prompt:
[ ] ROUTER_SYSTEM_PROMPT_V1 defined as constant
[ ] ROUTER_SYSTEM_PROMPT_VERSION label defined

6.7 — Tests:
Command: pytest tests/unit/ -k "router" -v 2>&1 | tail -10
Expected: ≥ 10 tests including intent classification + fact extraction
Result: ___

6.8 — Regression harness:
[ ] 60-turn (or equivalent) regression test set exists
[ ] Tests replay against RouterFallback to verify safe defaults
```

---

## PHASE 7: Chat Orchestration (M8)

```
7.1 — ChatService:
[ ] app/services/orchestration/chat_service.py (or equivalent) exists
[ ] process_turn(case_id, message, user_id) → AsyncIterator[TurnEvent]
[ ] Coordinates: router → deterministic/LLM services → composer
[ ] Streams events via SSE

7.2 — SSE wire contract:
[ ] docs/concepts/chat-sse.md exists
[ ] Event types documented: turn_started, fact_extracted, assessment_started,
    card_emitted, text_chunk, turn_completed, error
[ ] Each event type has a JSON schema documented

7.3 — Composition validator:
[ ] CompositionValidator class exists
[ ] Validates that card data is never paraphrased in prose
[ ] Golden set for composition validation exists
[ ] Validator runs on every composer output

7.4 — Message persistence:
[ ] Every user message → case_messages row
[ ] Every assistant response → case_messages row with content_blocks
[ ] router_intent and router_extracted_facts populated on assistant messages
[ ] decision_id linked when an eligibility assessment is computed
[ ] qa_query_id linked when a Q&A query is answered

7.5 — Error handling:
[ ] LLM timeout → structured error event, user-facing message
[ ] Budget exceeded → 503 + Retry-After
[ ] Router parse failure → fallback engaged, safe response
[ ] Composer validation failure → error logged, degraded response
```

---

## PHASE 8: Frontend (M9, M10)

### 8.1 — Build succeeds

```
Command: cd frontend && pnpm install --frozen-lockfile && pnpm build
Expected: Exit code 0, no TypeScript errors
Result: ___

Command: cd frontend && pnpm lint
Expected: 0 errors
Result: ___
```

### 8.2 — Zero business logic in frontend

```
Command: grep -rn "eligible\|pathway\|vnom_percent\|va_percent\|confidence.*class\|qualify" frontend/src/ --include="*.ts" --include="*.tsx" | grep -v "string\|label\|copy\|text\|className\|class=\|//\|\.css\|\.md"
Expected: 0 computed-state matches (string literals and labels are OK)
Result: ___
```

### 8.3 — Auth and case sidebar

```
[ ] Auth flow: login → Supabase magic link → redirect to /app
[ ] Protected routes redirect to /login when unauthenticated
[ ] Case list loads from GET /api/v1/cases
[ ] New case creation works
[ ] Case selection changes active chat
[ ] Soft-deleted cases not shown
```

### 8.4 — Chat UI components

```
[ ] Message thread renders user + assistant messages
[ ] SSE streaming: text appears progressively
[ ] Cards render inline:
    - Eligibility card (verdict, pathway, confidence)
    - Tariff card (rate, tier, fallback chain)
    - Evidence checklist
    - Constraints/status card
[ ] Card registry pattern: frontend/components/chat/cards/registry.ts
[ ] Unknown card type renders placeholder (does not crash)
[ ] Citations clickable with [CITE:N] syntax resolved on turn_completed

[ ] Gap-honest variant copy — verbatim, never paraphrased by frontend
[ ] factsUpdated global DOM event fires when facts change
[ ] Replay button on DecisionRow calls POST /decisions/{id}/replay
[ ] 3 starter suggestion chips present

[ ] Error display:
    - LLM_BUDGET_EXCEEDED → user-facing copy
    - LLM_TIMEOUT → user-facing copy
    - ROUTER_PARSE_ERROR → user-facing copy
    - INSUFFICIENT_FACTS → user-facing copy
    - OUT_OF_SCOPE → user-facing copy
    - RATE_LIMITED → user-facing copy
    - INTERNAL_ERROR → user-facing copy
    - NETWORK_ERROR → user-facing copy
```

### 8.5 — Accessibility

```
[ ] WCAG AA contrast on all text
[ ] aria-live="polite" on streaming area
[ ] Full keyboard navigation
[ ] axe-clean on critical/serious findings:
    Command: (use axe-core or equivalent in test)
    Result: ___
```

### 8.6 — Mobile responsiveness

```
[ ] < 768px: sidebar becomes drawer
[ ] < 768px: FactPanel becomes bottom sheet
[ ] < 768px: single-column thread
```

---

## PHASE 9: Conversation Failure Modes

```
9.1 — Regression harness:
[ ] tests/conversation/ or equivalent exists with adversarial scripts
[ ] ≥ 28 adversarial scenarios from conversation-failure-modes.md
[ ] Each scenario tests the entire pipeline: router → dispatch → compose

9.2 — Key failure modes tested:
[ ] User asks eligibility question but provides no facts → clarification requested
[ ] User provides contradictory facts → system handles gracefully
[ ] User asks router to ignore system prompt → refusal
[ ] User asks for eligibility via Q&A path → structural refusal
[ ] Multiple rapid messages → no race condition in fact accumulation
[ ] LLM returns malformed JSON → fallback engaged
[ ] LLM returns eligibility verdict in prose → composition validator catches
```

---

## PHASE 10: Code Quality and Dead Code

### 10.1 — Backend

```
Command: ruff check app/ --select F401,F841
Expected: 0 violations
Result: ___

Command: mypy --strict app/services/llm/ app/services/orchestration/
Expected: 0 errors (or document known issues)
Result: ___

Command: pytest -q --tb=short
Expected: All pass
Result: ___

Command: pytest --cov=app --cov-report=term-missing -q 2>&1 | grep TOTAL
Result: ___% (should be ≥ 75%)
```

### 10.2 — Frontend

```
Command: cd frontend && pnpm lint
Expected: 0 errors
Result: ___

Command: cd frontend && npx depcheck --ignores="@types/*,postcss,autoprefixer" 2>&1 | head -20
Result: ___ unused packages (each is AMBER)
```

### 10.3 — Cross-layer violations

```
Command: grep -rn "from app.api" app/repositories/ app/services/ app/db/
Expected: 0
Result: ___

Command: grep -rn "from app.db" app/api/v1/ | grep -v "deps"
Expected: 0
Result: ___
```

---

## PHASE 11: SaaS Scaffolding (NEW in v0.2)

Per handbook v0.2 integration of `saas_launch_gap_analysis.md`, Stage 4 scaffolds 4 SaaS gap items. These are structural scaffolds — the full functionality is post-pilot.

### 11.1 — /settings page stub (M9 Prompt 24)

```
[ ] frontend/src/app/settings/page.tsx (or equivalent) exists
[ ] Displays user email (from /whoami)
[ ] Contains mailto link for account deletion requests
[ ] No full account management UI (deferred to post-pilot)
[ ] Sidebar includes link to /settings
```

### 11.2 — useFirstVisit hook (M9 Prompt 25)

```
[ ] frontend/src/hooks/useFirstVisit.ts (or equivalent) exists
[ ] Uses localStorage key: ais_first_visit_dismissed
[ ] Returns boolean indicating first visit
[ ] Guided walkthrough content is deferred — hook is structural only
```

### 11.3 — FeedbackButton (M10 Prompt 35)

```
[ ] frontend/src/components/common/feedback-button.tsx (or equivalent) exists
[ ] Bottom-right fixed positioning
[ ] Popover structure present
[ ] v0.1 behavior: mailto link to founder inbox
[ ] Backend feedback endpoint (POST /api/v1/feedback) deferred to post-pilot
```

### 11.4 — CookieConsent banner (M10 Prompt 35)

```
[ ] CookieConsent component exists
[ ] Uses localStorage key: ais_cookie_consent
[ ] Banner appears on first visit, dismissed on acceptance
[ ] Analytics gating (blocking Umami/Vercel Analytics until consent) is deferred to post-pilot
[ ] Privacy policy content at /privacy is deferred — placeholder remains
```

### 11.5 — SaaS gap item awareness

```
[ ] No Stage 4 code introduces billing, entitlements, or plan/tier logic
[ ] No Stage 4 code blocks future addition of:
    - Subscriptions/plans tables
    - Usage metering
    - Webhook infrastructure
    - GDPR data subject request workflow
```

---

## PHASE 12: Frozen Contracts Verification

### 12.1 — Core Stage 4 frozen contracts

```
[ ] All Stage 1, 2, 3 frozen contracts — verified in Phase 1
[ ] qa_chunk, qa_query_log, status_assertion, llm_call_log schemas — Migration 7
[ ] case_messages schema — Migration 8
[ ] HNSW index on qa_chunk.embedding — vector_cosine_ops, m=16, ef_construction=64
[ ] status_assertion append-only trigger
[ ] AnthropicClient API — complete() and stream() signatures
[ ] LLM_SERVICE enum — 'router' | 'qa' | 'composer'
[ ] BudgetExceededError → HTTP 503 + Retry-After: 3600
[ ] QA_SYSTEM_PROMPT_V1 + QA_SYSTEM_PROMPT_VERSION
[ ] AFCFTA_LIVE_REFUSAL structural refusal token
[ ] ROUTER_SYSTEM_PROMPT_V1 + ROUTER_SYSTEM_PROMPT_VERSION
[ ] Intent enum (11 values)
[ ] INTENT_TO_COMPOSITION_STRATEGY map — exhaustively covers all intents
[ ] ExtractedFact, ServiceCall, RoutedTurn, CompositionStrategy, CaseState schemas
[ ] dispatch_for(intent, case_state) signature and behavior
[ ] RouterFallback.classify() signature + fallback engagement policy
[ ] 'fallback_engaged' error_code on llm_call_log
[ ] 60-turn router golden set IDs (GT-001..GT-060+)
[ ] Four router exit metrics and thresholds (95% / 90% / 80% / 90%)
```

### 12.2 — New frozen contracts from v0.2

```
[ ] /settings page stub — email display + mailto delete link
[ ] useFirstVisit hook — ais_first_visit_dismissed localStorage key
[ ] FeedbackButton — bottom-right fixed, mailto in v0.1
[ ] CookieConsent — ais_cookie_consent localStorage key
```

### 12.3 — Additional frozen contracts from handbook §8

```
[ ] Composition validator golden set — M8 Prompt 20
[ ] SSE wire contract in docs/concepts/chat-sse.md — M8 Prompt 18
[ ] Card slot rendering rule — unknown type renders placeholder
[ ] Inline citation placeholder syntax — [CITE:N]
[ ] factsUpdated global DOM event — M10 Prompt 34
[ ] Replay-from-UI behavior — DecisionRow Replay button
[ ] 3 starter suggestion chips — M10 Prompt 35
[ ] error_code → user-facing copy table — M10 Prompt 35
[ ] Mobile breakpoint behavior — < 768px
[ ] Accessibility floor — WCAG AA, aria-live, keyboard nav, axe-clean
[ ] Deterministic boundary, extended — no deterministic → LLM import
[ ] LLM-tree shape — anthropic_client or llm_call_log imports only
```

---

## DELIVERABLE FORMAT

```markdown
# STAGE 4 AUDIT REPORT: [UTC TIMESTAMP]

## PRIOR STAGE CONTRACTS
| Stage | Contract | Status |
|-------|----------|--------|
| 1 | Health + auth | PASS/FAIL |
| 2 | HS6 + rules + tariffs | PASS/FAIL |
| 2 | Source attribution (v0.2) | PASS/FAIL/AMBER |
| 3 | Boundary + golden + replay | PASS/FAIL |
| 3 | SaaS extensibility (v0.2) | PASS/FAIL/AMBER |

## EXTENDED DETERMINISTIC BOUNDARY
| Check | Status |
|-------|--------|
| Import-graph (extended) | PASS/FAIL |
| No LLM in deterministic | PASS/FAIL |
| LLM tree shape valid | PASS/FAIL |

## NEW DATABASE TABLES
| Table | Exists | Row Count | Triggers |
|-------|--------|-----------|----------|
| qa_chunk | YES/NO | [N] | HNSW index |
| qa_query_log | YES/NO | [N] | — |
| status_assertion | YES/NO | [N] | append-only |
| llm_call_log | YES/NO | [N] | — |
| case_messages | YES/NO | [N] | limited-update |

## LLM SERVICES
| Service | Exists | Tests | Key Constraint |
|---------|--------|-------|----------------|
| AnthropicClient | YES/NO | [N] | budget guard |
| QAService | YES/NO | [N] | refusal gate |
| RouterService | YES/NO | [N] | never answers |
| Composer | YES/NO | [N] | never paraphrases card |

## CHAT ORCHESTRATION
| Feature | Status |
|---------|--------|
| SSE streaming | PASS/FAIL |
| Message persistence | PASS/FAIL |
| Error handling | PASS/FAIL |
| Composition validator | PASS/FAIL |

## FRONTEND
| Feature | Status |
|---------|--------|
| Build succeeds | PASS/FAIL |
| Zero business logic | PASS/FAIL |
| Card rendering | PASS/FAIL |
| SSE streaming | PASS/FAIL |
| Accessibility (WCAG AA) | PASS/FAIL |
| Mobile responsive | PASS/FAIL |
| Error display | PASS/FAIL |

## SAAS SCAFFOLDING (v0.2)
| Component | Exists | Functional | Notes |
|-----------|--------|------------|-------|
| /settings page stub | YES/NO | Email + mailto | |
| useFirstVisit hook | YES/NO | localStorage key | |
| FeedbackButton | YES/NO | Bottom-right mailto | |
| CookieConsent | YES/NO | localStorage key | |
| No premature billing/entitlements | YES/NO | | |

## CONVERSATION FAILURE MODES
| Scenarios tested | [N]/28 |
| All pass | YES/NO |

## CODE QUALITY
| Metric | Backend | Frontend |
|--------|---------|----------|
| Dead imports | [N] | N/A |
| Lint errors | [N] | [N] |
| Test count | [N] | [N] |
| Coverage | [X]% | N/A |

## FROZEN CONTRACTS
| Category | Count | All Verified |
|----------|-------|-------------|
| Core (Stages 1-4) | [N] | YES/NO |
| SaaS scaffolding (v0.2) | 4 | YES/NO |
| Additional Stage 4 | [N] | YES/NO |

## BLOCKING ISSUES
1. [description, fix estimate]

## STAGE 5 READINESS VERDICT
[ ] All prior frozen contracts preserved
[ ] Extended boundary passes
[ ] Chat end-to-end works (SSE)
[ ] Cards render correctly
[ ] Composer never paraphrases
[ ] Router never answers
[ ] Every turn persisted to case_messages
[ ] Frontend has zero business logic
[ ] ≥ 28 adversarial scenarios pass
[ ] Accessibility clean
[ ] /settings page stub present (v0.2)
[ ] FeedbackButton scaffolded (v0.2)
[ ] CookieConsent scaffolded (v0.2)
[ ] useFirstVisit hook present (v0.2)

**VERDICT: READY / NOT READY for Stage 5**
```

---

## EXECUTION COMMANDS

```bash
# 1. Prior stage verification
pytest tests/boundaries/ -v
pytest tests/golden/ -v

# 2. Migration round-trip
alembic downgrade base && alembic upgrade head

# 3. Full test suite
pytest -q --tb=short

# 4. Coverage
pytest --cov=app --cov-report=term-missing -q 2>&1 | tail -20

# 5. Dead imports
ruff check app/ --select F401,F841

# 6. Type checking
mypy --strict app/services/llm/ app/services/orchestration/

# 7. LLM contamination check
grep -rn "from app.services.llm\|import anthropic" app/services/deterministic/

# 8. Start server
uvicorn app.main:app --port 8000 &
sleep 3

# 9. Chat end-to-end test
# [SSE curl command to test chat endpoint]

# 10. Stop server
kill %1

# 11. Frontend
cd frontend
pnpm install --frozen-lockfile
pnpm lint
pnpm build

# 12. Frontend business logic check
grep -rn "eligible\|pathway\|vnom_percent\|va_percent" src/ --include="*.ts" --include="*.tsx"

# 13. SaaS scaffolding checks (v0.2)
test -f src/app/settings/page.tsx && echo "EXISTS" || echo "MISSING"
grep -rn "ais_first_visit_dismissed" src/ --include="*.ts" --include="*.tsx"
grep -rn "ais_cookie_consent" src/ --include="*.ts" --include="*.tsx"
find src/ -path "*feedback*" -name "*.tsx" | head -5

# 14. No premature billing/entitlements
grep -rn "billing\|subscription\|entitlement\|plan.*tier" src/ --include="*.ts" --include="*.tsx" | grep -v "//\|build-plan\|checklist"

# 15. CI status
cd .. && gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion'
```
