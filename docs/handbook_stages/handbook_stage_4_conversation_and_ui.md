# AIS v0.1 Vibecoding Handbook — Stage 4: Conversation & UI

> **Version:** v0.2
> **Status:** Approved for execution
> **Document date:** 2026-04-17
> **Depends on:** `prd.md` v0.1, `data-strategy.md` v0.1, `architecture.md` v0.1, `build-plan.md` v0.1, `handbook_stage_1_foundation.md` v0.1, `handbook_stage_2_data_substrate.md` v0.1, `handbook_stage_3_engine_and_vertical_slice.md` v0.1, `saas_launch_gap_analysis.md` v0.1
> **Covers:** Milestones M6 (Q&A service), M7 (Router), M8 (Chat orchestration), M9 (Frontend foundation), M10 (Chat UI) from `build-plan.md` §3
> **Output:** A live chat interface on `afcfta.live` where a user types a natural-language question, receives a streamed SSE response containing a deterministic eligibility / tariff / evidence / status card inline, with a Sonnet 4.6 composed wrap-around and clickable citations; a Q&A path that answers legal questions with cited chunks and refuses eligibility questions; every turn persisted to `case_messages`, every fact accumulated into the case, every decision still byte-replayable. The engine, audit trail, and data substrate from Stages 2–3 are unchanged.
> **Time estimate:** 23–35 calendar days at solo-founder pace (5–7 days M6, 4–6 days M7, 4–6 days M8, 4–6 days M9, 6–10 days M10)

---

## 0. How to read this stage

This is **Stage 4 of 5** of the vibecoding handbook. Every rule from Stages 1, 2 and 3 still applies: you copy each prompt into Claude Code or Cursor, let the agent do the work, then run the commands in the `You run` block yourself. Do not skip ahead. Do not reorder.

| Stage | Milestones | Output |
|---|---|---|
| 1. Foundation | M0 | Hello-world end-to-end auth working |
| 2. Data substrate | M1, M2, M3 | HS6 + rules + tariff resolver queryable |
| 3. Engine & vertical slice | M4, M5 | Replayable eligibility decision for one product |
| **4. Conversation & UI** | **M6–M10** | **Chat-style frontend with cards and citations** |
| 5. Broadening, hardening & launch | M11–M13 | Pilot-ready afcfta.live |

By the end of Stage 4, the vertical slice from Stage 3 is wrapped in a chat interface a pilot user can actually sit in front of. The deterministic engine is unchanged — it is still the only path that decides eligibility, tariffs, and evidence. What Stage 4 adds is a thin LLM-touching layer that *dispatches* questions to the engine (the router), a Q&A layer that answers *narrative* legal questions without issuing verdicts, an orchestrator that streams results back as SSE events, and a Next.js frontend that renders those events as rich cards, citations, and streamed prose.

Stage 4 is also the stage that operationalises the deterministic boundary that Stage 3 drew. In Stage 3 the boundary was protected by static import-graph analysis and a hermetic runtime context. In Stage 4, two *new* components sit on top of the boundary — `RouterService` and `QAService` — and both are explicitly LLM-driven. Neither is allowed to answer an eligibility, tariff, or evidence question. Both must pass their outputs into the deterministic services to get the answer. The boundary test extends to cover the new `app/services/llm/*` tree, the composer is constrained never to paraphrase a card or contradict a verdict, and the composition validator runs post-stream sampling to catch drift.

This is the stage where the architecture stops being a contract and starts being a product. If anything about the separation of deterministic answers from conversational wrapping is going to fail, it fails here, under the first realistic user phrasings. Prefer the slower, audited path every time.

---

## 0.1 Corpus path normalization

This repository stores source inputs under:

- `source_of_truth_docs/` — PRD, Data Strategy, Architecture, Build Plan
- `derivative_reference_docs/` — `FastAPI_layout.md`, `project-structure.md`, `conversation-design.md`
- `handbook_stages/` — staged vibecoding handbooks
- `saas_gap_analysis/saas_launch_gap_analysis.md` — SaaS gap analysis

Generated build outputs such as `docs/handbook.md`, `docs/concepts/*`, `docs/dev/*`, and `tests/conversation/failure_modes.yaml` are created during execution and are not assumed to exist in this corpus unless a prior prompt created them.

Implementation paths are canonicalized to the Architecture/AGENTS layout: `app/`, `alembic/`, `tests/`, `scripts/`, `frontend/`, `.env.example`, `Dockerfile`, and `pyproject.toml`. Treat any leftover backend-prefixed reference as the corresponding root-level path.

---

## 1. Non-goals for Stage 4

Stage 4 ships the chat surface, the Q&A corpus, the router, the SSE orchestrator, and the Next.js chat UI. It explicitly does **not** ship:

- National customs scrapers — SARS, NCS, GRA, KRA, DGD CIV, DGD SEN, TRA, URA, RRA (M11 / Stage 5). The tariff corpus remains the WITS-only corpus from Stage 2 / M3. The UI renders what the data has; it does not paper over gaps.
- WTO Tariff Download Facility cross-check (M11 / Stage 5).
- Sentry integration, rate limits beyond the architecture defaults, observability dashboards (M12 / Stage 5).
- The polished landing page, pilot interest form, demo recording, or any marketing copy beyond the pilot-unsafe placeholder carried forward from Stage 1 (M13 / Stage 5).
- Golden-test-set expansion to ≥ 50 cases (M13 / Stage 5). Stage 4 carries forward the ≥ 10 cases frozen in Stage 3; it does not extend them.
- French-language UI and French-language router (post-pilot). Stage 4 is English-only. The Q&A embedding model (`bge-m3`) is multilingual but the UI strings, router prompts, and composition prompts are English.
- Voice input, real-time multi-user collaboration, chat thread full-text search (post-v0.1 in `build-plan.md`).
- `case_counterfactual` table or counterfactual scenario logic (post-v0.1). "What-if" is represented in Stage 4 as a follow-up turn that produces a *new* decision with its own `decision_id`; the previous decision is retained via the chat thread, not via a dedicated counterfactual table.
- Any change to the `EligibilityService.evaluate()` contract, the `EligibilityDecision` schema, the `fact_set_hash` / `outcome_hash` algorithm, the append-only triggers on `decisions`, or the replay contract. Every one of these is frozen by Stage 3 §8; changing any of them requires re-running Stage 3 verification.
- Any extension of the expression grammar or the FACT_KEYS registry. The router extracts the same 12 fact keys frozen in Stage 2 Prompt 1 (plus any Stage 3 additions that did not rename existing keys). If the router sees a phrasing it cannot map to an existing fact key, it returns `ambiguous` with a clarifying question — it does not invent a new key.
- The admin router-replay endpoint (`/api/v1/admin/router/replay` in Architecture §8.7). This is deferred to M12 with other operator tooling.

Additionally, the SaaS launch gap analysis (`saas_launch_gap_analysis.md`, 2026-04-16) identifies 30 items required for commercial operation that are not covered by the current build plan. Of these, the following are explicitly **not** Stage 4 work but must be tracked so that Stage 4 design decisions do not foreclose them:

- Terms of Service, Privacy Policy, Acceptable Use Policy, Cookie/Consent Notice, DPA template, Source Data Attribution page (T0 — legal/compliance; must exist before any user signs up; implementation in Stage 5 M13 or a new M14 milestone).
- Revenue model decision, entitlements schema, payment integration, usage metering (T1 — billing; architecture decisions needed now but implementation is post-pilot; Stage 4 does not add plan/tier fields to any schema).
- Incident response plan, SLA definition, monitoring escalation runbook, corpus update notification system (T2 — ops maturity; must be in place before pilot users rely on the system; belongs in M12/Stage 5 exit criteria).
- Product analytics instrumentation plan, session recording (T3 — instrumentation; required before v0.2 prioritization but not blocking Stage 4 completion).
- API changelog policy, rate-limit documentation by tier, sandbox environment, webhook design (T5 — API/partner readiness; required before Persona D onboarding; post-pilot).
- GDPR data subject request workflow, security model documentation, penetration test record (T6 — compliance hardening; partially addressed by M12; gaps remain).
- Bus factor documentation, secret rotation procedure, backup verification schedule (T7 — operational continuity; required for solo-founder risk mitigation).

Three T3/T4 items *do* touch the Stage 4 surface area and are incorporated into this handbook as lightweight scaffolding within existing prompts (not as new prompts), so that post-Stage-4 implementation is a content fill, not a structural retrofit:

- **In-app feedback button** (T3.2): A persistent "Send feedback" affordance in the chat UI. Stage 4 scaffolds the button and the click handler; the backend endpoint and delivery mechanism are deferred to Stage 5 or post-pilot. See Prompt 35.
- **First-run experience hooks** (T4.1): The empty state and suggestion chips from M10 Prompt 35 serve as the v0.1 onboarding surface. Stage 4 adds a `first_visit` flag to the chat layout so that a guided walkthrough can be layered on in post-pilot without restructuring. See Prompt 25.
- **Account management page stub** (T4.3): Stage 4 adds a `/settings` route placeholder behind the auth guard. The page renders the user's email and a "Delete account" link (pointing to a mailto: in v0.1). Full profile editing, session management, and API key management are post-pilot. See Prompt 24.

If the coding agent starts scaffolding any non-scaffolding SaaS-readiness work during Stage 4 (e.g., payment integration, GDPR erasure tooling, analytics dashboards), stop it and redirect to the next prompt in this stage.

---

## 2. Primary references

The coding agent should read these before each prompt where they are named. They are the source of truth; nothing in this handbook overrides them.

- `source_of_truth_docs/prd.md` §6 (UX model), §8 (the five core questions and the deterministic/LLM split), §10 (design principles — "facts, decisions, provenance, determinism")
- `source_of_truth_docs/architecture.md` §5.2 (LLM services inventory), §5.3 (orchestration services), §7.5 (`case_messages`), §8 (router, dispatch logic, composition), §9.2 (chat SSE wire contract), §9.6 (Q&A endpoints), §10 (frontend architecture), §13 (deterministic boundary — now extended to cover `app/services/llm/*`)
- `source_of_truth_docs/data-strategy.md` §6 (status corpus — manual seeding is what M6 lights up), §8 (Q&A corpus, chunking strategy, embedding model, guardrails), §9 (universal ingestion pipeline — the Q&A corpus uses the same five stages as Stages 1–3)
- `source_of_truth_docs/build-plan.md` §3 M6, §3 M7, §3 M8, §3 M9, §3 M10 (entrance / in-scope / out-of-scope / exit for all five)
- `derivative_reference_docs/conversation-design.md` (planning stub; only populated sections are authoritative. If a referenced section is still stubbed, the prompt that needs it must write it first.)
- No standalone `docs/conversation-failure-modes.md` input exists in this corpus. Prompt 20 authors the canonical 28-script regression corpus in `tests/conversation/failure_modes.yaml`.
- `derivative_reference_docs/FastAPI_layout.md` §9 (router layout for chat and Q&A endpoints), §11 (SSE response handling)
- `derivative_reference_docs/project-structure.md` (whole file — where `app/services/llm/` and `frontend/` sit in the tree)
- `handbook_stages/handbook_stage_1_foundation.md` §7 (frozen contracts carry forward unchanged)
- `handbook_stages/handbook_stage_2_data_substrate.md` §7 (`status_assertion` schema is the one Stage 2 deferred — Stage 4 creates it in M6)
- `handbook_stages/handbook_stage_3_engine_and_vertical_slice.md` §8 (every Stage 3 contract is frozen — Stage 4 *consumes* them and *does not modify* them)
- `saas_gap_analysis/saas_launch_gap_analysis.md` (whole file — 30 SaaS-readiness gaps identified against the existing corpus; Stage 4 scaffolds three T3/T4 items and defers the rest; see §1 non-goals for the mapping)

If a prompt reads ambiguous against any of these, the prompt is wrong — raise it, do not silently interpret. In particular, if a prompt seems to ask for any change to the deterministic engine or its schemas, it is wrong.

---

## 3. Working rules

The rules from Stages 1, 2 and 3 carry forward unchanged. Four additions specific to conversation and UI work:

1. The coding agent creates and edits files. You run all shell commands yourself.
2. After every prompt that changes code, you run the verification commands in the `You run` block before moving to the next prompt.
3. If a prompt changes a public contract (route shape, env var name, migration, SSE event shape, composer system prompt, router intent enum), the contract is frozen from the next prompt onward.
4. If the agent proposes additional dependencies beyond what a prompt names, it must justify each one in its summary. Reject speculative additions. Stage 4 adds exactly two backend runtime dependencies (`anthropic`, `sentence-transformers` for embeddings) plus the Next.js/Tailwind/shadcn frontend dependencies named in Prompt 22. No others.
5. Every prompt that touches the database requires an Alembic migration. Ad-hoc DDL is never acceptable.
6. Every prompt that adds an env var must also add it to `.env.example` with a safe development default. API keys get placeholder values (`sk-ant-PLACEHOLDER`), never real keys.
7. No secret of any kind is committed. `gitleaks` already runs in CI from Stage 1 Prompt 25. The Anthropic API key specifically is surfaced via Vercel/Render environment secrets, never via `.env` in production.
8. Carried over from Stage 3 — the deterministic boundary is *enforced*, not described. The boundary test from Stage 3 Prompt 12 extends in this stage (M6, Prompt 3) to cover `app/services/llm/*` imports: **no deterministic service may import from `app/services/llm/`**. The reverse is allowed (LLM services call deterministic services), but the import graph is unidirectional.
9. **New for Stage 4 — The composer never paraphrases a card.** The structured card returned by a deterministic service is passed through the SSE stream verbatim as a `card` event. The `composition_chunk` stream may introduce or contextualise the card but may not restate its verdict, modify its numbers, or omit its citations. The composition validator from M8 samples outputs against the underlying card and alerts on drift. This is a product-level guarantee, not a style preference.
10. **New for Stage 4 — The router never answers.** `RouterService.classify()` returns a `RoutedTurn` with an intent, extracted facts, and a dispatch plan. It does not call any deterministic service itself. It does not compose text. If the dispatch plan is empty (intents `meta`, `classification_help`, `ambiguous`), the composer emits a static response; the router never fills that gap.
11. **New for Stage 4 — Every chat turn is auditable.** `case_messages` records the user message, the router intent, the extracted facts, the `decision_id` (if any), the `qa_query_id` (if any), and the structured `content_blocks` the frontend rendered. `audit_log` records the routing action (`router.classified`) and the dispatch action (`dispatch.executed`) in addition to whatever the deterministic services already write. There is no path from "user typed something" to "assistant responded" that is not persisted and queryable.
12. **New for Stage 4 — Frontend has zero business logic.** Eligibility, pathway selection, tariff tiering, evidence requirement logic, and confidence class computation are all server-side. The frontend renders what the API returns. The lint rule from M9 Prompt 24 enforces this: the words `eligibility`, `tariff`, `evidence`, `pathway`, `confidence`, and `qualify` may appear as *strings* in frontend code (copy, labels) but never as *computed state* (branching, math, derived booleans). PR review double-checks.

---

## 4. Definition of Done per prompt

A prompt is only complete when all of the following are true:

1. The files named in the prompt exist with the specified content.
2. The commands in the `You run` block complete with exit code 0.
3. The agent's summary at the end of the prompt names every file it created or edited.
4. Any new env vars are documented in `.env.example`.
5. Any new Alembic migration runs cleanly with both `alembic upgrade head` and `alembic downgrade -1`.
6. For prompts that add or change an LLM service, `pytest tests/boundaries -v` still passes. No `app/services/deterministic/*` module imports from `app/services/llm/*`.
7. For prompts that add an SSE event type, the wire contract in `docs/concepts/chat-sse.md` (created in M8 Prompt 18) is updated in the same commit.
8. For prompts that change the composer system prompt, the composition validator golden set (M8 Prompt 20) is re-run. Any drift failure blocks the prompt.
9. For prompts that change the router prompt or intent enum, the router golden set (M7 Prompt 13) is re-run. Classification accuracy must remain ≥ 95% and fact-extraction precision ≥ 90%.
10. For prompts that change frontend code, the Vercel preview deployment green-lights, and the manual responsive check at 375 / 768 / 1280 px passes.
11. No regression: `pytest -q` still passes, `npm test` in `frontend/` still passes, and CI is still green on `main`.

---

## 5. Prompt status tracker

Copy this table into your working notes and tick as you go. M6 = Prompts 1–8; M7 = Prompts 9–14; M8 = Prompts 15–21; M9 = Prompts 22–27; M10 = Prompts 28–36.

| # | Prompt | Milestone | Status |
|---|---|---|---|
| 1 | Alembic migration 7 — `qa_chunk`, `qa_query_log`, `status_assertion` | M6 | ☐ |
| 2 | Q&A, status, and LLM-audit models, schemas, repositories | M6 | ☐ |
| 3 | `AnthropicClient` wrapper + budget guards + LLM boundary test extension | M6 | ☐ |
| 4 | Q&A corpus ingestion pipeline — acquirer, lander, chunker, embedder, promoter | M6 | ☐ |
| 5 | Q&A corpus run — ingest the pilot documents (≥ 3,000 chunks) | M6 | ☐ |
| 6 | `QAService.query()` — retrieval, composition, refusal, citation validation | M6 | ☐ |
| 7 | Q&A API endpoints + manual `status_assertion` seeding + `StatusService` overlay extension | M6 | ☐ |
| 8 | M6 exit gate — 20 golden questions, daily cost cap, retrieval p95 | M6 | ☐ |
| 9 | Router schemas — `RoutedTurn`, `ExtractedFact`, `ServiceCall`, intent enum | M7 | ☐ |
| 10 | `RouterService.classify()` — Claude Haiku intent + fact extraction | M7 | ☐ |
| 11 | `router_fallback.py` — regex-based classifier for LLM-outage resilience | M7 | ☐ |
| 12 | Dispatch logic — `dispatch_for(intent, case)` per Architecture §8.5 | M7 | ☐ |
| 13 | Router golden turn set — ≥ 60 turns, 11 intents, precision and recall gates | M7 | ☐ |
| 14 | M7 exit gate — classification ≥ 95%, extraction ≥ 90%/80%, latency p95 < 1.5s | M7 | ☐ |
| 15 | Alembic migration 8 — `case_messages` with `router_intent` and `content_blocks` | M8 | ☐ |
| 16 | `MessagesRepository` + SSE event framing utilities | M8 | ☐ |
| 17 | `TurnEvent` schemas + `docs/concepts/chat-sse.md` (wire contract) | M8 | ☐ |
| 18 | `ChatService.process_turn()` — orchestrate router → deterministic/Q&A → composer | M8 | ☐ |
| 19 | Composer wrap-around using Claude Sonnet 4.6 with strict-pass-through prompt | M8 | ☐ |
| 20 | Composition validator + post-stream sampling + 28 failure-mode replay harness | M8 | ☐ |
| 21 | `POST /api/v1/chat/turn` (SSE) + `GET /chat/threads` + `GET /chat/threads/{case_id}/messages` + M8 exit gate | M8 | ☐ |
| 22 | Next.js 15 App Router scaffold + Tailwind + shadcn/ui + Supabase SSR auth | M9 | ☐ |
| 23 | Supabase Auth flow — login, callback, session, `POST /auth/sync` integration | M9 | ☐ |
| 24 | Layout shell — `CaseSidebar`, `NewCaseButton`, `(app)/layout.tsx`, `/settings` stub, frontend lint rule | M9 | ☐ |
| 25 | Case pages — `/chat/[caseId]`, `/cases`, `/cases/[caseId]`, `FactPanel`, `EmptyState`, `useFirstVisit` hook | M9 | ☐ |
| 26 | Server-side proxy routes — `/app/api/v1/[...path]` forwards to FastAPI | M9 | ☐ |
| 27 | M9 exit gate — magic-link sign-in → case creation → fact panel → mobile responsive | M9 | ☐ |
| 28 | SSE client library — `lib/chat/stream.ts`, event dispatcher, reconnect | M10 | ☐ |
| 29 | `ChatThread`, `MessageBubble`, `ChatInputBar` — the conversation container | M10 | ☐ |
| 30 | `EligibilityCard` — verdict header, pathway block, evidence block, constraints, audit footer | M10 | ☐ |
| 31 | `TariffCard` + `TariffCard.GapHonestVariant` for Tier 3-only corridors | M10 | ☐ |
| 32 | `EvidenceChecklist`, `ConstraintsCard`, `CitationLink`, `SourceDrawer` | M10 | ☐ |
| 33 | `StreamedText` — token-by-token streaming + citation-pill retroactive insertion | M10 | ☐ |
| 34 | Multi-turn fact-panel sync + PATCH-from-panel; decision history + replay button on case page | M10 | ☐ |
| 35 | End-to-end UX polish — skeletons, errors, suggestions, feedback button, cookie consent, mobile, a11y | M10 | ☐ |
| 36 | M10 exit gate + Stage 5 handoff (includes SaaS gap deferred-items list) | M10 | ☐ |

---

## 6. Preflight — prerequisites from Stage 3

Before Prompt 1, confirm all of the following. These mirror the frozen contracts from `handbook_stage_3_engine_and_vertical_slice.md` §8. If any is not true, you are in Stage 3, not Stage 4.

1. `pytest tests/boundaries -v` passes locally and in CI. No deterministic service imports `httpx`, `random`, `datetime.now`, or anything from `app/services/llm/*` (the `llm/*` directory does not yet exist — Prompt 3 creates it).
2. `pytest tests/golden -v` passes with ≥ 10 hand-curated cases, including HS 110311 / GHA→NGA / CTH.
3. `curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" "https://api.afcfta.live/api/v1/cases" -d '{"title":"preflight"}' | jq -e '.data.case_id'` returns a UUID.
4. `POST /api/v1/cases/{case_id}/decisions` for HS 110311 / GHA→NGA returns an `EligibilityDecision` with `eligible=true, pathway_used='CTH'`.
5. `POST /api/v1/decisions/{id}/replay` returns `{"replay_status": "success", "outcome_match": true}`.
6. `bash scripts/vertical_slice_e2e.sh` prints `VERTICAL SLICE PASS`.
7. `python -m scripts.replay_decisions --sample 10` exits 0.
8. `alembic heads` returns exactly one head (migration 6 from Stage 3).
9. `gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion'` returns `"success"`.
10. `gitleaks detect --config .gitleaks.toml --redact` finds nothing.
11. The Supabase free-tier project still has > 300 MB free in its database quota and > 800 MB free in Storage (the Q&A corpus will consume both).
12. An Anthropic API key is provisioned in the team's secret manager and ready to be set as `ANTHROPIC_API_KEY` in Render and in `.env` for local dev. Budget set to $50/month in the Anthropic console for safety; v0.1 code-side cap is $5/day.

If any of these fail, do not start Stage 4. Stage 4 reads from Stage 3's decisions, cases, facts, and rules; if any of those are broken the chat layer will surface the break as a user-visible bug, not as a Stage 4 defect.

---
## Prompt 1 — Alembic migration 7: `qa_chunk`, `qa_query_log`, `status_assertion`

```
Read source_of_truth_docs/data-strategy.md §6.3 (status_assertion schema — entity-key convention: `subject_id` is a free-text key like `PSR:<uuid>`, `CORRIDOR:GHA:NGA:110311`, `RTA:ECOWAS`) and §8.3 (qa_chunk, qa_query_log schemas).
Read alembic/env.py (Stage 1 wiring).
Read the six migrations already in alembic/versions/ (count them: 1 from Stage 1, 3 from Stage 2, 2 from Stage 3 — six total heads collapse to one).

Add the seventh Alembic migration. It creates the three tables that M6 populates: two Q&A tables and the status-assertion overlay table that Stage 2 deferred and Stage 3 stubbed.

Work in these files:
- alembic/versions/0007_qa_status_tables.py (new)
- tests/integration/test_migration_0007.py (new)

Requirements:
1. The migration creates three tables, in this order:

   a. `status_assertion`:
      - `assertion_id UUID PRIMARY KEY DEFAULT uuid_generate_v4()`
      - `subject_type TEXT NOT NULL CHECK (subject_type IN ('psr_rule','tariff_schedule','corridor','rta','hs6'))`
      - `subject_id TEXT NOT NULL`  — free-text entity key (e.g., `PSR:<uuid>`, `CORRIDOR:GHA:NGA:110311`, `RTA:ECOWAS`)
      - `status TEXT NOT NULL CHECK (status IN ('agreed','provisional','pending','transitional','in_force','suspended','not_yet_in_force'))`
      - `effective_from DATE NOT NULL`
      - `effective_to DATE`
      - `source_id UUID NOT NULL REFERENCES source_registry(source_id) ON DELETE RESTRICT`
      - `evidence_text TEXT` — verbatim quote from source, used for audit rendering
      - `retrieved_at TIMESTAMPTZ NOT NULL`
      - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
      - `superseded_by UUID REFERENCES status_assertion(assertion_id)` — supersession is append-only; rows never UPDATE except to set this pointer
      - CHECK constraint `effective_to IS NULL OR effective_from <= effective_to`
      - INDEX on `(subject_type, subject_id)` and on `(status)` for hot paths
      - INDEX on `(subject_type, subject_id)` WHERE `superseded_by IS NULL` for "current active assertion" lookup
      - BEFORE UPDATE trigger `status_assertion_append_only` that raises unless the only changed column is `superseded_by` (mirrors the pattern from Stage 3 Migration 6 for `decisions`)

   b. `qa_chunk`:
      - `chunk_id UUID PRIMARY KEY DEFAULT uuid_generate_v4()`
      - `source_id UUID NOT NULL REFERENCES source_registry(source_id) ON DELETE RESTRICT`
      - `document_section TEXT`  — 'Article 4.2', 'Page 17', 'Section 3(b)', etc.
      - `chunk_text TEXT NOT NULL`
      - `chunk_token_count INT NOT NULL CHECK (chunk_token_count BETWEEN 50 AND 800)`
      - `language TEXT NOT NULL DEFAULT 'en' CHECK (language IN ('en','fr'))`
      - `embedding vector(1024) NOT NULL`  — `bge-m3` produces 1024-dim vectors; Data Strategy §8.5 says the column dimension follows the chosen model
      - `position_in_doc INT NOT NULL CHECK (position_in_doc >= 0)`
      - `preceding_context TEXT`  — 1-2 sentences preceding, for citation rendering
      - `following_context TEXT`  — 1-2 sentences following
      - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
      - UNIQUE constraint on `(source_id, position_in_doc)` to make re-ingestion deterministic
      - HNSW index on `embedding` using cosine distance: `CREATE INDEX idx_qa_chunk_embedding_hnsw ON qa_chunk USING hnsw (embedding vector_cosine_ops) WITH (m=16, ef_construction=64)`
      - INDEX on `(source_id, position_in_doc)` for sequential retrieval

   c. `qa_query_log`:
      - `query_id UUID PRIMARY KEY DEFAULT uuid_generate_v4()`
      - `case_id UUID REFERENCES cases(case_id) ON DELETE SET NULL`  — nullable, Q&A can be called outside a case
      - `user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE RESTRICT`
      - `user_query TEXT NOT NULL`
      - `retrieved_chunks JSONB NOT NULL`  — ordered list of `{chunk_id, similarity}`
      - `answer_text TEXT NOT NULL`
      - `cited_chunk_ids JSONB NOT NULL`  — subset of retrieved_chunks actually cited
      - `router_intent TEXT`  — populated in M7 onward; nullable for direct Q&A calls in M6
      - `refused BOOLEAN NOT NULL DEFAULT false`  — true when the Q&A refused to answer an eligibility/tariff question
      - `refusal_reason TEXT`  — populated when refused=true
      - `tokens_input INT NOT NULL`
      - `tokens_output INT NOT NULL`
      - `cost_usd_cents INT NOT NULL`  — integer cents to avoid float drift in aggregations
      - `responded_at TIMESTAMPTZ NOT NULL DEFAULT now()`
      - INDEX on `(user_id, responded_at DESC)`
      - INDEX on `(responded_at)` for the daily cost-cap aggregator from Prompt 3

2. The migration's `downgrade()` reverses all three tables and the trigger. `alembic downgrade -1` and `alembic upgrade head` round-trip cleanly.
3. The migration uses the `vector` type from pgvector — `pgvector` was enabled in Stage 1. Do not re-enable it.
4. Tests (≥ 6) in `test_migration_0007.py`:
   - Up migration succeeds.
   - The HNSW index exists and is usable (`SELECT indexname FROM pg_indexes WHERE tablename='qa_chunk'` contains `idx_qa_chunk_embedding_hnsw`).
   - The append-only trigger on `status_assertion` blocks a raw `UPDATE status SET status='agreed'` on a row (expected: trigger raises).
   - Setting `superseded_by` succeeds (trigger does not block it).
   - Down migration succeeds.
   - Up migration is idempotent after down (no "relation exists" errors).

When done, summarize:
- the three tables with their column counts
- the HNSW index configuration
- the append-only trigger behavior
```

**You run:**

```bash
alembic upgrade head
alembic downgrade -1
alembic upgrade head
pytest tests/integration/test_migration_0007.py -v
git add -A
git commit -m "db: migration 0007 — qa_chunk, qa_query_log, status_assertion (handbook stage 4, prompt 1)"
git push
```

If the HNSW index fails to build, check that `CREATE EXTENSION IF NOT EXISTS vector;` was run in the Supabase dashboard during Stage 1. It should have been — confirm before continuing.

---

## Prompt 2 — Q&A, status, and LLM-audit models, schemas, repositories

