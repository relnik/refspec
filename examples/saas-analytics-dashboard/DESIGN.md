# DESIGN.md — Visual & Structural Specification

> **Contract Status:** Approved (Baseline v1.0 — Meridian Pulse)
> **Mode:** `Extract DNA, Do Not Clone`
> **References Analyzed:**
> - Primary Layout & Density Owner: `ref-linear-ops-table.png` (dense operational workspace with 240px left rail and hairline data tables)
> - Primary Color & Mood Owner: `ref-stripe-daylight-ledger.png` (warm daylight stone palette, high-contrast ink hierarchy, emerald action accent)
> - Secondary Traits: None
> **Notation:** Values marked `[inferred]` were estimated from static screenshots without direct DOM inspection.

---

## 1. Visual Thesis & Product Fit

- **Target Product & Audience:** **Meridian Pulse**, a B2B SaaS revenue and API latency operations dashboard for RevOps leads, founders, and engineering managers monitoring MRR, net revenue retention, and endpoint p95 latency in real time.
- **Core Aesthetic Thesis:** Calm, daylight operational precision. Information density stays high without visual clutter by relying on warm-stone tonal steps, crisp `1px` hairline borders, disciplined tabular numerals, and a single forest-emerald action accent.
- **Density Tier:** `Compact / Operational`
- **Adaptation Rationale:** The layout reference is a dark issue tracker while the color reference is a spacious billing ledger. Meridian Pulse adopts the issue tracker's compact information architecture for rapid anomaly scanning, paired with the ledger's high-legibility daylight palette for all-day operational comfort.
- **Multi-Reference Conflict Resolutions:**
  - Dark surfaces in `ref-linear-ops-table.png` vs. daylight surfaces in `ref-stripe-daylight-ledger.png` -> Color Owner governs warm daylight polarity (`#F7F7F5` canvas, `#FFFFFF` surface).
  - Generous `10px` rounded cards in `ref-stripe-daylight-ledger.png` vs. tight `4px` controls in `ref-linear-ops-table.png` -> Layout Owner governs sharp `4px`/`6px` operational radii and hairline separation.

---

## 2. Keep / Adapt vs. Discard

| Decision | Trait / Pattern | Concrete Specification |
| --- | --- | --- |
| **Keep (DNA)** | Hairline surface separation | Separate regions and table rows with `1px` `border-subtle` rules and tonal shifts (`bg-canvas` -> `bg-surface`); zero drop shadows at rest. |
| **Keep (DNA)** | Fixed left rail + dense main canvas | `240px` desktop navigation rail paired with a fluid operational workspace capped at `1360px` max-width. |
| **Keep (DNA)** | Single-accent restraint | Reserve `accent-primary` (`#0F6B4E`) strictly for the primary viewport CTA, active nav indicator, and focus rings (`< 8%` viewport area). |
| **Adapt** | Typeface licensing & numeric clarity | Substitute proprietary reference grotesques with open-source `IBM Plex Sans` + `JetBrains Mono` (`tabular-nums`) for aligned financial and latency columns. |
| **Discard** | Floating bottom-left "Upgrade to Enterprise" promo widget | **Prohibited:** No floating upsell cards, corner banners, or marketing widgets inside the operational workspace. |
| **Discard** | Gradient area chart fills & neon sparkline glows | **Prohibited:** All time-series charts must use solid `1.5px` strokes and optional flat fills at `<= 8%` opacity; never gradient or glowing fills. |
| **Discard** | Persistent right-rail social/avatar activity feed | **Prohibited:** Keep the main layout two-region (nav + canvas); inspect individual incidents or accounts in an on-demand slide-over drawer. |

---

## 3. Stack-Agnostic Design Tokens

> All tokens are framework-neutral semantic roles. Map them to CSS custom properties or theme objects in the chosen stack without altering resolved values or contrast intent.

### 3.1 Color Roles & Contrast

