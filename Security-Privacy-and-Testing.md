# Security, Privacy and Testing

## Layered Content Security Policy (`next.config.js` & `middleware.ts`)

1. **Production `'unsafe-eval'` Removal**: `next.config.js` permits `'unsafe-eval'` strictly when `NODE_ENV === "development"` (for Next.js dev Fast Refresh) and removes it completely from production responses.
2. **Tightened Directives**: All routes set `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and explicit `frame-src` allowlists for companion live embeds.
3. **Dynamic `/brief/*` Isolation**: `middleware.ts` matches both `/[locale]/brief/*` and `as-needed` unprefixed `/brief/*` paths, attaching per-request cryptographic nonces (`x-request-nonce`), `x-csp-layer: dynamic-brief`, and `Cache-Control: private, no-store` while leaving static SSG layouts untouched.

## Zero-PII Telemetry & Abuse Controls

- **Anonymous RUM (`app/api/vitals/route.ts`)**: Enforces `VitalsBeaconSchema` (`.strict()`) accepting only enum `metric` (`LCP`, `INP`, `CLS`, `FCP`, `TTFB`, `INTERACTION`), bounded numeric `value`, and enum `routeGroup` / `interactionTarget`. Any arbitrary key (email, userAgent, custom strings) returns `400`.
- **Contact & Matching Limits**: `app/api/contact/route.ts` applies honeypot checks, Zod validation, and `3 req / 10 min` IP-hash rate limiting; `app/api/ai/match/route.ts` enforces `20 req / hr` rate limiting and client-side PII redaction before dispatch.

## Verification Pipeline

Every push and PR runs `.github/workflows/ci.yml`:
1. **`quality (Node 22, ubuntu-24.04)`**:
   - `pnpm typecheck` (`tsc --noEmit`)
   - `pnpm lint` (`eslint .`)
   - `pnpm check:claims` (banned-claims gate over `src/`, `app/`, `content/`, `public/` incl. SVG, plus blog dates against each post's first commit; the job checks out full history for this)
   - `pnpm test:ci` (`58` files / `266` Vitest unit & RTL tests)
   - `pnpm automation:check` (`content:validate` + `proof:validate` across `92` entries)
   - `pnpm media:check` (`7.41 MB <= 12.00 MB`)
   - `pnpm build && pnpm budget:check` (`137` pages, `<= 68 kB gz` App CSS, `0` Three leaks)
2. **`e2e` (Chromium Playwright)**:
   - Full public & unlisted route crawl (`e2e/crawler.spec.ts`)
   - WCAG 2.1 AA automated Axe audits in Light, Dark, and `375x812` viewports (`e2e/a11y.spec.ts`)
   - Feature specs (`simulators.spec.ts`, `v37`–`v39`, `v42`–`v45`) validating `0` `securitypolicyviolation` events, A4 QR critique PDFs, BM25 hydration, and WebGL silent fallback.
