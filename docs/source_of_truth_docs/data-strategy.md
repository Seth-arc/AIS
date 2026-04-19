# AfCFTA Intelligence System — Data Strategy

**Version:** v0.1
**Status:** Approved for build
**Document date:** 2026-04-14
**Depends on:** `prd.md` v0.1
**Supersedes:** All legacy data documentation in `/legacy/`

---

## 0. How to read this document

This document defines **what data AIS needs, where it comes from, how it gets in, how it stays honest, and how the engine reads it**. It is the document the previous build was missing, and its absence is the proximate cause of the rebuild.

If a build decision involves data — sourcing, parsing, validating, refreshing, or representing gaps — the answer lives here. If it involves how the engine *uses* that data, the answer lives in `architecture.md`.

The PRD defines the product. This document defines the substrate.

---

## 1. Diagnostic recap and data philosophy

### 1.1 The two-problem split

The previous build failed because it treated two fundamentally different data problems as one.

**Problem A — The rulebook (PSRs, general rules, evidence requirements).** This data is finite, authoritative, and sourceable from a small number of legal documents (chiefly Annex 2 and Appendix IV of the AfCFTA agreement). Hard to parse, but not missing. The right response is parser quality discipline, a human review queue, and versioned promotion gates.

**Problem B — The tariff schedules (preferential rates by corridor by year).** AfCFTA tariff concession schedules are negotiated bilaterally and deposited country-by-country with the AU Secretariat. Many have not been deposited, ratified, or published in machine-readable form. UNCTAD and other aggregators carry only what has been formally deposited. **This is a real-world data gap, not a build gap.** No architecture choice closes it. The right response is multi-tier sourcing with honest fallback semantics.

The old build let Problem B's gaps look like quality failures. This build makes the gap a first-class product feature: when a preferential schedule is not deposited, the engine says so, falls back to the next-best preferential regime, and explains the fallback to the user.

### 1.2 Data philosophy (five principles)

1. **Provenance over completeness.** Every rate, rule, and citation carries the source it came from, the timestamp it was retrieved, and the URL or document where it lives. Better to have less data fully provenanced than more data unprovenanced.
2. **Append-only over mutable.** Operational tables that carry legal weight (rules, schedules, decisions) are append-only or versioned. Updates create new rows; old rows remain queryable for historical replay.
3. **Honest gaps over silent nulls.** When data is missing, the system returns a structured "no data" record with the reason — never `null`, never an exception, never a fabricated default.
4. **Tiered fallback, never silent fallback.** If the engine cannot find a Tier 1 rate and uses Tier 2, the response declares it. The user always knows which tier their answer came from.
5. **Staging before operational.** No raw scrape lands directly in operational tables. Every source flows through staging, validation, normalization, and promotion gates before it can affect a decision.

---

## 2. Data domains

AIS operates on six data domains. This document covers each in turn.

| Domain | Owns | Used by | Refresh cadence |
|---|---|---|---|
| HS Nomenclature | The 6-digit product code backbone | Every other domain | Annual (per HS revision) |
| Rule Corpus | PSRs, general rules of origin, evidence requirements | Deterministic engine | Per official AU publication |
| Tariff Corpus | Preferential and MFN rates by corridor by year | Deterministic engine | Monthly (Tier 1/2), continuous (Tier 3) |
| Status Corpus | Rule, schedule, and corridor implementation status | Engine + UX overlays | Weekly poll of trackers |
| Source Registry | Provenance metadata for every other domain | Citations everywhere | Append-only |
| Q&A Corpus | Embedded chunks of legal/guidance documents | Narrative Q&A service | On source ingestion |

---

## 3. Domain 1 — HS Nomenclature (the backbone)

### 3.1 What it is

