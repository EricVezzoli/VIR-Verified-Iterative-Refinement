# PRD: [Product Name]

**Version:** 0.1
**Date:** YYYY-MM-DD
**Status:** Draft | Approved for Prototype | Approved for Plan Development | Approved for Implementation
**VIR mode:** Prototype | Full

> **Document Authority:** This is the root PRD — the axiomatic source of truth for the product per VIR methodology. Sub-documents extend but do not override it. It is authoritative, not infallible: it is subject to the User-Facing Review (`templates/REVIEW.md`) like any deliverable.

> **Use this template for user-facing products** (apps, sites, onboarding flows, prototypes). For back-end systems use `templates/PRD.md`. Leave out sections that do not apply and say so in one line — do not leave template text.

### Change log

| Version | Date | Change | Source |
|---------|------|--------|--------|
| 0.1 | YYYY-MM-DD | First draft | Requester brief |

---

## 1. Problem & Vision

[2–3 sentences: who has the problem, what it costs them today, what changes when this exists.]

**In scope (this version):** [one line]
**Market / launch:** [geography, language, platform]

---

## 2. Personas

| Persona | Situation | Job to be done | What they must give us |
|---------|-----------|----------------|------------------------|
| [Name — role] | [Context] | [When I …, I want to …, so I can …] | [Data / actions required] |

---

## 3. Business Model *(omit for internal tools)*

[How value is exchanged: pricing, credits, revenue share, who pays whom. Use tables for rules with numbers.]

---

## 4. Hypotheses & Success Criteria

Each criterion is a testable hypothesis. The prototype exists to start testing these.

| # | We believe… | We'll know we're right when… | Measured by |
|---|-------------|------------------------------|-------------|
| H1 | [Belief about user behaviour] | [Metric reaches threshold] | [Event / survey / test] |
| H2 | | | |

---

## 5. User Journey & Core Flow

[The steps a user goes through, screen by screen. Name every screen; state its single job, its inputs and what moves the user on.]

```
Entry → Screen 1 (job) → Screen 2 (job) → … → Done (what the user sees)
```

### Screen 1: [Name]
- **Job:** [one sentence]
- **Inputs:** [fields / choices / media]
- **Moves on when:** [validation rule]

### Done
- **User sees:** [plain-language outcome, next steps]
- **System stores (never shown):** [reference to §6]

---

## 6. Data Model

[The structured record the flow produces. Mark every field as **user-visible** or **internal**.]

```json
{ "entity": { "field": "" } }
```

---

## 7. Interfaces & Contracts

[APIs, AI prompts and their output contracts, closed vocabularies. Include the fallback when a dependency is unavailable.]

---

## 8. Experience Rules

Non-negotiable rules for anything a user sees. Feed these into the User-Facing Review.

- **Internal data stays internal** — ids, JSON, raw AI output, debug text never appear in the UI
- [Accessibility floor, e.g. every step completable without voice]
- [Tone of voice, e.g. plain, warm, second person]
- [Hard limits, e.g. max 3 onboarding screens]

---

## 9. Error & Edge States

| Case | What the user sees | What the system does |
|------|--------------------|----------------------|
| [Permission refused] | [Message + alternative] | [Fallback] |

---

## 10. Out of Scope

[Explicit list. Each item names when it comes back, if known.]

---

## 11. Decision Log

Filled **first**, by **Phase 0.5 Clarify** (it is normal for the first saved PRD to be only the header and this section), and kept current. Requester answers are quoted, next to the question they answer, before they are interpreted. If the requester delegated approval, name the approver here as an Assumption.

### Open

| # | Question | Affects | Blocking? |
|---|----------|---------|-----------|
| Q1 | [Question] | [§ / screen] | Yes / No |

### Resolved

| # | Question | Requester's answer (verbatim) | Decision | Date |
|---|----------|------------------------------|----------|------|

### Assumptions (made instead of asking)

| # | Assumption | Why it was safe to assume | Reverse if |
|---|------------|---------------------------|-----------|

---

## 12. Artefacts Register

Every non-code deliverable, so it can be found and checked against this PRD.

| Artefact | Location / link | Built from PRD version | Last review (REVIEW.md) |
|----------|-----------------|------------------------|-------------------------|
| Clickable prototype | [path or URL] | 0.x | YYYY-MM-DD PASS / FAIL |
| Demo video | [path] | 0.x | |
