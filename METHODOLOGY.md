# VIR Methodology — Complete Guide

## What is VIR?

**Verified Iterative Refinement (VIR)** is a documentation-first methodology for building complex software systems. It was designed for projects where:

- **Correctness is critical** — financial systems, infrastructure, safety-critical code
- **AI coding agents are part of the workflow** — agents need structured context to produce reliable results
- **The system evolves iteratively** — requirements change, bugs are discovered, architecture shifts

VIR is not a project management framework (like Agile or Scrum). It is a **documentation and verification discipline** that sits underneath whatever project management approach you use.

## The Three Pillars

### 1. Document Authority

Every VIR project has a **document hierarchy** with a single root document (the PRD) that is the axiomatic source of truth:

```
Root PRD
  │
  ├── Extension Specs (extend but never override root)
  │     ├── PRD-auth.md
  │     ├── PRD-api.md
  │     └── PRD-database.md
  │
  ├── Implementation Plans (derived from specs)
  │     ├── plan-auth.md
  │     └── plan-api.md
  │
  └── Operational Docs (track reality vs spec)
        ├── BUGS.md
        ├── ISSUES.md
        ├── WARNINGS.md
        ├── TESTS.md
        └── DEPLOYMENT.md
```

**Rules:**
- The root PRD is always right. If a sub-document contradicts it, the root wins.
- Extension specs must explicitly state which PRD section they extend.
- Plans must reference the spec they are derived from.
- Operational docs reference specific PRD sections when relevant.

### 2. Verification at Every Step

VIR embeds verification into the development process itself:

- **Implementation Plans** include runnable acceptance tests in every step
- **Steps are executed serially** — you must verify Step N before starting Step N+1
- **Reconciliation is mandatory** — after completing all steps, compare deliverables against the spec
- **Bugs and Warnings** include reproduction steps and validation commands

This is not "write tests after the fact." The tests are written *as part of the plan*, before any code is written.

### 3. Narrative Problem Tracking

Every bug, issue, and warning tells a **complete story**:

```
Discovery → Diagnosis → Root Cause → Fix → Validation → Integration Notes
```

This serves two purposes:
1. **Prevents repeat failures** — anyone (human or AI) can understand *why* something was fixed, not just *what* was changed
2. **Creates institutional memory** — the project's history of decisions and mistakes informs future work

## The Development Loop

### Phase 0.5: Clarify

Before writing or materially changing the PRD, the agent asks the requester the questions whose answers would change what gets built. The PRD stays **Draft** until they are answered.

1. Ask at most **5 questions**, ranked by how much each answer would change scope, data model or flow. Each question names what it affects (e.g. "§4 Data Model, Step 3"). Save them to the PRD's §11 before anything else — it is normal for the first saved PRD to be only a header and the Decision Log
2. Record each answer **together with the question it answers** — answers like "in that case…" are ambiguous without it
3. Record questions and answers in the PRD's **Decision Log** (`templates/PRD-PRODUCT.md` §11) — open questions first, then resolved with date and decision
4. Anything the agent assumes instead of asking is written as an **Assumption** in the Decision Log, so it is visible and reversible
5. Answers that raise new questions become follow-ups (F1, F2, …) — they do not block work unless marked **Blocking**

> **Key invariant:** No PRD moves past **Draft** with a blocking question open. A requester's answer is recorded in their words before it is interpreted.

**Who approves.** The requester moves the PRD out of Draft. If the requester has delegated (e.g. "you decide", or an agent acting as product owner), the approver is named in the Decision Log as an Assumption — "Approved for Prototype by [agent/role], delegated by requester on [date]" — so the requester can overturn it.

### Phase 1: Specify

1. Write or update the **root PRD** with the system's requirements — use `templates/PRD.md` for systems work and `templates/PRD-PRODUCT.md` for user-facing products (personas, journeys, hypotheses)
2. Create **extension specs** for complex subsystems
3. Define **success criteria** — measurable outcomes that determine when the work is done
4. For user-facing products, write each success criterion as a **hypothesis** ("We believe X; we'll know when Y reaches Z") so the prototype can test it

### Phase 1.5: Propose & Validate *(optional)*

This phase is a pre-implementation gate for changes that affect interfaces, contracts, or multiple components. Skip it for trivial changes (single-file, no contract impact).

1. Write a **Proposal** (`PROPOSAL.md`) — define the solution, affected files, interface delta, risks, and PRD impact before touching any boundary document
2. Reference any originating bugs (`BUGS.md`) or issues (`ISSUES.md`) in the proposal so the full cycle is traceable
3. Run a **Local Test** (`LOCAL_TEST.md`) in an isolated branch — capture the baseline, apply changes, run unit + regression + end-to-end tests
4. **If Local Test passes:** update the PRD per the proposal's §PRD Impact, then proceed to Phase 2
5. **If Local Test fails:** revise the proposal and repeat — never update the PRD or merge to main on a failed test

