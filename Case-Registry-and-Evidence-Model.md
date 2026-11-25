# Case Registry and Evidence Model

## 6 Listed Cases vs. 7 Unlisted Archives

Every case record in `src/data/cases/*.ts` conforms strictly to Zod 4 `CaseRecordSchema` (`src/lib/cases/schema.ts`):

- **Listed Flagships (`6`)**: `walkie`, `lamplight`, `autofill`, `maze`, `onthebeat`, `grassland`.
- **Unlisted Archives (`7`)**: `connect`, `fencepost`, `hoop`, `pricewise`, `spectra`, `rules`, `gapmapper`. (`vigil` was removed on 2026-11-25; its routes return 404.) These retain direct-URL rendering with `robots: { index: false, follow: false }` while remaining strictly excluded from Home `PracticeDeck`, `/projects` public indexes, `/resume`, `/llms.txt`, `/search-index/{en,zh}`, `sitemap.xml`, and `src/lib/proof/`.

Automated unit tests (`tests/lib/case-registry.test.ts`, `tests/lib/search-and-llms.test.ts`, `e2e/crawler.spec.ts`) fail CI if any unlisted slug leaks into public discovery surfaces.

## Design Rationale Tradeoffs (`DesignDecisionTradeoffSchema`)

Each listed case authors at least 2 structured bilingual decision entries (`#design-decisions`):
- `decisionTitle`: Core rule or architectural boundary chosen.
- `humanTension`: User discomfort, attention tax, or error cost being resolved.
- `rejectedAlternatives`: Tempting conventional approaches rejected and their concrete flaws.
- `chosenTradeoff`: Exact interaction mechanism implemented.
- `residualCostOrRisk`: Honest validation gaps and unverified real-world assumptions.

## Grounded Hybrid Rationale Engine (`src/lib/ai/`)

`app/api/ai/match/route.ts` prevents fabricated metrics or ungrounded AI claims by architecture:
1. **PII Redaction**: `redactPii()` strips emails, phone numbers, and internal URLs locally and truncates prompts to `<= 1200` characters.
2. **Evidence Corpus Weighting**: Indexes the 6 listed cases plus 30 published essays, interaction patterns, FSM and heuristic audits (157 chunks, BM25F fields plus a precomputed 64-dim `int8` semantic index), with deterministic weights (`design-rationale: 2.8`, `research-quote: 2.4`, `metric-limit: 2.0`, `narrative: 1.0`) and bilingual English/Chinese tokenization.
3. **Physical Table Hydration**: Even when optional OpenAI/Gemini reranking is enabled, the model may only return strict Zod `{ slug, evidenceIds, reasonCode }` identifiers. Final user-facing copy, limits, and anchors hydrate 100% verbatim from static `EVIDENCE_CORPUS_MAP`.

## Editorial Critique A4 Print & Role PDFs

- `/[locale]/brief/print` renders printable A4 critique sheets allocating `>= 60%` horizontal width to human tension, rejected alternatives, and tradeoffs paired with an offline vector SVG QR encoder (`src/lib/pdf/qr-svg.ts`).
- `pnpm decks:build` (`scripts/build-role-decks.mjs`) outputs static PDFs under `public/decks/{ai-product-engineer,design-engineer,hardware-interaction}.pdf` (`< 220 KB` each).
