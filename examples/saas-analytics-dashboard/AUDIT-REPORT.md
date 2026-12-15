# AUDIT-REPORT.md — Contract Compliance Audit

> **Ship Gate Verdict:** `FAIL — FIX REQUIRED`
> **Contracts Audited:**
> - `DESIGN.md`: `./DESIGN.md` — Found
> - `MOTION.md`: `./MOTION.md` — Found
> **Verification Mode:** `[code-verified]` + `[visually-verified]` (source code + `1440px` desktop and `390px` mobile rendered screenshots)
> **Scope / Views Audited:** Meridian Pulse Overview & Latency Workspace (`src/styles/tokens.css`, `src/components/SidebarNav.*`, `src/components/TopToolbar.*`, `src/components/KpiStrip.*`, `src/components/FilterInput.*`, `src/components/LatencyTable.*`, `src/components/DetailDrawer.*`)

---

## 1. Executive Summary & Dimension Scorecard

Meridian Pulse v0.1 establishes the core warm-daylight palette and two-region layout, but fails the ship gate due to **2 Critical** and **2 Major** contract breaches. A prohibited upsell banner leaked from the reference Discard list into `SidebarNav`, `DetailDrawer` animates layout-thrashing `width` without `prefers-reduced-motion` handling, `FilterInput` bypasses semantic tokens and omits required states, and `LatencyTable` introduces uncontracted pill clutter. Remediate `AUD-01` through `AUD-04` and re-audit before shipping.

| Audit Dimension | Status | Critical | Major | Minor | Verification |
| --- | :---: | :---: | :---: | :---: | --- |
| 1. Token Fidelity | `DRIFT` | `0` | `1` | `0` | `[code-verified]` |
| 2. Layout & Spacing Rhythm | `DRIFT` | `0` | `0` | `1` | `[visually-verified]` |
| 3. Discard-List Leakage | `FAIL` | `1` | `0` | `0` | `[code-verified]` + `[visually-verified]` |
| 4. Anti-Slop Regression | `DRIFT` | `0` | `1` | `0` | `[visually-verified]` |
| 5. Motion & A11y Compliance | `FAIL` | `1` | `0` | `0` | `[code-verified]` |
| **Total** | **`FAIL — FIX REQUIRED`** | **`2`** | **`2`** | **`1`** | — |

---

## 2. Prioritized Findings

### Critical Findings

#### `AUD-01` — Prohibited "Upgrade to Enterprise" Promo Widget Leaked into Left Rail
- **Severity:** `Critical`
- **Dimension:** `3. Discard-List Leakage`
- **Verification:** `[code-verified]` + `[visually-verified]`
- **Location:** `src/components/SidebarNav.tsx` (lines 74–96)
- **Contract Rule Violated:** `DESIGN.md` Section 2 (*Keep / Adapt vs. Discard* — Discard row 1: *"Prohibited: No floating upsell cards, corner banners, or marketing widgets inside the operational workspace."*).
- **Observed Evidence:** `SidebarNav` renders a sticky bottom-left `<div class="promo-card">` containing an "Upgrade to Enterprise" CTA button, visible in the `1440px` desktop screenshot.
- **Exact Fix Action:** Remove the `<div class="promo-card">` block and its associated styles from `src/components/SidebarNav.tsx` so the left rail ends cleanly after the `Settings` link group.

#### `AUD-02` — Detail Drawer Animates Layout-Thrashing `width` & Omits `prefers-reduced-motion`
- **Severity:** `Critical`
- **Dimension:** `5. Motion & A11y Compliance`
- **Verification:** `[code-verified]`
- **Location:** `src/components/DetailDrawer.css` (lines 12–28) & `src/components/DetailDrawer.tsx` (lines 41–55)
- **Contract Rule Violated:** `MOTION.md` Section 3 (*`420px` Detail Drawer*: *"Never animate `width`, `right`, or `margin-right`"*), Section 6.1 (*Prohibited: layout-triggering properties*), and Section 6.3 (*`prefers-reduced-motion` Degradation*).
- **Observed Evidence:** `.detail-drawer` transitions `width` from `0px` to `420px` over `300ms ease`, triggering per-frame layout recalculation, and defines no `@media (prefers-reduced-motion: reduce)` override.
- **Exact Fix Action:** Keep `.detail-drawer` at a fixed `width: 420px` (`100%` on `< 768px`), animate exclusively via `transform: translateX(100%)` -> `translateX(0)` using `240ms cubic-bezier(0.16, 1, 0.3, 1)` on enter and `180ms cubic-bezier(0.7, 0, 0.84, 0)` on exit, and add a `@media (prefers-reduced-motion: reduce)` block switching the drawer to an `80ms` opacity fade without translation.