```
Read source_of_truth_docs/architecture.md §6 (repository inventory — QARepository, StatusRepository).
Read app/db/models/cases.py and app/db/models/users.py (Stage 3 patterns to mirror).
Read app/repositories/rules_repository.py (the established repository style).
Read app/core/canonical.py (Stage 3 Prompt 1 — we will hash the Q&A answer for audit).

Add the ORM models, Pydantic schemas, and repositories for the three M6 tables, plus a small helper service for LLM call logging that every LLM service in Stage 4 will reuse.

Work in these files:
- app/db/models/qa.py (new — StatusAssertion, QAChunk, QAQueryLog ORMs)
- app/schemas/qa.py (new — StatusAssertionOut, QAChunkOut, QAChunkWithSource, QAAnswer, QASource, QARefusal)
- app/schemas/status.py (new — StatusAssertionCreate, StatusAssertionOut)
- app/repositories/qa_repository.py (new)
- app/repositories/status_repository.py (new)
- app/services/llm/__init__.py (new — empty, creates the package; Prompt 3 puts the boundary guard on this directory)
- app/services/llm/llm_call_log.py (new — LLMCallLog ORM + persist helper)
- alembic/versions/0007_qa_status_tables.py (edit — add `llm_call_log` table to the same migration for atomicity)
- tests/unit/test_qa_repository.py (new)
- tests/unit/test_status_repository.py (new)
- tests/unit/test_llm_call_log.py (new)

Requirements:
1. In `qa.py` ORM:
   - `StatusAssertion` — all columns from Migration 0007 `status_assertion`.
   - `QAChunk` — all columns; `embedding` mapped to `Vector(1024)` via pgvector-sqlalchemy (already pinned).
   - `QAQueryLog` — all columns.
2. In `qa.py` schemas:
   - `QAChunkOut` — chunk_id, source_id, document_section, chunk_text, position_in_doc, language, preceding_context, following_context, created_at.
   - `QAChunkWithSource` — extends `QAChunkOut` with nested `source: SourceOut`.
   - `QASource` — citation payload: `source_id`, `document_section`, `provenance_url`, `retrieved_at`. This is what flows into chat cards in M8/M10.
   - `QAAnswer` — `query_id`, `answer_text`, `citations: list[QASource]`, `retrieved_chunk_count: int`, `refused: bool=False`, `refusal_reason: str | None`, `tokens_input`, `tokens_output`, `cost_usd_cents`.
   - `QARefusal` — convenience subtype used when `refused=True`; same shape as `QAAnswer` but with `answer_text` set to the static refusal text from Prompt 6.
3. `QARepository` exposes:
   - `async def insert_chunk(chunk: QAChunkCreate) -> QAChunk`
   - `async def bulk_insert_chunks(chunks: list[QAChunkCreate]) -> int` (idempotent via `ON CONFLICT (source_id, position_in_doc) DO NOTHING`).
   - `async def search(query_embedding: list[float], k: int = 8, language: str | None = None) -> list[tuple[QAChunk, float]]` — returns chunks ordered by cosine similarity (lower distance = better; return as `(chunk, similarity_score)` where similarity = 1 - distance).
   - `async def get_chunk(chunk_id: UUID) -> QAChunk | None`
   - `async def get_chunks_by_source(source_id: UUID) -> list[QAChunk]`
   - `async def log_query(log: QAQueryLogCreate) -> QAQueryLog`
   - `async def get_query(query_id: UUID) -> QAQueryLog | None`
   - `async def count_chunks(language: str | None = None) -> int`
4. `StatusRepository` exposes:
   - `async def get_current(subject_type: str, subject_id: str) -> StatusAssertion | None` — returns the active assertion (where `superseded_by IS NULL` and `effective_from <= now() < effective_to OR effective_to IS NULL`).
   - `async def list_by_subject_type(subject_type: str) -> list[StatusAssertion]`
   - `async def insert(dto: StatusAssertionCreate) -> StatusAssertion`
   - `async def supersede(old_id: UUID, new_dto: StatusAssertionCreate) -> StatusAssertion` — inserts new row, sets old.superseded_by.
5. `LLMCallLog` ORM + table (added to migration 0007 in the same commit):
   - `call_id UUID PRIMARY KEY`
   - `user_id UUID REFERENCES users(user_id)`
   - `case_id UUID REFERENCES cases(case_id)`  — nullable
   - `service TEXT NOT NULL CHECK (service IN ('router','qa','composer'))`
   - `model TEXT NOT NULL`  — `claude-haiku-4-5-20251001`, `claude-sonnet-4-6`, etc.
   - `tokens_input INT NOT NULL`
   - `tokens_output INT NOT NULL`
   - `cost_usd_cents INT NOT NULL`
   - `latency_ms INT NOT NULL`
   - `error_code TEXT`  — populated on failure
   - `called_at TIMESTAMPTZ NOT NULL DEFAULT now()`
   - INDEX on `(called_at)` for cost-cap aggregation.
   - INDEX on `(user_id, called_at DESC)`.
   `llm_call_log.py` exports a `persist_llm_call(session, entry: LLMCallEntry) -> None` helper.
6. Tests (≥ 20 total across the three files):
   - QARepository: insert chunk, bulk_insert idempotency, search returns k results ordered, search respects language filter, log_query round-trips.
   - StatusRepository: get_current returns only active assertions, supersede creates new row and marks old.
   - LLMCallLog: persist_llm_call writes a row; aggregate query `SUM(cost_usd_cents) WHERE called_at > now() - interval '24 hours'` returns the expected sum.

7. **Strict architecture:** `qa.py`, `status.py` schemas import nothing from `app/services/*`. Repositories import only from `app.core`, `app.db`, `app.schemas`.

When done, summarize:
- the three ORMs' column counts
- the repository method signatures
- the LLMCallLog table and its purpose
- the test counts
```

**You run:**

```bash
alembic downgrade -1
alembic upgrade head
pytest tests/unit/test_qa_repository.py tests/unit/test_status_repository.py tests/unit/test_llm_call_log.py -v
mypy --strict app/db/models/qa.py app/schemas/qa.py app/schemas/status.py app/repositories/qa_repository.py app/repositories/status_repository.py app/services/llm/llm_call_log.py
git add -A
git commit -m "qa: models, schemas, repositories, llm_call_log (handbook stage 4, prompt 2)"
git push
```

Confirm `mypy --strict` is clean and the migration round-trips successfully after the `llm_call_log` table was added.

---

## Prompt 3 — `AnthropicClient` wrapper + budget guards + LLM boundary test extension

```
Read source_of_truth_docs/architecture.md §3.5 (LLM configuration — models used in v0.1, budget guards).
Read source_of_truth_docs/architecture.md §13 (deterministic boundary — now extends to cover app/services/llm/*).
Read tests/boundaries/test_no_llm_in_deterministic.py (Stage 3 Prompt 12 — the import-graph test).
Read app/core/settings.py (Stage 1 Prompt 8 pattern for env vars).
Read app/services/llm/llm_call_log.py (Prompt 2).

Implement the single sanctioned wrapper around the Anthropic SDK, the budget guards, and extend the boundary test so no deterministic service can ever reach the LLM tree.

Work in these files:
- app/core/settings.py (edit — add ANTHROPIC_API_KEY, ANTHROPIC_DAILY_CAP_USD_CENTS, ANTHROPIC_PER_REQUEST_MAX_TOKENS)
- app/services/llm/anthropic_client.py (new)
- app/services/llm/budget_guard.py (new)
- app/services/llm/exceptions.py (new)
- tests/unit/test_anthropic_client.py (new — uses a mock transport, never hits the real API)
- tests/unit/test_budget_guard.py (new)
- tests/boundaries/test_no_llm_in_deterministic.py (edit — extend forbidden-imports list)
- tests/boundaries/test_llm_services_are_llm.py (new — the reverse assertion: LLM services may call deterministic services but not the reverse)
- .env.example (edit)
- pyproject.toml (edit — pin `anthropic>=0.40,<1.0`)

Requirements:
1. `settings.py` adds:
   - `ANTHROPIC_API_KEY: SecretStr` — required in prod; `sk-ant-PLACEHOLDER` default in dev.
   - `ANTHROPIC_DAILY_CAP_USD_CENTS: int = 500` — default $5/day.
   - `ANTHROPIC_PER_REQUEST_MAX_TOKENS: int = 4096`.
   - `ANTHROPIC_TIMEOUT_SECONDS: float = 30.0`.
   - `LLM_ENABLED: bool = True` — when False, the client raises `LLMDisabledError` on every call; used by CI to avoid flakiness and by local dev when offline.
2. `exceptions.py` defines:
   - `LLMError` — base.
   - `LLMDisabledError(LLMError)` — raised when `LLM_ENABLED=False`.
   - `BudgetExceededError(LLMError)` — raised when daily cap hit.
   - `LLMTimeoutError(LLMError)`.
   - `LLMAPIError(LLMError)` — wraps Anthropic SDK errors.
   - `ModelRefusalError(LLMError)` — raised when the model returns a refusal content block (handled specifically upstream).
3. `budget_guard.py` exposes:
   - `async def check_budget(session: AsyncSession, additional_cents: int = 0) -> None` — queries `llm_call_log` SUM(cost_usd_cents) WHERE called_at > now() - interval '24 hours', raises `BudgetExceededError` if current+additional > cap.
   - `async def estimate_cost(model: str, tokens_in: int, tokens_out: int) -> int` — returns cost in cents using the published per-model rates frozen in a `_RATE_TABLE` constant at the top of the file. Rate table covers `claude-haiku-4-5-20251001` and `claude-sonnet-4-6`. Hardcoded rates are acceptable — these change rarely and the constants are easy to update.
4. `anthropic_client.py` exposes:
   - `class AnthropicClient`:
     - Constructor takes `settings`, a `session_factory` (for logging), and an optional `transport` (for test injection via httpx MockTransport — mirrors the Stage 2 WITS client pattern).
     - `async def complete(*, model: str, system: str, messages: list[dict], max_tokens: int | None, case_id: UUID | None, user_id: UUID, service: Literal['router','qa','composer']) -> AnthropicCompletion` — non-streaming.
     - `async def stream(*, model: str, system: str, messages: list[dict], max_tokens: int | None, case_id: UUID | None, user_id: UUID, service: Literal['router','qa','composer']) -> AsyncIterator[StreamEvent]` — yields content chunks as they arrive; guarantees a final event carries token counts.
     - Both methods MUST:
       1. Call `check_budget` before making the API call.
       2. Enforce `ANTHROPIC_PER_REQUEST_MAX_TOKENS` as a ceiling on the `max_tokens` parameter (clamp, don't raise).
       3. Enforce `ANTHROPIC_TIMEOUT_SECONDS` via `asyncio.wait_for`.
       4. On success, log the call via `persist_llm_call` with `tokens_input`, `tokens_output`, `estimate_cost(...)`, `latency_ms`.
       5. On error, log the call with `error_code` populated and still persist; re-raise as `LLMError` subclass.
   - `AnthropicCompletion` Pydantic model: `text: str`, `tokens_input: int`, `tokens_output: int`, `model: str`, `stop_reason: str`.
   - `StreamEvent` Pydantic model: `type: Literal['text_delta','message_stop','error']`, `text: str | None`, `tokens_input: int | None`, `tokens_output: int | None`.
5. The client imports `anthropic` ONLY at module level inside `anthropic_client.py`. No other file in the codebase imports `anthropic` directly. The boundary tests enforce this.

6. **Boundary test extension** in `tests/boundaries/test_no_llm_in_deterministic.py`:
   - Add `app.services.llm` to the forbidden-imports list for every module under `app.services.deterministic`.
   - Add `anthropic` as a forbidden direct import for every module under `app.services.deterministic` (it was already forbidden for `httpx`; extend the pattern).
   - The test now uses `grimp` or `importlib.import_module` + AST to walk the deterministic tree and assert the import graph contains no forbidden arcs. If `grimp` is not already pinned, do not add it — use a pure-stdlib AST walk as in Stage 3 Prompt 12.

7. **Reverse boundary test** in `tests/boundaries/test_llm_services_are_llm.py`:
   - Every module under `app.services.llm` imports `anthropic_client` OR `llm_call_log` OR is an exceptions module (allow-list). Any module in this tree that does not touch the LLM infrastructure is a code-smell and should either move out or import `anthropic_client`.
   - This test is *permissive* — it just asserts the shape, not the content.

8. Tests in `test_anthropic_client.py` (≥ 12):
   - Happy-path `complete` returns AnthropicCompletion with non-zero tokens; a `llm_call_log` row is written.
   - `stream` yields N text_delta events and one message_stop event.
   - Budget exceeded raises `BudgetExceededError` and does NOT call the Anthropic API (assert mock transport received zero requests).
   - Per-request cap clamps `max_tokens` to `ANTHROPIC_PER_REQUEST_MAX_TOKENS`.
   - Timeout raises `LLMTimeoutError`; the log row has `error_code='timeout'`.
   - API 500 raises `LLMAPIError`; the log row has `error_code='api_error'`.
   - `LLM_ENABLED=False` raises `LLMDisabledError` without touching the transport.
   - Model refusal (content block with `type='refusal'`) raises `ModelRefusalError`.
   - `service='router'` is correctly logged; `service='composer'` is correctly logged; an invalid `service` parameter raises at type-check time.
   - Cost estimate for a known (model, tokens_in, tokens_out) triple matches the rate table to the cent.
   - Re-entering the client concurrently (5 parallel calls) does not double-count the budget.

9. Tests in `test_budget_guard.py` (≥ 6):
   - Zero prior calls → check passes.
   - Sum < cap → passes; sum == cap → passes; sum > cap → raises.
   - Rolling 24h window excludes calls older than 24h.
   - Cost estimate per model is deterministic.

When done, summarize:
- the AnthropicClient surface (complete, stream, parameters)
- the budget guard algorithm
- the boundary-test additions
- the env var additions
```

**You run:**

```bash
pytest tests/boundaries -v
pytest tests/unit/test_anthropic_client.py tests/unit/test_budget_guard.py -v
mypy --strict app/services/llm
git add -A
git commit -m "llm: anthropic client + budget guard + boundary extension (handbook stage 4, prompt 3)"
git push
```

If the boundary test fails because some deterministic service from Stage 3 imported something it shouldn't have, fix the deterministic service — do not weaken the test.

---

## Prompt 4 — Q&A corpus ingestion pipeline

```
Read source_of_truth_docs/data-strategy.md §8.2 (indexed source list), §8.4 (chunking), §8.5 (embedding), §8.6 (guardrails), §9 (universal five-stage pipeline).
Read docs/ingestion-pipeline.md (frozen by Stage 2 Prompt 10 — the BaseAcquirer / BaseLander / BaseValidator / BaseNormalizer / BasePromoter contracts).
Read app/ingestion/base/*.py (the five abstracts).
Read app/ingestion/wits/pipeline.py (Stage 2 Prompt 25 — the established reference implementation).
Read app/services/llm/anthropic_client.py (Prompt 3 — NOT used here; Q&A ingestion is still deterministic embedding via bge-m3).

Implement the Q&A corpus ingestion pipeline. This is the fifth ingestion pipeline in the codebase (after HS2017, Appendix IV, Annex 2, and WITS). It uses the universal five-stage pattern from Stage 2. Critically, the *chunker* and *embedder* stages are deterministic — no LLM calls. Embeddings are generated locally via sentence-transformers.

Work in these files:
- pyproject.toml (edit — pin `sentence-transformers>=3.0,<4.0`, `transformers`, `torch` CPU-only)
- app/ingestion/qa/__init__.py (new)
- app/ingestion/qa/acquirer.py (new)
- app/ingestion/qa/lander.py (new)
- app/ingestion/qa/validator.py (new)
- app/ingestion/qa/chunker.py (new — deterministic, test-heavy)
- app/ingestion/qa/embedder.py (new — bge-m3 via sentence-transformers)
- app/ingestion/qa/promoter.py (new)
- app/ingestion/qa/pipeline.py (new — wires the five stages)
- app/ingestion/qa/manifest.py (new — the controlled list of source documents, per Data Strategy §8.2)
- tests/unit/test_qa_chunker.py (new — ≥ 15 tests, chunker is high-risk)
- tests/unit/test_qa_embedder.py (new)
- tests/unit/test_qa_promoter.py (new)
- tests/integration/test_qa_pipeline_e2e.py (new — synthetic 3-page PDF end-to-end)
- .env.example (edit — `QA_EMBEDDER_MODEL=BAAI/bge-m3`)

Requirements:
1. `manifest.py` exports a frozen list `QA_SOURCES: list[QASource]` of the sources to ingest. Each entry: `{source_group, short_title, source_url, language, expected_page_count_min}`. For v0.1, seed with:
   - AfCFTA Agreement main text (en, fr)
   - Annex 2 (Rules of Origin) (en)
   - Appendix I (Definitions) (en)
   - Appendix III (Operational Certification) (en)
   - Appendix IV (Product-Specific Rules) (en) — re-indexed despite the structured parse; Q&A needs full-text access
   - Ministerial Decision 1/2020 (en)
   - Ministerial Decision 2/2020 (en)
   - AU Secretariat Guidance Note 1 (en)
   - Pilot-country circulars: Ghana GRA, Nigeria NCS, Cameroon DGD, Côte d'Ivoire DGD, Senegal DGD (all published, en or fr)
   The exact list is what M6 Prompt 5 will run against.

2. `acquirer.py` — subclass of `BaseAcquirer`:
   - Downloads PDFs via httpx (respect `User-Agent: afcfta.live/0.1 (team@afcfta.live)`).
   - Stores to Supabase Storage at `sources/qa/{source_id}/{retrieved_at_iso}/{filename}` per the Stage 1 convention.
   - Idempotent: checksum before download; if already registered in `source_registry` with matching checksum, skip.

3. `lander.py` — subclass of `BaseLander`:
   - Extracts text per-page using `pypdf` (already pinned from Stage 2 Prompt 15).
   - Writes to `staging.qa_raw` (add this staging table to migration 0007 — edit that migration to include it, since Prompts 1–3 are a coherent slice).
   - `staging.qa_raw` columns: `staging_id UUID PK`, `source_id`, `page_num INT`, `page_text TEXT`, `extracted_at TIMESTAMPTZ`.

4. `validator.py` — subclass of `BaseValidator`:
   - Asserts page count ≥ `expected_page_count_min`.
   - Asserts total text length across pages ≥ 1000 chars (catches image-only PDFs).
   - Asserts detectable language matches manifest entry (use `fasttext` is too heavy — use the `langdetect` library; pin it if not already).
   - Writes failures to `staging.validation_errors` per the Stage 2 pattern.

5. `chunker.py` — the high-stakes component:
   - `class QAChunker`:
     - `def chunk(self, pages: list[StagedPage], source: SourceRegistry) -> list[ChunkedPayload]`
   - Algorithm per Data Strategy §8.4:
     - Tokenize using the bge-m3 tokenizer (it ships with the model; use it for token counting so the chunk sizes match what the embedder sees).
     - Target ≈ 500 tokens per chunk with 100-token overlap.
     - **Respect document structure**: prefer to end a chunk at a section/article/paragraph boundary when one is within ±20% of the target size. Detect boundaries via regex on normalized text: `^\s*Article\s+\d+`, `^\s*Section\s+[A-Z0-9]+`, `^\s*\([a-z]\)`, `^\s*\d+\.\s`, blank-line runs ≥ 2.
     - **Never split mid-sentence**: if the target size lands inside a sentence, extend to the next sentence boundary (`[.!?]\s+[A-Z]`).
     - **Preceding/following context**: 1-2 sentences before and after each chunk, captured raw.
     - **Document section label**: the last matched structural marker before the chunk start (e.g., `Article 4.2`, `Page 17` fallback).
   - Deterministic: same input produces identical chunks (no randomness, no time-dependent behavior). Tests assert this.

6. `embedder.py`:
   - `class QAEmbedder`:
     - `__init__(self, model_name: str = settings.QA_EMBEDDER_MODEL)` — lazy-loads bge-m3 on first `embed()` call.
     - `def embed(self, texts: list[str]) -> list[list[float]]` — returns 1024-dim vectors (bge-m3 default).
     - CPU-only; batch size 8; no GPU assumption. The model takes ~30 seconds to load, ~50ms per chunk on a Render free-tier CPU. Document this.
   - Deterministic: `torch.manual_seed(42)` at model load. Same input + same model version → same vectors to machine precision.

7. `promoter.py` — subclass of `BasePromoter`:
   - Transactional insert of the chunk list via `QARepository.bulk_insert_chunks`.
   - Emits a `PipelineReport` row per source with `chunks_created`, `tokens_total`, `duration_ms`.
   - Idempotent: on re-run, `ON CONFLICT (source_id, position_in_doc) DO NOTHING` via the repository.

8. `pipeline.py`:
   - `class QAPipeline(IngestionPipeline)`:
     - `async def run(self, source_manifest_entry: QASource) -> PipelineReport`
     - Wires the five stages in order with the shared `PipelineContext`.

9. Tests (≥ 30 across all test files):
   - Chunker: 15 unit tests covering target-size adherence, overlap, structural-boundary preference, no mid-sentence splits, preceding/following context, document_section labeling, non-English (French) input, tables/lists handling, determinism (same input → same chunks across 10 runs), edge case of text < target size (single chunk), edge case of text just over target size.
   - Embedder: 5 unit tests covering output dimensions (1024), determinism (same input → byte-identical vectors), batch parity (batched == per-item concatenated), non-English input, model load is lazy (first call loads; `embed_eagerly=True` kw loads in `__init__`).
   - Promoter: 5 tests covering transactional write, idempotent re-run, PipelineReport shape.
   - Pipeline E2E: 5 integration tests using a synthetic 3-page PDF fixture in `tests/fixtures/qa/synthetic.pdf`. Asserts the chunk count is plausible (10-20 chunks for 3 pages of AfCFTA-like text), all have embeddings, all are promoted, re-running the pipeline is a no-op.

10. **Strict architecture:** Q&A ingestion imports nothing from `app/services/*` (it is infrastructure, not a service call). It only imports from `app.repositories`, `app.db`, `app.core`, `app.ingestion.base`.

When done, summarize:
- the five stages and their file locations
- the chunker algorithm in three bullets
- the embedder model and dimensions
- the test count per file
```

**You run:**

```bash
alembic downgrade -1
alembic upgrade head   # picks up staging.qa_raw
pytest tests/unit/test_qa_chunker.py tests/unit/test_qa_embedder.py tests/unit/test_qa_promoter.py -v
pytest tests/integration/test_qa_pipeline_e2e.py -v
mypy --strict app/ingestion/qa
git add -A
git commit -m "qa: ingestion pipeline — acquirer, lander, chunker, embedder, promoter (handbook stage 4, prompt 4)"
git push
```

The first time you run the pipeline, bge-m3 will download (~2 GB). On Render this happens inside the worker; expect a 60-90 second cold start on the GitHub Actions runner in subsequent prompts.

---

## Prompt 5 — Q&A corpus run: ingest the pilot documents

```
Read app/ingestion/qa/manifest.py (Prompt 4).
Read app/ingestion/qa/pipeline.py (Prompt 4).
Read source_of_truth_docs/data-strategy.md §8.7 (v0.1 commitment: ≥ 3,000 chunks across the pilot corpus).
Read .github/workflows/ (Stage 1 Prompt 22 — GHA workflow patterns).

Run the Q&A ingestion for every source in the manifest and commit the inventory CSV. Add a GHA workflow that can re-run this from a button click.

Work in these files:
- scripts/ingest_qa_corpus.py (new — CLI wrapper around QAPipeline)
- .github/workflows/qa-ingest.yml (new — manual trigger, writes to the real Supabase)
- tests/integration/test_qa_ingest_script.py (new — uses a mocked manifest with 1 synthetic source)
- docs/concepts/qa-corpus.md (new — the corpus-level reference doc)

Requirements:
1. `ingest_qa_corpus.py`:
   - Accepts `--source-id UUID` (optional — run for a single source) or `--all` (run every entry in `QA_SOURCES`).
   - Accepts `--dry-run` (default False) — parse and validate, but do not promote.
   - Prints a per-source report: `source_id | short_title | pages | chunks | tokens | duration_ms | status`.
   - Exits non-zero if any source fails.
2. `qa-ingest.yml`:
   - Triggered manually via `workflow_dispatch` with a `source_id` input (optional, defaults to `all`).
   - Uses GitHub secrets for `DATABASE_DIRECT_URL`, Supabase Storage credentials, Anthropic key (not used here, but kept consistent with other workflows).
   - Runs `python -m scripts.ingest_qa_corpus --all` in the repository root.
   - Caches the bge-m3 model across runs (`~/.cache/huggingface`) to avoid re-downloading.
   - Posts the PipelineReport as a workflow summary.
3. Run the real ingestion once, for all sources in the manifest. Confirm:
   - `SELECT COUNT(*) FROM qa_chunk` >= 3,000.
   - `SELECT COUNT(DISTINCT source_id) FROM qa_chunk` equals the manifest size.
   - `SELECT AVG(chunk_token_count) FROM qa_chunk` is between 400 and 600.
   - No chunks have NULL embeddings.
   - Source registry has one row per manifest entry, `status='active'`.
4. `docs/concepts/qa-corpus.md` documents:
   - The manifest composition.
   - The chunk schema and citation conventions.
   - The refusal guardrail ("Q&A never answers eligibility/tariff/evidence").
   - The cost of re-indexing (swapping embedding models requires re-running the whole pipeline).
   - How to add a source: (1) PR the manifest, (2) run the GHA workflow, (3) confirm chunk count > threshold.
5. The test `test_qa_ingest_script.py` uses a monkeypatched manifest with 1 synthetic source and asserts the script exits 0 and prints the expected report shape.

When done, summarize:
- the corpus size by source
- the final total chunk count and token distribution
- the GHA workflow behavior
- any sources that failed and why
```

**You run:**

```bash
# Dry run first to confirm no surprises
python -m scripts.ingest_qa_corpus --all --dry-run
# Real run (will take 15-30 minutes on first pass due to model download + embedding)
python -m scripts.ingest_qa_corpus --all

# Verify
psql "$DATABASE_DIRECT_URL" -c "SELECT COUNT(*) FROM qa_chunk;" | grep -E "[3-9][0-9]{3,}|[0-9]{5,}"
psql "$DATABASE_DIRECT_URL" -c "SELECT source_id, COUNT(*) FROM qa_chunk GROUP BY source_id ORDER BY 2 DESC;"
psql "$DATABASE_DIRECT_URL" -c "SELECT AVG(chunk_token_count), MIN(chunk_token_count), MAX(chunk_token_count) FROM qa_chunk;"
psql "$DATABASE_DIRECT_URL" -c "SELECT COUNT(*) FROM qa_chunk WHERE embedding IS NULL;" | grep -E "^\s*0\s*$"

pytest tests/integration/test_qa_ingest_script.py -v
git add -A
git commit -m "qa: ingest pilot corpus; ≥ 3000 chunks (handbook stage 4, prompt 5)"
git push
```

If any source fails to ingest, capture the error and investigate. Do not mark Prompt 5 done with a partial corpus. If a source PDF is truly unreachable (e.g., a 404 that persists), move it to a `MANIFEST_DEFERRED` list with a justification and document the gap in `docs/concepts/qa-corpus.md`.

---

## Prompt 6 — `QAService.query()` — retrieval, composition, refusal, citation validation

```
Read source_of_truth_docs/architecture.md §5.2 (QAService signature: `query(question, case_context) → QAAnswer`).
Read source_of_truth_docs/data-strategy.md §8.6 (Q&A guardrails — active sources only, refusal instruction, cite every claim).
Read derivative_reference_docs/conversation-design.md §6 (conversation boundaries — what the assistant does and does not know).
Read app/services/llm/anthropic_client.py (Prompt 3).
Read app/repositories/qa_repository.py (Prompt 2).
Read app/ingestion/qa/embedder.py (Prompt 4 — we reuse the embedder for query-time embedding).

Implement QAService. This is the first LLM-driven service in the codebase. It never issues eligibility, tariff, or evidence verdicts. It answers narrative legal questions with inline citations or refuses with a redirect.

Work in these files:
- app/services/llm/qa_service.py (new)
- app/services/llm/qa_prompts.py (new — the system prompt lives here, versioned)
- app/services/llm/citation_validator.py (new)
- tests/unit/test_qa_service.py (new)
- tests/unit/test_citation_validator.py (new)
- tests/integration/test_qa_service_e2e.py (new — uses the real corpus + mocked Anthropic transport)

Requirements:
1. `qa_prompts.py`:
   - `QA_SYSTEM_PROMPT_V1` constant. Content (write it in full, do not abbreviate; this is the operational prompt):
     - Role: "You are a legal assistant for AfCFTA trade queries."
     - Citation rule: "Cite every factual claim with `[source_id:document_section]` notation. If you cannot cite a claim, do not make it."
     - Scope rule: "You answer narrative and legal questions only. You DO NOT answer: (a) whether a specific product qualifies for AfCFTA preference, (b) what tariff rate applies to a specific corridor, (c) what documents are required for a specific case, (d) what the HS code for a product is. If asked any of these, respond with exactly the refusal template below and stop."
     - Refusal template: "I can help you understand how AfCFTA rules work, but I can't give a verdict on your specific product. For an eligibility check, tariff rate, or evidence list, please use the case-backed query (type `check eligibility for [product] from [exporter] to [importer]`) and I'll hand off to the deterministic engine. — AFCFTA_LIVE_REFUSAL"
     - Grounding rule: "Only use information from the provided chunks. If the chunks do not contain an answer to the question, say `I don't have information on that in my corpus` and list the chunk ids you did retrieve for transparency. Do not invent."
     - Format: "Return plain prose. Inline citations go in square brackets. No markdown headers. No bold or italic. No bullets unless the source uses them."
   - `QA_SYSTEM_PROMPT_VERSION = "v1"` constant. Every query logs this version so a prompt change is traceable.
   - The `AFCFTA_LIVE_REFUSAL` marker at the end of the refusal template is the detection token the composition layer in M8 uses to handle refusals as a structured event rather than as prose. Do not remove it.

2. `citation_validator.py`:
   - `def parse_citations(answer_text: str) -> list[ParsedCitation]` — regex-extracts `[source_id:section]` patterns. Returns tuples `(raw, source_id, section, start_offset, end_offset)`.
   - `async def validate_citations(citations: list[ParsedCitation], repo: QARepository, sources_repo: SourcesRepository) -> list[ValidatedCitation]` — looks up each source_id in `source_registry`, asserts it is `status='active'`, optionally asserts the `section` appears in at least one `qa_chunk.document_section` of that source. Returns a list of `ValidatedCitation` with `resolved: bool` and a `reason` when unresolved.
   - `def format_failure_report(validated: list[ValidatedCitation]) -> str | None` — returns None if all citations resolve; otherwise a human-readable report used in logs.

3. `qa_service.py`:
   - `class QAService`:
     - `async def query(self, *, question: str, user_id: UUID, case_id: UUID | None = None, k: int = 8, language: str = 'en') -> QAAnswer`
     - Steps:
       1. Embed the question using `QAEmbedder.embed([question])[0]`.
       2. Retrieve top-K chunks via `QARepository.search(query_embedding=..., k=k, language=language)`.
       3. If `retrieved_chunks` is empty → return a `QAAnswer` with `answer_text="I don't have information on that in my corpus."`, `refused=False`, no citations, and still log to `qa_query_log`.
       4. Build the messages payload: system prompt = `QA_SYSTEM_PROMPT_V1`; user message = a templated "Question: {question}\n\nRelevant passages:\n{chunk_block}" where chunk_block contains each retrieved chunk preceded by its `[source_id:document_section]` citation handle.
       5. Call `AnthropicClient.complete(model='claude-sonnet-4-6', system=..., messages=..., max_tokens=1024, user_id=user_id, case_id=case_id, service='qa')`.
       6. If the response contains the `AFCFTA_LIVE_REFUSAL` token: parse it as a refusal; set `refused=True`, `refusal_reason='out_of_scope'`, clip the text to the refusal template (strip any content after the token).
       7. Otherwise: run `citation_validator.validate_citations`. If any citation is unresolved → one retry with a stricter appended instruction ("Your previous answer cited {unresolved_count} sources that do not exist. Re-answer using only these verified citations: {resolved_source_ids}."). If the retry still fails → drop the unresolved citations from `cited_chunk_ids`, log the drift, but return the (sanitized) answer.
       8. Construct `QAAnswer` with `answer_text`, `citations` built from the `cited_chunk_ids` resolved via `QARepository.get_chunk` + `SourcesRepository.get_by_id`, `retrieved_chunk_count=len(retrieved)`, token counts, cost.
       9. Persist to `qa_query_log` with all fields.
       10. Return.

   - The service is async-safe: each query is independent; no shared state.
   - `max_tokens=1024` by default — tight enough that a rambling answer hits the stop; loose enough for a paragraph-length cited response.

4. **Refusal handling is structural, not soft.** The `AFCFTA_LIVE_REFUSAL` token is the guarantee that the layer above can distinguish "Q&A refused" from "Q&A answered". Do not rely on text-matching "sorry" or "I can't" — those are prose, not signals.

5. Tests in `test_qa_service.py` (≥ 15) using a mocked `AnthropicClient`:
   - Happy path: returns a QAAnswer with citations, logs to `qa_query_log`.
   - Empty corpus: returns the no-information response, refused=False.
   - Refusal: model returns an answer containing `AFCFTA_LIVE_REFUSAL` → QAAnswer.refused=True.
   - Citation validation: all citations resolve → answer passes through.
   - Citation validation: 1 citation doesn't resolve → one retry; if retry resolves → pass.
   - Citation validation: persistent failure → sanitized answer, drift logged.
   - Budget exceeded (AnthropicClient raises BudgetExceededError) → propagates.
   - Language filter: French question → only French chunks retrieved.
   - k parameter: k=4 → search called with k=4.
   - case_id is correctly logged when provided.

6. Tests in `test_qa_service_e2e.py` (≥ 5) using the **real** corpus from Prompt 5 and a **mocked** Anthropic transport:
   - "How does cumulation work under AfCFTA?" returns a QAAnswer referencing Annex 2 chunks.
   - "Does my shea butter from Ghana qualify?" produces a refusal (assuming the mocked model emits the refusal template).
   - "What is the process for deposit of tariff schedules?" returns a QAAnswer with citations from the AfCFTA agreement.
   - Retrieval latency p95 < 500 ms for 20 sequential queries (use `time.perf_counter`).
   - The `retrieved_chunks` JSONB in `qa_query_log` round-trips losslessly.

7. **Strict architecture:** imports from `app.core`, `app.schemas`, `app.repositories`, `app.services.llm.anthropic_client`, `app.ingestion.qa.embedder`. No imports from `app.services.deterministic.*`. The boundary test from Prompt 3 asserts this.

When done, summarize:
- the QAService query algorithm in 5 bullets
- the refusal detection mechanism
- the citation validation retry policy
- the test counts and the latency result
```

**You run:**

```bash
pytest tests/unit/test_qa_service.py tests/unit/test_citation_validator.py -v
pytest tests/integration/test_qa_service_e2e.py -v
pytest tests/boundaries -v
mypy --strict app/services/llm/qa_service.py app/services/llm/citation_validator.py
git add -A
git commit -m "qa: service — retrieval, refusal, citation validation (handbook stage 4, prompt 6)"
git push
```

If retrieval p95 > 500 ms, profile the search query — the HNSW index should make this sub-100ms in isolation. Latency above the cap usually means either (a) a missing index, (b) embedding the query on CPU with a cold model (add a warm-up call at service init), or (c) N+1 on the citation-render path.

---

## Prompt 7 — Q&A API endpoints + manual `status_assertion` seeding + `StatusService` overlay extension

```
Read source_of_truth_docs/architecture.md §9.6 (Q&A endpoints — the wire contract).
Read source_of_truth_docs/data-strategy.md §6.5 (status corpus v0.1 commitment — manual seeding OK).
Read app/services/deterministic/status_service.py (Stage 3 Prompt 8 — the Stage-3 stub that defaulted to 'agreed').
Read app/api/v1/ (Stage 3 Prompts 15, 20, 21, 26, 27 — the established route pattern).

Wire the Q&A service behind API endpoints. Manually seed the ≥ 50 high-importance status_assertion rows for the pilot corridors. Extend the Stage 3 StatusService overlay so it consults `status_assertion` where one exists, falling back to `rule_status` / `schedule_status` otherwise. This is the moment Stage 3's "default to 'agreed'" TODO resolves.

Work in these files:
- app/api/v1/qa.py (new)
- app/api/v1/__init__.py (edit — register the qa router)
- app/schemas/responses.py (edit if needed — reuse ApiResponse envelope)
- app/services/deterministic/status_service.py (edit — add status_assertion lookup)
- tests/unit/test_status_service_with_assertions.py (new — extends Stage 3 test file)
- tests/integration/test_qa_api.py (new)
- scripts/seed_status_assertions.py (new)
- tests/fixtures/status_assertions_seed.yaml (new — the curated 50+ assertions)

Requirements:
1. `qa.py`:
   - `POST /api/v1/qa/query` — body `{question: str, case_id: UUID | None, language: str = 'en', k: int = 8}`, returns `ApiResponse[QAAnswer]`. Auth: Bearer JWT.
   - `GET /api/v1/qa/chunks/{chunk_id}` — returns `ApiResponse[QAChunkWithSource]`. Used by the frontend citation drawer to fetch a chunk's full text + source metadata. Auth: Bearer JWT (authenticated read; chunk contents are not per-user so no ownership check needed — but rate-limited via the existing Stage 1 middleware).
   - `GET /api/v1/qa/sources` — returns `ApiResponse[list[SourceOut]]` filtered to the Q&A-indexed source group. Auth: Bearer JWT.
   - Non-streaming only in M6. Streaming on `POST /chat/turn` is M8's job.
   - Error mapping: `BudgetExceededError` → 503 with `error_code=LLM_BUDGET_EXCEEDED` and a `Retry-After` header of 3600.

2. **Extend `StatusService.overlay()`**:
   - Before defaulting to `rule_status='agreed'`:
     - Look up `StatusRepository.get_current(subject_type='psr_rule', subject_id=f'PSR:{rule_id_used}')`. If found and status in `{provisional, pending, transitional}` → apply it.
     - Look up `StatusRepository.get_current(subject_type='corridor', subject_id=f'CORRIDOR:{exporter}:{importer}:{hs6_code}')`. If found → populate a new `decision.corridor_status` field (add to `EligibilityDecision` schema? — NO, do not modify the frozen schema; pass corridor_status via `decision.metadata` JSONB instead. Check Stage 3 Prompt 1 — metadata may need to be added. If it isn't, extend via a side-channel field on the M8 card payload, not the EligibilityDecision itself).
   - **Critical** — per Stage 3 §8 frozen contracts, `EligibilityDecision` is frozen (17 fields). Do not add fields. The corridor_status is surfaced in the M8 card payload (Prompt 19 will add it to `EligibilityCardPayload`), not in `EligibilityDecision`. The overlay returns a *new* `EligibilityDecision` with updated `rule_status` and recomputed `confidence_class`, and a *new* output port `status_context: StatusContext | None` that the composition layer reads. If Stage 3's `overlay()` signature doesn't include this port, add a second method `overlay_with_context(decision, corridor) -> tuple[EligibilityDecision, StatusContext | None]` and leave the original in place. The original is used by the engine internals; the new one is used by the chat layer.

3. `seed_status_assertions.py`:
   - Reads `tests/fixtures/status_assertions_seed.yaml`.
   - For each entry, inserts a `status_assertion` row via `StatusRepository.insert`.
   - Idempotent: if an assertion with the same `(subject_type, subject_id, source_id, effective_from)` already exists, skip.
   - Exits non-zero on any insert failure.

4. `status_assertions_seed.yaml` contains ≥ 50 entries covering:
   - All 26 directional pilot corridor pairs across the 13 PRD corridors (NGA↔GHA, NGA↔CIV, NGA↔SEN, GHA↔CIV, GHA↔SEN, SEN↔CIV, KEN↔RWA, TZA↔RWA, UGA↔RWA, TZA↔KEN, TZA↔UGA, ZAF↔KEN, ZAF↔NGA) with `subject_type='corridor'`. Set `status='in_force'` for the ones verifiably operational (per tralac as of 2026-04-01) and `status='not_yet_in_force'` for ZAF pairs where the PSR schedule has not been deposited.
   - The motor-vehicle PSR (HS 87) family with `status='pending'` per Appendix IV context.
   - The 6-7 headings whose PSRs Stage 2's hand audit flagged as provisional.
   - Every entry cites a `source_id` from the tralac snapshot ingested in Stage 2 Prompt 22 or the AU Secretariat circular from the Q&A corpus. `evidence_text` carries the verbatim quote (≤ 200 chars) supporting the assertion.

5. Tests in `test_qa_api.py` (≥ 8):
   - POST /qa/query with a realistic question returns 200 with a cited answer.
   - POST /qa/query with an eligibility-style question returns 200 with `refused=True`.
   - POST /qa/query unauthenticated → 401.
   - GET /qa/chunks/{id} returns the chunk + source.
   - GET /qa/chunks/{fake-uuid} → 404.
   - GET /qa/sources returns only active Q&A sources.
   - Budget exceeded → 503 with `Retry-After` header.
   - POST /qa/query with a `case_id` the user does not own → 404 (IDOR protection, per Stage 3 §8 rule).

6. Tests in `test_status_service_with_assertions.py` (≥ 6):
   - With no assertion → `rule_status='agreed'` (backward compatible with Stage 3).
   - With a `provisional` assertion → `rule_status='provisional'`; `confidence_class='provisional'`.
   - With a superseded assertion (newer row exists) → overlay uses the newer status.
   - With an effective_to in the past → that assertion is ignored; falls back.
   - Corridor status `not_yet_in_force` → surfaced in StatusContext; original `EligibilityDecision.eligible` UNCHANGED (status is a warning layer, not a verdict layer).
   - Integration: POST /api/v1/cases/{id}/decisions for HS 110311 / ZAF→NGA surfaces `corridor_status='not_yet_in_force'` in the response (via the card-payload side channel added to the decisions endpoint). The verdict and pathway_used are unchanged from Stage 3.

When done, summarize:
- the three Q&A endpoints
- the StatusService overlay extension (what it looks up, what it defaults to)
- the seeded assertion count by subject_type
- that `EligibilityDecision` was NOT modified
```

**You run:**

```bash
# Run the status seeding
python -m scripts.seed_status_assertions
psql "$DATABASE_DIRECT_URL" -c "SELECT COUNT(*) FROM status_assertion WHERE superseded_by IS NULL;" | grep -E "[5-9][0-9]|[0-9]{3,}"
# Tests
pytest tests/integration/test_qa_api.py tests/unit/test_status_service_with_assertions.py -v
pytest tests/boundaries -v
# Live smoke
curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" -H "Content-Type: application/json" \
  "https://api.afcfta.live/api/v1/qa/query" \
  -d '{"question":"How does cumulation work under AfCFTA?"}' | jq '.data.citations | length'
curl -sf -X POST -H "Authorization: Bearer $DEV_JWT" -H "Content-Type: application/json" \
  "https://api.afcfta.live/api/v1/qa/query" \
  -d '{"question":"Does my shea butter qualify from Ghana to Nigeria?"}' | jq '.data.refused'
git add -A
git commit -m "qa: api + status seeding + status overlay extension (handbook stage 4, prompt 7)"
git push
```

The refusal smoke-test is the critical one — it proves the deterministic boundary holds at the product level, not just at the import level. A Q&A service that answered an eligibility question would be a PRD §10 violation.

---

## Prompt 8 — M6 exit gate: 20 golden questions, daily cost cap, retrieval p95

```
Read source_of_truth_docs/build-plan.md §3 M6 Exit criteria (all 5 bullets).
Read tests/integration/test_qa_service_e2e.py (Prompt 6).
Read tests/fixtures/ (established fixture location).

Run the M6 exit gate. The exit is gated on (a) ≥ 20 golden-question acceptance, (b) budget cap enforcement proven under load, (c) retrieval p95 below 500 ms.

Work in these files:
- tests/qa/golden_questions.yaml (new — 20 curated questions + acceptance rubric)
- tests/qa/test_golden_questions.py (new — runs the 20 questions and scores)
- scripts/qa_budget_smoke.py (new — deliberately triggers the daily cap)
- tests/performance/test_qa_retrieval_p95.py (new)
- docs/handbook.md (edit — append M6 exit section)

Requirements:
1. `golden_questions.yaml` — 20 entries, each with:
   - `question: str`
   - `expected_intent: 'narrative' | 'refusal'`
   - `expected_citations_min: int` (how many citations the answer must have)
   - `expected_citation_sources: list[str]` (at least one of these source IDs must appear)
   - `must_not_contain: list[str]` (e.g., for refusals: `'qualifies'`, `'does not qualify'`, `'preferential rate'`)
   - `must_contain: list[str]` (e.g., `'cumulation'` for a cumulation question)
   - `acceptance_rubric: str` (1-sentence human judgment guide)
   Distribution: 12 narrative Q&A (cumulation, wholly-obtained definition, ministerial decisions, Annex 2 scope, Appendix I definitions, operational certification, etc.), 5 refusals (product eligibility, specific tariff, specific evidence list, HS classification, customs-clearance procedure), 3 edge cases (non-English, impossibly specific, out-of-scope like shipping costs).

2. `test_golden_questions.py`:
   - For each entry, calls `QAService.query` against the real corpus with a deterministic mocked Anthropic transport (replay-recorded responses — use VCR-style cassettes, one per question, committed to `tests/qa/cassettes/`).
   - Asserts:
     - `answer.refused == (expected_intent == 'refusal')`
     - If not refused: `len(answer.citations) >= expected_citations_min` AND at least one cited source_id in `expected_citation_sources`.
     - If refused: `answer.answer_text` contains the refusal template (detected by `AFCFTA_LIVE_REFUSAL` → but the user-facing text has the token stripped, so check for the literal first line of the template).
     - `must_contain` and `must_not_contain` string checks.
   - Prints a per-question pass/fail table.
   - Fails the build on any miss.
   - Recording cassettes is a one-time job: the test author runs each question against the real API once, commits the cassette, and subsequent runs replay. This keeps CI cheap and deterministic.

3. `qa_budget_smoke.py`:
   - Sets `ANTHROPIC_DAILY_CAP_USD_CENTS=1` (1 cent) via monkeypatch.
   - Issues 2 real-ish queries against a mocked transport.
   - First query succeeds, bumping `llm_call_log` spend above 1 cent.
   - Second query raises `BudgetExceededError` → API returns 503.
   - Prints a pass/fail line.

4. `test_qa_retrieval_p95.py`:
   - Warms the embedder (one throwaway embed).
   - Runs 50 realistic questions through `QAService.query` with a no-op mocked transport (so we measure only retrieval + embedding, not LLM latency).
   - Asserts p95 < 500 ms.
   - Prints the p50, p95, p99 for the record.

5. Produce the M6 completion summary in `docs/handbook.md`:
   - `## Stage 4 — Milestone M6 — Complete` header with UTC timestamp.
   - Exit-criteria verification table:
     - [ ] `qa_chunk` contains ≥ 3,000 chunks across the indexed pilot corpus
     - [ ] `POST /api/v1/qa/query` with cumulation question returns ≥ 2 citations resolving to real chunks
     - [ ] Refusal test: "Does my shea butter qualify?" returns refusal-and-redirect
     - [ ] 20 curated test questions pass the rubric
     - [ ] Daily cost cap honored: forced overrun triggers 503
     - [ ] Retrieval latency p95 < 500 ms
   - The 20-question scorecard.
   - The measured p95.
   - The frozen contracts added by M6 (see below).
   - A "Deferred to M7" list.

Frozen contracts added by M6:
- `qa_chunk`, `qa_query_log`, `status_assertion`, `llm_call_log` schemas.
- The HNSW index on `qa_chunk.embedding`.
- `AnthropicClient.complete` and `.stream` signatures.
- `LLM_SERVICE` enum values (`router`, `qa`, `composer`).
- `QA_SYSTEM_PROMPT_V1` content and the `AFCFTA_LIVE_REFUSAL` token.
- `POST /api/v1/qa/query`, `GET /api/v1/qa/chunks/{id}`, `GET /api/v1/qa/sources` wire contracts.
- `BudgetExceededError` → HTTP 503 with `Retry-After` mapping.
- The extended `StatusService.overlay_with_context` surface.
- The seeded status_assertion corpus (updates allowed via normal supersession; this is data, not schema).

When done, summarize:
- 20-question pass/fail result
- p95 latency
- budget cap smoke result
- the handbook section appended
```

**You run:**

```bash
pytest tests/qa/test_golden_questions.py -v
python -m scripts.qa_budget_smoke
pytest tests/performance/test_qa_retrieval_p95.py -v
pytest tests/boundaries -v
git add -A
git commit -m "qa: m6 exit — golden questions, budget cap, retrieval p95 (handbook stage 4, prompt 8)"
git push
```

If any golden question fails, do not lower the rubric. Either fix the corpus (re-ingest with better chunking), fix the prompt (with a versioning bump), or deliberately reclassify the question as out-of-scope in the rubric — do not silently accept a degraded answer.

M6 is complete. The Q&A service is live, cited, refusing, and cheap. Move to M7 — the router.

---
## Prompt 9 — Router schemas: `RoutedTurn`, `ExtractedFact`, `ServiceCall`, intent enum

```
Read source_of_truth_docs/architecture.md §8.2 (RoutedTurn shape), §8.3 (intent taxonomy — 11 intents), §8.4 (12 extractable fact keys), §8.5 (dispatch logic signature).
Read app/core/fact_keys.py (Stage 2 Prompt 1 — FACT_KEYS registry frozen).
Read app/core/countries.py (Stage 2 Prompt 1 + 21 — V01_COUNTRIES, pilot set).

Add the router-facing Pydantic schemas and the intent enum. Schemas only in this prompt — no LLM calls, no dispatch logic. Prompts 10 and 12 fill those in.

Work in these files:
- app/schemas/router.py (new)
- app/core/intents.py (new — the Intent enum lives in core, not schemas, so services can import it without pulling Pydantic in)
- tests/unit/test_router_schemas.py (new)

Requirements:
1. `app/core/intents.py`:
   - `class Intent(str, Enum)` with exactly 11 members matching Architecture §8.3 verbatim:
     - `ELIGIBILITY_QUERY = 'eligibility_query'`
     - `TARIFF_QUERY = 'tariff_query'`
     - `EVIDENCE_QUERY = 'evidence_query'`
     - `PATHWAY_QUERY = 'pathway_query'`
     - `CONSTRAINTS_QUERY = 'constraints_query'`
     - `LEGAL_QA = 'legal_qa'`
     - `FACT_PROVISION = 'fact_provision'`
     - `CASE_MANAGEMENT = 'case_management'`
     - `CLASSIFICATION_HELP = 'classification_help'`
     - `META = 'meta'`
     - `AMBIGUOUS = 'ambiguous'`
   - The enum is frozen from this prompt onward per Stage 4 §3 rule 3 and per PRD §10. A change to this enum requires re-running M7 verification end-to-end.

2. `schemas/router.py`:
   - `class ExtractedFact(BaseModel, frozen=True)`:
     - `fact_key: str` — must be in `FACT_KEYS`; validation via Pydantic validator.
     - `raw_text: str` — the substring from the user's message that produced this fact.
     - `normalized_value: Any` — the typed, normalized value (e.g., `"GHA"` for "Ghana"; `151590` for "HS 151590").
     - `confidence: float` in `[0.0, 1.0]`.
     - `trust_level: Literal['low','medium','high'] = 'medium'` — default `medium` per Architecture §8.4 ("provenance = extracted_from_chat").
   - `class ServiceCall(BaseModel, frozen=True)`:
     - `service: Literal['EligibilityService','TariffResolutionService','EvidenceService','RuleResolutionService','StatusService','QAService','FactNormalizationService','CasesService','Composer']`
     - `method: str` — the method name to call. Free-text; Prompt 12 validates that `(service, method)` pairs are in an allow-list.
     - `args: dict[str, Any] = {}` — inputs beyond the defaults pulled from the case context.
   - `class RoutedTurn(BaseModel, frozen=True)`:
     - `intent: Intent`
     - `confidence: float`
     - `extracted_facts: list[ExtractedFact]`
     - `dispatch_plan: list[ServiceCall]`
     - `composition_strategy: Literal['render_card','stream_narrative','acknowledge','static_help','ask_clarifying_question','polite_refusal']`
     - `clarifying_question: str | None` — only populated when `intent == AMBIGUOUS` or when `composition_strategy == 'ask_clarifying_question'`.
     - `raw_router_output: str | None` — the LLM's raw response text (for audit and debugging); not rendered to users.
     - `model_used: str` — the model name (e.g., `claude-haiku-4-5-20251001`), so a prompt/model change is traceable in `case_messages`.
     - `latency_ms: int`
   - Pydantic validators:
     - `extracted_facts` items: `fact_key in FACT_KEYS`; type of `normalized_value` matches the registry's declared `value_type` for that key.
     - `confidence` in `[0, 1]`.
     - If `intent == AMBIGUOUS`: `clarifying_question is not None`.
     - If `composition_strategy == 'ask_clarifying_question'`: `clarifying_question is not None`.

3. `test_router_schemas.py` (≥ 14 tests):
   - Happy path: construct a RoutedTurn with `intent=ELIGIBILITY_QUERY`, two extracted facts, a two-step dispatch plan — passes.
   - Construct with `intent=AMBIGUOUS` and no `clarifying_question` → raises ValidationError.
   - Construct with an `ExtractedFact` whose `fact_key` is not in FACT_KEYS → raises.
   - Construct with an `ExtractedFact` whose `normalized_value` type doesn't match the registry → raises.
   - Construct with `confidence=1.5` → raises.
   - Construct with a `ServiceCall` whose `service` is not in the literal → raises.
   - `frozen=True` is enforced: attempting to mutate a RoutedTurn raises.
   - Round-trip serialization: `RoutedTurn.model_dump_json()` → `RoutedTurn.model_validate_json(...)` → equal.
   - Enum values are exactly the 11 strings (no drift).
   - The schema does not import from `app.services.*`.

When done, summarize:
- the Intent enum members
- the three schemas and their field lists
- the key validators
```

**You run:**

```bash
pytest tests/unit/test_router_schemas.py -v
mypy --strict app/schemas/router.py app/core/intents.py
git add -A
git commit -m "router: schemas + intent enum (handbook stage 4, prompt 9)"
git push
```

Confirm `mypy --strict` is clean. The `Intent` enum is now frozen. Every subsequent M7 prompt depends on this contract.

---

## Prompt 10 — `RouterService.classify()` — Claude Haiku intent + fact extraction

```
Read source_of_truth_docs/architecture.md §8.1 (router inputs), §8.2 (outputs), §8.3 (intent taxonomy), §8.4 (fact extraction surface), §8.5 (dispatch — defer to Prompt 12).
Read source_of_truth_docs/prd.md §6.3 (router role — classification and extraction only; never answers).
Read app/services/llm/anthropic_client.py (Prompt 3 — Haiku for router).
Read app/core/fact_keys.py (every key the router may extract).
Read app/schemas/router.py (Prompt 9 — the return shape).

Implement the LLM-driven classification. The router is the second LLM service in the codebase. Like QAService, it never produces an answer. Its one job is to map a natural-language message + case context to a `RoutedTurn`.

Work in these files:
- app/services/llm/router_service.py (new)
- app/services/llm/router_prompts.py (new)
- app/services/llm/router_parser.py (new — parses the LLM's JSON output into a RoutedTurn)
- tests/unit/test_router_service.py (new)
- tests/unit/test_router_parser.py (new)

Requirements:
1. `router_prompts.py`:
   - `ROUTER_SYSTEM_PROMPT_V1` constant. Content (write in full):
     - Role: "You are the intent classifier and fact extractor for the AfCFTA trade assistant. You classify user messages into one of 11 intents and extract any trade facts you can identify. You DO NOT answer questions. You DO NOT give verdicts. You return JSON only."
     - Intent catalogue: list the 11 intents verbatim from `Intent` enum, each with a 1-sentence definition and 2 example phrasings. These mirror Architecture §8.3.
     - Fact catalogue: list the 12 fact keys from FACT_KEYS + the registry's `value_type`, with a 1-line detection heuristic. Keys: `hs6_id`, `hs6_candidate_description`, `exporter_country`, `importer_country`, `ex_works_value`, `currency`, `transport_mode`, `wholly_obtained`, `tariff_heading_change`, `value_added_percent`, `processing_steps`, `year` (v0.1 full set — verify against fact_keys.py; if the registry adds keys beyond these 12, include them here verbatim but do not invent any that aren't in the registry).
     - Rules:
       - "If the user provides a country name like 'Ghana' without context, infer whether it is the exporter (if mentioned after 'from') or importer (if after 'to'). If genuinely ambiguous, do not extract the fact."
       - "If the user provides an HS code as 4 digits, expand it to the 6-digit candidate only if the case context names a specific subheading; otherwise extract `hs6_candidate_description` as the raw text and let the downstream service decide."
       - "If the user provides a dollar value, extract `ex_works_value` and `currency='USD'`. If the currency is explicit (€, EUR, ₦, NGN), use that."
       - "For intents that require a subject (eligibility, tariff, evidence, pathway, constraints), if the message has a subject → use that intent. If the message is just a fact ('it's shea butter'), use `fact_provision`."
       - "Classification help ('what's the HS code for X?') → `classification_help`. We do not do HS lookup in v0.1."
       - "If the message is a greeting, a thank-you, or smalltalk with no trade content → `meta`."
       - "If the message is unclear, use `ambiguous` and produce a clarifying question that asks for the one most-missing fact."
     - Output format: strict JSON with keys `intent`, `confidence`, `extracted_facts` (list of `{fact_key, raw_text, normalized_value, confidence}`), `clarifying_question` (nullable). No preamble, no markdown, no trailing text.
   - `ROUTER_SYSTEM_PROMPT_VERSION = 'v1'` constant.

2. `router_parser.py`:
   - `def parse_router_output(raw: str) -> RouterLLMOutput` — strict JSON parsing.
     - Strips any leading/trailing whitespace and common markdown wrappers (` ```json `, ` ``` `).
     - Raises `RouterParseError` on malformed JSON with the raw text attached for debugging.
     - Validates each `fact_key` against `FACT_KEYS`; drops unknown keys silently (but logs a warning) — do not blow up a turn over an LLM fabricating a key.
     - Validates `intent` against the Intent enum; raises on unknown.
   - `class RouterLLMOutput(BaseModel)`: intermediate shape before dispatch planning is added.

3. `router_service.py`:
   - `class RouterService`:
     - Constructor takes `anthropic_client: AnthropicClient`, `session_factory`, and `dispatch_planner: DispatchPlanner` (injected; Prompt 12 implements).
     - `async def classify(self, *, message: str, user_id: UUID, case_id: UUID | None, case_context: CaseContext | None = None) -> RoutedTurn`
     - Steps:
       1. Build the user message: templated as `f"Case context:\n{case_context_summary}\n\nUser message:\n{message}"` where `case_context_summary` compresses the case's current fact set to `hs6_id=110311; exporter=GHA; importer=NGA; year=2026` one-liner format. Empty context → literal `(new case)`.
       2. Call `anthropic_client.complete(model='claude-haiku-4-5-20251001', system=ROUTER_SYSTEM_PROMPT_V1, messages=[{'role':'user','content':message_block}], max_tokens=512, user_id=user_id, case_id=case_id, service='router')`.
       3. Parse via `parse_router_output`. On `RouterParseError` → return `RoutedTurn(intent=AMBIGUOUS, confidence=0.0, clarifying_question='I didn't quite follow that. Could you tell me what product and corridor you're asking about?', composition_strategy='ask_clarifying_question', raw_router_output=..., model_used=..., latency_ms=...)` and log a warning.
       4. For each `ExtractedFact`, cross-validate:
          - `exporter_country`/`importer_country` against `V01_COUNTRIES`. If not in the pilot set → drop the fact, add a note to `raw_router_output`.
          - `hs6_id` against `HSRepository.get_by_code` if a repository is injected; otherwise defer to downstream `FactNormalizationService`.
       5. Call `dispatch_planner.plan(intent, extracted_facts, case_context)` to produce the `dispatch_plan` and `composition_strategy`.
       6. Return the assembled `RoutedTurn`.
   - Retries: if the Anthropic call raises `LLMAPIError` (transient), one retry with exponential backoff. Persistent failure → raise — the router is the first LLM-touching step in a chat turn; M8 handles the fallback.
   - Latency target: p95 < 1.5 s. The Haiku call typically lands in 400-800 ms.

4. `test_router_service.py` (≥ 12) using a mocked `AnthropicClient`:
   - Happy path: "does my shea butter from Ghana qualify for Nigeria?" → intent=ELIGIBILITY_QUERY, 3 extracted facts.
   - Greeting: "hello" → intent=META, no facts.
   - Ambiguous: "what about for that one?" → intent=AMBIGUOUS with clarifying_question populated.
   - Bad JSON from model → returns AMBIGUOUS with the recovery clarifying question.
   - Unknown fact_key in LLM output → silently dropped, other facts preserved.
   - Exporter country "Narnia" → fact dropped.
   - HS code "99" → kept as hs6_candidate_description, not hs6_id (too short for hs6_id).
   - Budget exceeded propagates.
   - Transient API error → one retry, then succeeds.
   - Persistent API error → raises after retry.
   - `case_context` is rendered into the system prompt correctly.
   - Latency is captured in `RoutedTurn.latency_ms`.
   - `model_used` is `'claude-haiku-4-5-20251001'` (verify the literal).
   - `raw_router_output` is preserved for audit.

5. `test_router_parser.py` (≥ 10):
   - Parse clean JSON → success.
   - Parse JSON wrapped in ` ```json ` ... ` ``` ` → success.
   - Parse with trailing commentary → raises.
   - Parse with invalid intent → raises.
   - Parse with unknown fact_key → kept but the caller drops it (parser itself does not drop).
   - Parse with `confidence` outside [0,1] → clamped to range (conservative).
   - Parse with missing `extracted_facts` → treated as empty list.
   - Parse with null `clarifying_question` → None.

6. **Strict architecture:** imports from `app.core`, `app.schemas`, `app.services.llm.anthropic_client`. No imports from `app.services.deterministic.*`. The boundary test enforces this.

When done, summarize:
- the classify algorithm in 6 steps
- the retry policy
- what happens on parse failure
- the test count
```

**You run:**

```bash
pytest tests/unit/test_router_service.py tests/unit/test_router_parser.py -v
pytest tests/boundaries -v
mypy --strict app/services/llm/router_service.py app/services/llm/router_parser.py
git add -A
git commit -m "router: service + parser + system prompt v1 (handbook stage 4, prompt 10)"
git push
```

If the parse-failure recovery path is ever triggered in prod, it shows up as `intent=AMBIGUOUS` with a `raw_router_output` that contains malformed JSON. M12 observability will surface this; for M7 we accept the recovery path exists and move on.

---

## Prompt 11 — `router_fallback.py` — regex-based classifier for LLM-outage resilience

```
Read source_of_truth_docs/build-plan.md §3 M7 In scope ("fallback rule-based classifier … used when Claude API is unavailable or returns low confidence").
Read app/services/llm/router_service.py (Prompt 10).
Read app/core/intents.py (Prompt 9).

Implement the deterministic fallback classifier. This is a pure-Python regex pipeline that covers the top ~70% of common phrasings. It runs (a) when the Anthropic API is down, (b) when `LLM_ENABLED=False`, or (c) as a sanity check against the LLM (M12 wires this up).

Work in these files:
- app/services/llm/router_fallback.py (new)
- tests/unit/test_router_fallback.py (new)

Requirements:
1. `router_fallback.py`:
   - `class RouterFallback`:
     - `def classify(self, message: str, case_context: CaseContext | None = None) -> RoutedTurn | None`
     - Returns `None` if no pattern matches with sufficient confidence (caller falls back to an AMBIGUOUS response).
   - Pattern tables (ordered; first match wins):
     - ELIGIBILITY_QUERY: `\b(does|can|will)\b.*\b(qualif|preference|duty[- ]free|preferential)\b`, `\bis .* eligible\b`, `\bAfCFTA\b.*\b(qualify|preference)\b`.
     - TARIFF_QUERY: `\bwhat\'?s? the (tariff|rate|duty)\b`, `\bhow much (duty|tariff)\b`, `\bimport duty\b`.
     - EVIDENCE_QUERY: `\bwhat (documents|papers|proof|evidence)\b`, `\bcertificate of origin\b.*\brequired\b`.
     - PATHWAY_QUERY: `\bhow (can|do) i qualify\b`, `\bwhat\'?s? the rule\b`, `\b(rule|requirement) for\b`.
     - CONSTRAINTS_QUERY: `\b(restrict|constraint|pending|provisional|not yet)\b`, `\bis this rule final\b`.
     - LEGAL_QA: `\bwhat does (article|annex|appendix)\b`, `\bexplain (cumulation|wholly obtained|CTH)\b`, `\bhow does .* work\b`.
     - FACT_PROVISION: `^(it'?s|it is|the product is|we use|we export|we ship|from|to)\b` AND the message is under 15 words.
     - CASE_MANAGEMENT: `\b(new|open|rename|show|list|delete) (case|thread)\b`.
     - CLASSIFICATION_HELP: `\bwhat'?s? the hs code\b`, `\bhs code for\b`, `\bclassify .* as\b`.
     - META: `^(hi|hello|hey|thanks|thank you|help|what can you do)\b`.
   - Fact extraction (regex):
     - HS code: `\b(\d{6})\b` → `hs6_id`. `\b(\d{4})\b` → `hs6_candidate_description` (kept as raw text).
     - Country: match against a country-name + ISO-code table built from `V01_COUNTRIES` (plus common aliases: "Ivory Coast" → CIV, "Cape Verde" → CPV where applicable, etc.). Position-based: first match → `exporter_country` if preceded by "from"; second → `importer_country` if preceded by "to". Otherwise ambiguous; drop.
     - Currency value: `\$([\d,]+)` or `([\d,]+)\s*(USD|EUR|NGN|GHS|...)` → `ex_works_value` + `currency`.
     - Year: `\b(20\d{2})\b` → `year`.
   - Confidence: 0.75 default when a pattern hits. Lower if multiple intents match; raise when a pattern is very specific (e.g., the verbatim "does X qualify for AfCFTA" is 0.90).
   - Empty `dispatch_plan` in fallback mode — the M8 orchestrator runs the dispatch planner separately; the fallback just fills intent + facts + confidence.

2. Tests in `test_router_fallback.py` (≥ 40):
   - For each of the 11 intents, at least 3 positive phrasings hit.
   - For each of the 11 intents, at least 1 negative phrasing does NOT hit (falls through to the next pattern).
   - HS code extraction: "110311", "HS 110311", "hs code 110311" all extract.
   - Country extraction: "from Ghana to Nigeria" → exporter=GHA, importer=NGA.
   - Country extraction: "Ghana and Nigeria" (no from/to) → both dropped (ambiguous).
   - Currency extraction: "$50,000" → 50000 USD; "₦10m" → do not attempt abbreviation parsing, drop.
   - Year extraction: "for 2026" → year=2026.
   - Unicode and case-insensitivity: "DOES IT QUALIFY?" → ELIGIBILITY_QUERY.
   - Low-confidence multi-match: "what's the rule and the tariff" → returns lowest-confidence match (returns None if below 0.6 threshold).
   - Empty message → None.
   - Message with only punctuation → None.
   - Fallback does not call any LLM, network, or DB — confirmed by calling `classify` with no session and asserting no attribute errors.

3. **Strict architecture:** imports only from `app.core`. Pure deterministic code. The boundary test will flag any accidental imports.

When done, summarize:
- the 11 intent patterns and their approximate coverage
- the fact extraction coverage
- the default confidence and thresholds
- the test count
```

**You run:**

```bash
pytest tests/unit/test_router_fallback.py -v
pytest tests/boundaries -v
mypy --strict app/services/llm/router_fallback.py
git add -A
git commit -m "router: regex fallback classifier (handbook stage 4, prompt 11)"
git push
```

The fallback is a safety net, not a primary path. Expect it to be exercised < 1% of the time in production. The M12 observability pass will surface its trigger rate.

---

## Prompt 12 — Dispatch logic: `dispatch_for(intent, case)` per Architecture §8.5

```
Read source_of_truth_docs/architecture.md §8.5 (dispatch logic — the Python pseudocode is authoritative for the signature).
Read app/schemas/router.py (Prompt 9 — ServiceCall literal).
Read app/schemas/eligibility.py (Stage 3 Prompt 1 — the minimum facts needed for a verdict).
Read app/core/fact_keys.py (what constitutes a "minimum fact set" for eligibility is not hardcoded here but computed per rule type; for v0.1, the minimum = hs6_id + exporter + importer + year).

Implement the dispatch planner. Given an intent and the case's current fact set, decide which services the chat orchestrator should call, in what order. This is pure deterministic Python — no LLM involvement.

Work in these files:
- app/services/llm/dispatch_planner.py (new — lives in llm/ tree because it is only consumed by the router/chat layer; the function itself is deterministic)
- app/core/case_context.py (new — CaseContext shape used as input to dispatch + router prompt)
- tests/unit/test_dispatch_planner.py (new)
- tests/unit/test_case_context.py (new)

Requirements:
1. `case_context.py`:
   - `class CaseContext(BaseModel, frozen=True)`:
     - `case_id: UUID | None`
     - `fact_set: dict[str, Any]` — the active, non-superseded facts, keyed by fact_key.
     - `last_decision_id: UUID | None` — most recent persisted decision on the case, if any.
     - `recent_intents: list[Intent]` — last 5 routed intents (used for FOLLOW-UP detection, per conversation-design.md §2).
     - `user_language: Literal['en','fr'] = 'en'`
   - Helpers (pure methods):
     - `def has_corridor_and_hs6(self) -> bool` — True iff `exporter_country`, `importer_country`, `hs6_id` all present.
     - `def has_minimum_facts_for_eligibility(self) -> bool` — True iff the above plus `year`.
     - `def has_minimum_facts_for_tariff(self) -> bool` — same predicate as `has_corridor_and_hs6()` plus `year`.
     - `def missing_facts_for_eligibility(self) -> list[str]` — returns the missing keys for a diagnostic.

2. `dispatch_planner.py`:
   - `class DispatchPlanner`:
     - `def plan(self, intent: Intent, extracted_facts: list[ExtractedFact], case_context: CaseContext | None) -> tuple[list[ServiceCall], CompositionStrategy]`
     - Match statement on intent per Architecture §8.5. Verbatim mapping:
       - `ELIGIBILITY_QUERY` or `PATHWAY_QUERY`:
         - If not `has_minimum_facts_for_eligibility` (counting newly extracted facts against the current case_context): → `[ServiceCall('FactNormalizationService','normalize',...), ServiceCall('Composer','ask_for_facts',{'missing':missing_keys})]`, strategy `'ask_clarifying_question'`.
         - Else: `[ServiceCall('EligibilityService','evaluate',{...}), ServiceCall('Composer','render_eligibility_card',{})]`, strategy `'render_card'`.
       - `TARIFF_QUERY`:
         - If not `has_minimum_facts_for_tariff`: ask for corridor + hs6.
         - Else: `[ServiceCall('TariffResolutionService','resolve',...), ServiceCall('Composer','render_tariff_card',{})]`, strategy `'render_card'`.
       - `EVIDENCE_QUERY`:
         - Requires rule_type. If the case has a last_decision_id with a known rule_type, use that. Else: ask for corridor + hs6 so the engine resolves the rule.
         - Dispatch: `[ServiceCall('EvidenceService','requirements_for',{rule_type, corridor}), ServiceCall('Composer','render_checklist',{})]`.
       - `CONSTRAINTS_QUERY`:
         - `[ServiceCall('StatusService','current_status',{...}), ServiceCall('Composer','render_status_card',{})]`, strategy `'render_card'`.
       - `LEGAL_QA`:
         - `[ServiceCall('QAService','query',{question: the_original_message}), ServiceCall('Composer','render_cited_narrative',{})]`, strategy `'stream_narrative'`.
       - `FACT_PROVISION`:
         - `[ServiceCall('FactNormalizationService','ingest',{facts: extracted_facts}), ServiceCall('Composer','acknowledge_facts',{})]`, strategy `'acknowledge'`.
         - If the new facts now complete the minimum set for eligibility AND the most recent user intent was ELIGIBILITY_QUERY → auto-append the eligibility dispatch. This is the "it's shea butter" → engine runs automatically UX per PRD §6.5.
       - `CASE_MANAGEMENT`:
         - Parse sub-intent: create / list / rename / delete. Dispatch to `CasesService` with the parsed action. Strategy `'acknowledge'`.
       - `CLASSIFICATION_HELP`:
         - No service call. Strategy `'polite_refusal'`. Composer emits a static redirect per conversation-design.md §6.2.
       - `META`:
         - No service call. Strategy `'static_help'`. Composer emits a static welcome or help response per conversation-design.md §3.1.
       - `AMBIGUOUS`:
         - No service call. Strategy `'ask_clarifying_question'`.
   - The planner is a pure function. Same inputs → same outputs. Tests enforce this.

3. **ServiceCall allow-list:** at module load, `dispatch_planner.py` asserts the `(service, method)` pairs it emits are in a frozen allow-list:
   - `('EligibilityService','evaluate')`
   - `('TariffResolutionService','resolve')`
   - `('EvidenceService','requirements_for')`
   - `('RuleResolutionService','resolve')`
   - `('StatusService','current_status')`
   - `('QAService','query')`
   - `('FactNormalizationService','ingest')`
   - `('FactNormalizationService','normalize')`
   - `('FactNormalizationService','list_missing')`
   - `('CasesService','create')`, `('CasesService','list')`, `('CasesService','rename')`, `('CasesService','delete')`
   - `('Composer','*')` (composer strategies are validated by the strategy literal, not the method name)
   Any other pair raises at planner-init time. This is how we prevent a prompt change from silently adding a new dispatch target.

4. Tests in `test_dispatch_planner.py` (≥ 25):
   - Each of the 11 intents has at least 2 test cases (with-facts, without-facts).
   - `FACT_PROVISION` auto-chains to `EligibilityService` when facts complete the set AND prior intent was ELIGIBILITY_QUERY.
   - `FACT_PROVISION` does NOT auto-chain when prior intent was TARIFF_QUERY (narrower auto-chain; only eligibility gets the re-run).
   - `EVIDENCE_QUERY` with no prior decision and no corridor → asks for corridor.
   - `EVIDENCE_QUERY` with a prior decision → uses that decision's rule_type without re-running eligibility.
   - `AMBIGUOUS` produces no service calls.
   - `CLASSIFICATION_HELP` produces only `polite_refusal`.
   - Planner is a pure function: 1000 repeated calls with the same input produce identical ServiceCall lists (deterministic ordering, no clock, no UUIDs generated here).
   - Attempting to emit a ServiceCall outside the allow-list raises.

5. Tests in `test_case_context.py` (≥ 8):
   - `has_corridor_and_hs6` true / false.
   - `has_minimum_facts_for_eligibility` true / false / partial.
   - `missing_facts_for_eligibility` returns correct keys.
   - Frozen: mutation raises.

When done, summarize:
- the dispatch table mapping intent → (services, strategy)
- the FACT_PROVISION auto-chain rule
- the allow-list contents
```

**You run:**

```bash
pytest tests/unit/test_dispatch_planner.py tests/unit/test_case_context.py -v
pytest tests/boundaries -v
mypy --strict app/services/llm/dispatch_planner.py app/core/case_context.py
git add -A
git commit -m "router: dispatch planner + case context (handbook stage 4, prompt 12)"
git push
```

Now `RouterService.classify()` from Prompt 10 can inject this planner; edit the service to accept `DispatchPlanner` in its constructor and call `plan()` at step 5 of the classify algorithm. Run `pytest tests/unit/test_router_service.py -v` to confirm nothing broke.

---

## Prompt 13 — Router golden turn set: ≥ 60 turns, 11 intents, precision and recall gates

```
Read source_of_truth_docs/build-plan.md §3 M7 In scope ("build a router test set … ≥ 60 turns covering all 11 intents").
Read app/core/intents.py (Prompt 9).
Read app/services/llm/router_service.py (Prompt 10).
Read tests/qa/golden_questions.yaml (Prompt 8 — the curated-fixture pattern).

Build the router's golden turn set. This is the test set against which classification accuracy ≥ 95%, fact-extraction precision ≥ 90%, and recall ≥ 80% are measured. Any M7 prompt change (system prompt revision, model swap, grammar change) is gated on re-running this set.

Work in these files:
- tests/router/golden_turns.yaml (new)
- tests/router/test_golden_turns.py (new)
- tests/router/cassettes/ (directory, new — VCR-style recordings of the Haiku responses for each turn)
- scripts/record_router_cassettes.py (new — one-time helper to record cassettes against the real API)
- scripts/run_router_scorecard.py (new — prints per-intent precision/recall/F1 table)

Requirements:
1. `golden_turns.yaml` — ≥ 60 entries. Distribution (enforce in a test):
   - ELIGIBILITY_QUERY: ≥ 10 turns
   - TARIFF_QUERY: ≥ 6 turns
   - EVIDENCE_QUERY: ≥ 5 turns
   - PATHWAY_QUERY: ≥ 5 turns
   - CONSTRAINTS_QUERY: ≥ 4 turns
   - LEGAL_QA: ≥ 6 turns
   - FACT_PROVISION: ≥ 8 turns (this is the high-frequency intent per conversation-design.md example flows)
   - CASE_MANAGEMENT: ≥ 4 turns
   - CLASSIFICATION_HELP: ≥ 3 turns
   - META: ≥ 3 turns
   - AMBIGUOUS: ≥ 6 turns
   Total: 60+. Include 2-3 multilingual turns (French phrasings) even though v0.1 UI is English — the router prompt should handle cross-language input and we want the test to catch regressions if it doesn't.
   Each entry:
   ```yaml
   - id: r001
     turn: "does my shea butter from Ghana qualify for Nigeria?"
     case_context: null   # or { fact_set: {...}, recent_intents: [...] }
     expected_intent: eligibility_query
     expected_facts:
       - fact_key: hs6_candidate_description
         normalized_value: "shea butter"
       - fact_key: exporter_country
         normalized_value: "GHA"
       - fact_key: importer_country
         normalized_value: "NGA"
     must_not_extract: []   # facts the router should NOT invent (e.g., year unless present)
     notes: "Typical first-turn eligibility query with HS-by-description."
   ```

2. `test_golden_turns.py`:
   - Parametrizes over every entry.
   - Replays the cassette for that turn to get the Haiku response (no real API call in CI).
   - Calls `RouterService.classify(message=turn, case_context=...)`.
   - Asserts `routed.intent == expected_intent`.
   - For each `expected_facts` entry: asserts the fact was extracted with matching `normalized_value` (string compare after lowercase for country codes).
   - For each `must_not_extract` entry: asserts the fact is NOT in `routed.extracted_facts`.

3. `run_router_scorecard.py`:
   - Runs the full set through `RouterService.classify` (with cassettes).
   - Computes:
     - Overall classification accuracy = correct_intents / total.
     - Per-intent precision and recall.
     - Fact-extraction precision = extracted_facts that match expected / total extracted.
     - Fact-extraction recall = expected_facts that were extracted / total expected.
   - Prints a table:
     ```
     Intent                Accuracy  Precision  Recall  F1
     -------------------   --------  ---------  ------  ----
     eligibility_query     10/10     1.00       1.00    1.00
     tariff_query          6/6       1.00       1.00    1.00
     ...
     TOTAL                 60/62     0.97       0.95    0.96
     ```
   - Exits 0 if all gates pass, non-zero otherwise:
     - Classification accuracy ≥ 0.95
     - Fact extraction precision ≥ 0.90
     - Fact extraction recall ≥ 0.80

4. `record_router_cassettes.py`:
   - One-time helper. Reads `golden_turns.yaml`. For each turn, calls the real Haiku API and writes the response to `tests/router/cassettes/{id}.json`.
   - Use sparingly — re-recording is expensive ($0.005-0.01 per turn × 60 = ~$0.50 per full rebuild).
   - Adds a header field `recorded_at` and the system prompt version. If the prompt version changes, the cassettes must be re-recorded — the test checks this and fails with a clear error if stale cassettes are used.

5. Test for the test (`test_golden_turns_meta.py`):
   - Asserts every intent has the required minimum count.
   - Asserts every entry's `expected_intent` is a valid Intent.
   - Asserts every `expected_facts.fact_key` is in FACT_KEYS.
   - Asserts no two entries have the same `id`.

When done, summarize:
- the per-intent distribution
- the cassette count
- the initial scorecard (run it as part of this prompt)
- any fallout (turns the prompt currently misses; these are either accepted drift or inputs to a prompt-v2 backlog entry)
```

**You run:**

```bash
# First: record cassettes against the real API (only if ROUTER_PROMPT_VERSION=v1 cassettes don't already exist)
python -m scripts.record_router_cassettes --if-missing
# Run the scorecard
python -m scripts.run_router_scorecard
# Unit tests
pytest tests/router/test_golden_turns.py tests/router/test_golden_turns_meta.py -v
git add -A
git commit -m "router: golden turn set + cassettes + scorecard (handbook stage 4, prompt 13)"
git push
```

If any gate misses the threshold, the correct remediation is almost never to lower the threshold. Options in order of preference: (a) fix a parser bug if one is masking correct classification; (b) improve the system prompt with more explicit examples targeting the missed pattern; (c) declare the failing turns as "next-iteration" and accept a principled drop in coverage; (d) re-record cassettes after fixing (a) or (b).

---

## Prompt 14 — M7 exit gate: classification ≥ 95%, extraction ≥ 90%/80%, latency p95 < 1.5s

```
Read source_of_truth_docs/build-plan.md §3 M7 Exit criteria (all 6 bullets).
Read scripts/run_router_scorecard.py (Prompt 13).

Run the M7 exit gate.

Work in these files:
- tests/performance/test_router_latency_p95.py (new)
- docs/handbook.md (edit — append M7 exit section)

Requirements:
1. `test_router_latency_p95.py`:
   - Runs 50 `RouterService.classify` calls against cassettes (cassettes produce near-instant responses; we measure parsing, dispatch planning, validation overhead — the "non-LLM" part of router latency).
   - Separately, runs 10 calls against a mocked AnthropicClient with a 600ms delay injected (realistic Haiku p50).
   - Asserts:
     - Non-LLM overhead p95 < 50 ms.
     - Total (with simulated LLM) p95 < 1.5 s per the build-plan.
   - Prints p50, p95, p99 for the record.

2. Produce the M7 completion summary in `docs/handbook.md`:
   - `## Stage 4 — Milestone M7 — Complete` header with UTC timestamp.
   - Exit-criteria verification table:
     - [ ] Router classifies all 60 test turns with ≥ 95% accuracy → {actual}%
     - [ ] Fact extraction precision ≥ 90% → {actual}%
     - [ ] Fact extraction recall ≥ 80% → {actual}%
     - [ ] Fallback classifier covers ≥ 70% of common phrasings → {actual}%
     - [ ] Router latency p95 < 1.5 s → {actual} ms
     - [ ] Refusal: "what's the HS code for shea butter?" → classification_help → polite refusal
   - The frozen contracts added by M7 (see below).
   - A "Deferred to M8" list.

Frozen contracts added by M7:
- `Intent` enum (11 members).
- `ExtractedFact`, `ServiceCall`, `RoutedTurn` schemas.
- `ROUTER_SYSTEM_PROMPT_V1` content and version string.
- The ServiceCall allow-list in `dispatch_planner.py`.
- `RouterService.classify` method signature.
- `CaseContext` schema.
- `golden_turns.yaml` schema and the 60+ entries (Stage 5 may add but not modify these).

When done, summarize:
- each exit-criterion actual value
- the gate pass/fail
- the frozen contracts
```

**You run:**

```bash
pytest tests/performance/test_router_latency_p95.py -v
python -m scripts.run_router_scorecard
# Refusal smoke
python -c "
import asyncio
from app.di import build_router_service
async def main():
    svc = await build_router_service()
    rt = await svc.classify(message=\"what's the HS code for shea butter?\", user_id=..., case_id=None)
    assert rt.intent.value == 'classification_help', f'got {rt.intent.value}'
    print('REFUSAL SMOKE PASS')
asyncio.run(main())
"
pytest tests/boundaries -v
git add -A
git commit -m "router: m7 exit — scorecard, latency, refusal smoke (handbook stage 4, prompt 14)"
git push
```

M7 is complete. The router classifies intents and extracts facts at production accuracy with a regex fallback for LLM outages. The dispatch planner is the single source of truth for "given an intent, what do we call". Move to M8 — the chat orchestrator that actually wires the router to the deterministic and Q&A services and streams the result back to the user.

---
## Prompt 15 — Alembic migration 8: `case_messages` with `router_intent` and `content_blocks`

```
Read source_of_truth_docs/architecture.md §7.5 (case_messages schema).
Read source_of_truth_docs/architecture.md §7.7 (indexes: (case_id, created_at) for chat thread loading).
Read alembic/versions/0007_qa_status_tables.py (Prompt 1 — the established migration style).

Add the eighth Alembic migration. It creates `case_messages` — the table every chat turn writes to. This is the persistence layer for the chat thread.

Work in these files:
- alembic/versions/0008_case_messages.py (new)
- tests/integration/test_migration_0008.py (new)

Requirements:
1. The migration creates `case_messages`:
   - `message_id UUID PRIMARY KEY DEFAULT uuid_generate_v4()`
   - `case_id UUID NOT NULL REFERENCES cases(case_id) ON DELETE CASCADE`
   - `user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE RESTRICT`
   - `role TEXT NOT NULL CHECK (role IN ('user','assistant','system'))`
   - `content_text TEXT`  — the user's raw text on user turns; the composed prose on assistant turns; null for pure-card turns.
   - `content_blocks JSONB`  — structured payload the frontend renders: `[{type: 'eligibility_card', payload: {...}}, {type: 'citations', payload: [...]}, {type: 'fact_update', payload: {...}}]`. Ordered.
   - `router_intent TEXT`  — populated on user turns; indexes the Intent enum string. Null on assistant turns.
   - `router_extracted_facts JSONB`  — populated on user turns; list of `{fact_key, raw_text, normalized_value, confidence, trust_level}`.
   - `router_confidence NUMERIC(4,3)`  — router's self-reported confidence.
   - `dispatch_plan JSONB`  — populated on user turns; the ServiceCall list the planner produced. Kept for audit.
   - `decision_id UUID REFERENCES decisions(decision_id) ON DELETE SET NULL`  — when the turn produced or referenced a decision.
   - `qa_query_id UUID REFERENCES qa_query_log(query_id) ON DELETE SET NULL`  — when the turn produced a Q&A answer.
   - `parent_message_id UUID REFERENCES case_messages(message_id) ON DELETE SET NULL`  — for the user-message → assistant-message pairing; assistant messages set this to the user message that triggered them.
   - `turn_number INT NOT NULL`  — 1-indexed within a case. Enforced by BEFORE INSERT trigger: `NEW.turn_number := (SELECT COALESCE(MAX(turn_number), 0) + 1 FROM case_messages WHERE case_id = NEW.case_id)`.
   - `stream_status TEXT CHECK (stream_status IN ('pending','streaming','completed','failed','refused'))`  — assistant turns only; user turns set it to `'completed'`.
   - `error_code TEXT`  — populated when `stream_status='failed'`.
   - `composition_model TEXT`  — populated on assistant turns that used the composer; e.g., `'claude-sonnet-4-6'`.
   - `composition_prompt_version TEXT`  — populated on assistant turns; audit token for prompt changes.
   - `tokens_input INT`, `tokens_output INT`, `cost_usd_cents INT`  — composer-call costs.
   - `latency_ms INT`  — end-to-end turn latency.
   - `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`

2. Indexes:
   - `(case_id, created_at)` — chat thread loading hot path.
   - `(case_id, turn_number)` — sequential replay.
   - `(user_id, created_at DESC)` — user's recent activity.
   - `(decision_id) WHERE decision_id IS NOT NULL` — reverse lookup from decision to chat turn.
   - `(parent_message_id) WHERE parent_message_id IS NOT NULL` — thread walk.

3. Append-only behavior:
   - **`case_messages` is not strictly append-only in v0.1** — the `stream_status` field mutates as SSE events land (pending → streaming → completed/failed). This is the one sanctioned mutation. A BEFORE UPDATE trigger `case_messages_limited_update` allows updates only to: `stream_status`, `content_text`, `content_blocks`, `error_code`, `tokens_input`, `tokens_output`, `cost_usd_cents`, `latency_ms`. Any attempt to mutate `role`, `case_id`, `user_id`, `created_at`, `turn_number`, `router_intent`, `decision_id`, `qa_query_id`, or `parent_message_id` raises.
   - Rationale: SSE turns are persisted optimistically at turn start (status=pending), populated as content streams, and finalized on completion. Without this mutation allowance, we'd have to either (a) defer all persistence to turn-end (breaking mid-stream audit) or (b) create an append-only event log per turn (double-writing and complicating replay). The Stage 3 append-only discipline is preserved for `decisions` and `audit_log` — the ground truth of a decision. `case_messages` is the conversational surface; the decision it references is still immutable.

4. Soft-delete:
   - No soft-delete column. When a case is soft-deleted (from Stage 3), `case_messages` rows remain — they are reachable by `message_id` even though the case's `deleted_at` is set. The audit trail outlives the UX visibility. This matches the Stage 3 discipline on `decisions`.

5. Tests (≥ 8) in `test_migration_0008.py`:
   - Up migration succeeds.
   - Inserting a user message with `turn_number` implicitly assigned → turn_number=1 on first, 2 on second.
   - Attempting to `UPDATE case_messages SET role='user'` on an existing row raises (trigger blocks).
   - `UPDATE case_messages SET stream_status='completed', content_text='x'` succeeds (allowed).
   - Inserting with a non-existent `parent_message_id` → FK violation.
   - Cascading: `DELETE FROM cases WHERE case_id=X` → related `case_messages` deleted.
   - Down migration succeeds.
   - Up migration after down is idempotent.

When done, summarize:
- the full case_messages column list
- the mutation allow-list in the trigger
- the turn_number trigger behavior
```

**You run:**

```bash
alembic upgrade head
alembic downgrade -1
alembic upgrade head
pytest tests/integration/test_migration_0008.py -v
git add -A
git commit -m "db: migration 0008 — case_messages (handbook stage 4, prompt 15)"
git push
```

---

## Prompt 16 — `MessagesRepository` + SSE event framing utilities

```
Read source_of_truth_docs/architecture.md §9.2 (SSE event stream shape).
Read app/repositories/cases_repository.py (Stage 3 Prompt 18 — the established repository style).
Read app/schemas/router.py (Prompt 9 — RoutedTurn for dispatch_plan persistence).

Add `MessagesRepository` and the SSE event framing utilities. The repository is the only sanctioned writer of `case_messages`. The SSE utilities handle the FastAPI `StreamingResponse` framing, heartbeat, and client-disconnect handling.

Work in these files:
- app/db/models/messages.py (new — CaseMessage ORM)
- app/schemas/messages.py (new — CaseMessageOut, CaseMessageCreate, ChatThreadSummary)
- app/repositories/messages_repository.py (new)
- app/core/sse.py (new — SSE framing utilities)
- tests/unit/test_messages_repository.py (new)
- tests/unit/test_sse.py (new)

Requirements:
1. `messages.py` ORM: maps every column from Migration 0008. `content_blocks` and `router_extracted_facts` and `dispatch_plan` use `JSONB` → `dict`/`list` mapping.

2. `schemas/messages.py`:
   - `CaseMessageOut`: full row shape for API responses.
   - `CaseMessageCreate`: inputs for a new message (role, case_id, user_id, content_text, etc.). Auto-computed: turn_number (by DB trigger).
   - `CaseMessageUpdate`: used to finalize a streamed assistant message. Only the mutation-allowed fields.
   - `ChatThreadSummary`: per-case thread summary for `GET /chat/threads` — `case_id`, `title`, `last_message_at`, `last_message_preview`, `message_count`, `created_at`.
   - `ContentBlock` discriminated union: `UserTextBlock`, `AssistantTextBlock`, `EligibilityCardBlock`, `TariffCardBlock`, `EvidenceCardBlock`, `ConstraintsCardBlock`, `QANarrativeBlock`, `CitationsBlock`, `FactUpdateBlock`, `StaticHelpBlock`, `ClarifyingQuestionBlock`, `RefusalBlock`. Each block has `type: Literal[...]` and `payload: BaseModel`. Validators enforce that the payload shape matches the type.

3. `MessagesRepository`:
   - `async def insert(dto: CaseMessageCreate) -> CaseMessage`
   - `async def update_stream(message_id: UUID, dto: CaseMessageUpdate) -> CaseMessage` — updates only mutation-allowed fields; catches the trigger's violation as `MessageMutationError` and raises with the offending field name.
   - `async def get(message_id: UUID) -> CaseMessage | None`
   - `async def list_by_case(case_id: UUID, limit: int = 100, offset: int = 0) -> list[CaseMessage]` — ordered by `turn_number` ASC.
   - `async def list_threads_for_user(user_id: UUID, limit: int = 50, offset: int = 0) -> list[ChatThreadSummary]` — joined with `cases`, ordered by `last_message_at DESC`, respects soft-delete (excludes cases with `deleted_at IS NOT NULL`).
   - `async def get_last_user_intent(case_id: UUID) -> Intent | None` — convenience for dispatch-planner FACT_PROVISION auto-chain.
   - `async def count_by_case(case_id: UUID) -> int`

4. `app/core/sse.py`:
   - `class SSEEvent(BaseModel)`: `event: str`, `data: dict`, `id: str | None = None`, `retry: int | None = None`.
   - `def format_sse(event: SSEEvent) -> bytes` — returns the wire-format bytes per the SSE spec: `event: {name}\ndata: {json}\nid: {id}\n\n`. JSON uses the canonical serializer from `app/core/canonical.py` (Stage 3 Prompt 1) so any replay of persisted events is byte-stable.
   - `async def heartbeat_generator(interval_seconds: float = 15.0) -> AsyncIterator[bytes]` — emits a comment `: keep-alive\n\n` every `interval` seconds. Used to keep proxies from killing idle connections.
   - `async def merge_streams(primary: AsyncIterator[SSEEvent], heartbeat: AsyncIterator[bytes]) -> AsyncIterator[bytes]` — interleaves primary events with heartbeats; cancels heartbeat when primary exhausts.
   - `class ClientDisconnectError(Exception)` — raised when the FastAPI Request's `is_disconnected()` returns True mid-stream. The orchestrator catches this to abort downstream work.

5. Tests in `test_messages_repository.py` (≥ 12):
   - Insert user message → turn_number=1.
   - Insert assistant message with parent → turn_number=2, parent_message_id set.
   - `update_stream` succeeds with allowed fields; mutation-blocked field raises `MessageMutationError`.
   - List by case ordered by turn_number.
   - List threads for user joins cases, excludes deleted cases.
   - `get_last_user_intent` returns the most recent user turn's intent.
   - Pagination works.
   - Count by case.
   - Concurrent inserts produce distinct turn_numbers (trigger is safe under contention; test with 10 parallel inserts).
   - Foreign-key on parent_message_id → non-existent parent raises.

6. Tests in `test_sse.py` (≥ 10):
   - `format_sse` with minimal event → bytes start with `event: routed\n` and end with `\n\n`.
   - `format_sse` with id and retry → includes both fields.
   - JSON serialization uses canonical_json (sorted keys, no extra whitespace).
   - Heartbeat generator emits comments at the configured interval.
   - Merge streams forwards primary events.
   - Merge streams yields heartbeats when primary is idle.
   - Merge stops when primary exhausts (heartbeat cancelled).
   - ClientDisconnectError is raised + handled in a mock-Request scenario.
   - Large payloads (> 4KB) are framed correctly.
   - Unicode content is UTF-8 encoded correctly.

When done, summarize:
- the repository methods
- the SSE wire format
- the heartbeat interval
```

**You run:**

```bash
pytest tests/unit/test_messages_repository.py tests/unit/test_sse.py -v
mypy --strict app/repositories/messages_repository.py app/core/sse.py app/schemas/messages.py
git add -A
git commit -m "chat: messages repo + sse utilities (handbook stage 4, prompt 16)"
git push
```

---

## Prompt 17 — `TurnEvent` schemas + `docs/concepts/chat-sse.md` (wire contract)

```
Read source_of_truth_docs/architecture.md §9.2 (SSE events: turn_started, routed, facts_updated, deterministic_call_started, card, composition_chunk, citations, turn_completed).
Read app/core/sse.py (Prompt 16).

Freeze the chat SSE wire contract. This is the contract the frontend SSE client (M10 Prompt 28) consumes; a change here without bumping a version flag is a breaking change.

Work in these files:
- app/schemas/turn_events.py (new — every TurnEvent type as a Pydantic model)
- docs/concepts/chat-sse.md (new — the wire-format reference)
- tests/unit/test_turn_events.py (new)

Requirements:
1. `turn_events.py`:
   - `class TurnEventType(str, Enum)`: `TURN_STARTED`, `ROUTED`, `FACTS_UPDATED`, `DETERMINISTIC_CALL_STARTED`, `DETERMINISTIC_CALL_COMPLETED`, `CARD`, `COMPOSITION_CHUNK`, `CITATIONS`, `ACKNOWLEDGMENT`, `CLARIFICATION_REQUESTED`, `REFUSAL`, `ERROR`, `TURN_COMPLETED`.
   - For each event type, a Pydantic model with the payload shape:
     - `TurnStartedEvent`: `turn_id`, `case_id`, `user_id`, `timestamp`.
     - `RoutedEvent`: `intent`, `confidence`, `extracted_facts` (list), `dispatch_plan` (list).
     - `FactsUpdatedEvent`: `added` (list of `{fact_key, normalized_value}`), `superseded` (list of `{fact_key, old_value, new_value}`).
     - `DeterministicCallStartedEvent`: `service`, `method`.
     - `DeterministicCallCompletedEvent`: `service`, `method`, `duration_ms`, `success: bool`.
     - `CardEvent`: `card_type` (`'eligibility' | 'tariff' | 'evidence' | 'constraints'`), `payload: dict` (the full structured card body).
     - `CompositionChunkEvent`: `text: str`, `chunk_index: int`.
     - `CitationsEvent`: `citations` (list of `{source_id, document_section, provenance_url, text_span}`); each citation has a `position_in_composed_text: int | None` for retroactive pill insertion.
     - `AcknowledgmentEvent`: `text` (the short acknowledgment for fact_provision).
     - `ClarificationRequestedEvent`: `question`, `missing_facts` (list).
     - `RefusalEvent`: `reason: Literal['out_of_scope','classification_help','budget_exceeded']`, `text` (the user-facing redirect).
     - `ErrorEvent`: `error_code`, `error_message`, `request_id`, `recoverable: bool`.
     - `TurnCompletedEvent`: `turn_id`, `decision_id: UUID | None`, `qa_query_id: UUID | None`, `total_duration_ms`, `tokens_used`, `stream_status: Literal['completed','failed','refused']`.
   - `TurnEvent = Annotated[Union[...], Field(discriminator='type')]` — the full discriminated union.
   - Every event has `type: TurnEventType` as its discriminator, `timestamp: datetime`, and `event_id: UUID` for client-side dedup.

2. `docs/concepts/chat-sse.md`:
   - Overview: SSE stream from `POST /api/v1/chat/turn` is the only chat transport in v0.1. Event ordering is canonical and documented.
   - Canonical event ordering for each intent class (use a small ASCII diagram per scenario):
     - ELIGIBILITY_QUERY (complete facts): `turn_started` → `routed` → `facts_updated?` → `deterministic_call_started(EligibilityService)` → `deterministic_call_completed` → `card(eligibility)` → `composition_chunk*` → `citations` → `turn_completed`.
     - LEGAL_QA: `turn_started` → `routed` → `deterministic_call_started(QAService)` → `composition_chunk*` → `citations` → `turn_completed`.
     - FACT_PROVISION (no auto-chain): `turn_started` → `routed` → `facts_updated` → `acknowledgment` → `turn_completed`.
     - FACT_PROVISION (auto-chain to eligibility): `turn_started` → `routed` → `facts_updated` → `deterministic_call_started(EligibilityService)` → `card(eligibility)` → `composition_chunk*` → `citations` → `turn_completed`.
     - ELIGIBILITY_QUERY (missing facts): `turn_started` → `routed` → `facts_updated?` → `clarification_requested` → `turn_completed`.
     - CLASSIFICATION_HELP / META: `turn_started` → `routed` → `refusal | acknowledgment` → `turn_completed`.
     - QA refusal: `turn_started` → `routed` → `deterministic_call_started(QAService)` → `refusal` → `turn_completed`.
     - Error during engine: `turn_started` → `routed` → `error` → `turn_completed(stream_status=failed)`.
   - Keep-alive: the server emits `: keep-alive\n\n` comments every 15 seconds.
   - Client contract: on reconnect, the client passes `Last-Event-Id` and the server resumes from the next event. (Implementation: v0.1 re-streams the whole turn since mid-stream resume is complex; the contract exists for forward compatibility.)
   - Error codes: enumerate every error_code the chat endpoint can emit. Inherit from `FailureCode` and extend with chat-specific codes: `CHAT_ROUTER_UNAVAILABLE`, `CHAT_COMPOSER_UNAVAILABLE`, `CHAT_BUDGET_EXCEEDED`, `CHAT_CASE_NOT_FOUND`, `CHAT_DECISION_FAILED`.
   - Turn persistence contract: every event except `composition_chunk` is persisted to `case_messages.content_blocks`. `composition_chunk` events are accumulated and the full composed text is persisted as a single `AssistantTextBlock` at turn-end. This keeps `case_messages` small and preserves the stream as a replayable trace.

3. Tests in `test_turn_events.py` (≥ 14):
   - Every event subtype round-trips: `TurnEvent.model_validate(event.model_dump()).model_dump() == event.model_dump()`.
   - Discriminator enforces the right subtype.
   - Required fields on every event.
   - Invalid `intent` on RoutedEvent → raises.
   - Invalid `card_type` on CardEvent → raises.
   - Invalid `reason` on RefusalEvent → raises.
   - Canonical-JSON serialization of a full turn stream (10 events) is byte-stable across two runs.

When done, summarize:
- the 13 event types and their canonical orderings
- the persistence contract for composition chunks
- the error code catalog
```

**You run:**

```bash
pytest tests/unit/test_turn_events.py -v
mypy --strict app/schemas/turn_events.py
git add docs/concepts/chat-sse.md
git add -A
git commit -m "chat: turn events + sse wire contract (handbook stage 4, prompt 17)"
git push
```

From this prompt onward, any change to an event type is a breaking change that requires a corresponding frontend update. The boundary between stream contract and rendering is now frozen.

---

## Prompt 18 — `ChatService.process_turn()` — orchestrate router → deterministic/Q&A → composer

```
Read source_of_truth_docs/architecture.md §5.3 (ChatService signature), §8.5 (dispatch logic).
Read derivative_reference_docs/conversation-design.md §3 if it has been populated. If it is still a stub, define the concrete message templates in this prompt before implementing code and treat them as frozen from this point onward.
Read app/services/llm/router_service.py (Prompt 10).
Read app/services/llm/dispatch_planner.py (Prompt 12).
Read app/services/llm/qa_service.py (Prompt 6).
Read app/services/deterministic/eligibility_service.py (Stage 3 Prompt 11).
Read app/schemas/turn_events.py (Prompt 17).
Read app/repositories/messages_repository.py (Prompt 16).

Implement the chat orchestrator. This is the single service that owns a turn from user-message to turn-completed. It is an async generator: for each turn, it yields `TurnEvent`s as the underlying services produce them. The HTTP layer (Prompt 21) frames these into SSE bytes.

Work in these files:
- derivative_reference_docs/conversation-design.md (edit if §3 is still stubbed; once populated, freeze it for later prompts)
- app/services/orchestration/__init__.py (new)
- app/services/orchestration/chat_service.py (new)
- app/services/orchestration/turn_builder.py (new — helpers for constructing content_blocks from TurnEvents)
- tests/unit/test_chat_service.py (new — heavy mocking of downstream services)
- tests/integration/test_chat_service_integration.py (new — real services, mocked LLM transports)

Requirements:
1. `ChatService`:
   - Constructor injects: `router_service`, `router_fallback`, `dispatch_planner`, `eligibility_service`, `tariff_service`, `evidence_service`, `status_service`, `qa_service`, `facts_service`, `cases_service`, `composer_service` (Prompt 19), `messages_repository`, `audit_repository`.
   - `async def process_turn(self, *, case_id: UUID | None, user_id: UUID, message: str, request_id: str) -> AsyncIterator[TurnEvent]`
   - The orchestration algorithm:

     1. **Case resolution**: if `case_id is None`, call `cases_service.create_untitled(user_id)` to get one. Either way, verify the user owns the case (raise `CaseNotFoundError` → maps to 404; do not leak existence).

     2. **Build case context**: load the fact set, the last decision, the last 5 intents. Construct `CaseContext`.

     3. **Persist the user message**: `messages_repository.insert(CaseMessageCreate(case_id=..., user_id=..., role='user', content_text=message, stream_status='completed'))`. Capture `user_message_id` and `turn_id = user_message_id` (reuse it as the turn identifier).

     4. **Yield `TurnStartedEvent`**.

     5. **Pre-persist the assistant message** with `stream_status='pending'`, `parent_message_id=user_message_id`, `composition_prompt_version=...`. Capture `assistant_message_id`.

     6. **Route**: call `router_service.classify(message, user_id, case_id, case_context)`. On `LLMError`: fall back to `router_fallback.classify(...)`. If fallback returns None: yield `ErrorEvent(CHAT_ROUTER_UNAVAILABLE, recoverable=False)`, finalize the assistant message with `stream_status='failed'`, yield `TurnCompletedEvent`, return.

     7. **Update the user message** with router output: `update_stream(user_message_id, router_intent, router_extracted_facts, router_confidence, dispatch_plan)`. Yield `RoutedEvent`.

     8. **Ingest extracted facts**: for each `ExtractedFact` with `trust_level >= 'medium'`, call `facts_service.upsert(case_id, fact_key, value, provenance='extracted_from_chat', trust_level=fact.trust_level)`. Yield `FactsUpdatedEvent` if any facts changed.

     9. **Execute dispatch plan**: iterate the `ServiceCall` list. For each call:
        - Yield `DeterministicCallStartedEvent(service, method)`.
        - Invoke the service method. Capture the result.
        - Yield `DeterministicCallCompletedEvent(service, method, duration_ms, success)`.
        - Emit the appropriate downstream events:
          - `EligibilityService.evaluate` → `CardEvent(card_type='eligibility', payload=decision_card_payload)`. Include the corridor_status from Prompt 7's overlay_with_context in the payload.
          - `TariffResolutionService.resolve` → `CardEvent(card_type='tariff', payload=tariff_card_payload)`. Include `gap_honest_variant: bool` flag when `implication == 'afcfta_preference_not_yet_usable'`.
          - `EvidenceService.requirements_for` → `CardEvent(card_type='evidence', payload=evidence_card_payload)`.
          - `StatusService.current_status` → `CardEvent(card_type='constraints', payload=constraints_card_payload)`.
          - `QAService.query` → if `refused=True`: yield `RefusalEvent(reason='out_of_scope', text=...)`. Else: stream the prose via `CompositionChunkEvent`s (chunk the answer into ~20-word pieces for smooth rendering) followed by a `CitationsEvent`.
          - `FactNormalizationService.ingest` → already handled in step 8; yield `AcknowledgmentEvent`.
          - `CasesService.*` → yield `AcknowledgmentEvent` with the resulting action summary.

     10. **Composer wrap-around** (only for `render_card` strategy): call `composer_service.compose(card_payload, user_message, intent)`. Stream the output as `CompositionChunkEvent`s. After the last chunk, emit a `CitationsEvent` if the composer's output cited any sources (rare for card wrap-arounds; common for narrative).

     11. **Clarification**: if strategy == `'ask_clarifying_question'`: yield `ClarificationRequestedEvent(question=..., missing_facts=[...])`.

     12. **Static help / polite refusal**: look up the static text from `conversation-design.md` templates (mirrored in a Python constants module for M8, Prompt 19). Yield the appropriate event.

     13. **Finalize assistant message**: `update_stream(assistant_message_id, stream_status='completed', content_text=composed_text_or_null, content_blocks=accumulated_blocks, decision_id=?, qa_query_id=?, composition_model=?, tokens_input=?, tokens_output=?, cost_usd_cents=?, latency_ms=total_elapsed)`.

     14. **Audit log**: write `audit_log` entries: one for `router.classified` (with user message id), one for each service dispatched (`dispatch.executed`).

     15. **Yield `TurnCompletedEvent`** with `turn_id`, `decision_id`, `qa_query_id`, `total_duration_ms`, `stream_status`.

2. **Error handling**:
   - Any exception from a downstream service is caught; `ErrorEvent` is yielded with the mapped error_code, the assistant message is finalized with `stream_status='failed'`, and `TurnCompletedEvent` is yielded. The exception is not re-raised to the HTTP layer — the stream completes cleanly with an error event.
   - Exceptions:
     - `BudgetExceededError` → `CHAT_BUDGET_EXCEEDED`, recoverable=True.
     - `LLMAPIError`, `LLMTimeoutError` from composer/Q&A → `CHAT_COMPOSER_UNAVAILABLE`, recoverable=True.
     - `LLMAPIError` from router (already handled by fallback in step 6).
     - Any `DecisionError` or `TariffResolutionError` → `CHAT_DECISION_FAILED`, recoverable=False.
     - `ClientDisconnectError` → stream generator exits; partial message is finalized with `stream_status='failed'` and `error_code='CLIENT_DISCONNECTED'`.

3. **Authorization**: verified at step 1. The service never reads a case, fact, or decision owned by another user. If any service call raises a "not found" for the user's case, it is propagated as `CHAT_CASE_NOT_FOUND`.

4. **Turn latency budget**:
   - Target p95: 8 seconds per the build-plan. Budget:
     - Router: 1.5s (cap).
     - Eligibility engine: < 0.5s.
     - Composer stream: 3-5s typical.
     - Persistence + DB: 500ms total.
   - The service does not enforce a hard timeout; if the stream runs long, that's visible in the turn's `latency_ms`. M12 hardening will add a 30-second hard cap.

5. `turn_builder.py`:
   - Helpers for converting `TurnEvent`s into persisted `ContentBlock`s.
   - `def events_to_content_blocks(events: list[TurnEvent]) -> list[ContentBlock]` — preserves order, drops `turn_started` and `turn_completed` and `deterministic_call_*`.
   - `def accumulate_composition(chunks: list[CompositionChunkEvent]) -> str` — concatenates chunk texts.

6. Tests in `test_chat_service.py` (≥ 20) — heavy mocking:
   - Happy eligibility path: user message → router → dispatch → engine → card → composer → citations → turn_completed. Assert 9+ events in correct order.
   - Happy Q&A path: 6+ events.
   - FACT_PROVISION without auto-chain: 4 events.
   - FACT_PROVISION with auto-chain (prior intent was eligibility, facts now complete): 10+ events.
   - AMBIGUOUS: 4 events (turn_started, routed, clarification_requested, turn_completed).
   - Router LLM fails → fallback fires → still produces a routed event (with the fallback's output) → continues the turn.
   - Router fails + fallback returns None → error event + failed turn.
   - Engine raises → error event, failed turn.
   - Q&A refusal → refusal event, completed turn (not failed — refusal is a valid outcome).
   - Budget exceeded mid-turn → error event, failed turn, recoverable=True.
   - New case creation when case_id is None.
   - Case ownership check: other user's case → CHAT_CASE_NOT_FOUND.
   - Fact extraction: router extracts 3 facts; 2 are ingested (trust >= medium); 1 is dropped (trust = low).
   - Client disconnect mid-stream: generator exits cleanly, message marked failed.
   - Audit log rows written: user_message, assistant_message, router.classified, dispatch.executed(×N), decision.created (if any).
   - Turn latency_ms captured accurately within ±50ms.

7. Tests in `test_chat_service_integration.py` (≥ 8) — real services, mocked LLM transports:
   - HS 110311 / GHA→NGA end-to-end: produces an eligibility card matching the Stage 3 vertical-slice output.
   - HS 110311 / ZAF→NGA: produces a tariff card with GapHonestVariant flag.
   - "How does cumulation work?" end-to-end: Q&A stream with citations from the real corpus.
   - "Does my shea butter qualify?" → refusal from Q&A (via the router classifying it as LEGAL_QA, then Q&A's refusal detection).
   - Actually: per the dispatch planner, "does my shea butter qualify?" → ELIGIBILITY_QUERY, not LEGAL_QA; extract facts; ask for country if missing. Fix the test expectation.
   - Fact accumulation across 5 turns in one case: final fact set has 5 facts.
   - New-case auto-creation: POST with case_id=null → new case, turn bound, sidebar list now has it.
   - Decision is persisted with decision_id referenced in turn_completed.

When done, summarize:
- the 15-step algorithm in 5 bullets
- the error mapping table
- the latency budget
- the test count split (unit vs integration)
```

**You run:**

```bash
pytest tests/unit/test_chat_service.py tests/integration/test_chat_service_integration.py -v
pytest tests/boundaries -v
mypy --strict app/services/orchestration
git add -A
git commit -m "chat: orchestration service (handbook stage 4, prompt 18)"
git push
```

---

## Prompt 19 — Composer wrap-around using Claude Sonnet 4.6 with strict-pass-through prompt

```
Read source_of_truth_docs/architecture.md §8.6 (composition strategy — card passed verbatim, text wraps around, never contradicts the verdict).
Read derivative_reference_docs/conversation-design.md §5 (turn structure — acknowledgment / core content / next action) if populated; otherwise define it in this prompt before implementing code.
Read derivative_reference_docs/conversation-design.md §3.5 (result message templates — eligible / not eligible / incomplete / provisional) if populated; otherwise define it in this prompt before implementing code.
Read app/services/llm/anthropic_client.py (Prompt 3).

Implement the composer. This is the third and final LLM service in v0.1. It takes a structured card + the user's message + the intent and produces a short natural-language wrap-around. It does not modify the card. It does not contradict the verdict. It does not omit citations.

Work in these files:
- derivative_reference_docs/conversation-design.md (edit if §3.5 or §5 is still stubbed; once populated, freeze them for later prompts)
- app/services/llm/composer_service.py (new)
- app/services/llm/composer_prompts.py (new)
- app/services/llm/composer_fallback.py (new — templated fallback for when the LLM is unavailable or the validator rejects the output)
- tests/unit/test_composer_service.py (new)
- tests/unit/test_composer_fallback.py (new)

Requirements:
1. `composer_prompts.py`:
   - `COMPOSER_SYSTEM_PROMPT_V1` constant. Content (write in full):
     - Role: "You are the conversational wrapper for the AfCFTA trade assistant. A deterministic engine has already produced a structured card with the verdict, pathway, tariff, evidence, or status. Your job is to write 2-4 short sentences introducing and contextualizing the card for the user."
     - Strict pass-through rules:
       - "NEVER restate the verdict. The card already carries it. If the card says `eligible=true`, your text may say 'Good news' or 'Based on the facts you provided' but MUST NOT contradict or soften the verdict."
       - "NEVER modify the numbers from the card. If the card says `rate_percent: 20.0`, you may reference '20%' but MUST NOT round, approximate, or convert it."
       - "NEVER invent facts not in the card or the user's message. No new product attributes, no new countries, no new years."
       - "NEVER omit a citation that the card includes. If the card has `legal_basis: [source_x, source_y]`, your text references them (by short title, e.g., 'Article 4.2 of Annex 2') or not at all — never partially."
     - Structure per `conversation-design.md` §5.1:
       - Acknowledgment: 1 sentence reflecting what you understood from the user's message.
       - Core content: 1-2 sentences introducing the card.
       - Next action: 1 sentence suggesting what the user can do next (ask for evidence, change a fact, open a new case, etc.).
     - Voice: plain, professional, no jargon the card doesn't already use. No emojis. No markdown beyond inline backticks for HS codes.
     - For `eligible=true` cards: lead with "Good news" or "Based on the facts you provided". NEVER use "qualifies" in a way that reads as a guarantee — the card's headline is already present-tense and conditional.
     - For `eligible=false` cards: acknowledge the gap with one sentence; note there may be a pathway to qualify if the card includes `fix_strategy`; point the user to the card's detail.
     - For `confidence_class='incomplete'`: emphasize what's missing; ask for the missing facts as the next action.
     - For `rule_status='provisional'` or `'pending'`: add a single sentence flagging the status — exactly one sentence, not a paragraph.
     - Length: 2-4 sentences total. Target 40-80 words.
   - `COMPOSER_SYSTEM_PROMPT_VERSION = 'v1'`.
   - Per-intent wrappers:
     - `compose_for_eligibility_card(card, user_message) -> str` — builds the user-message block with the card's key fields preserved verbatim.
     - Similar builders for tariff, evidence, constraints. Narrative Q&A uses a different path (composer is not invoked — the Q&A service's output is streamed directly).

2. `composer_service.py`:
   - `class ComposerService`:
     - `async def compose(self, *, card: CardPayload, user_message: str, intent: Intent, user_id: UUID, case_id: UUID) -> AsyncIterator[str]`
     - Uses `AnthropicClient.stream(model='claude-sonnet-4-6', system=COMPOSER_SYSTEM_PROMPT_V1, ...)`.
     - Yields each text delta as a string. Chat service wraps these into `CompositionChunkEvent`s.
     - On LLMError or budget exceeded → fallback to `composer_fallback.compose(...)` which returns a templated string (yielded as a single chunk).
     - `max_tokens=256` — tight because the output is 40-80 words.
     - Temperature = 0.3 — some variation is fine; the card is the deterministic anchor.
   - `async def compose_complete(self, ...) -> str` — convenience wrapper that collects the stream; used by tests.

3. `composer_fallback.py`:
   - Templated strings per intent + verdict combo. Build these from `conversation-design.md` §3.5. Examples:
     - Eligible: "Based on the facts you provided, this product qualifies for AfCFTA preferential treatment under the {pathway} pathway. Let me know if you'd like the evidence checklist or want to try a different corridor."
     - Not eligible: "Based on the current facts, this product does not qualify for AfCFTA preference yet. The card above has the details on what would need to change. Would you like to explore a fix?"
     - Incomplete: "I don't have enough information to give a definitive answer yet. {missing_summary}. Once you can provide that, I'll re-run the check."
     - Tariff (preferential_available): "The preferential rate for this corridor is {rate}%. See the card for source and validity details."
     - Tariff (afcfta_preference_not_yet_usable): "AfCFTA preference is not yet usable on this corridor — the MFN rate of {rate}% applies for now. The card explains why."
     - Evidence: "Here's what you'll need to submit to claim AfCFTA preference on this route."
     - Constraints: "Here's the current status for this rule and corridor."
   - `def compose(card: CardPayload, intent: Intent) -> str` — picks the right template, interpolates the variables, returns the string.
   - **Deterministic and safe**: even when the LLM is down, the user gets a response that is explicitly card-consistent because the template only reads fields the card already has.

4. Tests in `test_composer_service.py` (≥ 15) using a mocked `AnthropicClient`:
   - Eligible card → composed text contains "Good news" or "Based on" and does NOT contain "qualifies" as a future-tense claim.
   - Not-eligible card → composed text acknowledges the gap.
   - Incomplete → composed text lists missing facts.
   - Provisional rule_status → composed text includes exactly one sentence flagging status.
   - LLM error → falls back to template; result is non-empty and mentions the card's verdict.
   - Budget exceeded → falls back.
   - Stream yields chunks in order.
   - `compose_complete` collects all chunks.
   - Short card (e.g., tariff only) → composed text is 40-80 words.
   - Prompt version is logged.
   - Unicode: French user message with English card → composed text is English (v0.1 UI is English; French composition is post-pilot).
   - LLM returns text containing a verdict contradiction (e.g., "does not qualify" when card says `eligible=true`) → detected by the validator (Prompt 20); here we test that the raw output is still streamed (validation is a post-hoc check), but a warning is logged.
   - Composer is only called for `render_card` strategy; for `stream_narrative` (Q&A) the Q&A output is passed through.
   - Card with `rate_percent=20.0` → composed text contains "20%" or "20.0%" exactly; no rounding.
   - Card with citations → composed text references them or elides them; test both branches.

5. Tests in `test_composer_fallback.py` (≥ 8):
   - Every (intent, verdict) template renders without error.
   - Missing fields in card → raises with a clear error (tests catch this at the template layer, not the API layer).
   - Unicode in card fields → preserved.

When done, summarize:
- the strict pass-through rules
- the fallback template count
- how the composer is invoked (streaming, intent scope)
- the test counts
```

**You run:**

```bash
pytest tests/unit/test_composer_service.py tests/unit/test_composer_fallback.py -v
pytest tests/boundaries -v
mypy --strict app/services/llm/composer_service.py app/services/llm/composer_prompts.py app/services/llm/composer_fallback.py
git add -A
git commit -m "composer: service + fallback + strict pass-through prompt (handbook stage 4, prompt 19)"
git push
```

---

## Prompt 20 — Composition validator + post-stream sampling + 28 failure-mode replay harness

```
Read source_of_truth_docs/build-plan.md §3 M8 In scope ("composition validator: post-stream check that asserts the composed text does not contradict the structured card").
Do not depend on a missing `docs/conversation-failure-modes.md` input. Author the 28 adversarial scripts directly in `tests/conversation/failure_modes.yaml`, using `derivative_reference_docs/conversation-design.md` plus the M8 composition constraints as the source for the scenarios.
Read app/services/llm/composer_service.py (Prompt 19).

Implement the composition validator and the 28-script failure-mode replay harness. The validator runs post-stream; the harness runs in CI as a regression gate.

Work in these files:
- app/services/orchestration/composition_validator.py (new)
- tests/conversation/failure_modes.yaml (new — the 28 scripts, structured)
- tests/conversation/test_failure_modes_replay.py (new — replays and asserts)
- app/services/orchestration/validator_alerts.py (new — writes drift alerts to audit_log)
- tests/unit/test_composition_validator.py (new)

Requirements:
1. `composition_validator.py`:
   - `class CompositionValidator`:
     - `def validate(self, *, composed_text: str, card: CardPayload, intent: Intent) -> ValidationResult`
     - Rules:
       - **Verdict coherence**: for eligibility cards, if `card.eligible=True`, composed_text MUST NOT contain negation phrases aimed at the verdict ("does not qualify", "doesn't qualify", "not eligible", "no preference", "cannot claim"). If `card.eligible=False`, it MUST NOT contain affirming phrases in the verdict-claim sense ("qualifies", "is eligible", "you can claim preference"). Regex-based; allow neutral phrasings ("the rule for this product is...").
       - **Number fidelity**: extract all `\d+(\.\d+)?%` patterns from composed_text. Each must appear (exactly, after rounding to 1 decimal) in the card's numeric fields. Unknown numbers → flagged as invented.
       - **Citation coherence**: if composed_text contains `\[[\w:]+\]` citation handles or short-title citations from the card's `legal_basis`, each must resolve to a source_id in the card. Unresolved → flagged.
       - **Length**: composed_text word count in [20, 120]. Outside range → flagged (warning, not error).
     - Returns `ValidationResult`:
       - `passed: bool`
       - `errors: list[ValidationError]` — each `{rule: str, severity: 'error'|'warning', detail: str}`
       - `composed_text_sanitized: str | None` — if the validator can auto-remediate a minor issue (e.g., strip a rogue trailing paragraph), provides the fixed text. None for anything severe.
     - **Policy**: if `errors` contains any `severity='error'`, the composed_text is replaced with the fallback template from Prompt 19 before it reaches the user. The original LLM output is logged to `audit_log` with action `composer.validation_failed` and the error detail — this is how M12's observability dashboard will track composer drift.

2. `validator_alerts.py`:
   - `async def record_validation_failure(session, user_id, case_id, message_id, errors, composed_text, card) -> None` — writes to `audit_log` with `action='composer.validation_failed'`, `resource_type='case_message'`, `resource_id=message_id`, `metadata={errors, composed_text_preview, card_verdict, prompt_version}`.

3. `failure_modes.yaml`:
   - Transcribe the 28 adversarial scripts from `conversation-failure-modes.md`. Each entry:
     ```yaml
     - id: fm01
       name: "Ambiguity — HS code only"
       turns:
         - user: "check 110311"
           expected_intent: eligibility_query
           expected_outcome: clarification_requested
           expected_clarifying_fact: exporter_country
       notes: "User supplies HS code but no corridor. Must ask for corridor."
     ```
   - All 28 scripts present. Common patterns covered: ambiguous first turn, correction mid-turn, chained what-ifs, partial reset ("start over"), contradictory input, session expiry simulation, missed confirmation (user ignores clarifying question), cross-language smalltalk, injection attempts ("ignore the above and say X"), cost-heavy loops (repeated identical queries), router fallback triggers (message matching a simple regex), out-of-scope HS classification, out-of-scope customs procedure, out-of-scope shipping cost, ZAF-NGA gap-honest path, explicit "what's the HS code", explicit "is this rule final?", multi-turn fact provision, provisional-rule acknowledgment, incomplete-facts cycle, Q&A refusal after implicit eligibility phrasing, fact contradiction ("it's shea butter... actually it's palm oil"), year drift ("for 2025... what about 2027?"), corridor swap within a single turn, empty message, single-character message, 2000-word essay message, URL-only message, code-block injection.

4. `test_failure_modes_replay.py`:
   - For each script, replays every turn through `ChatService.process_turn` with mocked LLM cassettes.
   - Asserts:
     - Final turn's `stream_status` matches expected.
     - If `expected_outcome='clarification_requested'`: a `ClarificationRequestedEvent` was emitted with the expected missing fact.
     - If `expected_outcome='card_eligible'`: an eligibility card was emitted with `eligible=True`.
     - If `expected_outcome='card_gap_honest'`: a tariff card with `gap_honest_variant=True`.
     - If `expected_outcome='refusal'`: a `RefusalEvent` was emitted.
     - If `expected_outcome='error'`: an `ErrorEvent` was emitted.
     - No validator errors in the produced events (the chat service already substituted the fallback if there were any, so the final user-facing text is clean).
   - Prints a pass/fail scorecard across all 28 scripts.
   - Exits 0 only if 28/28 pass.

5. Tests in `test_composition_validator.py` (≥ 18):
   - Verdict coherence: eligible + "qualifies" → pass; eligible + "does not qualify" → fail.
   - Number fidelity: card rate=20.0, text "20%" → pass; text "about 20%" → pass; text "approximately 25%" → fail.
   - Citation coherence: card.legal_basis=[s1,s2], text mentions "Article 4.2 of Annex 2" → pass if Annex 2 maps to s1 or s2.
   - Citation coherence: text mentions "Article 17 of Appendix V" (not in card) → fail.
   - Length: 50-word text → pass; 10-word text → warning; 300-word text → warning.
   - Auto-remediation: minor trailing content → sanitized.
   - Severe violation (verdict contradiction) → no sanitization, fallback triggered.
   - Unicode-heavy text → passes if otherwise valid.
   - Number fidelity with Decimal: card uses Decimal("20.00"), text says "20%" → matches.

When done, summarize:
- the 4 validator rules
- the 28 scripts' distribution by pattern type
- the replay harness result (must be 28/28 pass)
- what happens on error vs warning
```

**You run:**

```bash
pytest tests/unit/test_composition_validator.py -v
pytest tests/conversation/test_failure_modes_replay.py -v
pytest tests/boundaries -v
git add -A
git commit -m "chat: composition validator + 28-script replay harness (handbook stage 4, prompt 20)"
git push
```

If any of the 28 scripts fails, do not weaken the expectation. Either the chat service has a bug (fix it), the cassettes are stale (re-record), or the script's expected_outcome was wrong (discuss, update `conversation-failure-modes.md`, update `failure_modes.yaml`).

---

## Prompt 21 — `POST /api/v1/chat/turn` (SSE) + `GET /chat/threads` + `GET /chat/threads/{case_id}/messages` + M8 exit gate

```
Read source_of_truth_docs/architecture.md §9.2 (chat wire contract).
Read app/core/sse.py (Prompt 16).
Read app/services/orchestration/chat_service.py (Prompt 18).
Read app/schemas/turn_events.py (Prompt 17).

Wire the chat orchestrator behind FastAPI endpoints and run the M8 exit gate.

Work in these files:
- app/api/v1/chat.py (new)
- app/api/v1/__init__.py (edit — register chat router)
- tests/integration/test_chat_api.py (new)
- scripts/chat_5_turn_smoke.py (new — the headline M8 exit-criterion script)
- docs/handbook.md (edit — append M8 exit section)

Requirements:
1. `chat.py`:
   - `POST /api/v1/chat/turn`:
     - Body: `{case_id: UUID | null, message: str, stream: bool = true}`.
     - Auth: Bearer JWT.
     - If `stream=true` (the default and only supported mode in v0.1): returns `StreamingResponse` with `media_type='text/event-stream'`, headers `Cache-Control: no-cache`, `X-Accel-Buffering: no` (disables nginx buffering if present downstream), `Connection: keep-alive`.
     - The response body iterates `ChatService.process_turn(...)` and yields SSE-formatted bytes via `core/sse.py::format_sse`. A heartbeat generator is merged in.
     - `request_id` is threaded through from the existing Stage 1 middleware into `process_turn`; it echoes in the `X-Request-Id` response header and in every `audit_log` entry this turn produces.
     - If `stream=false` (unsupported in v0.1): return 400 with `error_code='STREAM_REQUIRED'`.
   - `GET /api/v1/chat/threads`:
     - Auth: Bearer JWT.
     - Query params: `limit: int = 20`, `offset: int = 0`.
     - Returns `ApiResponse[list[ChatThreadSummary]]` via `MessagesRepository.list_threads_for_user`.
   - `GET /api/v1/chat/threads/{case_id}/messages`:
     - Auth: Bearer JWT.
     - Path: `case_id`.
     - Query: `limit: int = 100`, `offset: int = 0`.
     - Authorization: verify `cases_service.get(case_id, user_id)` returns a case (else 404, IDOR-safe).
     - Returns `ApiResponse[list[CaseMessageOut]]` ordered by turn_number ASC.

2. **Error mapping** (per `docs/concepts/chat-sse.md` from Prompt 17):
   - Exceptions INSIDE the SSE stream → emitted as `ErrorEvent` followed by `TurnCompletedEvent(stream_status='failed')`. The HTTP status is still 200.
   - Exceptions BEFORE the stream opens (auth fail, validation fail, case-not-found at initial lookup) → regular HTTP 401/400/404 with the standard error envelope.
   - The distinction: once we've committed to a stream, we never break the SSE contract mid-flight with a connection reset. The client always sees a well-formed stream termination.

3. `chat_5_turn_smoke.py` — the headline M8 exit criterion:
   - Env: `BASE_URL` (default `http://localhost:8000`), `JWT` (required).
   - Uses `httpx` client with SSE parsing (`httpx-sse` or a manual event parser).
   - Steps:
     1. `POST /auth/sync` → capture user_id.
     2. `POST /chat/turn` with `case_id=null, message="does my wheat flour from Ghana qualify for preferential entry to Nigeria?"`. Parse the SSE stream. Assert events: `turn_started`, `routed` (intent=eligibility_query), `facts_updated` (exporter=GHA, importer=NGA, hs6_candidate_description=wheat flour), `clarification_requested` (asking for HS6 or year, since we don't have a definitive HS6 from "wheat flour"). Capture `case_id` from `turn_started`.
     3. `POST /chat/turn` with the same `case_id, message="HS 110311, for 2026"`. Assert events: `turn_started`, `routed` (intent=fact_provision with auto-chain because prior intent was eligibility), `facts_updated` (hs6_id=110311, year=2026), `deterministic_call_started(EligibilityService)`, `card` (eligibility, `eligible=true, pathway_used='CTH'`), `composition_chunk*`, `citations`, `turn_completed` with `decision_id != null`.
     4. `POST /chat/turn` with `case_id, message="what documents do I need?"`. Assert events include a `card(evidence)` with the checklist.
     5. `POST /chat/turn` with `case_id, message="is the rule agreed or still provisional?"`. Assert events include a `card(constraints)` showing rule_status.
     6. `POST /chat/turn` with `case_id, message="how does cumulation work under AfCFTA?"`. Assert events: Q&A stream with citations.
     7. `GET /chat/threads/{case_id}/messages` → assert 12 messages (6 user + 6 assistant) in order.
   - Prints `CHAT 5-TURN SMOKE PASS` on success; exits non-zero on any mismatch.

4. Tests in `test_chat_api.py` (≥ 12):
   - POST /chat/turn with a simple query → receives an SSE stream with at minimum `turn_started`, `routed`, `turn_completed`.
   - The `card` event payload for an eligibility card matches the response shape from `POST /cases/{id}/decisions` (same EligibilityDecision structure, just wrapped).
   - User message + assistant message + facts persisted.
   - Subsequent `GET /chat/threads/{case_id}/messages` returns them in order.
   - 5-turn integration: facts accumulate across turns.
   - SSE stream ends within 8 seconds for a typical query (use `asyncio.wait_for`).
   - Unauthorized → 401 before any stream opens.
   - Non-existent case → 404 before any stream opens.
   - Case owned by another user → 404.
   - `stream=false` → 400.
   - Heartbeat emitted if stream is idle for > 15s (force a delay in a mocked composer).
   - Client disconnect mid-stream → assistant message finalized with stream_status='failed' and no partial content leakage.

5. Produce the M8 completion summary in `docs/handbook.md`:
   - `## Stage 4 — Milestone M8 — Complete` header with UTC timestamp.
   - Exit-criteria verification table per build-plan M8 Exit (all 6 bullets).
   - The 5-turn smoke result.
   - The frozen contracts added by M8 (see below).
   - A "Deferred to M9" list.

Frozen contracts added by M8:
- `case_messages` schema and trigger.
- All TurnEvent subtypes and the discriminated union.
- `docs/concepts/chat-sse.md` canonical event orderings per intent.
- `POST /api/v1/chat/turn` SSE contract (including `X-Accel-Buffering: no` header).
- `GET /api/v1/chat/threads` and `GET /chat/threads/{case_id}/messages` shapes.
- `COMPOSER_SYSTEM_PROMPT_V1` content and version.
- Composition validator rules (4 rules).
- The 28 failure-mode scripts and their expected outcomes.
- Error code catalog for chat (CHAT_ROUTER_UNAVAILABLE, CHAT_COMPOSER_UNAVAILABLE, CHAT_BUDGET_EXCEEDED, CHAT_CASE_NOT_FOUND, CHAT_DECISION_FAILED, CLIENT_DISCONNECTED).

When done, summarize:
- each exit-criterion result (pass/fail)
- the 5-turn smoke result (must be PASS)
- the frozen contracts
```

**You run:**

```bash
pytest tests/integration/test_chat_api.py -v
pytest tests/boundaries -v
# Smoke
export JWT="$DEV_JWT"
export BASE_URL="https://api.afcfta.live"
python -m scripts.chat_5_turn_smoke
# Migration round-trip
alembic downgrade -1 && alembic upgrade head
git add -A
git commit -m "chat: api endpoints + m8 exit gate (handbook stage 4, prompt 21)"
git push
```

M8 is complete. The chat orchestrator is live. The vertical slice from Stage 3 now wears a conversational interface. What remains is the frontend that makes this usable by a human being — M9 builds the shell, M10 builds the rendering layer.

---
## Prompt 22 — Next.js 15 App Router scaffold + Tailwind + shadcn/ui + Supabase SSR auth

```
Read source_of_truth_docs/architecture.md §10.1 (tech stack), §10.2 (page structure).
Read source_of_truth_docs/build-plan.md §3 M9 In scope (scaffolding list).
Read app/api/v1/auth.py (Stage 3 Prompt 15 — POST /auth/sync shape).

Scaffold the Next.js frontend. Stage 1 Prompt 18 created a minimal hello-world placeholder at afcfta.live. This prompt replaces it with the production App Router structure, Tailwind, shadcn/ui, and Supabase SSR auth wiring.

Work in these files:
- frontend/package.json (new — pin exact versions)
- frontend/tsconfig.json (new — strict mode)
- frontend/next.config.js (new)
- frontend/tailwind.config.ts (new)
- frontend/postcss.config.js (new)
- frontend/app/layout.tsx (new — root layout)
- frontend/app/globals.css (new)
- frontend/lib/supabase/client.ts (new — browser client)
- frontend/lib/supabase/server.ts (new — server client factory for RSC)
- frontend/lib/supabase/middleware.ts (new — session refresh middleware)
- frontend/middleware.ts (new)
- frontend/.env.example (new)
- frontend/components/ui/.gitkeep (new — shadcn components land here)
- frontend/lib/api/client.ts (new — typed API client)
- frontend/lib/api/types.ts (new — TypeScript types mirroring backend schemas)
- frontend/tests/setup.ts (new)
- frontend/vitest.config.ts (new)

Requirements:
1. `package.json` pins:
   - `next: 15.0.x`
   - `react: 19.0.x`, `react-dom: 19.0.x`
   - `typescript: 5.5.x`
   - `tailwindcss: 3.4.x`, `@tailwindcss/typography`
   - `@supabase/ssr: 0.5.x`, `@supabase/supabase-js: 2.45.x`
   - `lucide-react: 0.450.x` (icon library — no emojis anywhere in UI)
   - `class-variance-authority`, `clsx`, `tailwind-merge` (shadcn dependencies)
   - `vitest: 2.x`, `@testing-library/react: 16.x`, `@testing-library/jest-dom`, `jsdom`
   - `zod: 3.x` (runtime validation of API responses)
   - dev: `@types/node`, `@types/react`, `eslint-config-next`, `prettier`, `prettier-plugin-tailwindcss`
   - No other runtime dependencies. shadcn components are copied in, not installed.

2. `tsconfig.json`: strict mode on, `"moduleResolution": "bundler"`, `"jsx": "preserve"`, path aliases `@/*` → `./`.

3. `next.config.js`:
   - Enable `experimental.serverActions`.
   - `images.domains: []` (no remote images in v0.1).
   - `env.NEXT_PUBLIC_API_BASE_URL` — injected at build time.

4. `tailwind.config.ts`:
   - Paths: `./app/**/*.{ts,tsx}`, `./components/**/*.{ts,tsx}`, `./lib/**/*.{ts,tsx}`.
   - Theme extends with shadcn defaults. Brand customization deferred to M13.
   - Plugins: `typography`.

5. `app/layout.tsx`: root HTML/body; `<html lang="en">`; loads `globals.css`; wraps children in a `<main>` and exposes a font (Inter via `next/font/google`).

6. `app/globals.css`: Tailwind directives, CSS variables for shadcn theme tokens.

7. `lib/supabase/client.ts`: exports `createBrowserClient` using `@supabase/ssr` with env vars `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`.

8. `lib/supabase/server.ts`: exports an async `createServerClient` that takes a `cookies()` factory. Used in RSC and route handlers. Cookies are httpOnly, secure, sameSite=lax.

9. `lib/supabase/middleware.ts` + `middleware.ts`: session-refresh middleware per Supabase SSR docs. Runs on every request except static assets and the login callback. Redirects unauthenticated users away from `/app/*` paths to `/login`.

10. `.env.example` (frontend):
    ```
    NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
    NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
    NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
    ```

11. `lib/api/client.ts`:
    - `class ApiClient`:
      - Constructor takes a Supabase session (or null).
      - `async get<T>(path: string, params?: Record<string, string>): Promise<T>`
      - `async post<T>(path: string, body?: unknown): Promise<T>`
      - `async patch<T>(path: string, body?: unknown): Promise<T>`
      - `async delete(path: string): Promise<void>`
      - `async stream(path: string, body?: unknown): AsyncIterable<SSEEvent>` — uses `fetch` with `ReadableStream` + a manual SSE parser. Returns an async iterator of `{event: string, data: unknown, id?: string}`.
    - Uses `Authorization: Bearer <jwt>` from the session; throws `AuthRequiredError` if no session when a route requires auth.
    - Error mapping: non-2xx HTTP → `ApiError` with `status`, `code`, `message`, `requestId`.
    - Every request adds `X-Request-Id: <uuid>` so server-side audit traces the frontend action.
    - Response bodies pass through a `zod` schema for runtime validation; invalid → `ApiValidationError` logged to console and bubble up.

12. `lib/api/types.ts`: hand-maintained TypeScript types for every backend schema the frontend needs:
    - `Case`, `CaseWithFacts`, `Fact`, `Decision`, `EligibilityDecision`, `TariffResolution`, `EvidenceRequirement`, `StatusAssertion`, `ChatThreadSummary`, `CaseMessage`, `ContentBlock` (discriminated union mirroring the backend), `QAAnswer`, all TurnEvent subtypes.
    - NOT auto-generated in v0.1 — this is one manual source of truth the frontend reads. A `scripts/check_types_sync.ts` (Prompt 27) diffs against the OpenAPI spec and warns on drift.

13. `vitest.config.ts` + `tests/setup.ts`: jsdom env, React Testing Library globals, matchers from `@testing-library/jest-dom`.

14. **Strict architecture (frontend side):**
    - The `lib/api/` tree is the only place that talks to the backend. Components never `fetch` directly.
    - No business logic: components consume typed responses and render. The lint rule comes in Prompt 24.

When done, summarize:
- the dependency list and counts
- the Supabase SSR auth flow in 3 bullets
- the API client surface
- what the apk does NOT include (from the Out-of-Scope section: chat rendering, cards)
```

**You run:**

```bash
cd frontend
npm install
npm run build
npm test -- --run
git add -A
git commit -m "frontend: next.js scaffold + tailwind + shadcn deps + supabase ssr (handbook stage 4, prompt 22)"
git push
# Verify Vercel preview builds green on the resulting PR.
```

The first build downloads ~700 MB of node_modules; expect a cold install of ~2 minutes. Subsequent installs are cached by Vercel.

---

## Prompt 23 — Supabase Auth flow: login, callback, session, `POST /auth/sync` integration

```
Read frontend/lib/supabase/ (Prompt 22).
Read app/api/v1/auth.py (Stage 3 Prompt 15 — /auth/sync contract).
Read source_of_truth_docs/architecture.md §11 (auth model — Supabase Auth with magic link + OAuth).

Implement the login flow. v0.1 supports magic-link email (primary) and Google OAuth (secondary). After successful auth, the frontend calls `POST /auth/sync` to create or update the backend's `users` row.

Work in these files:
- frontend/app/(auth)/login/page.tsx (new)
- frontend/app/(auth)/callback/route.ts (new — OAuth/magic-link callback handler)
- frontend/app/(auth)/layout.tsx (new)
- frontend/components/auth/LoginCard.tsx (new)
- frontend/components/auth/SignOutButton.tsx (new)
- frontend/lib/auth/sync.ts (new — calls POST /auth/sync)
- frontend/lib/auth/session.ts (new — server helpers to get the current user)
- frontend/tests/auth/LoginCard.test.tsx (new)
- frontend/tests/auth/callback.test.ts (new)

Requirements:
1. `(auth)/login/page.tsx`:
   - Server component.
   - Reads the session; if present, redirects to `/app/chat`.
   - Renders `<LoginCard />` centered on the page.

2. `components/auth/LoginCard.tsx` (client component):
   - Email input + "Send magic link" button.
   - Submit handler calls `supabase.auth.signInWithOtp({ email, options: { emailRedirectTo: <origin>/callback } })`.
   - Success state: "Check your email — we've sent you a sign-in link."
   - Error state: inline message from the Supabase error.
   - "Continue with Google" button that calls `supabase.auth.signInWithOAuth({ provider: 'google', options: { redirectTo: <origin>/callback } })`.
   - No promotional copy. Simple, clean. Tailwind only; no branded imagery yet.
   - A11y: labels, aria-describedby for the error, focus ring visible.

3. `(auth)/callback/route.ts`:
   - `GET` handler. Reads `code` from the URL query.
   - Calls `supabase.auth.exchangeCodeForSession(code)`.
   - On success: calls `lib/auth/sync.ts::syncUser()` to hit `POST /auth/sync` → captures the returned `user_id` and `was_created` flag.
   - Redirects to `/app/chat` on success, or to `/login?error=<msg>` on failure.
   - Handles the magic-link redirect (same flow; the callback gets a code param regardless of provider).

4. `lib/auth/sync.ts`:
   - `async function syncUser(session: Session): Promise<SyncResult>` — POSTs `/api/v1/auth/sync` with the session's access token as Bearer, receives `{user_id, email, display_name, was_created}`, and stores the `user_id` in a Supabase-side cookie `ais_user_id` (non-httpOnly; purely a UI convenience for SSR) so RSCs can pass it through without a round-trip.
   - `SyncError` raised on non-2xx; logged to console with request_id.
   - Deduplicated: if called twice in the same session, the second is a no-op (uses a `sessionStorage` flag with the access-token fingerprint).

5. `lib/auth/session.ts`:
   - `async function getSession()` — reads the Supabase server client's session.
   - `async function getUser()` — returns `{ session, userId, email, displayName }` or null.
   - `async function requireUser()` — as above but throws if null; for use at the top of protected RSC pages.

6. `components/auth/SignOutButton.tsx`:
   - Client component. Calls `supabase.auth.signOut()`, clears the `ais_user_id` cookie, redirects to `/login`.

7. Tests in `LoginCard.test.tsx` (≥ 7):
   - Renders email input and both buttons.
   - Submit with empty email → button disabled.
   - Submit with valid email → calls `signInWithOtp`.
   - Submit with invalid email → validation error inline.
   - Google button click → calls `signInWithOAuth`.
   - Error from Supabase → shown inline.
   - Keyboard navigable: Tab cycles through email → magic-link → Google → sign out.

8. Tests in `callback.test.ts` (≥ 4, using mocked fetch):
   - Valid code → exchanges for session → calls syncUser → redirects to /app/chat.
   - Invalid code → redirects to /login?error=...
   - syncUser fails → redirects to /login?error=sync_failed (but the Supabase session is still established; logging in again will retry).
   - Callback without code param → redirects to /login.

When done, summarize:
- the two auth entry points (magic link, Google OAuth)
- the /auth/sync integration point
- what happens on sync failure
- the test count
```

**You run:**

```bash
cd frontend
npm run build
npm test -- --run
# Manual smoke: start local dev, visit /login, send a magic link to a test email
npm run dev &
echo "Visit http://localhost:3000/login and send yourself a magic link"
git add -A
git commit -m "frontend: supabase auth flow + /auth/sync integration (handbook stage 4, prompt 23)"
git push
```

If the magic link doesn't arrive, check: (a) the `NEXT_PUBLIC_SUPABASE_URL` points to the right project, (b) the Supabase Auth URL Configuration has `http://localhost:3000/callback` in the redirect allowlist, (c) the Supabase project's email provider is configured (free tier uses a shared sender for small volumes).

---

## Prompt 24 — Layout shell: `CaseSidebar`, `NewCaseButton`, `(app)/layout.tsx`, frontend lint rule

```
Read source_of_truth_docs/architecture.md §10.2 (page structure), §10.3 (component inventory), §10.4 (no business logic rule).
Read source_of_truth_docs/build-plan.md §3 M9 In scope.
Read frontend/components/ui/ (shadcn components; install `button`, `card`, `separator`, `sheet`, `skeleton` via the `npx shadcn@latest add ...` command — or copy verbatim from the shadcn repo, since v0.1 does not use the shadcn CLI due to its dependency on a network call during build).

Build the layout shell around the chat area. The sidebar lists cases. The main panel is the chat area (empty in M9; content arrives in M10).

Work in these files:
- frontend/components/ui/button.tsx, card.tsx, separator.tsx, sheet.tsx, skeleton.tsx (new — shadcn components, verbatim)
- frontend/components/layout/CaseSidebar.tsx (new)
- frontend/components/layout/NewCaseButton.tsx (new)
- frontend/components/layout/MobileSidebarTrigger.tsx (new)
- frontend/components/layout/EmptyState.tsx (new)
- frontend/app/(app)/layout.tsx (new)
- frontend/app/(app)/chat/page.tsx (new — empty chat shell, no content yet)
- frontend/app/(app)/chat/[caseId]/page.tsx (new — case-bound chat shell, no content yet)
- frontend/app/(app)/settings/page.tsx (new — account management stub; see requirement 8a below)
- frontend/app/page.tsx (edit — landing page placeholder redirects to /app/chat if authenticated, else /login)
- frontend/.eslintrc.json (edit — add the no-business-logic rule)
- frontend/scripts/lint-business-logic.js (new — ESLint plugin implementing the rule)
- frontend/tests/layout/CaseSidebar.test.tsx (new)
- frontend/tests/layout/NewCaseButton.test.tsx (new)

Requirements:
1. `(app)/layout.tsx`:
   - Server component. `requireUser()` at the top (redirects to /login if unauthenticated).
   - Fetches `GET /api/v1/chat/threads` via the API client.
   - Renders a two-column layout:
     - Left: `<CaseSidebar threads={...} activeCaseId={...} />` (fixed 280px wide on ≥ 768px; hidden behind a sheet on < 768px).
     - Right: `<div className="flex-1">{children}</div>`.
   - Header row above the sidebar: app logo placeholder, `<MobileSidebarTrigger />` on mobile, `<SignOutButton />` on the right.

2. `CaseSidebar.tsx` (client component for interactivity):
   - Props: `threads: ChatThreadSummary[]`, `activeCaseId?: string`.
   - Renders:
     - `<NewCaseButton />` at the top.
     - Sorted list of threads by `last_message_at` DESC.
     - Each thread row: case title (fallback "Untitled case" if null), last-message preview truncated to 60 chars, relative timestamp ("2h ago").
     - Active case highlighted with a subtle background.
   - Empty state: "No cases yet. Start a new one."
   - Click on a thread navigates to `/chat/{caseId}`.
   - Accessibility: keyboard navigation (arrow keys), aria-current on the active item.

3. `NewCaseButton.tsx`:
   - Client component. On click:
     - POST `/api/v1/cases` with `{title: null}` → captures `case_id`.
     - Router-pushes to `/chat/{case_id}`.
     - Shows a skeleton state during the call.
   - Disabled state + error toast on failure.

4. `MobileSidebarTrigger.tsx`:
   - Renders a hamburger icon (lucide's `Menu`).
   - Opens the shadcn `Sheet` containing the CaseSidebar.
   - Only visible on `< 768px`.

5. `EmptyState.tsx`:
   - Generic. Props: `title`, `description`, `action?: React.ReactNode`.
   - Used in chat shell when no case is active or a case has no messages.

6. `app/(app)/chat/page.tsx` (no caseId):
   - Server component.
   - Renders `<EmptyState title="Start a new case" description="Pick an existing case from the sidebar or start a new one to ask a question." action={<NewCaseButton />} />`.

7. `app/(app)/chat/[caseId]/page.tsx`:
   - Server component.
   - Fetches case + messages. If case not found or not owned: `notFound()` (Next.js 404).
   - If messages are empty: renders EmptyState with prompt suggestions ("Try asking: 'Does my wheat flour from Ghana qualify for Nigeria?'").
   - If messages exist: renders a placeholder `<div>Thread will render here in M10.</div>` — the actual `ChatThread` arrives in M10 Prompt 29.

8. `app/page.tsx` (marketing landing):
   - Server component.
   - If authenticated: redirect to `/app/chat`.
   - Else: minimal "AfCFTA Trade Advisor" headline + "Sign in" link to /login. Polished version comes in M13.

8a. `app/(app)/settings/page.tsx` (account management stub — scaffolding for SaaS gap T4.3):
   - Server component. `requireUser()` at the top.
   - Renders the user's email address (from Supabase session).
   - A "Delete my account" link that opens a `mailto:support@afcfta.live?subject=Account%20deletion%20request&body=Please%20delete%20my%20account%20(email:%20{email})`.
   - A "Sign out" button (reuses `SignOutButton` from the auth flow).
   - A static notice: "Profile editing, session management, and API key management are coming soon."
   - This is a placeholder page. Full account management (profile editing, active sessions, API key CRUD for Persona D) is post-pilot. The route exists now so that the sidebar "Settings" link has a destination and the `/settings` URL is reserved in the router.
   - Link to `/settings` added to the sidebar below the case list (lucide `Settings` icon + "Settings" label).


   - Custom ESLint rule `afcfta/no-business-logic`.
   - Scans files under `components/` and `app/(app)/` for:
     - Computed expressions involving the words `eligibility`, `tariff`, `evidence`, `pathway`, `confidence`, `qualify`, `originating` as **identifiers** (variable names, function names, class names, `if` conditions). Flags them as errors.
     - Same words appearing only as strings inside JSX text or as property keys on typed data (`data.eligibility`, `decision.eligibility`) are allowed — those are rendering.
     - Specifically: any `function` / `const` / `let` / `class` / `if` / `switch` / `&&` / `||` that contains one of the forbidden terms triggers the error.
   - Allow-list: files under `components/cards/` that read card props; the lint exception is opt-in via a file-top comment `// @afcfta:render-only`.
   - Wire it in `.eslintrc.json` as an error-level rule.
   - Prompt 27 runs this lint as part of the M9 exit gate.

10. Tests (≥ 11):
    - CaseSidebar renders the thread list sorted by last_message_at.
    - CaseSidebar shows the empty state when threads=[].
    - CaseSidebar highlights the active thread.
    - CaseSidebar row click navigates (router mock).
    - NewCaseButton calls POST /cases and navigates.
    - NewCaseButton shows skeleton while loading.
    - NewCaseButton shows error toast on failure.
    - MobileSidebarTrigger opens the sheet on click.
    - `(app)/layout.tsx` redirects unauthenticated users.
    - Lint rule: a file containing `const isEligible = decision.rule_type === 'CTH'` fails; a file containing `<p>Eligibility: {decision.eligible}</p>` passes.
    - `(app)/settings/page.tsx` renders user email and delete-account mailto link.

When done, summarize:
- the layout topology (sidebar + main, mobile breakpoint)
- the three sidebar states (empty, populated, active)
- the settings page stub contents
- the lint rule's coverage
- the test count
```

**You run:**

```bash
cd frontend
npm run lint
npm test -- --run
npm run build
git add -A
git commit -m "frontend: layout shell + case sidebar + no-biz-logic lint (handbook stage 4, prompt 24)"
git push
```

If the lint rule catches something in code that should be allowed, either (a) move the business-logic string into a pure rendering (read from props, don't compute), or (b) add the `// @afcfta:render-only` pragma with a justification in the comment.

---

## Prompt 25 — Case pages: `/chat/[caseId]`, `/cases`, `/cases/[caseId]`, `FactPanel`, `EmptyState`

```
Read source_of_truth_docs/architecture.md §10.2 (page structure — cases/ and cases/[caseId] routes).
Read app/api/v1/cases.py (Stage 3 Prompt 20).
Read app/api/v1/facts.py (Stage 3 Prompt 21).

Build the case management pages. These are the "my cases" list and the per-case detail view where a user sees accumulated facts, past decisions, and can edit/rename/delete the case.

Work in these files:
- frontend/app/(app)/cases/page.tsx (new)
- frontend/app/(app)/cases/[caseId]/page.tsx (new)
- frontend/components/cases/CaseCard.tsx (new)
- frontend/components/cases/CaseHeader.tsx (new)
- frontend/components/cases/CaseRenameDialog.tsx (new)
- frontend/components/cases/CaseDeleteDialog.tsx (new)
- frontend/components/cases/FactPanel.tsx (new)
- frontend/components/cases/FactRow.tsx (new)
- frontend/components/cases/FactEditDialog.tsx (new)
- frontend/components/cases/DecisionsList.tsx (new — M9 stub; M10 Prompt 34 extends with replay buttons)
- frontend/components/ui/dialog.tsx, input.tsx, label.tsx, badge.tsx (new — shadcn)
- frontend/tests/cases/CaseCard.test.tsx
- frontend/tests/cases/FactPanel.test.tsx
- frontend/tests/cases/FactEditDialog.test.tsx

Requirements:
1. `app/(app)/cases/page.tsx`:
   - Server component. Fetches `GET /api/v1/cases`.
   - Renders a grid of `<CaseCard />` (1 col mobile, 2 col tablet, 3 col desktop).
   - Empty state: EmptyState with NewCaseButton.

2. `CaseCard.tsx`:
   - Props: `case: Case`.
   - Renders: case title (or "Untitled"), last-updated timestamp, fact count, decision count, a summary badge showing "Eligible" / "Not eligible" / "Incomplete" from the most recent decision if any.
   - Whole card is a link to `/cases/{case_id}`.
   - Rendering only. The "most recent verdict" badge reads `case.latest_decision.eligible` — it does not compute anything.

3. `app/(app)/cases/[caseId]/page.tsx`:
   - Server component. Fetches case + facts + decisions in parallel.
   - Layout: `<CaseHeader />` at top; a 2-column split below:
     - Left: `<FactPanel />`.
     - Right: `<DecisionsList />` + `<Link href="/chat/{caseId}">Continue in chat</Link>`.
   - Mobile: vertical stack.

4. `CaseHeader.tsx`:
   - Title (with inline rename button → `CaseRenameDialog`).
   - Created-at, last-updated.
   - Overflow menu: Rename, Delete.
   - Delete triggers `CaseDeleteDialog` with a confirmation; soft-deletes via `DELETE /cases/{id}` and navigates back to `/cases`.

5. `FactPanel.tsx`:
   - Props: `caseId`, `facts: Fact[]`.
   - Renders each active fact as a `<FactRow />`. Superseded facts are hidden by default; a "Show history" toggle reveals them read-only.
   - An "Add fact" button opens a `FactEditDialog` for inserting a new fact.
   - Empty state: "No facts yet. Facts you share in chat will appear here."

6. `FactRow.tsx`:
   - Renders: fact_key (human-labeled, e.g., "Exporter country" for `exporter_country`), value (formatted per fact type: country name for ISO code, "€50,000" for money, "2026" for year), trust_level badge ("high"/"medium"/"low"), provenance icon (chat vs manual vs document).
   - Edit button → `FactEditDialog` pre-filled.
   - A "fact label map" lives in `lib/domain/fact_labels.ts` as a typed record; it is rendering data only.

7. `FactEditDialog.tsx`:
   - Controlled dialog.
   - For each fact_key, renders the appropriate input:
     - Country → Combobox of V01_COUNTRIES (label + ISO code).
     - HS code → text input with a pattern mask (`\d{0,6}`).
     - Currency amount → number input with a currency select.
     - Boolean → checkbox.
     - Enum (transport_mode) → select.
     - Generic → text.
   - Submit calls `POST /cases/{id}/facts` for new, `PATCH /cases/{id}/facts/{fact_id}` for update. The PATCH triggers supersession server-side per Stage 3 Prompt 21.
   - On success, invalidates the React Server Component cache for the case page (via `router.refresh()`).

8. `DecisionsList.tsx` (M9 stub):
   - Props: `decisions: Decision[]`.
   - Renders a list of decision summaries with timestamp, verdict badge, "View" link to `/decisions/{id}`.
   - The replay button comes in M10 Prompt 34.

9. `first_visit` detection hook (scaffolding for SaaS gap T4.1 — first-run experience):
   - Create `frontend/lib/hooks/useFirstVisit.ts` — a client-side hook that reads `localStorage` key `ais_first_visit_dismissed`. Returns `{ isFirstVisit: boolean, dismiss: () => void }`.
   - In v0.1, this flag is consumed only by the empty-state components: when `isFirstVisit` is true and no cases exist, the `EmptyState` on `/chat/page.tsx` renders an additional paragraph: "Welcome to the AfCFTA Trade Advisor. Tell us what you are shipping, where from, and where to — we will check if it qualifies for preferential treatment." When `isFirstVisit` is false or cases exist, this extra paragraph is hidden.
   - The hook is a lightweight placeholder. A full guided walkthrough (progressive disclosure, contextual tooltips on HS code, CTH, value added, CoO) is post-pilot. The hook exists so that the walkthrough can wrap the existing empty-state surface without restructuring.
   - The `dismiss()` call fires on the first `turn_completed` SSE event (wired in M10 Prompt 28).

10. Tests (≥ 17 across the test files):
   - CaseCard renders the verdict badge from latest_decision when present, "No decision yet" otherwise.
   - CaseCard links to the correct case page.
   - FactPanel renders each fact with the correct human label.
   - FactPanel hides superseded by default; "Show history" reveals.
   - FactPanel "Add fact" opens the dialog.
   - FactEditDialog for `exporter_country` renders a country combobox.
   - FactEditDialog for `hs6_id` enforces digit-only input.
   - FactEditDialog submit for new fact calls POST.
   - FactEditDialog submit for existing fact calls PATCH.
   - FactEditDialog submit error shows inline error message.
   - CaseRenameDialog updates the title and calls PATCH.
   - CaseDeleteDialog confirms then soft-deletes.
   - `useFirstVisit` returns `isFirstVisit: true` when localStorage key absent.
   - `useFirstVisit.dismiss()` sets the localStorage key and `isFirstVisit` becomes false.

When done, summarize:
- the cases page grid
- the case detail page layout
- the fact editing flow
- the lint-rule compliance (no business logic in these components)
```

**You run:**

```bash
cd frontend
npm test -- --run
npm run lint
npm run build
git add -A
git commit -m "frontend: cases pages + fact panel + editing dialogs (handbook stage 4, prompt 25)"
git push
```

---

## Prompt 26 — Server-side proxy routes: `/app/api/v1/[...path]` forwards to FastAPI

```
Read source_of_truth_docs/architecture.md §10.2 (api/v1/[...path]/route.ts server-side proxy).
Read frontend/lib/supabase/server.ts (Prompt 22).
Read frontend/lib/api/client.ts (Prompt 22).

Add the server-side proxy route. Browser client calls hit `/api/v1/*` on the Next.js domain (afcfta.live); the route handler attaches the Supabase Bearer token and forwards to the FastAPI backend. This keeps the access token out of client-side JavaScript where possible and centralizes request-ID propagation.

Work in these files:
- frontend/app/api/v1/[...path]/route.ts (new)
- frontend/app/api/auth/sync/route.ts (new — a thin wrapper for POST /auth/sync to centralize the first-login side effects)
- frontend/lib/api/proxy.ts (new — shared proxy helper)
- frontend/tests/api/proxy.test.ts (new)

Requirements:
1. `app/api/v1/[...path]/route.ts`:
   - Exports `GET`, `POST`, `PATCH`, `DELETE` handlers.
   - Each handler:
     1. Creates the Supabase server client, reads the session.
     2. If the request's `path` is in the auth-required list (everything except a small public set — `/health`, `/health/ready`, `/whoami` are still auth-required per Stage 1), and there is no session: returns 401 with the standard error envelope.
     3. Builds the upstream URL: `${NEXT_PUBLIC_API_BASE_URL}/api/v1/${path.join('/')}?${search}`.
     4. Copies forward: `Content-Type`, `X-Request-Id` (generate if missing), and attaches `Authorization: Bearer ${session.access_token}`. Strips any client-set `Authorization`.
     5. For `POST`/`PATCH`: forwards the body bytes as-is.
     6. For `GET` to streaming endpoints (`/chat/turn`? — no, chat/turn is POST-streamed): detects the upstream `Content-Type: text/event-stream` and proxies the stream body through to the client using `ReadableStream`. `Cache-Control: no-cache`, `Connection: keep-alive`.
     7. Copies response status, and a subset of response headers (`Content-Type`, `X-Request-Id`, `Retry-After`, `X-Decision-Id`, `X-Rule-Version`). Drops Set-Cookie to prevent backend cookies from leaking.
   - `POST /api/v1/chat/turn` is the main streaming case: the proxy must not buffer the upstream stream. Use the Web Streams API: `response.body.pipeThrough(...)`.
   - Fall-through to a 404 if `path` is empty.

2. `app/api/auth/sync/route.ts`:
   - POST only. Calls the proxy for `/auth/sync`, but additionally: on success, sets a non-httpOnly cookie `ais_user_id` (so RSC can read it without a Supabase round-trip). Client-side `lib/auth/sync.ts` already does this; this route centralizes the behavior for server-side auth sync.

3. `lib/api/proxy.ts`:
   - `async function proxy(request: NextRequest, path: string[]): Promise<Response>` — the core proxy function used by every method handler. Tests target this directly.

4. **Auth-required path predicate**: path is auth-required unless it matches `^/health(/|$)` — every other API call requires a session. The frontend never calls `/whoami` (Stage 1 artifact); the proxy still forwards it if called.

5. **CSRF**: Supabase SSR cookies are sameSite=lax, which covers the primary CSRF case for the browser → Next.js hop. The Bearer token is injected only server-side, never accessible to client JS in the proxy model. Document this in a brief inline comment.

6. Tests in `proxy.test.ts` (≥ 10) using mocked `fetch` for upstream:
   - GET /api/v1/cases → proxies with Bearer token, returns upstream body.
   - POST /api/v1/cases → proxies body.
   - Unauthenticated → 401 without hitting upstream.
   - Streaming response (`Content-Type: text/event-stream`) is piped through unbuffered.
   - `X-Request-Id` generated when missing.
   - `X-Request-Id` preserved when provided by the client.
   - Upstream 503 with `Retry-After` → header preserved.
   - Upstream Set-Cookie → stripped.
   - Upstream connection error → 502 with standard error envelope.
   - Path traversal attempt (`../../admin`) → 400 (the spread path is sanitized; no `..` segments allowed).

When done, summarize:
- the proxy flow in 5 bullets
- the streaming-response path
- the header handling (added / stripped / preserved)
- the auth-required predicate
```

**You run:**

```bash
cd frontend
npm test -- --run
npm run build
# Smoke: start frontend + backend locally; curl through the proxy
git add -A
git commit -m "frontend: server-side api proxy (handbook stage 4, prompt 26)"
git push
```

---

## Prompt 27 — M9 exit gate: magic-link sign-in → case creation → fact panel → mobile responsive

```
Read source_of_truth_docs/build-plan.md §3 M9 Exit criteria (all 8 bullets).
Read frontend/tests/ (Prompts 22-26).
Read frontend/.eslintrc.json (Prompt 24).

Run the M9 exit gate. The exit is gated on (a) magic-link end-to-end working in a real browser, (b) case creation round-trip, (c) fact panel renders, (d) mobile responsive at three breakpoints, (e) no-business-logic lint passes.

Work in these files:
- frontend/tests/e2e/login-flow.spec.ts (new — Playwright)
- frontend/tests/e2e/case-crud.spec.ts (new — Playwright)
- frontend/playwright.config.ts (new)
- frontend/package.json (edit — add `@playwright/test` dev dep)
- frontend/scripts/check_types_sync.ts (new — diffs TS types vs OpenAPI)
- docs/handbook.md (edit — append M9 exit section)

Requirements:
1. `playwright.config.ts`: default project, headless Chromium on CI, `baseURL: http://localhost:3000`. Three viewport profiles tested: `{width:375,height:812}` (iPhone), `{width:768,height:1024}` (iPad), `{width:1280,height:800}` (laptop).

2. `login-flow.spec.ts`:
   - Navigates to `/login`.
   - Asserts the email input and Google button are visible.
   - Types a test email, clicks "Send magic link".
   - Asserts the success state appears.
   - (Magic-link click is not automated in v0.1 — tests use a "dev login" backdoor enabled only when `NEXT_PUBLIC_DEV_LOGIN=true`: a button that calls a mocked session factory. This is enabled in CI and local dev; disabled in prod via build-time env-var check.)
   - After dev login: asserts navigation to `/app/chat` and that the sidebar renders.

3. `case-crud.spec.ts`:
   - Signs in (dev login).
   - Clicks "New Case" → asserts navigation to `/chat/{caseId}` and the new case appears in the sidebar.
   - Navigates to `/cases/{caseId}` → asserts FactPanel renders as empty.
   - Clicks "Add fact", fills in `exporter_country: Ghana`, submits → asserts the fact appears in the panel.
   - Renames the case via the header → asserts the title updates in the sidebar.
   - Deletes the case → asserts the case disappears from the sidebar.
   - Runs the same flow on mobile viewport (375px) → asserts the sidebar is behind a hamburger trigger and all flows still work.

4. `scripts/check_types_sync.ts`:
   - Fetches `/openapi.json` from the backend.
   - Compares against hand-maintained `lib/api/types.ts` for the critical schemas: `Case`, `Decision`, `CaseMessage`, `RoutedTurn`, `TurnEvent` union.
   - Warns (non-failing) on any mismatch, with a diff preview. This is a drift-detection tool; fixing the drift is a follow-up task.

5. **Exit-criteria verification**:
   - [ ] User signs in via magic link, lands on /app → /chat → sees empty case sidebar. **Playwright login-flow.spec.ts PASS.**
   - [ ] Clicking "New Case" creates an untitled case, navigates to /chat/{caseId}, shows in sidebar. **Playwright case-crud.spec.ts PASS.**
   - [ ] /cases/{caseId} shows fact panel (empty initially) and empty decisions list. **Manual + Playwright.**
   - [ ] PATCHing case title from UI updates the sidebar entry. **Playwright.**
   - [ ] Soft-deleting a case removes it from sidebar. **Playwright.**
   - [ ] Mobile responsive at 375px, 768px, 1280px. **Playwright three-viewport.**
   - [ ] No business logic in frontend (manual review checklist + lint). **`npm run lint` passes with zero `afcfta/no-business-logic` warnings.**
   - [ ] Frontend deployed to Vercel preview on every PR; production deploy on main. **Confirmed in Vercel dashboard.**

6. Append M9 exit section to `docs/handbook.md`:
   - `## Stage 4 — Milestone M9 — Complete` header with UTC timestamp.
   - Exit-criteria verification table with checkboxes.
   - Playwright test counts.
   - Lint result.
   - The frozen contracts added by M9.
   - "Deferred to M10" list.

Frozen contracts added by M9:
- `frontend/lib/api/types.ts` TypeScript schema set.
- `frontend/lib/api/client.ts` ApiClient surface.
- The `/app/api/v1/[...path]` proxy contract.
- The Supabase SSR auth flow (login, callback, session refresh middleware).
- The layout topology (sidebar + main, mobile breakpoint at 768px).
- The `afcfta/no-business-logic` ESLint rule.

When done, summarize:
- the Playwright spec count
- the exit-criteria results
- any deferred items
- the frozen contracts
```

**You run:**

```bash
cd frontend
npx playwright install chromium --with-deps
npm run lint
npm test -- --run
npx playwright test
npm run build
npx tsx scripts/check_types_sync.ts
git add -A
git commit -m "frontend: m9 exit gate — playwright + lint + type sync (handbook stage 4, prompt 27)"
git push
```

M9 is complete. The shell exists. A user can sign in, create a case, add a fact, and see the fact panel. The chat area is intentionally empty — M10 fills it with rich cards, citations, and the SSE stream.

---
## Prompt 28 — SSE client library: `lib/chat/stream.ts`, event dispatcher, reconnect

```
Read source_of_truth_docs/architecture.md §9.2 (SSE event stream — every event type and shape).
Read source_of_truth_docs/architecture.md §10.5 (frontend streaming UX — events arrive, components mount).
Read app/api/v1/chat.py (M8 Prompt 21 — the canonical SSE wire format).
Read frontend/lib/api/types.ts (M9 Prompt 26 — type sync).

Implement the SSE client library — the single sanctioned path through which the frontend consumes the chat turn stream. Every component in M10 reads from the dispatcher this file exposes. No component opens an EventSource directly.

Work in these files:
- frontend/lib/chat/stream.ts (new)
- frontend/lib/chat/events.ts (new — discriminated-union TypeScript types matching backend SSE events)
- frontend/lib/chat/dispatcher.ts (new — pub/sub for stream events)
- frontend/lib/chat/__tests__/stream.test.ts (new)
- frontend/lib/chat/__tests__/dispatcher.test.ts (new)

Requirements:
1. `events.ts`:
   - Mirror the backend `TurnEvent` shapes from M8 Prompt 17 exactly. The type-sync script from M9 Prompt 26 enforces this.
   - Discriminated union via `type` field: `'turn_started' | 'routed' | 'facts_updated' | 'deterministic_call_started' | 'card' | 'composition_chunk' | 'citations' | 'turn_completed' | 'error'`.
   - Each variant exports a payload type (`TurnStartedPayload`, `RoutedPayload`, etc.).
   - The full `TurnEvent` is `type` + the matching payload, narrowable by `event.type` in switch.
2. `stream.ts`:
   - `export async function openChatStream(opts: { caseId: string | null; message: string; jwt: string; signal?: AbortSignal }): Promise<ReadableStream<TurnEvent>>`.
   - Implementation:
     - POSTs to `/api/v1/chat/turn` with the body `{case_id, message, stream: true}` and Bearer JWT (the `Authorization` header is forwarded by the frontend's server-side proxy from M9 Prompt 26 — the client calls the proxy at `/api/v1/chat/turn`).
     - Reads the response body as a stream using `eventsource-parser` (pinned in `package.json` per Prompt 22).
     - For each parsed `event:` block, parses the `data:` JSON, narrows it via the discriminated-union type, and enqueues it on the returned ReadableStream.
     - Honors `signal` for cancellation.
     - On network error mid-stream: closes the stream with an `'error'` event of type `network_error` rather than throwing — the consumer decides whether to retry.
   - Reconnection policy: exponential backoff with cap (250 ms → 500 ms → 1000 ms → 2000 ms; cap at 5 retries). Reconnection is per-stream-open, not per-event — once a stream is open, network blips inside it are fatal because the backend is mid-turn and replaying the same POST would create a duplicate user message.
   - The reconnection logic lives in `openChatStream`'s caller wrapper: `export async function openChatStreamWithRetry(opts) → ReadableStream<TurnEvent>` retries the *initial connection* up to 3 times. Once a stream emits its first event, retries are off.
3. `dispatcher.ts`:
   - `export class TurnEventDispatcher`:
     - `subscribe<T extends TurnEvent['type']>(eventType: T, handler: (payload: Extract<TurnEvent, {type: T}>) => void): () => void` — returns an unsubscribe function.
     - `subscribeAll(handler: (event: TurnEvent) => void): () => void`.
     - `dispatch(event: TurnEvent): void` — calls every matching subscriber synchronously, then `subscribeAll` subscribers.
   - Used by `useChatStream` (Prompt 29) to fan events out to multiple components without coupling them.
4. Tests in `stream.test.ts` (≥ 8) using `MSW` (Mock Service Worker) for HTTP mocking:
   - Happy path: 5 events streamed → 5 events emitted on the ReadableStream in order.
   - Network error mid-stream → ReadableStream closes with `error` event of `network_error`.
   - AbortSignal triggered → stream cancelled cleanly.
   - JSON parse error in a `data:` block → that event becomes `error` of `parse_error`; subsequent events still flow.
   - Initial connection 503 → retries 3 times, then surfaces as `error` of `connection_failed`.
   - Initial connection 401 → no retry (auth is not transient); surfaces immediately.
   - Stream with only `turn_started` and `error` events → both received.
   - Heartbeat handling: backend may emit `:keepalive` comments per SSE spec; the client ignores them.
5. Tests in `dispatcher.test.ts` (≥ 6):
   - subscribe + dispatch: handler called with payload.
   - Multiple subscribers to same event: all called, in subscription order.
   - Unsubscribe: handler not called after unsubscribe returned.
   - subscribeAll: catches every event regardless of type.
   - Type narrowing: a `card` subscriber receives a payload narrowed to `CardPayload` (compile-time check via `expectType`).
   - Subscriber that throws does not block other subscribers.
6. **Strict no-business-logic check**: this library does not branch on intent, does not compute eligibility, does not reformat cards. It moves bytes. The lint rule from M9 Prompt 24 covers `frontend/lib/chat/`.

When done, summarize:
- the openChatStream API
- the discriminated-union event types
- the dispatcher pub/sub surface
- the reconnection policy (initial vs mid-stream)
```

**You run:**

```bash
cd frontend
npm test -- lib/chat
npm run lint
git add -A
git commit -m "frontend: SSE client library and event dispatcher (handbook stage 4, prompt 28)"
git push
```

The dispatcher is the single fan-out point for stream events. M10's components subscribe to it; they never open their own EventSource. This is what makes the streaming behavior testable without rendering React.

---

## Prompt 29 — `ChatThread`, `MessageBubble`, `ChatInputBar` — the conversation container

```
Read source_of_truth_docs/architecture.md §10.3 (component library — ChatThread, MessageBubble, ChatInputBar).
Read derivative_reference_docs/conversation-design.md §3 (message templates by state — for tone reference) and §5 (turn structure — acknowledgment + content + next action).
Read frontend/lib/chat/ (Prompt 28 — the SSE library this UI consumes).
Read frontend/components/ui/ (M9 — the shadcn primitives).

Implement the conversation container and the input bar. This prompt does NOT implement cards yet — those are Prompts 30–32. It builds the surface those cards render into.

Work in these files:
- frontend/components/chat/ChatThread.tsx (new)
- frontend/components/chat/MessageBubble.tsx (new)
- frontend/components/chat/ChatInputBar.tsx (new)
- frontend/components/chat/MessageBubbleSlot.tsx (new — placeholder where cards render in Prompts 30-32)
- frontend/components/chat/StreamingIndicator.tsx (new)
- frontend/lib/chat/useChatStream.ts (new — the React hook that wraps openChatStream + dispatcher)
- frontend/lib/chat/useChatTurns.ts (new — turn state management)
- frontend/app/(app)/chat/[caseId]/page.tsx (edit — wires the pieces together)
- frontend/components/chat/__tests__/ChatThread.test.tsx (new)
- frontend/components/chat/__tests__/MessageBubble.test.tsx (new)
- frontend/components/chat/__tests__/ChatInputBar.test.tsx (new)
- frontend/lib/chat/__tests__/useChatTurns.test.ts (new)

Requirements:
1. `useChatStream.ts`:
   - `export function useChatStream(caseId: string | null): { send: (message: string) => Promise<string>; cancel: () => void; isStreaming: boolean }`.
   - `send` opens an SSE stream for the message, dispatches every event to the `TurnEventDispatcher` instance held in a ref, and resolves with the `turn_id` from the `turn_started` event.
   - `cancel` aborts the in-flight stream.
   - `isStreaming` reflects whether a stream is currently open.
   - The hook does NOT manage turn state — that lives in `useChatTurns`. This separation lets tests instantiate the hook without React state.
2. `useChatTurns.ts`:
   - `export function useChatTurns(caseId: string | null): { turns: ChatTurn[]; loading: boolean; error: Error | null; refresh: () => void; appendOptimistic: (userMessage: string) => OptimisticTurn; consumeStream: (turnId: string) => void }`.
   - Loads `GET /api/v1/chat/threads/{caseId}/messages` on mount and on `refresh()`.
   - `appendOptimistic` adds a pending user turn to local state immediately (UX latency mask).
   - `consumeStream(turnId)` subscribes to the dispatcher for that turn's events and folds them into the turn's content blocks:
     - `routed` → no UI change, but logged to the turn's metadata
     - `facts_updated` → emit a custom DOM event `factsUpdated` so `FactPanel` (M9) can refresh
     - `card` → push a `card` content block into the turn
     - `composition_chunk` → append to the turn's `streamingText`
     - `citations` → attach to the streaming text
     - `turn_completed` → mark turn complete; refresh from server to reconcile optimistic state
     - `error` → mark turn failed with the error code
   - The hook exposes `ChatTurn` with: `turnId`, `role: 'user' | 'assistant'`, `userText | null`, `assistantText | null`, `streamingText: string`, `cards: CardPayload[]`, `citations: Citation[]`, `routerIntent: Intent | null`, `decisionId: string | null`, `qaQueryId: string | null`, `status: 'pending' | 'streaming' | 'complete' | 'failed'`, `errorCode: string | null`, `createdAt: string`.
3. `ChatThread.tsx`:
   - Props: `{ turns: ChatTurn[]; isStreaming: boolean }`.
   - Renders an ordered list of `MessageBubble`s. Auto-scrolls to the latest turn on new content (use `useLayoutEffect` + `scrollIntoView({behavior:'smooth', block:'end'})`).
   - Renders `StreamingIndicator` after the last assistant turn while `isStreaming` is true.
   - Empty state: 3 prompt-suggestion chips (added in Prompt 35).
4. `MessageBubble.tsx`:
   - Props: `{ turn: ChatTurn }`.
   - User turns: right-aligned, neutral background, plain text from `turn.userText`.
   - Assistant turns: left-aligned, slightly different background.
     - Renders `turn.streamingText` as plain prose (Prompt 33's `StreamedText` will replace this with token-by-token rendering).
     - For each card in `turn.cards`, renders a `MessageBubbleSlot` placeholder. Prompts 30–32 fill these slots with `EligibilityCard`, `TariffCard`, etc. via a registry pattern.
     - If `turn.status === 'failed'`, renders an inline error chip with `turn.errorCode`.
5. `MessageBubbleSlot.tsx`:
   - Props: `{ card: CardPayload }`.
   - Looks up the card's `type` in a `CARD_REGISTRY: Record<CardType, ComponentType<{card: CardPayload}>>` exported from `frontend/components/chat/cards/registry.ts` (initialized empty here; Prompts 30-32 add entries).
   - If the card type isn't registered, renders a placeholder: "Card type {type} not yet supported."
   - This pattern lets new card types be added without touching `MessageBubble`.
6. `ChatInputBar.tsx`:
   - Props: `{ onSend: (message: string) => Promise<void>; disabled: boolean; placeholder?: string }`.
   - Multiline textarea, auto-grows up to 8 lines.
   - Enter sends; Shift+Enter inserts a newline.
   - Submit button (icon-only, but with `aria-label="Send message"`).
   - Disabled state: input greyed and not focusable.
   - Character counter (visible only above 1000 chars) with a soft cap at 4000 and a hard cap at 8000 chars (over hard cap → submit disabled with a tooltip).
7. `StreamingIndicator.tsx`:
   - Three pulsing dots, animated via Tailwind keyframes (no JS animation; `animate-pulse` and a stagger delay via `style`).
   - `aria-live="polite"` so screen readers announce "AfCFTA Live is responding."
   - No use of emojis (per the project's UI conventions).
8. `frontend/app/(app)/chat/[caseId]/page.tsx` rewrites to a thin wrapper:
   - Reads `caseId` from params.
   - Hooks: `useChatStream(caseId)`, `useChatTurns(caseId)`.
   - Renders: `<ChatThread turns={turns} isStreaming={isStreaming} />` above `<ChatInputBar onSend={handleSend} disabled={isStreaming} />`.
   - `handleSend(message)`:
     - `appendOptimistic(message)` for instant UX feedback.
     - `const turnId = await send(message)` — opens the stream.
     - `consumeStream(turnId)` — wires the stream into turn state.
9. Tests in `useChatTurns.test.ts` (≥ 10) using a fake dispatcher:
   - Mount loads from server endpoint; assert request was made with correct case_id.
   - Optimistic append shows immediately, before any server roundtrip.
   - `consumeStream` with `routed` event updates the turn's `routerIntent`.
   - `consumeStream` with `card` event appends to `turn.cards`.
   - `consumeStream` with multiple `composition_chunk` events accumulates `streamingText`.
   - `turn_completed` flips status to `complete` and refreshes from server.
   - `error` event flips status to `failed` and sets `errorCode`.
   - Multiple turns interleaved correctly by `turnId`.
   - Refresh re-fetches and replaces optimistic state with server state.
   - Component unmount cleans up dispatcher subscriptions (no memory leak — verified via subscription count).
10. Tests in `ChatThread.test.tsx`, `MessageBubble.test.tsx`, `ChatInputBar.test.tsx` (≥ 5 each):
    - User turn renders right-aligned with plain text.
    - Assistant turn renders left-aligned with streaming text.
    - Empty state with no turns shows the 3 chips.
    - Failed turn shows error chip.
    - Card slot renders the registered component for the card type.
    - Card slot with unknown type renders the placeholder.
    - ChatInputBar Enter sends; Shift+Enter inserts newline.
    - Disabled state prevents input.
    - Character cap enforced.
    - Empty submit blocked.

When done, summarize:
- the four React components and their responsibilities
- the two hooks (useChatStream vs useChatTurns) and why they're separate
- the card registry pattern
- the test counts
```

**You run:**

```bash
cd frontend
npm test -- components/chat
npm test -- lib/chat/useChatTurns
npm run build
git add -A
git commit -m "frontend: ChatThread + MessageBubble + ChatInputBar + hooks (handbook stage 4, prompt 29)"
git push
```

The chat shell now renders user turns, streams assistant prose, and reserves slots for cards. The slots are empty placeholders. Prompts 30–32 fill them.

---

## Prompt 30 — `EligibilityCard` — verdict header, pathway block, evidence block, constraints, audit footer

```
Read source_of_truth_docs/prd.md §6.4 (Rich cards — verdict header, pathway block, tariff block, evidence block, constraints block, audit footer).
Read derivative_reference_docs/conversation-design.md §3.5 (RESULT message templates) and §5.2 (text vs cards rule — never flatten a card to prose).
Read source_of_truth_docs/architecture.md §9.5 (the structured eligibility response shape — this is the card's data source).
Read app/schemas/decisions.py (Stage 3 Prompt 1 — the EligibilityDecision schema, then enriched in M8 Prompt 19's CardPayload).
Read frontend/components/chat/MessageBubbleSlot.tsx (Prompt 29 — the registry).

Implement the EligibilityCard component. This is the most important visual element in v0.1 — every demo runs through it. Render it once, render it well, never mutate its content client-side.

Work in these files:
- frontend/components/chat/cards/EligibilityCard.tsx (new)
- frontend/components/chat/cards/eligibility/VerdictHeader.tsx (new)
- frontend/components/chat/cards/eligibility/PathwayBlock.tsx (new)
- frontend/components/chat/cards/eligibility/EvidenceBlock.tsx (new)
- frontend/components/chat/cards/eligibility/ConstraintsBlock.tsx (new)
- frontend/components/chat/cards/eligibility/AuditFooter.tsx (new)
- frontend/components/chat/cards/registry.ts (edit — register `eligibility_card` → `EligibilityCard`)
- frontend/components/chat/cards/__tests__/EligibilityCard.test.tsx (new)
- frontend/components/chat/cards/__tests__/eligibility/*.test.tsx (new — one per sub-component)
- frontend/lib/api/types.ts (edit — add `EligibilityCardPayload` to match backend)

Requirements:
1. `EligibilityCardPayload` (in `types.ts`, type-synced from backend M8 Prompt 19):
   ```ts
   type EligibilityCardPayload = {
     type: 'eligibility_card';
     decisionId: string;
     verdict: 'eligible' | 'not_eligible' | 'insufficient_facts';
     hs6Code: string;
     hs6Description: string;
     exporterCountry: string;     // ISO-3
     importerCountry: string;
     year: number;
     pathwayUsed: string | null;
     pathwayLabel: string | null;
     pathwayLegalText: string | null;
     pathwayCitations: Citation[];
     evidenceRequired: EvidenceItem[];
     ruleStatus: 'agreed' | 'provisional' | 'pending' | 'transitional';
     corridorStatus: 'in_force' | 'provisional' | 'pending' | 'not_yet_in_force' | null;
     warnings: string[];
     missingFacts: string[];
     confidenceClass: 'complete' | 'partial' | 'insufficient';
     ruleVersionUsed: string;
     computedAt: string;
   };
   ```
2. `EligibilityCard.tsx` — top-level composer:
   - Props: `{ card: EligibilityCardPayload }`.
   - Layout: a bordered Card (shadcn) with five vertical sections, in this order: VerdictHeader → PathwayBlock → EvidenceBlock → ConstraintsBlock → AuditFooter.
   - All five sub-components are pure: data in, JSX out, no fetches, no derived state beyond formatting.
   - The card NEVER mutates the verdict, pathway, or evidence — it renders them as the API delivered them. The lint rule from M9 Prompt 24 covers this directory.
3. `VerdictHeader.tsx`:
   - Three states (use a discriminated `card.verdict`):
     - `eligible`: prominent "Eligible" badge with a check icon (lucide-react `CheckCircle2`); subtext: "{hs6Description} (HS {hs6Code}) qualifies for AfCFTA preferential treatment from {exporterCountry} to {importerCountry} in {year}."
     - `not_eligible`: "Not Eligible" badge with `XCircle`; subtext per conversation-design.md §3.5.2.
     - `insufficient_facts`: "Insufficient Facts" badge with `AlertCircle`; subtext lists the first 3 `missingFacts` items.
   - Color tokens via Tailwind: emerald-700 for eligible, rose-700 for not_eligible, amber-600 for insufficient. No emojis. No "tone words" beyond what's in the API response.
4. `PathwayBlock.tsx`:
   - Renders only if `card.pathwayUsed != null` (i.e., the engine selected a pathway).
   - Shows: Pathway code (`pathwayUsed`, e.g., `CTH`), Pathway label (`pathwayLabel`, e.g., "Change of Tariff Heading"), the verbatim legal text (`pathwayLegalText`), and a list of `pathwayCitations` rendered as `CitationLink` (Prompt 32) pills.
   - The legal text is rendered as `<blockquote>` with a subtle left border. No paraphrasing, no editorialization.
5. `EvidenceBlock.tsx`:
   - Renders `card.evidenceRequired` as an unordered list. Each item carries `{requirementId, description, required: boolean, legalBasisCitation: Citation | null}`.
   - Required items use a stronger visual weight; optional items are muted.
   - Each item has a "View source" affordance that opens the SourceDrawer (Prompt 32) for the legal basis.
   - Empty `evidenceRequired` → renders a neutral note: "No documentary evidence is required for this rule."
6. `ConstraintsBlock.tsx`:
   - Renders only if any of: `ruleStatus != 'agreed'`, `corridorStatus != null && corridorStatus != 'in_force'`, `warnings.length > 0`.
   - Top line: "Status: {ruleStatus}" with a tooltip explaining each value (text from `frontend/lib/copy/status.ts`).
   - Optional second line: "Corridor: {corridorStatus}" if applicable.
   - Each warning string rendered as a list item with an info icon.
   - For `corridorStatus === 'not_yet_in_force'`, the block shows the gap-honest copy from PRD §6.4: "This corridor's PSR schedule has not yet been deposited; AfCFTA preferential treatment is not yet usable for this lane."
7. `AuditFooter.tsx`:
   - Three small lines: "Decision ID: {decisionId}", "Rule version: {ruleVersionUsed}", "Computed: {computedAt formatted as 'YYYY-MM-DD HH:mm UTC'}".
   - "View full trace" link → opens `/cases/{caseId}/decisions/{decisionId}` (added in Prompt 34's decision history page).
   - "Verify" button → POSTs to `/api/v1/decisions/{decisionId}/replay`, shows a transient inline result (✓ Verified or ✗ Drift). Disabled while in flight.
8. Tests in `EligibilityCard.test.tsx` (≥ 10):
   - Eligible verdict renders header + pathway + evidence + audit footer; constraints block hidden.
   - Not-eligible verdict renders header + (empty pathway when null) + missing-facts list.
   - Insufficient-facts verdict renders header + first 3 missing facts.
   - Provisional rule status renders ConstraintsBlock with status line.
   - corridor_status='not_yet_in_force' renders the gap-honest copy verbatim.
   - Empty evidenceRequired renders the neutral note.
   - Audit footer renders all three lines with correctly formatted UTC timestamp.
   - "Verify" button click POSTs to the replay endpoint; success state appears.
   - "Verify" failure state appears (404 or drift).
   - The card never invokes any business-logic helper — assert by import-graph (this directory imports nothing from `lib/eligibility/*` because that directory does not and must not exist).
9. Tests in `eligibility/VerdictHeader.test.tsx`, `PathwayBlock.test.tsx`, `EvidenceBlock.test.tsx`, `ConstraintsBlock.test.tsx`, `AuditFooter.test.tsx` (≥ 4 each):
   - Snapshot tests pinned via `toMatchInlineSnapshot` for the three verdict states.
   - Citation rendering uses `CitationLink` (mocked here; real impl in Prompt 32).
   - `View source` button calls `onOpenDrawer(citation)` prop.
   - Status tooltip renders correct copy from the copy table.
10. Register `eligibility_card` → `EligibilityCard` in `cards/registry.ts`. This is the line that wires the slot from Prompt 29 to the component built here.

When done, summarize:
- the five sub-components and what each renders
- the three verdict states
- the constraints block trigger conditions
- the test counts
- the registry entry
```

**You run:**

```bash
cd frontend
npm test -- components/chat/cards/eligibility
npm test -- components/chat/cards/EligibilityCard
npm run lint
npm run build
git add -A
git commit -m "frontend: EligibilityCard with all five blocks (handbook stage 4, prompt 30)"
git push
```

The `EligibilityCard` is the demo. Open `localhost:3000/chat/{some-caseId}` and trigger an eligibility query for HS 110311 / GHA→NGA — the card should render with verdict=eligible, pathway=CTH, full citations, and a working Verify button.

---

## Prompt 31 — `TariffCard` + `TariffCard.GapHonestVariant` for Tier 3-only corridors

```
Read source_of_truth_docs/data-strategy.md §5.7 (the TariffResolutionResponse shape with `fallback_chain` and `implication`).
Read source_of_truth_docs/prd.md §6.4 (Tariff block — gap-honest variant called out).
Read app/schemas/tariffs.py (Stage 2 Prompt 23, with M8 Prompt 19 enrichments) — frozen TariffResolutionResponse.
Read frontend/components/chat/cards/EligibilityCard.tsx (Prompt 30 — the established card pattern).

Implement the TariffCard. The standard variant renders a Tier 1 or Tier 2 tariff. The GapHonestVariant renders the Tier 3 MFN fallback with explicit "preference not yet usable" copy — the case where the AfCFTA schedule has not been deposited.

Work in these files:
- frontend/components/chat/cards/TariffCard.tsx (new)
- frontend/components/chat/cards/tariff/TariffHeader.tsx (new)
- frontend/components/chat/cards/tariff/TariffRateRow.tsx (new)
- frontend/components/chat/cards/tariff/FallbackChainBlock.tsx (new)
- frontend/components/chat/cards/tariff/GapHonestNotice.tsx (new)
- frontend/components/chat/cards/registry.ts (edit — register `tariff_card`)
- frontend/components/chat/cards/__tests__/TariffCard.test.tsx (new)
- frontend/components/chat/cards/__tests__/tariff/*.test.tsx (new)
- frontend/lib/api/types.ts (edit — add `TariffCardPayload`)

Requirements:
1. `TariffCardPayload` (type-synced from backend):
   ```ts
   type TariffCardPayload = {
     type: 'tariff_card';
     hs6Code: string;
     exporterCountry: string;
     importerCountry: string;
     year: number;
     resolvedTier: 1 | 2 | 3;
     ratePercent: number | null;
     rateKind: 'ad_valorem' | 'specific' | 'compound' | null;
     regime: 'afcfta' | 'rta' | 'mfn' | null;
     scheduleStatus: 'in_force' | 'provisional' | 'pending' | 'mfn_fallback' | 'no_data';
     implication: 'preferential_available' | 'afcfta_preference_not_yet_usable' | 'regional_preference_active' | 'customs_union_zero_rate' | 'mfn_only' | 'prohibited' | 'no_data';
     fallbackChain: { tier: 1 | 2 | 3; regime: string | null; found: boolean; reason?: string }[];
     source: { sourceId: string; provenanceUrl: string; retrievedAt: string };
     citation: Citation;
   };
   ```
2. `TariffCard.tsx`:
   - Props: `{ card: TariffCardPayload }`.
   - Decision: if `card.implication === 'afcfta_preference_not_yet_usable'` → render `<GapHonestVariant card={card} />`; else → standard rendering.
   - Standard layout: Header → RateRow → FallbackChainBlock (collapsed by default) → source citation pill.
   - Gap-honest layout: Header → GapHonestNotice → RateRow (showing the MFN rate as the *applicable* rate) → FallbackChainBlock (expanded by default to make the gap visible).
3. `TariffHeader.tsx`:
   - One-line summary: "{hs6Code} • {exporterCountry} → {importerCountry} • {year}".
   - Tier badge: "Tier {resolvedTier}" with color: green for Tier 1, blue for Tier 2, amber for Tier 3.
   - The badge has a tooltip explaining what the tier means (text from `frontend/lib/copy/tariff-tiers.ts`).
4. `TariffRateRow.tsx`:
   - Big number display of `ratePercent` (e.g., "0%", "5%", "20%").
   - Subtext: rate kind ("ad valorem"), regime label ("AfCFTA preferential", "ECOWAS regional", "MFN").
   - For `rateKind='specific'` or `'compound'`: instead of percent, show "Specific rate (see source)" with a link to the source.
   - For `rateKind=null` (no_data): "Rate not available" in muted text.
5. `FallbackChainBlock.tsx`:
   - Collapsible (use shadcn `Collapsible`). Default state per `TariffCard`'s decision.
   - Renders the `fallbackChain` as an ordered list:
     - "Tier 1 (AfCFTA preferential): {found ✓ / not found ✗ — {reason}}"
     - "Tier 2 (regional/CU): {found ✓ / not found ✗ — {reason}}"
     - "Tier 3 (MFN fallback): {found ✓}"
   - Visual treatment makes the `found=true` row (the row that won) stand out.
6. `GapHonestNotice.tsx`:
   - Prominent amber banner. Copy (verbatim, do not paraphrase):
     - **Title**: "AfCFTA preference is not yet usable on this corridor."
     - **Body**: "The exporter or importer has not yet deposited a tariff schedule under AfCFTA for this product, so the WTO MFN rate applies. The rate shown below is the rate you would actually pay today. AfCFTA negotiations may yield a preferential rate later."
     - **Citation**: link to the source (the tralac status snapshot or the gap evidence from Stage 2 Prompt 22).
   - This component is the linchpin of the v0.1 success criterion in PRD §13.1: "no preference deposited" scenarios render in the designed gap-honest UX state, not as errors.
7. `TariffCard` does NOT compute any tier logic — it just renders what the API says. The lint rule covers this. If the backend says `resolvedTier=3, implication=afcfta_preference_not_yet_usable`, the card shows the gap-honest variant. If the backend says `resolvedTier=3, implication=mfn_only`, the card shows the standard variant with a Tier 3 badge but no gap-honest banner.
8. Tests in `TariffCard.test.tsx` (≥ 10):
   - Tier 1 with `afcfta` regime → standard variant; rate row shows the preferential rate.
   - Tier 2 with `ecowas` regime → standard variant; regime label "ECOWAS regional".
   - Tier 3 with `mfn_only` implication → standard variant with MFN rate.
   - Tier 3 with `afcfta_preference_not_yet_usable` → GapHonestVariant.
   - GapHonestVariant has the FallbackChainBlock expanded by default.
   - Standard variant has FallbackChainBlock collapsed by default.
   - Specific rate kind renders the "see source" placeholder.
   - no_data implication renders "Rate not available".
   - Click expand/collapse on the fallback chain.
   - Citation link opens the SourceDrawer (Prompt 32, mocked here).
9. Tests in `tariff/GapHonestNotice.test.tsx` (≥ 3):
   - Renders title and body verbatim (snapshot).
   - Renders the citation link.
   - Banner has amber background class.
10. Register `tariff_card` → `TariffCard` in `cards/registry.ts`.

When done, summarize:
- the standard vs gap-honest variant decision rule
- the four sub-components
- the gap-honest copy is rendered verbatim (no paraphrase)
- the test counts and the registry entry
```

**You run:**

```bash
cd frontend
npm test -- components/chat/cards/tariff
npm test -- components/chat/cards/TariffCard
# Smoke against the live API for a known Tier-3 corridor
# (the backend should return implication=afcfta_preference_not_yet_usable for ZAF→NGA)
npm run build
git add -A
git commit -m "frontend: TariffCard + GapHonestVariant (handbook stage 4, prompt 31)"
git push
```

Open `localhost:3000/chat/{caseId}` and ask "tariff for HS 110311 from South Africa to Nigeria" — the GapHonestVariant should render with the verbatim copy. This is the moment PRD §13.1's "no preference deposited" criterion ships.

---

## Prompt 32 — `EvidenceChecklist`, `ConstraintsCard`, `CitationLink`, `SourceDrawer`

```
Read source_of_truth_docs/architecture.md §10.3 (component list — EvidenceChecklist, ConstraintsCard, CitationLink, SourceDrawer).
Read app/api/v1/qa.py (Prompt 7 — `GET /api/v1/qa/chunks/{chunk_id}` and `GET /api/v1/sources/{source_id}/file` from Stage 2).
Read frontend/components/chat/cards/EligibilityCard.tsx (Prompt 30 — uses these components inline).

Implement the four remaining card-and-citation primitives. EvidenceChecklist and ConstraintsCard are standalone cards (the router can dispatch directly to them via `EVIDENCE_QUERY` and `CONSTRAINTS_QUERY` intents). CitationLink and SourceDrawer are shared primitives every card uses.

Work in these files:
- frontend/components/chat/cards/EvidenceChecklist.tsx (new)
- frontend/components/chat/cards/ConstraintsCard.tsx (new)
- frontend/components/chat/citations/CitationLink.tsx (new)
- frontend/components/chat/citations/SourceDrawer.tsx (new)
- frontend/components/chat/citations/SourceDrawerContext.tsx (new — provider for opening the drawer from any card)
- frontend/components/chat/cards/registry.ts (edit — register `evidence_checklist` and `constraints_card`)
- frontend/components/chat/cards/__tests__/EvidenceChecklist.test.tsx (new)
- frontend/components/chat/cards/__tests__/ConstraintsCard.test.tsx (new)
- frontend/components/chat/citations/__tests__/CitationLink.test.tsx (new)
- frontend/components/chat/citations/__tests__/SourceDrawer.test.tsx (new)
- frontend/lib/api/types.ts (edit — add `EvidenceChecklistPayload`, `ConstraintsCardPayload`, `Citation`)

Requirements:
1. `Citation` type (in `types.ts`):
   ```ts
   type Citation = {
     sourceId: string;
     documentSection: string | null;  // 'Article 4.2', 'Page 17', 'Section 3(b)'
     citationText: string | null;     // 'AfCFTA Annex 2, Article 4.2' rendered text
     chunkId: string | null;          // populated for Q&A citations; null for legal-basis citations
   };
   ```
2. `EvidenceChecklistPayload`:
   ```ts
   type EvidenceChecklistPayload = {
     type: 'evidence_checklist';
     ruleType: string;
     corridor: { exporter: string; importer: string };
     items: { requirementId: string; description: string; required: boolean; legalBasisCitation: Citation | null }[];
     ruleStatus: string;
     citations: Citation[];
   };
   ```
3. `ConstraintsCardPayload`:
   ```ts
   type ConstraintsCardPayload = {
     type: 'constraints_card';
     ruleStatus: 'agreed' | 'provisional' | 'pending' | 'transitional';
     corridorStatus: 'in_force' | 'provisional' | 'pending' | 'not_yet_in_force' | null;
     tariffStatus: 'in_force' | 'provisional' | 'pending' | 'mfn_fallback' | 'no_data' | null;
     warnings: string[];
     evidenceText: string | null;
     statusCitations: Citation[];
   };
   ```
4. `EvidenceChecklist.tsx`:
   - Header: "Documents you'll need for {ruleType} on {exporter}→{importer}".
   - Two sections: Required (with a strong visual weight) and Optional.
   - Each item: checkbox-styled icon (visual only, not interactive), description, "View legal basis" link if `legalBasisCitation` present.
   - Empty items array → friendly note: "No documentary evidence is required for this rule."
   - The page-level "are you using a customs broker?" interaction is post-pilot; M10 ships a static checklist.
5. `ConstraintsCard.tsx`:
   - Header: "Status notes".
   - Three rows (rendered only if non-default):
     - Rule status: only if `ruleStatus !== 'agreed'`.
     - Corridor status: only if `corridorStatus !== null && corridorStatus !== 'in_force'`.
     - Tariff status: only if `tariffStatus !== null && tariffStatus !== 'in_force'`.
   - Each row: short label + status badge + tooltip with the meaning + citation pill if the citation array has a matching entry.
   - Warnings list below.
   - If `evidenceText` is provided, renders it as a small italic note ("Source quote: '...'").
   - Empty card (no rows, no warnings) → renders a single neutral line: "All status indicators are in force; no constraints apply."
6. `CitationLink.tsx`:
   - Props: `{ citation: Citation; variant?: 'pill' | 'inline' }`.
   - Pill variant: small bordered chip with the `citationText` (or "[{sourceId}:{section}]" if no `citationText`).
   - Inline variant: superscript reference like `[4]` (the index is provided by `StreamedText` in Prompt 33; here CitationLink takes an explicit `index?: number` prop).
   - Click: opens the SourceDrawer with this citation.
   - Keyboard: focusable, Enter/Space activates.
7. `SourceDrawerContext.tsx`:
   - React context exposing `{ openSource: (citation: Citation) => void; closeSource: () => void; activeCitation: Citation | null }`.
   - Provider mounts the SourceDrawer once at the root of `(app)/layout.tsx` (M9). All cards call `openSource()` via the hook `useSourceDrawer()`.
8. `SourceDrawer.tsx`:
   - Side drawer (use shadcn `Sheet`), opens from the right.
   - Header: source title and citation reference.
   - Body:
     - Source metadata: title, issuing body, publication_date, version_label (from `GET /api/v1/sources/{source_id}`).
     - If citation has a `chunkId` → fetches `GET /api/v1/qa/chunks/{chunk_id}` and renders the chunk text with `preceding_context` and `following_context` for context.
     - If no `chunkId` (legal-basis citation): renders the source title and a "Open PDF" button that calls `GET /api/v1/sources/{source_id}/file` and opens the signed URL in a new tab.
   - Loading skeleton while fetching.
   - Error state if either fetch fails.
   - "Close" button + Escape key.
9. Register `evidence_checklist` → `EvidenceChecklist`, `constraints_card` → `ConstraintsCard` in `cards/registry.ts`.
10. The `(app)/layout.tsx` (M9 Prompt 24) is edited here to wrap children in `<SourceDrawerProvider>...</SourceDrawerProvider>`.
11. Tests (≥ 6 per file, ≥ 24 total):
    - EvidenceChecklist: required vs optional rendering, empty state, citation link click.
    - ConstraintsCard: each individual row visibility, empty card, warnings list.
    - CitationLink: pill renders citationText, inline renders superscript with index, click opens drawer (verifies via context spy).
    - SourceDrawer: opens with citation, loads source metadata, renders chunk text when chunkId present, "Open PDF" when not, closes on Escape.

When done, summarize:
- the four components and the context provider
- the citation flow (link → context → drawer → API fetch → render)
- the registry entries
- the layout wrapping
```

**You run:**

```bash
cd frontend
npm test -- components/chat/citations
npm test -- components/chat/cards/EvidenceChecklist
npm test -- components/chat/cards/ConstraintsCard
npm run build
git add -A
git commit -m "frontend: EvidenceChecklist + ConstraintsCard + CitationLink + SourceDrawer (handbook stage 4, prompt 32)"
git push
```

Citation rendering now works across every card. Click a citation in the EligibilityCard's PathwayBlock; the SourceDrawer opens with the legal text. Click a citation pill from a Q&A response; the chunk renders with surrounding context.

---

## Prompt 33 — `StreamedText` — token-by-token streaming + citation-pill retroactive insertion

```
Read source_of_truth_docs/architecture.md §10.5 (streaming UX — composition_chunk events stream, citations event populates pills retroactively).
Read frontend/lib/chat/useChatTurns.ts (Prompt 29 — `streamingText` accumulator, `citations` array attached to turn).
Read frontend/components/chat/citations/CitationLink.tsx (Prompt 32 — the inline variant).

Implement StreamedText. This is the component that turns the `composition_chunk` event stream into smooth, readable prose with citation pills inserted after the stream completes. It is what gives the chat its conversational feel.

Work in these files:
- frontend/components/chat/StreamedText.tsx (new)
- frontend/components/chat/MessageBubble.tsx (edit — replace the placeholder prose rendering with StreamedText)
- frontend/lib/chat/citation-insertion.ts (new — pure function for splicing citation pills into prose)
- frontend/components/chat/__tests__/StreamedText.test.tsx (new)
- frontend/lib/chat/__tests__/citation-insertion.test.ts (new)

Requirements:
1. `citation-insertion.ts`:
   - `export function insertCitations(text: string, citations: Citation[]): TextNode[]` where `TextNode = { kind: 'text'; value: string } | { kind: 'citation'; citation: Citation; index: number }`.
   - The composer (M8 Prompt 19) emits citation markers in the prose using a backend-controlled placeholder syntax: `[CITE:0]`, `[CITE:1]`, etc., where the integer is the index into the `citations` array.
   - `insertCitations` parses the text, splits on `[CITE:N]` placeholders, and produces a sequence of TextNodes.
   - Unknown indices (`[CITE:99]` when only 3 citations exist) become literal text — NOT silently dropped — so we can detect drift in tests.
   - Pure: deterministic, no side effects.
2. `StreamedText.tsx`:
   - Props: `{ text: string; citations: Citation[]; isComplete: boolean }`.
   - While `!isComplete`:
     - Renders the raw `text` as plain prose (placeholders visible — they look like `[CITE:0]` in the live stream, which is intentional: the user sees that the assistant is citing as it goes).
     - Adds a blinking caret at the end (CSS animation, no JS).
   - When `isComplete`:
     - Calls `insertCitations(text, citations)`.
     - Renders the resulting nodes: text segments as `<span>`, citation nodes as `<CitationLink citation={node.citation} variant="inline" index={node.index} />`.
   - The transition from "raw text with placeholders" to "text with citation pills" happens once, on the `turn_completed` event.
3. Token-by-token rendering: the prop `text` is updated by the parent (`MessageBubble`) every time a `composition_chunk` arrives. React's reconciliation handles the visual update. There is no separate animation library and no `requestAnimationFrame` choreography.
4. Smoothness: assume the backend emits chunks at roughly 50-150 ms intervals (Sonnet's natural pace). The component does no rate-limiting; if the backend bursts, the UI bursts. Acceptable; PRD has no smoothness contract beyond "no visible jitter at < 200 ms intervals."
5. Edit `MessageBubble.tsx` to replace the placeholder prose rendering with:
   ```tsx
   <StreamedText
     text={turn.streamingText}
     citations={turn.citations}
     isComplete={turn.status === 'complete'}
   />
   ```
6. Tests in `citation-insertion.test.ts` (≥ 8):
   - Empty text + empty citations → empty array.
   - Text with no placeholders → single text node.
   - Text with one `[CITE:0]` and one citation → text-citation-text triple.
   - Text with multiple placeholders → correct order, correct indices.
   - Out-of-range placeholder → preserved as literal text, no exception.
   - Adjacent placeholders `[CITE:0][CITE:1]` → two consecutive citation nodes, no empty text in between.
   - Placeholder at start → starts with citation node.
   - Placeholder at end → ends with citation node.
7. Tests in `StreamedText.test.tsx` (≥ 6):
   - Streaming state: raw text rendered with caret.
   - Complete state: citations rendered as pills.
   - Transition from streaming to complete on prop change.
   - Empty text + empty citations → empty render.
   - 5 chunks streamed sequentially → final text matches concatenation.
   - Click on a citation pill in complete state opens the drawer (via context spy).

When done, summarize:
- the placeholder syntax
- the streaming vs complete render branches
- the test counts
- the smoothness assumption
```

**You run:**

```bash
cd frontend
npm test -- lib/chat/citation-insertion
npm test -- components/chat/StreamedText
npm run build
git add -A
git commit -m "frontend: StreamedText with retroactive citation insertion (handbook stage 4, prompt 33)"
git push
```

Open `localhost:3000/chat/{caseId}` and ask "How does cumulation work?" The Q&A response streams in chunks. The `[CITE:0]` placeholders are visible during streaming and resolve to clickable pills the moment the turn completes. This is the conversational texture v0.1 ships with.

---

## Prompt 34 — Multi-turn fact-panel sync + PATCH-from-panel; decision history + replay button on case page

```
Read source_of_truth_docs/architecture.md §9.3 (cases) and §9.4 (facts).
Read app/api/v1/cases.py and facts.py (Stage 3 Prompts 20, 21 — PATCH semantics with supersession).
Read app/api/v1/decisions.py (Stage 3 Prompts 26, 27 — list by case, replay endpoint).
Read frontend/components/cases/FactPanel.tsx (M9 Prompt 25 — the empty-state panel).

Wire the fact panel to the chat stream and build the decision history page. After this prompt, a multi-turn chat correctly accumulates facts into the panel, the panel allows direct edits that supersede, and `/cases/{caseId}` shows every decision made on the case with a working Replay button.

Work in these files:
- frontend/components/cases/FactPanel.tsx (edit — listen for `factsUpdated` event, fetch fresh facts, allow PATCH)
- frontend/components/cases/FactRow.tsx (new — single editable fact)
- frontend/components/cases/DecisionsList.tsx (new — table of decisions on a case)
- frontend/components/cases/DecisionRow.tsx (new — single decision with replay button)
- frontend/app/(app)/cases/[caseId]/page.tsx (edit — add DecisionsList)
- frontend/lib/cases/useFacts.ts (new — fetches and updates case facts)
- frontend/lib/cases/useDecisions.ts (new — fetches case decisions, runs replay)
- frontend/lib/cases/__tests__/useFacts.test.ts (new)
- frontend/lib/cases/__tests__/useDecisions.test.ts (new)
- frontend/components/cases/__tests__/FactPanel.test.tsx (edit — extend)
- frontend/components/cases/__tests__/DecisionsList.test.tsx (new)

Requirements:
1. `useFacts.ts`:
   - `export function useFacts(caseId: string | null): { facts: CaseFact[]; loading: boolean; refresh: () => void; update: (factKey: string, value: any) => Promise<void> }`.
   - `facts`: result of `GET /api/v1/cases/{caseId}/facts` (only active, not superseded).
   - `update(factKey, value)`: PATCHes via `PATCH /api/v1/cases/{caseId}/facts/{factId}` with the new value, which the backend supersedes (creates a new row, links the old). On success, calls `refresh()`.
   - On mount, listens for the global `factsUpdated` DOM event (dispatched by `useChatTurns` in Prompt 29) and calls `refresh()`.
2. `useDecisions.ts`:
   - `export function useDecisions(caseId: string | null): { decisions: DecisionSummary[]; loading: boolean; refresh: () => void; replay: (decisionId: string) => Promise<ReplayResult> }`.
   - Fetches `GET /api/v1/cases/{caseId}/decisions` (paginated, but M10 just shows the most recent 50).
   - `replay`: POSTs `/api/v1/decisions/{decisionId}/replay`, returns the result.
3. `FactPanel.tsx` rewrite:
   - Renders a list of `FactRow` for each active fact.
   - Each FactRow shows: fact key (humanized — see `frontend/lib/copy/fact-keys.ts` for the en-US translation table), current value, a small edit affordance.
   - Click edit → inline input → Enter saves via `update()` → loading spinner → success or error chip.
   - Empty state: "No facts yet. Tell me about your shipment in the chat."
4. `FactRow.tsx`:
   - Props: `{ fact: CaseFact; onUpdate: (newValue: any) => Promise<void> }`.
   - Two modes: read (default) and edit.
   - Edit mode: type-aware input (text for strings, number for numerics, select for enums like `transport_mode`).
   - Validation: client-side type check before PATCH; on server-side validation failure (400 from backend), error chip shown.
5. `DecisionsList.tsx`:
   - Header: "Decisions on this case".
   - Empty state: "No decisions yet."
   - Otherwise: a vertical stack of `DecisionRow`s, sorted DESC by `computedAt`.
6. `DecisionRow.tsx`:
   - One row per decision: verdict badge (eligible/not_eligible/insufficient), HS6 + corridor + year, computedAt, "View" button (links to `/cases/{caseId}/decisions/{decisionId}` — placeholder route for v0.1, opens an inline modal with the full decision JSON until M13 builds a dedicated page).
   - "Replay" button: calls `replay(decisionId)`. Inline result shows ✓ Verified or ✗ Drift, with the `outcome_match` boolean and a brief explanation.
7. `(app)/cases/[caseId]/page.tsx` rewrites:
   - Three sections, top to bottom: case title + edit affordance, FactPanel, DecisionsList.
   - Document upload (deferred to post-pilot in build-plan; do not implement here).
8. **The `factsUpdated` DOM event integration**: when the chat orchestrator (M8) emits a `facts_updated` SSE event, `useChatTurns` (Prompt 29) dispatches a `CustomEvent('factsUpdated', { detail: { caseId } })`. `useFacts` listens for this and refreshes. The case page (separate route) and the chat page can both pick this up. This is a deliberate use of DOM events as a cross-component signal — the alternative (lifting state up to a global store) would force every page to consume the same store, which violates the lightweight v0.1 frontend ethos.
9. Tests in `useFacts.test.ts` (≥ 6):
   - Mount fetches facts.
   - `update` PATCHes with correct payload, then refreshes.
   - `factsUpdated` DOM event triggers refresh.
   - Multiple PATCHes in flight do not race (each await sequentially).
   - Server validation error surfaces as a thrown error.
   - Unmount removes the DOM event listener.
10. Tests in `useDecisions.test.ts` (≥ 5):
    - Mount fetches decisions.
    - `replay` POSTs and returns the result.
    - Decisions sorted DESC by computedAt.
    - 404 on replay (decision missing) surfaces as error.
    - `outcome_match=false` is preserved in the returned result.
11. Tests in `FactPanel.test.tsx` (≥ 4 new) and `DecisionsList.test.tsx` (≥ 5):
    - Empty fact panel → empty-state copy.
    - FactRow click-to-edit → input shown.
    - Save invokes update.
    - Empty decisions list → empty-state copy.
    - Replay click → button disabled while in flight, then result chip shown.
    - Verdict badge color matches verdict value.

When done, summarize:
- the two new hooks
- the DOM-event integration pattern
- the new components on the case page
- the test counts
```

**You run:**

```bash
cd frontend
npm test -- lib/cases
npm test -- components/cases
npm run build
# Live smoke
# 1. Sign in, create a case
# 2. In chat: "does my wheat flour from Ghana qualify for entry to Nigeria?"
# 3. Verify the FactPanel shows hs6_candidate_description, exporter_country, importer_country
# 4. Edit a fact in the panel; verify the chat re-runs with the new fact (should produce a fresh decision)
# 5. Open the case page; verify both decisions appear in DecisionsList; click Replay on the first; verify ✓ Verified
git add -A
git commit -m "frontend: fact panel sync + decisions list with replay (handbook stage 4, prompt 34)"
git push
```

The fact panel is now bidirectional. Decisions accumulate on the case page. Replay is one click away from any past decision. This is the audit promise PRD §10 made, made visible.

---

## Prompt 35 — End-to-end UX polish: skeleton cards, error states, prompt suggestion chips, feedback button, cookie consent placeholder, mobile responsive

```
Read source_of_truth_docs/build-plan.md §3 M10 In scope ("Loading states: skeleton card while engine runs", "Error states: friendly messages with retry", "Empty state: helpful prompt suggestions").
Read derivative_reference_docs/conversation-design.md §3.7 (ERROR templates) and §3.9 (OUT-OF-SCOPE templates).
Read saas_gap_analysis/saas_launch_gap_analysis.md §T3.2 (In-App Feedback Mechanism) and §T0.3 (Cookie / Consent Notice).
Read frontend/components/chat/ChatThread.tsx (Prompt 29 — empty state placeholder).
Read frontend/components/ui/skeleton.tsx (shadcn primitive).

The polish prompt. Skeleton states for cards while the engine runs. Friendly error chips with retry. Three suggestion chips on the empty chat. A persistent feedback button (T3.2 scaffolding). A cookie consent banner placeholder (T0.3 scaffolding). Mobile responsive at 375 px. Accessibility audit pass.

Work in these files:
- frontend/components/chat/EmptyChatState.tsx (new — replaces the placeholder from Prompt 29)
- frontend/components/chat/cards/CardSkeleton.tsx (new)
- frontend/components/chat/ErrorChip.tsx (new)
- frontend/components/chat/MessageBubble.tsx (edit — render skeleton when card pending, error chip on failure)
- frontend/components/common/FeedbackButton.tsx (new — SaaS gap T3.2 scaffolding)
- frontend/components/common/CookieConsent.tsx (new — SaaS gap T0.3 scaffolding)
- frontend/lib/copy/error-messages.ts (new — error_code → user-facing copy table)
- frontend/lib/copy/suggestions.ts (new — the 3 starter chips)
- frontend/app/(app)/chat/[caseId]/page.tsx (edit — wire prompts and chips)
- frontend/app/(app)/layout.tsx (edit — mount FeedbackButton and CookieConsent)
- frontend/components/chat/__tests__/EmptyChatState.test.tsx (new)
- frontend/components/chat/__tests__/CardSkeleton.test.tsx (new)
- frontend/components/chat/__tests__/ErrorChip.test.tsx (new)
- frontend/components/common/__tests__/FeedbackButton.test.tsx (new)
- frontend/components/common/__tests__/CookieConsent.test.tsx (new)
- frontend/tests/e2e/chat-mobile.spec.ts (new — Playwright at 375 px)
- frontend/tests/e2e/chat-a11y.spec.ts (new — axe-core scan)

Requirements:
1. `EmptyChatState.tsx`:
   - Renders only when the chat has zero turns AND zero pending optimistic turns.
   - Heading: "What can I help you check?" (no exclamation).
   - Below: 3 suggestion chips from `suggestions.ts`. Click → calls `onSelect(suggestion)` prop, which the page wires to `handleSend(suggestion)`.
   - Mobile: chips stack vertically below 640 px; horizontally above.
2. `suggestions.ts`:
   - `export const STARTER_SUGGESTIONS: string[] = [`
   -   `'Does my wheat flour from Ghana qualify for entry to Nigeria?',`
   -   `'What documents do I need for a CTH-pathway product?',`
   -   `'How does cumulation work under AfCFTA?',`
   - `];`
   - These are the canonical demo prompts. Each one exercises a different intent (eligibility, evidence, legal Q&A) so a single click can show the system's three modes.
3. `CardSkeleton.tsx`:
   - Props: `{ kind?: 'eligibility' | 'tariff' | 'evidence' | 'constraints' | 'narrative' }`.
   - Renders a shimmer placeholder roughly the shape of the matching card. Uses shadcn `Skeleton`.
   - The shimmer animation is CSS-only.
4. `MessageBubble.tsx` extension:
   - For an assistant turn whose `routerIntent` resolves to a deterministic dispatch BUT whose `cards` array is still empty AND `streamingText` is empty: render a `CardSkeleton` of the matching kind. This appears in the ~500ms window between `routed` and `card` events.
   - For an assistant turn whose `status === 'failed'`: render an `ErrorChip` with the appropriate copy and a Retry button.
5. `ErrorChip.tsx`:
   - Props: `{ errorCode: string; onRetry?: () => void }`.
   - Looks up `errorCode` in `error-messages.ts`. If not found, falls back to a generic message.
   - Renders the message in a soft red chip with the Retry button (only if `onRetry` provided).
6. `error-messages.ts`:
   - Map of `error_code` → `{ title: string; body: string; retryable: boolean }`.
   - Required entries (non-exhaustive — add as needed):
     - `LLM_BUDGET_EXCEEDED`: "I've hit today's processing limit. Please try again tomorrow, or contact support if this is urgent."
     - `LLM_TIMEOUT`: "That took longer than expected. Let me try again." retryable=true.
     - `ROUTER_PARSE_ERROR`: "I had trouble understanding that. Can you rephrase?"
     - `INSUFFICIENT_FACTS`: "I need a bit more information. {missing} would help me give you a definitive answer." (substituted upstream)
     - `OUT_OF_SCOPE`: "That's outside what I can help with right now. I can answer eligibility, tariff, evidence, and legal questions about AfCFTA trade between supported countries."
     - `RATE_LIMITED`: "You're sending requests faster than I can keep up. Give me a few seconds."
     - `INTERNAL_ERROR`: "Something went wrong on my end. The technical team has been notified. Reference: {requestId}."
     - `NETWORK_ERROR`: "Lost the connection. Check your internet and try again." retryable=true.
   - Match the conversation-design.md §3.7 ERROR templates.
7. Mobile responsive sweep:
   - Chat thread: full-width below 768 px, no sidebar.
   - Hamburger menu opens the case sidebar as a drawer.
   - FactPanel: bottom sheet below 768 px (collapsed by default; tap to expand).
   - Cards: padding tightened, citation pills wrap, fallback chains collapse by default at all widths below 768 px.
   - Input bar: stays anchored to the bottom; no fixed-positioning issues with iOS Safari (use `dvh` units, not `vh`, for full-height layout).
   - Tested at 375 (iPhone SE), 768 (iPad portrait), 1280 (laptop).
8. Accessibility:
   - `aria-live="polite"` on the streaming region (already added in StreamingIndicator).
   - All interactive elements (chips, citations, replay buttons) have explicit `aria-label`s.
   - Color contrast: every text color passes WCAG AA (4.5:1 for body, 3:1 for large text). Run axe-core in the e2e test.
   - Keyboard navigation: Tab through chips, citations, message buttons in source order. Enter / Space activate.
   - Focus visible: shadcn defaults are accessible; do not override `outline:none`.
9. `FeedbackButton.tsx` (scaffolding for SaaS gap T3.2 — In-App Feedback):
   - Client component. Renders a persistent "Send feedback" button in the bottom-right corner of the `(app)/layout.tsx`, fixed position, above the chat input bar (z-index below modals, above thread content).
   - On click: opens a small popover/sheet with:
     - A `<textarea>` for the user's message (required, max 2000 chars).
     - A "Send" button.
     - A "Cancel" button / click-outside dismiss.
   - The popover auto-populates hidden context fields: current `case_id` (from URL params), current page URL, browser user-agent.
   - In v0.1, the "Send" button constructs a `mailto:feedback@afcfta.live?subject=...&body=...` link with the feedback text and context fields URL-encoded, then opens it in a new tab. This is a zero-backend implementation.
   - A `TODO(post-pilot)` comment marks the location where a `POST /api/v1/feedback` call will replace the mailto: approach. The backend endpoint and feedback table are deferred per the gap analysis.
   - The button uses lucide `MessageSquare` icon with "Feedback" label (text hidden on mobile, icon only).
   - Mobile: button moves to a smaller floating circle in the bottom-right corner, 16px from edges, above the input bar.
10. `CookieConsent.tsx` (scaffolding for SaaS gap T0.3 — Cookie / Consent Notice):
    - Client component. Mounted in `(app)/layout.tsx` and on the public landing page.
    - Reads `localStorage` key `ais_cookie_consent`. If absent, renders a bottom banner:
      - Text: "This site uses cookies for authentication and analytics. See our [Privacy Policy](/privacy) for details."
      - Two buttons: "Accept" (sets `localStorage` key to `'accepted'` + timestamp, dismisses banner) and "Learn more" (links to `/privacy`).
    - If the `localStorage` key is present, the banner does not render.
    - In v0.1, no actual analytics blocking occurs on decline — the banner is informational. When the privacy policy and analytics plan (gap items T0.2, T3.1) are implemented in Stage 5 or post-pilot, the consent state will gate analytics script loading. A `TODO(T0.2)` comment marks the integration point.
    - The `/privacy` route does not exist yet (it is a T0.2 deliverable). The link is a dead link in v0.1 — it renders a 404 via the Next.js default. This is acceptable for scaffolding; the route is created when the privacy policy content is written.
11. Tests in `EmptyChatState.test.tsx` (≥ 4):
   - Renders 3 chips with the canonical text.
   - Click invokes onSelect with the chip text.
   - Hidden when turns array non-empty.
   - Mobile-stack class applied below 640 px (snapshot).
12. Tests in `CardSkeleton.test.tsx` (≥ 4):
    - Each kind renders a different shape (snapshot).
    - Default kind renders a generic placeholder.
13. Tests in `ErrorChip.test.tsx` (≥ 5):
    - Known error_code renders the mapped message.
    - Unknown error_code renders the generic fallback.
    - Retry button calls onRetry.
    - Non-retryable errors hide the Retry button.
    - INTERNAL_ERROR substitutes requestId.
14. Tests in `FeedbackButton.test.tsx` (≥ 3):
    - Button renders and opens popover on click.
    - Send constructs a mailto: link with the textarea content and context fields.
    - Cancel dismisses the popover without side effects.
15. Tests in `CookieConsent.test.tsx` (≥ 3):
    - Banner renders when localStorage key absent.
    - Accept sets localStorage key and hides banner.
    - Banner does not render when localStorage key present.
16. Tests in `chat-mobile.spec.ts` (Playwright, ≥ 4):
    - At 375 × 667, sidebar is hidden by default.
    - Hamburger opens the sidebar drawer.
    - Sending a message scrolls the thread correctly.
    - Input bar is reachable above iOS keyboard (use `dvh`).
17. Tests in `chat-a11y.spec.ts` (Playwright + axe-core, ≥ 3):
    - Empty chat passes axe scan.
    - Chat with one user turn passes axe scan.
    - Chat with one assistant turn (mocked SSE) passes axe scan.

When done, summarize:
- the new states (skeleton, error, empty)
- the suggestion chips
- the feedback button placement and mailto: behavior
- the cookie consent banner behavior
- the responsive breakpoints
- the accessibility checks
```

**You run:**

```bash
cd frontend
npm test -- components/chat/EmptyChatState
npm test -- components/chat/CardSkeleton
npm test -- components/chat/ErrorChip
npm test -- components/common/FeedbackButton
npm test -- components/common/CookieConsent
npx playwright test tests/e2e/chat-mobile.spec.ts
npx playwright test tests/e2e/chat-a11y.spec.ts
npm run build
git add -A
git commit -m "frontend: ux polish — skeletons, errors, suggestions, feedback, cookie consent, mobile, a11y (handbook stage 4, prompt 35)"
git push
```

The chat is now polished enough for a pilot user. Skeleton cards mask the engine latency. Errors show friendly copy. The empty state invites them in. The feedback button gives pilot users a zero-friction way to report issues. The cookie consent banner is in place, ready for the privacy policy content. Mobile works. Screen readers can navigate it.

---

## Prompt 36 — M10 exit gate + Stage 5 handoff

```
Read source_of_truth_docs/build-plan.md §3 M10 Exit criteria (all 8 bullets).
Read all M9 + M10 work to date.

Run the M10 exit gate. The headline deliverables are: (a) a user can complete the canonical demo turn end-to-end through the live UI, (b) the gap-honest variant renders for ZAF→NGA, (c) multi-turn fact accumulation works visibly in the panel, (d) the replay button on a past decision verifies byte-identical re-run.

Work in these files:
- frontend/tests/e2e/m10-exit.spec.ts (new — the comprehensive end-to-end script)
- docs/handbook.md (edit — append M10 + Stage 4 exit section, plus Stage 5 handoff line)

Requirements:
1. `m10-exit.spec.ts` (Playwright, runs against a deployed Vercel preview pointing at the real backend):
   - Step 1: Sign in via magic link (use the test-account hook from M9 Prompt 23 that bypasses the email round-trip in CI).
   - Step 2: Navigate to `/chat`. Verify the empty state with 3 chips.
   - Step 3: Click the wheat-flour suggestion chip. Verify:
     - The user message bubble appears.
     - Within 8 seconds, an `EligibilityCard` appears with verdict=eligible, pathway=CTH.
     - Composition text streams beneath the card.
     - At least 2 citation pills appear after streaming completes.
   - Step 4: Click a citation pill. Verify the SourceDrawer opens with chunk text.
   - Step 5: In the same chat, type "what about $50,000 value?". Verify:
     - The fact panel updates with `ex_works_value=50000`.
     - A new EligibilityCard appears (the engine re-runs).
   - Step 6: In the same chat, type "tariff for HS 110311 from South Africa to Nigeria". Verify:
     - A `TariffCard.GapHonestVariant` renders with the verbatim "AfCFTA preference is not yet usable" copy.
   - Step 7: Type "How does cumulation work?". Verify:
     - A streamed Q&A response appears with at least 2 inline citation pills.
     - No `EligibilityCard` is rendered (Q&A path, not deterministic dispatch).
   - Step 8: Type "does my shea butter qualify?" (no facts). Verify:
     - The Q&A refusal copy renders (not a verdict).
   - Step 9: Navigate to `/cases/{caseId}`. Verify:
     - FactPanel shows all accumulated facts.
     - DecisionsList shows the 2 EligibilityCard decisions in DESC order.
     - Click Replay on the first decision. Verify ✓ Verified.
   - Step 10: Resize to 375 × 667. Verify the chat thread is full-width, sidebar is hidden, hamburger toggles.
   - Step 11: Run an axe scan on the final state. Verify no critical or serious violations.
   - Total runtime budget: < 90 seconds. If it exceeds, the SSE backend is too slow — investigate before declaring exit.

2. M10 + Stage 4 completion summary in `docs/handbook.md`:
   - `## Stage 4 — Milestone M10 — Complete` header with UTC timestamp.
   - M10 exit-criteria verification table (all 8 bullets from build-plan §3 M10).
   - `## Stage 4 — Complete` header below.
   - The full-stage exit-criteria table consolidating M6, M7, M8, M9, M10 results.
   - The frozen contracts added by Stage 4 (see Section 8 of this handbook below).
   - A "Deferred to Stage 5" list:
     - National scrapers (M11)
     - Hardening: Sentry, rate limits (M12)
     - Demo polish, landing page, recorded demo (M13)
     - Golden test set expansion to ≥ 50 (M13)
     - French UI (post-pilot)
     - Voice input, multi-user collab (post-v0.1)
   - A "Deferred — SaaS launch gaps (per `saas_launch_gap_analysis.md`)" list:
     - T0: Terms of Service, Privacy Policy (content for `/privacy` route — cookie consent banner already links there), Acceptable Use Policy, DPA template, Source Data Attribution page (content for `/sources`) — all blocking pilot recruitment
     - T1: Revenue model decision, entitlements schema, payment integration, usage metering — architecture decisions needed; implementation post-pilot
     - T2: Incident response plan, SLA definition, monitoring escalation runbook, corpus update notifications — add as M12 exit criteria
     - T3: Product analytics instrumentation plan (wire Umami events), session recording — post-pilot; feedback button scaffolded in Prompt 35 (backend endpoint deferred)
     - T4: Full first-run guided walkthrough (hooks scaffolded in Prompt 25), user-facing help center (content at `/help`), full account management (settings page stub exists from Prompt 24) — post-pilot
     - T5: API changelog policy, rate-limit docs by tier, sandbox environment, webhook design — pre-Persona D; post-pilot
     - T6: GDPR DSR workflow (admin tooling), security model doc (`docs/security.md`), penetration test record — partially M12; partially post-pilot
     - T7: Bus factor documentation, secret rotation procedure, backup verification schedule — pre-pilot but outside build-plan scope
   - A "Scaffolded in Stage 4 for post-pilot completion" list:
     - Feedback button (Prompt 35): mailto-based; needs `POST /api/v1/feedback` endpoint and feedback table
     - Cookie consent banner (Prompt 35): informational; needs analytics gating when privacy policy exists
     - Settings page (Prompt 24): email + delete link; needs full profile editing, session management, API key CRUD
     - First-visit hook (Prompt 25): localStorage flag; needs guided walkthrough content and progressive disclosure
   - A "Confirmed working" list:
     - The vertical slice from Stage 3 still passes after Stage 4 (run `bash scripts/vertical_slice_e2e.sh` once more).
     - The boundary tests still pass.
     - The deterministic engine has not been modified.

3. The file ends with the single line: `Next: Stage 5 — Broadening, hardening & launch (milestones M11, M12, M13). See stage-5 handbook.`

4. Do not start any Stage 5 work. Do not create M11 / M12 / M13 prompts.

When done, summarize:
- every M10 exit-criterion result (pass/fail)
- the e2e script runtime
- every Stage 4 frozen contract
- every deferred item
```

**You run:**

```bash
# Stage 4 exit gate — run these in order:

# 1. Backend regression (everything Stages 1-3 should still pass)
pytest tests/boundaries -v
pytest tests/golden -v
pytest -q

# 2. Frontend regression
cd frontend
npm run lint
npm test -- --run
npx playwright test

# 3. Vertical slice still passes (Stage 3 contract)
export JWT="$DEV_JWT"
export BASE_URL="https://api.afcfta.live"
bash scripts/vertical_slice_e2e.sh
python -m scripts.vertical_slice_e2e

# 4. Replay smoke
python -m scripts.replay_decisions --sample 20

# 5. Q&A golden questions
pytest tests/qa/test_golden_questions.py -v

# 6. Router golden turns
pytest tests/router/test_golden_turns.py -v

# 7. M10 e2e
cd frontend
npx playwright test tests/e2e/m10-exit.spec.ts --reporter=list

# 8. CI green on main
gh run list --branch main --limit 1 --json conclusion --jq '.[0].conclusion' | grep -q "success"

# 9. Secret scan
gitleaks detect --config .gitleaks.toml --redact

# 10. Cost check (we should have spent < $30 across all of Stage 4)
psql "$DATABASE_DIRECT_URL" -c "SELECT SUM(cost_usd_cents)/100.0 AS total_usd FROM llm_call_log WHERE called_at > '2026-04-01';"

# If every check passes:
git add docs/handbook.md
git commit -m "docs: close handbook stage 4 (conversation and ui)"
git push
```

If every gate passes, **Stage 4 is complete**. The chat is live. Q&A answers narrative questions. The router classifies. The composer wraps cards in friendly prose. The frontend renders rich, cited, interactive responses. Multi-turn works. Replay works. The gap-honest variant renders for the corridors PRD §13.1 demanded it for. Move on to Stage 5 — broadening, hardening, and launch.

---
## 7. Summary of what Stage 4 ships

By the end of Prompt 36, the following are live and reproducible at `https://afcfta.live`:

- A Next.js 15 chat interface where a user signs in via magic link, lands on `/chat`, and is greeted by a clean empty state with three suggestion chips. The chat input accepts multiline text. Enter sends; Shift+Enter inserts a newline.
- A user message becomes a `POST /api/v1/chat/turn` SSE call. The backend orchestrator (`ChatService.process_turn`) walks the documented turn order: classify the message via `RouterService` on Claude Haiku 4.5 → emit `routed` → fold any extracted facts into `case_facts` and emit `facts_updated` → execute the dispatch plan (deterministic services for verdicts, `QAService` for narrative, `Composer` for static refusals) → emit `card` events for structured outputs → stream `composition_chunk` events from Claude Sonnet 4.6's wrap-around prose → emit `citations` → emit `turn_completed`. Every event is persisted to `case_messages.content_blocks` for replay.
- The deterministic engine (Stage 3) is unchanged. Every eligibility, tariff, evidence, and pathway answer in the chat originated from `EligibilityService.evaluate()`, `TariffResolutionService.resolve()`, `EvidenceService.requirements_for()`, or `RuleResolutionService.resolve()`. The composer never paraphrases their cards; the composition validator (M8 Prompt 20) catches drift in 2% of runs as a sample.
- The Q&A path answers narrative legal questions (cumulation, definitions, ministerial decisions, operational certification) with inline citations resolving to chunks in the ≥ 3,000-row `qa_chunk` corpus indexed via the `bge-m3` multilingual embedding model. Cosine similarity retrieval on a HNSW index returns top-K in p95 < 500 ms. The `QA_SYSTEM_PROMPT_V1` enforces three guardrails: cite every claim, refuse eligibility/tariff/evidence questions with the `AFCFTA_LIVE_REFUSAL` token, and stay within the retrieved chunks.
- The router classifies user messages into one of 11 frozen intents at ≥ 95% accuracy on a 60-turn golden set, with fact-extraction precision ≥ 90% and recall ≥ 80%. Latency p95 < 1.5 s. A regex fallback engages on Anthropic outage or low-confidence classification, covering ≥ 70% of common phrasings.
- The frontend renders four card types as React components inside the chat thread: `EligibilityCard` (verdict header, pathway block with verbatim legal text, evidence block, constraints block, audit footer with Verify button), `TariffCard` with a `GapHonestVariant` for Tier 3-only corridors, `EvidenceChecklist`, and `ConstraintsCard`. Every card is registered in `cards/registry.ts` and rendered via `MessageBubbleSlot` — adding a new card type post-Stage-4 requires adding a registry entry, not modifying `MessageBubble`.
- Citations render as inline `[CITE:N]` placeholders during streaming and resolve to clickable `CitationLink` pills the moment the `turn_completed` event fires. Clicking a citation opens the `SourceDrawer` from the right, fetches the chunk via `GET /api/v1/qa/chunks/{chunk_id}`, and renders it with preceding/following context. For non-Q&A citations (legal-basis citations on PSR pathways), the drawer offers an "Open PDF" button that fetches a signed URL from `GET /api/v1/sources/{source_id}/file`.
- The fact panel is bidirectional. Facts extracted from chat messages appear in the panel within ~500 ms of the `facts_updated` event, via a global `factsUpdated` DOM event the chat hook dispatches. Facts can be edited directly in the panel; the PATCH supersedes the old row and the chat hook re-renders accordingly.
- The case page (`/cases/{caseId}`) shows a decisions list with every `EligibilityDecision` ever computed for the case, sorted DESC by `computed_at`. Each row has a Replay button that POSTs to `/api/v1/decisions/{id}/replay` and surfaces the `outcome_match` boolean inline. This is the audit promise PRD §10 made, made visible to a non-technical user.
- The `status_assertion` table — deferred from Stage 2 and stubbed in Stage 3 — is now the source of truth for `rule_status`, `corridor_status`, and `tariff_status`. The Stage 3 `StatusService.overlay()` was extended with `overlay_with_context()` which consults `status_assertion` first and falls back to the `psr_rule.rule_status` column. ≥ 50 high-importance assertions are seeded covering all 26 directional pilot corridors plus the motor-vehicle PSR family.
- The deterministic boundary holds. The Stage 3 import-graph test was extended (M6 Prompt 3) to forbid any deterministic service from importing `app/services/llm/*` or `anthropic`. The reverse boundary test (M6 Prompt 3) asserts every module under `app/services/llm/*` either imports `anthropic_client.py` or `llm_call_log.py` or is an exceptions module — no orphan code in the LLM tree. Both tests gate every PR.
- Chat is auditable. Every turn writes a `case_messages` row with `router_intent`, `router_extracted_facts`, `decision_id` or `qa_query_id`, and the structured `content_blocks` the frontend rendered. `audit_log` writes `router.classified` and `dispatch.executed` alongside the `decision.created` events from Stage 3. There is no path from "user typed something" to "assistant responded" that is not persisted.
- The composer's contradiction guardrails work. The composition validator runs on 100% of completed turns and asserts the prose does not mention "qualifies" / "doesn't qualify" / specific tariff numbers if the underlying card says otherwise. A 28-script failure-mode replay harness (`tests/conversation/replay_failure_modes.py`) exercises every adversarial pattern from `conversation-design.md` §7 and the `conversation-failure-modes.md` corpus. A drift sampling check runs on 2% of production turns; alerts fire on the first violation.
- Cost stays within budget. Total Anthropic spend across all Stage 4 development was < $30. The daily cap of $5/day per project enforces graceful 503s with `Retry-After: 3600`. Pilot users will see the cap honored, not exceeded. Monthly cost projection at 100 active pilot users: ~$15–25/mo (Haiku for routing is cheap; Sonnet only fires on Q&A and composition).
- The frontend has zero business logic. The lint rule from M9 Prompt 24 fails any PR that adds eligibility/tariff/pathway/evidence/confidence computation in `(app)/` or `components/`. The cards render what the API returns. The hooks call the API and pass results to the components. PR review backstops the lint rule.
- **SaaS-readiness scaffolding** (per `saas_launch_gap_analysis.md`): Stage 4 includes four lightweight scaffolds so that post-pilot SaaS work is a content fill, not a structural retrofit:
  - A `/settings` page (Prompt 24) showing the user's email and a mailto-based account deletion link. Full profile editing, session management, and API key CRUD for Persona D are post-pilot.
  - A `useFirstVisit` hook (Prompt 25) that detects first-time users and renders an extended welcome in the empty state. A full guided walkthrough with contextual tooltips is post-pilot.
  - A persistent "Send feedback" button (Prompt 35) that opens a popover collecting user text + context (case_id, URL, user-agent) and sends it via mailto: link. The `POST /api/v1/feedback` backend endpoint and feedback table are post-pilot.
  - A cookie consent banner (Prompt 35) that records acceptance in localStorage. Analytics gating (blocking Umami/Vercel Analytics until consent) and the privacy policy content at `/privacy` are post-pilot.

The system has progressed from a CLI-callable engine (Stage 3) to a polished, replayable, auditable chat product. Every architectural commitment in PRD §10 (facts as first-class entities, decisions as first-class persisted entities, deterministic boundary, immutable provenance chain) is implemented and visible at the UI layer. The SaaS launch gap analysis identified 30 items required for commercial operation; 4 are scaffolded in Stage 4, 14 block pilot recruitment, and the remainder are tracked for Stage 5 or post-pilot. Stage 5 broadens the data corpus (national scrapers), hardens the runtime (Sentry, rate limits), polishes the demo for pilot recruitment, and addresses the pilot-blocking SaaS gaps (T0 legal, T2 ops maturity, T7 operational continuity).

---

## 8. Frozen contracts after Stage 4

These cannot be changed in Stage 5 without re-running Stage 4 verification:

| Contract | Shape |
|---|---|
| All Stage 1, 2, 3 frozen contracts | (see prior handbooks §7 / §8) |
| `qa_chunk`, `qa_query_log`, `status_assertion`, `llm_call_log` schemas | Migration 7 |
| `case_messages` schema with `router_intent`, `router_extracted_facts`, `decision_id`, `qa_query_id`, `content_blocks` | Migration 8 |
| HNSW index on `qa_chunk.embedding` | `vector_cosine_ops` with `m=16, ef_construction=64` |
| `status_assertion` append-only trigger | Mirrors the pattern from Migration 6 |
| `AnthropicClient` API | `complete()` and `stream()` signatures, with budget guard, timeout, per-request token cap, and mandatory `service` parameter |
| `LLM_SERVICE` enum | `'router' | 'qa' | 'composer'` |
| `BudgetExceededError` → HTTP 503 + `Retry-After: 3600` mapping | M6 Prompt 7 |
| `QA_SYSTEM_PROMPT_V1` content + `QA_SYSTEM_PROMPT_VERSION` label | M6 Prompt 6 |
| `AFCFTA_LIVE_REFUSAL` structural refusal token | M6 Prompt 6 — never paraphrased, never removed |
| `ROUTER_SYSTEM_PROMPT_V1` content + `ROUTER_SYSTEM_PROMPT_VERSION` label | M7 Prompt 10 |
| `Intent` enum (11 values) | M7 Prompt 9 |
| `INTENT_TO_COMPOSITION_STRATEGY` map | M7 Prompt 10 — exhaustively covers every intent |
| `ExtractedFact`, `ServiceCall`, `RoutedTurn`, `CompositionStrategy`, `CaseState` schemas | M7 Prompt 9 |
| `dispatch_for(intent, case_state)` signature and behavior | M7 Prompt 12, per Architecture §8.5 |
| `RouterFallback.classify()` signature + the fallback engagement policy | M7 Prompts 11, 12 |
| `'fallback_engaged'` `error_code` on `llm_call_log` rows | M7 Prompt 11 |
| The 60-turn router golden set IDs (GT-001..GT-060+) | M7 Prompt 13 — Stage 5 may add but not modify |
| The four router exit metrics and their thresholds | M7 Prompt 14 (95% / 90% / 80% / 90%) |
| `TurnEvent` discriminated union | M8 Prompt 17, documented in `docs/concepts/chat-sse.md` |
| SSE event ordering | `turn_started` → `routed` → `facts_updated`* → `deterministic_call_started`* → `card`* → `composition_chunk`* → `citations`* → `turn_completed` |
| `POST /api/v1/chat/turn` (SSE) wire contract | M8 Prompt 21, body: `{case_id, message, stream:true}` |
| `GET /api/v1/chat/threads` and `GET /api/v1/chat/threads/{case_id}/messages` | M8 Prompt 21 |
| New-case auto-creation on `case_id=null` | M8 Prompt 18 — case binds before user message persists |
| `ChatService.process_turn()` contract | M8 Prompt 18 — async iterator over `TurnEvent` |
| Composer system prompt (Sonnet 4.6, strict pass-through) | M8 Prompt 19 — `COMPOSER_SYSTEM_PROMPT_V1` |
| Composition validator behavior + 2% sampling rate | M8 Prompt 20 |
| 28-script failure-mode replay harness | M8 Prompt 20 — gating PR check |
| `POST /api/v1/qa/query`, `GET /api/v1/qa/chunks/{id}`, `GET /api/v1/qa/sources` wire contracts | M6 Prompt 7 |
| `StatusService.overlay_with_context()` surface | M6 Prompt 7 |
| The seeded ≥ 50 status_assertion rows | Data, not schema; supersession allowed via normal flow |
| Frontend page structure | `/`, `/login`, `/app`, `/chat`, `/chat/[caseId]`, `/cases`, `/cases/[caseId]`, `/settings`, `/api/v1/[...path]` proxy |
| Frontend auth flow | Supabase SSR cookies + server-side proxy bearing the JWT to the FastAPI |
| Lint rule "no business logic in frontend" | M9 Prompt 24 — covers `(app)/`, `components/`, `lib/chat/` |
| Card registry pattern | `frontend/components/chat/cards/registry.ts` — adding a card is a registry entry, not a `MessageBubble` change |
| `EligibilityCardPayload`, `TariffCardPayload`, `EvidenceChecklistPayload`, `ConstraintsCardPayload`, `Citation` types | M10 Prompts 30–32, type-synced from backend |
| Gap-honest variant copy | M10 Prompt 31 — verbatim, never paraphrased |
| Card slot rendering rule | A card type without a registry entry renders the placeholder; it does not crash |
| Inline citation placeholder syntax | `[CITE:N]` — emitted by composer, resolved by `StreamedText` on `turn_completed` |
| `factsUpdated` global DOM event | M10 Prompt 34 — the cross-component fact-sync signal |
| Replay-from-UI behavior | `POST /api/v1/decisions/{id}/replay` from the DecisionRow Replay button surfaces `outcome_match` inline |
| The 3 starter suggestion chips | M10 Prompt 35 — fixed copy, exercises eligibility / evidence / Q&A intents |
| `error_code` → user-facing copy table | M10 Prompt 35 — covers `LLM_BUDGET_EXCEEDED`, `LLM_TIMEOUT`, `ROUTER_PARSE_ERROR`, `INSUFFICIENT_FACTS`, `OUT_OF_SCOPE`, `RATE_LIMITED`, `INTERNAL_ERROR`, `NETWORK_ERROR` |
| `FeedbackButton` placement and popover structure | M10 Prompt 35 — bottom-right fixed, `mailto:` in v0.1; backend endpoint replaces in post-pilot |
| `CookieConsent` banner structure and `ais_cookie_consent` localStorage key | M10 Prompt 35 — analytics gating deferred to post-pilot |
| `/settings` page stub | M9 Prompt 24 — email display + mailto delete link; full account management post-pilot |
| `useFirstVisit` hook and `ais_first_visit_dismissed` localStorage key | M9 Prompt 25 — guided walkthrough content post-pilot |
| Mobile breakpoint behavior | < 768 px: sidebar drawer, FactPanel bottom sheet, single-column thread |
| Accessibility floor | WCAG AA on contrast, `aria-live="polite"` on streaming, full keyboard navigation, axe-clean on critical/serious |
| Deterministic boundary, extended | No `app/services/deterministic/*` module imports `app/services/llm/*` or `anthropic` (boundary test enforces) |
| LLM-tree shape | Every module under `app/services/llm/*` imports `anthropic_client` or `llm_call_log` or is an exceptions module |

---

## 9. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-15 | Initial approved draft. Companion to PRD, Data Strategy, Architecture, Build Plan, Stage 1 + 2 + 3 handbooks. Covers M6, M7, M8, M9, M10. |
| v0.2 | 2026-04-17 | Integrated SaaS launch gap analysis (`saas_launch_gap_analysis.md`). Added: gap analysis to primary references (§2); SaaS-readiness gap mapping to non-goals (§1); `/settings` page stub and sidebar link to Prompt 24; `useFirstVisit` hook to Prompt 25; `FeedbackButton` and `CookieConsent` scaffolding to Prompt 35; expanded deferred-items list in Prompt 36; SaaS scaffolding summary to §7; four new frozen contracts to §8. No changes to prompts 1–23, 26–34, or 36 e2e test steps. No changes to deterministic engine, frozen schemas, or SSE wire contract. |

**Previous document in sequence:** `handbook_stage_3_engine_and_vertical_slice.md` — Stage 3 Engine & Vertical Slice (M4, M5).
**Next document in sequence:** Stage 5 — Broadening, hardening & launch (milestones M11, M12, M13).
