# Proposal: [Short Descriptive Title]

**ID:** P[N] — increment from last entry  
**Created:** YYYY-MM-DD  
**Author:** [Name or agent]  
**Status:** Draft | Under Review | Approved | Rejected | Superseded  
**PRD reference:** `docs/PRD.md` §[N] — [section title]

> **VIR Note:** This proposal is an optional pre-implementation gate. Complete it before modifying any boundary documents or writing production code. Approval converts this file into a PRD update + PLAN.md entry. Do not skip the LocalTest step for changes affecting interfaces, contracts, or more than one file.

---

## 1. Context

[Why this proposal exists. What triggered it — a bug, a feature gap, a performance issue, an architectural observation? One paragraph maximum.]

### Source references *(optional)*

| Type | ID | Title | Link |
|------|----|-------|------|
| Bug  | B[N] | [Title from BUGS.md] | `docs/BUGS.md#YYYY-MM-DD-title` |
| Issue | I[N] | [Title from ISSUES.md] | `docs/ISSUES.md#IN-title` |

> Remove the table if this proposal is not derived from a bug or issue.

---

## 2. Problem Statement

[Precise description of what is wrong or missing. Include actual vs. expected behavior where applicable. Be specific — reference file paths, function names, and section numbers.]

**Scope:** `[file.py]` → `[function()]` | `[docs/PRD.md §N]` | system-wide  
**Severity:** Critical | High | Medium | Low

---

## 3. Proposed Solution

[What will change. One clear description — not a list of alternatives. If alternatives were considered, record them in §6.]

### Affected files

| File | Change type | Description |
|------|-------------|-------------|
| `module_a.py` | Modify | [What changes and why] |
| `module_b.py` | Modify | [What changes and why] |
| `docs/PRD.md` | Update | §[N] — [what needs to be updated] |
| `docs/ISSUES.md` | Close | I[N] resolved by this change |

### Interface delta *(if applicable)*

```python
# Before
def existing_function(param_a: str) -> Result:
    ...

# After
def existing_function(param_a: str, param_b: int = 0) -> Result:
    ...
```

### Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Breaking change to caller X] | Low / Medium / High | [Description] | [How to mitigate] |
| [Performance regression] | Low / Medium / High | [Description] | [How to mitigate] |

---

## 4. Validation Plan

[How to confirm the solution works. This section drives LOCAL_TEST.md — copy it there when approved.]

```bash
# Verification command (runnable, not prose)
python3 -c "
from package.module import Component
result = Component().method(test_input)
assert result.status == 'expected', f'Got {result.status}'
print('Proposal P[N] validation: PASS')
"
```

**Pass criteria:**
- [ ] [Criterion 1 — measurable, binary]
- [ ] [Criterion 2]
- [ ] No regressions in existing acceptance tests

---

## 5. PRD Impact

[List every boundary document that must be updated if this proposal is approved. If none, write "None — implementation-only change."]

| Document | Section | Required change |
|----------|---------|-----------------|
| `docs/PRD.md` | §[N] | [What to add, remove, or reword] |
| `docs/spec/PRD-[subsystem].md` | §[N] | [What to add, remove, or reword] |
| `CLAUDE.md` | [Section] | [Update agent onboarding context] |

---

## 6. Alternatives Considered *(optional)*

| Option | Why rejected |
|--------|-------------|
| [Alternative A] | [Reason] |
| [Alternative B] | [Reason] |

---

## 7. Decision

**Outcome:** Approved | Rejected | Needs revision  
**Decision date:** YYYY-MM-DD  
**Decided by:** [Name]  
**Notes:** [Rationale, conditions, or follow-up actions]

> On approval: create or update `LOCAL_TEST.md` from §4, then update PRD documents per §5, then create/update `PLAN.md`.  
> On rejection: set status to Rejected and record rationale above.

---

<!--
TEMPLATE — copy this block for new entries:

# Proposal: [Title]

**ID:** P[N]
**Created:** YYYY-MM-DD
**Author:**
**Status:** Draft
**PRD reference:** `docs/PRD.md` §[N]

## 1. Context
## 2. Problem Statement
## 3. Proposed Solution
## 4. Validation Plan
## 5. PRD Impact
## 7. Decision
-->
