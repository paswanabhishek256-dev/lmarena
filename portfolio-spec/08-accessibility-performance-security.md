# 08 — Accessibility, Performance & Security

## Accessibility (WCAG 2.1 AA target)
- Semantic landmarks: header, nav, main, sections, footer. One H1; ordered heading levels.
- Skip link first in DOM. Every chapter has a stable heading and anchor.
- All canvas interactions have named HTML controls. Use buttons for actions and links for navigation.
- Visible focus indicators with sufficient contrast; logical focus order; no keyboard traps. Dialog traps focus only while open and restores it on close.
- Contrast ≥4.5:1 normal text / ≥3:1 large text and UI boundaries. Never communicate state by color alone.
- Respect `prefers-reduced-motion`; no flashing/strobing; avoid parallax for reduced-motion users.
- Screen-reader status announcements for mode changes, selected nodes, copied email, and WebGL fallback; avoid announcing every scroll tick.
- Target touch areas ≥44×44 CSS px. Do not require hover; tap and keyboard must reveal equivalent details.
- Provide a DOM text alternative for all important visual relationships / 3D content.
- Test with keyboard only, VoiceOver or NVDA, 200% zoom, high contrast and reduced motion.

## Performance budgets (production, mid-range mobile / 4G)
- Lighthouse: Performance ≥90, Accessibility ≥95, Best Practices ≥95, SEO ≥95 as goals (3D may require tuning; do not accept avoidable regressions).
- LCP ≤2.5s, CLS ≤0.1, INP ≤200ms (field targets), initial JS ideally ≤200KB gzipped excluding lazy 3D chunk.
- Initial viewport should paint the HTML hero before loading Three.js. Lazy-load 3D and below-fold assets.
- Keep initial canvas DPR ≤1.5 on mobile, ≤2 desktop. Lower scene complexity on battery-constrained/low-tier devices.
- Compress and size assets; avoid unnecessary video, giant textures, heavy model downloads and unbounded particle counts.
- Use `next/image`, modern formats (AVIF/WebP), explicit dimensions, font subsets, preload only the critical font.
- Profile memory/GPU on actual mobile hardware. Dispose geometries, materials, textures and event listeners.
- Avoid layout shifts from fonts, canvas, dialogs and chapter transitions; reserve canvas dimensions.

## Security & privacy
- No API keys, private data, contact submissions or analytics credentials in client code.
- No contact form unless a trusted endpoint, validation, abuse protection and privacy policy are configured.
- External links use `rel="noopener noreferrer"` for new tabs; clearly indicate external navigation where needed.
- Sanitize any future rich text; render data as text, not raw HTML.
- Set restrictive CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and a suitable `Permissions-Policy`; permit only needed self-hosted resources.
- No analytics/cookies by default. If added, obtain owner approval, document it, and provide consent controls where legally required.
- Ensure resume PDF does not expose sensitive details beyond what the owner intends to publish. Phone number is present in the source data; owner may choose to omit it publicly.

## Compatibility & resilience
- Test current Chrome, Firefox, Safari, Edge; iOS Safari and Android Chrome.
- No-WebGL and context-lost fallback; no-JS content path; offline/network failure does not blank the page.
- Avoid autoplay media. If any sound is added, explicit opt-in, mute control, and no sound required to understand the story.
