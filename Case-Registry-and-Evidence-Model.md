**English** · [简体中文](Case-Registry-and-Evidence-Model-zh)

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/registry-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/registry-en-light.png" alt="Case Registry and Evidence Model" width="880"></picture>

## Case records

Each case study is a TypeScript module in `src/data/cases/`, validated against `CaseRecordSchema` (`src/lib/cases/schema.ts`, Zod 4) when the site builds. A record that does not match the schema stops the build.

- **Listed (9):** `onthebeat`, `lamplight`, `autofill`, `primers`, `pencil-and-rule`, `maze`, `grassland`, `going-straight`, `walkie`. These appear on the home page, `/projects`, the resume, search, `/llms.txt` and the sitemap.
- **Unlisted (7):** `connect`, `fencepost`, `hoop`, `pricewise`, `spectra`, `rules`, `gapmapper`. Earlier and coursework projects. Each still opens at its own address, marked `noindex, nofollow`, and appears on `/vault`. It is kept out of every listing above.

`tests/lib/case-registry.test.ts`, `tests/lib/search-and-llms.test.ts` and the e2e crawler (`e2e/crawler.spec.ts`) fail if an unlisted case shows up in a listing.

## The nine listed cases

<a href="https://lewisdong.com/projects/onthebeat"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-onthebeat-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-onthebeat-light.webp" width="270" alt="On The Beat. Two wristbands and a phone app that help strangers at a gig start talking."></picture></a>
<a href="https://lewisdong.com/projects/lamplight"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-lamplight-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-lamplight-light.webp" width="270" alt="Lamplight Nook. A café crew that plays out a running Claude task."></picture></a>
<a href="https://lewisdong.com/projects/autofill"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-autofill-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-autofill-light.webp" width="270" alt="Resume Autofill. Fills a job application from your own resume."></picture></a>
<a href="https://lewisdong.com/projects/primers"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-primers-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-primers-light.webp" width="270" alt="Primers. Short 3D lessons on things you can&#x27;t see or can&#x27;t practise."></picture></a>
<a href="https://lewisdong.com/projects/pencil-and-rule"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-pencil-and-rule-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-pencil-and-rule-light.webp" width="270" alt="Pencil &amp; Rule. The design system behind this page and the site."></picture></a>
<a href="https://lewisdong.com/projects/maze"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-maze-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-maze-light.webp" width="270" alt="MazeRunners. A real maze. The ball sets off the lights, sound and score."></picture></a>
<a href="https://lewisdong.com/projects/grassland"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-grassland-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-grassland-light.webp" width="270" alt="Grassland Iron Tide. A strategy game for the browser. Chapter one has five missions."></picture></a>
<a href="https://lewisdong.com/projects/going-straight"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-going-straight-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-going-straight-light.webp" width="270" alt="Going Straight. A pixel game in 70 parts, in Chinese and English."></picture></a>
<a href="https://lewisdong.com/projects/walkie"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-walkie-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-walkie-light.webp" width="270" alt="Walkie. A wrist remote for approving what Claude Code does."></picture></a>

## Design decisions

Every listed case records at least two decisions, in English and Chinese, using `DesignDecisionTradeoffSchema`. `tests/lib/case-registry.test.ts` enforces the minimum.

| Field | What it holds |
|---|---|
| `humanTension` | The problem for the person using it: discomfort, attention cost or the cost of an error. |
| `rejectedAlternatives` | The obvious approaches that were not taken, and why each fell short. |
| `chosenTradeoff` | The mechanism that was built. |
| `residualCostOrRisk` | What remains unproven or costly after the choice. |

`/projects` lets a reader compare these decisions across cases.

## AI search over the evidence

`/ai` and `app/api/ai/match/route.ts` answer questions about the work. The design keeps every answer tied to stored evidence:

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/search-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/search-en-light.png" alt="A question is scrubbed, matched against stored evidence, and answered with stored text." width="880"></picture>

1. **Input.** `redactPii()` removes email addresses, phone numbers and URLs, and the query is cut to 1,200 characters.
2. **Retrieval.** The corpus held 151 chunks on 17 Dec 2026: the listed cases, the essays, the interaction patterns and the audits. It is searched with BM25F plus a precomputed 64-dimension `int8` semantic index (`pnpm semantic:build`). Evidence types are weighted: design rationale 2.8, research quotes 2.4, stated limits 2.0, narrative 1.0.
3. **Output.** If an OpenAI or Gemini key is configured, the model may only return identifiers (`slug`, `evidenceIds`, `reasonCode`) that a Zod schema checks. The text the visitor reads is copied from the stored corpus (`EVIDENCE_CORPUS_MAP`), never generated.

The two AI endpoints (match and critique) share one limit: 20 requests per hour per IP address.

## Printable material

- `/brief/print` lays out decisions on A4 for interviews, with a QR code drawn as SVG by a local encoder (`src/lib/pdf/qr-svg.ts`).
- `pnpm decks:build` writes three role-specific PDFs to `public/decks/` (about 0.22 MB each).
- The resume PDFs in `public/resume/` are copies of the ones Lewis sends. `tests/lib/resume-sync.test.ts` fails when they and `/resume` say different things.
