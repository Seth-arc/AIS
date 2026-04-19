# AfCFTA Intelligence System — Product Requirements Document

**Version:** v0.1
**Status:** Approved for build
**Document date:** 2026-04-14
**Supersedes:** All documents in the legacy corpus (`/legacy/*`)
**Domain:** afcfta.live
**Author of record:** Solo founder (AI-assisted build)

---

## 0. How to read this document

This PRD is the single source of truth for what v0.1 is, who it serves, how it behaves, and what "done" means. Four companion documents depend on it and must stay consistent with it:

| Doc | Purpose | Status |
|---|---|---|
| `data-strategy.md` | Tariff source tiers, corridor-by-corridor coverage plan, ingestion workflow, honest-gap representation | Present in `source_of_truth_docs/` |
| `architecture.md` | Schema, service boundaries, join keys, router logic, hosting topology | Present in `source_of_truth_docs/` |
| `build-plan.md` | Milestone-by-milestone plan with entrance/exit criteria | Present in `source_of_truth_docs/` |
| `handbook.md` | 5-stage, 200–300 prompt vibecoding handbook derived mechanically from docs 1–4 | Implemented as staged handbooks in `handbook_stages/` |

If anything in this PRD conflicts with a legacy document, this PRD wins. Legacy documents are archived for historical reference only.

---

## 1. Executive summary

**AfCFTA Intelligence System (AIS)** is a deterministic decision-support platform for African trade compliance, delivered through a ChatGPT-style interface at afcfta.live.

For any product (HS6 code) across 13 initial African trade corridors, AIS answers five concrete questions — qualification, pathway, tariff, evidence, constraints — using only structured rules and sourced data. It never guesses, never produces probabilistic scores on legal decisions, and always cites its sources.

v0.1 is the **wedge**. The **end-state** is an operating system for economic compliance and trade decisions in Africa, with adjacent decision modules (trade finance, insurance, certificate issuance, customs filing) plugging into the same decision substrate. v0.1 does not build those modules — it builds the substrate so they can be added without architectural rewrite.

**Pilot strategy:** Build first on afcfta.live with all 13 corridors functional, then recruit pilot users (exporters, brokers, customs officers, policy analysts) against the working demo.

**Cost to pilot readiness:** $0 (free-tier stack, owned domain).

---

## 2. Problem statement

### 2.1 What users face today

Intra-African trade is governed by the African Continental Free Trade Area (AfCFTA) agreement, which layers on top of pre-existing regional trade agreements (ECOWAS, EAC, SADC, COMESA, SACU, WAEMU). For any given shipment, answering "can I qualify for preferential treatment, and at what rate?" requires:

1. Correctly classifying the product at the HS6 level
2. Finding the Product-Specific Rule of Origin (PSR) in Appendix IV of the AfCFTA Rules of Origin
3. Understanding which of several legal pathways (Wholly Obtained, Change of Tariff Heading, Value-Added, Specific Process) might apply
4. Verifying the production facts against the rule
5. Knowing which tariff schedule applies — AfCFTA-deposited, regional RTA fallback, or MFN floor
6. Knowing what evidence (certificate of origin, supplier declarations, transport documents) must be assembled
7. Knowing whether the rule itself or the corridor is in agreed, provisional, or pending status

Each of these steps today requires consulting fragmented sources: PDF legal texts, national customs websites, policy trackers, or expensive advisory services. The result is that most African exporters never claim AfCFTA preferences they are entitled to, and those who do often get rejected at the border for preventable documentation gaps.

### 2.2 What current tools don't solve

- **RAG chatbots over trade law** give eloquent but unverifiable answers. They cannot be used for legally defensible decisions because they can hallucinate rule text and invent provisions.
- **Commercial tariff databases** (MacMap, SmartExport) are paywalled, optimized for large shippers, and opaque about the AfCFTA status of their data.
- **Government portals** are authoritative per-country but inconsistent across corridors and non-queryable in aggregate.
- **Customs brokers** provide judgment but don't scale, and their knowledge is not portable.

### 2.3 What AIS solves

AIS is the first system that:

