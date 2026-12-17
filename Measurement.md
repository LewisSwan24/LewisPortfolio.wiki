**English** · [简体中文](Measurement-zh)

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/measurement-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/measurement-en-light.png" alt="Measurement" width="880"></picture>

v7.1 added a measurement base: what real visitors experience, why, what breaks, and whether a change made the site slower, heavier or less accessible. This page covers each part and where to find it.

## Field data (Core Web Vitals)

- **Collection.** The browser reports LCP, INP, CLS, FCP and TTFB with the attribution build of `web-vitals` 5. Reports go to `/api/vitals` with `sendBeacon`, or `fetch` with `keepalive` when `sendBeacon` is unavailable. Automated browsers (`navigator.webdriver`) send nothing. The server also drops requests whose user agent looks like a bot or a script.
- **Storage.** Upstash Redis, one list per day, metric and route group. Each list keeps the latest 2,000 values (500 for attribution) and is kept for 31 days.
- **Dashboard.** [`/lab`](https://lewisdong.com/lab) shows the 75th percentile of each metric for each route group, rated good, needs improvement or poor. It also shows a 30-day daily trend.

## Why a page was slow (attribution)

When a value is slow, the report also says why. The server checks the shape of each field and drops anything that does not fit.

| Metric | What is recorded |
|---|---|
| LCP | The element, as a short CSS selector, and the four phases: time to first byte, resource load delay, resource load time, render delay. |
| INP | The element interacted with, pointer or keyboard, the three phases (input delay, processing, presentation delay), and the script that ran longest. The script is recorded as host and path only. |
| CLS | The element that moved the most, and the size of its shift. |

`/lab` lists the most common causes per metric (top five, poor ratings first). For LCP it marks the largest phase.

## Client errors

- **Collection.** Uncaught errors, unhandled promise rejections and errors caught by React error boundaries go to `/api/errors`. Each page sends at most five, and duplicates are dropped.
- **Scrubbing.** Messages are scrubbed in the browser and again on the server. See [Security, Privacy and Testing](Security-Privacy-and-Testing).
- **Storage.** Errors are counted per day by fingerprint, with one sample message kept for each.
- **Dashboard.** `/lab` shows daily totals and the most frequent errors per route group.

## Lighthouse on pull requests

The `lighthouse` job in `ci.yml` runs on every pull request. It measures six pages on its own `next start`, with mobile settings: `/`, `/projects`, `/projects/walkie`, `/zh/projects/maze`, `/lab` and `/hire`. Each page gets one warm-up run, then three measured runs, and the median is kept.

**The baseline.** The medians are compared with `scripts/lighthouse-baseline.json`. The baseline was built from seven CI runs on 29 Nov 2026.

- **Metrics** come from the newest run.
- **Each tolerance** is the largest of:
  - twice the spread of that page's medians across the runs;
  - a floor: score 3 points, LCP 250 ms, TBT 50 ms, CLS 0.02, total bytes 3%, JS bytes 2%;
  - the previous baseline's tolerance.

A page that is worse than its baseline by more than its tolerance fails the pull request.

**When a slowdown is intended,** update the baseline in the same pull request:

```bash
gh run download <run-id> -n lighthouse-report -D lh/<run-id>
pnpm lighthouse:baseline --from lh
git add scripts/lighthouse-baseline.json
```

The new metrics come from that run. Tolerances never shrink unless `--fresh` is passed.

## Bundle size per route

- `pnpm budget:check --json bundle-stats/bundle-stats.json` records the gzipped size of every route chunk, plus total JS and CSS. Content hashes are removed from chunk names, so builds can be compared route by route.
- The `quality` job uploads this file as the `bundle-stats` artifact, kept for 90 days.
- On a pull request, the job downloads the copy from the newest successful master run. `pnpm bundle:compare` then writes a table to the run summary of every route that changed by 0.1 kB or more.
- This comparison only reports. The ceilings on [Architecture and Performance](Architecture-and-Performance#ceilings) are what fail a build.

## Accessibility report

`pnpm a11y:report` runs axe on every page in the sitemap, in light and dark on a desktop and in light on a phone. See [Design System and Accessibility](Design-System-and-Accessibility#accessibility-checks).

## Effective lines of code

`pnpm loc:report` counts the code that does something:

- **Counted:** tracked code (app, CSS, tests, scripts, CI) that knip does not report as unused, that is a test or is reached by one, and that is not generated or copied.
- **Not counted:** content, case data, interface strings and config. They are listed separately.

Every CI run puts the table in the run summary. Each release saves its numbers in [`scripts/loc-history/`](https://github.com/LewisSwan24/LewisPortfolio/tree/master/scripts/loc-history).

| Version | Effective lines | Unit-test line coverage |
|---|---|---|
| v7.0.0 | 57,858 | 43.4% |
| v7.1.0 | 66,791 | 56.2% |
| v7.2.0 | 72,197 | 60.9% |

On 17 Dec 2026, after three new cases and a cleanup of unused code, CI counted 72,008 lines with 63.4% coverage.
