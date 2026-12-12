# How to audit alternate pages with proper canonical tags

Use this checklist when Google Search Console reports **Alternate page with proper canonical tag**. The goal is to decide whether the preferred page is indexed and serves the same visitor need as the alternate.

## Start with the exact URL

- [ ] Copy one full example from the Page indexing report. Preserve its query string.
- [ ] In URL Inspection, record the user-declared canonical, Google-selected canonical and last crawl date from the indexed report.
- [ ] Inspect the Google-selected URL separately and record its indexing status.
- [ ] Open both pages signed out. Compare the product or main content, language, availability and task a visitor can complete.
- [ ] If the site changed after Google's last crawl, record the deployment date alongside the inspection.

## Decide what to change

| Finding | Action |
| --- | --- |
| A newsletter variant shows the same product and Google indexed the intended clean URL | Keep the campaign link. Use the clean address in internal navigation and the sitemap. |
| A repair guide points to a sales page even though it answers a distinct search | Inspect the guide template. Correct the canonical if the guide should appear independently, then test another guide using the template. |
| An old address redirects to a new page that still declares the old address | Update the new page's canonical and internal links to the final address. Verify the redirect and final response. |
| Canonicals agree but the page is marked “Crawled – currently not indexed” | Record the indexing status separately. The matching declarations alone do not identify the cause. |

## Example from SEOGlint

On December 11, 2026, all **40 sitemap URLs** in the audit returned HTTP 200 and matched Google's selected canonical. **39 were indexed.** The SEO title length guide was the remaining page. Its inspection showed no competing canonical.

Three homepage referral URLs came from a separate Search Console report:

- `/?ref=navs.site`
- `/?ref=indiehackers.com`
- `/?ref=saasearch.io`

For each referral URL, Google selected the clean homepage. A separate inspection confirmed that homepage was indexed. SEOGlint kept all three referral links.

## Reusable inspection log

Keep one row per exact URL so a spreadsheet deduplication step preserves each referral variant.

| Inspected URL | Discovery source | Declared canonical | Google-selected canonical | Last Google crawl | Selected URL indexed? | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## Resources

- [SEOGlint case study and interactive decision tool](https://www.seoglint.com/blog/alternate-page-with-proper-canonical-tag.html)
- [Download the 40 sitemap URL inspection records (CSV)](https://www.seoglint.com/data/seoglint-canonical-audit.csv)
- [Google Search Console URL Inspection help](https://support.google.com/webmasters/answer/9012289)