- Answers trade-compliance questions **deterministically** (the same inputs always produce the same outputs, with a reproducible audit trail)
- Delivers answers through a **ChatGPT-style conversational surface** that matches how users actually ask questions
- Is **honest about coverage gaps** — if an AfCFTA tariff schedule has not been deposited, the tool says so, falls back to the next best preference, and explains the fallback
- Is **priced accessibly** for the target market (free during pilot; affordable post-pilot)
- Exposes **partner-facing APIs** so banks, insurers, and customs platforms can consume decisions directly

---

## 3. Vision and end-state

### 3.1 The wedge

v0.1 ships a deterministic AfCFTA eligibility + tariff + evidence engine with narrative legal Q&A, for 13 corridors, accessible through a ChatGPT-style UI and a REST API.

### 3.2 The end-state (not in v0.1, architecture must not preclude)

AIS becomes the **operating system for economic compliance and trade decisions in Africa** — a decision substrate on which adjacent decisions plug in:

| Adjacent decision | Description | Horizon |
|---|---|---|
| Trade finance readiness | Given the same facts used for eligibility, output a structured readiness signal a bank or lender can consume to underwrite invoice, PO, or LC financing | Post-v0.1 |
| Trade credit insurance | Same facts + buyer/country risk signals drive an insurance recommendation | Post-v0.1 |
| Certificate of Origin issuance support | Prepare and validate CoO applications against authority checklists (not the issuing authority; the preparation layer) | Long-term |
| Customs declaration filing support | Pre-validate SAD/C-88 declarations against tariff and origin outputs | Long-term |
| Payment rails / FX | Link decisions to FX hedging and payment instruments | Long-term |
| KYC/AML signals | Layer trader-level risk onto transactional decisions | Under evaluation |
| Non-AfCFTA regimes | EU-Africa EPAs, AGOA, GSP — same engine, different ruleset | Long-term |
| Services trade | Rules of origin for services (post-AfCFTA Phase II) | Under evaluation |

**Explicitly out of the end-state vision:** freight/logistics booking.

### 3.3 What this framing commits v0.1 to

The v0.1 build must bake in four architectural commitments (Section 10) so that adjacent decisions can be added without refactoring the eligibility engine.

---

## 4. v0.1 product definition

### 4.1 What v0.1 is

A web application at **afcfta.live** offering a single chat-style interface where users ask trade-compliance questions in natural language and receive:

- Deterministic structured answers to qualification, pathway, tariff, evidence, and constraint questions (rendered as rich cards inline in the chat)
- Cited narrative answers to legal/interpretive questions (streamed with inline source citations)
- Persistent history across sessions, organized by **cases**
- A partner-facing REST API exposing the same decisions

### 4.2 What v0.1 is not

- Not a customs filing system
- Not a certificate of origin issuer
- Not a trade finance lender or insurer
- Not a generic trade-law chatbot (it answers the five questions deterministically; it does not free-form speculate on case outcomes)
- Not a freight/logistics platform
- Not a classification tool (assumes the user knows or can look up their HS6; we do not guess HS6 from product descriptions in v0.1)

### 4.3 The five questions v0.1 answers

For any HS6 product + exporter-country + importer-country + production facts:

| # | Question | Output type |
|---|---|---|
| 1 | **Qualification** — Does this product qualify for AfCFTA preferential treatment? | Boolean + confidence class |
| 2 | **Pathway** — Under which legal rule does it qualify (WO / CTH / VNM / VA / PROCESS / combined)? | Pathway code + verbatim rule text + legal citation |
| 3 | **Tariff** — What preferential and base rates apply on this corridor this year? | Structured rate record with source tier, provenance, and gap-honesty annotation |
| 4 | **Evidence** — What documents are required to support the claim? | Checklist with document names, issuing authority, required fields |
| 5 | **Constraints** — What legal, status, or operational constraints apply? | Structured constraints (rule_status, tariff_status, corridor_status, pending flags) |

Every answer is **auditable** (reproducible from the same inputs), **cited** (every claim links to a source), and **honest** (missing data is declared, not hidden).

---

## 5. Personas

### 5.1 Primary personas (all three served in v0.1)

#### Persona A — Competent Authority Officer

**Who:** Customs officers, origin-verification staff at national customs authorities, competent authority officers designated under AfCFTA.

**Primary need:** Legal defensibility. When an officer challenges or approves an origin claim, they need to point to the exact rule, the exact source, and the exact facts on which the decision rests.

