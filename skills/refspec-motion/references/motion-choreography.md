# Motion Choreography Reference

Use this rubric during Step 2 of `refspec-motion` to lock a disciplined, stack-agnostic motion system that reinforces `DESIGN.md` rather than distracting from it.

---

## 1. Aligning Motion Personality with `DESIGN.md`

Match motion physics directly to the product's Density Tier and Visual Thesis:

| `DESIGN.md` Density Tier | Motion Personality | Timing & Feel |
| --- | --- | --- |
| **Compact / Operational** | **Functional / Crisp** | Fast, zero-overshoot deceleration (`100–200ms`). Motion confirms state changes without delaying frequent user actions. |
| **Balanced / Product** | **Measured / Tactile** | Confident deceleration (`140–320ms`), subtle spatial continuity between views, restrained entrance offsets (`8–16px`). |
| **Editorial / Spacious** | **Editorial / Fluid** | Deliberate pacing (`250–600ms`), long asymmetric ease-out tails, calm scroll-linked pacing with generous breathing room. |

Never pair elastic/bouncy spring physics with a stark Swiss/operational UI, and never pair harsh instant snaps with an editorial showcase unless explicitly justified.

---

## 2. Duration & Easing Hierarchy

Express all timing in milliseconds (`ms`) and curves as `cubic-bezier(x1, y1, x2, y2)` or neutral physical intent (e.g., "critically damped, zero overshoot"):

- **`instant` (`80–120ms`):** Micro-feedback—hover color/opacity shifts, active press feedback, checkbox/toggle ticks.
- **`fast` (`150–220ms`):** Small UI transitions—dropdowns, tooltips, tab indicators, inline validation messages.
- **`base` (`240–360ms`):** Medium structural transitions—modals, drawers, accordion panels, view-level content swaps.
- **`slow` (`450–700ms`):** Large editorial reveals or hero choreography—use sparingly and never block interaction.

### Core Curve Roles
- **`ease-out` (Enter / Response):** Fast initial response, smooth settle (e.g., `cubic-bezier(0.16, 1, 0.3, 1)`). Default for most UI entrances and user-triggered feedback.
- **`ease-in` (Exit):** Quick acceleration out of view (e.g., `cubic-bezier(0.7, 0, 0.84, 0)`). Exits should be `20–30%` faster than entrances.
- **`ease-in-out` (State / Spatial Move):** Symmetric acceleration for elements moving persistently within the viewport (e.g., `cubic-bezier(0.65, 0, 0.35, 1)`).
- **`linear` (Scrubbed Progress Only):** Reserved strictly for direct 1:1 scroll-linked progress or continuous shader uniforms—never for discrete UI transitions.

### Stagger & Travel Distance Caps
- **Stagger interval:** `30–60ms` per sibling item; cap total stagger sequence duration at `<= 300ms` so trailing items never feel sluggish.
- **Entrance translation:** Keep reveal offsets tight (`8–24px` vertical/horizontal). Never fly elements across half the viewport.

---

## 3. Micro-Interaction Discipline

- **Interruptibility:** Every interactive transition (hover, drawer open, tab switch) must reverse cleanly mid-flight without snapping or queuing stale animations.
- **No Layout Shift:** Animate only `transform`, `opacity`, and `clip-path`. Never animate `width`, `height`, `top`, `left`, `margin`, `padding`, or `border-width`.
- **Feedback Over Decoration:** Hover and press states must confirm affordance within `<= 150ms`. Avoid continuous idle pulsing or floating loops on resting buttons and cards.
- **Override Clarity:** Explicitly document how Section 3 of `MOTION.md` replaces the minimal transition baseline from Section 5 of `DESIGN.md`.

---

## 4. Scroll Choreography Discipline

Choose the lightest scroll pattern that serves the narrative:

1. **One-Shot Intersection Reveal (Default):** Trigger once when an element crosses a clear viewport threshold (e.g., `15%–20%` visible). Do not re-hide content when scrolling back up unless explicitly required for an interactive story.
2. **Scrubbed Progress (`0%–100%`):** Tie continuous `transform` / `opacity` / `clip-path` changes directly to scroll progress over a defined section range. Use only when spatial progression clarifies meaning (e.g., product anatomy, chapter transitions).
3. **Pinned Timelines (High-Bar Exception):** Use only for flagship storytelling sections with a clear start (`0%`), beat milestones, and release (`100%`). Never pin long-form reading text, forms, or navigation-heavy workspaces.

### Scroll Guardrails
- **No Gratuitous Scroll-Jacking:** Never override native wheel inertia or hijack browser scrollbar physics on standard content pages.
- **Mobile Simplification (`< 768px`):** Disable complex multi-stage pinning and horizontal scroll traps on touch viewports; degrade to clean vertical flow with lightweight one-shot reveals.

---

## 5. Motion Anti-Patterns ("Motion Slop")

Explicitly prohibit these common regressions in `MOTION.md`:
- **Bouncy Everything:** Overshooting springs on routine utility buttons, tables, or form controls.
- **Delayed Readability:** Blocking above-the-fold headlines or primary CTAs behind `> 400ms` staged entrance delays.
- **Uniform Choreographed Soup:** Animating every paragraph, badge, and divider independently on scroll.
- **Perpetual Idle Distraction:** Ambient floating cards, pulsing glows, or rotating icons competing with user focus.
- **Layout-Thrashing Reveals:** Expanding accordions or cards by animating `height` / `max-height` instead of composited transforms or discrete swaps.
