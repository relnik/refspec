# Drift Severity & Ship Gate Rubric

Use this rubric during Steps 2–3 of `refspec-audit` to classify findings objectively, distinguish real contract drift from harmless technical adaptation, and assign a consistent Ship Gate Verdict.

---

## 1. Severity Definitions & Examples

### `Critical` — Ship Blocker
Direct breach of core contract guardrails, accessibility baselines, Discard prohibitions, or GPU/runtime safety.

- **Token Fidelity:** Foreground/background text contrast drops below WCAG AA (`< 4.5:1` normal text, `< 3:1` large text/essential UI); `focus-visible` outlines removed without replacement; wrong polarity (e.g., dark-mode component hardcoded inside a light-mode `bg-canvas`).
- **Layout & Spacing Rhythm:** Broken mobile layout (`< 768px`) causing horizontal overflow, clipped primary actions, or unreadable overlap; mobile tap targets `< 44x44px` on core controls.
- **Discard-List Leakage:** Explicit banned element from `DESIGN.md` Section 2 (**Discard**) implemented in the UI (e.g., prohibited brand illustration, floating promo widget, or banned glassmorphic card).
- **Anti-Slop Regression:** Direct violation of a **Never / Instead** rule in `DESIGN.md` Section 6 (e.g., unrequested purple gradient or radial glow blobs added despite explicit prohibition).
- **Motion & A11y Compliance:** Animating layout-thrashing properties (`width`, `height`, `top`, `left`, `margin`, `padding`); missing `prefers-reduced-motion` handling when motion/scroll/3D is active; missing teardown/cleanup of RAF loops, observers, or WebGL geometries/textures; scroll-wheel trap on an embedded 3D canvas.

### `Major` — Significant Contract Drift
Noticeable deviation from locked design or motion contracts that weakens visual fidelity or consistency, even if the UI remains usable.

- **Token Fidelity:** Hardcoded raw hex values replacing semantic tokens (`bg-surface`, `accent-primary`, `status-error`, etc.); missing `disabled` or `error` visual states; primary font substituted with an unrelated default (e.g., generic system sans when an editorial serif + fallback was locked).
- **Layout & Spacing Rhythm:** Wrong density tier (e.g., sparse marketing spacing applied to a `Compact / Operational` workspace); multiple competing solid primary CTAs in one viewport; container max-width or column split materially off contract.
- **Discard-List Leakage:** Partial leakage of a discarded pattern (e.g., retaining noisy secondary chrome or redundant card borders marked Discard).
- **Anti-Slop Regression:** Unmotivated card-in-card nesting, badge/pill proliferation, or flat typographic hierarchy not explicitly named in Section 6 but clearly regressing toward generic AI UI.
- **Motion & A11y Compliance:** Wrong motion personality (e.g., bouncy overshooting spring in a `Functional / Crisp` UI); entrance delays blocking above-the-fold readability (`> 400ms`); desktop pinned timeline left active on mobile (`< 768px`); missing 3D DPR clamp or offscreen render-loop pause.

### `Minor` — Polish & Micro-Drift
Small, localized deviations that do not break hierarchy, usability, or core guardrails.

- **Token Fidelity:** Slight off-scale padding or border-radius step (e.g., `6px` instead of `4px` on a secondary chip); missing `tabular-nums` on a single numeric badge.
- **Layout & Spacing Rhythm:** Minor vertical cadence variance between sibling sections that preserves overall hierarchy.
- **Discard-List Leakage:** *Rarely Minor*—most Discard leakage is `Major` or `Critical`.
- **Anti-Slop Regression:** Isolated decorative micro-copy or redundant icon label on a non-primary element.
- **Motion & A11y Compliance:** Exit transition slightly slower than entrance instead of `20–30%` faster; stagger step `70ms` instead of `40–60ms` while still within total cap.

---

## 2. Ship Gate Verdict Rules

Compute the verdict strictly from finding counts—never soften a `FAIL` verdict subjectively:

| Verdict | Objective Threshold | Meaning |
| --- | --- | --- |
| **`PASS`** | `0 Critical`, `0 Major`, `0 Minor` | Implementation matches `DESIGN.md` (and `MOTION.md` if present) within verified scope. |
| **`PASS WITH MINOR DRIFT`** | `0 Critical`, `0 Major`, `>= 1 Minor` | Safe to ship; minor polish items logged for optional follow-up. |
| **`FAIL — FIX REQUIRED`** | `>= 1 Critical` **OR** `>= 1 Major` | Do not ship; remediate all `Critical` and `Major` findings and re-audit. |

If the audit was **code-only** (no rendered screenshots or browser inspection), note in the header that `PASS` / `PASS WITH MINOR DRIFT` applies strictly to `[code-verified]` checks.

---

## 3. True Drift vs. Acceptable Technical Adaptation

Avoid false positives. Do **not** flag an implementation choice as drift when it preserves the contract's visual and behavioral intent:

- **Acceptable Adaptation (Do Not Flag):**
  - Mapping semantic tokens (`bg-surface`, `duration-fast`) to CSS custom properties, utility theme configs, or JS theme objects—as long as resolved values match the contract.
  - Using `rem` equivalents of `px` token values (e.g., `1rem` for `16px` at standard `16px` root) or fluid `clamp()` that stays within contracted desktop/mobile bounds.
  - Adding semantic HTML wrappers, ARIA attributes, or focus-trap utilities required by the target stack without altering visual geometry.
  - Minor `1–2px` subpixel rounding differences across browsers or font-rendering engines.
- **True Drift (Always Flag):**
  - Bypassing semantic tokens with arbitrary hardcoded values that diverge from the palette or spacing scale.
  - Silently omitting required visual states (`focus-visible`, `disabled`, `error`), mobile adaptations, `prefers-reduced-motion`, or cleanup logic.
  - Introducing uncontracted visual flourishes (gradients, glows, nested cards, bouncy springs) or leaking any item from the **Discard** list.
