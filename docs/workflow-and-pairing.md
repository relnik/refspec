# Workflow & Ecosystem Pairing Guide

This guide explains how to run `refspec` from initial reference intake to final ship-gate audit, and how to pair it cleanly with other Agent Skills without overlapping responsibilities.

---

## 1. End-to-End Practical Workflow

### Phase 1: Always Start with `refspec-ui`
Run `refspec-ui` before writing layout or styling code:
1. Supply screenshots, live URLs, or a multi-reference set (explicitly noting which reference owns layout/density vs. color/mood).
2. Review the generated `DESIGN.md`—pay special attention to `[inferred]` values, the **Discard** list (Section 2), visual states (Section 3.2), and **Anti-Slop Guardrails** (Section 6).
3. Approve or refine `DESIGN.md` before moving on.

### Phase 2: Decide Whether to Invoke `refspec-motion`
`refspec-motion` is deliberately optional. Check `DESIGN.md` Section 5:
- **Skip `refspec-motion`** for static pages, documentation, or utility apps where the 1–2 line transition baseline in `DESIGN.md` Section 5 is enough.
- **Invoke `refspec-motion`** when your product includes deliberate micro-interactions (drawers, popovers, animated tab indicators), scroll-linked choreography, or Canvas/WebGL/3D scenes.
- When created, `MOTION.md` extends and overrides the minimal baseline in `DESIGN.md` Section 5 while leaving static tokens and visual states governed by `DESIGN.md`.

### Phase 3: Build Using Any Stack or Execution Skill
Once `DESIGN.md` (and optionally `MOTION.md`) is approved, build the UI using your preferred framework (React, Vue, Svelte, vanilla HTML/CSS, Tailwind, CSS Modules, etc.) and any specialist implementation skills. Treat `DESIGN.md` and `MOTION.md` as pinned project context across every page and PR.

### Phase 4: Verify with `refspec-audit`
Run `refspec-audit` after building a view, feature, or multi-page milestone:
- **`[code-verified]` mode (Fast / Headless):** Pass source files/components to audit token usage, missing states (`focus-visible`, `disabled`, `error`), Discard-list leakage, layout-thrashing animations, cleanup hooks, and `prefers-reduced-motion`. The report explicitly flags visual checks that could not be verified without rendering.
- **`[code-verified]` + `[visually-verified]` mode (Thorough / Pre-Ship):** Supply desktop (`>= 1024px`) and mobile (`< 768px`) screenshots or inspect the live page in a browser alongside source code. This unlocks visual verification of contrast, spacing cadence, pill clutter, and responsive wrapping.
- Review `AUDIT-REPORT.md` and explicitly approve which finding IDs (`AUD-01`, `AUD-02`, ...) the agent may fix. After remediation, run a targeted re-audit to confirm `PASS` or `PASS WITH MINOR DRIFT`.

---

## 2. Pairing `refspec` with Other Skills

`refspec` is a **contract & audit layer**, not a coding or library tutorial. It pairs cleanly with specialist skills across the Agent Skills ecosystem:

| Ecosystem Category | Example Companion Skills | Role of Companion Skill | Role of `refspec` |
| --- | --- | --- | --- |
| **UI Craft & Critique** | `impeccable` | Visual polish, UX copy refinement, component craftsmanship, and interactive critique during build. | Locks project-specific tokens, Discard prohibitions, and anti-slop guardrails upfront (`DESIGN.md`) and audits contract drift afterward (`AUDIT-REPORT.md`). |
| **Scroll & Timeline Animation** | `greensock/gsap-skills` (`gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-performance`) | Idiomatic GSAP syntax, timeline nesting, ScrollTrigger pinning, and `gsap.matchMedia()` execution. | Locks library-neutral motion personality, duration/easing budgets, scroll milestones, and `prefers-reduced-motion` rules (`MOTION.md`) before coding. |
| **3D & WebGL / WebGPU** | `threejs-skills` (`threejs-fundamentals`, `threejs-lighting`, `threejs-materials`, `threejs-performance`, `threejs-react-three-fiber`) | Scene graph architecture, PBR materials, asset compression loaders, and R3F patterns. | Locks camera bounds, polarity/lighting alignment with `DESIGN.md`, draw-call/DPR/payload ceilings, mobile fallbacks, and GPU disposal rules (`MOTION.md`). |
| **Accessibility & Browser Testing** | `web-design-guidelines`, `webapp-testing`, Chrome DevTools / Playwright skills | Deep DOM/ARIA audits, live browser automation, screenshot capture, and automated E2E checks. | Supplies the project-specific visual/motion contract to verify against and captures live evidence for `[visually-verified]` findings in `refspec-audit`. |
| **Native CSS / Any Framework** | No external skill required | Standard CSS custom properties, WAAPI, or your existing component library. | Works out of the box—every token and rule in `DESIGN.md` and `MOTION.md` maps directly to native CSS/JS. |

---

## 3. Priority Resolution Rule

When `refspec` is paired with any coding, UI, animation, or 3D skill, apply one clear precedence rule:

1. **Project Contracts Win on Product Decisions:** `DESIGN.md` and `MOTION.md` are the authoritative source of truth for palette, typography, density, Discard prohibitions, anti-slop guardrails, timing budgets, and camera/fallback rules.
2. **Execution Skills Win on Technical Implementation:** Companion coding/animation/3D skills govern idiomatic library APIs, framework architecture, accessibility markup, and low-level performance patterns—so long as they do not violate `DESIGN.md` or `MOTION.md`.
3. **Intentional Changes Update the Contract First:** If a technical constraint or design improvement requires deviating from `DESIGN.md` or `MOTION.md`, update the contract explicitly with user approval rather than letting implementation silently drift.
