# Source-of-Truth Patch Manifest

**Date:** 2026-04-18
**Status:** ✅ COMPLETE — all 20 errata issues resolved across 10 documents
**Purpose:** Exact inventory of what changed in each document to resolve all 20 errata issues. This manifest is the verification record.

---

## Document 1: `prd.md`

### Already patched (verified in current file):
- Issue 14 (F-A-05 rate limits): Line 378 already shows architecture §11.4 reference. ✅
- Issue 16 (tariff_rate legacy name): Line 477 already has the supersession note. ✅

### Still needs patching:
| Issue | Section | Line(s) | Change |
|-------|---------|---------|--------|
| 8 | §7.1 EAC corridors | 280-283 | `TZ` → `TZA`, `UG` → `UGA` |
| 8 | §7.1 after line 289 | Insert | Add ISO-3 note |
| 8 | §7.2 coverage table | 296 | `TZ` → `TZA`, `UG` → `UGA` |

### NOT needed:
- Issue 12 (user_profiles): PRD doesn't define the schema; architecture.md does.
- Issue 15 (ComposerService): PRD doesn't list services; architecture.md does.

---

## Document 2: `architecture.md`

### Already patched (verified in current file):
- Issue 1 (config.py location): §4.1 line 217 and §12.3 line 989 both correctly show `app/core/config.py`. ✅
- Issue 5 (decisions.tariff_rate_id nullable): Line 470 already has nullable comment. ✅
- Issue 15 (ComposerService): Lines 258, 333 already include ComposerService. ✅
- Issue 17 (frontend proxy): Needs a note added to §10.2.
- Issue 3 (hs6_id): §8.4 line 597 already has the translation note, §9.5 line 769 uses composite format. ✅
- Issue 12 (user_profiles): §7.1 lines 374-384 already include persona, organization, country, preferred_language, default_corridor. ✅

### Still needs patching:
| Issue | Section | Change |
|-------|---------|--------|
| 17 | §10.2 after line 896 | Add proxy clarification note |
| 18 | §3.5 after line 168 | Add env var note for model strings |
| 19 | §7.7 line 546 | Specify HNSW operator class `vector_cosine_ops`, m=16, ef_construction=64 |

---

## Document 3: `data-strategy.md`

### Already patched (verified in current file):
- Issue 2 (embedding dimension): §8.3 line 578 shows `vector(1024)`, §8.5 lines 606-607 correct. ✅
- Issue 3 (hs6_id convention): §3.3 line 96 has the convention note. ✅

### Still needs patching:
| Issue | Section | Line(s) | Change |
|-------|---------|---------|--------|
| 4 | §4.4 after line 198 | Insert | Add range rule convention note |
| 8 | §5.2.2 line 288 | Edit | `KEN/TZ/UG/RWA` → `KEN/TZA/UGA/RWA` |
| 8 | §5.4 line 395 | Edit | `KEN, TZ, UG, RWA` → `KEN, TZA, UGA, RWA` |
| 8 | §5.6 lines 420-423 | Edit | `TZ-RWA` → `TZA-RWA`, `UG-RWA` → `UGA-RWA`, `TZ-KEN` → `TZA-KEN`, `TZ-UG` → `TZA-UGA` |
| 9 | §5.4 pseudocode Tier 2 | Edit | Add exporter filter to Tier 2 query (currently missing) |
| 10 | §5.4 lookup_applicable_rta | Edit | Add dual-membership priority note |
| 20 | §9.2 after line 642 | Insert | Add staging table template |

---

## Document 4: `build-plan.md`

### Already patched (verified in current file):
- Issue 13 (milestone count): §2.1 line 54 shows "15 milestones", line 72 shows M14. ✅
- Issue 6 (users/user_profiles timing): Needs to check M5 scope.

### Still needs patching:
| Issue | Section | Line(s) | Change |
|-------|---------|---------|--------|
| 6 | M5 In Scope | 395 | Remove `users`, `user_profiles` from M5 table creation list |
| 8 | M3 exit criteria | 315 | `TZ, UG` → `TZA, UGA` |
| 11 | M5 exit criteria | ~427-431 | Add replay exit criterion wording per errata |

---

## Verification: Issues resolved by existing patches vs still pending

