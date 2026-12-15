# MOTION.md — Motion, Choreography & 3D Specification

> **Contract Status:** Draft (Awaiting User Approval)
> **Scope:** `<Micro-Interactions | Scroll Choreography | Canvas / WebGL / 3D>`
> **`DESIGN.md` Reference:** `<Linked: ./DESIGN.md | Standalone — visual assumptions noted below>`
> **Motion References Analyzed:** `<recording / live URL / sequential frames / behavioral brief>`
> **Notation:** Values marked `[inferred]` were estimated without direct measurement and should be confirmed before implementation.

---

## 1. Motion Thesis & `DESIGN.md` Alignment

- **Motion Personality:** `<Functional / Crisp | Measured / Tactile | Editorial / Fluid>`
- **Core Motion Thesis:** `<2–3 crisp sentences defining how motion supports hierarchy, spatial continuity, and user comprehension>`
- **Alignment with `DESIGN.md`:**
  - *Visual Thesis & Density Tier:* `<how pacing and physics match DESIGN.md>`
  - *Discard & Anti-Slop Carryover:* `<motion habits explicitly banned to protect DESIGN.md guardrails>`
  - *Standalone Visual Assumptions (only if `DESIGN.md` is absent):* `<polarity, density, surface feel>`

---

## 2. Motion Tokens

> Stack-agnostic timing and curve contracts. Map these tokens to your chosen animation library or CSS variables without altering their timing intent.

### 2.1 Duration Scale

| Token | Duration | Usage |
| --- | --- | --- |
| `duration-instant` | `<e.g., 100ms>` `[inferred?]` | Hover/press feedback, toggle ticks, micro-state swaps |
| `duration-fast` | `<e.g., 180ms>` `[inferred?]` | Tooltips, dropdowns, tab indicators, inline alerts |
| `duration-base` | `<e.g., 280ms>` `[inferred?]` | Modals, drawers, panels, view transitions |
| `duration-slow` | `<e.g., 500ms>` `[inferred?]` | Flagship editorial reveals or camera transitions (use sparingly) |

### 2.2 Easing Curves

| Token | Curve / Physics Intent | Usage |
| --- | --- | --- |
| `ease-out` | `<e.g., cubic-bezier(0.16, 1, 0.3, 1)>` `[inferred?]` | Entrances and user-triggered responses |
| `ease-in` | `<e.g., cubic-bezier(0.7, 0, 0.84, 0)>` `[inferred?]` | Exits (`20–30%` faster than entrance) |
| `ease-in-out` | `<e.g., cubic-bezier(0.65, 0, 0.35, 1)>` `[inferred?]` | Persistent spatial moves within viewport |
| `ease-linear` | `linear` | Direct 1:1 scroll-scrubbed progress or shader uniforms only |

### 2.3 Stagger & Distance Caps
- **Stagger Step:** `<e.g., 40ms per item, total sequence capped at <= 280ms>`
- **Translation Cap:** `<e.g., <= 16px entrance offset; no cross-viewport fly-ins>`

---

## 3. Micro-Interactions & State Transitions

> **Override Notice:** This section extends and overrides the minimal transition baseline in Section 5 of `DESIGN.md`. Static visual states (`hover`, `focus-visible`, `active`, `disabled`, `error`) remain governed by `DESIGN.md` Section 3.2.

| Element / Trigger | Animated Properties (GPU-Only) | Duration & Curve | Behavioral Rule |
| --- | --- | --- | --- |
| **Buttons / Controls** | `opacity`, `transform` (or color/border from `DESIGN.md`) | `duration-instant` + `ease-out` | Interruptible mid-flight; zero layout shift |
| **Menus / Popovers** | `opacity`, `transform` (`translateY` / subtle `scale`) | `duration-fast` + `ease-out` (enter) / `ease-in` (exit) | Anchor transform-origin to trigger |
| **Modals / Drawers** | `opacity` (backdrop), `transform` (surface) | `duration-base` + `ease-out` | Trap focus while open; fast dismiss |
| **Tabs / Active Indicator** | `transform` (`translateX` / `scaleX`) | `duration-fast` + `ease-in-out` | Never animate `left` or `width` |
| **List / Card Entrances** | `opacity`, `transform` (`<= 16px`) | `duration-base` + `ease-out` | Respect stagger cap; never block interaction |

