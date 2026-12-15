---
name: refspec-ui
description: Dissect UI screenshots, live URLs, or multi-reference sets into a binding, stack-agnostic DESIGN.md specification contract before writing any UI code.
---

# refspec-ui

Analyze visual references (screenshots, live URLs, or both) and synthesize a binding, stack-agnostic `DESIGN.md` contract before implementation begins.

## When to Use

- Starting a new UI, page, or design system from one or more visual references.
- Realigning an existing multi-page UI that has drifted from its intended aesthetic.
- Locking visual tokens, layout anatomy, and prohibitions before handing off to any coding agent or stack.

## Hard Rules

1. **Extract DNA, Do Not Clone (Default Mode):** Extract proportions, spacing rhythm, typographic hierarchy, semantic color roles, and surface character. Never copy reference layouts, branding, assets, or copy 1:1.
   - *Escape Hatch:* Switch to strict layout matching **only** when the user explicitly brings their own design or Figma and requests strict fidelity. Declare the active mode at the top of `DESIGN.md`.
2. **Observational Honesty:** Document only what is actually observed.
   - If a live URL is inaccessible, blocked, or renders blank, fall back to provided screenshots or ask the user for screenshots before proceeding.
   - Never fabricate unverified measurements, hex values, font families, or breakpoints. Tag every estimated value with `[inferred]`.
3. **Multi-Reference Dominance:** When given 2+ references, assign explicit ownership before extracting tokens—one primary owner for **layout & density**, and one primary owner for **color & mood**. Resolve every conflict explicitly; never blend clashing systems.
4. **Stack-Agnostic Contract:** Express all tokens, layout rules, and component anatomy in framework-neutral terms (semantic roles, relative ratios, px/rem/ch scales, behavioral rules). Never lock rules to a specific CSS framework, UI library, or JS runtime.
5. **Boundary with `refspec-motion`:** Lock static visual states (`hover`, `focus-visible`, `active`, `disabled`, `error`) plus a minimal 1–2 line transition baseline in `DESIGN.md`. Defer choreography, easing curves, scroll timelines, and 3D/WebGL rules to `MOTION.md` via `refspec-motion`, which extends and overrides the baseline when present.
6. **Mandatory Hard Stop:** Never write, scaffold, or modify UI or application code in the same turn as `DESIGN.md`. Save `DESIGN.md`, present a brief summary, and stop to wait for explicit user approval.
7. **Language Discipline:** Write `DESIGN.md` in concise, technical English (unless the user requests another document language). Always write your chat summary and questions in the **same language the user used**.

## Supporting Files

Read these files on demand during execution—never skip them when authoring `DESIGN.md`:

- Visual dissection & multi-reference synthesis rubric: `references/visual-analysis-rubric.md`
- Generic AI UI detection & prohibition catalog: `references/anti-slop-checklist.md`
- Output contract skeleton: `templates/DESIGN.template.md`

## Workflow

### Step 1: Intake & Reference Verification
- Identify the target product, audience, and core views.
- Inventory all supplied references (screenshots, live URLs, or both).
- If live URLs are provided, verify whether they can be inspected. If access fails, state it clearly and fall back to screenshots—or pause and ask the user for screenshots if none are available.
- Confirm active mode: `Extract DNA, Do Not Clone` by default, unless the own-design escape hatch explicitly applies.

### Step 2: Dominance Assignment (Multi-Reference Only)
- For 2+ references, establish a dominance map before dissecting tokens:
  - **Layout & Density Owner:** Governs grid geometry, container width, whitespace ratio, and information density.
  - **Color & Mood Owner:** Governs palette polarity, surface contrast, and typographic voice.
  - **Scoped Secondary Traits (Optional):** Narrow elements borrowed from additional references (e.g., navigation geometry or table structure).
- Apply the conflict-resolution protocol in `references/visual-analysis-rubric.md`.

### Step 3: Visual DNA Dissection
- Read `references/visual-analysis-rubric.md` and analyze the reference(s) across all 6 dimensions: layout proportions, typography scale, visual hierarchy, semantic color roles & contrast, surface/elevation character, and information density.
- Partition observed traits into **Keep / Adapt** vs. **Discard** (reference branding, clutter, or mismatched elements that must not enter the build).
- Tag every estimated or unmeasurable value with `[inferred]`.

### Step 4: Anti-Slop Screening
- Read `references/anti-slop-checklist.md`.
- Select the 3–5 highest-risk generic AI UI failure modes for this product and visual direction.
- Phrase each guardrail as a concrete, testable prohibition (never vague advice like "keep it clean").

### Step 5: Draft & Save `DESIGN.md`
- Read `templates/DESIGN.template.md` and fill all 6 sections completely.
- Verify Section 3 locks all required visual states (`hover`, `focus-visible`, `active`, `disabled`, `error`) and open-source font fallbacks.
- Verify Section 4 defines both desktop and mobile responsive behavior.
- Verify Section 5 states the minimal 1–2 line baseline transition rule and recommends `refspec-motion` only if motion, scroll choreography, or 3D/WebGL is in scope.
- Save the document as `DESIGN.md` in the project root (or the user-specified path).

### Step 6: Summarize & Hard Stop
- Respond in the user's language with a concise summary covering:
  1. Active mode and reference dominance (if multi-reference).
  2. Core visual thesis, key tokens, and top Discard items.
  3. Any `[inferred]` assumptions requiring user confirmation.
  4. Whether to invoke `refspec-motion` next before implementation.
- Ask for explicit approval of `DESIGN.md` before any code is written, then **stop immediately**.

## Downstream Contract

`DESIGN.md` is consumed directly by `refspec-motion` (for motion alignment) and `refspec-audit` (for post-build verification). Keep token names semantic, Discard items explicit, and Anti-Slop guardrails testable so downstream audits remain objective.

## Pre-Stop Checklist

- [ ] `DESIGN.md` completes all 6 sections from `templates/DESIGN.template.md`.
- [ ] Zero framework-specific classes, imports, or syntax appear in tokens or rules.
- [ ] Every unverified measurement, font, or color value is tagged `[inferred]`.
- [ ] Discard list and Anti-Slop guardrails are concrete and auditable.
- [ ] No UI or application code was written or edited in this turn.