> **Key invariant:** The PRD is only updated after local validation passes. The proposal never modifies the source of truth until the solution is confirmed.

### Phase 2: Plan

1. Derive an **implementation plan** from the spec
2. Break work into **serial steps** — each with a clear goal, deliverables, and acceptance test
3. Identify **reuse opportunities** from existing code
4. Include **reconciliation checkpoints** at the end

**Acceptance tests may be written in any runnable form** that fits the deliverable — the rule is *runnable and binary*, not *Python*:

| Deliverable | Test form |
|-------------|-----------|
| Library, service, data | Python / shell one-liner with `assert` |
| UI flow, prototype | Browser script (Playwright, or JS run in the page) or a Gherkin scenario executed by a BDD runner |
| Copy, content, media | Checklist from `templates/REVIEW.md` with each item marked PASS / FAIL, plus the command that produced the evidence (screenshot, frame grab, transcript) |

### Phase 3: Build

1. Execute steps **serially** — do not skip ahead
2. Run each step's **acceptance test** before proceeding
3. If a test fails, fix the issue before moving to the next step
4. If the plan needs to change, update the plan document first

### Phase 4: Reconcile

1. Compare all deliverables against the spec
2. Run the full test suite
3. Record **success criteria results** (PASS / FAIL with notes)
4. **Run the User-Facing Review** (`templates/REVIEW.md`) on every screen, message and media asset a user will see. The spec is not exempt: if the PRD itself requires something that fails the review (e.g. showing internal data to users), file it and correct the PRD — the root PRD is authoritative, not infallible
5. Update the agent onboarding file (CLAUDE.md) with new module documentation
6. File any discovered issues in ISSUES.md
7. Update the **Artefacts Register** in the PRD (prototype links, demo videos, scripts) so non-code deliverables are traceable

### Phase 5: Operate

1. Track production bugs in **BUGS.md** with full narratives
2. Track known limitations in **WARNINGS.md** with mitigation status
3. Track feature gaps in **ISSUES.md** with proposed fixes
4. Update the root PRD when the system's behavior diverges from the spec

### Feedback Capture (all phases)

**Every correction from the requester is logged, in the same turn it is acted on.** A requester saying "this should not be there", "this sucks" or "change X" is a finding, not just an instruction:

