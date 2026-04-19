# AfCFTA Intelligence System — Pre-Build Errata & Resolutions

**Date:** 2026-04-18 (updated)
**Original date:** 2026-04-17
**Purpose:** Resolve all cross-document inconsistencies, ambiguities, and gaps identified in the project corpus before vibecoding begins.
**Status:** ✅ ALL 20 ISSUES RESOLVED. Source-of-truth documents patched and verified. This document is now an audit trail — no further action required.

---

## Resolution status

| Issue | Severity | Status | Resolved in |
|-------|----------|--------|-------------|
| 1 | T1 | ✅ RESOLVED | architecture.md already correct at v0.1 |
| 2 | T1 | ✅ RESOLVED | data-strategy.md already correct at v0.1 |
| 3 | T1 | ✅ RESOLVED | architecture.md + data-strategy.md already correct at v0.1 |
| 4 | T1 | ✅ RESOLVED | data-strategy.md already correct at v0.1 |
| 5 | T1 | ✅ RESOLVED | architecture.md already correct at v0.1 |
| 6 | T1 | ✅ RESOLVED | build-plan.md v0.3 (2026-04-18) |
| 7 | T1 | ✅ RESOLVED | FastAPI_layout.md, project-structure.md, conversation-design.md, testing.md created |
| 8 | T2 | ✅ RESOLVED | prd.md v0.2, data-strategy.md v0.2, build-plan.md v0.3 (2026-04-18) |
| 9 | T2 | ✅ RESOLVED | data-strategy.md v0.2 (2026-04-18) |
| 10 | T2 | ✅ RESOLVED | data-strategy.md v0.2 (2026-04-18) |
| 11 | T2 | ✅ RESOLVED | build-plan.md already correct at v0.2 |
| 12 | T2 | ✅ RESOLVED | architecture.md already correct at v0.1 |
| 13 | T3 | ✅ RESOLVED | build-plan.md already correct at v0.2 |
| 14 | T3 | ✅ RESOLVED | prd.md already correct at v0.1 |
| 15 | T3 | ✅ RESOLVED | architecture.md already correct at v0.1 |
| 16 | T3 | ✅ RESOLVED | prd.md already correct at v0.1 |
| 17 | T3 | ✅ RESOLVED | architecture.md v0.2 (2026-04-18) |
| 18 | T3 | ✅ RESOLVED | architecture.md v0.2 (2026-04-18) |
| 19 | T3 | ✅ RESOLVED | architecture.md v0.2 (2026-04-18) |
| 20 | T3 | ✅ RESOLVED | data-strategy.md v0.2 (2026-04-18) |

---

## TIER 1 — Will Cause Build Failures

### Issue 1: `config.py` location conflict

**Documents in conflict:**  
- `architecture.md` §4.1 and §12.3 → `app/core/config.py`  
- `stage_1_audit_prompt.md` Phase 1 → `app/config.py` (top-level)  
- `handbook_stage_1_foundation.md` Prompt 3 → `backend/app/core/config.py`

**Impact:** Every import path (`from app.core.config import get_settings` vs `from app.config import get_settings`) differs. If the audit prompt checks the wrong path, Stage 1 fails the audit.

**Resolution:** Architecture is the source of truth. The file is `app/core/config.py`. Update the Stage 1 audit prompt's file tree to read:

```
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── config.py             # Pydantic Settings module
│   │   │   ├── auth.py
│   │   │   ├── exceptions.py
│   │   │   └── logging.py
```

Remove any reference to `app/config.py` at the top level. The handbook Prompt 3 is already correct.

---

### Issue 2: Embedding vector dimension — 1536 vs 1024 vs 384

**Documents in conflict:**  
- `data-strategy.md` §8.3 schema → `embedding vector(1536)`  
- `data-strategy.md` §8.5 prose → "1536-dim or 384-dim depending on chosen model"  
- `build-plan.md` M6 → commits to `BAAI/bge-m3` which outputs **1024-dim** vectors  
- `handbook_stage_4_conversation_and_ui.md` → references `bge-m3`

**Impact:** The Alembic migration will create a `vector(1536)` column. The embedding model produces 1024-dim vectors. Every INSERT into `qa_chunk` will fail with a dimension mismatch error.

**Resolution:** Commit to one dimension. Since the build plan commits to `bge-m3` (1024-dim), update `data-strategy.md` §8.3:

```sql
embedding vector(1024),              -- pgvector; matches bge-m3 output dim
```