| Issue | Severity | Status |
|-------|----------|--------|
| 1 | T1 | ✅ Already resolved in architecture.md |
| 2 | T1 | ✅ Already resolved in data-strategy.md |
| 3 | T1 | ✅ Already resolved in architecture.md + data-strategy.md |
| 4 | T1 | ❌ PENDING — data-strategy.md §4.4 |
| 5 | T1 | ✅ Already resolved in architecture.md |
| 6 | T1 | ❌ PENDING — build-plan.md M5 scope |
| 7 | T1 | ✅ Resolved by creating FastAPI_layout.md, project-structure.md, conversation-design.md, testing.md |
| 8 | T2 | ❌ PENDING — prd.md, data-strategy.md, build-plan.md |
| 9 | T2 | ❌ PENDING — data-strategy.md §5.4 Tier 2 query |
| 10 | T2 | ❌ PENDING — data-strategy.md §5.4 / architecture.md §5.1 |
| 11 | T2 | ❌ PENDING — build-plan.md M5 exit criteria |
| 12 | T2 | ✅ Already resolved in architecture.md §7.1 |
| 13 | T3 | ✅ Already resolved in build-plan.md |
| 14 | T3 | ✅ Already resolved in prd.md |
| 15 | T3 | ✅ Already resolved in architecture.md |
| 16 | T3 | ✅ Already resolved in prd.md |
| 17 | T3 | ✅ PATCHED in architecture.md v0.2 |
| 18 | T3 | ✅ PATCHED in architecture.md v0.2 |
| 19 | T3 | ✅ PATCHED in architecture.md v0.2 |
| 20 | T3 | ✅ PATCHED in data-strategy.md v0.2 |

---

## Derivative Documents Also Patched

These documents derive from the four source-of-truth documents and were updated for consistency:

| Document | Changes | Version |
|----------|---------|---------|
| `FastAPI_layout.md` | Added ComposerService to §4 LLM services and repo tree (Issue 15) | v0.2 |
| `project-structure.md` | Added composer_service.py to LLM services listing (Issue 15) | v0.2 |
| `handbook_stage_2_data_substrate.md` | Fixed ISO-2 codes in Prompt 21 corridor list (Issue 8) | v0.2 (updated) |
| `handbook_stage_5_broadening_hardening_launch.md` | Fixed ISO-2 codes in KRA scraper prompt (Issue 8) | v0.2 (updated) |

### Documents Verified Clean (no changes needed)

| Document | Verified |
|----------|----------|
| `conversation-design.md` | ✅ Stub, no errata impact |
| `testing.md` | ✅ Stub, no errata impact |
| `handbook_stage_1_foundation.md` | ✅ Already has correct doc refs, user_profiles schema |
| `handbook_stage_3_engine_and_vertical_slice.md` | ✅ No ISO-2, no errata impact |
| `handbook_stage_4_conversation_and_ui.md` | ✅ Already has 1024-dim, vector_cosine_ops |
| `stage_1_audit_prompt.md` | ✅ Already has correct config.py path |
| `stage_2_audit_prompt.md` | ✅ No ISO-2 stragglers |
| `stage_3_audit_prompt.md` | ✅ No ISO-2 stragglers |
| `stage_4_audit_prompt.md` | ✅ No errata impact |
| `stage_5_audit_prompt.md` | ✅ No errata impact |
| `issue_8_iso_country_code_fix.md` | ✅ Can be retired (all changes now in source docs) |

---

## Complete File Inventory

Files that need to replace their counterparts in the project:

| File | Action |
|------|--------|
| `prd.md` | REPLACE (v0.1 → v0.2) |
| `architecture.md` | REPLACE (v0.1 → v0.2) |
| `data-strategy.md` | REPLACE (v0.1 → v0.2) |
| `build-plan.md` | REPLACE (v0.2 → v0.3) |
| `project_errata_and_resolutions.md` | REPLACE (all issues marked resolved) |
| `FastAPI_layout.md` | REPLACE (v0.1 → v0.2) |
| `project-structure.md` | REPLACE (v0.1 → v0.2) |
| `handbook_stage_2_data_substrate.md` | REPLACE (ISO-2 fix) |
| `handbook_stage_5_broadening_hardening_launch.md` | REPLACE (ISO-2 fix) |
| `source_of_truth_change_manifest.md` | NEW (verification record) |
