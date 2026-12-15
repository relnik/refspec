# Contributing to `refspec`

Thank you for contributing to `refspec`. Because this repository is a portable Agent Skills suite consumed directly by AI coding agents, every contribution must preserve strict structural discipline.

---

## Core Standards (Non-Negotiable)

1. **100% Pure Markdown:** Do not add runtime scripts, build pipelines, package managers, or external code dependencies. Every skill and reference must remain pure Markdown.
2. **Progressive Disclosure (`80–140` Lines per `SKILL.md`):**
   - Keep each core `skills/<name>/SKILL.md` lean (`80–140` lines), containing only workflow steps, hard rules, pre-stop checklists, and explicit relative pointers.
   - Place detailed analytical rubrics in `skills/<name>/references/` and output skeletons in `skills/<name>/templates/`.
3. **Minimal YAML Frontmatter:** Every `SKILL.md` must include only `name` and `description` in its YAML frontmatter for maximum cross-agent compatibility.
4. **Stack-Agnostic Contracts:** Never lock token schemas, layout rules, motion contracts, or audit criteria to a single CSS framework or JS library. Companion skill names belong strictly in routing or pairing docs.
5. **Observational Honesty & Hard Guardrails:**
   - Preserve `[inferred]` tagging for unverified measurements/assumptions in `refspec-ui` and `refspec-motion`.
   - Preserve `[code-verified]` / `[visually-verified]` transparency in `refspec-audit`.
   - Never weaken the **Hard Stop** in `refspec-ui` / `refspec-motion` or the **Read-Only Gate** in `refspec-audit`.
6. **Language Standard:** Write all repository files in concise, technical English. Preserve the rule inside each `SKILL.md` that agents reply in chat using the user's language.

---

## High-Value Contributions

- **End-to-End Case Studies:** Add realistic `examples/<project-slug>/` folders containing consistent `DESIGN.md`, `MOTION.md` (if applicable), and `AUDIT-REPORT.md` files that dogfood the templates with zero leftover placeholders.
- **Rubric Sharpening:** Improve detection criteria in `references/` (e.g., sharper anti-slop patterns, clearer WCAG/A11y checks, or tighter 3D performance guardrails) without bloating `SKILL.md`.
- **Documentation & Pairing Guides:** Clarify integration workflows in `docs/workflow-and-pairing.md` or fix broken relative paths.

---

## Pull Request Checklist

Before opening a PR, verify every item below:

- [ ] No runtime scripts, binaries (outside approved brand assets), or external dependencies were added.
- [ ] Any modified `SKILL.md` stays within **80–140 lines** and uses only `name` and `description` in YAML frontmatter.
- [ ] All relative links and file pointers inside `SKILL.md`, `README.md`, and `docs/` resolve to existing files in the repository.
- [ ] New or updated examples contain zero template placeholders (`<...>`, `Lorem ipsum`, `[inferred?]`) and pass cross-file consistency checks (`DESIGN.md` <-> `MOTION.md` <-> `AUDIT-REPORT.md`).
- [ ] Hard Stop (`refspec-ui`, `refspec-motion`) and Read-Only Gate (`refspec-audit`) rules remain intact.