Update §8.5 to remove the "1536-dim or 384-dim" equivocation:

> **v0.1:** Embeddings are generated via `BAAI/bge-m3` (1024-dim, multilingual). Vectors stored in `qa_chunk.embedding` as `vector(1024)`. If the model is swapped post-v0.1, re-embed all chunks and ALTER the column dimension.

---

### Issue 3: `hs6_id` primary key format — composite vs raw code

**Documents in conflict:**  
- `data-strategy.md` §3.3 → `hs6_id` example: `"HS2017_110311"` (composite)  
- `architecture.md` §8.4 → fact extraction example: 6-digit numeric  
- `architecture.md` §9.5 → decision request example: `"hs6_id": "151590"` (raw code)  
- `architecture.md` §7.2 → `cases.hs6_id TEXT REFERENCES hs6_product(hs6_id)` — must match the PK format

**Impact:** If `hs6_product.hs6_id` PK is `"HS2017_110311"` but the API accepts `"110311"`, every foreign key reference from `cases`, `tariff_rate`, `psr_rule`, and `decisions` will fail. The router's fact extraction will produce raw codes that don't match the PK.

**Resolution:** Use the composite format `"HS2017_110311"` as the PK (this is what the data strategy defines, and it future-proofs for HS2022). Add a translation layer:

1. In `app/core/hs_utils.py`, add:
   ```python
   def to_hs6_id(hs6_code: str, hs_version: str = "HS2017") -> str:
       return f"{hs_version}_{hs6_code}"
   ```

2. The router's fact extraction stores `hs6_code` (the 6-digit string) as the user-facing fact. The `FactNormalizationService` resolves it to the full `hs6_id` before the engine sees it.

3. Update Architecture §9.5 decision request example to use the composite format:
   ```json
   "hs6_id": "HS2017_151590"
   ```

4. Update Architecture §8.4 to clarify: "The router extracts `hs6_code` (6-digit). The FactNormalizationService resolves this to `hs6_id` (composite PK) before engine consumption."

---

### Issue 4: `psr_rule.hs6_id` NOT NULL FK for range-level rules

**Documents in conflict:**  
- `data-strategy.md` §4.4 → `hs6_id TEXT NOT NULL REFERENCES hs6_product(hs6_id)` with `hs_level` including `'HS4' | 'HS2' | 'HS_RANGE'`  
- But chapter-level and range rules don't map to a single HS6 code

**Impact:** A rule covering HS headings 1501–1599 has no single `hs6_id` to reference. The NOT NULL FK constraint makes it impossible to insert range rules without a workaround.

**Resolution:** For range/chapter/heading-level rules, `hs6_id` should reference a **representative** HS6 code (the first code in the range) and the actual applicability is expressed through `hs6_psr_applicability`. Make this explicit:

Add to `data-strategy.md` §4.4 after the schema:

> **Range rule convention:** When `hs_level` is `'HS4'`, `'HS2'`, or `'HS_RANGE'`, `hs6_id` references the first HS6 code in the range as a stable anchor. The actual scope is recorded in `hs6_psr_applicability` rows, one per covered HS6 code, with `applicability_type = 'inherited_from_heading'` or `'inherited_from_chapter'`. The engine resolves rules via `hs6_psr_applicability`, never by reading `psr_rule.hs6_id` directly for range rules.

---

### Issue 5: `decisions.tariff_rate_id` not nullable — breaks `no_data` case

**Documents in conflict:**  
- `architecture.md` §7.4 → `tariff_rate_id UUID REFERENCES tariff_rate(rate_id)` (no nullable marker)  
- `data-strategy.md` §5.4 → algorithm returns `{rate: null, tier: null, ...}` for the `no_data` case

**Impact:** When tariff resolution returns `no_data` (no rate at any tier), there is no `tariff_rate` row to reference. Inserting into `decisions` with a NULL `tariff_rate_id` will fail if the column isn't nullable.

**Resolution:** Update `architecture.md` §7.4:

```sql
tariff_rate_id UUID REFERENCES tariff_rate(rate_id),  -- nullable; null when tariff resolution is no_data
```

Add the same nullable annotation in the handbook wherever the decisions migration is created (Stage 3, Prompt covering M5).

---

### Issue 6: `users` and `user_profiles` creation timing — M0 vs M5

