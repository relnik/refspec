# Visual Analysis Rubric

Use this rubric during Step 3 of `refspec-ui` to dissect visual references into objective, transferable design DNA rather than surface-level imitation.

---

## 1. Observational Honesty & `[inferred]` Tagging

Before extracting values, classify what you can directly verify vs. what must be estimated:

- **Directly verifiable:** Relative visual proportions, layout column counts, polarity (light vs. dark), hierarchy order, border/shadow presence, visible copy density, and exact computed values when inspecting a live DOM/CSS source.
- **Must be tagged `[inferred]`:** Exact hex codes sampled visually from compressed screenshots, exact `px`/`rem` sizes without DOM inspection, unidentified proprietary fonts, unseen breakpoints (e.g., mobile layout when only desktop screenshots exist), and unseen interactive states (`focus-visible`, `disabled`, `error`).
- **Never fabricate:** If a critical screen or viewport is missing and cannot be reliably inferred, note the gap explicitly in `DESIGN.md` and flag it in the chat summary.

---

## 2. Six-Dimension Visual Dissection

### Dimension A: Layout Proportions & Spatial Rhythm
Analyze the structural skeleton before looking at colors or decoration:
- **Container geometry:** Full-bleed vs. constrained max-width (e.g., `1120px`–`1440px`), asymmetric split vs. centered editorial column.
- **Grid structure:** Column count on desktop (e.g., 12-column, 2-column sidebar+main, bento asymmetric) and how regions collapse on narrow viewports.
- **Whitespace ratio:** Estimate open negative space vs. active content area (e.g., sparse editorial >45% open space vs. dense utility workspace 15–25%).
- **Spacing rhythm:** Identify the base unit (typically `4px` or `8px`), section vertical cadence (tight vs. generous), and internal component padding scale. Note intentional contrast between tight local groupings and wide inter-section separation.

### Dimension B: Typography Scale & Voice
Identify how type carries hierarchy and personality:
- **Role pairing:** Distinguish Display/Heading voice (geometric, grotesque, editorial serif, monospace) from Body and Technical/Meta voices.
- **Scale ratio:** Estimate the jump between H1, H2, H3, body, and caption (e.g., dramatic editorial jump `48–72px` vs. compact utility scale `24–32px`).
- **Weight & tracking discipline:** Note whether hierarchy relies on size contrast, weight contrast (`400` vs. `600`/`700`), uppercase micro-labels with positive tracking, or tight negative tracking on large display headings.
- **Line-height & measure:** Check body line-height (`1.45`–`1.65` for reading, tighter `1.05`–`1.2` for display) and comfortable line length (`55ch`–`75ch` for prose).
- **Open-source fallback rule:** Whenever a reference uses a proprietary or unverified typeface, specify a structurally matched open-source fallback (matching x-height, stroke contrast, and width proportions) and tag the original identification `[inferred]` if unconfirmed.

### Dimension C: Visual Hierarchy & Focal Anchoring
Determine how the eye travels across the viewport:
- **Primary anchor:** What dominates the first viewport (typographic statement, data canvas, product screenshot, search/command bar)?
- **Action hierarchy:** How many primary CTAs appear per viewport (ideally 1), and how secondary/tertiary actions step down in visual weight (filled -> outlined -> ghost/text).
- **Scanning pattern:** F-pattern editorial, Z-pattern landing, or modular dashboard scan with clear section headers and dividers.

### Dimension D: Semantic Color Roles & Contrast
Never list raw colors without functional roles:
- **Polarity & canvas hierarchy:** Separate `bg-canvas` (page backdrop), `bg-surface` (elevated containers/panels), and `bg-subtle` (recessed inputs, chips, zebra rows).
- **Ink hierarchy:** Separate `text-primary`, `text-secondary`, and `text-muted` rather than using arbitrary opacity guesses.
- **Accent discipline:** Identify the primary action accent and verify its coverage ratio (usually <10% of the viewport). Note whether secondary accents exist or if the system is deliberately monochrome + single accent.
- **Semantic feedback:** Define `status-success`, `status-warning`, `status-error`, and `status-info` roles—even if `[inferred]`—so forms and system states stay coherent.
- **Contrast baseline:** Target WCAG AA minimum (`>= 4.5:1` for normal text, `>= 3:1` for large text and essential UI boundaries/icons). Flag any reference text that fails contrast and correct it in `DESIGN.md`.

### Dimension E: Surface Character, Borders & Elevation
Capture the tactile feel of components:
- **Separation strategy:** Does the UI separate regions via whitespace alone, `1px` hairline borders, tonal surface shifts, or drop shadows? Pick the dominant strategy—do not stack all four.
- **Border radius language:** Sharp (`0–2px`), crisp technical (`4–6px`), friendly rounded (`8–12px`), or pill-heavy (`9999px`). Keep nested radii optically concentric (`outer = inner + padding`).
- **Elevation model:** Flat tonal layers vs. crisp subtle shadows vs. high-contrast brutalist offsets. Document exact character (diffuse vs. tight, warm vs. cool tint).

### Dimension F: Information Density & Component Restraint
Match density to the user's actual product, not just the reference screenshot:
- **Density tier:** Classify as `Editorial / Spacious`, `Balanced / Product`, or `Compact / Operational`.
- **Chrome-to-content ratio:** Measure how much space goes to navigation, toolbars, and borders vs. primary user content.
- **Adaptation check:** If the reference is a marketing page but the target is a data-heavy app (or vice versa), explicitly adapt density in Section 1 and Section 2 of `DESIGN.md`.

---

## 3. Keep / Adapt vs. Discard Matrix

Every reference contains traits that belong to the reference's brand, not the user's product. Explicitly split findings into:
- **Keep (DNA):** Structural proportions, spacing rhythm, typographic contrast, surface separation model, color polarity.
- **Adapt:** Density adjustments for target content, accessible contrast fixes, open-source font substitutes, responsive simplifications.
- **Discard (Explicit Prohibition List):** Reference brand motifs, decorative illustrations, redundant widgets, noisy chrome, low-contrast text, or layout quirks that must **never** appear in the implementation. Write Discard items concretely so `refspec-audit` can detect leakage.

---

## 4. Multi-Reference Synthesis Protocol

When the user supplies 2 or more references, prevent "Franken-UI" collisions by enforcing strict ownership:

1. **Assign Primary Owners First:**
   - **Layout & Density Owner:** Wins all conflicts over grid structure, container width, spacing scale, and component density.
   - **Color & Mood Owner:** Wins all conflicts over light/dark polarity, surface contrast, border/shadow character, and accent palette.
2. **Constrain Secondary References:** Any 3rd+ reference may contribute at most 1–2 explicitly named traits (e.g., "sidebar navigation grouping" or "tabular number styling"). Everything else from it defaults to Discard.
3. **Resolve Conflicts Explicitly:** Record each conflict and its resolution in one line (e.g., *"Ref A uses sharp 2px radii; Ref B uses 16px cards -> Layout Owner (Ref A) governs radii at 4px; Color Owner (Ref B) governs dark tonal palette."*).
4. **Coherence Test:** Before finalizing `DESIGN.md`, verify that typography voice, border radius, and elevation model agree with each other. Never pair ultra-dense Swiss grids with soft pastel floating bubbles unless explicitly requested and justified.
