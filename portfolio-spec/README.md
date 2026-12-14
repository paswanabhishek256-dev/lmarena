# Portfolio Specification — Abhishek Kumar Paswan (Interactive 3D Story-Mode Portfolio)

This folder is a **build-ready specification** for a personal portfolio website. Hand it to *any* AI coding agent (Claude Code, Cursor, Codex, Gemini CLI, v0, Lovable, Devin, Windsurf, etc.) and it should be able to produce the complete site without further clarification.

The site must be **interactive, 3D, story-mode, professional, modern, and innovative** — a cinematic, scroll-driven experience that presents Abhishek Kumar Paswan as a full-stack + AI/agent engineer.

---

## How to use this folder

1. **Read `00-vision-and-goals.md`** first — it defines what "good" means and the non-negotiable principles.
2. **Consume `01-portfolio-data.json`** — this is the single source of truth for ALL copy, links, skills, projects, education and contact data. Do not hard-code content; read it from this file (or generate a typed model from it).
3. **Follow `02-design-system.md`** for visual language (color, type, motion, 3D aesthetic).
4. **Implement the experience per `03-information-architecture.md`, `04-story-mode.md`, and `05-3d-and-interactions.md`.**
5. **Use `06-technical-architecture.md`** for the recommended stack and project structure.
6. **Build to the component plan in `07-component-and-content-plan.md`.**
7. **Meet the bars in `08-accessibility-performance-security.md`.**
8. **Verify against `09-acceptance-checklist.md`** before declaring done.
9. **Resolve the open items in `assets/asset-manifest.md`** (placeholder links, photos, favicon, etc.).

> **Status:** Draft v1.0. Items marked `TODO` / `CONFIRM` in `01-portfolio-data.json` must be resolved with the owner before launch, but they do **not** block building. Do not expose placeholder URLs; omit unresolved links from public UI unless the owner explicitly wants a visible placeholder.

---

## Folder index

| File | What it contains |
|------|------------------|
| `00-vision-and-goals.md` | North-star, principles, success criteria, do/don't. |
| `01-portfolio-data.json` | **Canonical content/data** (machine-readable). Source of truth. |
| `01-persona-profile.md` | Human-readable version of the same data + persona notes. |
| `02-design-system.md` | Color tokens, typography, spacing, motion, 3D art direction. |
| `03-information-architecture.md` | Routes/pages, navigation, sitemap, content per section. |
| `04-story-mode.md` | The chapter-by-chapter narrative experience. |
| `05-3d-and-interactions.md` | WebGL scenes, camera moves, scroll/drag/keyboard interactions. |
| `06-tech-stack-and-architecture.md` | Recommended stack, folder structure, data flow. |
| `07-component-build-plan.md` | Component tree, build order, reusable primitives. |
| `08-accessibility-performance-security.md` | Hard requirements & budgets. |
| `09-acceptance-checklist.md` | Definition-of-done for the build agent. |
| `assets/asset-manifest.md` | Required assets, placeholders, TODOs. |

---

## One-paragraph brief

A single-page (optionally multi-route), scroll-driven 3D portfolio presented as a guided **story**. The visitor journeys through chapters — *Prologue → The Developer → The Arsenal (Skills) → The Work (Projects) → The Journey (Experience/Education) → Connect* — inside a luminous, dark, "data-constellation" 3D world. Projects float as interactive 3D portals; skills are an explorable constellation; the timeline is a path through space. It must feel like a premium product launch site, not a résumé. Everything degrades gracefully to a clean, readable, accessible DOM for no-WebGL / reduced-motion users.

---

## Quick links (from the owner)

- GitHub (personal): https://github.com/Abhishekkumarpaswan
- ResumeX: https://github.com/Abhishekkumarpaswan/ResumeX
- CANW: https://github.com/Abhishekkumarpaswan/CANW
- Bravyn: https://github.com/Abhishekkumarpaswan/Bravyn
- Agent skills featured: emilkowalski/skills, pbakaus/impeccable, Leonxlnx/taste-skill, lackeyjb/playwright-skill
