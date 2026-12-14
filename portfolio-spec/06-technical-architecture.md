# 06 — Technical Architecture & Build Plan

## Recommended stack
- **Next.js App Router + TypeScript** for SSR/SEO, routing, metadata and deployability.
- **React Three Fiber + Three.js + Drei** for the 3D scene and helpers.
- **GSAP + ScrollTrigger** for chapter/camera choreography OR Framer Motion for DOM transitions. Pick one principal animation system; avoid competing libraries. Lenis is optional; native scroll is preferred for accessibility.
- **Tailwind CSS + CSS variables** for styling; import tokens from `02-design-system.md` into a shared theme module.
- **Zustand** (already familiar) or React context for minimal scene/story state.
- **Lucide React** for UI icons; Simple Icons for technology marks.
- **Vercel** deployment target.

## Architecture principles
- Single-page app with SSR-rendered semantic chapters and a client-only 3D canvas.
- Portfolio content imported from `01-portfolio-data.json` as typed data. No repeated literals.
- Keep all outbound links in JSON. Validate external URLs at build time; `TODO` is non-clickable and omitted from public UI.
- Use `next/font` for self-hosted typography and `next/image` for raster assets.
- No backend or database required. Contact uses mailto/tel links; no contact form unless an explicit service is configured.

## Suggested source tree
```text
app/
  layout.tsx                 # fonts, global metadata, theme
  page.tsx                   # server-rendered content shell
  globals.css
components/
  scene/PortfolioCanvas.tsx  # dynamic client-only Canvas
  scene/Constellation.tsx
  scene/CameraDirector.tsx
  story/StoryShell.tsx
  story/ChapterSection.tsx
  story/ChapterRail.tsx
  story/ModeToggle.tsx
  projects/ProjectPortal.tsx
  projects/ProjectDialog.tsx
  skills/SkillConstellation.tsx
  contact/ContactPanel.tsx
  ui/SkipLink.tsx
  ui/KeyboardHelp.tsx
lib/
  portfolio-data.ts          # imports + validates JSON
  chapter-config.ts          # camera targets and chapter ids
  capability.ts              # WebGL, reduced motion, device tier
  state.ts                   # small shared state
  theme.ts                   # shared CSS/Three color tokens
public/
  assets/                     # optimized images/models
  og/portfolio.jpg
```

## Build phases
1. **Content + DOM skeleton:** semantic, fully responsive, static narrative using JSON data. Validate all links and copy; ensure no-JS fallback.
2. **Design system:** tokens, typography, global chrome, chapters, project dialogs.
3. **2D interaction:** story navigation, chapter rail, keyboard support, focus management, 2D Explore alternative.
4. **3D layer:** implement scene, chapter camera states, portals, performance tiers, WebGL fallback.
5. **Polish:** motion, responsiveness, asset optimization, metadata, QA across browsers/devices.
6. **Deploy:** preview build, smoke tests, Lighthouse, production deployment; owner reviews TODO/CONFIRM entries.

## Data validation
Type the JSON (Zod optional). Add a build-time validation script that fails on missing required fields, malformed URLs (except documented TODO), duplicate IDs, empty project sections, and invalid color strings. Build should warn—not render—on `TODO` links.

## Testing stack
- Vitest for pure data/utility functions.
- Playwright for desktop/mobile flows, keyboard, dialog, direct hashes, fallback mode and screenshots.
- axe-core or Playwright accessibility checks plus manual keyboard/screen-reader review.

## Deployment configuration
- Set `metadataBase` after final domain is known.
- Deploy static assets through Next/Vercel; cache immutable assets, use optimized formats, no secrets in client code.
- Set CSP and security headers compatible with the deployed origin and any intentional image/video sources. Prefer self-hosted assets.
- Set up custom domain, HTTPS, analytics only with owner approval and privacy disclosure.
