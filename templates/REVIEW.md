# User-Facing Review: [Artefact name]

**Artefact:** [prototype URL / screen / video / email]
**PRD:** `docs/PRD.md` v[x.y] — §5 Core Flow, §8 Experience Rules
**Date:** YYYY-MM-DD
**Reviewer:** [Name or agent]
**Result:** PASS | FAIL

> **VIR Note:** Run this in Phase 4 Reconcile on everything a user will see or hear. It checks the deliverable *and the spec behind it*: if the PRD requires something that fails here, the finding goes to `ISSUES.md` and the PRD is corrected. Each item is binary and cites its evidence (screenshot, frame grab, page text, transcript).
>
> **Look, don't only script.** Scripted checks catch regressions; most review findings are only visible by looking. Take a screenshot of every screen and state (including empty, error and AI-filled states) and inspect each one against this list before marking anything PASS.
>
> **Don't pre-fill.** Leave Result, the PRD change log line and the Artefacts Register "Last review" column empty until the review has actually run.

---

## 1. Internal data

- [ ] No JSON, ids, enum values, field names or raw AI output visible on any screen
- [ ] No debug text, placeholder text, "lorem ipsum" or TODOs
- [ ] No internal metrics (rev share, margins, model names) unless the PRD says users see them

## 2. Spec conformance

- [ ] Every screen in PRD §5 exists, in order, and does its one job
- [ ] Hard limits in PRD §8 hold (e.g. screen count, required fields)
- [ ] Every §9 error state has a user-visible message and a way forward
- [ ] Nothing out of scope (PRD §10) appears

## 3. Clarity of copy

- [ ] Buttons say what happens ("Finish", "Pay per stay"), not "Submit" / "OK"
- [ ] Labels use the user's words, not the system's
- [ ] Every AI-filled value is marked as such and editable

## 4. Accessibility & robustness

- [ ] Every step completable by keyboard / taps alone (no single required modality, e.g. voice)
- [ ] Works at 360 px width with no horizontal scroll
- [ ] Readable in light and dark themes
- [ ] Focus is visible on every control

## 5. Media (videos, audio, images) *(if applicable)*

- [ ] Narration voice and pacing fit the audience (no robotic / placeholder TTS in anything shown externally)
- [ ] Captions match the narration
- [ ] Anything staged or simulated is disclosed to the requester
- [ ] Length within the brief

---

## Findings

| # | Item | Evidence | Severity | Logged as |
|---|------|----------|----------|-----------|
| 1 | [Failed item] | [screenshot / text] | High / Med / Low | `ISSUES.md` I[n] / `BUGS.md` |

**Evidence commands:**

```bash
# Dump visible text of every screen (Playwright: page.inner_text('body') per state) to screens.txt, then
# look for structural leaks, not ordinary words — braces, quoted keys, snake_case/ids, enum-looking tokens:
grep -nE '[{}\[\]]|"[A-Za-z_]+"\s*:|\b[a-z]+_[a-z_]+\b|\b(null|undefined|NaN)\b' screens.txt
# Expect false positives; every hit is reviewed by eye, and the screenshot is the evidence.
```