| Semantic Role | Value | Usage & Contrast Rule |
| --- | --- | --- |
| `bg-canvas` | `#F7F7F5` `[inferred]` | Primary workspace backdrop |
| `bg-surface` | `#FFFFFF` | Primary panels, KPI strip, data tables, slide-over drawer |
| `bg-subtle` | `#EFECE6` `[inferred]` | Recessed filter inputs, table header fills, active nav tint |
| `text-primary` | `#141517` `[inferred]` | Primary metrics, headings, table values (`16.8:1` on `bg-surface`) |
| `text-secondary` | `#4B4F58` `[inferred]` | Column headers, secondary labels, descriptions (`7.9:1` on `bg-surface`) |
| `text-muted` | `#6E737D` `[inferred]` | Placeholders, timestamps, unit suffixes (`4.7:1` on `bg-surface`) |
| `border-subtle` | `#E2E3DF` `[inferred]` | Hairline dividers, table row rules, resting panel edges |
| `border-strong` | `#C5C8C2` `[inferred]` | Resting input borders, emphasized section dividers |
| `accent-primary` | `#0F6B4E` `[inferred]` | Primary CTA fill, active tab indicator, focus outline |
| `accent-primary-ink` | `#FFFFFF` | Text/icon on `accent-primary` (`6.4:1` contrast) |
| `status-success` | `#157347` `[inferred]` | Healthy SLA, positive MRR delta (`>= 4.5:1` on `bg-surface`) |
| `status-warning` | `#A16207` `[inferred]` | Elevated p95 latency warning (`>= 4.5:1` on `bg-surface`) |
| `status-error` | `#B42318` `[inferred]` | SLA breach, webhook failure, validation error (`>= 4.5:1`) |
| `status-info` | `#1D4ED8` `[inferred]` | Neutral informational callouts and sync notices (`>= 4.5:1`) |

### 3.2 Interactive Visual States (Static)

| State | Visual Contract |
| --- | --- |
| `hover` | Shift surface buttons/rows to `bg-subtle` (`#EFECE6`) or darken `accent-primary` to `#0B563E`; never shift layout geometry. |
| `focus-visible` | `2px` solid `accent-primary` (`#0F6B4E`) outline with `2px` offset on all interactive controls; never suppress focus rings. |
| `active` | Deepen press fill by `~10%` (`#084532` for primary CTA, `#E5E1D8` for neutral controls); zero shadow jumps. |
| `disabled` | Use `bg-subtle` fill with `text-muted` ink at `0.55` opacity, `border-subtle` edge, non-interactive cursor, and zero hover reaction. |
| `error` | `1px` `status-error` (`#B42318`) border on inputs + inline `status-error` helper text and icon; never rely on color alone. |

### 3.3 Typography Pairings & Scale

- **Display / Headings:** `IBM Plex Sans` — Open-source fallback: `Plus Jakarta Sans / DM Sans`
- **Body / UI:** `IBM Plex Sans` — Open-source fallback: `Plus Jakarta Sans / DM Sans`
- **Monospace / Data:** `JetBrains Mono` — Open-source fallback: `IBM Plex Mono`

| Role | Size | Weight | Line-Height | Tracking / Notes |
| --- | --- | --- | --- | --- |
| `kpi-value` | `28px` `[inferred]` | `600` | `1.15` | `-0.02em`; `tabular-nums` mandatory |
| `h1` | `22px` `[inferred]` | `600` | `1.25` | `-0.015em`; page header title |
| `h2` | `16px` `[inferred]` | `600` | `1.3` | `-0.01em`; section and drawer headers |
| `body` | `14px` | `400` | `1.5` | Operational UI copy and table cells |
| `label / meta` | `12px` | `500` | `1.35` | `0.02em` for uppercase table headers; `tabular-nums` for latencies |

### 3.4 Spacing, Grid & Surface Tokens

- **Base Unit:** `4px`
- **Spacing Scale:** `4, 8, 12, 16, 24, 32, 48px`
- **Container Max-Width:** `1360px` inside main canvas with `24px` desktop horizontal gutter and `16px` mobile horizontal gutter
- **Surface Separation Strategy:** `1px` `border-subtle` hairlines plus `bg-canvas` / `bg-surface` tonal contrast; zero drop shadows at rest
- **Border Radius Scale:** `sm 4px` (buttons, inputs, badges), `md 6px` (KPI strip, table container, popovers), `full 9999px` (`6px` status dots only)
- **Elevation / Shadow:** None at rest; single crisp shadow (`0 8px 24px rgba(20, 21, 23, 0.08)`) reserved strictly for overlays (popovers and slide-over detail drawer)

