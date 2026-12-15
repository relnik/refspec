# AUDIT-REPORT.md — Contract Compliance Audit

> **Ship Gate Verdict:** `<PASS | PASS WITH MINOR DRIFT | FAIL — FIX REQUIRED>`
> **Contracts Audited:**
> - `DESIGN.md`: `<path — Found | Missing (Limited Baseline Audit Only)>`
> - `MOTION.md`: `<path — Found | Not Present (Audited DESIGN.md Section 5 Baseline + Core A11y)>`
> **Verification Mode:** `<[code-verified] only | [code-verified] + [visually-verified]>`
> **Scope / Views Audited:** `<list of pages, routes, or component directories inspected>`

---

## 1. Executive Summary & Dimension Scorecard

`<2–3 crisp sentences summarizing overall fidelity, highest-risk drift patterns, and whether the build is ready to ship.>`

| Audit Dimension | Status | Critical | Major | Minor | Verification |
| --- | :---: | :---: | :---: | :---: | --- |
| 1. Token Fidelity | `<PASS / DRIFT / FAIL>` | `0` | `0` | `0` | `[code-verified]` / `[visually-verified]` |
| 2. Layout & Spacing Rhythm | `<PASS / DRIFT / FAIL>` | `0` | `0` | `0` | `[code-verified]` / `[visually-verified]` |
| 3. Discard-List Leakage | `<PASS / DRIFT / FAIL>` | `0` | `0` | `0` | `[code-verified]` / `[visually-verified]` |
| 4. Anti-Slop Regression | `<PASS / DRIFT / FAIL>` | `0` | `0` | `0` | `[code-verified]` / `[visually-verified]` |
| 5. Motion & A11y Compliance | `<PASS / DRIFT / FAIL>` | `0` | `0` | `0` | `[code-verified]` / `[visually-verified]` |
| **Total** | **`<VERDICT>`** | **`0`** | **`0`** | **`0`** | — |

---

## 2. Prioritized Findings

> Ordered strictly by severity (`Critical` -> `Major` -> `Minor`). If zero findings exist for a severity tier, state `None`.

### Critical Findings

#### `AUD-01` — `<Concise Issue Title>`
- **Severity:** `Critical`
- **Dimension:** `<1. Token Fidelity | 2. Layout & Spacing Rhythm | 3. Discard-List Leakage | 4. Anti-Slop Regression | 5. Motion & A11y Compliance>`
- **Verification:** `<[code-verified] | [visually-verified]>`
- **Location:** `<exact file path / component name / line range>`
- **Contract Rule Violated:** `<exact section & rule from DESIGN.md or MOTION.md>`
- **Observed Evidence:** `<concrete code snippet, token value, or visual observation>`
- **Exact Fix Action:** `<specific, actionable remediation step without altering unrelated code>`

### Major Findings

#### `AUD-02` — `<Concise Issue Title>`
- **Severity:** `Major`
- **Dimension:** `<dimension>`
- **Verification:** `<[code-verified] | [visually-verified]>`
- **Location:** `<exact file path / component name / line range>`
- **Contract Rule Violated:** `<exact section & rule from DESIGN.md or MOTION.md>`
- **Observed Evidence:** `<concrete observation>`
- **Exact Fix Action:** `<specific, actionable remediation step>`

### Minor Findings

#### `AUD-03` — `<Concise Issue Title>`
- **Severity:** `Minor`
- **Dimension:** `<dimension>`
- **Verification:** `<[code-verified] | [visually-verified]>`
- **Location:** `<exact file path / component name / line range>`
- **Contract Rule Violated:** `<exact section & rule from DESIGN.md or MOTION.md>`
- **Observed Evidence:** `<concrete observation>`
- **Exact Fix Action:** `<specific, actionable remediation step>`

---

## 3. Explicit Scope Limitations & Unverified Areas

- `<e.g., Code-only audit: computed color contrast over dynamic images, real mobile viewport wrapping (< 768px), and runtime GPU frame pacing were not visually verified.>`
- `<e.g., Unaudited routes/components outside requested scope: <list> or None.>`

---

## 4. Next-Step Approval Prompt (Read-Only Gate)

> No application or UI code was modified during this audit. Confirm how you want to proceed:

- **Option A (Recommended for `FAIL`):** Fix all `Critical` and `Major` findings (`<IDs>`), then re-audit.
- **Option B:** Fix all findings including `Minor` (`<IDs>`).
- **Option C:** Fix only selected IDs (`<specify IDs>`) and leave the rest as-is.
- **Option D:** Accept current state and update `DESIGN.md` / `MOTION.md` if any deviation was intentional.