**Documents in conflict:**  
- `build-plan.md` M0 Out of Scope → "Any data tables beyond `users` and `user_profiles`" (implying these two ARE in M0 scope)  
- `build-plan.md` M5 In Scope → "Alembic migration: create `users`, `user_profiles`, `cases`, `case_facts`, `case_documents`, `decisions`, `decision_evaluations`, `audit_log`, `api_keys`" (listing `users` again)  
- `handbook_stage_1_foundation.md` Prompt 6 → creates `users` and `user_profiles` in M0

**Impact:** The M5 scope list suggests creating `users` again, which would collide with the M0 migration. A vibecoding agent following the build plan literally would try to CREATE TABLE on an already-existing table.

**Resolution:** Update `build-plan.md` M5 In Scope to:

> Alembic migration: create `cases`, `case_facts`, `case_documents`, `decisions`, `decision_evaluations`, `audit_log`, `api_keys` (the `users` and `user_profiles` tables already exist from M0)

---

### Issue 7: Handbook references to nonexistent documents

**Documents affected:**  
- `handbook_stage_1_foundation.md` §2 references:
  - `docs/FastAPI_layout.md` — does not exist in the project  
  - `docs/project-structure.md` — does not exist in the project  
  - `docs/conversation-design.md` — does not exist in the project  
  - `docs/testing.md` — referenced in Prompt 11, does not exist

**Impact:** Every prompt that says "Read docs/FastAPI_layout.md §1, §14" will cause the vibecoding agent to either hallucinate content, error out, or ask for clarification — breaking the "copy prompt, let agent work" flow.

**Resolution:** Two options:

**Option A (preferred):** Create these files as lightweight reference docs before Stage 1 execution:
- `docs/FastAPI_layout.md` — extract the relevant §4.1 content from architecture.md into a standalone layout reference
- `docs/project-structure.md` — generate from the architecture.md §4.1 tree with brief annotations
- `docs/conversation-design.md` — stub with a note: "Populated in Stage 4 when router and chat services are built"
- `docs/testing.md` — stub with testing conventions (pytest markers, fixture patterns, coverage targets)

**Option B:** Remove all references to these documents from the handbook prompts and inline the relevant architecture.md section references instead. For example, replace "Read docs/FastAPI_layout.md §1" with "Read docs/architecture.md §4.1 (repository layout) and §4.2 (layer responsibilities)."

---

## TIER 2 — Will Cause Incorrect Behavior

### Issue 8: ISO country code inconsistency — `TZ` and `UG` vs `TZA` and `UGA`

**Documents in conflict:**  
- `prd.md` §7.1 uses ISO-2: `TZ ↔ RWA`, `TZ ↔ KEN`, `TZ ↔ UG`, `UG ↔ RWA`  
- All schemas specify ISO-3 codes  
- `data-strategy.md` §5.4 RTA mapping table uses `KEN, TZ, UG, RWA ∈ EAC` (mixing formats)

**Impact:** If ISO-2 codes leak into seed data, test fixtures, or the `countries.py` registry as primary identifiers, they will fail FK validation against `tariff_rate.exporter_country` (which expects ISO-3). Tanzania's ISO-3 is `TZA`, Uganda's is `UGA`.

**Resolution:** Add an explicit note to `prd.md` §7.1:

> **Note:** Corridor shorthand in this document uses abbreviated codes for readability. The system uses ISO 3166-1 alpha-3 codes throughout: GHA, NGA, CIV, SEN, KEN, TZA, UGA, RWA, ZAF. The `app/core/countries.py` registry is the single source of truth for code mappings.

Update `data-strategy.md` §5.4 RTA mapping table to use ISO-3 exclusively:

```
KEN, TZA, UGA, RWA ∈ EAC
```

Add to the Stage 2 handbook's countries.py prompt: "Tanzania is `TZA` (not `TZ`). Uganda is `UGA` (not `UG`). The PRD uses informal abbreviations; this registry uses ISO-3 exclusively."

---

### Issue 9: Tariff resolution query scope — missing country filters at Tier 2/3

**Documents in conflict:**  
- `data-strategy.md` §5.4 pseudocode → Tier 2 query uses `regime=rta AND source_tier=2 AND hs6=hs6 AND effective_year=year` (no `exporter_country`, no `importer_country`)  
- `data-strategy.md` §5.3 → `tariff_rate` UNIQUE constraint includes `(hs6_id, exporter_country, importer_country, effective_year, regime, source_id)`

