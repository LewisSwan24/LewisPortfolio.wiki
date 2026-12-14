**English** · [简体中文](Case-Registry-and-Evidence-Model-zh)

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/registry-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/registry-en-light.png" alt="Case Registry and Evidence Model" width="880"></picture>

## Case records

Each case study is a TypeScript module in `src/data/cases/`, validated against `CaseRecordSchema` (`src/lib/cases/schema.ts`, Zod 4) when the site builds. A record that does not match the schema stops the build.

- **Listed (6):** `walkie`, `lamplight`, `autofill`, `maze`, `onthebeat`, `grassland`. These appear on the home page, `/projects`, the resume, search, `/llms.txt` and the sitemap.
- **Unlisted (7):** `connect`, `fencepost`, `hoop`, `pricewise`, `spectra`, `rules`, `gapmapper`. Earlier and coursework projects. Each still opens at its own address, marked `noindex, nofollow`, and appears on `/vault`. It is kept out of every listing above.

`tests/lib/case-registry.test.ts`, `tests/lib/search-and-llms.test.ts` and the e2e crawler (`e2e/crawler.spec.ts`) fail if an unlisted case shows up in a listing.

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
2. **Retrieval.** The corpus held 133 chunks on 14 Dec 2026: the listed cases, the essays, the interaction patterns and the audits. It is searched with BM25F plus a precomputed 64-dimension `int8` semantic index (`pnpm semantic:build`). Evidence types are weighted: design rationale 2.8, research quotes 2.4, stated limits 2.0, narrative 1.0.
3. **Output.** If an OpenAI or Gemini key is configured, the model may only return identifiers (`slug`, `evidenceIds`, `reasonCode`) that a Zod schema checks. The text the visitor reads is copied from the stored corpus (`EVIDENCE_CORPUS_MAP`), never generated.

The two AI endpoints (match and critique) share one limit: 20 requests per hour per IP address.

## Printable material

- `/brief/print` lays out decisions on A4 for interviews, with a QR code drawn as SVG by a local encoder (`src/lib/pdf/qr-svg.ts`).
- `pnpm decks:build` writes three role-specific PDFs to `public/decks/` (about 0.22 MB each), and `pnpm resume:pdf` writes the resume in English and Chinese.
