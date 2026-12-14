# 04 — Story Mode: Script, Beats & Camera Direction

## Narrative premise
The visitor is an explorer tracing a constellation of ideas. Each node is a capability, project, or milestone; connections reveal how fundamentals become shipped products. Tone: precise, warm, quietly ambitious. No lore that obscures the real portfolio.

## Opening (0:00–0:20) — SIGNAL
**On-screen label:** `PERSONAL PORTFOLIO / 2026`
**Headline:** `Abhishek Kumar Paswan`
**Subhead:** `Full-Stack & AI Engineer` 
**Copy:** `I build intelligent products end-to-end — from retrieval systems and APIs to polished interfaces.`
**CTA:** `Enter the story` / secondary `Explore freely`
**Scene:** Deep space with a central luminous point and sparse constellation lines. Name anchors at center-left; slow parallax. Camera glides toward the first point on scroll/CTA.

## Origin (0:20–0:40) — ORIGIN
**Headline:** `Strong foundations. Curious by design.`
**Copy:** `MCA at NIT Kurukshetra, after a B.Sc. in Computer Science at the University of Calcutta. I bring core CS fundamentals into every product I build.`
**Data:** education timeline and CGPAs (use JSON values; flag conflict for confirmation).
**Scene:** A path of two orbiting markers, 2021–24 then 2024–27. As each comes into focus, institution and degree appear in a DOM overlay. Camera follows the timeline.

## Craft (0:40–1:05) — CRAFT
**Headline:** `From data structures to data products.`
**Copy:** `My toolkit spans algorithms, backend systems, databases, modern frontend, and applied AI.`
**Data:** skill groups from JSON.
**Scene:** Constellation of skill nodes; clusters for Languages, Core CS, Databases, Frameworks, AI/ML, Tools. Hover/tap reveals details. Selected skills draw lines toward projects that use them. DOM list provides equivalent access.

## Build (1:05–1:50) — THINGS I BUILD
**Headline:** `Ideas are only useful when they ship.`
Present three portals in a deliberate sequence; each gets a concise summary, 3 key highlights, tech chips, GitHub button, and live demo only when a confirmed URL exists.
1. **ResumeX:** `RAG meets the job search.` Emphasize hybrid retrieval (dense vectors + BM25 + tech boosts), ATS analysis, and builder.
2. **CANW:** `Notes that turn into next steps.` Emphasize note CRUD/sharing, AI summaries/action items, dashboard, microservice architecture.
3. **Bravyn:** `A storefront built end-to-end.` Emphasize auth, cart/wishlist/checkout, Mongo schemas, search/filter/pagination.
**Scene:** Project portals (not generic cards) arranged in a slow arc; each opens an HTML detail panel. Avoid placing project claims not present in JSON or verified repo.

## Proof (1:50–2:10) — PROOF OF WORK
**Headline:** `Practice makes precision.`
**Data:** `500+` LeetCode problems, `1600+` contest rating, `18+` rated contests; Event Head, Mexperts Technical Society, Jul–Dec 2025.
**Scene:** Three metric nodes pulse once, then settle. Leadership appears as a timeline marker. Do not imply award/placement.

## Toolkit (2:10–2:20) — QUALITY BAR
**Headline:** `The tools behind the craft.`
**Copy:** `A few agent skills and references I use to raise the bar for design, interaction, and testing.`
List emilkowalski/skills, impeccable, taste-skill, playwright-skill. Clearly say these are third-party tools/repos, not projects authored by Abhishek. Scene: small satellites around the core constellation; this beat is brief and skippable.

## Contact (2:20–2:40) — NEXT CHAPTER
**Headline:** `Let's build something intelligent.`
**Copy:** `Open to software and product engineering roles, and thoughtful collaborations.`
**Actions:** `Email Abhishek` (mailto), phone, GitHub, LinkedIn/LeetCode only after URL confirmation, resume download only when hosted. Add a final `Replay story` affordance.
**Scene:** Camera eases back to reveal the full constellation. Warm accent point marks the contact CTA.

## Story controls & transitions
- Scroll is the primary timeline; `Enter the story` starts at Chapter 0 and gently enables scroll prompt.
- 0.6–1.2s camera transitions between beats; never block scrolling while a transition completes.
- Chapter indicator reflects current section; clicking navigates with smooth scroll unless reduced motion.
- Provide previous/next chapter controls for keyboard and touch.
- `Skip story` jumps to semantic DOM content/contact without waiting for animation.
- State must be deterministic on reload/deep link; honor URL hash and restore appropriate chapter.
- No automatically looping camera, no forced sequence, no audio dependency.

## Copy rules
Use concise, accurate copy. Do not invent project usage, user numbers, revenue, awards, employers, or production scale. Avoid claiming the four tools are owned projects. Source all names, stats, URLs from `01-portfolio-data.json`.
