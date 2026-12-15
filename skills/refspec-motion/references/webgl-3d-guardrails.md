# WebGL, WebGPU & 3D Guardrails Reference

Use this rubric during Step 3 of `refspec-motion` **only** when the project includes Canvas, WebGL, WebGPU, or 3D scenes. If the project is 2D UI only, skip this file and mark Section 5 of `MOTION.md` as `Not Applicable — 2D UI Only`.

---

## 1. Purpose Check (When 3D Earns Its Cost)

Every 3D or Canvas surface must have a clear functional or narrative role (e.g., interactive product inspection, spatial data visualization, tactile hero focal object). Never add a heavy 3D canvas as generic background wallpaper behind dense text or forms.

---

## 2. Camera Control & Navigation Rules

Lock the camera interaction model explicitly—never leave camera behavior undefined:

- **Scroll-Driven Rail (Recommended for Storytelling):** Camera follows predetermined keyframes tied to scroll progress (`0%–100%`). User cannot get lost or clip through geometry.
- **Preset Viewpoints:** Discrete buttons/tabs smoothly interpolate camera position and target between curated angles (`400–800ms` ease-in-out).
- **Bounded Orbit (Product Inspection Only):** Allow pointer drag only within explicit polar/azimuth angle limits and min/max zoom bounds. **Disable scroll-wheel zoom** whenever the canvas sits inside a scrollable page so it never traps page scrolling.
- **Free Camera:** Prohibited on marketing and standard product UIs; allowed only in dedicated 3D editors or spatial sandboxes.
- **Framing & Safe Zones:** Define where foreground UI/typography sits relative to the 3D subject so meshes never collide with headlines or obscure CTA contrast on desktop or mobile.

---

## 3. Visual & Polarity Alignment with `DESIGN.md`

The 3D scene must belong to the same world as `DESIGN.md`:
- **Canvas Polarity:** Match scene background or transparent canvas blending directly to `bg-canvas` / `bg-surface` from `DESIGN.md`.
- **Lighting & Mood:** Align key/fill contrast and environment reflections with the visual thesis (e.g., soft diffused studio lighting for airy light-mode UIs; crisp rim lighting for restrained dark-mode UIs).
- **Material Restraint:** Match surface character (matte, satin, brushed metal, frosted glass) to `DESIGN.md` surface rules. Avoid unrequested rainbow iridescence or neon bloom unless explicitly part of the reference DNA.
- **Text Legibility Guarantee:** Foreground text over a canvas must maintain `>= 4.5:1` contrast across all camera angles and animation frames (use safe negative space or a subtle tonal scrim—never rely on a lucky static frame).

---

## 4. Performance, Asset & Device Budgets

Specify concrete upper bounds in `MOTION.md` (tag estimates with `[inferred]`):

- **Pixel Ratio Clamping:** Cap canvas device pixel ratio at `<= 2` (or `<= 1.5` on mobile) to avoid 4K fill-rate collapse.
- **Draw Calls & Geometry:** Target `<= 50–80` draw calls for embedded web UI scenes (`<= 30` on mobile); prefer instancing and merged static meshes over many individual objects.
- **Asset Payload:** Prefer compressed geometry and textures (e.g., Draco/meshopt/KTX2 equivalents); keep total initial 3D payload lean (`<= 2–5 MB` target for hero scenes) with progressive loading and a clean poster/placeholder before hydration.
- **Shadow & Post-Processing Discipline:** Avoid real-time soft shadows and heavy multi-pass bloom on mobile; prefer baked AO/contact shadows or lightweight single-pass shading.
- **Pause When Inactive:** Stop or throttle the render loop whenever the canvas leaves the viewport (IntersectionObserver) or the browser tab becomes hidden (`visibilitychange`).
- **Mobile & Low-Power Fallback:** Define an explicit fallback for low-end GPUs, unsupported WebGL contexts, and `prefers-reduced-motion`—typically a static high-res raster poster, a frozen first frame, or a clean 2D layout variant.

---

## 5. GPU Memory & Lifecycle Cleanup Contract

WebGL/WebGPU leaks crash long-lived SPA sessions. Mandate explicit teardown on unmount or route transition:
1. Cancel active `requestAnimationFrame` loops and disconnect `ResizeObserver` / `IntersectionObserver` / pointer listeners.
2. Dispose all geometries, materials, textures, environment maps, shader programs, and offscreen render targets.
3. Release renderer/canvas context cleanly and verify zero residual GPU growth across repeated mount/unmount cycles.
