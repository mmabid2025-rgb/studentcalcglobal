# StudentCalcGlobal Daily Audit — 2026-12-10

## Search Console
Property: sc-domain:studentcalcglobal.com. Connected account read completed with no cache_age reported. Daily rows returned for 2026-11-12 through 2026-12-07 (26 rows); 2026-12-08 and 2026-12-09 were not returned.

Daily property totals from returned rows:
- 2026-11-12–16: 207 impressions, 5 clicks (5 days).
- 2026-11-17–23: 17 impressions, 2 clicks (7 days).
- 2026-11-24–30: 3 impressions, 1 click (7 days).
- 2026-12-01–07: 3 impressions, 0 clicks (7 days).
- Total returned: 230 impressions, 8 clicks across 26 days.

The sharp fall starts on 2026-11-17; 2026-11-18 onward is nearly flat. Do not claim deindexing, penalty, or algorithm cause without URL Inspection and corroborating evidence.

Page dimension returned 22 rows (date-filtered 2026-11-12–2026-12-09):
- Study Hours Calculator: 61 impressions, 0 clicks, average position 7.03.
- CGPA guide: 35 impressions, 0 clicks, position 65.23.
- International GPA .html: 32 impressions, 0 clicks, position 50.13.
- Course Credits article: 28 impressions, 0 clicks, position 18.79.
- Credit Hours Calculator: 25 impressions, 0 clicks, position 15.
- Grading Systems article: 21 impressions, 1 click, position 27.48.
- Homepage: 13 impressions, 7 clicks, position 22.54.
- Extensionless International GPA URL: 4 impressions, 0 clicks, position 5.5.

Page-dimension sums are not a substitute for property totals; do not add them as total traffic. Position is a non-additive field and must not be averaged across rows without impression weighting.

## GitHub
Compared main with audit/safe-seo-calculator-fixes-2026-11-23:
- 58 commits ahead, 0 behind.
- Changed files include shared calculator JavaScript, calculator pages, grading directory, redirects, and audit/validation reports.
- Seven open draft PRs confirmed: #13, #11, #10, #8, #7, #6, #1.
- PR #13 remains draft/open. Its description documents validation, accessibility, content, redirect, and country-directory changes. Overlapping PRs make review/merge risk high.

## Highest-priority issues
1. Investigate site-wide Search Console impression collapse beginning Nov 17. Individual URL Inspection is unavailable through the current connector.
2. Study Hours has 61 impressions and no clicks at average position 7.03; review query-level snippet relevance before changing title/meta.
3. CGPA guide remains poorly placed (35 impressions, 0 clicks, average position 65.23); improve answer clarity and worked examples only after checking the current branch article.
4. International GPA appears in both .html and extensionless forms with different average positions; verify selected canonical and actual HTTP redirects before changing rules.
5. Calculator validation changes in the audit branch are meaningful but need rendered browser testing. Main vs audit comparison shows changes to assets/app.js and app.js, calculator pages, grading directory and _redirects.
6. No verified Core Web Vitals, Lighthouse, keyboard, screen-reader or mobile browser results are available.
7. Country grading data must remain evidence-backed; no new scales or conversion values added.

## Safety and blockers
- No changes to main, no merge, no production deployment, no domain changes.
- Search Console connector supplies Search Analytics and sitemap summaries, not URL Inspection.
- Required: Search Console API OAuth scope webmasters.readonly and access to sc-domain:studentcalcglobal.com for individual URL inspection and Google's selected canonical.
- PageSpeed connector is not connected; authorize Google PageSpeed connector and provide site URL plus API key through its secure setup flow to measure field/lab performance.
- Netlify management is not connected; authorize it to inspect deployment history, production headers and redirect behavior.
- AdSense outcome cannot be assessed without actual diagnostics from the AdSense Sites page.
- Current Search Console data ends Dec 7; Dec 8–9 were not returned.
