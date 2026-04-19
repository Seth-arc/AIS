# AIS v0.1 — SaaS Launch Gap Analysis

**Document date:** 2026-04-16
**Status:** Action required before pilot recruitment
**Depends on:** `prd.md` v0.1, `build-plan.md` v0.1, `architecture.md` v0.1, `data-strategy.md` v0.1, `handbook_stage_5_broadening_hardening_launch.md` v0.1
**Scope:** Elements missing from the current build plan and documentation corpus that are required to operate AIS as a launched SaaS product

---

## 0. How to read this document

The build plan, five-stage vibecoding handbook, production runbook, and audit prompts collectively ensure that **the software works correctly and deploys reliably**. This document covers the gap between "the code works" and "this is a SaaS people pay for and keep using."

Every item is derived from a specific gap identified against the existing project corpus. Where a project document partially addresses an item, the gap is noted. Items are grouped by urgency tier and sequenced within each tier by dependency.

**Urgency tiers:**

| Tier | When | Gate |
|------|------|------|
| **T0 — Legal & compliance** | Before any user signs up | Cannot launch without these |
| **T1 — Billing & monetization** | Architecture decisions now; implementation before pilot ends | Schema changes affect audit trail if deferred |
| **T2 — Incident response & ops** | Before pilot users rely on the system | Pilot users will encounter failures |
| **T3 — Product instrumentation** | Before you can learn from pilot users | Cannot prioritize v0.2 without data |
| **T4 — User experience** | During or immediately after pilot start | Affects activation and retention |
| **T5 — API & partner readiness** | Before Persona D onboarding | Blocks institutional integration |
| **T6 — Security & compliance hardening** | Before public launch beyond pilot | Partially addressed; gaps remain |
| **T7 — Operational continuity** | Before pilot; ongoing | Solo founder risk mitigation |

---

## T0 — Legal & Compliance

These are non-negotiable. No user should touch the product without these in place.

### 0.1 — Terms of Service

**Gap:** No ToS document exists anywhere in the project corpus.

**Why it matters:** AIS outputs carry legal weight. PRD §5.1 defines Persona A's success signal as "an officer can defend an AIS-informed decision in an administrative appeal." The ToS must explicitly disclaim AIS as informational decision-support, not legal advice, not a ruling, and not a substitute for professional customs or trade compliance counsel.

**Must address:**

- Disclaimer that AIS provides decision-support information, not legal rulings
- Limitation of liability for decisions made using AIS outputs
- Data accuracy disclaimer (rule corpus may contain pending/provisional rules, tariff data may be stale)
- Acceptable use restrictions (no sanctions evasion, no fraudulent CoO preparation)
- Intellectual property ownership of AIS outputs vs. user-submitted case data
- Service availability expectations (no guaranteed uptime in v0.1)
- Termination and account suspension conditions
- Governing law and dispute resolution

**Suggested location:** `docs/legal/terms-of-service.md` (source), rendered at `afcfta.live/terms`

---

### 0.2 — Privacy Policy

**Gap:** No privacy policy exists. Data-strategy.md §14.1–14.5 documents what data is collected and where it resides, but this is internal documentation, not a user-facing privacy policy.

**Why it matters:** AIS collects email via Supabase Auth, stores user-created cases, input facts (HS6 codes, country pairs, production values), persisted decisions, and Q&A queries. The Supabase instance is hosted in Frankfurt (EU), making GDPR compliance mandatory. Vercel Analytics and Umami (PRD §12.1) add additional tracking obligations.

**Must address:**

- What personal data is collected (email, case data, query history, analytics)
- Legal basis for processing (consent for account creation, legitimate interest for analytics)
- Data residency (Frankfurt, EU — per data-strategy.md §14.3)
- Data retention periods (decisions are append-only and permanent per architecture commitment; user data soft-deletable)
- Third-party processors (Supabase, Vercel, Render/Fly.io, Anthropic for LLM calls, Sentry)
- User rights under GDPR (access, rectification, erasure, portability, objection)
- How to exercise data subject rights (contact method, response timeline)
- Cookie and tracking disclosure
- International data transfers (if applicable)

**Suggested location:** `docs/legal/privacy-policy.md` (source), rendered at `afcfta.live/privacy`

---

### 0.3 — Cookie / Consent Notice

**Gap:** No cookie or consent mechanism exists in the frontend.

