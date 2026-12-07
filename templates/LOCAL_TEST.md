# Local Test: [Short Descriptive Title]

**Proposal:** `P[N]` — [Proposal title] (`docs/PROPOSAL.md#P[N]`)  
**Created:** YYYY-MM-DD  
**Status:** Ready | Running | Pass | Fail | Blocked  
**Branch / environment:** `[branch-name]` | local sandbox | staging

> **VIR Note:** This file records the local validation of a proposal before any PRD or production code is modified. Tests must be run in an isolated environment (local branch, sandbox, or staging). A Pass result here is the gate that authorises the PRD update and full implementation. A Fail result feeds back into the proposal as a revision, not into production.

---

## 0. Pre-flight Checklist

Complete all items before running tests.

- [ ] Isolated environment confirmed (local branch, not `main`)
- [ ] Proposal `P[N]` is in status **Approved**
- [ ] All dependencies installed (`pip install -r requirements.txt` or equivalent)
- [ ] Required environment variables set (copy from `.env_example` if needed)
- [ ] BUGS.md and WARNINGS.md reviewed for components under test

**Environment snapshot:**

```bash
# Record the exact environment for reproducibility
python3 --version
pip freeze | grep -E "(package_a|package_b)"  # replace with relevant packages
git rev-parse --short HEAD
```

---

## 1. Baseline — Confirm Pre-Change State

Verify the current behaviour before applying any changes. This anchors the test and confirms the problem described in the proposal actually exists.

```bash
python3 -c "
# [Test that demonstrates the current broken / missing behaviour]
# Expected to fail or produce the unwanted result
print('Baseline captured.')
"
```

**Expected baseline output:**

```
[Describe what currently happens — error, wrong value, missing output]
```

**Notes:** [Any quirks observed during baseline capture]

---

## 2. Apply Changes

Document exactly what was changed in the isolated environment.

| File | Change | Commit / diff ref |
|------|--------|------------------|
| `module_a.py` | [Description] | `[short hash or line range]` |
| `module_b.py` | [Description] | `[short hash or line range]` |

```bash
# Optional: record the diff for the log
git diff --stat
```

---

## 3. Unit Tests

Test the changed components in isolation before running integration tests.

### Test 3.1 — [Component / function name]

```bash
python3 -c "
from package.module import Component

# Arrange
c = Component(test_config)

# Act
result = c.method(test_input)

# Assert
assert result.status == 'expected', f'Got {result.status}'
assert result.value == expected_value, f'Got {result.value}'
print('Test 3.1: PASS')
"
```

**Pass criteria:**
- [ ] [Criterion 1]
- [ ] [Criterion 2]

**Result:** PASS | FAIL | BLOCKED  
**Notes:** [Observations, unexpected behaviour, timing]

---

### Test 3.2 — [Edge case or boundary condition]

```bash
python3 -c "
# [Test for the edge case most likely to break]
print('Test 3.2: PASS')
"
```

**Pass criteria:**
- [ ] [Criterion]

**Result:** PASS | FAIL | BLOCKED  
**Notes:**

---

## 4. Regression Tests

Verify that existing functionality is unaffected by the change. Run the acceptance tests from the relevant PLAN.md steps.

```bash
python3 -c "
# [Copy acceptance tests from PLAN.md for components touched by this change]
# Each test must still pass after the change
print('Regression: PASS — no existing behaviour broken')
"
```

**Components tested:**
- [ ] `[module_a.py]` — acceptance test from PLAN.md §Step N
- [ ] `[module_b.py]` — acceptance test from PLAN.md §Step N

**Result:** PASS | FAIL | BLOCKED  
**Notes:**

---

## 5. End-to-End Validation

Run the full validation plan from `PROPOSAL.md §4`.

```bash
python3 -c "
# [Paste validation command from PROPOSAL.md §4 verbatim]
print('Proposal P[N] validation: PASS')
"
```

**Expected output:**

```
Proposal P[N] validation: PASS
```

**Actual output:**

```
[Paste actual terminal output]
```

**Result:** PASS | FAIL | BLOCKED

---

## 6. Summary

| Test | Result | Notes |
|------|--------|-------|
| 3.1 — [Component] | PASS / FAIL | |
| 3.2 — [Edge case] | PASS / FAIL | |
| 4 — Regression | PASS / FAIL | |
| 5 — End-to-end | PASS / FAIL | |

**Overall result:** PASS | FAIL | BLOCKED  
**Completed:** YYYY-MM-DD HH:MM  
**Completed by:** [Name or agent]

---

## 7. Next Steps

### If PASS

- [ ] Update PRD and boundary documents per `PROPOSAL.md §5`
- [ ] Create or update `PLAN.md` for full implementation
- [ ] Set proposal `P[N]` status to **Approved**
- [ ] Set this file status to **Pass**
- [ ] Close or update source bug/issue if applicable (`docs/BUGS.md`, `docs/ISSUES.md`)

### If FAIL

- [ ] Document failure details below
- [ ] Revise `PROPOSAL.md §3` with updated solution
- [ ] Reset this file status to **Ready** for next round
- [ ] Do NOT merge changes to `main` or update any PRD document

**Failure details:**

```
[Paste error output, assertion failures, or unexpected behaviour]
```

**Root cause (if identified):** [Analysis]  
**Revision required in proposal:** [What needs to change in §3 or §4]

---

<!--
TEMPLATE — copy this block for new entries:

# Local Test: [Title]

**Proposal:** P[N]
**Created:** YYYY-MM-DD
**Status:** Ready
**Branch / environment:**

## 0. Pre-flight Checklist
## 1. Baseline
## 2. Apply Changes
## 3. Unit Tests
## 4. Regression Tests
## 5. End-to-End Validation
## 6. Summary
## 7. Next Steps
-->