---

## 4. Scroll & Timeline Choreography

> *(If no scroll choreography is required, replace this section with: **Not Applicable — No scroll-linked choreography in scope.**)*

| Section / Sequence | Trigger Mode | Progress Range / Threshold | Choreographed Behavior | Mobile (`< 768px`) Behavior |
| --- | --- | --- | --- | --- |
| `<e.g., Hero Intro>` | `<One-shot on load>` | `<Immediate>` | `<Headline + CTA settle within <= 350ms>` | `<Same, reduced offset>` |
| `<e.g., Feature Story>` | `<One-shot intersection>` | `<20% visible, once>` | `<Staggered opacity + 12px Y reveal>` | `<Single-column one-shot reveal>` |
| `<e.g., Product Showcase>` | `<Scrubbed / Pinned>` | `<0%–100% section scroll>` | `<0%: overview -> 50%: detail -> 100%: release>` | `<Unpinned vertical stack; no scroll trap>` |

- **Scroll-Jacking Rule:** Native scroll physics must remain intact; never hijack wheel inertia on reading content.

---

## 5. Canvas / WebGL / 3D Scene & Camera Specification

> *(If the project has no 3D/Canvas surface, replace this section with: **Not Applicable — 2D UI Only.**)*

- **Scene Purpose & Role:** `<functional or narrative justification for 3D/Canvas>`
- **Camera Model:** `<Scroll-Driven Rail | Preset Viewpoints | Bounded Orbit (scroll-wheel zoom disabled)>`
  - *Bounds & Safe Zones:* `<angle/zoom limits and foreground typography safe zones>`
- **Lighting & Material Alignment:** `<how canvas polarity, lighting contrast, and material finish match DESIGN.md>`
- **Asset & Performance Budgets:**
  - *DPR Clamp:* `<e.g., <= 2 desktop, <= 1.5 mobile>` `[inferred?]`
  - *Draw Calls:* `<e.g., <= 60 desktop, <= 30 mobile>` `[inferred?]`
  - *Initial Payload:* `<e.g., <= 3 MB compressed geometry/textures + instant poster>` `[inferred?]`
  - *Offscreen / Hidden Tab:* Pause render loop via `IntersectionObserver` and `visibilitychange`.
- **Fallback Strategy (Mobile / Low-Power / No-WebGL):** `<static raster poster or 2D layout equivalent>`

---

## 6. Performance, Cleanup, `prefers-reduced-motion` & Companion Skill Routing

### 6.1 Property Allowlist & Prohibitions
- **Allowed:** `transform`, `opacity`, `clip-path`, and GPU shader uniforms (plus non-layout color/border state transitions defined in `DESIGN.md`).
- **Prohibited:** Animating layout-triggering properties (`top`, `left`, `right`, `bottom`, `width`, `height`, `margin`, `padding`, `font-size`) or unbounded `will-change` declarations.

### 6.2 Lifecycle & Memory Cleanup
- Cancel all `requestAnimationFrame` loops, timers, and running timelines on unmount/route change.
- Disconnect all `IntersectionObserver`, `ResizeObserver`, and window scroll/pointer listeners.
- *(If 3D/Canvas is active)* Dispose all geometries, materials, textures, render targets, and shader programs cleanly.

### 6.3 `prefers-reduced-motion` Degradation
- **Micro-Interactions:** Replace spatial translations/scales with instant or minimal (`<= 100ms`) opacity/color state swaps.
- **Scroll Choreography:** Disable scrubbed timelines, pinning, and parallax; render sections immediately visible in their resting state.
- **3D / Canvas (if active):** Freeze camera/scene on a curated static keyframe or render the static 2D poster fallback.

### 6.4 Companion Skill Routing (Optional Implementation Handoff)
- **Timeline / Scroll Implementation:** `<e.g., gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-performance — or native CSS/WAAPI>`
- **3D / WebGL Implementation:** `<e.g., threejs-fundamentals, threejs-lighting, threejs-materials, threejs-interaction, threejs-performance, threejs-react-three-fiber — or Not Applicable>`