---

## 4. Layout & Core Component Anatomy

### 4.1 Page Regions & Responsive Behavior

| Region | Desktop Behavior (`>= 1024px`) | Mobile Behavior (`< 768px`) |
| --- | --- | --- |
| **Navigation** | Fixed `240px` left rail on `bg-canvas` with `1px` right `border-subtle`; grouped links (`Overview`, `Revenue`, `Latency`, `Alerts`, `Settings`). | `56px` compact top bar with menu button opening a slide-over drawer; all nav links `>= 44px` tap height. |
| **Top Toolbar** | Single `56px` row: page `h1` on left; date-range selector, environment filter, and one solid `accent-primary` CTA ("Create Alert") on right. | Stacked two-row bar: title + primary CTA on row 1, horizontally scrollable filter chips on row 2; `>= 44px` controls. |
| **KPI Summary Strip** | Single `bg-surface` container (`1px` `border-subtle`, `6px` radius) split into 4 equal cells by vertical `1px` hairlines (`16px` internal padding). | `2x2` hairline-divided grid; no nested individual cards. |
| **Primary Data Table** | Full-width `bg-surface` table (`12px` vertical row padding, sticky header on `bg-subtle`, right-aligned `tabular-nums` metrics); clicking a row opens the `420px` right detail drawer. | Horizontal scroll container with sticky first column (Endpoint / Account name); row tap opens full-width detail sheet. |

### 4.2 Core Component Specifications
- **Primary & Secondary Buttons:** `36px` desktop height (`44px` mobile), `12px` horizontal padding, `4px` radius. Maximum **1** solid `accent-primary` CTA per viewport; secondary actions use `1px` `border-strong` outlined or transparent ghost styles.
- **Inputs & Filters:** `36px` height (`44px` mobile), `bg-subtle` resting fill shifting to `bg-surface` on focus, `1px` `border-strong`, visible top or inline label, inline `status-error` message below on invalid input.
- **KPI Strip & Data Rows:** Single shared container with `1px` internal hairlines; maximum 1 status indicator per table row (only when SLA is degraded or breached).
- **Empty & Error States:** Centered inline message inside the table container with clear cause and single outlined retry/reset action—never decorative illustrations.

---

## 5. Baseline Interaction Notes & Optional `refspec-motion` Routing

- **Minimal Transition Baseline:** State transitions for color, background, border, and opacity use `120ms ease-out` with zero layout shift. Respect `prefers-reduced-motion` by disabling non-essential transitions.
- **Override Rule:** If `MOTION.md` is authored via `refspec-motion`, all timing, easing, choreography, and transition rules in `MOTION.md` extend and override this baseline.
- **Routing Decision:** **Recommended — invoke `refspec-motion` before coding** to lock disciplined, crisp micro-interactions for the filter bar popovers, metric view tabs, chart hover tooltips, and `420px` slide-over detail drawer.

---

## 6. Anti-Slop Guardrails

1. **Never** apply purple/indigo gradients, radial ambient glows, or backdrop-blur glassmorphism anywhere in the dashboard — **Instead,** establish depth strictly with `bg-canvas` (`#F7F7F5`), `bg-surface` (`#FFFFFF`), and `1px` `border-subtle` hairlines.
2. **Never** wrap individual KPI metrics or table rows in nested bordered/shadowed cards — **Instead,** place the 4 KPIs in one hairline-divided strip and separate table rows with `1px` `border-subtle` dividers.
3. **Never** place more than one solid `accent-primary` CTA in the same viewport or toolbar — **Instead,** render all secondary actions (Export, Reset Filters, Date Range) as outlined (`border-strong`) or ghost buttons.
4. **Never** add decorative icon-in-circle wrappers, marketing buzzwords, or fake telemetry badges above KPI labels — **Instead,** pair plain `12px` labels with `tabular-nums` figures and show semantic `status-*` indicators only on real threshold breaches.
