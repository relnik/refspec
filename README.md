<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/relnik-github-banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/relnik-github-banner-light.png">
    <img alt="Relnik — refspec Agent Skills" src="assets/relnik-github-banner-dark.png" width="100%">
  </picture>
</p>

# refspec

**Upstream visual/motion contracts and downstream drift audits for AI coding agents.**

`refspec` is a pure-Markdown suite of three open-standard Agent Skills that fixes three recurring failure modes in AI-assisted frontend development:

1. **Generic "AI slop" from text prompts:** Asking an agent to "build a clean modern dashboard" defaults to purple gradients, nested cards, and flat typography.
2. **Crude cloning or messy code from raw references:** Dropping screenshots or URLs into chat without rules causes agents to either copy layouts 1:1 or hack fragile CSS chasing surface resemblance.
3. **Multi-page visual drift:** Even when the first screen looks right, later pages silently diverge in spacing, tokens, interactive states, and motion behavior.

`refspec` sits **upstream** (locking binding, stack-agnostic specifications before coding) and **downstream** (auditing finished builds against those specifications). It complements—never replaces—your chosen frontend stack or execution skills.

---

## Workflow

```text
  Visual References (Screenshots / Live URLs)
                      │
                      ▼
               [ refspec-ui ]
                      │
                      ▼
                  DESIGN.md  ───────► HARD STOP (User approves spec before coding)
                      │
        ┌─────────────┴──────────────┐
        │ Static / Utility UI        │ Motion / Scroll / 3D in scope
        ▼                            ▼
   (Skip Motion)             [ refspec-motion ]
                                     │
                                     ▼
                                 MOTION.md  ────► HARD STOP (User approves motion)
                                     │
        └─────────────┬──────────────┘
                      ▼
       Implement UI (Any Stack & Any Coding / Animation / 3D Skill)
                      │
                      ▼
              [ refspec-audit ]
                      │
                      ▼
               AUDIT-REPORT.md  ────► READ-ONLY GATE (User approves fix scope)
```

---

## Installation

`refspec` follows the open **Agent Skills** standard (`skills/<name>/SKILL.md`), making it portable across AI coding agents that support Agent Skills—including Google Antigravity, Claude Code, Cursor, Codex, and compatible CLI/IDE agents.

### Install the Full Suite (All 3 Skills)

```bash
# Project-scoped install
npx skills add alifaguslerian/refspec

# Global install (available across all projects)
npx skills add alifaguslerian/refspec -g
```

### Selective Install (Per Skill)

```bash
npx skills add alifaguslerian/refspec --skill refspec-ui
npx skills add alifaguslerian/refspec --skill refspec-motion
npx skills add alifaguslerian/refspec --skill refspec-audit
```

---

## The 3 Skills

| Skill | Purpose | Input | Output Contract | Guardrail |
| --- | --- | --- | --- | --- |
| [`refspec-ui`](skills/refspec-ui/SKILL.md) | Dissect visual references into semantic tokens, layout anatomy, Discard list, and anti-slop rules (*Extract DNA, Do Not Clone*). | Screenshots, live URLs, or multi-reference sets | `DESIGN.md` | **Hard Stop** — no UI code written in the same turn |
| [`refspec-motion`](skills/refspec-motion/SKILL.md) | Optional contract for micro-interactions, scroll choreography, 3D/WebGL cameras, GPU budgets, cleanup, and `prefers-reduced-motion`. | `DESIGN.md` (if present) + motion/3D brief or recordings | `MOTION.md` | **Hard Stop** — no animation/3D code written in the same turn |
| [`refspec-audit`](skills/refspec-audit/SKILL.md) | Audit finished UI code (and optional screenshots/browser renders) across 5 dimensions with objective `Critical`/`Major`/`Minor` ship gates. | Built UI code (+ optional screenshots) + `DESIGN.md` / `MOTION.md` | `AUDIT-REPORT.md` | **Read-Only Gate** — reports drift before editing any code |

---

## Example Prompts

### 1. Lock Visual DNA (`refspec-ui`)
```text
Use refspec-ui to analyze ref-layout.png (layout & density) and ref-palette.png (color & mood)
for our B2B billing workspace. Generate DESIGN.md and stop for review before writing any code.
```

### 2. Lock Motion & 3D Rules (`refspec-motion`)
```text
Use refspec-motion aligned with DESIGN.md to define crisp micro-interactions for our filter bar,
tabs, and 420px detail drawer. Save MOTION.md and stop for approval.
```

### 3. Audit Implementation Against Contracts (`refspec-audit`)
```text
Use refspec-audit to audit src/components/ and our desktop/mobile screenshots against DESIGN.md
and MOTION.md. Produce AUDIT-REPORT.md without modifying any code yet.
```

---

## End-to-End Case Study

See how all three contracts connect on a realistic B2B SaaS revenue & API latency operations dashboard (**Meridian Pulse**):

- [`examples/saas-analytics-dashboard/DESIGN.md`](examples/saas-analytics-dashboard/DESIGN.md) — Multi-reference conflict resolution, warm-daylight token system, 5 static interactive states, Discard list, and 4 auditable anti-slop guardrails.
- [`examples/saas-analytics-dashboard/MOTION.md`](examples/saas-analytics-dashboard/MOTION.md) — `Functional / Crisp` timing hierarchy overriding `DESIGN.md` Section 5, with disciplined `Not Applicable` scoping for scroll choreography and 3D.
- [`examples/saas-analytics-dashboard/AUDIT-REPORT.md`](examples/saas-analytics-dashboard/AUDIT-REPORT.md) — Realistic `FAIL — FIX REQUIRED` report catching Discard leakage, layout-thrashing `width` animation, hardcoded hex drift, and pill proliferation.

---

## Design Philosophy & Skill Pairing

- **100% Pure Markdown:** Zero scripts, zero runtime dependencies, zero build step.
- **Stack-Agnostic:** Contracts express semantic roles, relative proportions, `ms` durations, and `cubic-bezier` curves—never hardcoded CSS frameworks or JS libraries.
- **Progressive Disclosure:** Core `SKILL.md` files stay lean (`81–87` lines each), loading detailed rubrics from `references/` and skeletons from `templates/` only when needed.
- **Built to Pair:** `refspec` defines *what* the project must look and feel like; your coding, animation, 3D, or testing skills handle *how* to implement it.

Read the full integration guide in [`docs/workflow-and-pairing.md`](docs/workflow-and-pairing.md).

---

## Contributing & License

Contributions that preserve strict Markdown purity, Progressive Disclosure, and contract guardrails are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a PR.

Released under the [MIT License](LICENSE).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/relnik-logo-horizontal-white.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/relnik-logo-horizontal-black.svg">
    <img alt="Relnik" src="assets/relnik-logo-horizontal-white.svg" height="28">
  </picture>
</p>
