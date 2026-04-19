# Conversation Design

**Version:** v0.1 (stub)
**Status:** Planning stub — sections become authoritative only after the corresponding Stage 4 prompt populates them
**Document date:** 2026-04-17
**Source of truth:** Only populated sections are authoritative. Prompts must not assume missing sections already exist.

---

## 0. Purpose

This document defines the assistant persona, conversation state machine, message templates, turn structure, conversation boundaries, contradiction guardrails, and failure-mode expectations for the AIS chat interface.

**This is a stub.** It will be populated during Stage 4 (Milestone M6–M10) when the router, composer, and chat services are implemented. Until then, the following section headers indicate the planned structure. The regression corpus of 28 adversarial scripts is authored in Stage 4 test data (`tests/conversation/failure_modes.yaml`), not in a prerequisite source document.

---

## §1 — Assistant persona

_To be defined in Stage 4. Covers: name, tone, formality level, domain boundaries, what the assistant claims to know vs. what it defers to the engine._

---

## §2 — Conversation state machine

_To be defined in Stage 4. Covers: states (GREETING, FACT_GATHERING, AWAITING_CONFIRMATION, RESULT, FOLLOW_UP, ERROR, OUT_OF_SCOPE), transitions, intent-to-state mapping, and `recent_intents` tracking for FOLLOW-UP detection._

---

## §3 — Message templates by state

_To be defined in Stage 4. Subsections:_

### §3.1 — Welcome and help messages

_Static welcome, help, and onboarding messages._

### §3.2 — Fact gathering prompts

_Templates for requesting missing facts from the user._

### §3.3 — Confirmation messages

_Templates for confirming facts before running the engine._

### §3.4 — Acknowledgment templates

_Short acknowledgment strings per intent type._

### §3.5 — Result message templates

_Templates for eligible / not eligible / incomplete / provisional verdicts._

#### §3.5.1 — Eligible result templates
#### §3.5.2 — Not eligible result templates
#### §3.5.3 — Incomplete result templates
#### §3.5.4 — Provisional result templates

### §3.6 — Follow-up templates

_Templates for follow-up questions and continued conversation._

### §3.7 — Error templates

_User-facing error messages mapped from `error_code` values._

### §3.8 — Citation templates

_Inline citation syntax and source attribution format._

### §3.9 — Out-of-scope templates

_Polite refusal messages for questions outside the system's domain._

---

## §4 — Card rendering rules

_To be defined in Stage 4. Covers: which intents produce cards, card type registry, placeholder behavior for unknown card types, and the rule that cards are never flattened to prose._

---

## §5 — Turn structure

_To be defined in Stage 4. Subsections:_

### §5.1 — Standard turn structure

_Every turn follows: acknowledgment → core content → next action._

### §5.2 — Text vs. cards rule

_Cards are structured data rendered as components. Never flatten a card to prose text._

---

## §6 — Conversation boundaries

_To be defined in Stage 4. Covers: what the assistant does and does not know, how it handles questions outside its domain, and the polite refusal strategy._

### §6.1 — In-scope topics
### §6.2 — Out-of-scope handling and polite refusal

---

## §7 — Contradiction guardrails

_To be defined in Stage 4. Covers: the composition validator that asserts prose does not contradict card content, the 28-script adversarial replay harness, and the drift sampling check._

---

## Document control

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-04-17 | Stub creation. Section headers defined for Stage 4 population. Created to resolve Issue 7 in `project_errata_and_resolutions.md`. |
