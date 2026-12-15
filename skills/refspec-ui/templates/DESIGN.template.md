# DESIGN.md — Visual & Structural Specification

> **Contract Status:** Draft (Awaiting User Approval)
> **Mode:** `Extract DNA, Do Not Clone` *(or `Strict Layout Matching — User-Owned Design` only when explicitly requested)*
> **References Analyzed:** *(For a single reference, replace the owner lines below with one `Primary Reference: <reference name / screenshot / URL>` line.)*
> - Primary Layout & Density Owner: `<reference name / screenshot / URL>`
> - Primary Color & Mood Owner: `<reference name / screenshot / URL>`
> - Secondary Traits (if any): `<reference name — specific borrowed trait only>`
> **Notation:** Values marked `[inferred]` were estimated without direct DOM/source measurement and should be confirmed before build.

---

## 1. Visual Thesis & Product Fit

- **Target Product & Audience:** `<concise description of what is being built and for whom>`
- **Core Aesthetic Thesis:** `<2–3 crisp sentences defining the visual character, mood, and structural discipline>`
- **Density Tier:** `<Editorial / Spacious | Balanced / Product | Compact / Operational>`
- **Adaptation Rationale:** `<how the reference DNA is adapted to fit this product's real content and user tasks>`
- **Multi-Reference Conflict Resolutions (if applicable):**
  - `<Conflict -> Resolution citing Layout Owner vs. Color Owner>`

---

## 2. Keep / Adapt vs. Discard

| Decision | Trait / Pattern | Concrete Specification |
| --- | --- | --- |
| **Keep (DNA)** | `<e.g., Hairline surface separation>` | `<exact behavioral rule to preserve>` |
| **Keep (DNA)** | `<e.g., Asymmetric editorial grid>` | `<exact proportion/ratio to preserve>` |
| **Adapt** | `<e.g., Typeface substitution>` | `<how it is adapted for licensing, contrast, or density>` |
| **Discard** | `<e.g., Reference brand illustrations>` | **Prohibited:** `<explicit item that must never leak into implementation>` |
| **Discard** | `<e.g., Floating corner promo widget>` | **Prohibited:** `<explicit item that must never leak into implementation>` |

---

## 3. Stack-Agnostic Design Tokens

> All tokens are framework-neutral semantic roles. Map them to CSS custom properties, design tokens, or theme objects in your chosen stack without altering their visual values or contrast intent.

### 3.1 Color Roles & Contrast

| Semantic Role | Value | Usage & Contrast Rule |
| --- | --- | --- |
| `bg-canvas` | `<hex>` `[inferred?]` | Primary page backdrop |
| `bg-surface` | `<hex>` `[inferred?]` | Elevated panels, primary containers |
| `bg-subtle` | `<hex>` `[inferred?]` | Recessed inputs, table headers, quiet fills |
| `text-primary` | `<hex>` `[inferred?]` | Primary copy & headings (`>= 4.5:1` on canvas/surface) |
| `text-secondary` | `<hex>` `[inferred?]` | Supporting descriptions, labels (`>= 4.5:1`) |
| `text-muted` | `<hex>` `[inferred?]` | Placeholders, metadata, timestamps (non-essential) |
| `border-subtle` | `<hex / rgba>` `[inferred?]` | Hairline dividers, resting container edges |
| `border-strong` | `<hex / rgba>` `[inferred?]` | Active inputs, emphasized dividers |
| `accent-primary` | `<hex>` `[inferred?]` | Single primary CTA & active indicators |
| `accent-primary-ink` | `<hex>` `[inferred?]` | Text/icon on `accent-primary` (`>= 4.5:1`) |
| `status-success` | `<hex>` `[inferred?]` | Confirmation & healthy states |
| `status-warning` | `<hex>` `[inferred?]` | Caution & non-blocking alerts |
| `status-error` | `<hex>` `[inferred?]` | Validation errors & destructive actions |
| `status-info` | `<hex>` `[inferred?]` | Informational callouts & neutral system notices |

### 3.2 Interactive Visual States (Static)

| State | Visual Contract |
| --- | --- |
| `hover` | `<e.g., shift surface/accent tone by 6–8% or darken border to border-strong; no layout shift>` |
| `focus-visible` | `<e.g., 2px solid accent-primary outline with 2px offset; never remove focus indicators>` |
| `active` | `<e.g., deeper tonal press state (10–12% shift) without heavy shadow jumps>` |
| `disabled` | `<e.g., reduced contrast via muted surface/text tokens, non-interactive cursor, no hover change>` |
| `error` | `<e.g., 1px/2px status-error border + inline status-error helper text; never color-only signaling>` |

### 3.3 Typography Pairings & Scale

