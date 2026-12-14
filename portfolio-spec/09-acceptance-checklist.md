# 09 — Acceptance Checklist

The build is accepted only when all critical items are checked and the owner has reviewed unresolved data.

## Content accuracy
- [ ] Name, role, email and phone match `01-portfolio-data.json` (owner confirms phone is public).
- [ ] Resolve CGPA mismatch (8.97 in education vs 8.89 in summary) and update JSON.
- [ ] Confirm GitHub profile URL; confirm LinkedIn and LeetCode URLs or omit them.
- [ ] Confirm which live demo links work; add verified CANW/Bravyn links only when provided.
- [ ] Resume download is hosted intentionally and reviewed for privacy, or omitted.
- [ ] All three projects use accurate summaries, highlights and GitHub URLs; no unsupported claims.
- [ ] Four third-party agent-skill repos are labeled as tools/references, never as Abhishek-authored projects.
- [ ] Skills and achievements are present and correctly labeled; no fabricated awards, employers or metrics.

## Experience & design
- [ ] The site tells a coherent story from identity → foundations → skills → projects → proof → contact.
- [ ] A visitor can reach contact information within 2–3 minutes or skip directly.
- [ ] 3D constellation/portals meaningfully reinforce the narrative; scene feels polished, not a generic card grid.
- [ ] Story mode scroll/camera choreography works without locking or hijacking native scroll.
- [ ] Explore mode allows controlled inspection and has a visible reset/return-to-story control.
- [ ] Chapter rail, deep links, back button and replay behavior work consistently.
- [ ] Desktop, tablet and mobile layouts are intentionally designed; touch controls are reliable.
- [ ] No broken images, dead buttons, placeholder text, or console errors in production.

## Accessibility
- [ ] Keyboard-only traversal reaches all actions and chapters; focus is visible and sensible.
- [ ] Reduced-motion mode disables camera flight, floating particles, auto-rotation and count-up effects.
- [ ] No-WebGL mode presents complete content and functional 2D navigation.
- [ ] Canvas content has a DOM equivalent; hover-only information is avoided.
- [ ] Dialog focus, Escape close, focus restoration and screen-reader labels are correct.
- [ ] WCAG AA color contrast and 44px touch target checks pass.
- [ ] Screen reader, 200% zoom, high contrast and mobile assistive technology smoke tests complete.

## Performance & SEO
- [ ] SSR delivers readable hero and chapter content before the 3D bundle.
- [ ] Lighthouse on production: Perf ≥90, A11y ≥95, Best Practices ≥95, SEO ≥95 (document any justified exception).
- [ ] LCP ≤2.5s and CLS ≤0.1 on representative mobile test; 3D assets lazy-loaded/compressed.
- [ ] Metadata, canonical URL, social preview image, favicon and Person structured data configured.
- [ ] Custom domain and HTTPS verified; no secrets or private keys in client bundle.

## Testing & handoff
- [ ] Playwright tests cover chapter navigation, project dialog, outbound links, mobile, reduced motion, keyboard and fallback.
- [ ] Browser checks pass in Chrome, Firefox, Safari and Edge; iOS Safari / Android Chrome smoke-tested.
- [ ] Build, lint, type-check and tests pass in CI.
- [ ] README explains local setup, scripts, content editing, deployment and performance controls.
- [ ] Owner signs off on visual direction and all public contact details before production launch.
