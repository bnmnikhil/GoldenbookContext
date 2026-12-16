---
name: whole-market-research-load
description: "9 Dec 2026 (owner): Research loads every NSE mainboard company from 2018, discovered from NSE's bulk results listings, never storing a format we cannot read; Phase 0 probe results"
metadata:
  type: decision
  decided: 2026-12-09
---

**Decided 9 Dec 2026 (owner + Claude).** Plan: `~/.claude/plans/squishy-nibbling-gray-of-de87db31-6f24-4841-a36a-41c8636c392b.md`
(universe → filing manifest → runner → per-format results; phases 0–5, AN-02 in parallel).

- **Universe:** NSE mainboard (EQ series). BSE-only and SME later.
- **Discovery:** NSE's own bulk listings/exports with no company filter, in the owner's browser, uploaded to a
  `filing_source` manifest. The 11 Nov rule stands: nothing automates NSE's listing pages or its `/api` (a scripted
  call was refused again on 9 Dec).
- **History:** from 2018, both bases.
- **Audience:** all users soon, so AN-02 (NSE terms: personal, non-commercial) runs in parallel and gates opening.
- **Never store figures we know are wrong.** Prompted by PFC: an NBFC filing parses through the general parser,
  but operating margin (revenue less non-interest expenses) comes out 98% for a lender. Formats without a live
  parser are parked, not imported as `general`. Owner: "lets not populate wrong".

**Phase 0 probes, 9 Dec 2026, from the laptop:**
- `nsearchives.nseindia.com/content/equities/EQUITY_L.csv`: 200, 2,436 EQ + 175 BE + 33 BZ, with ISIN.
  `symbolchange.csv`: 200, 1,090 rows (feeds `company_symbol_alias`).
- `content/RSS/Financial_Results.xml`: **not usable** for discovery: 3 items, newest 3 Nov, no symbol, no file link.
  New filings must come from the listings (e.g. a 1W export each week), not RSS.
- Results page with no company filter shows **7,201 rows, 2,692 companies** for the latest XBRL quarter
  (Dec 2024: 3,830 quarterly rows), each with its file address. Company **name only, no symbol** in that table:
  the symbol comes from the filing itself (`Symbol` fact) or a name→ISIN match against `EQUITY_L`.
  Integrated Filing page (Mar 2025 on): **31,686 records, paginated 20 a page**, with a SYMBOL column and
  "Type of submission: Revision" rows (revisions supersede, as `filing.status = superseded` already allows).
- File prefixes seen: `INDAS`, `NBFC_INDAS` (212), `BANKING` (65), `GI` (9), `LI` (5), `NONINDAS` (1,283),
  `INTEGRATED_FILING_INDAS/NONINDAS`, `INTEGRATED_FILING_RESULTIR`. The listing's IND AS column says
  `Ind-AS New`, `NBFC-IND`, `General-Insurance`, `Life-Insurance`, `Non-Ind-AS` → sets `statement_format` before any fetch.
- Parsers on real filings: PFC NBFC parses (figures correct, metric wrong, above). SBI `BANKING`, HDFC Life `LI`,
  GIC `GI` are **refused** with a format error, as they should be. Bank XBRL has `InterestEarned`,
  `InterestExpended`, `OperatingProfitBeforeProvisionAndContingencies`, `ProvisionsOtherThanTaxAndContingencies`,
  `PercentageOfGrossNpa`, `PercentageOfNpa`.
- **`nseindia.in`** (where `nseindia.com` lands in the owner's Chrome): the owner said to use it. The same paths on
  `nsearchives.nseindia.com` return byte-identical files (PFC checked), so addresses are normalised `.in` → `.com`
  and the backend's `.com`-only fetch rule stays.

**CSV export, probed 9 Dec 2026 (owner approved the download):** "Download (.csv)" on the unfiltered Equity results
page gave `CF-FR-equities-09-Dec-2026.csv`, 1 MB, 3,815 rows, columns COMPANY NAME, AUDITED / UNAUDITED,
CUMULATIVE / NON-CUMULATIVE, CONSOLIDATED / NON-CONSOLIDATED, IND AS/ NON IND AS, PERIOD, PERIOD ENDED,
RELATING TO, ** XBRL (the file address), Exchange Received / Dissemination Time. Prefixes: INDAS 3,517,
NBFC_INDAS 212, BANKING 65, NONINDAS 4, no file 18. So the Equity tab's Non-Ind-AS count is tiny; the 1,283
seen earlier were other tabs (SME/debt) on the same page. Insurers are on the page's separate Insurance tab.
**The page's date filters act on broadcast date, not on the quarter**, and the default view is only the latest
XBRL quarter (Dec 2024). Older quarters need the Custom range, which accepts dates only through its calendar
widget (typed dates are ignored); one export per broadcast window, done by hand. Row cap per export not yet
measured. The Integrated Filing page (Mar 2025 on) has a "For Quarter Ending" dropdown, one export per quarter.
**VM free disk: about 25 GB (owner, 9 Dec)**, enough to keep raw originals (~1–2 GB gzip).

**Phase 1 (AN-21a, NBFC) built 9 Dec 2026, branch `research/nbfc-format` in backend and frontend, committed and pushed (backend `332ea8d`, frontend `cb97328`); not merged to `main`, not deployed (checked 16 Dec).**
Storage choice, refining the 11 Nov "own tables + common view" decision: an NBFC's common lines stay in
`quarterly_result` (so search, growth and the gap report read one table) and its Division III lines go in
`nbfc_quarterly_result` (V16), keyed to the same row with `on delete cascade`, which removes the need for a view.
Format is detected from the content, not the file name: XBRL has `InterestEarned`/`ImpairmentOnFinancialInstruments`/
`FeesAndCommissionIncome`; the integrated page's heading is "INTEGRATED FILING — NBFC" (EPS label "Basic earnings
per share", revenue "Total Revenue From Operations"). **A company's format is sticky**: PFC filed Jun 2023 and
Mar 2024 as `INDAS_*` on the general schema (impairment write-back folded into a negative "other expenses", so
finance costs exceed total expenses); those quarters store common lines only and never turn PFC back to general.
Operating margin is null for NBFCs (backend `StockMetrics`, frontend tile → "Net interest income"). The
filing manifest (`filing_source`) moved from Phase 1 to Phase 2 with the runner it feeds. Gates, 9 Dec:
`mvnw clean test` 829 run, 0 failures (1 skipped); `FundamentalsStoreDbTest` 9/9 against local Postgres 16
(V1–V16 migrated, PFC imported end to end); frontend `npm test` 219 pass, `npm run build` clean.
Local PostgreSQL 16 reinstalled on port 5433 on 9 Dec, set up as `LAPTOP-SETUP.md` describes.

**Same-day re-filing bug (found importing PFC locally, 9 Dec, fixed on the same branch).** A company correcting
a filing re-files under the same board approval date; the old tie-break let whichever filing was imported last win,
and NSE lists newest first, so the original beat the correction (PFC Sep 2025 standalone: profit 22,310 cr stored
instead of 4,462 cr). Now on an equal approval date the filing NSE published later wins, read from the
ddMMyyyyHHmmss timestamp in every NSE file name (`FilingIngestService.replaces`/`publishedAt`). Production checked 9 Dec
(read-only): 23 quarters at 15 companies are stored from the earlier of two same-day filings, but re-importing all
48 files locally showed **identical figures in all 23**; only the quarter's source link points at the earlier version.
No repair needed for the figures. Related:
[[fundamentals-come-from-filings]], [[app-owns-its-symbols]].
