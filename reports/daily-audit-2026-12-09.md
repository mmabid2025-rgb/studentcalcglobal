# StudentCalcGlobal — Daily audit
Date: 2026-12-09
Repository: mmabid2025-rgb/studentcalcglobal
Property: sc-domain:studentcalcglobal.com
Production safety: no changes to main, no merge, no production deployment or domain changes.

## Search Console
Connected Search Analytics was retrieved on 2026-12-09 for 2026-11-09 through the latest available record, 2026-12-06. No cache_age was returned. The pull contains 28 daily rows.

Daily property totals:
- Nov 9–16: 301 impressions, 5 clicks.
- Nov 17–24: 17 impressions, 2 clicks.
- Nov 25–Dec 6: 4 impressions, 2 clicks.
- Nov 9–Dec 6: 322 impressions, 9 clicks.
The sharp decline begins Nov 17 and continues. This establishes a decline in returned Search Console impressions, not deindexing, a manual action, penalty or algorithm update. Dec 7–8 were not present in the returned daily data.

Page-dimension results for the requested window (do not add these as property totals):
- Homepage: 16 impressions, 7 clicks, average position 16.69.
- /study-hours-calculator: 80 impressions, 0 clicks, position 7.775.
- /articles/how-to-calculate-cgpa: 42 impressions, 0 clicks, position 60.881.
- /credit-hours-calculator: 41 impressions, 0 clicks, position 11.6585.
- /articles/course-credits-and-gpa: 39 impressions, 0 clicks, position 18.7436.
- /articles/grading-systems-around-world: 37 impressions, 1 click, position 37.9459.
- /international-gpa-calculator.html: 40 impressions, 0 clicks, position 42.275.
- /international-gpa-calculator (extensionless): 6 impressions, 0 clicks, position 5.
The page-dimension response totals do not reconcile to daily property totals. Keep dimensions separate; do not infer total traffic or per-query attribution from these rows.

## GitHub repository state
- main SHA: 01a440795e61d9ae1c08500ca0e9e3882cc434b1.
- Branch audit/safe-seo-calculator-fixes-2026-11-23 exists.
- Compare main...audit: 57 commits ahead, 0 behind.
- Seven open draft PRs were confirmed: #13, #11, #10, #8, #7, #6 and #1.
- PR #13 is open and draft. Do not merge.
- The audit branch changes 19 paths relative to main, including shared app.js, calculator pages, country-grading directory, redirect rules and validation reports.

## Highest-impact findings
1. Search visibility: severe fall from 301 impressions in Nov 9–16 to 17 in Nov 17–24 and 4 in Nov 25–Dec 6. Obtain per-URL URL Inspection and review finalized data before diagnosing cause.
2. Study Hours: 80 impressions and zero clicks at average position 7.78. Review actual snippet and query evidence before rewriting title/description.
3. CGPA guide: 42 impressions, zero clicks, average position about 60.9. Improve usefulness and worked examples based on observed queries, not keyword stuffing.
4. International GPA URL duplication: Search Analytics reports both extensionless and .html forms. Verify Google's selected canonical and actual HTTP redirect chain before altering redirects.
5. Shared calculator JavaScript: prior PR #13 review documents validation improvements on audit branch. Its source-level changes still need rendered browser testing across all pages that load assets/app.js.
6. Accessibility: labels and polite result announcements are documented in several calculator fixes, but keyboard-only, screen-reader and mobile QA remain unverified.
7. Performance: no verified Lighthouse or Core Web Vitals data available.

## Sitemap and source checks
Previous connected sitemap summary: 30 submitted URLs, 0 errors, 0 warnings (last downloaded Dec 4). Repository sitemap had 30 entries in prior verified inspection. Sitemap processing is not proof all URLs are indexed; the connector's indexed field is deprecated.
Prior audit records describe robots.txt as allowing crawling and referencing sitemap.xml. No live production HTTP verification was available in this run.

## Work performed this run
- Retrieved fresh available Search Console daily and page-dimension rows.
- Rechecked audit branch existence, exact main-to-audit commit comparison and open PR search.
- Added this dated audit record to the existing separate audit branch.
- No application source code was changed because current highest-priority issues require URL Inspection and rendered QA, not speculative patches.
- No test suite was run in this session. Existing static/arithmetic test claims in PR descriptions are historical, not newly rerun.
- No current-head Netlify preview result was verified.

## Required access / blockers
- URL Inspection: Search Console API OAuth scope https://www.googleapis.com/auth/webmasters.readonly and access to sc-domain:studentcalcglobal.com. The connected Windsor connector exposes Search Analytics and sitemap summary, not individual URL Inspection.
- PageSpeed: authorize google_pagespeed connector and provide https://studentcalcglobal.com/ plus a PageSpeed Insights API key through the secure connector setup.
- Production redirects/headers/deploy history: Netlify management connection.
- AdSense diagnosis: exact rejection details from AdSense Sites page.
- Live URL and browser checks: production domain/preview access is not verified in this run.

## Release recommendation
Keep all seven PRs in draft. Do not merge the 57-commit branch as a single batch. First inspect Google-selected canonicals and production redirect behavior, then run browser tests for each calculator change and manual mobile/keyboard/screen-reader QA.