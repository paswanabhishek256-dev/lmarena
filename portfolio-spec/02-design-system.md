# 02 — Design System

A cohesive visual + motion language so the 3D world, 2D UI, and copy all feel like one product. **Tokenize everything** (CSS variables / Tailwind theme / a `theme.ts` for Three.js colors) so the build stays consistent and easy to retheme.

## 1. Art direction (the "look")
- **Mood:** Dark, luminous, premium product-launch. Like the inside of a high-end telescope or a developer's "command center."
- **Metaphor:** A *data constellation* — Abhishek's skills, projects and milestones are points of light connected by faint lines in deep space. The visitor flies through it.
- **Palette:** near-black background, one cool primary (electric blue/indigo), one warm accent (amber/gold) reserved for highlights & CTAs, and per-project accent colors. Generous negative space; thin glowing lines; subtle grain.
- **Avoid:** purple→blue gradient clichés, gray-on-colored text, card-in-card nesting, rounded-square icon tiles over every heading.

## 2. Color tokens
```css
:root {
  /* surfaces */
  --bg-0: #06070d;   /* deepest space */
  --bg-1: #0b0e18;   /* panels */
  --bg-2: #121626;   /* raised cards */
  /* text */
  --text-0: #f4f6fb; /* primary */
  --text-1: #aeb4c7; /* secondary */
  --text-2: #6b7280; /* muted / captions */
  /* brand */
  --primary: #5b8cff;   /* electric blue */
  --primary-soft: #8fb0ff;
  --accent: #ffc24b;     /* warm gold — CTAs, highlights */
  --accent-soft: #ffe1a3;
  /* per-project accents (from data) */
  --p-resumex: #6ea8fe;
  --p-canw: #7ee787;
  --p-bravyn: #ffd479;
  /* states */
  --line: rgba(255,255,255,0.10);
  --glow: rgba(91,140,255,0.45);
  --danger: #ff6b6b;
}
```
> Keep contrast ≥ 4.5:1 for body text on backgrounds. Gold on near-black passes; blue text needs care — use blue for lines/glows, not long paragraphs.

## 3. Typography
- **Display / Headlines:** a geometric or grotesk sans with character — e.g. **"Space Grotesk"** or **"Sora"** (or Inter Tight). Use for chapter titles, name.
- **Body / UI:** **"Inter"** (or "Geist"). Highly legible at small sizes.
- **Mono (code, stats, labels):** **"JetBrains Mono"** or **"Geist Mono"** for metrics, tech tags, coordinates.
- **Scale (fluid, clamp-based):**
  - Hero name: clamp(2.75rem, 8vw, 6rem)
  - Chapter title: clamp(2rem, 5vw, 3.5rem)
  - Section heading: 1.5rem
  - Body: 1rem–1.125rem, line-height 1.6
  - Caption/mono: 0.8rem, letter-spacing 0.04em, uppercase for labels
- Load via `next/font` (self-hosted, no layout shift). Provide `font-display: swap`.

## 4. Spacing & layout
- 8px base grid. Section vertical rhythm: 12–20vh between beats.
- Max content width for 2D overlays: ~720–860px, centered, with wide margins on desktop.
- 2D UI is an **overlay layer** above the canvas (absolute/fixed, pointer-events managed) — never let text sit on a busy 3D region without a scrim.
- Use subtle scrims (radial/linear gradient from `--bg-0`) behind overlay text for legibility.

## 5. Motion language (CRITICAL for "story mode")
- **Easing:** prefer `cubic-bezier(0.22, 1, 0.36, 1)` (ease-out expo-ish) for entrances; `power2.out` in GSAP. Avoid linear.
- **Camera:** slow, weighted moves (lerp/damp), never snappy cuts except deliberate "warp" transitions between chapters.
- **Entrance staggers:** 60–120ms between siblings; 400–700ms durations.
- **Micro-interactions:** buttons/glows respond to pointer with a soft scale (1.0→1.03) + glow bloom; magnetic hover on primary CTA.
- **Scroll:** smooth, inertial (Lenis or native CSS `scroll-behavior` + JS damping). Tie scroll progress to camera + scene state.
- **Reduced motion (`prefers-reduced-motion: reduce`):** disable camera flights, particle motion, and staggered entrances; show content instantly with simple crossfades; keep the 2D narrative fully functional.

## 6. 3D aesthetic specifics
- **Lighting:** low ambient + one key rim light (cool) + one fill (warm accent). Emissive materials for "glowing nodes."
- **Materials:** mostly `MeshStandardMaterial` with low roughness metals / frosted glass (`transmission` where supported) for cards/portals.
- **Post-processing:** Bloom (subtle), Vignette, optional DoF on focus. Keep cheap on mobile (maybe drop DoF/bloom on low-end).
- **Particles:** a starfield / floating data motes (instanced points). Density scales with device capability.
- **Lines:** faint `Line`/`Line2` connections between related nodes (skill→project, milestone→timeline).

## 7. Iconography & imagery
- Use **real brand icons** (GitHub, LinkedIn, LeetCode, React, FastAPI, Postgres, MongoDB, etc.) from simple-icons / lucide where appropriate — never generic placeholder squares.
- Project "portals" should show a **real screenshot or a stylized render** of the project (see `assets/asset-manifest.md`). If none available, use a tasteful generated gradient + project name + tech tags (clearly a stand-in).

## 8. Theming hook
Expose a single `theme` object imported by both the React UI (Tailwind/CSS vars) and the Three.js layer so colors never diverge. Example: `src/theme/index.ts` exporting the tokens above.
