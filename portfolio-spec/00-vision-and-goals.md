# 00 — Vision & Goals

## North star
A portfolio that **doesn't read like a résumé** — it *plays like a story*. A visitor should feel they've taken a 2–3 minute cinematic journey through who Abhishek is, what he can build, and why he's worth hiring, then leave with a clear, confident impression of a modern full-stack + AI engineer.

## What "good" looks like
- **Story-mode first.** Scroll = narrative progression through chapters. The page is a directed experience, not a static layout.
- **3D as the medium, not decoration.** WebGL (Three.js / React Three Fiber) carries the world; 2D UI floats *within* it for legibility.
- **Interactive.** Drag to orbit, hover to reveal, click to open, scroll to advance. The visitor is a participant.
- **Professional & modern.** Premium product-launch feel (think Vercel, Linear, Arc, Framer). Restrained, confident, high craft.
- **Innovative.** At least one genuinely novel interaction (e.g., a "data constellation" you can fly through, projects as portals, a timeline path in 3D space).
- **Accessible & fast.** Degrades to a clean, readable DOM. Respects reduced-motion. Loads quickly.

## Non-negotiable principles
1. **Content is data, not markup.** All copy lives in `01-portfolio-data.json`. Never hard-code site text in components.
2. **Graceful degradation is mandatory.** No-WebGL and `prefers-reduced-motion` users get a fully usable, attractive site (2D narrative + static visuals). This is a requirement, not a fallback afterthought.
3. **Performance budgets are real** (see `08-accessibility-performance-security.md`). A beautiful site that scores 40 on Lighthouse is a failure.
4. **Mobile is first-class.** Touch interactions (orbit, tap-to-open) must feel as good as mouse. No "desktop-only" 3D.
5. **Taste over slop.** Avoid generic AI landing-page tells: purple-blue gradients, cards-in-cards, gray-on-colored text, rounded-square icon tiles over every heading, "make it pop" vagueness. Use the design system in `02-design-system.md`.

## What to avoid (DO NOT)
- Don't build a traditional stacked-section résumé site with a hero + grid of cards + footer. That defeats "story mode / 3D / innovative."
- Don't make 3D the only path to content — always provide a DOM/ARIA-accessible route to every fact.
- Don't autoplay sound. Don't require an account. Don't add a login wall.
- Don't ship the four third-party repos as if they're Abhishek's own projects — present them clearly as *tooling/skills he uses* (see `01-portfolio-data.json → agentSkills`).

## Success criteria (summary)
- Visitor can complete the full story in < 3 minutes and reach contact info.
- Lighthouse (Perf/A11y/Best-Practices/SEO) ≥ 90 on a mid-range phone over 4G (throttled).
- Works in the latest Chrome, Edge, Safari, Firefox; iOS Safari & Android Chrome.
- Passes WCAG 2.1 AA.
- All `TODO`/`CONFIRM` items resolved or visibly marked "coming soon."

## Definition of done → `09-acceptance-checklist.md`