- Defect against the spec or quality bar (the build is wrong, the spec is right) → `BUGS.md` entry (Status: Resolved once fixed, with the requester's words as **Context**)
- New or changed requirement, or a spec that was itself wrong → `ISSUES.md` entry with **Source: requester feedback** (or **User-Facing Review**), then a PRD update and change-log line
- In Prototype mode, where `BUGS.md` is often absent, both go to `ISSUES.md` tagged **Defect** or **Requirement**
- Preference that should outlive the project (tone, voice, style) → `CLAUDE.md` §Critical Conventions

This is what keeps a fast iteration loop from losing its history.

## Prototype Mode

For clickable prototypes, mock-ups, demos and design exercises — work measured in hours, where nothing ships to production — VIR runs a **declared lightweight path**. Declare it in `CLAUDE.md` (`**VIR mode:** Prototype`) so skipped steps are a decision, not an omission.

```
Phase 0.5 Clarify → Phase 1 Specify (PRD-PRODUCT) → Build → Phase 4 Reconcile (incl. User-Facing Review)
```

| Kept | Skipped (until the work leaves Prototype mode) |
|------|-----------------------------------------------|
| Clarify, Decision Log | `PLAN.md` — the PRD's §Core Flow is the plan |
| PRD-PRODUCT with hypotheses | `DEPLOYMENT.md`, `WARNINGS.md` |
| Runnable acceptance checks (browser / review checklist) | Phase 1.5 Proposal & Local Test |
| User-Facing Review, Artefacts Register | Serial step gates |
| Feedback Capture (BUGS / ISSUES) | |

**Exit Prototype mode** when any of these becomes true: real users or data, a second developer, code that will be reused in production. On exit, write `PLAN.md` from the prototype and run the full loop.

## Working with AI Agents

VIR is particularly effective when working with AI coding agents. Here's how:

### The Agent Onboarding File

Every VIR project has an agent onboarding file (typically `CLAUDE.md`) that gives the agent:

- **Project summary** — what the system does and its current state
- **Repository layout** — where everything is
- **Critical conventions** — non-obvious rules the agent must follow
- **Module reference** — what each file does
- **Validation steps** — how to verify changes work

This file is the agent's "briefing document." It should be comprehensive enough that the agent can work effectively without reading every file in the repository.

### How Agents Use VIR Documents

| Agent Task | VIR Document | How It Helps |
|------------|--------------|--------------|
| Understanding the system | CLAUDE.md + PRD | Provides authoritative architecture and conventions |
| Implementing a feature | Plan + Spec | Step-by-step guide with embedded tests |
| Fixing a bug | BUGS.md + WARNINGS.md | Prevents reintroducing known issues |
| Adding a new component | PRD §Extension Points + SPEC template | Consistent patterns for new code |
| Deploying changes | DEPLOYMENT.md | Exact commands and verification steps |
| Validating changes | TESTS.md | Runnable test commands with expected output |
| Proposing a non-trivial change | PROPOSAL.md | Captures solution, risks, and PRD impact before any code is written |
| Validating a proposal locally | LOCAL_TEST.md | Gates PRD updates behind a confirmed local pass |
| Starting or re-scoping work | PRD §Decision Log | Clarify questions, assumptions and decisions in one place |
| Shipping anything a user sees | REVIEW.md | Catches internal data, jargon and broken states before the requester does |

### Key Rules for Agents

1. **Clarify before specifying** — ask the top questions (max 5) and log them in the Decision Log
2. **Trust the root PRD** over any other document when conflicts arise — but run the User-Facing Review on it too
3. **Read BUGS.md and WARNINGS.md** before modifying affected components
4. **Follow Plans serially** — do not skip steps or reconciliation (in Prototype mode, the declared path replaces the Plan)
5. **Run acceptance tests** after completing each step, in whatever runnable form fits the deliverable
6. **Use precise cross-references** (file:line, §section) in all documentation updates
7. **Log every requester correction** (BUGS / ISSUES / CLAUDE.md) in the same turn you act on it
8. **Update CLAUDE.md** when adding new modules or changing conventions

## Status Labels

VIR uses consistent status labels across all document types:

| Status | Meaning | Used In |
|--------|---------|---------|
| **Open** | Not yet addressed | Issues |
| **In Progress** | Work underway | Issues, Plans |
| **Done / Resolved** | Completed and validated | Issues, Bugs |
| **Resolved (pending confirmation)** | Fixed in code, awaiting production validation | Bugs |
| **Partially resolved** | Some aspects fixed, others remain | Bugs |
| **Mitigated** | Impact reduced but root cause not eliminated | Warnings |
| **Superseded** | No longer applicable due to architectural change | Bugs, Warnings |
| **Accepted limitation** | Intentional design choice, documented trade-off | Warnings |

## Cross-Reference Conventions

VIR documents use precise cross-references to eliminate ambiguity:

| Reference Type | Format | Example |
|---------------|--------|---------|
| File | `module.py` | `db.py` |
| File + line | `module.py:123` | `db.py:456` |
| Function | `module.py` → `function()` | `db.py` → `get_record()` |
| PRD section | §N | §5 Config |
| Document | `docs/spec/PRD-auth.md` | Full relative path |
| Bug/Issue | B1, I3 | Short ID for inline references |
| Warning | W7 | Short ID for inline references |

## Frequently Asked Questions

### Do I need all the document types?

No. Start with what you need:
- **Minimum:** Root PRD + CLAUDE.md
- **Small project:** Add BUGS.md and ISSUES.md
- **Growing project:** Add Plans, Specs, WARNINGS.md, TESTS.md
- **Production system:** Add DEPLOYMENT.md

### How do I keep documents in sync with code?

1. Update CLAUDE.md whenever you add or change a module
2. When fixing a bug, update BUGS.md with the resolution
3. After major changes, reconcile the PRD against the actual implementation
4. Use the reconciliation phase to catch drift

### Can I use VIR with automated tests?

Absolutely. VIR's embedded acceptance tests in Plans complement (not replace) automated test suites. The embedded tests are for step-by-step verification during development; automated tests are for ongoing regression protection.

### How is VIR different from just writing good docs?

VIR adds three things to "just writing docs":
1. **Authority hierarchy** — clear rules for which document wins on conflicts
2. **Embedded verification** — tests live in the documentation, not separate files
3. **Narrative problem tracking** — bugs tell complete stories, not just symptoms and fixes

### Can multiple people use VIR on the same project?

Yes. The root PRD provides a shared source of truth. Extension specs let different people own different subsystems. BUGS.md and ISSUES.md provide a shared view of known problems.

### How do I use VIR with Claude Code?

See the dedicated **[Claude Code Guide](docs/CLAUDE-CODE-GUIDE.md)** for setup instructions, workflows, and best practices.
