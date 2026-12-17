**English** · [简体中文](Security-Privacy-and-Testing-zh)

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/security-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/security-en-light.png" alt="Security, Privacy and Testing" width="880"></picture>

## Response headers and Content Security Policy

`next.config.js` sets the headers for every route:

- **CSP:** `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`, and an allowlist for `frame-src`. `'unsafe-eval'` is added to `script-src` only in development, where Next.js needs it for Fast Refresh.
- **Other headers:** `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` and `Strict-Transport-Security`.

`/brief/*` pages are generated per request. For them, `middleware.ts` adds a fresh nonce on each request (`x-nonce`), marks the response `x-csp-layer: dynamic-brief`, and sets `Cache-Control: private, no-store`. Other pages are left as they are.

## What the telemetry endpoints accept

The telemetry endpoints collect no personal data. Each one validates its input with a strict Zod schema and rejects anything else.

| Endpoint | Accepts | Also |
|---|---|---|
| `/api/vitals` | A metric name from a fixed list (LCP, INP, CLS, FCP, TTFB, interaction), a number, and a route group from a fixed list. Since v7.1, optional attribution: a CSS selector, a script URL without query string, and timing phases. | Requests from bots and automated browsers are dropped. Selectors and URLs that do not match the expected shape are dropped. |
| `/api/errors` | An error message, the top stack frame and a route group. | Bodies over the size limit get `413`. Messages are scrubbed in the browser and again on the server: query strings, email addresses, tokens and long hex or base64 runs are removed. Errors from browser extensions are ignored. Each page sends at most five reports. |

Both endpoints keep their data in Upstash for 31 days (the dashboards show the last 30), with a cap on how much is stored each day. Without Upstash, they keep it in memory. The [Measurement](Measurement) page shows how the data is used.

The `/lab` page shows scrubbed error messages and selectors in public. There is no per-IP rate limit on these two endpoints, so anyone could post strings that pass the scrubbing. Adding one would mean storing a hashed IP address; that decision is still open.

## Other limits

- **Contact form:** a hidden honeypot field, Zod validation, and at most 3 messages per IP address per 10 minutes.
- **AI search and critique:** a shared limit of 20 requests per hour per IP address, and input scrubbing before anything is sent on.
- **MCP endpoint (`/api/mcp`):** 40 requests per hour per IP address.

## Test suites

<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-light.webp" width="880" alt="How a change gets in. Read: types, lint and unused code, plus the size of every picture and style sheet. Test: unit tests, then the whole site in a real browser. Measure: accessibility on every page, speed on six, and the size of each route. Publish: merged to master and live on lewisdong.com. One failure stops it."></picture>

| Suite | Tool | Size on 17 Dec 2026 |
|---|---|---|
| Unit and component | Vitest 4 with Testing Library, coverage through v8 | 1,185 tests in 109 files |
| End-to-end on the production build | Playwright, Chromium, 4 workers | 589 tests in 53 spec files |
| Screenshots | Playwright (`visual.yml`), compared with committed baselines | 48: 12 pages, light and dark, 390 and 1440 px wide |
| End-to-end, nightly | Playwright, WebKit (`webkit.yml`) | same specs |
| Accessibility | axe-core: whole-site report plus feature specs | see [Design System and Accessibility](Design-System-and-Accessibility) |
| Performance | Lighthouse 12, mobile, against a committed baseline | see [Measurement](Measurement) |

The [README](https://github.com/LewisSwan24/LewisPortfolio#how-a-change-gets-in) lists every CI check, and shows which ones block a pull request.