- **Display / Headings:** `<Font Family>` — Open-source fallback: `<e.g., Space Grotesk / Instrument Serif / Syne>` `[inferred?]`
- **Body / UI:** `<Font Family>` — Open-source fallback: `<e.g., Plus Jakarta Sans / IBM Plex Sans / DM Sans>` `[inferred?]`
- **Monospace / Data (if needed):** `<Font Family>` — Open-source fallback: `<e.g., JetBrains Mono / IBM Plex Mono>` `[inferred?]`

| Role | Size | Weight | Line-Height | Tracking / Notes |
| --- | --- | --- | --- | --- |
| `display` | `<e.g., 48–64px>` | `<e.g., 600>` | `<e.g., 1.08>` | `<e.g., -0.025em>` |
| `h1` | `<e.g., 32–40px>` | `<e.g., 600>` | `<e.g., 1.15>` | `<e.g., -0.02em>` |
| `h2` | `<e.g., 22–28px>` | `<e.g., 600>` | `<e.g., 1.25>` | `<e.g., -0.01em>` |
| `body` | `<e.g., 15–16px>` | `<e.g., 400>` | `<e.g., 1.55>` | `<e.g., max measure 65ch>` |
| `label / meta` | `<e.g., 12–13px>` | `<e.g., 500>` | `<e.g., 1.35>` | `<e.g., tabular-nums for metrics>` |

### 3.4 Spacing, Grid & Surface Tokens

- **Base Unit:** `<e.g., 4px / 8px>`
- **Spacing Scale:** `<e.g., 4, 8, 12, 16, 24, 32, 48, 64, 96px>`
- **Container Max-Width:** `<e.g., 1200px>` with horizontal gutter `<e.g., 24px desktop / 16px mobile>`
- **Surface Separation Strategy:** `<e.g., hairline 1px border-subtle + tonal bg-surface shift; no drop shadows>`
- **Border Radius Scale:** `<e.g., sm 4px (inputs/buttons), md 8px (panels), full 9999px (status dots only)>`
- **Elevation / Shadow:** `<e.g., none at rest; single tight shadow only for popovers/modals>`

---

## 4. Layout & Core Component Anatomy

### 4.1 Page Regions & Responsive Behavior

| Region | Desktop Behavior (`>= 1024px`) | Mobile Behavior (`< 768px`) |
| --- | --- | --- |
| **Navigation** | `<e.g., fixed 240px left rail or 64px top bar>` | `<e.g., compact top bar + slide-over drawer; >= 44px tap targets>` |
| **Primary Canvas / Hero** | `<e.g., 12-col asymmetric 7/5 split>` | `<e.g., single-column vertical stack; primary CTA visible above fold>` |
| **Content / Data Grid** | `<e.g., 2–3 column structured grid or dense table>` | `<e.g., 1-column stack or horizontal scroll with sticky key column>` |
| **Footer / Secondary Chrome** | `<e.g., single quiet row aligned to container grid>` | `<e.g., stacked groups with clear vertical spacing>` |

### 4.2 Core Component Specifications
- **Primary & Secondary Buttons:** `<height, padding, border/fill distinction, max 1 primary CTA per viewport>`
- **Inputs & Forms:** `<height, label placement, helper/error message anatomy>`
- **Cards / Panels / List Rows:** `<internal padding, divider vs. card rule, max metadata density>`
- **Data Displays (Tables / Metrics / Empty States):** `<alignment, tabular numerals, explicit empty-state treatment>`

---

## 5. Baseline Interaction Notes & Optional `refspec-motion` Routing

- **Minimal Transition Baseline:** `<1–2 lines max, e.g., State transitions for color, border, and opacity use 150ms ease-out; no layout-shifting animations. Respect prefers-reduced-motion by disabling non-essential transitions.>`
- **Override Rule:** If `MOTION.md` is authored via `refspec-motion`, all timing, easing, choreography, and 3D/WebGL rules in `MOTION.md` extend and override this baseline.
- **Routing Decision:** `<Not needed — static/utility UI | Recommended — invoke refspec-motion before coding because <reason: scroll choreography / rich micro-interactions / 3D/WebGL>>`

---

## 6. Anti-Slop Guardrails

Concrete, testable prohibitions derived from `anti-slop-checklist.md` (3–5 rules):

1. **Never** `<specific prohibited pattern>` — **Instead,** `<exact required alternative>`.
2. **Never** `<specific prohibited pattern>` — **Instead,** `<exact required alternative>`.
3. **Never** `<specific prohibited pattern>` — **Instead,** `<exact required alternative>`.
4. *(Optional)* **Never** `<specific prohibited pattern>` — **Instead,** `<exact required alternative>`.
5. *(Optional)* **Never** `<specific prohibited pattern>` — **Instead,** `<exact required alternative>`.
