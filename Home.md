# LewisPortfolio Engineering Wiki

Welcome to the architecture and engineering reference for **[lewisdong.vercel.app](https://lewisdong.vercel.app)** (`v4.5`), a bilingual (`en` / `zh`) Interaction Design & Design Engineering studio log built on **Next.js 15 App Router**, **React 19**, **TypeScript 5.7**, **Tailwind CSS v4**, **Three.js**, **GSAP 3**, **Zod 4**, and **next-intl**.

## Core Guides

1. **[[Architecture and Performance|Architecture-and-Performance]]** — Static SSG protection across 77 generated pages, lazy WebGL chunk isolation, `check-bundle-budget.mjs` limits, and media pipeline budgets (`7.76 MB <= 12.00 MB`).
2. **[[Case Registry and Evidence Model|Case-Registry-and-Evidence-Model]]** — Zod-validated case schemas (`6 listed + 8 unlisted`), `DesignDecisionTradeoffSchema`, grounded BM25 rationale matching without LLM hallucination, `/llms.txt`, and static A4 critique PDFs.
3. **[[Design System and WCAG AAA|Design-System-and-WCAG-AAA]]** — Swiss Editorial Warm Bone White & Deep Charcoal tokens, mathematical `>= 7.0:1` WCAG AAA contrast calibration, 12-column asymmetric grids, and native top-layer `<dialog>` primitives.
4. **[[Security, Privacy and Testing|Security-Privacy-and-Testing]]** — Layered CSP removing `'unsafe-eval'`, per-request nonce isolation on `/brief/*`, zero-PII strict-enum RUM telemetry (`/api/vitals`), and the `205`-unit + Chromium Playwright + Axe QA gate.

## Quick Links

- Production Deployment: <https://lewisdong.vercel.app>
- Case Studies: `/en/projects` · `/zh/projects`
- Design Token & Telemetry Workbench: `/en/lab`
- Hiring Dossier & JD Matcher: `/en/hire`
- Interactive A4 Critique Print Studio: `/en/brief/print`