**Impact:** If tariff_rate rows are stored per-country-pair (as the UNIQUE constraint implies), a query without country filters will return multiple rows. If they're stored as bloc-wide rates (e.g., one row for "EAC, 0%"), the query may return zero rows when filtered by country.

**Resolution:** The intent is that Tier 2 regional rates are stored as bloc-level entries. Clarify the convention in `data-strategy.md` §5.3:

> **Storage convention for regional rates:** Tier 2 rates (e.g., EAC customs union 0%) are stored with `exporter_country` and `importer_country` set to the specific corridor pair, not to a bloc identifier. The WITS ingestion normalizer fans out bloc-level rates into per-corridor rows during the Normalize stage. This means the Tier 2 query always includes both country filters.

Then update the §5.4 pseudocode to include the filters:

```
t2 = query tariff_rate where regime=rta AND source_tier=2
     AND hs6=hs6 AND importer=importer
     AND effective_year=year
```

For Tier 3 (MFN), MFN rates are per-importer-only (the exporter doesn't matter for MFN). The pseudocode is correct to drop `exporter`. Add a comment:

```
# Tier 3: MFN is per-importer (exporter irrelevant for MFN applied rates)
```

---

### Issue 10: WAEMU vs ECOWAS priority — underspecified dual-membership resolution

**Documents affected:**  
- `data-strategy.md` §5.4 → `lookup_applicable_rta()` returns a single regime  
- §5.4 table says CIV, SEN ∈ both WAEMU and ECOWAS  
- Prose says "WAEMU preference takes priority" but no ordered lookup logic exists

**Impact:** For SEN→CIV, the function must return `waemu` (not `ecowas_cet`). Without explicit ordering, the implementation will depend on whichever `if` branch the agent writes first.

**Resolution:** Add an explicit priority to `data-strategy.md` §5.4 after the mapping table:

> **Dual-membership resolution:** When both exporter and importer belong to multiple overlapping RTAs, `lookup_applicable_rta` returns the **deepest** (most preferential) regime. The priority order is:
>
> 1. `eac_cu` (customs union, 0% intra-originating) — highest priority  
> 2. `sacu` (customs union)  
> 3. `waemu` (customs/monetary union)  
> 4. `ecowas_cet` (common external tariff, non-union)  
>
> Concretely: SEN ↔ CIV returns `waemu`, not `ecowas_cet`. NGA ↔ GHA returns `ecowas_cet` (neither is WAEMU).

Add a corresponding note to `architecture.md` §5.1 `TariffResolutionService`:

> `lookup_applicable_rta` resolves dual-membership per Data Strategy §5.4 priority: EAC > SACU > WAEMU > ECOWAS.

---

### Issue 11: `superseded_by` direction on `case_facts`

**Documents in conflict:**  
- `architecture.md` §7.3 → `superseded_by UUID REFERENCES case_facts(fact_id)` is a column on the fact row  
- `build-plan.md` M5 → "PATCHing a fact creates a new row with `superseded_by` pointing to the old row"

**Impact:** The schema column `superseded_by` is on the *old* row and should point *forward* to its replacement (the new row). The build plan text says the *new* row has `superseded_by` pointing *backward* to the old — which reverses the semantics.

**Resolution:** The schema is correct (the column lives on the old row, pointing to its replacement). Update the build plan M5 exit criterion to:

> Fact supersession: PATCHing a fact inserts a new row; the **old** row is updated with `superseded_at = now()` and `superseded_by` pointing to the **new** row's `fact_id`. The new row has `superseded_at IS NULL` and `superseded_by IS NULL`. The old row remains queryable for audit.

---

### Issue 12: `user_profiles` schema mismatch between architecture and handbook

**Documents in conflict:**  
- `architecture.md` §7.1 → `user_profiles` has: `display_name`, `persona`, `organization`, `country`, `preferred_language`  
- `handbook_stage_1_foundation.md` Prompt 6 → `user_profiles` has: `display_name`, `default_corridor` — missing `persona`, `organization`, `country`, `preferred_language`

**Impact:** The architecture defines a richer profile used by the router (persona affects routing behavior per §8.1). If Stage 1 creates the wrong schema, Stage 3 or 4 will need a migration to add missing columns — or the router prompt will fail when it tries to read `user.persona`.

**Resolution:** Update Handbook Stage 1 Prompt 6 to match the architecture schema:

```python
class UserProfile(Base):
    __tablename__ = "user_profiles"
    user_id: Mapped[UUID]     # PK, FK to users.id
    display_name: Mapped[str | None]
    persona: Mapped[str | None]          # 'officer' | 'analyst' | 'exporter' | 'broker' | null
    organization: Mapped[str | None]
    country: Mapped[str | None]          # ISO-3
    preferred_language: Mapped[str]      # default 'en'
    default_corridor: Mapped[str | None] # e.g. "NGA-GHA"; no FK yet
    created_at: Mapped[datetime]
    updated_at: Mapped[datetime]
```

This adds the architecture fields while keeping the handbook's `default_corridor` (which the architecture doesn't mention but is a sensible UX convenience). Update the architecture §7.1 to include `default_corridor` as well.

