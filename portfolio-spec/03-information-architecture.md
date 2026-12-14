# 03 — Information Architecture & Route Map

## Product shape
One-page, scroll-driven portfolio with chapter anchors (`#signal`, `#origin`, etc.), a persistent chapter indicator, and a toggle between **Story** and **Explore**. Optional deep-link modal routes are acceptable; avoid separate pages unless needed for project detail.

## Chapter sequence
| # | Anchor | Chapter | Visitor learns | Primary interaction |
|---|---|---|---|---|
| 0 | `#signal` | Signal / Hero | Name, role, core value proposition | Enter story / Explore constellation |
| 1 | `#origin` | Origin | MCA, NIT Kurukshetra, foundations | Follow a 3D timeline / orbit education nodes |
| 2 | `#craft` | Craft | Languages, systems, AI skills | Skills form connected constellation; hover/tap details |
| 3 | `#build` | Things I Build | ResumeX, CANW, Bravyn | Select one of three project portals; open detail panel |
| 4 | `#proof` | Proof of Work | DSA stats, contests, leadership | Milestone nodes pulse; stats count up once (no reduced-motion) |
| 5 | `#toolkit` | Quality Bar | Four third-party agent-skill repos, clearly labeled as tools used | Click through to GitHub; compact horizontal/vertical list |
| 6 | `#contact` | Next Chapter | Email, phone, social links, resume | Copy email, mailto, social outbound links |

## Global chrome
- **Top-left:** small monogram / name mark; click returns to `#signal`.
- **Top-right:** `STORY / EXPLORE` mode switch and sound toggle only if sound is introduced (default muted/off; preferably no sound).
- **Side rail (desktop):** chapter dots with labels on hover/focus and current progress state. On mobile, compact bottom progress rail or top chapter pill.
- **Bottom corner:** `Skip to content` / `Skip story` link, plus `3D: ON / 2D` status control if capability permits.
- **Global:** keyboard help overlay (press `?`), closeable with Escape.

## Navigation behavior
- Scroll progresses the story and camera; use IntersectionObserver/ScrollTrigger with section thresholds. Maintain real semantic sections in DOM.
- Chapter dots, keyboard shortcuts, and `Explore` mode can navigate without scroll. Update URL hash (history replace/push carefully; back button should remain useful).
- `Explore` mode unlocks orbit/pan and clickable node navigation; show a clear `Return to story` affordance. Never trap the user in 3D.
- Project detail is a DOM dialog/drawer with focus management, Escape to close, and a project-specific deep link (optional).
- Include a visible "Skip to main content" link and a conventional footer/legal/contact fallback.

## Content order and density
Keep each story beat to: one short chapter label, a strong headline, 1–3 concise paragraphs/bullets, one interaction, one next/previous cue. Long technical project bullets belong inside expandable project details, not in the primary story.

## SEO / no-JS fallback
Server-render all meaningful text. Each chapter is a semantic `<section aria-labelledby>`. Provide page metadata (title, description, OG image), canonical URL placeholder, Person JSON-LD, and crawlable outbound links. With JS disabled, show a polished linear portfolio, not a blank canvas.
