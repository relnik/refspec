---
name: refspec-audit
description: Audit a built UI against DESIGN.md and optional MOTION.md across 5 contract dimensions, producing a prioritized, read-only AUDIT-REPORT.md before any code edits.
---

# refspec-audit

Inspect implemented UI code (and optional screenshots or live browser renders) against `DESIGN.md` and `MOTION.md`, then produce an objective, prioritized `AUDIT-REPORT.md` without modifying application code.

## When to Use

- After implementing a page, component set, or multi-page feature governed by `DESIGN.md` (and optionally `MOTION.md`).
- Before shipping or merging UI work to catch token drift, Discard-list leakage, anti-slop regressions, or motion/A11y violations.
- When an existing product has drifted visually across iterations and needs a structured remediation list.

## Hard Rules

1. **Contract-First Verification:** Always read `DESIGN.md` as the primary source of truth, and read `MOTION.md` if present in the project.
   - If `DESIGN.md` is missing, state the limitation honestly and ask for its path—or offer a limited baseline check (anti-slop & A11y only) without claiming a full contract audit.
2. **Verification Method Transparency:** Support code-only audits or code + rendered screenshot/browser audits.
   - Tag every finding and scope entry honestly as `[code-verified]` or `[visually-verified]`.
   - Explicitly document unverified areas when no live render or screenshot was inspected (e.g., computed contrast over imagery, actual mobile wrapping, or runtime frame drops).
3. **Five Mandatory Audit Dimensions:** Evaluate every audited scope across all 5 dimensions:
   1. **Token Fidelity:** Color roles (`bg-*`, `text-*`, `border-*`, `accent-*`, `status-success`, `status-warning`, `status-error`, `status-info`), 5 static visual states (`hover`, `focus-visible`, `active`, `disabled`, `error`), typography & open-source fallbacks, and spacing/radius/surface tokens (`DESIGN.md` Section 3).
   2. **Layout & Spacing Rhythm:** Container/grid proportions, density tier, core component anatomy, and desktop (`>= 1024px`) vs. mobile (`< 768px`) responsive behavior (`DESIGN.md` Section 4).
   3. **Discard-List Leakage:** Any reference trait banned in the **Discard** table (`DESIGN.md` Section 2) appearing in the build.
   4. **Anti-Slop Regression:** Violations of the 3–5 **Never / Instead** prohibitions (`DESIGN.md` Section 6) or re-emergent generic AI UI habits.
   5. **Motion & A11y Compliance:** If `MOTION.md` exists, verify motion tokens, GPU-only property allowlist (no layout-thrashing animations), lifecycle & GPU cleanup, scroll/3D camera rules, and `prefers-reduced-motion`. If `MOTION.md` is absent, verify the `DESIGN.md` Section 5 transition baseline plus baseline A11y (`focus-visible`, WCAG AA contrast, mobile tap targets `>= 44x44px`, `prefers-reduced-motion`).
4. **Read-Only Default & Approval Gate:** Never edit, patch, or refactor UI or application code during an audit turn.
   - Save `AUDIT-REPORT.md`, summarize the verdict and prioritized findings, and stop to wait for user approval on which findings to remediate.
5. **Stack-Agnostic Rubric, Concrete Evidence:** Keep audit criteria framework-neutral, never locking rules to a specific CSS or JS stack.
   - Cite exact `file/component` locations, violated contract sections, and concrete fix actions for every finding.
6. **Language Discipline:** Write `AUDIT-REPORT.md` in concise, technical English (unless the user requests another document language).
   - Always write your chat summary and approval prompt in the **same language the user used**.

## Supporting Files

Read these files on demand during execution—do not skip them when producing `AUDIT-REPORT.md`:

- Severity definitions, ship gate verdict rules, and true-drift filter: `references/drift-severity-rubric.md`
- Output report skeleton: `templates/AUDIT-REPORT.template.md`

## Workflow

### Step 1: Load Contracts & Define Audit Scope
- Locate and read `DESIGN.md` (required) and `MOTION.md` (optional). If `DESIGN.md` cannot be found, pause and ask for its location or confirm whether to run a limited baseline-only audit.
- Inventory target files/components and any user-provided screenshots or live browser views. Record the active verification mode (`[code-verified]`, `[visually-verified]`, or both).

### Step 2: Inspect Implementation Across All 5 Dimensions
- Read `references/drift-severity-rubric.md` before classifying any issue.
- Audit the implementation systematically against Dimensions 1–5.
- Filter out acceptable technical adaptations (framework idioms that preserve visual/behavioral intent) so only genuine contract drift is reported.

### Step 3: Classify Severity & Compute Ship Gate Verdict
- Assign each finding an ID (`AUD-01`, `AUD-02`, ...), Severity (`Critical`, `Major`, `Minor`), Dimension, Verification Tag (`[code-verified]` / `[visually-verified]`), exact `file/component` location, violated contract rule, observed evidence, and concrete fix action.
- Determine the overall Ship Gate Verdict (`PASS`, `PASS WITH MINOR DRIFT`, or `FAIL — FIX REQUIRED`) strictly using the thresholds in `references/drift-severity-rubric.md`.

### Step 4: Draft & Save `AUDIT-REPORT.md`
- Read `templates/AUDIT-REPORT.template.md` and populate all sections completely.
- List explicit scope limitations and unverified areas whenever visual/runtime checks were not performed.
- Save as `AUDIT-REPORT.md` at the project root (or the user-specified path).

### Step 5: Summarize & Stop for Approval
- Respond in the user's language with a concise executive summary covering:
  1. Overall Ship Gate Verdict and `Critical` / `Major` / `Minor` counts.
  2. Top prioritized findings with their file locations.
  3. Verification limitations (if code-only).
  4. Clear options asking which findings the user approves for remediation (e.g., all `Critical` + `Major`, all findings, or specific IDs).
- **Stop immediately.** Do not modify application code in this turn.

## Post-Approval Remediation Rule

Only after the user explicitly approves a fix scope in a follow-up turn may you edit code. Limit edits strictly to the approved finding IDs, avoid unrelated refactoring, and offer a targeted re-audit against `DESIGN.md` / `MOTION.md` once fixes are applied.

## Pre-Stop Checklist

- [ ] `AUDIT-REPORT.md` completes all sections from `templates/AUDIT-REPORT.template.md`.
- [ ] All 5 audit dimensions were evaluated against `DESIGN.md` (and `MOTION.md` if present).
- [ ] Every finding has a verification tag (`[code-verified]` or `[visually-verified]`), concrete file location, and exact fix action.
- [ ] Ship Gate Verdict matches the objective thresholds in `references/drift-severity-rubric.md`.
- [ ] Zero application or UI code files were modified in this turn.
