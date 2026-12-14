# 05 — 3D Scene & Interaction Specification

## Recommended world model
A single persistent WebGL canvas (`<Canvas>` in React Three Fiber) behind semantic DOM chapters. One scene graph, with camera and node positions interpolated from chapter progress. Avoid mounting a new heavy scene per section.

### Scene entities
- **Starfield:** instanced points / sprites, static or very slow drift; density adapts to performance tier.
- **Constellation nodes:** instanced or lightweight spheres with emissive material; groups map to skill categories, project portals, education and milestones.
- **Connections:** thin, low-opacity lines connecting skills to relevant projects; render only nearby/selected edges on mobile.
- **Project portals:** 3 distinct illuminated frames or apertures with live screenshot texture only where an authorized image exists. Hover/focus = glow; selection opens accessible DOM detail.
- **Timeline path:** a subtle curve/sequence of markers for education and leadership.
- **Camera:** perspective camera with damping. Story camera positions/targets keyed to chapter progress; Explore mode permits controlled orbit.

## Interaction contracts
| Input | Story mode | Explore mode | Accessibility equivalent |
|---|---|---|---|
| Vertical scroll | Advance camera/chapters | Scroll DOM normally; scene remains interactive | Semantic chapter navigation |
| Mouse drag | Optional subtle parallax only | Orbit around bounded constellation | Buttons for rotate/reset; don't require drag |
| Touch drag | Native scroll | One-finger orbit only after explicit Explore activation; two-finger page scroll | Tap-select nodes; visible controls |
| Hover | Reveal node label / soft glow | Same | `:focus-visible` and tap reveal same information |
| Click / tap | Select node / open detail | Select node / open detail | Real button/link with name and role |
| Keyboard | Tab/Shift+Tab; arrows can navigate chapters when focus is on rail | Tab through nodes; Escape closes detail | Full DOM pathway |
| Escape | Close overlays/dialogs | Exit modal/keyboard help | Standard behavior |
| `?` | Show keyboard help | Same | Help button also visible |

## Camera and state
- Keep `camera.position` and `lookAt` targets in a chapter config table; interpolate with `THREE.MathUtils.damp` or GSAP.
- Clamp camera in Explore mode; `Reset view` is always visible.
- Use a single source of truth for active chapter, selected node, mode, and reduced-motion state (small Zustand store or React context).
- Avoid scroll hijacking. Native scroll remains the source of truth; ScrollTrigger can observe but must not lock the page.
- Node selection updates the URL hash or a query state and opens DOM detail; browser back closes detail before leaving the page.

## Performance tiers
- **High:** full star field, subtle bloom, all relationship lines, optional depth of field.
- **Medium:** fewer particles, no DoF, reduced bloom, fewer active lines.
- **Low/mobile:** simplified geometry/materials, static stars, no post-processing, limited shadows, smaller render scale.
- Detect WebGL support and device constraints; allow manual `2D` mode. Do not assume WebGL2 works on every target.

## Failure & fallback behavior
- If WebGL context creation fails, GPU is lost, or the user requests 2D, hide canvas and display an inline SVG/CSS constellation or tasteful static backdrop. Keep chapter content and interactions intact.
- Listen to `webglcontextlost`/restore where practical; show a short status message and switch to fallback rather than a blank canvas.
- `prefers-reduced-motion` disables camera travel, auto-rotation, floating motion, and count-up animations. Use static scene and immediate state changes.

## Technical guardrails
- Import 3D scene lazily (`next/dynamic`, `ssr: false`) after initial content paints. Preload only essential assets.
- Use instancing for repeated geometry, compressed textures (KTX2/WebP), compressed models (Draco if GLTF), dispose resources, avoid per-frame React state updates.
- Use `useFrame` for direct Three.js mutations; keep render loop demand-driven (`frameloop="demand"`) when scene is static.
- Avoid excessive transparent layers and overdraw. Limit DPR (e.g. max 1.5 mobile, 2 desktop) and cap post-processing.
- Provide an explicit static screenshot/scene fallback for crawlers and no-JS.
