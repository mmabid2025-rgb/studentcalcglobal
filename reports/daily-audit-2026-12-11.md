# StudentCalcGlobal daily audit — 2026-12-11

## Search Console snapshot
Property: `sc-domain:studentcalcglobal.com`. Retrieved from the connected Search Console connector on 2026-12-11. The returned daily records run from 2026-11-11 through 2026-12-08; cache_age was empty. No records for Dec 9–10 were returned.

Daily property-level impressions:
- Nov 11–17: 263 impressions.
- Nov 18–24: 3 impressions.
- Nov 25–Dec 1: 2 impressions.
- Dec 2–8: 3 impressions.

Matched seven-day comparison (Nov 11–17 vs Nov 18–24): impressions fell from 263 to 3 (98.9% decline). The next two seven-day periods remain at 2 and 3 impressions. Clicks across the returned 28 daily rows total 8. CTR and average position are non-additive and are not summed.

Page-dimension results for Nov 11–Dec 10 connector query:
- Study Hours Calculator: 70 impressions, 0 clicks, average position 7.06.
- How to Calculate CGPA article: 38 impressions, 0 clicks, position 62.74.
- Course Credits and GPA article: 33 impressions, 0 clicks, position 19.94.
- International GPA .html: 39 impressions, 0 clicks, position 43.23.
- Credit Hours Calculator: 31 impressions, 0 clicks, position 13.55.
- Grading Systems article: 27 impressions, 1 click, position 34.33.
- Homepage: 15 impressions, 7 clicks, position 20.07.
- International GPA extensionless URL: 4 impressions, 0 clicks, position 5.50.

These page-dimension rows are not property-level totals and must not be added to estimate sitewide impressions. Search Console exposes both extensionless and .html International GPA URLs; selected canonical and redirect status remain unknown.

Visible query examples: “how to calculate cgpa” (6 impressions, position 64); “how to calculate cgpa in university” (3, position 50.67); “gpa calculator europe” (3, position 82); “honours cgpa calculation” (3, position 53); “high school gpa calculator for international students” (3, position 44.67). These are observed query impressions, not search-volume estimates.

## Sitemap and crawl configuration
Connected sitemap report for `https://studentcalcglobal.com/sitemap.xml`: 90 submitted URLs, 0 errors, 0 warnings; last submitted 2026-11-22 and last downloaded 2026-12-04. The connector's `indexed` field is explicitly deprecated and returns 0; it is not a valid indexed-page count.

Repository XML inspection: `main` sitemap has 30 <loc> entries; audit branch sitemap has 30. Both `robots.txt` files allow crawling and reference the sitemap. This is a material 90-vs-repository discrepancy requiring inspection of the deployed sitemap response and any sitemap index/child behavior. Do not edit sitemap based only on connector count.

## GitHub state
Repository: `mmabid2025-rgb/studentcalcglobal`.
Audit branch: `audit/safe-seo-calculator-fixes-2026-11-23`.
Comparison with main: 61 commits ahead, 0 behind; current branch head from PR #13 is `19ef8e4107c72b5b9aea4670ad19a4b24c888e22`.
PR #13 is open, draft, unmerged; GitHub currently reports mergeable=true. Six other open drafts are #11, #10, #8, #7, #6 and #1. PR #6 and #1 currently report mergeable=false. Do not merge the 59-commit batch or overlapping PRs without reconciliation and QA.

Main `assets/app.js` converts missing/invalid values to zero via `num()`; its GPA loop accumulates credits/points without rejecting partially completed rows. The audit branch adds `readNum()`, distinguishes blank inputs, adds course input accessible names and validation. Targeted source-presence assertions on the audit-branch JS: readNumDefined=PASS; blankInputDistinguished=PASS; ariaLabelsForCourseInputs=PASS; incompleteCourseGuard=FAIL; weightedValidationPresent=PASS. These are static source assertions only, not runtime/browser tests.

The audit branch includes a 7-rule `_redirects` file; main has no corresponding redirect file in the compare result. Production redirect behavior is not verified.

## Highest-impact issues
1. Severe, broad Search visibility collapse beginning Nov 17; the latest two weeks remain at only 2–3 impressions per week. This is not proof of deindexing or a penalty.
2. Sitemap count discrepancy: Search Console says 90 submitted while repository sitemap has 30 URLs. Check deployed XML and sitemap indexing before changing.
3. International GPA appears in both .html and extensionless forms; use URL Inspection and live HTTP checks before canonical/redirect edits.
4. Study Hours has 70 impressions, 0 clicks, position 7.06; inspect query/snippet/device data before rewriting title.
5. CGPA article has 38 impressions, 0 clicks, position 62.74; prioritize accurate worked examples, credit-weighted formula and policy caveats.
6. Calculator correctness: main shared JS silently treats blank/invalid numbers as zero and does not reject incomplete GPA rows; audit branch adds safeguards. Browser test required.
7. Performance/Core Web Vitals and manual accessibility testing remain unverified.

## Work performed and safety
- Retrieved fresh connected Search Console daily, page, query and sitemap tables.
- Compared main and audit branch commits and inspected the shared calculator JS, sitemap and robots files.
- Added this audit report on the existing separate audit branch only.
- No application source, sitemap, redirect, main branch, Netlify production deployment or domain settings were changed.

## Required access
- URL Inspection: Search Console API OAuth scope `https://www.googleapis.com/auth/webmasters.readonly` and permission for `sc-domain:studentcalcglobal.com`, to obtain per-URL indexing and Google-selected canonical.
- PageSpeed: connect Google PageSpeed connector and authorize access; provide `https://studentcalcglobal.com/` and a PageSpeed Insights API key in its secure connection form, to retrieve Lighthouse/Core Web Vitals.
- Netlify: connect the Netlify management account to inspect deployed sitemap bytes, redirects, response headers, deploy history and preview status.
- AdSense: access to the actual AdSense Sites diagnostic/rejection details is needed; no approval outcome is inferred.

## Release decision
Keep PR #13 and all other drafts unmerged. Current branch is 59 commits ahead, multiple PRs overlap, browser/mobile/keyboard/screen-reader QA and production HTTP verification are outstanding. No publish or merge is authorized by this audit.
