# Research launch plan (teaser pages, Nifty 50 first)

**Decided by the owner, 18 Dec 2026:** Research launches as its own product. Public teaser pages
(no login) bring visitors from Google searches such as "ITC quarterly results"; full detail is
after sign-in. Launch with the Nifty 50, then add the rest of the market in batches.
AN-items live in `ANALYTICS-PLAN.md`; N-items in `NEXT-10.md`. **Each production deploy needs
the owner's own go-ahead.**

| Step | What | Status |
|---|---|---|
| 0 | Switch off `raw_capture` (N13) | `[~]` in production 18 Dec; after Mon 21 Dec's trading day check `raw_capture` and `capture_run` are still 0 |
| 1 | AN-02 data-rights gate: stance, NSE licence letter, disclaimer | `[ ]` **gates switching the teaser on** |
| 2 | Complete the Nifty 50: merge `research/nbfc-format`; bank and insurer formats (AN-21); renamed symbols | `[ ]` |
| 3 | Public teaser pages | `[~]` built 18 Dec, branches pushed, **not merged, not deployed** |
| 4 | SEO: prerendered HTML for `/stocks/*`, canonical URLs, schema.org, `sitemap.xml`, `robots.txt`, Search Console | `[ ]` |
| 5 | Shareholding pattern (AN-29) on the teaser | `[ ]` |
| 6 | Launch readiness: N9 monitoring, N8 isolation, N7 failure screens, landing copy around Research | `[ ]` |
| After | Rest of the market in batches (Phase 2 import job): Nifty Next 50, F&O list, Nifty 500, all | `[ ]` |

**Still open:** do the broker certifications (Stage B) wait until after the Research launch?

## Step 3 — Public teaser pages: state on 18 Dec 2026

**Branches** `research/public-teaser` in both repos, pushed, not merged:
backend `c8aeaa3`, frontend `9024d95`.
Gates: backend `mvnw clean test` 836 run, 0 failures; frontend `npm test` 218 pass, `tsc -b`
and build clean. Checked in Chrome against a local backend (local DB has only PFC and one other):
`/stocks` list, `/stocks/PFC` (4 quarters, no yearly table, sign-in prompt, search title),
`/stocks/ZZZ` not-loaded state, no console errors; `/app/stocks/PFC` still shows 8 quarters.

**Switch:** `GB_RESEARCH_PUBLIC` (default false, unset on the VM). Off: `/api/public/**` is a bare
404 and the pages say Research is not open yet. **Turn on only after AN-02.**

**Backend:** `PublicResearchController` — GET `/api/public/research/stocks`,
`/stocks/{symbol}` (`TeaserStock`: latest 4 quarters per basis, `quartersStored`, `teaser: true`;
404 `STOCK_NOT_LOADED`), `/stocks/{symbol}/prices` (last year). `Cache-Control: public, max-age=300`.
`PublicReadRateLimiter`: 60 per client address, refills 1/s, 429 `RATE_LIMITED`. `SecurityConfig`
permits GET `/api/public/**` only. Tests: `PublicResearchControllerTest`,
`PublicReadRateLimiterTest`, `PublicResearchSecurityTest`.

**Frontend:** routes `/stocks` and `/stocks/:symbol` (`PublicResearchPage`, `PublicStockPage`,
`PublicResearchLayout` with Sign in, legal footer, `SignInForMore`); `hooks.ts` takes a scope
(`app`/`public`); `teaser.ts` builds search titles ("ITC Limited (ITC) quarterly results Dec 2024:
revenue, profit, margin | GoldenBook"). P/E and market cap use the last stored close (no live quote
without login).

**Known gaps:** pages are client-rendered, so Google sees almost nothing until Step 4; the results
footnote says "current price" where the public page uses the last close; the not-loaded text
"See the list of companies loaded so far" is not a link; the plan's open filter view (sector,
market cap) and the shareholding summary are not built (sector data not loaded; AN-29).

**Next:** owner decides — merge both branches to `main` and deploy with the switch off, or try on
staging with the switch on first.
