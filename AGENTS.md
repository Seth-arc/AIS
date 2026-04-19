# AGENTS.md - AfCFTA Live Build Workspace

Workspace instructions for any coding agent working in this repository.
Read this file before creating build artifacts. It is the repo-local contract.

---

## 1. What This Workspace Is

This repository is currently a build corpus, not the finished application.
The codebase you are meant to build does not exist yet; the source-of-truth
docs for that build live under `docs/`.

Current corpus layout:

- `docs/source_of_truth_docs/` - PRD, Data Strategy, Architecture, Build Plan
- `docs/derivative_reference_docs/` - layout and structure references
- `docs/handbook_stages/` - staged vibecoding handbooks
- `docs/audit_prompts/` - post-stage audit prompts
- `docs/audit_trail/` - errata and change manifest
- `docs/saas_gap_analysis/` - SaaS-readiness gap analysis

Generated build outputs will be created at the repository root:

- `app/`
- `frontend/`
- `tests/`
- `alembic/`
- `scripts/`
- `.env.example`
- `Dockerfile`
- `pyproject.toml`
- `.github/workflows/`
- generated docs such as `docs/README.md`, `docs/legal/`, `docs/dev/`, and `docs/concepts/`

Do not rename, delete, or overwrite the source corpus directories under
`docs/`. Generated docs must coexist with them.

---

## 2. Corpus Path Normalization

Many handbook references are written as if `source_of_truth_docs/` or
`handbook_stages/` were top-level directories. In this workspace they live
under `docs/`.

Normalize paths as follows when reading source material:

- `source_of_truth_docs/...` -> `docs/source_of_truth_docs/...`
- `derivative_reference_docs/...` -> `docs/derivative_reference_docs/...`
- `handbook_stages/...` -> `docs/handbook_stages/...`
- `audit_prompts/...` -> `docs/audit_prompts/...`
- `audit_trail/...` -> `docs/audit_trail/...`
- `saas_gap_analysis/...` -> `docs/saas_gap_analysis/...`

Do not normalize implementation paths. The target build layout is root-level
`app/`, `frontend/`, `tests/`, `alembic/`, and `scripts/`.

---

## 3. Build Order Is Mandatory

The build order is fixed by `docs/source_of_truth_docs/build-plan.md` and the
staged handbooks.

Rules:

1. Follow milestones in order. Do not skip ahead.
2. Follow prompts in order inside each stage. Do not reorder them.
3. If a prompt says to read specific docs first, read them before editing.
4. If a prompt conflicts with the PRD, Architecture, Data Strategy, or Build
   Plan, the prompt is wrong. Surface the conflict instead of guessing.
5. Do not edit the staged handbooks or audit prompts as part of feature work.
   They are the spec, not the output.

---

## 4. Shell And Verification Boundary

The coding agent creates and edits files. The human runs commands.

Default rule:

- Do not run `pytest`, `docker`, `npm`, `pnpm`, migrations, deploy commands,
  load harnesses, or dashboard actions unless the user explicitly asks you to.

When a change needs verification:

- provide the exact commands the human should run
- state what pass looks like
- never claim a command passed if you did not run it

Do not fabricate:

- SHAs
- artifact paths
- deployment results
- dataset counts
- gate outcomes

---

## 5. Non-Negotiable Product Invariants

These rules are failure-closed.

1. Deterministic ownership stays in the engine. LLM and UI layers may explain,
   route, or render. They never decide eligibility, tariff, evidence, or
   status.
2. Replay safety is enforced at write time. Decision persistence must freeze
   the exact rule, tariff, and provenance snapshot needed for later replay.
3. No browser-visible backend secrets. Shared backend credentials never ship
   in the frontend bundle or browser network traffic.
4. Keep the browser proxy boundary distinct from the FastAPI API surface. The
   canonical backend API lives under `/api/v1/*`. Browser traffic reaches it
   through the documented Next.js server-side proxy boundary; do not move
   business logic into the proxy layer.
5. Blocker semantics are sacred. Missing source, unverifiable artifact, or
   stale evidence is a fail state, not a warning.
6. No geography expansion. v0.1 scope is locked to the PRD corridors and
   countries.