**How they use AIS:**
- Look up the PSR for an HS6 code and see verbatim legal text with a source citation
- Verify an exporter's claim against the required evidence checklist
- Understand rule status (agreed / provisional / pending) before ruling
- Export a case memo with full audit trail

**Success signal:** An officer can defend an AIS-informed decision in an administrative appeal.

#### Persona B — Policy Analyst

**Who:** Trade ministry staff, regional economic community (REC) secretariat staff, AU AfCFTA Secretariat staff, think-tank and academic researchers.

**Primary need:** System-level insight. Which corridors are implementation-ready? Which PSRs remain pending or contested? How does a proposed tariff change ripple across the system?

**How they use AIS:**
- Query rule status and schedule deposits across corridors
- Identify coverage gaps (which HS chapters have the most pending rules?)
- Run scenario queries ("what if Nigeria deposits its schedule for HS Chapter 85?")

**Success signal:** An analyst produces a monthly corridor-readiness brief sourcing AIS data.

#### Persona C — Exporter / Customs Broker / SME Trader

**Who:** SME manufacturers, agricultural exporters, freight forwarders, customs brokers preparing shipments.

**Primary need:** Actionable clarity before shipment. Can I claim the preference? What must I produce? What rate will I pay if I can't?

**How they use AIS:**
- Ask in plain language about a specific shipment
- Get a pass/fail answer with reasons
- Download an evidence checklist to share with their supplier
- Save the decision against a case for later reference or dispute

**Success signal:** An exporter ships with an AfCFTA CoO and clears at the destination without rejection.

### 5.2 Shadow persona (not a chat user; served via API)

#### Persona D — Bank / Financier / Insurer

**Who:** Trade finance desks at African commercial banks, DFIs (Afreximbank, TDB), trade credit insurers.

**Primary need:** Structured, machine-readable decision data they can consume programmatically to inform underwriting or insurance decisions.

**How they use AIS:**
- Call the partner API with an HS6 + corridor + facts
- Receive a structured decision they can combine with their own risk models
- Link to a persisted decision ID for audit reference

**Note:** Persona D does not use the chat UI. They consume the API. v0.1's obligation to Persona D is that **the API exists and is clean**, not that any specific partner has integrated. Persona D recruitment begins post-pilot.

---

## 6. User experience model

### 6.1 Surface: single ChatGPT-style interface

Users land on afcfta.live and see a chat interface. There is no form-based query mode, no separate "results page," no tab-based navigation within the query flow. The chat is the product.

### 6.2 Turn flow

On each user turn, the system:

1. Accepts a natural-language input
2. Routes the turn internally (Section 6.3)
3. If the turn triggers the deterministic engine: runs the engine, renders a rich result card inline in the chat thread, and streams a natural-language summary around the card
4. If the turn triggers the Q&A service: streams a cited narrative answer
5. If both: engine result card rendered first, narrative context streamed after
6. Persists the turn to the underlying case

### 6.3 The router

A thin **orchestrator** sits between the chat UI and the two services. On each turn, the router:

1. Extracts structured intent from the user input (intent classification: eligibility / tariff / evidence / legal / narrative / ambiguous)
2. Extracts candidate facts (HS6 mentions, country mentions, values, modes)
3. Dispatches to the appropriate service(s)
4. Composes the response

**The router is allowed to use an LLM for intent and fact extraction.** It is **not allowed** to answer eligibility, pathway, tariff, or evidence questions directly. Its role is strictly dispatch and composition. This preserves the determinism guarantee: the *answer* is deterministic even if the *routing* is LLM-assisted.

### 6.4 Rich cards

When the deterministic engine runs, its output renders as a structured card embedded in the chat turn. Card components:

- **Verdict header:** Eligible ✓ / Not Eligible ✗ / Insufficient Facts ⚠
- **Pathway block:** Rule code, verbatim text, legal citation
- **Tariff block:** Preferential rate, base rate, source tier, gap annotation if applicable
- **Evidence block:** Checklist with required/optional indicators
- **Constraints block:** Rule status, tariff status, warnings
- **Audit footer:** Decision ID, rule version, timestamp, "view full trace" link

### 6.5 Multi-turn and cases

- A chat thread is bound to a **case** (Section 10.3). Users can have multiple cases.
- Facts accumulate across turns within a case. "It's shea butter" → "from Ghana" → "heading to Nigeria" → "value is $50k" progressively populates the case's fact set.
- Users can revise a fact ("actually, the value is $75k") and the router re-runs relevant decisions.
- Cases persist across sessions. Users return and resume.

