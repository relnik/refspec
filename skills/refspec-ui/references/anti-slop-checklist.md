# Anti-Slop Checklist

Use this catalog during Step 4 of `refspec-ui` to screen out generic AI UI habits and distill **3–5 concrete, testable prohibitions** for Section 6 of `DESIGN.md`.

Each item below is a common regression pattern. Do **not** copy the entire catalog into `DESIGN.md`—select only the failure modes most likely to corrupt this specific project and rewrite them as sharp, auditable rules.

---

## 1. Color & Lighting Slop
- **Default AI Purple/Indigo Drift:** Falling back to violet/indigo gradients (`#6366F1` -> `#A855F7`) on dark slate backgrounds when the reference uses a restrained, neutral, or domain-specific palette.
- **Unrequested Ambient Glows:** Adding blurred radial light blobs, neon border halos, or glowing box-shadows behind hero text or cards when the reference uses flat tonal or hairline separation.
- **Gradient Text Everywhere:** Applying multi-stop gradients to standard headings or section titles instead of relying on scale, weight, and spacing contrast.
- **Muddy Low-Contrast Gray-on-Gray:** Using washed-out muted text that drops below WCAG AA (`4.5:1`) in pursuit of a "minimal" look.

## 2. Surface & Container Slop
- **Card-in-Card Nesting ("Boxitus"):** Wrapping every list item, metric, or form group inside bordered, shadowed cards nested inside larger cards when whitespace or a single hairline divider suffices.
- **Unmotivated Glassmorphism:** Applying `backdrop-filter: blur()` and translucent white borders to static panels that sit over flat backgrounds with nothing meaningful scrolling behind them.
- **Stacking All Separation Methods:** Combining thick borders + drop shadows + contrasting background fills + excessive padding on the same container.
- **Inconsistent Border Radii:** Mixing sharp inputs (`2px`), medium buttons (`8px`), and oversized pill cards (`24px`) without an intentional radius scale.

## 3. Layout & Rhythm Slop
- **Symmetrical 3-Column Feature Grid Default:** Defaulting every landing page or overview into an identical 3-card row with a centered icon, bold title, and 2-line paragraph regardless of content hierarchy.
- **Mechanical Uniform Spacing:** Using the exact same gap (`24px` or `32px`) between related labels, sibling items, and major page sections—flattening visual grouping.
- **Hero Bloat:** Pushing primary content below the fold with oversized vertical padding, redundant eyebrow badges, dual competing buttons, and decorative stat strips.
- **Desktop-Only Shrinking:** Treating mobile layout as a shrunk desktop grid instead of re-stacking hierarchy, simplifying tables/toolbars, and preserving tap target sizes (`>= 44x44px`).

## 4. Typography & Copy Slop
- **Flat Font Hierarchy:** Using one default sans-serif at near-identical sizes (`14px`, `16px`, `18px`) with weak weight differentiation, making headings indistinguishable from body labels.
- **Fake Telemetry & Buzzword Filler:** Injecting unrequested marketing fluff ("Supercharge your workflow", "AI-Powered", fake "99.99% uptime" badges, or decorative status dots) into functional product UIs.
- **Oversized Icon-in-Circle Cliché:** Placing generic outline icons inside tinted circular badges above every heading or list item.

## 5. Control & Affordance Slop
- **Badge & Pill Proliferation:** Cluttering cards and headers with 4+ colored status pills, category tags, and "New / Pro / Beta" chips that compete with primary actions.
- **Competing Primary CTAs:** Rendering multiple solid accent buttons in the same viewport or toolbar so no single action reads as primary.
- **Missing or Generic Interactive States:** Leaving `focus-visible`, `disabled`, `active`, or `error` states undefined, causing browsers or agents to fall back to mismatched defaults.

---

## How to Write Auditable Guardrails for `DESIGN.md`

Transform selected risks into concrete **Never / Instead** rules that `refspec-audit` can verify by inspecting code or screenshots:

- **Weak (avoid):** "Keep the layout clean and modern without too many colors."
- **Strong (use):** "Never wrap secondary metadata rows in nested cards; separate rows with `1px` hairline dividers (`border-subtle`) and `16px` vertical padding."
- **Strong (use):** "Never use gradient fills, radial glow blobs, or blur backdrops; establish hierarchy strictly through `bg-canvas` / `bg-surface` tonal contrast and typographic scale."
- **Strong (use):** "Limit each viewport to at most one solid primary accent CTA; all secondary actions must use outlined or ghost styles."
