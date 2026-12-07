# StudentCalcGlobal — Daily audit
Date: 2026-12-07
Repository: mmabid2025-rgb/studentcalcglobal
Production safety: no merge, production deploy, domain, or main-branch change performed.

## Google Search Console
Property: sc-domain:studentcalcglobal.com. Connected daily Search Analytics returned 27 rows for 2026-11-09 through 2026-12-05; no cache age was reported.

Daily property totals:
- 2026-11-09 through 2026-11-16: 301 impressions, 5 clicks (8 days).
- 2026-11-17 through 2026-12-05: 21 impressions, 3 clicks (19 days).
- Matched 8-day comparison: 2026-11-09 through 2026-11-16 = 301 impressions, 5 clicks; 2026-11-17 through 2026-11-24 = 18 impressions, 2 clicks. This is a 94.0% reduction in impressions. These are returned daily property-level rows; the more recent data may still be preliminary.
- The full returned 27-day total is 322 impressions and 8 clicks. Do not compare this unequal-length window directly with the earlier 8-day period.
- Daily records contain zeros on multiple dates from Nov 18 onward. This is a serious visibility signal, but does not by itself prove deindexing, a penalty, or an algorithm update.

Page-dimension results returned for the connector's date window (these are page rows, not a sitewide additive total):
- Study Hours Calculator: 80 impressions, 0 clicks, average position 7.78.
- How to Calculate CGPA: 42 impressions, 0 clicks, average position 60.88.
- Credit Hours Calculator: 41 impressions, 0 clicks, average position 11.66.
- Course Credits and GPA: 39 impressions, 0 clicks, average position 18.74.
- International GPA .html: 40 impressions, 0 clicks, average position 42.28.
- Grading Systems Around World: 37 impressions, 1 click, average position 37.95.
- Homepage: 16 impressions, 7 clicks, average position 16.69.
- Search Analytics also reports extensionless International GPA (6 impressions, 0 clicks, position 5) as well as the .html URL (40 impressions, 0 clicks, position 42.28). Verify Google-selected canonical and redirects before changing URL rules.

Data caveats:
- Page rows sum to more than property totals and must not be added as if mutually exclusive property totals.
- Sitemap connector currently reports https://studentcalcglobal.com/sitemap.xml: 30 submitted, 0 errors, 0 warnings; last submitted 2026-11-22, last downloaded 2026-12-04.
- The connector's indexed field is deprecated; do not infer indexed URL counts from it.
- No Search Console URL Inspection data is exposed by this connected read.

## Repository inspection
- Default branch main is at merge commit 01a440795e61d9ae1c08500ca0e9e3882cc434b1.
- Audit branch audit/safe-seo-calculator-fixes-2026-11-23 exists and is 54 commits ahead, 0 behind main.
- GitHub open-PR search returned no open PRs. Earlier reports that PR #13 was open are not confirmed by the current connected query; verify repository PR state in GitHub before relying on that number.
- main sitemap.xml has 30 URL entries; robots.txt allows crawling and references that sitemap. Search Console's current 30 submitted URLs, 0 errors and 0 warnings agrees with the repository sitemap count.
- The audit branch has substantial, previously documented calculator validation, content, accessibility, and country-data safeguards. The branch's international-gpa-calculator.html is byte-identical to main (blob SHA 1864926a1e73f014904c634ce74e6f354a49132b); its inline GPA tool already validates incomplete rows and grade/credit bounds. Do not claim a new change to that file.
- The branch's assets/app.js is materially different from main. Main's shared app.js uses num() which turns blank/invalid input into zero, and its generic GPA handler silently skips partially completed course rows. The audit branch adds readNum(), rejects invalid/partial inputs, and validates many calculators. The homepage references assets/app.js, so the active shared asset is the important one to test.
- Main's shared calculator handlers also include weak validation in weighted aggregate, tuition, scholarship and weighted-grade flows; the audit branch contains corresponding validation improvements. These require browser regression tests before release.
- The separate audit branch's grade-converter.html explicitly rejects lower-is-better source scales and labels the result as indicative; this is a sensible safeguard.
- Country data must retain its verified/unverified distinctions. Do not present all records as verified national grading standards.

## Priorities
1. Treat the Search Console impression drop as the top incident: obtain per-URL URL Inspection and check homepage, Study Hours, CGPA guide, and both International GPA variants.
2. Check Search Console property, date, search type, and reporting completeness; compare page and query data without summing dimension rows.
3. Verify production HTTP status, redirects, canonical tags, robots response, and sitemap response via Netlify/production access. Do not add speculative redirects.
4. Test audit-branch assets/app.js on each page that actually loads it, especially blank fields, partial rows, 0/100 boundaries, weights, and credit calculations.
5. Complete keyboard-only, screen-reader, mobile layout, and real browser testing.
6. Obtain PageSpeed/Core Web Vitals data before making performance claims.
7. Reconcile branch history and pull-request state; 54 commits ahead is a large review surface and should be split or independently verified before merge.

## Tests and limitations
- No new source-code change was made during this review; this report is an audit record only.
- Existing branch validation results documented in validation-report.txt include static checks and arithmetic regression examples, but those were not rerun in this audit session.
- No current-head Netlify deploy check or live browser test was confirmed during this run.
- Search Console URL Inspection requires the Search Console API OAuth scope webmasters.readonly and access to sc-domain:studentcalcglobal.com.
- Core Web Vitals require the Google PageSpeed connector and its API key via the secure connector flow.
- Production headers/redirects require a Netlify management connection.
- No backlinks, AdSense outcomes, ranking gains, or indexed-URL totals are asserted.