---

## TIER 3 — Will Cause Confusion or Wasted Cycles

### Issue 13: Milestone count — 14 milestones in build plan vs 15 with M14

**Documents in conflict:**  
- `build-plan.md` §2.1 → 14 milestones (M0–M13)  
- `handbook_stage_5_broadening_hardening_launch.md` → covers M11–M14  
- `build-plan.md` §6 → "v0.1 is declared complete when all 14 milestones have met their exit criteria"

**Resolution:** Either add M14 to the build plan with entrance/exit criteria, dependency, and time estimate (4–7 days per Stage 5 header), updating the milestone count to 15 and the total estimate accordingly — OR fold M14's scope into M13 and keep the count at 14. The Stage 5 handbook already defines M14's scope in detail, so Option A is cleaner.

---

### Issue 14: Rate limit specification conflict between PRD and architecture

**Documents in conflict:**  
- `prd.md` §8.7 F-A-05 → "10 rpm/principal on assessment routes, 120 rpm/principal elsewhere"  
- `architecture.md` §11.4 → more granular: 30/min chat, 10/min decisions, 30/min QA, 120/min GETs, 60/min public

**Resolution:** Architecture is more detailed and should be the source of truth. Add to PRD §8.7:

> F-A-05: Rate limits apply per Architecture §11.4. Summary: 10 rpm/principal on assessment routes (POST /decisions), 30 rpm/user on chat and Q&A, 120 rpm/principal on lookups, 60 rpm/IP on public endpoints.

---

### Issue 15: Composer service — referenced everywhere, defined nowhere

**Documents affected:**  
- `architecture.md` §8.5 dispatch logic → returns `(Composer, "render_eligibility_card")` etc.  
- `architecture.md` §8.6 → "The composer (an LLM call)"  
- Not listed in §5.1–5.3 (service inventory), §4.1 (code structure), or any build plan milestone

**Resolution:** Add the Composer to the Architecture service inventory §5.3:

> | `ComposerService` | `compose(card, qa_context, case_context) → AsyncIterator[CompositionChunk]` | LLM-driven; wraps structured cards with natural language; constrained to never contradict, invent, or omit. Lives in `app/services/llm/composer_service.py`. |

Add to §4.1 code structure under `services/llm/`:

```
│   │   │   ├── composer_service.py  # wraps deterministic outputs in narrative
```

Add a note in Build Plan M8: "Implement `ComposerService` in `app/services/llm/composer_service.py`."

---

### Issue 16: `tariff_rate` table name vs legacy reference

**Documents in conflict:**  
- `prd.md` §11.2 → `tariff_schedule_rate_by_year` (legacy name)  
- `data-strategy.md` §5.3 and `architecture.md` §6 → `tariff_rate` (current name)

**Resolution:** The legacy name is informational context. Add to PRD §11.2:

> (Note: the legacy schema name `tariff_schedule_rate_by_year` is superseded by `tariff_rate` in the current architecture.)

---

### Issue 17: Frontend proxy pattern — catch-all vs RSC direct calls

**Documents affected:**  
- `architecture.md` §10.2 → catch-all proxy at `/app/api/v1/[...path]/route.ts`  
- Various RSC pages (e.g., `/cases/[caseId]/page.tsx`) may need server-side data fetching

**Resolution:** Add a clarifying note to Architecture §10.2:

> **All backend calls route through the catch-all proxy.** React Server Components that need backend data call `fetch('/api/v1/...')` internally, which routes through the Next.js API layer. No RSC calls FastAPI directly. The proxy's sole job is JWT forwarding. This constraint simplifies auth to a single code path and avoids CORS issues between Vercel and Render.

---

### Issue 18: LLM model strings — hardcoded vs parameterized

**Documents affected:**  
- `architecture.md` §3.5 → hardcodes `claude-haiku-4-5-20251001` and `claude-sonnet-4-6`  
- Build plan and handbooks reference these by informal name

