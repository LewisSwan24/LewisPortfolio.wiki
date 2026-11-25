# Architecture and Performance

## Rendering Boundaries & SSG Protection

All primary public routes (`/`, `/projects`, `/projects/[slug]`, `/about`, `/lab`, `/hire`, `/resume`, `/contact`, `/blog`, `/blog/[slug]`) are built as **Server Components** with `generateStaticParams()`, generating **`137/137`** static outputs (`● (SSG)` / `○ (Static)`).

Key architectural constraints:
- **Zero `headers()` in Root/Locale Layouts**: Neither `app/layout.tsx` nor `app/[locale]/layout.tsx` invokes `headers()`, preventing automatic de-optimization of static routes into dynamic SSR.
- **Lean `next-intl` Client Payload**: Case study narratives live in TypeScript registry modules (`src/data/cases/*.ts`) rather than `src/messages/{en,zh}.json`. `NextIntlClientProvider` forwards only the 13 client UI namespaces required in interactive leaves.
- **Static JSON Endpoints**: Search autocomplete (`cmdk`) and machine-readable indexing read `force-static` `/search-index/{en,zh}` and `/llms.txt` instead of shipping raw search indexes inside the shared layout JS chunk.

## Lazy Three.js & GSAP Isolation

- **Three.js Specimen Kernel (`src/components/three/`)**: `SpecimenAxisCanvas` and `HardwareFieldCanvas` render an immediate `0ms` SSR SVG coordinate frame with keyboard-accessible pills and detail cards. `SpecimenAxisWebGL` is loaded via `next/dynamic(..., { ssr: false })` only when visible via `IntersectionObserver` and WebGL2 capability detection passes.
- **Scoped GSAP (`src/lib/motion/gsap.ts`)**: `framer-motion` is removed across the codebase. Interactive decks and `/lab` motion sandboxes bind GSAP through `useGsapContext` cleanup with explicit `prefers-reduced-motion` gating.

## Automated Bundle & Media Ceilings

After every production build, `pnpm budget:check` (`scripts/check-bundle-budget.mjs`) inspects `.next/static`:

| Budget Gate | Hard Ceiling | Latest Measured (`v6.2.0`, 2026-11-25) |
|---|---|---|
| Largest standard JS chunk | `<= 70 kB gz` | `67.3 kB gz` |
| Largest lazy 3D WebGL chunk | `<= 160 kB gz` | `82.4 kB gz` |
| Largest App route chunk | `<= 22 kB gz` | `15.3 kB gz` |
| Authored App/UI CSS | `<= 68 kB gz` | `39.3 kB gz` |
| Total CSS (incl. fonts) | `<= 98 kB gz` | `40.3 kB gz` |
| Three.js leak into `chunks/app/` | `0 chunks` | `0 chunks` |

Project media assets under `public/projects/**` are gated by `pnpm media:check` (`scripts/optimize-media.mjs --check`, `sharp` + `ffmpeg`), currently totaling **`7.41 MB`** against a **`12.00 MB`** ceiling.