**Why it matters:** The PRD §12.1 stack includes Vercel Analytics and Umami. Any analytics tracking on an EU-hosted service requires informed consent or a legitimate-interest basis with opt-out. The landing page (Stage 5, Prompt 30) has no consent banner.

**Must address:**

- What cookies and tracking technologies are used
- Purpose of each (analytics, auth session, preferences)
- Opt-in or opt-out mechanism depending on legal basis chosen
- Link to full privacy policy

**Suggested location:** Frontend component at `frontend/components/common/cookie-consent.tsx`

---

### 0.4 — Data Processing Agreement Template

**Gap:** No DPA template exists anywhere in the corpus.

**Why it matters:** PRD §5.2 explicitly plans Persona D (banks, DFIs, insurers) consuming the API programmatically. Afreximbank, Ecobank, and Stanbic are named in PRD §14.4 as shadow recruitment targets. No institutional partner will integrate without a DPA governing how their data (and their clients' data) is processed.

**Must address:**

- Roles (AIS as processor, partner as controller — or joint controller depending on use case)
- Sub-processors (Supabase, Anthropic, hosting providers)
- Data security measures
- Breach notification obligations and timelines
- Data deletion on contract termination
- Audit rights

**Suggested location:** `docs/legal/dpa-template.md`

---

### 0.5 — Source Data Attribution Page

**Gap:** No user-facing attribution page exists. Data-strategy.md §14.4 documents license obligations internally but they are not surfaced to users.

**Why it matters:** Specific legal obligations exist:

- WITS data is CC-BY-4.0 — attribution is legally required
- WTO TDF restricts redistribution — AIS stores only derived values, but the constraint must be documented
- AfCFTA agreement texts are AU publications, freely redistributable with citation
- tralac and TradeMark Africa content is copyrighted — AIS stores only derived assertions with citation
- National customs publications carry attribution requirements

**Must address:**

- Per-source attribution with license type
- Links to original source where available
- Statement of how each source is used (verbatim text vs. derived data)
- Compliance with CC-BY-4.0 attribution requirements for WITS

**Suggested location:** Rendered at `afcfta.live/sources` (partially addressed by landing page footer "Sources" link in Stage 5, Prompt 30, but no content exists)

---

### 0.6 — Acceptable Use Policy

**Gap:** No AUP exists.

**Why it matters:** AIS provides trade compliance intelligence for a continent-wide free trade area. The system could theoretically be used to prepare fraudulent Certificates of Origin, circumvent trade sanctions, or game preferential tariff access. An AUP establishes the boundaries.

**Must address:**

- Prohibited uses (sanctions evasion, fraudulent documentation, circumvention schemes)
- Compliance with applicable trade laws in the user's jurisdiction
- Responsibility for accuracy of user-submitted facts
- Right to suspend accounts engaged in prohibited activity
- Reporting mechanism for suspected misuse

**Suggested location:** `docs/legal/acceptable-use-policy.md`, rendered at `afcfta.live/acceptable-use` or incorporated into ToS

---

## T1 — Billing & Monetization

Architecture decisions must be made now. Implementation can follow during or after the pilot, but schema changes affecting the audit trail are harder to retrofit.

### 1.1 — Revenue Model Decision

**Gap:** PRD §16.3 explicitly defers this: "Revenue model — usage-based API, seat-based subscription, rev-share on funded deals, or mix. Revisit with pilot data."

**Why it matters:** The choice between usage-based, seat-based, and hybrid models affects database schema (metering tables), rate-limiting logic (tier-aware limits), and API key management (entitlements per key). M12 hardening wires rate limits per-principal with no concept of plan-based differentiation.

**Decision needed:**

- Pricing model for Persona C (exporter/broker) — likely seat-based or freemium
- Pricing model for Persona D (bank API) — likely usage-based
- Whether a free tier exists permanently or only during pilot
- Whether corridor access is tiered (all corridors vs. subset)

**Suggested location:** `docs/product/pricing-model.md`

---

### 1.2 — Entitlements / Subscription Schema

**Gap:** No schema exists for user entitlements. The `users` / `user_profiles` / `api_keys` tables from Stage 3 (handbook_stage_3 §8 frozen contracts) do not include plan, tier, or entitlement fields.

**Why it matters:** Without an entitlements table, there is no mechanism to enforce differentiated access (free vs. paid, basic vs. enterprise), track subscription status, or gate features by plan.

**Schema sketch (non-binding):**

- `subscriptions` table: user_id, plan_id, status (active/trial/cancelled/past_due), current_period_start, current_period_end, external_subscription_id (Stripe/provider reference)
- `plans` table: plan_id, name, tier, max_decisions_per_month, max_api_calls_per_day, corridors_allowed (JSONB or all), features (JSONB)
- FK from `api_keys` to `subscriptions` for Persona D usage-based billing

**Suggested location:** Migration added to Stage 5 or post-v0.1; design documented in `docs/architecture/entitlements.md`

---

### 1.3 — Payment Integration

**Gap:** No payment processor is mentioned anywhere in the corpus.

**Why it matters:** Even if the pilot is free, the plumbing must be designed so that enabling payments doesn't require a schema migration that disrupts the append-only audit trail.

**Decision needed:**

- Payment provider (Stripe is the default for SaaS; Lemon Squeezy for simpler setup; Paystack for African payment methods)
- Whether to support mobile money (critical for Persona C in West/East Africa)
- Webhook handling for subscription lifecycle events
- Invoice generation requirements

**Suggested location:** `docs/product/payment-integration.md`

---

### 1.4 — Usage Metering Infrastructure

**Gap:** `llm_call_log` tracks LLM costs. Prometheus metrics track HTTP request counts. But no per-user usage accounting exists that could drive billing.

**Why it matters:** You cannot bill for what you do not measure. Persona D API consumers need transparent usage reporting. Even for internal analytics, knowing "User X made 47 decisions this month across 3 corridors" is essential for pricing validation.

**Must track per user/API key:**

- Decisions computed per billing period
- API calls per billing period (by endpoint category)
- Corridors accessed
- LLM tokens consumed (for Q&A-heavy users)
- Storage used (case documents, if applicable post-v0.1)

**Suggested location:** New `usage_events` table or extension of existing metrics; design in `docs/architecture/usage-metering.md`

---

## T2 — Incident Response & Operational Maturity

These must be in place before pilot users rely on the system for real trade decisions.

### 2.1 — Incident Response Plan

**Gap:** The production runbook (production_runbook.md) covers deployment mechanics and rollback steps. It does not cover incident communication, triage workflow, or post-mortem process.

**Why it matters:** When a rule corpus update produces an incorrect eligibility verdict that a customs officer has already acted on, the response workflow matters more than the rollback command. Architecture §15.4 mentions "affected users get an in-app notice on next visit if their case included a flagged decision" but no implementation or process document exists.

**Must address:**

- Detection: how incidents are identified (Sentry alert, user report, replay mismatch, scraper failure)
- Severity classification (P0: incorrect eligibility verdict acted upon; P1: data staleness affecting live corridors; P2: degraded performance; P3: cosmetic/non-blocking)
- Triage owner and escalation path (solo founder context: personal phone alert for P0/P1)
- Communication: who is notified, through what channel, within what timeframe
- User notification mechanism for affected decisions
- Resolution and rollback decision tree
- Post-mortem template and cadence
- Specific playbooks for: replay mismatch, corpus update regression, LLM provider outage, database corruption, scraper producing bad data

**Suggested location:** `docs/ops/incident-response.md`

---

### 2.2 — SLA Definition

**Gap:** PRD §9.3 targets 99% monthly uptime as an internal target. No user-facing SLA or service-level expectation exists.

**Why it matters:** Persona A (customs officers) and Persona D (banks) will make decisions based on AIS availability. Even if you don't offer a contractual SLA with financial penalties in v0.1, you need a published service-level expectation so users know what to rely on.

**Must address:**

- Uptime target (99% monthly = ~7.3 hours downtime/month)
- Scheduled maintenance windows (if any)
- Degradation modes and what users should expect (LLM down → deterministic engine still works; database down → full outage)
- Exclusions (force majeure, planned maintenance, third-party provider outages)
- Status page location

**Suggested location:** `docs/legal/sla.md`, rendered at `afcfta.live/sla` or incorporated into ToS

---

### 2.3 — Monitoring Escalation Runbook

**Gap:** Stage 5 sets up daily replay crons (`0 3 * * *` UTC) and quarterly scraper crons (`0 6 1 */3 *` UTC). Data-strategy.md §10 documents refresh cadences. No document specifies what happens when these fail.

**Why it matters:** A silently failing scraper means tariff data goes stale. A silently failing replay cron means decision integrity is unverified. Both erode trust without any user-visible signal.

**Must address:**

- Alert routing: which Sentry alerts go to email, which go to phone
- Escalation timeline: if alert is unacknowledged after N minutes, what happens
- Per-job failure response:
  - Replay cron failure → immediate investigation (decisions may be non-replayable)
  - Scraper failure → flag affected corridors as stale; degrade gracefully to WITS Tier 2/3
  - Health check failure → restart sequence per production runbook
  - LLM provider failure → verify deterministic engine is unaffected; degrade Q&A
- On-call schedule (solo founder: always on-call; document backup plan)

**Suggested location:** `docs/ops/monitoring-escalation.md`

---

### 2.4 — Corpus Update Notification System

**Gap:** Data-strategy.md §13 covers internal immutability and versioning. No mechanism exists to notify users or API consumers when the rule or tariff corpus changes.

**Why it matters:** When Appendix IV is amended by a ministerial decision, AIS will update its PSR rules. Persona D bank integrations may cache decisions. Persona A officers may reference a prior AIS output. They need to know the corpus changed.

**Must address:**

- Corpus version identifier (e.g., `corpus:2026-04-16T03:00:00Z`)
- Notification channel: in-app banner, email digest, API response header (`X-Corpus-Version`), or changelog endpoint
- Per-update summary: what changed (which HS chapters, which corridors affected)
- Deprecation window: how long old corpus versions remain queryable (if at all)

**Suggested location:** Design in `docs/architecture/corpus-versioning.md`; implementation as API header + changelog endpoint

---

## T3 — Product Instrumentation & Analytics

Without these, you cannot learn from the pilot and cannot prioritize v0.2.

### 3.1 — Product Analytics Instrumentation Plan

**Gap:** PRD §12.1 names Vercel Analytics + Umami. No document specifies what events to track or what questions the analytics should answer.

**Why it matters:** After pilot launch, every product decision (what to build next, what's broken, what's confusing) depends on data you're either collecting or not.

**Must track:**

- **Acquisition funnel:** landing page → signup → first case → first decision → return visit
- **Feature usage:** which corridors queried, which HS codes queried, form vs. chat mode split, Q&A vs. eligibility query ratio
- **Engagement:** sessions per user per week, decisions per user per month, average turns per chat session
- **Friction points:** Q&A refusal rate, "insufficient facts" verdict rate, abandoned chat sessions, error encounters by type
- **Performance (user-perceived):** time-to-first-token, time-to-decision-card, cold-start latency

**Suggested location:** `docs/product/analytics-plan.md`

---

### 3.2 — In-App Feedback Mechanism

**Gap:** PRD §14.3 pre-launch checklist includes "Feedback capture loop (in-app 'send feedback' → inbox)." The Stage 5 handbook (38 prompts) never implements this. No prompt creates it.

**Why it matters:** Pilot users encountering confusing results, incorrect verdicts, or UX friction need a zero-effort way to report it from within the product. Email addresses in the footer are insufficient — the feedback must carry context (current case, current query, current decision).

**Must address:**

- Persistent "Send feedback" button in the chat UI
- Feedback payload: user message + current case ID + current decision ID + current URL + browser metadata
- Delivery: email to founder inbox (v0.1) or dedicated feedback table
- Acknowledgment to user

**Suggested location:** `frontend/components/common/feedback-button.tsx`; backend endpoint `POST /api/v1/feedback`

---

### 3.3 — Session Recording or Behavioral Analytics

**Gap:** Not mentioned anywhere in the corpus.

**Why it matters:** AIS is a chat-based product where UX friction is invisible without observation. You cannot see where Persona C (the SME exporter who has never classified a product at HS6) gets stuck, gives up, or misinterprets a result. Aggregate analytics show what happened; session recording shows why.

**Options (choose one):**

- PostHog (open-source, self-hostable, privacy-respecting)
- Hotjar (simpler, hosted)
- Umami extended with custom events (already in stack)

**Suggested location:** Implementation in frontend; configuration documented in `docs/product/behavioral-analytics.md`

---

## T4 — User Experience Gaps

These affect activation rate and pilot retention.

### 4.1 — Guided First-Run Experience

**Gap:** M13 landing page (Stage 5, Prompt 30) includes "Try a demo case" CTA and starter suggestion chips (Prompt 32). But there is no guided onboarding for a first-time user who does not know what an HS code is, what PSRs are, or how to describe their product.

**Why it matters:** Persona C (exporter/broker) is the largest addressable user base. The conversation design doc (conversation-design.md §2) defines conversation states but assumes the user knows enough to ask a meaningful first question. An SME exporter shipping shea butter from Accra may not know the difference between "HS 1504.20" and "shea butter."

**Must address:**

- First-login detection and welcome flow
- Progressive disclosure: "Tell me what you're shipping, where from, and where to" — not "Enter an HS6 code"
- Sample journey walkthrough (interactive, not just a video)
- Contextual tooltips on technical terms (HS code, CTH, value added, CoO)

**Suggested location:** `frontend/components/onboarding/`; design in `docs/product/onboarding-flow.md`

---

### 4.2 — User-Facing Help Center / FAQ

**Gap:** All documentation is developer-facing: runbooks, setup guides, API docs, architecture docs. No user-facing help content exists.

**Why it matters:** When a customs officer sees "confidence_class: partial" or a tariff card shows "Tier 3 — MFN baseline," they need to understand what that means without reading `docs/concepts/eligibility-engine.md`.

**Must address:**

- "What do the results mean?" — explanation of verdict states, confidence classes, tariff tiers
- "What is a rule of origin?" — plain-language explainer for Persona C
- "How do I prepare my documents?" — evidence checklist walkthrough
- "Why does AIS say 'insufficient facts'?" — common causes and how to fix them
- "How current is the data?" — freshness explanation per source type
- FAQ for each persona

**Suggested location:** Rendered at `afcfta.live/help`; content in `docs/user/help-center.md`

---

### 4.3 — Account Management UI

**Gap:** No mention of profile settings, password change, session management, or account deletion in any frontend prompt across all five stages.

**Why it matters:** GDPR requires the ability for users to delete their account. Basic account hygiene (change password, view active sessions, manage API keys for Persona D) is expected in any SaaS product.

**Must address:**

- Profile view/edit (name, email, organization)
- Password change (via Supabase Auth)
- Active sessions view
- Account deletion (triggers GDPR erasure workflow from data-strategy.md §14.5)
- API key management (for Persona D consumers)

**Suggested location:** `frontend/app/settings/`; design in `docs/product/account-management.md`

---

## T5 — API & Partner Readiness

Required before Persona D onboarding.

### 5.1 — API Changelog and Versioning Strategy

**Gap:** Architecture freezes contracts per stage (Stage 1–5 frozen contract tables). No external-facing changelog or versioning communication plan exists for API consumers.

**Why it matters:** When v0.2 adds or modifies endpoints, Persona D integrations may break. Partners need advance notice of breaking changes and a documented versioning policy.

**Must address:**

- Versioning scheme (URL path `/api/v1/`, `/api/v2/` — already in place; but no deprecation policy)
- Changelog format and publication cadence
- Breaking change notification timeline (minimum 30 days for partners)
- Backwards compatibility commitment per major version

**Suggested location:** `docs/api/changelog.md`, rendered at API docs; policy in `docs/api/versioning-policy.md`

---

### 5.2 — API Rate Limit Documentation by Tier

**Gap:** OpenAPI docs describe endpoints. PRD §8.7 specifies rate limits (10 rpm on assessment routes, 120 rpm elsewhere). But no documentation maps rate limits to consumer tiers or explains the regime to API partners.

**Why it matters:** A bank integration team needs to know: "How many decisions per second can we request? What happens when we hit the limit? Can we get a higher limit?"

**Must address:**

- Per-tier rate limits (when tiers exist)
- Rate limit headers in responses (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`)
- 429 response shape and `Retry-After` semantics
- Process for requesting limit increases

**Suggested location:** `docs/api/rate-limits.md`

---

### 5.3 — Sandbox / Staging Environment

**Gap:** No staging environment is documented. `docker-compose.prod.yml` is the only deployment configuration. No mention of a test environment for API partners.

**Why it matters:** Persona D bank integration teams will not test against production data. They need a sandbox with representative (but non-live) data, predictable behavior, and no risk of affecting real users.

**Must address:**

- Staging URL (e.g., `staging.afcfta.live` or `sandbox.afcfta.live`)
- Seed data that mirrors production structure without real user data
- Separate API keys for sandbox
- Documented differences between sandbox and production (data freshness, rate limits, feature flags)

**Suggested location:** `docs/api/sandbox.md`; infrastructure in `docker-compose.staging.yml`

---

### 5.4 — Webhook Infrastructure Design

**Gap:** Architecture §16 explicitly defers webhooks to post-v0.1. No design exists.

**Why it matters:** Persona D consumers need event-driven notification ("decision computed for case X") rather than polling. This doesn't need to be built for v0.1, but the design should exist so the schema accommodates it.

**Must address:**

- Event types (decision.computed, case.updated, corpus.updated)
- Webhook registration endpoint
- Retry policy and failure handling
- Signature verification for webhook payloads
- Schema for webhook_subscriptions table

**Suggested location:** `docs/architecture/webhooks-design.md`

---

## T6 — Security & Compliance Hardening

Partially addressed by M12 and audit prompts. Gaps remain.

### 6.1 — GDPR Data Subject Request Workflow

**Gap:** Data-strategy.md §14.5 states "Hard deletion (full GDPR erasure) is supported on request via admin tooling." No admin tooling, request intake process, or response-time commitment exists.

**Why it matters:** GDPR requires response to data subject requests within 30 days. With EU-hosted infrastructure, this is a legal obligation, not a nice-to-have.

**Must address:**

- Request intake (email address or in-app form)
- Identity verification before processing
- Scope of erasure (email, cases, facts, decisions — noting that decisions are anonymized per data-strategy.md §14.5, not deleted)
- Response timeline commitment (30 days per GDPR)
- Admin script or endpoint to execute erasure
- Audit log of erasure requests (retained separately for compliance)

**Suggested location:** `docs/ops/gdpr-dsr-workflow.md`; admin tooling at `backend/scripts/gdpr_erasure.py`

---

### 6.2 — Security Model Documentation

**Gap:** Build-plan.md M12 scope lists `docs/security.md` as a required deliverable: "docs/security.md — security model." This file does not exist in the project.

**Why it matters:** A published security model is expected by institutional partners (Persona D) and demonstrates due diligence for any compliance review.

**Must address:**

- Authentication model (Supabase JWT, API key for machine consumers)
- Authorization model (user-scoped data, IDOR prevention, admin routes)
- Data encryption (at rest via Supabase, in transit via TLS)
- Secret management practices
- Input validation and injection prevention
- Rate limiting and abuse prevention
- Dependency audit practices
- Vulnerability disclosure process

**Suggested location:** `docs/security.md`

---

### 6.3 — Penetration Test Record

**Gap:** M12 scope includes "Auth flow penetration test (manual: try expired tokens, malformed JWTs, IDOR)." No document records results or methodology.

**Why it matters:** Institutional partners will ask "have you done a pen test?" The answer needs to be documented, even if the test was manual and founder-conducted.

**Must address:**

- Test date and scope
- Methodology (manual auth flow testing, IDOR probing, input fuzzing)
- Findings and remediation status
- Known limitations of a self-conducted test

**Suggested location:** `docs/security/pentest-record.md`

---

## T7 — Operational Continuity

Solo founder risk mitigation.

### 7.1 — Bus Factor Documentation

**Gap:** All operational knowledge lives in the founder's head plus scattered docs. No single document enables a competent engineer to take over operations on short notice.

**Why it matters:** Solo founder. If incapacitated for two weeks, pilot users experience an unmonitored, potentially failing service with no one who can deploy, rollback, or respond to alerts.

**Must address:**

- "If I'm unavailable" emergency operations guide
- Ordered list of critical systems and access credentials (pointer to password manager, not plaintext)
- Deployment procedure (summarized from production runbook, but self-contained)
- Rollback procedure (summarized from rollback runbook)
- Contact list for hosting providers (Render/Fly, Supabase, Vercel, Anthropic)
- Who has access to what (GitHub, hosting dashboard, DNS, Sentry, database)

**Suggested location:** `docs/ops/emergency-operations.md` (encrypted or stored in password manager, not in git)

---

### 7.2 — Credential / Secret Inventory and Rotation Procedure

**Gap:** `.env.example` documents variable names but not the rotation procedure. No document lists all secrets, where they are stored, and how to rotate them without downtime.

**Why it matters:** API keys expire. Passwords leak. Supabase service role keys should be rotated periodically. Without a rotation procedure, the first forced rotation will be an incident.

**Must address:**

- Complete inventory of secrets (DATABASE_URL, API_AUTH_KEY, Supabase service role key, Supabase JWT secret, Anthropic API key, Sentry DSN, any OAuth secrets)
- Where each is stored (hosting provider env vars, local .env, CI secrets)
- Rotation procedure per secret (which can be rotated without downtime, which require a deploy)
- Rotation schedule (recommended cadence per secret type)

**Suggested location:** `docs/ops/secret-rotation.md`

---

### 7.3 — Backup Verification Schedule

**Gap:** Build-plan.md M12 lists "Backup restore drill" as an exit criterion. The Stage 5 audit prompt (stage_5_audit_prompt.md) includes a one-time backup verification. No recurring schedule exists.

**Why it matters:** Backups that are not periodically verified are not backups. A Supabase configuration change, a schema migration, or a storage limit breach could silently break backups.

**Must address:**

- Verification cadence (monthly recommended for v0.1 scale)
- Verification procedure (restore to scratch database, run integrity checks)
- Success/failure recording location
- Alert if verification is overdue

**Suggested location:** `docs/ops/backup-verification.md`

---

## Summary Checklist

| # | Item | Tier | Blocks Launch | Blocks Pilot | Status |
|---|------|------|---------------|--------------|--------|
| 0.1 | Terms of Service | T0 | Yes | Yes | Missing |
| 0.2 | Privacy Policy | T0 | Yes | Yes | Missing |
| 0.3 | Cookie / Consent Notice | T0 | Yes | Yes | Missing |
| 0.4 | DPA Template | T0 | No | No (pre-Persona D) | Missing |
| 0.5 | Source Data Attribution | T0 | Yes | Yes | Missing |
| 0.6 | Acceptable Use Policy | T0 | Yes | Yes | Missing |
| 1.1 | Revenue Model Decision | T1 | No | No | Deferred (PRD §16.3) |
| 1.2 | Entitlements Schema | T1 | No | No | Missing |
| 1.3 | Payment Integration | T1 | No | No | Missing |
| 1.4 | Usage Metering | T1 | No | No | Missing |
| 2.1 | Incident Response Plan | T2 | No | Yes | Missing |
| 2.2 | SLA Definition | T2 | No | Yes | Missing |
| 2.3 | Monitoring Escalation | T2 | No | Yes | Missing |
| 2.4 | Corpus Update Notifications | T2 | No | Yes | Missing |
| 3.1 | Analytics Plan | T3 | No | No | Missing |
| 3.2 | In-App Feedback | T3 | No | Yes | PRD listed; not built |
| 3.3 | Session Recording | T3 | No | No | Missing |
| 4.1 | First-Run Experience | T4 | No | No | Missing |
| 4.2 | User Help Center | T4 | No | No | Missing |
| 4.3 | Account Management UI | T4 | No | No | Missing |
| 5.1 | API Changelog Policy | T5 | No | No | Missing |
| 5.2 | Rate Limit Docs by Tier | T5 | No | No | Missing |
| 5.3 | Sandbox Environment | T5 | No | No | Missing |
| 5.4 | Webhook Design | T5 | No | No | Missing |
| 6.1 | GDPR DSR Workflow | T6 | Yes | Yes | Partial (policy exists; tooling missing) |
| 6.2 | Security Model Doc | T6 | No | No | Missing (M12 deliverable) |
| 6.3 | Pen Test Record | T6 | No | No | Missing (M12 deliverable) |
| 7.1 | Bus Factor Doc | T7 | No | Yes | Missing |
| 7.2 | Secret Rotation Procedure | T7 | No | Yes | Missing |
| 7.3 | Backup Verification Schedule | T7 | No | No | Missing |

**Total items: 30**
**Blocking pilot recruitment: 14**
**Blocking public launch: 8**

---

## Relationship to Existing Build Plan

This document does not replace or modify the build plan, PRD, or handbook. It identifies work that sits outside the current 14-milestone scope but is required for commercial operation.

**Recommended integration:**

- T0 items should be added as exit criteria to M13 (Demo readiness) or created as a new M14 milestone
- T1 items should be documented as architecture decisions now and scheduled for post-pilot implementation
- T2 items should be added as exit criteria to M12 (Hardening)
- T3–T7 items should be added to `BACKLOG.md` with target milestones

---

## Document Control

| Version | Date | Change |
|---------|------|--------|
| v0.1 | 2026-04-16 | Initial gap analysis. Derived from full corpus review of PRD, build plan, architecture, data strategy, five-stage handbook, production runbook, and all vibecoding prompt books. |