7. Do not backfill or relabel historical data to fake replay guarantees.

---

## 6. Architecture And Layer Rules

The authoritative layer order is:

```text
routes -> services -> repositories -> database
```

Rules:

1. Routes validate input, call services, and shape responses.
2. Services own business logic.
3. Repositories own SQL and ORM use.
4. Deterministic services under `app/services/deterministic/` may not import:
   - `anthropic`
   - `openai`
   - `requests`
   - `random`
   - `app/services/llm/*`
   - network clients or other non-deterministic dependencies
5. LLM services may call deterministic services; the reverse is forbidden.
6. Frontend code renders API results. It does not compute eligibility, tariff,
   evidence, pathway, or confidence logic.

---

## 7. Data, Migrations, And Schema Discipline

When touching schema or persistence:

1. Use Alembic migrations. No ad-hoc DDL.
2. Migration revision identifiers must be 32 characters or fewer.
3. Favor additive migrations over destructive rewrites.
4. Preserve append-only behavior for legal-weight data.
5. Keep future entitlements and subscription expansion possible. Do not add
   schema constraints that block additive monetization fields later.
6. Decisions, facts, provenance, and audit logs are first-class entities.

---

## 8. Change Hygiene

Every behavior-changing change must land as:

- code
- tests
- docs

Keep diffs minimal and scoped. Do not drive-by refactor unrelated areas.

If you add or change:

- an env var -> update `app/core/config.py`, `.env.example`, and the relevant
  docs or runbooks together
- a public route or response shape -> update docs in the same change
- an operational workflow -> update the runbook in the same change

Do not leave stale docs behind.

---

## 9. Frontend Rules

1. Preserve the documented stack: Next.js 15 App Router, Tailwind, shadcn/ui.
   Do not introduce a different framework.
2. All browser requests must go through the documented proxy boundary.
3. No backend shared secret in frontend code, config, or bundle.
4. New UI states must include explicit loading, empty, error, and degraded
   rendering.
5. Mobile and accessibility are gate items, not polish.

---

## 10. Conversation And LLM Rules

1. The router classifies and extracts facts. It does not answer.
2. The composer wraps structured cards in narrative. It never mutates or
   paraphrases deterministic card content.
3. Q&A may answer narrative legal questions with citations. It may not issue
   an eligibility verdict.
4. Every turn must be auditable: user input, route intent, extracted facts,
   decision linkage, and rendered content blocks are persisted.
5. Budget guards, refusal behavior, and boundary tests are build-blockers, not
   optional polish.

---

## 11. Docs To Read Before Common Work

Before starting work, read the docs that govern that slice:

- build sequencing: `docs/source_of_truth_docs/build-plan.md`
- product scope: `docs/source_of_truth_docs/prd.md`
- architecture and schema: `docs/source_of_truth_docs/architecture.md`
- data ingestion and provenance: `docs/source_of_truth_docs/data-strategy.md`
- repo layout: `docs/derivative_reference_docs/project-structure.md`
- FastAPI layout and service boundaries: `docs/derivative_reference_docs/FastAPI_layout.md`
- conversation and UI contracts: `docs/derivative_reference_docs/conversation-design.md`
- SaaS-readiness constraints: `docs/saas_gap_analysis/saas_launch_gap_analysis.md`

If you are executing a staged prompt, also read the cited stage handbook first.

---

## 12. What Not To Do

Do not:

- weaken deterministic boundary tests to make code pass
- mark a stage complete inside the handbook
- widen corridor or country scope without an explicit prompt
- collapse the browser proxy boundary into business logic
- claim replay guarantees without frozen snapshots
- invent missing source material or source citations
- overwrite the corpus under `docs/source_of_truth_docs/`,
  `docs/derivative_reference_docs/`, `docs/handbook_stages/`,
  `docs/audit_prompts/`, or `docs/saas_gap_analysis/`

---

## 13. Definition Of Done

A task is done only when all of these are true:

1. The requested gap is closed in code, or converted into an explicit
   documented blocker.
2. The narrowest useful tests exist and would fail without the change.
3. The relevant docs reflect the new runtime truth.
4. Verification commands for the human are provided with pass criteria.

If any of those four are missing, the task is not done.