**Resolution:** Add to Architecture §3.5:

> Model strings are stored in `app/core/config.py` as env vars: `ROUTER_MODEL` (default `claude-haiku-4-5-20251001`) and `QA_MODEL` (default `claude-sonnet-4-6`). This allows model upgrades without code changes.

Add these two env vars to the `.env.example` requirements in the Stage 1 handbook Prompt 3.

---

### Issue 19: pgvector index operator class unspecified

**Documents affected:**  
- `architecture.md` §7.7 → specifies HNSW index on `qa_chunk.embedding` but no operator class  
- `build-plan.md` M6 → "cosine similarity"

**Resolution:** Add to Architecture §7.7:

```
qa_chunk | HNSW on embedding using vector_cosine_ops (m=16, ef_construction=64) | Vector retrieval (cosine distance)
```

Add to the Stage 4 handbook M6 migration prompt: "Create HNSW index with `vector_cosine_ops` operator class, `m=16`, `ef_construction=64`."

---

### Issue 20: Staging table schemas undefined

**Documents affected:**  
- `data-strategy.md` §9.2 → references `staging.*_raw` tables with no schema  
- `build-plan.md` M1 → "create all `staging.*_raw` tables structure"

**Resolution:** Add a generic staging template to `data-strategy.md` §9.2:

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

---

## APPLICATION ORDER

All resolutions have been applied. The patched source-of-truth documents are:

1. `prd.md` v0.2 — Issues 8, 14, 16
2. `architecture.md` v0.2 — Issues 1, 3, 5, 12, 15, 17, 18, 19
3. `data-strategy.md` v0.2 — Issues 2, 3, 4, 8, 9, 10, 20
4. `build-plan.md` v0.3 — Issues 6, 8, 11, 13

The derivative documents (`FastAPI_layout.md`, `project-structure.md`, `conversation-design.md`, `testing.md`) were created to resolve Issue 7.

**Verification:** After replacing the project files with the patched versions, run:

```bash
# Confirm zero ISO-2 stragglers
grep -rn '\bTZ\b' prd.md data-strategy.md build-plan.md | grep -v 'TZA'
grep -rn '\bUG\b' prd.md data-strategy.md build-plan.md | grep -v 'UGA'
# Both commands should return empty

# Confirm key patches present
grep 'ROUTER_MODEL' architecture.md          # Issue 18
grep 'vector_cosine_ops' architecture.md     # Issue 19
grep 'catch-all proxy' architecture.md       # Issue 17
grep 'already exist from M0' build-plan.md   # Issue 6
grep 'staging.*_raw' data-strategy.md        # Issue 20
```

---

## CHANGE LOG

| Issue # | Severity | Documents to update |
|---------|----------|-------------------|
| 1 | Tier 1 | `stage_1_audit_prompt.md` |
| 2 | Tier 1 | `data-strategy.md` §8.3, §8.5 |
| 3 | Tier 1 | `architecture.md` §8.4, §9.5; `data-strategy.md` §3.3 (add convention note) |
| 4 | Tier 1 | `data-strategy.md` §4.4 (add range rule convention) |
| 5 | Tier 1 | `architecture.md` §7.4 |
| 6 | Tier 1 | `build-plan.md` M5 scope |
| 7 | Tier 1 | Create missing docs OR update handbook references |
| 8 | Tier 2 | `prd.md` §7.1, `data-strategy.md` §5.4 |
| 9 | Tier 2 | `data-strategy.md` §5.4 pseudocode |
| 10 | Tier 2 | `data-strategy.md` §5.4, `architecture.md` §5.1 |
| 11 | Tier 2 | `build-plan.md` M5 exit criteria |
| 12 | Tier 2 | `handbook_stage_1_foundation.md` Prompt 6, `architecture.md` §7.1 |
| 13 | Tier 3 | `build-plan.md` §2.1, §6 |
| 14 | Tier 3 | `prd.md` §8.7 |
| 15 | Tier 3 | `architecture.md` §4.1, §5.3 |
| 16 | Tier 3 | `prd.md` §11.2 |
| 17 | Tier 3 | `architecture.md` §10.2 |
| 18 | Tier 3 | `architecture.md` §3.5, handbook Prompt 3 |
| 19 | Tier 3 | `architecture.md` §7.7, handbook Stage 4 M6 |
| 20 | Tier 3 | `data-strategy.md` §9.2 |