### 6.6 Citations are interactive

Every source citation in every response — whether from the deterministic engine or the Q&A service — is clickable. Clicking opens a pane showing the exact source document, page or section, retrieval timestamp, and a link to the original PDF in storage.

### 6.7 "Gap-honest" UX is first-class

When a tariff schedule has not been deposited for a corridor (ZAF-NGA, most ZAF-KEN lines, many intra-ECOWAS lines), the tariff card displays:

> **AfCFTA preferential rate: Not yet deposited**
> **Falling back to:** ECOWAS CET preferential rate of X% (source: WITS, retrieved 2026-04-10)
> **MFN applied rate would be:** Y%
> **What this means:** You cannot claim AfCFTA preference on this line today. The regional preference applies instead.

This is a designed state, not an error state. It is styled, informative, and includes a "track this line" affordance that notifies the user when the schedule is eventually deposited.

---

## 7. Corridor scope

### 7.1 v0.1 covers 13 corridors, bidirectional

**ECOWAS (6):**
- NGA ↔ GHA
- NGA ↔ CIV
- NGA ↔ SEN
- GHA ↔ CIV
- GHA ↔ SEN
- SEN ↔ CIV

**EAC (5):**
- KEN ↔ RWA
- TZA ↔ RWA
- UGA ↔ RWA
- TZA ↔ KEN
- TZA ↔ UGA

**Cross-regional (2):**
- ZAF ↔ KEN
- ZAF ↔ NGA

That is 13 corridors × 2 directions = **26 directional pairs** for the engine to compute.

> **Note:** This document uses ISO 3166-1 alpha-3 codes throughout: GHA, NGA, CIV, SEN, KEN, TZA, UGA, RWA, ZAF. The `app/core/countries.py` registry is the single source of truth for code mappings.

### 7.2 Coverage expectations by corridor

| Corridor | Expected best tariff tier | Rationale |
|---|---|---|
| NGA-GHA, NGA-CIV, NGA-SEN, GHA-CIV, GHA-SEN, SEN-CIV | ECOWAS CET (Tier 2) or better | ECOWAS has an active preferential regime. AfCFTA schedules vary. |
| KEN-RWA, TZA-RWA, UGA-RWA, TZA-KEN, TZA-UGA | EAC CU (Tier 1 via customs-union uniformity) | EAC is a customs union; intra-EAC originating goods move at 0%. |
| ZAF-KEN | Largely MFN (Tier 3) with partial AfCFTA coverage | No pre-existing SADC↔EAC preferential regime. |
| ZAF-NGA | Largely MFN (Tier 3) with partial AfCFTA coverage | No pre-existing SADC↔ECOWAS preferential regime. This is a feature: the engine demonstrates honest partial coverage. |

### 7.3 Out of scope for v0.1

- Any corridor not listed above (including COMESA corridors, SACU-internal corridors beyond ZAF, all North African corridors)
- Non-AfCFTA preferential regimes (EU-Africa EPAs, AGOA, GSP) — deferred to long-term roadmap
- Services trade corridors
- Burundi (BUR dropped from EAC set for data clarity)

Expansion beyond v0.1 is a **data-acquisition roadmap**, not a code change. The ingestion pipeline handles new corridors by ingesting new sources; no engine refactor required.

---

## 8. Functional requirements

### 8.1 Core deterministic engine

| ID | Requirement |
|---|---|
| F-E-01 | Accept an HS6 code + exporter-country + importer-country + fact set and return a deterministic eligibility decision. |
| F-E-02 | Support the five legal pathways: Wholly Obtained (WO), Change of Tariff Heading (CTH), Value Non-originating Materials (VNM), Value Added (VA), Specific Process (PROCESS), and combined expressions (AND/OR) thereof. |
| F-E-03 | For any HS6 code without an explicit PSR, apply the General Rules of Origin fallback. |
| F-E-04 | Return the pathway satisfied (if any), verbatim rule text, legal citation, source document ID, and rule version. |
| F-E-05 | Return `missing_facts` (required facts not provided) as a structured list, not as a narrative paragraph. |
| F-E-06 | Return `confidence_class`: `complete` (all facts present), `partial` (some facts missing, decision still reachable), `insufficient` (cannot decide). Never a probabilistic score. |
| F-E-07 | Persist every decision to the `decisions` table with a content hash of inputs for replay. |
| F-E-08 | Support replay: given a decision ID, re-run with the exact rule version and facts and verify byte-identical output. |