### Major Findings

#### `AUD-03` — Hardcoded Focus Hex & Missing `disabled` / `error` States on Filter Input
- **Severity:** `Major`
- **Dimension:** `1. Token Fidelity`
- **Verification:** `[code-verified]`
- **Location:** `src/components/FilterInput.css` (lines 18–34)
- **Contract Rule Violated:** `DESIGN.md` Section 3.1 (`accent-primary: #0F6B4E`, `status-error: #B42318`) and Section 3.2 (*Interactive Visual States*: required `disabled` and `error` contracts).
- **Observed Evidence:** `.filter-input:focus-visible` hardcodes `outline: 2px solid #2563EB` instead of `var(--accent-primary)`, and neither `:disabled` nor `[aria-invalid="true"]` styles exist.
- **Exact Fix Action:** Replace `#2563EB` with `var(--accent-primary)` (`#0F6B4E`) with `2px` offset, add `:disabled` styling (`bg-subtle`, `text-muted` at `0.55` opacity, `border-subtle`, `cursor: not-allowed`), and add `[aria-invalid="true"]` styling using `1px solid var(--status-error)` paired with an inline `status-error` helper text slot.

#### `AUD-04` — Uncontracted Badge & Pill Proliferation in Latency Table Rows
- **Severity:** `Major`
- **Dimension:** `4. Anti-Slop Regression`
- **Verification:** `[visually-verified]`
- **Location:** `src/components/LatencyTable.tsx` (lines 62–79)
- **Contract Rule Violated:** `DESIGN.md` Section 4.2 (*KPI Strip & Data Rows*: *"maximum 1 status indicator per table row (only when SLA is degraded or breached)"*) and `drift-severity-rubric.md` (*Badge/pill proliferation*).
- **Observed Evidence:** In the `1440px` screenshot, every endpoint row renders 4 colored rounded pills (`REST`, `v2`, `us-east-1`, `Healthy`) that visually drown out actual `status-warning` and `status-error` SLA breaches.
- **Exact Fix Action:** Render region and protocol metadata as plain `12px` `text-secondary` columns without pill backgrounds, and display a single semantic `status-warning` or `status-error` indicator exclusively on rows where p95 latency exceeds the SLA threshold.

### Minor Findings

#### `AUD-05` — Slightly Oversized Internal Padding on KPI Strip Cells
- **Severity:** `Minor`
- **Dimension:** `2. Layout & Spacing Rhythm`
- **Verification:** `[visually-verified]`
- **Location:** `src/components/KpiStrip.css` (line 14)
- **Contract Rule Violated:** `DESIGN.md` Section 3.4 (*Spacing Scale*) and Section 4.1 (*KPI Summary Strip*: `16px` internal padding).
- **Observed Evidence:** `.kpi-cell` applies `padding: 20px 24px` (off-scale `20px` vertical step), slightly increasing vertical strip height without breaking hierarchy or mobile `2x2` wrapping.
- **Exact Fix Action:** Change `.kpi-cell` padding to `16px` (`var(--space-4)`) to align with the `4px` spacing scale and `Compact / Operational` density tier.

---

## 3. Explicit Scope Limitations & Unverified Areas

- **Interactive runtime checks not executed:** Keyboard-only focus-trap cycling inside `DetailDrawer`, screen-reader announcements for `FilterInput` error states, and real-device mobile (`< 768px`) touch frame pacing were not live-tested in a running browser session.
- **Unaudited routes:** `Revenue`, `Alerts`, and `Settings` views were outside this v0.1 audit scope and should be audited once implemented.

---

## 4. Next-Step Approval Prompt (Read-Only Gate)

> No application or UI code was modified during this audit. Confirm how you want to proceed:

- **Option A (Recommended):** Fix all `Critical` and `Major` findings (`AUD-01`, `AUD-02`, `AUD-03`, `AUD-04`), then run a targeted re-audit.
- **Option B:** Fix all 5 findings including `Minor` (`AUD-01` through `AUD-05`), then re-audit.
- **Option C:** Fix only selected IDs (specify which) and leave the rest unchanged.
- **Option D:** Accept current implementation and update `DESIGN.md` / `MOTION.md` where deviations were intentional.
