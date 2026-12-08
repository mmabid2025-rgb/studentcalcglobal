# StudentCalcGlobal — Daily audit
Date: 2026-12-08
Repository: mmabid2025-rgb/studentcalcglobal
Property: sc-domain:studentcalcglobal.com
Production safety: no changes to main, no merge, no production deployment or domain changes.

## Google Search Console — connected data
Retrieved Search Analytics daily, page and query dimensions on 2026-12-08. Latest daily record returned: 2026-12-05. The response did not include a cache_age value; data_fetched_at on the latest records is 2026-12-08T03:58:50Z. Dec 6–7 are not yet present in the returned series.

Matched 14-day property-level daily totals:
- 2026-11-08 to 2026-11-21: 341 impressions, 6 clicks.
- 2026-11-22 to 2026-12-05: 6 impressions, 2 clicks.
- Impression change: -98.2%; clicks fell from 6 to 2.
This is a severe decline in returned Search Console impressions. It does not prove deindexing, a manual action, penalty or algorithm update. Recent days may be preliminary and the latest available record is Dec 5.

Daily data contains many zero-impression days from Nov 18 onward. The 28 returned daily rows sum to 347 impressions and 8 clicks (Nov 8–Dec 5).

Page-dimension rows for the connector's date window (do not sum as property totals):
- /study-hours-calculator: 88 impressions, 0 clicks, position 7.75.
- /articles/how-to-calculate-cgpa: 45 impressions, 0 clicks, position 59.11.
- /credit-hours-calculator: 45 impressions, 0 clicks, position 11.16.
- /articles/course-credits-and-gpa: 41 impressions, 0 clicks, position 20.54.
- /international-gpa-calculator.html: 40 impressions, 0 clicks, position 42.28.
- /articles/grading-systems-around-world: 43 impressions, 1 click, position 42.74.
- Homepage: 17 impressions, 7 clicks, position 16.
- /international-gpa-calculator (extensionless): 6 impressions, 0 clicks, position 5.
Page rows are not an additive sitewide total; the connector returns dimensioned rows that do not reconcile with the daily property aggregate.

Visible query examples:
- "how to calculate cgpa": 7 impressions, position 66.29.
- "how to calculate cgpa in university": 5 impressions, position 43.
- "gpa calculator europe": 3 impressions, position 82.
- "gpa vs cgpa": 3 impressions, position 82.67.
- "high school gpa calculator for international students": 3 impressions, position 44.67.
These are tiny observed counts, not search-volume estimates. Query rows show zero clicks in this response despite page-level clicks; anonymization and dimension differences mean query rows are not a complete click attribution.

## Sitemap
Search Console reports https://studentcalcglobal.com/sitemap.xml: 30 submitted URLs, 0 errors, 0 warnings; last downloaded 2026-12-04 and last submitted 2026-11-22. This is successful sitemap processing, not proof that all URLs are indexed. The indexed field is deprecated and must not be used as an index count.

## GitHub
- main SHA: 01a440795e61d9ae1c08500ca0e9e3882cc434b1.
- Audit branch: audit/safe-seo-calculator-fixes-2026-11-23.
- Compare main...audit: 56 commits ahead, 0 behind.
- PR search confirms open draft PRs: #13, #11, #10, #8, #7, #6 and #1. Earlier claims that no PRs were open were incorrect; current search confirms these seven.
- PR #13 is open and draft. No merge was performed.
- Audit branch _redirects contains six forced 301 rules: five legacy root article URLs to /articles/ equivalents and /index.html to /. Actual production redirect behavior has not been verified.

## Code review — high-priority finding
The audit branch's shared assets/app.js differs materially from main. Main's shared numeric helper can coerce blank/invalid input to zero and its GPA flow can skip incomplete rows; the audit branch adds explicit blank/invalid checks, rejects partial rows and enforces complete 100% weights for weighted aggregates. The homepage uses /assets/app.js, so this is an active production improvement worth retaining and browser-testing.

The International GPA HTML file is byte-identical on main and audit (blob SHA 1864926a1e73f014904c634ce74e6f354a49132b). Its current inline GPA calculation has validation for paired grade/credit entries, grade range and positive total credits. Do not claim this was newly changed on the audit branch. Test it in-browser, including dynamically added rows, empty fields, grade maximum changes and fractional credits.

The separate audit branch also contains content/accessibility changes and safeguards in country grading data. Keep verified/unverified source status explicit; do not represent all 252 records as verified national grading scales.

## Validation and deployment
- This run made no application source-code change.
- Prior static and arithmetic test results are documented in validation-report.txt, but were not rerun in this session.
- No current-head Netlify deploy-preview check was confirmed in this run.
- Full desktop/mobile browser QA, keyboard-only and screen-reader testing remain outstanding.
- No Lighthouse/Core Web Vitals values are available.

## Priorities
1. Treat the 98.2% matched-period impression fall as the top incident. Obtain finalized Search Console data and per-URL inspection for homepage, Study Hours, CGPA guide and both International GPA variants.
2. Investigate the two International GPA URL forms: Search Analytics shows both extensionless and .html pages. Verify Google-selected canonical and live HTTP redirect chain before changing rules.
3. Test audit-branch assets/app.js in a browser on every page that loads it, particularly empty fields, partial course rows, weight totals, 0/100 boundaries and invalid dates.
4. Review content on Study Hours (88 page impressions, no clicks) and CGPA guide (45 impressions, average position ~59) using page-specific query evidence; do not rewrite titles without adequate query data.
5. Obtain PageSpeed/Core Web Vitals and perform keyboard/screen-reader/mobile testing.
6. Review the seven overlapping open draft PRs and consolidate/reconcile before release. Do not merge a 56-commit batch without a file-by-file review.

## Exact blockers
- Individual URL indexing/Google-selected canonical: direct Search Console API OAuth scope https://www.googleapis.com/auth/webmasters.readonly and access to sc-domain:studentcalcglobal.com. The current Windsor Search Console connector exposes Search Analytics and sitemap summaries, not URL Inspection.
- PageSpeed: google_pagespeed connector is not connected; authorize the connector and supply the site URL https://studentcalcglobal.com/ plus a PageSpeed Insights API key through its secure setup flow. Do not paste the key into chat.
- Production redirect/headers/deploy history: Netlify management connection required.
- AdSense: exact rejection diagnostics from the AdSense Sites page required; no outcome inferred.
- Search Console data is current through Dec 5, leaving Dec 6–7 unavailable in this pull.
