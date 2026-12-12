# StudentCalcGlobal Daily SEO & Technical Audit — 2026-12-12

## Data source and freshness
- Search Console property: `sc-domain:studentcalcglobal.com`.
- Connected Search Analytics pull completed on 2026-12-12; returned daily records through 2026-12-09. No cache age was reported.
- Date range: 2026-11-15 through 2026-12-09 (25 daily rows).

## Search Console trend
Daily property totals grouped into comparable seven-day windows:
- Nov 15–21: 123 impressions, 2 clicks.
- Nov 22–28: 4 impressions, 2 clicks.
- Nov 29–Dec 5: 2 impressions, 0 clicks.
- Dec 2–8: 3 impressions, 0 clicks.
- Dec 9: 2 impressions, 0 clicks (partial one-day window).

The Nov 22–28 window had 96.7% fewer impressions than Nov 15–21. The decline is persistent, but this alone does not prove deindexing, a penalty, or an algorithm update.

## Page-level Search Analytics
Returned page rows (impressions, clicks, average position):
- /study-hours-calculator: 44, 0, 6.93
- /articles/how-to-calculate-cgpa: 23, 0, 66.04
- /articles/course-credits-and-gpa: 17, 0, 19.65
- /credit-hours-calculator: 14, 0, 17.29
- /articles/grading-systems-around-world: 12, 0, 16.25
- /: 12, 5, 35.92
- /international-gpa-calculator: 3, 0, 5.00
- /international-gpa-calculator.html: 4, 0, 4.50

Page rows are a separate breakdown and should not be summed as a substitute for the property-level daily totals. Average position is non-additive.

## Actual query examples
- `honours cgpa calculation`: 3 impressions, position 53.
- `how to calculate cgpa in university`: 3 impressions, position 50.67.
- `gpa cgpa`: 2 impressions, position 41.
- `credit hours calculator`: 2 impressions, position 53.
- `how to calculate cgpa`: 2 impressions, position 79.
These are observed query rows, not search-volume estimates.

## Sitemap
Search Console reports `https://studentcalcglobal.com/sitemap.xml`: 30 submitted, 0 errors, 0 warnings; last downloaded 2026-12-04T15:52:30Z; last submitted 2026-11-22T10:41:50Z. GitHub main `sitemap.xml` contains 30 URL entries. The previously discussed 90-vs-30 discrepancy is not present in today's connected sitemap result. The deprecated Search Console `indexed` field is not a valid indexing count.

## GitHub comparison
- Repository: `mmabid2025-rgb/studentcalcglobal`
- Base: `main` at `01a440795e61d9ae1c08500ca0e9e3882cc434b1`
- Head: `audit/safe-seo-calculator-fixes-2026-11-23`
- Ahead: 63 commits; behind: 0.
- Compare reports 23 changed files, including `assets/app.js`, calculator pages, `_redirects`, country grading content and prior audit reports.
- Seven open draft PRs were returned: #13, #11, #10, #8, #7, #6 and #1. Several overlap; do not merge the full branch as an unreviewed batch.

## Calculator and accessibility review
- The audit branch `assets/app.js` adds explicit empty-input handling, rejects partial GPA course rows, validates positive credits, constrains score inputs and enforces a 100% weight total for weighted-grade calculations.
- The International GPA page uses a separate inline implementation (same blob on main and audit). It validates a positive institution-entered maximum GPA, grade values within that maximum, complete grade/credit pairs and positive credits; it avoids assuming a national conversion. This file should not be described as a new branch-only fix.
- Manual browser, mobile, keyboard and screen-reader tests were not run in this review. Do not treat source inspection as functional QA.
- Country grading values were not added or inferred.

## Highest-priority actions
1. Investigate the sustained Search Console impression collapse with individual URL Inspection; prioritize homepage, Study Hours, CGPA guide and both International GPA URL forms.
2. Reconcile canonical/redirect behavior for extensionless and `.html` International GPA URLs using Google-selected canonical and actual deployed HTTP responses.
3. Improve the CGPA guide based on the observed query intent, with transparent formula assumptions and worked examples.
4. Check Study Hours search snippet and page intent; 44 impressions, 0 clicks, average position 6.93 is a reason to inspect the exact query mix, not automatically rewrite its title.
5. Run browser-level boundary tests, keyboard navigation, screen-reader checks and mobile QA on the exact audit-branch head.
6. Obtain Core Web Vitals measurements before making performance claims.

## Blockers / authorizations
- URL Inspection: Search Console API OAuth scope `webmasters.readonly` plus access to property `sc-domain:studentcalcglobal.com`.
- Core Web Vitals: connect Google PageSpeed Insights (site URL and API key through its secure authorization flow).
- Live redirect/headers and deployed sitemap verification: Netlify management connection or equivalent read-only deployment/domain access.
- AdSense diagnosis: actual rejection diagnostics from the AdSense Sites page; no outcome inferred.

## Safety / release
No source-code or production changes were made in this run. This report is documentation only, committed on the existing audit branch. No merge, publish, domain change or Netlify production deployment was performed.
