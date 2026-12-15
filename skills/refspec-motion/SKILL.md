---
name: refspec-motion
description: Define a stack-agnostic MOTION.md contract for motion choreography, micro-interactions, scroll timelines, and 3D/WebGL scenes aligned with DESIGN.md before writing animation code.
---

# refspec-motion

Translate motion references (recordings, live URLs, sequential screenshots, or behavioral briefs) and `DESIGN.md` into a binding, stack-agnostic `MOTION.md` contract before implementation begins.

## When to Use

- Projects featuring deliberate micro-interactions, page/view transitions, scroll choreography, or Canvas/WebGL/3D scenes.
- When `DESIGN.md` Section 5 recommends `refspec-motion`, or when the user explicitly requests motion/3D specification.
- Skip this skill for static or utility-only UIs where the 1–2 line transition baseline in `DESIGN.md` is sufficient.

## Hard Rules

1. **`DESIGN.md` Alignment & Override:** If `DESIGN.md` exists, read it first before designing any motion.
   - Align motion character with its Visual Thesis, Density Tier, Discard List, and Anti-Slop Guardrails.
   - `MOTION.md` extends and overrides the minimal transition baseline in `DESIGN.md` Section 5—never duplicate static color, typography, or grid token definitions.
   - If `DESIGN.md` is absent, run standalone and explicitly document baseline visual assumptions.
2. **Observational Honesty:** Document only what is observed across supplied motion references (video/recording, live URL, sequential screenshots, or behavioral brief).
   - If a live URL or video cannot be inspected, state the limitation clearly and ask for frame sequences or a behavioral brief.
   - Never fabricate unseen durations, easing curves, or scroll triggers; tag every estimated value with `[inferred]`.
3. **Stack-Agnostic Contract:** Specify durations (`ms`), easing (`cubic-bezier(...)` or neutral spring intent), scroll milestones (`0%–100%` progress), and 3D camera/scene rules in library-neutral terms. Never lock `MOTION.md` to GSAP, Framer Motion, CSS-specific, Three.js, or React Three Fiber syntax. Implementation skills (e.g., `gsap-*`, `threejs-*`) may only appear in Section 6 (*Companion Skill Routing*).
4. **Performance & Accessibility Guardrails:**
   - Restrict motion to GPU-composited properties (`transform`, `opacity`, `clip-path`, shader uniforms) and prohibit layout-thrashing properties (`top`, `left`, `width`, `height`, `margin`, `padding`).
   - Mandate full lifecycle cleanup (listeners, observers, RAF loops, GPU/WebGL resources) and explicit `prefers-reduced-motion` degradation.
5. **Mandatory Hard Stop:** Never write, scaffold, or modify animation, 3D, or UI code in the same turn as `MOTION.md`. Save `MOTION.md`, present a concise summary, and stop to wait for explicit user approval.
6. **Language Discipline:** Write `MOTION.md` in concise, technical English (unless the user requests another document language). Always write your chat summary and follow-up questions in the **same language the user used**.

## Supporting Files

Read these files on demand during execution—do not skip them when authoring `MOTION.md`:

- Motion personality, timing hierarchy, and scroll discipline: `references/motion-choreography.md`
- Canvas, WebGL/WebGPU, camera, asset budgets, and GPU cleanup: `references/webgl-3d-guardrails.md`
- Output contract skeleton: `templates/MOTION.template.md`

## Workflow

### Step 1: Intake & `DESIGN.md` Alignment
- Check the project root for `DESIGN.md`. If found, extract its Visual Thesis, Density Tier, surface/polarity character, Discard items, and Anti-Slop Guardrails. If absent, note standalone mode and document baseline visual assumptions.
- Inventory all supplied motion/3D references (recordings, live URLs, sequential screenshots, or behavioral requirements). Verify access honestly; never guess unseen motion details.
- Determine scope: 2D micro-interactions only, scroll choreography, and/or Canvas/WebGL/3D scenes.

### Step 2: Motion & Choreography Design
- Read `references/motion-choreography.md`.
- Select a motion personality that matches the product's visual thesis and density tier.
- Define neutral motion tokens (duration tiers, easing curves, stagger caps, travel distance caps) and micro-interaction rules that override `DESIGN.md` Section 5.
- If scroll choreography is in scope, specify trigger milestones, scrub/pin discipline, and mobile simplification; otherwise mark Section 4 `Not Applicable`.

### Step 3: 3D / Canvas / WebGL Guardrails (Conditional)
- If Canvas, WebGL, WebGPU, or 3D scenes are in scope, read `references/webgl-3d-guardrails.md` and define camera constraints, lighting/material alignment with `DESIGN.md` polarity, asset/draw-call budgets, and mobile/low-power fallbacks.
- If the project is 2D UI only, explicitly mark Section 5 `Not Applicable — 2D UI Only`.

### Step 4: Performance, Cleanup, A11y & Routing
- Lock allowed GPU-friendly properties and prohibited layout-thrashing properties.
- Specify teardown/cleanup requirements for all active loops, observers, listeners, and GPU resources.
- Define concrete `prefers-reduced-motion` behavior (e.g., instant opacity swaps, disabled parallax/scrubbing, static 3D hero frame).
- Recommend appropriate companion implementation skills in Section 6 without embedding their code syntax elsewhere.

### Step 5: Draft & Save `MOTION.md`
- Read `templates/MOTION.template.md` and populate all 6 sections completely.
- Tag every estimated timing, curve, trigger, or budget value with `[inferred]`.
- Save as `MOTION.md` at the project root (or the user-specified path).

### Step 6: Summarize & Hard Stop
- Respond in the user's language with a concise summary covering:
  1. Motion personality and how it aligns with `DESIGN.md` (or standalone assumptions).
  2. Core motion tokens, key choreography/3D scope, and `prefers-reduced-motion` strategy.
  3. Any `[inferred]` values requiring confirmation and recommended companion implementation skills.
- Ask for explicit approval of `MOTION.md` before any code is written, then **stop immediately**.

## Downstream Contract

`MOTION.md` is consumed by `refspec-audit` (Dimension 5: Motion & A11y Compliance) and by companion coding/animation/3D skills. Keep property allowlists, cleanup rules, reduced-motion fallbacks, and 3D budgets concrete and verifiable.

## Pre-Stop Checklist

- [ ] `MOTION.md` completes all 6 sections from `templates/MOTION.template.md`.
- [ ] Static visual tokens from `DESIGN.md` are not duplicated; Section 5 baseline override is explicit.
- [ ] Zero library-specific syntax appears outside Section 6 (*Companion Skill Routing*).
- [ ] GPU-composited allowlist, cleanup rules, and `prefers-reduced-motion` fallback are explicit.
- [ ] Every estimated timing, curve, or budget is tagged `[inferred]`.
- [ ] No animation, 3D, or UI code was written or edited in this turn.
