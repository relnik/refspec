# MOTION.md — Motion, Choreography & 3D Specification

> **Contract Status:** Approved (Baseline v1.0 — Meridian Pulse)
> **Scope:** `Micro-Interactions` (2D Operational UI)
> **`DESIGN.md` Reference:** `Linked: ./DESIGN.md`
> **Motion References Analyzed:** Behavioral brief for Meridian Pulse operational workspace (fast keyboard/pointer workflows, non-blocking inspection drawer)
> **Notation:** Values marked `[inferred]` were derived from operational UX pacing standards rather than a recorded reference video.

---

## 1. Motion Thesis & `DESIGN.md` Alignment

- **Motion Personality:** `Functional / Crisp`
- **Core Motion Thesis:** Motion in Meridian Pulse confirms state changes and preserves spatial orientation during rapid triage without ever slowing down power users. Every transition settles cleanly with zero overshoot, prioritizes GPU-composited transforms, and yields immediately to new input.
- **Alignment with `DESIGN.md`:**
  - *Visual Thesis & Density Tier:* Matches `Compact / Operational` density with tight `90–240ms` durations and `<= 10px` travel distances so dense tables and KPI strips stay anchored.
  - *Discard & Anti-Slop Carryover:* Prohibits ambient pulsing status dots, floating hover lifts on table rows, bouncy springs on filter popovers, and delayed above-the-fold KPI reveals.

---

## 2. Motion Tokens

> Stack-agnostic timing and curve contracts. Map these tokens to CSS custom properties or animation primitives without altering timing intent.

### 2.1 Duration Scale

| Token | Duration | Usage |
| --- | --- | --- |
| `duration-instant` | `90ms` `[inferred]` | Button hover/press states, table row hover tint, checkbox/filter toggles |
| `duration-fast` | `160ms` `[inferred]` | Filter popovers, date-range dropdown, chart hover tooltip, tab indicator glide |
| `duration-base` | `240ms` `[inferred]` | `420px` right-hand detail drawer open/close, mobile navigation drawer, inline alert toast |
| `duration-slow` | `320ms` `[inferred]` | Full-width mobile detail sheet transition (maximum ceiling for this workspace) |

### 2.2 Easing Curves

| Token | Curve / Physics Intent | Usage |
| --- | --- | --- |
| `ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` `[inferred]` | Popover, drawer, and toast entrances; critically damped with zero overshoot |
| `ease-in` | `cubic-bezier(0.7, 0, 0.84, 0)` `[inferred]` | Popover, drawer, and toast exits (`~25%` faster than entrance, e.g., `180ms` for drawers) |
| `ease-in-out` | `cubic-bezier(0.65, 0, 0.35, 1)` `[inferred]` | Active metric tab indicator sliding across persistent tab bar |
| `ease-linear` | `linear` | Loading bar indeterminate sweep only; never for discrete UI transitions |

### 2.3 Stagger & Distance Caps
- **Stagger Step:** `35ms` per sibling item only when switching major filter views; total sequence capped at `<= 140ms` (no stagger on initial page load).
- **Translation Cap:** `<= 10px` for popovers and toasts; exact panel width via `transform: translateX(100%)` -> `translateX(0)` for slide-over drawers.

---

## 3. Micro-Interactions & State Transitions

> **Override Notice:** This section extends and overrides the minimal `120ms ease-out` transition baseline in Section 5 of `DESIGN.md`. Static visual states (`hover`, `focus-visible`, `active`, `disabled`, `error`) remain governed by `DESIGN.md` Section 3.2.

| Element / Trigger | Animated Properties (GPU-Only) | Duration & Curve | Behavioral Rule |
| --- | --- | --- | --- |
| **Toolbar Buttons & Filter Chips** | `opacity`, `background-color`, `border-color` | `duration-instant` (`90ms`) + `ease-out` | Instant reversible feedback; zero `transform: translateY` bounce on hover. |
| **Filter & Date-Range Popovers** | `opacity`, `transform` (`translateY(-6px)` -> `0`, `scale(0.98)` -> `1`) | `duration-fast` (`160ms`) + `ease-out` (enter) / `120ms` `ease-in` (exit) | Anchor `transform-origin` to triggering button; interruptible mid-flight. |
| **Metric View Tabs (`Revenue` / `Latency`)** | `transform` (`translateX`, `scaleX`) on active underline | `duration-fast` (`160ms`) + `ease-in-out` | Never animate `left` or `width`; snap immediately if user clicks rapidly. |
| **Chart Hover Tooltip** | `opacity`, `transform` (`translate3d`) | `duration-fast` (`160ms`) + `ease-out` | Follow cursor smoothly with `pointer-events: none`; hide within `100ms` on leave. |
| **`420px` Detail Drawer & Mobile Sheet** | `opacity` (scrim), `transform` (`translateX(100%)` -> `0`) | `duration-base` (`240ms`) + `ease-out` (enter) / `180ms` `ease-in` (exit) | Never animate `width`, `right`, or `margin-right`; trap focus while open and restore focus to clicked row on close. |
| **Alert / Sync Toast** | `opacity`, `transform` (`translateY(8px)` -> `0`) | `duration-base` (`240ms`) + `ease-out` | Dismiss cleanly on click or timeout without shifting underlying table rows. |

---

## 4. Scroll & Timeline Choreography

**Not Applicable — Operational workspace uses standard native scrolling without scroll-linked choreography, parallax, or pinned timelines.**

---

## 5. Canvas / WebGL / 3D Scene & Camera Specification

**Not Applicable — 2D UI Only.**

---

## 6. Performance, Cleanup, `prefers-reduced-motion` & Companion Skill Routing

### 6.1 Property Allowlist & Prohibitions
- **Allowed:** `transform`, `opacity`, `clip-path`, plus non-layout `color`, `background-color`, and `border-color` state transitions defined in `DESIGN.md`.
- **Prohibited:** Animating layout-triggering properties (`top`, `left`, `right`, `bottom`, `width`, `height`, `margin`, `padding`, `font-size`) or leaving permanent `will-change` hints on resting table rows.

### 6.2 Lifecycle & Memory Cleanup
- Disconnect all `ResizeObserver` instances (chart container resizing) and remove window/document `keydown` (`Escape` drawer close) and pointer listeners on component unmount or route change.
- Cancel any active `requestAnimationFrame` chart hover throttling handles and toast auto-dismiss timers on unmount.

### 6.3 `prefers-reduced-motion` Degradation
- **Micro-Interactions:** Disable all `translate` and `scale` motion; keep state feedback as instant or `<= 80ms` opacity/color swaps.
- **Detail Drawer & Popovers:** Open and close immediately with a simple `80ms` opacity fade (no horizontal slide).
- **Metric Tabs & Tooltips:** Update active indicator and tooltip position instantaneously without interpolated gliding.

### 6.4 Companion Skill Routing (Optional Implementation Handoff)
- **Timeline / Scroll Implementation:** `Native CSS Transitions / Web Animations API` (no external timeline library required for this `Functional / Crisp` 2D workspace).
- **3D / WebGL Implementation:** `Not Applicable`.