### 8.2 Tariff resolution

| ID | Requirement |
|---|---|
| F-T-01 | For a given HS6 + corridor + year, return the applicable preferential rate, base rate, source tier, source ID, and retrieval timestamp. |
| F-T-02 | Fall back across tiers in order: AfCFTA deposited → regional RTA (ECOWAS CET / EAC CU / SACU / WAEMU) → MFN applied. |
| F-T-03 | If no rate is found at any tier, return a structured "no data" response — never null, never silent. |
| F-T-04 | Support tariff status annotations: `deposited`, `provisional`, `pending`, `mfn_fallback`, `no_data`. |

### 8.3 Evidence requirements

| ID | Requirement |
|---|---|
| F-V-01 | For any rule type (WO/CTH/VNM/VA/PROCESS), return a deterministic evidence checklist. |
| F-V-02 | Evidence items carry: document name, issuing authority, required fields, and whether mandatory or conditional. |
| F-V-03 | Evidence requirements are stored in a `evidence_requirement` table keyed to rule type and corridor (some corridors have additional national requirements). |

### 8.4 Narrative legal Q&A

| ID | Requirement |
|---|---|
| F-Q-01 | Answer narrative/interpretive questions about AfCFTA rules, general rules of origin, ministerial decisions, and corridor implementation status. |
| F-Q-02 | Every sentence in a Q&A response links to at least one cited source chunk with source ID, section, and page/paragraph. |
| F-Q-03 | Q&A refuses to answer the five deterministic questions. If asked "does this qualify," it responds: "Let me run that through the eligibility engine" and triggers the deterministic path. |
| F-Q-04 | Q&A uses pgvector similarity + metadata filters over the indexed source corpus. |

### 8.5 Cases and facts

| ID | Requirement |
|---|---|
| F-C-01 | Users can create, name, view, list, and close cases. |
| F-C-02 | Each case has a fact set. Facts carry: key, value, provenance (user/extracted/inferred), timestamp, trust level. |
| F-C-03 | Cases persist across sessions (auth required). |
| F-C-04 | Users can attach uploaded documents to a case. Documents are stored in Supabase Storage with presigned URLs. |

### 8.6 Chat and router

