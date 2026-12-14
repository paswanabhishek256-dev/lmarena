# 07 — Component & Content Plan

## Component contracts

### `StoryShell`
Owns active chapter and display mode (`story | explore | fallback`); renders the canvas behind DOM content. Must remain usable if canvas never loads.

### `PortfolioCanvas` (client-only)
Loads R3F scene lazily. Props: `activeChapter`, `selectedNodeId`, `mode`, `reducedMotion`, `qualityTier`. Emits node-selection and scene-status events. No text content essential to comprehension lives only inside WebGL.

### `ChapterRail`
Renders chapter labels/anchors from `chapter-config.ts`; current chapter indicated with `aria-current="step"`; keyboard arrow navigation; mobile alternative is compact and non-obstructive.

### `ChapterSection`
Receives chapter ID/title/children and renders semantic `<section>` with heading ID, scroll margin, and stable anchor. Avoid animation wrappers that remove text from the accessibility tree.

### `ProjectPortal`
Renders each project from JSON as an interactive 3D object and a DOM button/summary. Do not make a canvas mesh the only interactive control.

### `ProjectDialog`
Accessible dialog/drawer with `aria-labelledby`, focus trap, Escape handling, focus restoration, project summary, verified highlights, technology list, GitHub link and optional confirmed live link. Use `<dialog>` or an accessible library.

### `SkillCluster`
Renders the 3D cluster and an equivalent grouped DOM list. Selecting a skill highlights connected project nodes; no skill should be hidden behind hover-only interaction.

### `ContactPanel`
Email, phone, GitHub and confirmed social links, copy-email button with feedback, resume link only when available. Include accessible labels and focus state.

### `CapabilityController`
Detects WebGL and reduced motion, offers manual 2D mode, sets quality tier, and reports failure without unmounting content.

## Content presentation rules
- Headline, role, summary, all projects, skills, education, achievements and position are included and crawlable.
- Main story copy is concise; deeper detail expands in dialogs.
- Show only a live demo link when JSON contains a real confirmed URL. Do not expose `TODO` text to visitors.
- Tech tags should be readable text, not only logos.
- Every metric has a label and context (e.g. `500+ LeetCode problems`), not a bare number.
- Project details retain all accurate highlights from JSON, but shorten for the story view.
- Agent skills section is clearly marked `Tools and references I use` and visually distinct from `Things I built`.

## Content states
- Missing LeetCode / LinkedIn URL: hide link or show a non-clickable `Profile link coming soon` only if owner requests it.
- Missing screenshot: use designed fallback art, never a broken `<img>`.
- Missing resume URL: omit resume download CTA; do not link directly to local source PDF.
- Reduced motion: same text and functionality; no progress depends on animation completing.
- WebGL unavailable: scene becomes static/2D, and each chapter remains fully readable.
