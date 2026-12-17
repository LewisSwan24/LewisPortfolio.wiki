**English** · [简体中文](Architecture-and-Performance-zh)

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/architecture-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/architecture-en-light.png" alt="Architecture and Performance" width="880"></picture>

## Rendering

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/flow-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/flow-en-light.png" alt="Case text goes to the server, which turns it into HTML for the visitor. Three.js views, search suggestions and /llms.txt are fetched later, only when needed." width="880"></picture>

- Public pages are React Server Components. `generateStaticParams()` lists them for the build, but most are still rendered when a visitor asks for them. On 14 Dec 2026, `/lab/system` was the only page on the live site served ready-made.
- English is served without a prefix (`/projects`) and Chinese under `/zh` (`/zh/projects`), through next-intl.
- Case-study text lives in typed modules under `src/data/cases/`, not in the message files. The client receives only the interface strings it uses.
- Search suggestions and `/llms.txt` are static routes (`force-static`). They are fetched when needed instead of being bundled into every page.
- Fonts are self-hosted (`app/fonts/`: Lexend, Shantell Sans, ZCOOL KuaiLe and Geist Mono, under the SIL Open Font License), so a build does not depend on Google Fonts. ZCOOL KuaiLe is cut down to the characters used in Chinese page titles. All other Chinese text uses the visitor's system fonts.

## Keeping heavy code off the page

- **Three.js.** The 3D views first render an SVG version on the server, with keyboard-accessible controls. The WebGL version (`SpecimenAxisWebGL`, `HardwareFieldWebGL`) loads with `next/dynamic(..., { ssr: false })` only when the element scrolls into view and the browser supports WebGL2. A budget check fails the build if Three.js code ends up in a route chunk.
- **GSAP.** One shared setup (`src/lib/motion/gsap.ts`) is used by the components that animate. Each animation is cleaned up when its component unmounts, and nothing animates when the visitor prefers reduced motion. Case pages reveal their sections with CSS only.

## Ceilings

`pnpm budget:check` reads `.next/static` after every build in CI and fails the build if any ceiling is exceeded.

| Ceiling | Limit (gzip) | 16 Dec 2026 |
|---|---|---|
| Largest shared JS chunk | 70 kB | 67.3 kB |
| Largest lazy 3D chunk | 160 kB | 82.4 kB |
| Largest route chunk | 22 kB | 19.1 kB (`/lab`) |
| App CSS | 68 kB | 47.6 kB |
| All CSS, including fonts | 98 kB | 48.1 kB |
| Three.js inside a route chunk | 0 | 0 |

`pnpm media:check` limits images and video under `public/projects/` to 12 MB in total. They came to 10.76 MB on 16 Dec 2026, after three new cases.

Since v7.1 the same step also records every route's size, so a pull request shows how each route changed against master. See [Measurement](Measurement#bundle-size-per-route).