| ID | Requirement |
|---|---|
| F-R-01 | Natural-language input is routed to the correct service(s) with intent classification accuracy measurable against a test set. |
| F-R-02 | Routing is logged (inputs, extracted intent, dispatched service, services' outputs) for debugging. |
| F-R-03 | If intent is ambiguous, default to eligibility engine first, then Q&A for context. |
| F-R-04 | Routing is stateless per-turn; fact persistence happens at the case layer, not the router. |

### 8.7 Partner API

| ID | Requirement |
|---|---|
| F-A-01 | Every capability available through the chat UI is available via versioned REST API at `/api/v1/*`. |
| F-A-02 | API endpoints are OpenAPI-documented; docs are auto-generated and publicly viewable. |
| F-A-03 | Authentication via API key (header `X-API-Key`) for all protected routes. |
| F-A-04 | Health endpoints are public. |
| F-A-05 | Rate limits apply per Architecture §11.4. Summary: 10 rpm/principal on assessment routes (POST /decisions), 30 rpm/user on chat and Q&A, 120 rpm/principal on lookups, 60 rpm/IP on public endpoints. |

### 8.8 Audit and provenance

| ID | Requirement |
|---|---|
| F-U-01 | Every decision links to: the facts used (by fact row IDs), the rule version applied (by rule ID + version), and the source documents (by source ID). |
| F-U-02 | Users can export a case memo containing the full decision trace in PDF or JSON. |
| F-U-03 | Every source citation resolves to the original PDF in object storage. |

---

## 9. Non-functional requirements

### 9.1 Determinism

- The deterministic engine path must be free of LLMs, randomness, and external calls during evaluation.
- Identical inputs (same fact set, same rule version, same schedule snapshot) must produce byte-identical outputs.
- Replay from any persisted decision must succeed.

### 9.2 Performance

- Chat turn latency (perceived, first token): < 2 seconds for deterministic path, < 1 second to start streaming Q&A.
- Deterministic engine evaluation: < 500 ms p95 excluding network.
- API endpoints: < 300 ms p95 for lookups, < 1 s p95 for decisions.

### 9.3 Availability

- Pilot target: 99% monthly uptime.
- Free tier constraint: some hosting options spin down after idle; acceptable pre-user but must be addressed before inviting pilots (Section 14.3).

### 9.4 Security

- No secrets in source control. All secrets via env vars.
- API key rotation without downtime.
- All database access via parameterized queries. No string-built SQL.
- PII minimized: only email for auth; no KYC data in v0.1.

### 9.5 Observability

- Structured JSON logs with `request_id` correlation.
- Every error returns a structured envelope with a traceable `request_id`.
- Decision traces queryable by decision ID.

### 9.6 Data integrity

- All tables that carry legal weight (rules, schedules, decisions) are append-only or versioned.
- Source documents are immutable once ingested; updates create new versions.
- Every ingested rate/rule row carries a `retrieved_at` timestamp and `source_id`.

---

## 10. Architecture commitments (v0.1, non-negotiable)

These four commitments are baked in v0.1 to enable the end-state without a rewrite. Full schema is in `architecture.md`.

### 10.1 Facts as first-class entities

Facts are rows in a `facts` table keyed to a case. Each fact carries `key`, `value`, `provenance`, `source`, `timestamp`, `trust_level`. The eligibility engine and every future decision module (financing, insurance) read from this same table.

### 10.2 Decisions as first-class persisted entities

Every eligibility evaluation writes a row to a `decisions` table with: case ID, fact set hash, rule version, pathway outcome, tariff outcome, confidence class, timestamp, and a content hash of inputs. Replay re-runs any stored decision and verifies byte-identical output.

### 10.3 Cases as the container

Every chat thread is bound to a `case`. Cases own facts, decisions, attached documents, and notes. Users manage multiple cases. Every future adjacent decision attaches to a case.

### 10.4 API-first design

The chat UI is a client of `/api/v1/*`. There are no chat-only endpoints with hidden logic. When a bank integrates later, they get the same API. The Next.js frontend calls FastAPI through thin proxy routes; no business logic lives in the frontend.

---

## 11. Data strategy summary

Full detail in `data-strategy.md`. Summary here for PRD completeness.

### 11.1 Rule corpus (Problem A — finite, authoritative, fixable)

- **Appendix IV (Product-Specific Rules)** — structured parse into `psr_rule`, `psr_rule_component`, `eligibility_rule_pathway`, `hs6_psr_applicability`.
- **General Rules of Origin** — structured fallback logic.
- **Ministerial decisions, guidance notes, circulars** — indexed into pgvector for Q&A.
- **Evidence requirement catalog** — curated table keyed to rule type and corridor.

### 11.2 Tariff corpus (Problem B — real-world data gap, managed honestly)

Three-tier sourcing:

| Tier | Source | Reliability |
|---|---|---|
| 1 — National preferential | SARS, NCS (Nigeria), GRA (Ghana), KRA (Kenya), DGD (Côte d'Ivoire), Rwanda RRA, Tanzania TRA, Uganda URA, Senegal DGD | One scraper per country; quality varies |
| 2 — Regional RTA | WITS (World Bank) — ECOWAS CET, EAC CU, SACU, WAEMU | Public SDMX API, reliable |
| 3 — MFN baseline | WITS + WTO Tariff Download Facility | Always available; this is the floor |

Dropped sources: MacMap (ToS), AU AfCFTA Secretariat direct (no public API), UNCTAD TRAINS direct (redundant with WITS).

Every rate row in `tariff_schedule_rate_by_year` carries `source_tier`, `source_id`, `retrieved_at`, `provenance_url`. The engine exposes these in every response.

(Note: the legacy schema name `tariff_schedule_rate_by_year` is superseded by `tariff_rate` in the current architecture.)

### 11.3 Status corpus

- Rule status and schedule deposit status tracked in `status_assertion` table.
- Updated from tralac, TradeMark Africa, and direct observation.
- Drives the `rule_status` and `tariff_status` overlay in every response.

---

## 12. Technology stack

### 12.1 Confirmed stack

| Layer | Choice | Rationale |
|---|---|---|
| Backend API | FastAPI (Python 3.12) | AI-assisted coding productivity, OpenAPI free, async-ready |
| Backend hosting | Fly.io (free trial credits) or Render free tier | Free until pilot users; migrate to paid Railway/Fly post-pilot |
| Database | Supabase (Postgres + pgvector) | Free tier includes Postgres, pgvector, Auth, 500MB, Storage |
| ORM | SQLAlchemy 2.0 async | Mature, AI-coding-friendly |
| Migrations | Alembic | Standard with SQLAlchemy |
| Object storage | Supabase Storage (1 GB free) | Colocated; migrate to Cloudflare R2 if exceeded |
| Vector DB | pgvector (in Supabase Postgres) | Colocated with source metadata; no second DB |
| Frontend | Next.js 15 App Router + TypeScript | AI-assisted coding, Vercel-native, streaming UX |
| Styling | Tailwind CSS + shadcn/ui | Polished default; low-effort UI |
| Frontend hosting | Vercel (free tier) | Next.js-native, free for pilot scale |
| LLM for router + Q&A | Anthropic Claude API (Sonnet 4.x) | Determinism path is LLM-free; LLM only for routing and Q&A composition |
| Domain | afcfta.live (owned) | — |
| Auth | Supabase Auth | Free, email + OAuth |
| Analytics | Vercel Analytics + self-hosted Umami | Free, privacy-respecting |
| Error tracking | Sentry free tier | Standard |

**Total cost until pilot users: $0.**

### 12.2 Deferred / post-pilot

- Paid hosting tier migration (Railway ~$25/mo or Fly paid)
- Cloudflare R2 migration if source PDFs exceed 1 GB
- Paid LLM budget scaling

---

## 13. Success criteria

v0.1 is "done" when all of the following are true.

### 13.1 Functional success

- [ ] All 26 directional corridor pairs return a structured answer to any of the five questions for any HS6 code in scope.
- [ ] The deterministic engine evaluates correctly against a golden test set of ≥ 50 hand-curated cases spanning all five pathways and all 13 corridors.
- [ ] Every decision is persisted and replayable (byte-identical re-run from decision ID).
- [ ] Every response carries full source citations that resolve to stored PDFs.
- [ ] "No preference deposited" scenarios (notably ZAF-NGA lines) render in the designed gap-honest UX state, not as errors.
- [ ] The narrative Q&A service answers 20 curated test questions with acceptable citation quality and never issues an eligibility verdict.
- [ ] The partner API is fully OpenAPI-documented and externally callable with an API key.
- [ ] All three personas can complete their core journey end-to-end without support.

### 13.2 Quality success

- [ ] Test coverage ≥ 85% on services layer.
- [ ] Zero LLM calls on the deterministic path (enforced by test).
- [ ] No business logic in frontend (enforced by review).
- [ ] All four architecture commitments (Section 10) verifiable in schema and code.

### 13.3 Operational success

- [ ] Deployed to afcfta.live with HTTPS.
- [ ] Structured logging with request ID correlation.
- [ ] Error tracking configured and alerting.
- [ ] Database migrations run automatically on deploy.
- [ ] Rollback runbook documented and tested.

### 13.4 Demo-readiness

- [ ] A 10-minute guided demo script exists that covers: exporter happy path, officer audit path, analyst scenario query, a gap-honest ZAF-NGA moment, and a multi-turn case.
- [ ] The demo can be run live by a non-engineer.

### 13.5 Not required for v0.1

- Pilot users recruited (that's the *next* phase; v0.1 completion unlocks recruitment)
- Paid-tier hosting
- Adjacent decision modules (trade finance, insurance)
- Non-AfCFTA regimes
- Corridors beyond the 13

---

## 14. Pilot recruitment plan

### 14.1 Strategy: build first, recruit against the working demo

v0.1 is built to completion on afcfta.live before pilot outreach begins. This prevents scope drift from partial-product feedback and gives recruits a credible artifact to evaluate.

### 14.2 Target pilot cohort (post-v0.1)

- **3–5 SME exporters** across the ECOWAS and EAC corridors (shea, cocoa, cashew, textiles, light manufacturing)
- **2–3 customs brokers** in Lagos, Accra, Nairobi, Dar es Salaam
- **1–2 policy analysts** from a REC secretariat or trade ministry
- **1–2 customs authority officers** (aspirational; requires introductions)

### 14.3 Pre-launch checklist (before recruiting)

- [ ] Domain live, HTTPS, polished landing page
- [ ] Hosting upgraded from "spin-down after idle" to always-on (migrate from Render free → Fly paid or Railway ~$5–25/mo)
- [ ] Email/auth flow tested
- [ ] Demo video recorded (5 min) embedded on landing page
- [ ] Feedback capture loop (in-app "send feedback" → inbox)
- [ ] Status page published

### 14.4 Recruitment channels

- LinkedIn outreach (SME exporter associations, customs brokers)
- Direct intros via tralac, TradeMark Africa, ECOWAS Chamber, EABC
- AfCFTA-Secretariat engagement (longer-term relationship; not a v0.1 pilot gate)
- Trade finance desks at Afreximbank, Ecobank, Stanbic — Persona D shadow recruitment

---

## 15. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Tariff data for a target corridor remains unsourceable | High | Medium | Gap-honest UX makes missing data a feature; Tier 3 MFN always available as floor |
| PSR parse accuracy below threshold on rebuild | Medium | High | Golden test set gates parser promotion; human review queue for low-confidence rows |
| Router misclassifies intent and routes deterministic questions to Q&A | Medium | High | Router test set with ≥ 95% classification accuracy requirement; engine refusal guardrail in Q&A service |
| Supabase free tier exceeded | Low in v0.1 | Low | Monitor usage; $25/mo paid tier if needed; migration path to Railway/Neon documented |
| Chat UX feels sluggish on cold-start hosting | High pre-launch | Medium | Upgrade to paid hosting before pilot invites |
| Pilot users don't materialize post-v0.1 | Medium | High | Multiple channels identified; v0.1 polish enables inbound interest; worst case extends to v0.15 with targeted outreach investment |
| Solo-founder execution risk | High | High | Strict doc discipline (this PRD + 4 companions + handbook); AI-assisted build; weekly milestone checkpoints |

---

## 16. Open questions deferred to post-v0.1

These are parked, not forgotten. v0.1 architecture must not preclude any of them.

1. **Wedge+stub vs wedge-only** — whether to ship a minimal financing-readiness signal in v0.1. Current decision: wedge-only. Revisit after pilot feedback.
2. **Pilot user target (exporter vs bank vs both)** — current strategy is exporter+broker+analyst for v0.1 chat UX; bank via API is shadow. Revisit after pilot feedback.
3. **Revenue model** — usage-based API, seat-based subscription, rev-share on funded deals, or mix. Revisit with pilot data.
4. **KYC/AML** — plausibly in vision. Defer schema decision until a financing module is specified.
5. **Services trade** — plausibly in vision. Defer until AfCFTA Phase II rules stabilize.

---

## 17. Glossary

| Term | Definition |
|---|---|
| AfCFTA | African Continental Free Trade Area |
| CET | Common External Tariff |
| CIV | Côte d'Ivoire (ISO code) |
| CoO | Certificate of Origin |
| CTH | Change of Tariff Heading (a pathway) |
| EAC | East African Community (customs union) |
| ECOWAS | Economic Community of West African States |
| HS6 | Harmonized System 6-digit product code |
| MFN | Most Favoured Nation (WTO default tariff) |
| NGA | Nigeria (ISO code) |
| PROCESS | Specific Process (a pathway) |
| PSR | Product-Specific Rule (of origin) |
| RTA | Regional Trade Agreement |
| SACU | Southern African Customs Union |
| SADC | Southern African Development Community |
| VA | Value Added (a pathway) |
| VNM | Value of Non-originating Materials (a pathway) |
| WAEMU | West African Economic and Monetary Union |
| WITS | World Integrated Trade Solution (World Bank) |
| WO | Wholly Obtained (a pathway) |
| ZAF | South Africa (ISO code) |

---

## 18. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-14 | Initial approved draft. Supersedes legacy corpus. |
| v0.2 | 2026-04-18 | Errata applied: ISO-3 codes corrected throughout (TZ→TZA, UG→UGA per Issue 8). Rate limit spec updated to reference architecture §11.4 (Issue 14). Legacy tariff table name note added (Issue 16). |

**Next document in sequence:** `data-strategy.md` — tariff source tiers, corridor-by-corridor coverage plan, ingestion workflow, honest-gap representation, per-country scraper scope.
