# Asset Manifest

## Goal
A build agent should not assume that assets exist. Source, create or intentionally omit each asset. Keep this folder's source files license-safe; optimize before adding to `public/assets/`.

## Required / recommended assets
| Asset | Status | Guidance |
|---|---|---|
| Portrait / headshot | **TODO — optional** | Only use if Abhishek supplies an approved photo. Do not scrape or invent a realistic portrait. Can omit entirely; the 3D identity mark is enough. |
| Project screenshots | **TODO — recommended** | Capture from the actual public project apps/repo README after verifying access. Use 1–2 screenshots per project, crop consistently, redact personal data, and confirm rights. If unavailable, create abstract branded portal art. |
| Resume PDF | **Provided locally, not yet approved for public hosting** | Source: `uploads/Accenture (1).pdf`. Review for private details and confirm before publishing. Never assume the local file is a deployable URL. |
| Favicon / app icon | **TODO** | Create a simple monogram `AK` or constellation mark; provide SVG plus 32×32 and 180×180 raster variants. |
| Open Graph image | **TODO** | 1200×630 branded preview using name, role and restrained constellation motif; no external fonts required at runtime. |
| 3D models | **Not required** | Prefer procedural Three.js geometry (nodes, lines, portals). If a model is used, use GLB, compress with Draco/Meshopt, and record source/license. |
| Fonts | **Use next/font** | Self-host via `next/font` (e.g. Geist/Inter, Space Grotesk); comply with font license. Do not load remote font CDNs in the in-app preview. |
| Technology icons | **Optional** | Use text labels as baseline. If used, source from Simple Icons or equivalent and retain license/attribution as required. |

## Project image conventions
- `public/assets/projects/resumex-01.webp`
- `public/assets/projects/canw-01.webp`
- `public/assets/projects/bravyn-01.webp`
- Provide descriptive alt text in component data; decorative scene textures use empty alt / `aria-hidden`.
- Export at 2× display size, target <200 KB each where practical, and set intrinsic width/height.

## 3D/static fallback assets
- Starfield and node geometry should be generated procedurally; no large background image needed.
- Optional static fallback may be an inline SVG constellation or CSS-generated dots. It must render without network access.
- Use a `public/assets/scene/` directory only if optimized environment maps/textures are required; document dimensions, format and license.

## Licenses and provenance
Every third-party image, icon, font, model, or sound must have recorded source URL, license and attribution requirements in the project README or a `THIRD_PARTY_NOTICES.md`. Prefer original, owner-provided or permissively licensed assets. Do not hotlink remote image URLs in production.