The Harmonized System (HS) 6-digit nomenclature. AfCFTA was negotiated against HS2017; current trade increasingly uses HS2022. v0.1 standardizes on **HS2017** for rule lookups (because that's what Appendix IV is written against) and stores HS2022 mappings for forward compatibility.

### 3.2 Source

- **Primary:** WCO HS Nomenclature 2017 — the authoritative version. Available via WCO Tools (paywalled) or via UN Trade Statistics (free, machine-readable).
- **Fallback:** UN Statistics Division HS2017 publication, https://unstats.un.org/unsd/tradekb/Knowledgebase/50018/Harmonized-Commodity-Description-and-Coding-Systems-HS
- **Salvage:** The legacy `hs6_product.csv` (5,205 rows) is reusable. Validate column completeness against the new schema, then promote.

### 3.3 Schema

```sql
hs6_product (
  hs6_id TEXT PRIMARY KEY,            -- e.g. "HS2017_110311"
  hs_version TEXT NOT NULL,           -- "HS2017" | "HS2022"
  hs6_code TEXT NOT NULL,             -- "110311" (string, never int — leading zeros matter)
  chapter TEXT NOT NULL,              -- "11"
  heading TEXT NOT NULL,              -- "1103"
  subheading TEXT NOT NULL,           -- "110311"
  description_en TEXT NOT NULL,
  description_fr TEXT,                -- needed for Francophone corridors
  source_id TEXT NOT NULL REFERENCES source_registry(source_id),
  retrieved_at TIMESTAMPTZ NOT NULL,
  UNIQUE (hs_version, hs6_code)
)

hs6_version_map (
  hs6_id_from TEXT REFERENCES hs6_product(hs6_id),
  hs6_id_to TEXT REFERENCES hs6_product(hs6_id),
  mapping_type TEXT,                  -- 'identity' | 'split' | 'merge' | 'transferred'
  source_id TEXT REFERENCES source_registry(source_id),
  PRIMARY KEY (hs6_id_from, hs6_id_to)
)
```

> **`hs6_id` convention:** The composite primary key format `"{hs_version}_{hs6_code}"` (e.g. `"HS2017_110311"`) is the canonical identifier used in all foreign key references from `cases`, `tariff_rate`, `psr_rule`, and `decisions`. Users and the router interact with the raw 6-digit `hs6_code`; the translation to `hs6_id` happens in `app/core/hs_utils.py` via `to_hs6_id(hs6_code, hs_version="HS2017")`. No raw 6-digit code should appear as a foreign key value in any operational table.

### 3.4 Validation rules

- `hs6_code` must be exactly 6 digits.
- `chapter`, `heading`, `subheading` must be the 2/4/6-digit prefixes of `hs6_code`.
- Every operational HS6 must be referenced by at least one row in `hs6_product` for the active `hs_version`.

### 3.5 v0.1 commitment

Full HS2017 6-digit nomenclature loaded (≈ 5,200 codes). HS2022 mappings stored where available but not used by the engine in v0.1.

---

## 4. Domain 2 — Rule Corpus (Problem A)

### 4.1 What it is

The structured representation of:
- **Product-Specific Rules** (Appendix IV of the AfCFTA Rules of Origin)
- **General Rules of Origin** (Annex 2 of the AfCFTA agreement)
- **Evidence requirements** (procedural rules for what documents prove origin)

### 4.2 Sources

| Document | Authority | URL |
|---|---|---|
| AfCFTA Agreement Annex 2 — Rules of Origin | AU Secretariat | https://au-afcfta.org/ (Agreement page) |
| AfCFTA Appendix IV — Product-Specific Rules | AU Secretariat | Appendix to Annex 2 |
| AfCFTA Appendix I — Definitions | AU Secretariat | — |
| AfCFTA Appendix III — Operational Procedures (CoO procedures) | AU Secretariat | — |
| Ministerial decisions on origin | AU Secretariat | tralac mirror often most accessible |

### 4.3 Salvage from legacy

The previous build produced a parse of Appendix IV that is **partially salvageable**. Concretely:

| Legacy artifact | Status | Action |
|---|---|---|
| `appendix_iv_raw.csv` (401 rows) | Re-validate | Reusable as ingest input |
| `appendix_iv_classified.csv` | Re-validate | Reusable; classification logic to be checked against new pathway taxonomy |
| `appendix_iv_hs_normalized.csv` (347 rows) | Re-validate | HS6 normalization is reusable |
| `appendix_iv_decomposed.csv` (402 rows, 23 cols) | Re-validate critically | Component decomposition is the highest-value salvage; hand-audit a sample of 30 rows before accepting |
| `appendix_iv_pathways.csv` (402 rows) | Re-validate critically | Final pathway expressions — hand-audit before promotion |
| `appendix_iv_applicability.csv` (4,974 rows) | Re-validate | HS6→PSR mapping; cross-check against `hs6_product` |
| `psr_review_queue.csv` (46 rows) | Reuse as-is | The 46 flagged-for-review rows remain flagged in the new build |

**Promotion gate:** No legacy parse row enters operational `psr_rule` until it has been (a) schema-aligned, (b) cross-checked against the salvaged HS6 backbone, and (c) sample-audited at ≥ 5% by a human reviewer.

### 4.4 Schema

```sql
psr_rule (
  rule_id UUID PRIMARY KEY,
  rule_version TEXT NOT NULL,         -- monotonic version string per rule
  hs6_id TEXT NOT NULL REFERENCES hs6_product(hs6_id),
  hs_level TEXT NOT NULL,             -- 'HS6' | 'HS4' | 'HS2' | 'HS_RANGE'
  hs_code_start TEXT,                 -- for ranges
  hs_code_end TEXT,                   -- for ranges
  rule_type TEXT NOT NULL,            -- 'WO' | 'CTH' | 'VNM' | 'VA' | 'PROCESS' | 'COMBINED'
  legal_text_verbatim TEXT NOT NULL,
  expression_json JSONB NOT NULL,     -- the executable pathway tree
  source_id TEXT NOT NULL REFERENCES source_registry(source_id),
  page_ref TEXT,
  rule_status TEXT NOT NULL,          -- 'agreed' | 'provisional' | 'pending' | 'transitional'
  effective_from DATE NOT NULL,
  effective_to DATE,                  -- null = currently in force
  confidence_score NUMERIC(3,2),
  superseded_by UUID REFERENCES psr_rule(rule_id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (rule_version, hs6_id, effective_from)
)

psr_rule_component (
  component_id UUID PRIMARY KEY,
  rule_id UUID NOT NULL REFERENCES psr_rule(rule_id),
  component_order INT NOT NULL,
  component_type TEXT NOT NULL,       -- 'WO' | 'CTH' | 'VNM' | 'VA' | 'PROCESS'
  operator_to_next TEXT,              -- 'AND' | 'OR' | null (last)
  threshold_percent NUMERIC(5,2),
  threshold_basis TEXT,               -- 'ex_works' | 'fob' | 'cif'
  tariff_shift_level TEXT,            -- 'CC' | 'CTH' | 'CTSH'
  specific_process_text TEXT,
  raw_text TEXT
)

eligibility_rule_pathway (
  pathway_id UUID PRIMARY KEY,
  rule_id UUID NOT NULL REFERENCES psr_rule(rule_id),
  pathway_code TEXT NOT NULL,         -- e.g. 'CTH', 'CTH_OR_VA40', 'WO_ONLY'
  pathway_label TEXT,
  required_facts JSONB NOT NULL,      -- ordered list of fact_keys this pathway needs
  expression_ast JSONB NOT NULL,      -- evaluable AST
  priority_rank INT NOT NULL          -- order to attempt pathways
)

hs6_psr_applicability (
  applicability_id UUID PRIMARY KEY,
  hs6_id TEXT NOT NULL REFERENCES hs6_product(hs6_id),
  rule_id UUID NOT NULL REFERENCES psr_rule(rule_id),
  applicability_type TEXT NOT NULL,   -- 'direct' | 'inherited_from_heading' | 'inherited_from_chapter' | 'general_fallback'
  priority_rank INT NOT NULL          -- 1 = most specific (direct HS6); higher = broader
)

evidence_requirement (
  requirement_id UUID PRIMARY KEY,
  rule_type TEXT NOT NULL,            -- 'WO' | 'CTH' | 'VNM' | 'VA' | 'PROCESS' | 'GENERAL'
  corridor_scope TEXT,                -- null = all corridors; otherwise ISO pair
  document_name TEXT NOT NULL,
  issuing_authority TEXT,
  required_fields JSONB NOT NULL,
  is_mandatory BOOLEAN NOT NULL,
  source_id TEXT NOT NULL REFERENCES source_registry(source_id),
  notes TEXT
)
```

> **Range rule convention:** When `hs_level` is `'HS4'`, `'HS2'`, or `'HS_RANGE'`, `hs6_id` references the first HS6 code in the range as a stable anchor. The actual scope is recorded in `hs6_psr_applicability` rows, one per covered HS6 code, with `applicability_type = 'inherited_from_heading'` or `'inherited_from_chapter'`. The engine resolves rules via `hs6_psr_applicability`, never by reading `psr_rule.hs6_id` directly for range rules.

### 4.5 Validation rules

- Every `psr_rule.expression_json` must parse against the expression grammar (defined in `architecture.md`) without error.
- Every `pathway.required_facts` key must exist in the canonical fact key registry.
- Every `psr_rule.hs6_id` must exist in `hs6_product` for the matching `hs_version`.
- `psr_rule.confidence_score` < 0.85 ⇒ row goes to review queue, not operational.
- General Rules of Origin must produce at least one `general_fallback` row in `hs6_psr_applicability` for every HS6 that has no direct rule.

### 4.6 v0.1 commitment

- Appendix IV PSRs ingested for all chapters represented by the pilot's HS6 surface (at minimum: chapters 01–24 agriculture, 25–40 chemicals/plastics, 41–43 leather, 50–63 textiles, 72–83 base metals, 84–85 machinery — these cover the realistic pilot product range).
- Full Annex 2 General Rules of Origin loaded as the deterministic fallback.
- Evidence requirement catalog covering all five rule types and any corridor-specific procedural variations identified.
- The 46 review-queue rows from legacy remain in the queue; promotion requires human sign-off.

---

## 5. Domain 3 — Tariff Corpus (Problem B)

This is the domain that broke the previous build. It gets the most detail.

### 5.1 The three-tier model

Every preferential rate query resolves through the tiers in order. The engine returns the first tier with data and declares which tier it used.

| Tier | Regime | Source | When it applies | Reliability |
|---|---|---|---|---|
| **Tier 1** | AfCFTA-deposited preferential | National customs publication or AU Secretariat deposit (via WITS where mirrored) | An AfCFTA tariff concession schedule has been formally deposited by the importing country covering this HS6 line | Sparse coverage in v0.1 |
| **Tier 2** | Pre-existing regional RTA preferential | WITS (and national sources for cross-check) | The corridor sits within an existing regional preferential regime (ECOWAS, EAC, SACU, WAEMU) | Strong coverage where regimes exist |
| **Tier 3** | MFN applied | WITS + WTO Tariff Download Facility | Always available as floor when no preference exists | Universal |

**Tier 1 is preferred but rarely available.** Tier 2 is the typical answer for intra-RTA corridors. Tier 3 is the typical answer for cross-RTA corridors where AfCFTA hasn't yet bridged the gap (notably ZAF-NGA).

### 5.2 Source roster

#### 5.2.1 WITS (anchor source)

- **Provider:** World Bank
- **URL:** https://wits.worldbank.org
- **Access:** Public SDMX API (no auth) + bulk download (free registration). Documentation at https://wits.worldbank.org/witsapiintro.aspx
- **Data:** TRAINS (UNCTAD), WTO IDB, plus preferential agreement coverage where countries have notified
- **Pull cadence:** Monthly, full-corridor refresh
- **What we get:**
  - MFN applied rates (Tier 3) for every AfCFTA member
  - MFN bound rates (Tier 3 cross-check)
  - Regional preferences (Tier 2) where notified — ECOWAS, EAC, SADC, COMESA, SACU
  - Some AfCFTA-deposited rates (Tier 1) where members have notified; coverage variable
- **Limitations:** Can lag national publications by 6–12 months. Does not always carry the most recent ratifications.

#### 5.2.2 WTO Tariff Download Facility (cross-check)

- **URL:** http://tariffdata.wto.org
- **Access:** Free registration; bulk CSV/Excel downloads
- **Pull cadence:** Quarterly
- **What we get:** Authoritative WTO-side MFN applied and bound rates. Used to cross-check WITS Tier 3 floor.
- **Why bother:** When WITS and WTO TDF disagree, the cross-check surfaces an upstream data quality issue we can flag in `source_quality_log`.

#### 5.2.3 National customs sources (Tier 1 / Tier 2 cross-check)

One scraper per source. Build effort: 1–3 days per source for a robust parser.

| Country | Authority | Source URL | Format | Build difficulty | Notes |
|---|---|---|---|---|---|
| South Africa | SARS | https://www.sars.gov.za/customs-and-excise/tariff/ | XML + PDF (Schedule 1) | Medium | Best-structured of the set; SACU CET + national AfCFTA implementation |
| Nigeria | NCS | https://customs.gov.ng/?page_id=3 | PDF (annual CET) | Hard | ECOWAS CET; PDFs are inconsistent year-to-year |
| Ghana | GRA / ICUMS | https://icums.gra.gov.gh | Web tariff lookup | Medium | Per-line lookup; needs tactful crawling |
| Kenya | KRA | https://www.kra.go.ke/business/customs/customs-tariff | Web search + PDF | Medium | EAC CET applied; structured search |
| Tanzania | TRA | https://www.tra.go.tz/ | PDF | Medium | EAC CET |
| Uganda | URA | https://ura.go.ug | PDF + web lookup | Medium | EAC CET |
| Rwanda | RRA | https://www.rra.gov.rw | Web tariff lookup | Medium | EAC CET |
| Côte d'Ivoire | DGD | https://www.douanes.ci/ | PDF (TEC UEMOA) | Medium-Hard | WAEMU CET; French-language |
| Senegal | DGD | https://www.douanes.sn/ | PDF (TEC UEMOA) | Medium-Hard | WAEMU CET; French-language |

**EAC consolidation:** Because EAC is a customs union, the EAC CET applies uniformly for intra-EAC originating goods (0%) and to extra-EAC imports. One EAC CET pull (from any one of KEN/TZA/UGA/RWA, cross-checked) covers Tier 2 for all 5 EAC corridors in the pilot.

**WAEMU consolidation:** Same logic for CIV-SEN and any internal WAEMU pair. The TEC UEMOA is uniform.

**ECOWAS CET:** Applied by ECOWAS members; harmonized but with national exceptions. Need per-country pulls for completeness.

#### 5.2.4 Sources explicitly out of scope

- **ITC MacMap** — superior preferential coverage but ToS prohibits scraping and the paywall protects the good data. Not worth legal/operational risk for a solo founder.
- **AU AfCFTA Secretariat direct API** — does not exist. Direct outreach to the Secretariat is a relationship-building activity, not a data pipeline.
- **UNCTAD TRAINS direct** — redundant with WITS. Don't maintain two pipelines for the same data.

#### 5.2.5 Status / policy trackers (not tariff sources, but support Tier 1 confidence)

- **tralac** — https://www.tralac.org/ — public scrapeable; tracks AfCFTA deposit status and ratification news. Used to populate `status_assertion`.
- **TradeMark Africa** — https://www.trademarkea.com/ — public scrapeable; corridor implementation status.

### 5.3 Schema

```sql
tariff_rate (
  rate_id UUID PRIMARY KEY,
  hs6_id TEXT NOT NULL REFERENCES hs6_product(hs6_id),
  exporter_country TEXT NOT NULL,        -- ISO-3 country code
  importer_country TEXT NOT NULL,        -- ISO-3 country code
  effective_year INT NOT NULL,
  effective_from DATE NOT NULL,
  effective_to DATE,                     -- null = currently in force
  rate_type TEXT NOT NULL,               -- 'preferential' | 'mfn_applied' | 'mfn_bound'
  regime TEXT NOT NULL,                  -- 'afcfta' | 'ecowas_cet' | 'eac_cu' | 'sacu' | 'waemu' | 'mfn'
  source_tier INT NOT NULL,              -- 1 | 2 | 3
  rate_kind TEXT NOT NULL,               -- 'ad_valorem' | 'specific' | 'mixed' | 'free' | 'prohibited'
  rate_percent NUMERIC(7,4),             -- null if not ad_valorem
  rate_specific_text TEXT,               -- e.g. "USD 0.05/kg" — verbatim
  source_id TEXT NOT NULL REFERENCES source_registry(source_id),
  provenance_url TEXT,
  retrieved_at TIMESTAMPTZ NOT NULL,
  schedule_status TEXT NOT NULL,         -- 'deposited' | 'provisional' | 'pending' | 'mfn_fallback' | 'no_data'
  raw_record JSONB NOT NULL,             -- the original source row, verbatim, for traceability
  superseded_by UUID REFERENCES tariff_rate(rate_id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (hs6_id, exporter_country, importer_country, effective_year, regime, source_id)
)

tariff_resolution_log (
  log_id UUID PRIMARY KEY,
  decision_id UUID,
  hs6_id TEXT NOT NULL,
  exporter_country TEXT NOT NULL,
  importer_country TEXT NOT NULL,
  query_year INT NOT NULL,
  resolved_rate_id UUID REFERENCES tariff_rate(rate_id),
  resolved_tier INT,                     -- 1 | 2 | 3 | null (no_data)
  fallback_reason TEXT,                  -- 'tier_1_not_deposited' | 'tier_2_no_rta' | etc.
  fallback_chain JSONB NOT NULL,         -- ordered list of tiers attempted and outcomes
  resolved_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

> **Storage convention for regional rates:** Tier 2 rates (e.g., EAC customs union 0%) are stored with `exporter_country` and `importer_country` set to the specific corridor pair, not to a bloc identifier. The WITS ingestion normalizer fans out bloc-level rates into per-corridor rows during the Normalize stage. This means the Tier 2 query always includes both country filters.

### 5.4 Resolution algorithm (deterministic)

```
function resolve_tariff(hs6, exporter, importer, year):
  fallback_chain = []

  # Tier 1: AfCFTA-deposited
  t1 = query tariff_rate where regime='afcfta' AND source_tier=1
       AND hs6=hs6 AND exporter=exporter AND importer=importer
       AND effective_year=year AND schedule_status='deposited'
  fallback_chain.append({tier:1, found: t1 != null})
  if t1: return {rate: t1, tier: 1, chain: fallback_chain}

  # Tier 2: Regional RTA
  rta = lookup_applicable_rta(exporter, importer)  # may return null; resolves dual-membership
  if rta:
    t2 = query tariff_rate where regime=rta AND source_tier=2
         AND hs6=hs6 AND exporter=exporter AND importer=importer
         AND effective_year=year
    fallback_chain.append({tier:2, regime:rta, found: t2 != null})
    if t2: return {rate: t2, tier: 2, chain: fallback_chain, fallback_reason: 'tier_1_not_deposited'}
  else:
    fallback_chain.append({tier:2, regime:null, found: false, reason:'no_common_rta'})

  # Tier 3: MFN floor
  # Tier 3: MFN is per-importer (exporter irrelevant for MFN applied rates)
  t3 = query tariff_rate where regime='mfn' AND source_tier=3
       AND hs6=hs6 AND importer=importer
       AND effective_year=year
  fallback_chain.append({tier:3, found: t3 != null})
  if t3: return {rate: t3, tier: 3, chain: fallback_chain, fallback_reason: prior_reason}

  # No data at any tier
  return {rate: null, tier: null, chain: fallback_chain, status: 'no_data'}
```

`lookup_applicable_rta(exporter, importer)` returns the RTA both countries belong to, if any:

| Exporter ∈ | Importer ∈ | Returns |
|---|---|---|
| ECOWAS | ECOWAS | `ecowas_cet` |
| EAC | EAC | `eac_cu` |
| WAEMU | WAEMU | `waemu` |
| SACU | SACU | `sacu` |
| (different RTAs) | (different RTAs) | `null` |

> **Dual-membership priority:** When both countries belong to multiple RTAs (e.g. CIV and SEN are both WAEMU and ECOWAS members), the more specific/deeper integration wins: EAC > SACU > WAEMU > ECOWAS. This is resolved in `app/core/countries.py` and is the single source of truth for RTA priority.

Pilot mappings: NGA, GHA, CIV, SEN ∈ ECOWAS. CIV, SEN ∈ WAEMU (subset; WAEMU preference takes priority over ECOWAS for those pairs). KEN, TZA, UGA, RWA ∈ EAC. ZAF ∈ SACU (alone among pilot members).

### 5.5 Validation rules

- `rate_percent` must be in [0, 1000] when present (some specific-component conversions can exceed 100%).
- `effective_year` must be in [2019, current_year + 5] (AfCFTA entered into force 2019).
- `exporter_country` and `importer_country` must be ISO-3 codes from the supported set.
- `hs6_id` must exist in `hs6_product`.
- `source_id` must exist in `source_registry`.
- `regime` and `source_tier` must be consistent (regime='mfn' ⇔ tier=3; regime='afcfta' ⇔ tier=1; regional regimes ⇔ tier=2).
- Every tariff_rate row must carry a non-null `raw_record`.

### 5.6 Coverage commitments per pilot corridor

For each corridor, what tier the engine realistically delivers in v0.1:

| Corridor | Realistic best tier | Typical answer | Notes |
|---|---|---|---|
| NGA-GHA | Tier 2 (ECOWAS CET) | Preferential rate from ECOWAS regime, with AfCFTA fallback note where Tier 1 missing | Both ECOWAS members |
| NGA-CIV | Tier 2 (ECOWAS CET) | Same as above | Both ECOWAS; CIV also WAEMU but WAEMU doesn't apply to non-WAEMU partner |
| NGA-SEN | Tier 2 (ECOWAS CET) | Same | Both ECOWAS |
| GHA-CIV | Tier 2 (ECOWAS CET) | Same | Both ECOWAS |
| GHA-SEN | Tier 2 (ECOWAS CET) | Same | Both ECOWAS |
| SEN-CIV | Tier 2 (WAEMU TEC) | Both in WAEMU; WAEMU preference applies | WAEMU is a deeper customs union than ECOWAS |
| KEN-RWA | Tier 2 (EAC CU, 0% intra-EAC) | 0% if originating | Customs union |
| TZA-RWA | Tier 2 (EAC CU) | 0% if originating | Customs union |
| UGA-RWA | Tier 2 (EAC CU) | 0% if originating | Customs union |
| TZA-KEN | Tier 2 (EAC CU) | 0% if originating | Customs union |
| TZA-UGA | Tier 2 (EAC CU) | 0% if originating | Customs union |
| ZAF-KEN | Tier 1 partial / Tier 3 majority | Mostly MFN with AfCFTA bridge note where deposited | No prior SADC↔EAC preference; AfCFTA is the only path |
| ZAF-NGA | Tier 1 partial / Tier 3 majority | Mostly MFN with AfCFTA bridge note where deposited | Designed gap-honest UX moment |

### 5.7 The "no preference deposited yet" data contract

When the engine returns a Tier 3 (MFN) result for what the user expected to be a preferential corridor, the response includes the structured fallback chain so the UI can render the gap-honest card (PRD §6.7). The response shape:

```json
{
  "tariff": {
    "rate_kind": "ad_valorem",
    "rate_percent": 20.0,
    "regime": "mfn",
    "source_tier": 3,
    "schedule_status": "mfn_fallback",
    "fallback_chain": [
      {"tier": 1, "regime": "afcfta", "found": false, "reason": "no_deposited_schedule"},
      {"tier": 2, "regime": null, "found": false, "reason": "no_common_rta"},
      {"tier": 3, "regime": "mfn", "found": true}
    ],
    "source": {
      "source_id": "WITS_2026Q1",
      "provenance_url": "https://wits.worldbank.org/...",
      "retrieved_at": "2026-04-02T00:00:00Z"
    },
    "implication": "afcfta_preference_not_yet_usable"
  }
}
```

The `implication` field is a controlled vocabulary: `afcfta_preference_not_yet_usable`, `regional_preference_active`, `customs_union_zero_rate`, `mfn_only`, `prohibited`, `no_data`.

### 5.8 v0.1 commitment

For each of the 26 directional pilot pairs, the engine returns a Tier 1, Tier 2, or Tier 3 answer with full provenance for every HS6 code in scope. Where the answer is Tier 3 only, the gap-honest UX state activates.

---

## 6. Domain 4 — Status Corpus

### 6.1 What it is

Status assertions are the overlay that tells the engine and the user whether a rule, schedule, or corridor is `agreed` / `provisional` / `pending` / `transitional`. They are why the same engine response can carry a "rule is provisional" warning without changing the eligibility verdict.

### 6.2 Sources

- **tralac** (Trade Law Centre, https://www.tralac.org/) — single best public source for AfCFTA implementation status. Scrapeable.
- **TradeMark Africa** (https://www.trademarkea.com/) — corridor-level operational status.
- **AU AfCFTA Secretariat press releases** — primary source for ratification and deposit announcements; aggregated into status feeds by tralac.
- **National trade ministry publications** — case-by-case for specific schedules.

### 6.3 Schema

```sql
status_assertion (
  assertion_id UUID PRIMARY KEY,
  subject_type TEXT NOT NULL,          -- 'psr_rule' | 'tariff_schedule' | 'corridor'
  subject_id TEXT NOT NULL,            -- references the relevant entity
  status TEXT NOT NULL,                -- 'agreed' | 'provisional' | 'pending' | 'transitional' | 'in_force' | 'suspended'
  effective_from DATE NOT NULL,
  effective_to DATE,
  source_id TEXT NOT NULL REFERENCES source_registry(source_id),
  evidence_text TEXT,                  -- the verbatim quote from the source supporting this assertion
  retrieved_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

### 6.4 Refresh cadence

Weekly poll of tralac and TMA. Net-new assertions append; existing assertions superseded by new ones with later `effective_from`.

### 6.5 v0.1 commitment

Status feed populated for: every PSR ingested, every tariff schedule ingested, every pilot corridor. Refresh job scheduled but manual-trigger-acceptable in v0.1.

---

## 7. Domain 5 — Source Registry

### 7.1 What it is

The single table that every other table's `source_id` foreign-keys into. The provenance backbone. If a citation appears anywhere in the system, the source it cites is in this table.

### 7.2 Schema

```sql
source_registry (
  source_id TEXT PRIMARY KEY,           -- human-readable: 'AFCFTA_APPENDIX_IV_2018', 'WITS_PULL_2026Q2', 'SARS_SCHEDULE_1_2026'
  title TEXT NOT NULL,
  short_title TEXT,
  source_group TEXT NOT NULL,           -- 'rule_corpus' | 'tariff_corpus' | 'status_corpus' | 'qa_corpus'
  source_type TEXT NOT NULL,            -- 'agreement_text' | 'national_publication' | 'aggregator_pull' | 'tracker_snapshot' | 'guidance_note'
  authority_tier TEXT NOT NULL,         -- 'au_secretariat' | 'national_authority' | 'multilateral_aggregator' | 'tracker'
  issuing_body TEXT,
  jurisdiction_scope TEXT,              -- 'continental' | 'regional' | 'national' | 'corridor'
  country_code TEXT,                    -- ISO-3 if national
  publication_date DATE,
  effective_date DATE,
  expiry_date DATE,
  version_label TEXT,
  status TEXT NOT NULL,                 -- 'active' | 'superseded' | 'withdrawn'
  language TEXT NOT NULL,               -- 'en' | 'fr' | 'pt' | 'ar'
  hs_version TEXT,
  storage_path TEXT,                    -- Supabase Storage path to PDF/snapshot
  source_url TEXT,
  checksum_sha256 TEXT,
  citation_preferred TEXT,              -- the human-citation string to render in UX
  retrieved_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

### 7.3 Rules

- Every PDF, CSV, or web scrape that contributes a row to any operational table must first register itself in `source_registry`.
- `storage_path` must point to an immutable copy in Supabase Storage. Originals are never re-downloaded silently; if a source updates, a new `source_id` is registered and old references remain pinned.
- `citation_preferred` is what the UI renders. It must include enough information for a competent authority officer to locate the original.

### 7.4 v0.1 commitment

Source registry populated for: all rule corpus documents, every tariff source pull (WITS, WTO TDF, each national scraper run), every status tracker snapshot, every Q&A corpus document.

---

## 8. Domain 6 — Q&A Corpus (RAG substrate)

### 8.1 What it is

The chunked, embedded representation of legal and guidance documents that the narrative Q&A service queries. **It is read by the Q&A service only.** The deterministic engine never reads from this corpus.

### 8.2 What gets indexed

| Source group | Indexed | Why |
|---|---|---|
| AfCFTA Agreement (main text) | Yes | Foundational legal Q&A |
| Annex 2 (Rules of Origin) | Yes | Cross-reference for narrative explanation |
| Appendices I, III, IV | Yes (Appendix IV in addition to structured parse) | Full-text search for definitions, procedures, rule rationale |
| Ministerial decisions | Yes | Implementation guidance |
| AU Secretariat circulars and guidance notes | Yes | Operational interpretation |
| National implementation circulars | Yes (per pilot country, where published) | Country-specific procedural variation |
| tralac analysis articles | No | Secondary commentary, not authoritative |
| TradeMark Africa briefings | No | Same |

### 8.3 Schema

```sql
qa_chunk (
  chunk_id UUID PRIMARY KEY,
  source_id TEXT NOT NULL REFERENCES source_registry(source_id),
  document_section TEXT,               -- 'Article 4.2', 'Page 17', etc.
  chunk_text TEXT NOT NULL,
  chunk_token_count INT NOT NULL,
  language TEXT NOT NULL,
  embedding vector(1024),              -- pgvector; matches bge-m3 output dim
  position_in_doc INT NOT NULL,
  preceding_context TEXT,              -- 1-2 sentences for citation rendering
  following_context TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
)

qa_query_log (
  query_id UUID PRIMARY KEY,
  case_id UUID,
  user_query TEXT NOT NULL,
  retrieved_chunks JSONB NOT NULL,     -- ordered chunk_ids with similarity scores
  answer_text TEXT NOT NULL,
  cited_chunk_ids JSONB NOT NULL,
  router_intent TEXT,
  responded_at TIMESTAMPTZ NOT NULL DEFAULT now()
)
```

### 8.4 Chunking strategy

- Token target: ≈ 500 tokens per chunk with 100-token overlap.
- Chunk boundaries respect document structure where possible (article, section, paragraph) — never mid-sentence.
- Each chunk preserves enough context that the chunk alone is intelligible to a reader.
- Citations always render at chunk granularity, never at sub-chunk granularity.

### 8.5 Embedding model

- **v0.1:** Embeddings are generated via `BAAI/bge-m3` (1024-dim, multilingual including French) at ingestion time. Vectors stored in `qa_chunk.embedding` as `vector(1024)`. If the model is swapped post-v0.1, re-embed all chunks and ALTER the column dimension.
- **Rationale:** Free, deterministic at ingestion time, no per-query embedding cost. Can be swapped without changing the schema (only re-embedding all chunks).

### 8.6 Q&A guardrails (data-side)

- Q&A retrieval **must** filter to `source_registry.status = 'active'`.
- Q&A retrieval **must** include `source_id` and `document_section` in the response context so the LLM can cite.
- Q&A composition prompt **must** include a refusal instruction: if asked an eligibility/tariff/evidence question, respond with a redirect to the deterministic engine, do not attempt to answer.

### 8.7 v0.1 commitment

The full pilot corpus (Sections 8.2 indexed sources) is chunked, embedded, and queryable. A test set of 20 curated narrative questions returns answers with acceptable citation quality.

---

## 9. Ingestion workflow (universal pattern)

Every source — rule, tariff, status, Q&A — flows through the same five-stage pipeline.

### 9.1 The five stages

```
[1] Acquire → [2] Land → [3] Validate → [4] Normalize → [5] Promote
                  ↓                                         ↓
              raw storage                              operational tables
              (immutable)                              (legal-weight)
```

### 9.2 Stage definitions

**Stage 1 — Acquire.** A source-specific script (one per source) downloads the source document or queries the source API. The script is idempotent (re-running yields the same artifact unless the source has changed).

**Stage 2 — Land.** The acquired artifact is:
- Hashed (SHA-256) and stored immutably in Supabase Storage at `sources/{source_group}/{source_id}/{retrieved_at_iso}/{filename}`.
- Registered in `source_registry` with the storage path and checksum.
- For tabular sources: rows loaded verbatim into `staging.{source_name}_raw` table.
- For documents: text extracted and loaded into `staging.{source_name}_text` table; PDF kept in storage.

> **Staging table template:** Every `staging.{source}_raw` table has at minimum:
>
> ```sql
> staging.{source}_raw (
>   row_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
>   source_id TEXT NOT NULL,
>   raw_data JSONB NOT NULL,          -- the verbatim source row
>   ingestion_run_id UUID NOT NULL,   -- groups rows from the same pull
>   landed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
>   promoted_at TIMESTAMPTZ,          -- null until promoted
>   validation_status TEXT DEFAULT 'pending'  -- 'pending' | 'valid' | 'warning' | 'failed'
> )
> ```
>
> Source-specific staging tables may add typed columns for validation convenience, but `raw_data JSONB` must always be present as the immutable record.

**Stage 3 — Validate.** The staging table is checked against per-source validation rules (Sections 3.4, 4.5, 5.5, etc.). Validation failures are written to a `staging.validation_errors` table with row references. Critical failures block promotion; warnings record but allow.

**Stage 4 — Normalize.** Raw rows are transformed into operational schema:
- HS codes standardized to 6-digit string with leading zeros
- Country codes mapped to ISO-3
- Rates converted to consistent units (ad_valorem percent where possible)
- Dates parsed to ISO format
- Foreign keys resolved
- Provenance fields stamped (`source_id`, `retrieved_at`, `provenance_url`)

**Stage 5 — Promote.** Normalized rows are inserted into operational tables (`hs6_product`, `psr_rule`, `tariff_rate`, `status_assertion`, `qa_chunk`). Promotion is transactional and atomic per source pull. A promotion log entry records what was promoted, by whom (or which job), at what time, and links back to the staging snapshot.

### 9.3 Promotion gates

A source pull cannot promote until:

- All validation rules pass (or warnings explicitly accepted).
- For rule corpus: confidence_score threshold met (≥ 0.85 default; lower triggers review queue).
- For tariff corpus: cross-check between WITS and at least one independent source where available; deltas above threshold trigger review.
- Source registry entry exists with checksum.
- Storage path verified accessible.

### 9.4 Idempotency and replay

- Re-running ingestion for a source pull that already promoted is a no-op (idempotent).
- A historical pull can be replayed by pointing the pipeline at a stored staging snapshot. This is how the system reconstructs the data state at any past point for decision replay.

### 9.5 Failure handling

| Failure | Response |
|---|---|
| Source URL returns 404 / 5xx | Retry with exponential backoff; after 3 failures, log to `ingestion_alert` and continue with last known good. |
| Source schema changed (column missing, format different) | Halt promotion; alert; manual review required. |
| Validation rule fails on > 5% of rows | Halt promotion; alert; manual review. |
| Validation rule fails on ≤ 5% of rows | Promote what passes; failed rows go to `staging.validation_errors`. |
| Cross-check delta exceeds threshold | Promote with warning flag; surface in monitoring. |
| Source registry checksum mismatch on re-pull | Treat as new source version; assign new `source_id`; old version remains. |

---

## 10. Refresh cadences

| Domain | Cadence | Trigger | Notes |
|---|---|---|---|
| HS Nomenclature | Annual | Manual (per HS revision) | HS revisions every 5 years; intermediate corrections rare |
| Rule Corpus | On AU publication | Manual | New Appendix IV amendments are infrequent and high-stakes |
| Tariff — WITS Tier 3 (MFN) | Monthly | Scheduled job | Slow-moving baseline |
| Tariff — WITS Tier 2 (regional) | Monthly | Scheduled job | Slow-moving |
| Tariff — National Tier 1 scrapers | Quarterly initially; monthly post-pilot | Scheduled job per country | Higher cadence as pilot users surface drift |
| Tariff — WTO TDF cross-check | Quarterly | Scheduled job | Cross-validates Tier 3 |
| Status Corpus (tralac, TMA) | Weekly | Scheduled poll | Track ratifications and deposits |
| Q&A Corpus | On source ingestion | Triggered by source registry insert | Re-embedding only on model change |
| Source Registry | Continuous | Every source ingestion | Append-only |

In v0.1 all jobs are manual-triggerable via CLI. Scheduled execution (cron / GitHub Actions) is set up but not gating v0.1 completion.

---

## 11. Data quality monitoring

### 11.1 Metrics tracked

| Metric | Target |
|---|---|
| Tariff rows per pilot corridor | ≥ 1,000 HS6 lines per importer country |
| PSR rules with confidence ≥ 0.85 | ≥ 95% of all parsed rules |
| Review queue depth | Trended; alert if > 100 |
| Source pull success rate | ≥ 95% per source per month |
| Source freshness (days since last successful pull) | < 35 days for tariff sources, < 8 days for status |
| Cross-check delta (WITS vs WTO TDF MFN) | < 2% disagreement on overlapping lines |
| Decision replay success rate | 100% |

### 11.2 Where metrics live

- A `data_quality_dashboard` view aggregates the above from source-level tables.
- v0.1 surface: a simple admin page at `/admin/data-quality` (auth-protected) showing the metrics. Not user-facing.

### 11.3 What "good" looks like for pilot launch

- All 26 directional pairs return a non-null tariff at some tier for at least 80% of HS6 codes in the rule corpus.
- All PSRs in scope have a confidence ≥ 0.85 or are flagged in the review queue.
- Zero unresolved validation errors blocking decision flow.

---

## 12. Salvage plan from legacy artifacts

### 12.1 Definitive call per legacy file

| Legacy file | Verdict | Action |
|---|---|---|
| `hs6_product.csv` (5,205 rows) | Salvage | Re-validate, schema-align, promote |
| `appendix_iv_raw.csv` | Salvage as ingest input | Treat as a Stage 2 staging snapshot of the Appendix IV PDF parse |
| `appendix_iv_classified.csv` | Salvage with re-validation | Classification taxonomy must align to new pathway types |
| `appendix_iv_hs_normalized.csv` | Salvage | HS normalization is reusable |
| `appendix_iv_decomposed.csv` | Salvage with hand-audit | Sample-audit 30 rows; if acceptance > 90%, accept the rest with confidence_score adjustment |
| `appendix_iv_pathways.csv` | Salvage with hand-audit | Same standard |
| `appendix_iv_applicability.csv` | Salvage | Cross-check against `hs6_product` |
| `psr_review_queue.csv` (46 rows) | Reuse as-is | Carry forward into new review queue |
| `source_registry.csv` (1 row) | Discard | Single-row source registry from old build is not informative |
| `tariff_schedule_header.csv` | Discard | GHA-CMR-only; not in scope |
| `extraction_metadata.json`, `extraction_summary.txt`, `psr_review_summary.txt` | Reference only | Useful for understanding the previous parse; do not promote |
| All `.md` design docs in legacy | Reference only | Superseded by this build's docs |

### 12.2 Salvage workflow

1. Copy salvageable CSVs into `staging.legacy_*` tables verbatim.
2. Run new validation rules against them.
3. For each row that passes validation, promote.
4. For each row that fails, route to review queue with `legacy_validation_failure` reason.
5. Generate a salvage report: `n_rows_in_legacy`, `n_promoted`, `n_to_review`, `n_discarded_with_reason`.

### 12.3 Salvage success criterion

≥ 70% of salvageable legacy parse rows promote on first pass. Below that threshold, halt salvage and re-parse Appendix IV from PDF as a fresh Stage 1 acquisition.

---

## 13. Versioning, immutability, and replay

### 13.1 What is immutable

- Every row in `source_registry` is immutable once created.
- Every PDF / source artifact in Supabase Storage is immutable once uploaded.
- Every row in `psr_rule`, `tariff_rate`, `status_assertion`, `qa_chunk` is immutable (logically). Updates create new rows; old rows are marked superseded but never deleted.

### 13.2 What versioning looks like

- `psr_rule.rule_version` increments per substantive change to a rule. Old versions remain queryable.
- `tariff_rate` carries `effective_from` / `effective_to` for time-bounded rates and `superseded_by` for corrections.
- `source_registry.status` shifts from `active` to `superseded` when a new version of the same source is registered.

### 13.3 Replay guarantee

Given a `decision_id`, the system can:

1. Look up the `decisions` row.
2. Retrieve the exact `fact_set` used (by fact row IDs, or by the persisted fact-set hash + raw values).
3. Retrieve the exact `psr_rule` version applied (by `rule_id` + `rule_version`).
4. Retrieve the exact `tariff_rate` row used (by `rate_id`).
5. Re-run the engine with these exact inputs.
6. Verify byte-identical output.

This is the audit guarantee that lets a competent authority officer (or a future bank partner) point to a decision and prove it is reproducible.

---

## 14. Privacy, security, and compliance

### 14.1 What user data is stored

- Email (auth)
- Cases the user creates
- Facts the user enters (HS6, country, value, etc.)
- Decisions made on the user's cases
- Q&A queries

### 14.2 What user data is *not* stored

- Identity documents (no KYC in v0.1)
- Financial account information
- Buyer/supplier identity beyond what the user types into a fact field

### 14.3 Data residency

Supabase free tier defaults to a region of the user's choosing at project creation. v0.1 uses the EU (Frankfurt) region for GDPR alignment. Migration to an Africa-resident hosting option is an open question for post-pilot (no major-cloud Africa data centers offer free tier; Cape Town AWS is paid).

### 14.4 Source document copyright

- AfCFTA agreement and annexes: AU publications, freely redistributable for reference and citation.
- WITS data: CC-BY-4.0; attribution required (carried in `citation_preferred`).
- WTO TDF: redistribution restricted; v0.1 stores only derived rate values, not bulk WTO datasets.
- National customs publications: government works, generally redistributable; carry attribution.
- tralac, TMA: copyrighted; v0.1 stores only derived assertions with citation, never reproduces bulk text.

### 14.5 Data deletion

User-initiated case deletion soft-deletes the case and its facts. Hard deletion (full GDPR erasure) is supported on request via admin tooling. Decisions are *not* deleted on case soft-deletion (they remain in the audit log) but their reference to the deleted case is anonymized.

---

## 15. Open questions parked for post-v0.1

1. **Africa data residency** — once paid hosting is on the table, evaluate AWS Cape Town or a regional African provider for data sovereignty positioning.
2. **AU Secretariat direct relationship** — develop in parallel with v0.1 build; could unlock Tier 1 schedules not yet on WITS.
3. **HS2022 migration** — will become unavoidable; design migration playbook before v0.2.
4. **Crowdsourced corrections** — pilot users will spot tariff and rule errors; v0.2 should expose a "report a discrepancy" workflow with structured intake.
5. **Translation / multilingual** — French is essential for WAEMU corridors; v0.1 stores French source text where available but UI is English-only. French UI in v0.2.

---

## 16. Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-14 | Initial approved draft. Companion to PRD v0.1. |
| v0.2 | 2026-04-18 | Errata applied: ISO-3 codes corrected throughout (Issue 8). Tier 2 query exporter filter added (Issue 9). Dual-membership RTA priority documented (Issue 10). Staging table template added (Issue 20). Prior errata (Issues 2, 3, 4) verified already resolved. |

**Next document in sequence:** `architecture.md` — schema, service boundaries, join keys, router logic, hosting topology.
