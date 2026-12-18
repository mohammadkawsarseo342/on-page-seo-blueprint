---
name: on-page-audit
description: "Audit a single page or page set for title, meta, headings, content, links, schema, and cannibalization. Use when the user asks for an on-page audit, page review, SEO check, cannibalization diagnosis, or why a page underperforms."
---

## When to use it
- A page underperforms and the cause is not yet isolated.
- A refresh, merge, or rewrite decision needs evidence first.
- Two or more own URLs may be cannibalizing the same query and intent.
- A site migration or redesign needs page-level verification.
- The user wants findings tied to fixes, not a generic checklist dump.
- Do not audit from memory; every finding needs a checked source and date.
- Pair with `ctr-optimization` when impressions exist but clicks lag.
- Pair with `internal-linking` when discovery or anchors are the issue.

## Inputs needed — do not guess
- The URL list in scope and the live pages, checked on a stated date.
- `data/page.json` for intended intent, cluster, and priority per page.
- `data/audit-templates/url-metadata-audit-sheet.md` for title and meta.
- `data/audit-templates/on-page-audit-checklist.md` for the audit pass.
- `data/audit-templates/output-quality-checklist.md` before delivery.
- `data/reporting-templates/audit-report-template.md` for the report.
- GSC Performance data with date range, if performance claims are made.
- Crawl data for links, orphans, status codes, and canonicals.
- Anything not checked is written as "not checked", never assumed fine.

## Exact steps
1. Record intent and cluster ownership per page, then check the page type
   and format still match what ranks for that intent.
2. Audit the title element: present, descriptive, concise, unique, no
   keyword stuffing, no repeated boilerplate, brand concisely placed,
   one clear main title matching the H1, same language as the page.
3. Remember Google builds title links automatically from the title
   element, main visual title, headings, og:title, prominent text, anchor
   text, inbound links, and WebSite structured data; the title tag is the
   strongest suggestion, not a guarantee of display.
4. Audit the meta description: unique per page, specific, no keyword
   lists; snippets come mainly from page content, with the description
   used when it describes the page better for that query.
5. Check snippet controls where present: nosnippet, max-snippet, and
   data-nosnippet restrict display, and nosnippet also stops AI Overviews
   and AI Mode drawing directly on the page.
6. Audit headings for hierarchy and descriptiveness, content for intent
   coverage and first-hand value, and images for honest alt text.
7. Audit the URL: simple descriptive words, hyphens, no long IDs or
   parameters; flag any change that would need a permanent redirect.
8. Audit internal links: crawlable `<a href>` links, descriptive anchors,
   orphan status, hub-and-spoke fit, and links to redirects.
9. Audit schema: supported type, properties matching visible text, valid
   JSON-LD, no self-serving review markup, no retired-type expectations.
10. Diagnose cannibalization in GSC Performance: filter the query, open
    the Pages tab, use three or more months, and look for two or more own
    URLs swapping for the same query and same intent.
11. Recommend cannibalization fixes by case: merge with a 301 or 308,
    differentiate intent, canonicalize near-duplicates, or noindex; then
    update internal links and the sitemap after any merge.
12. Score nothing with invented numbers; rank findings by impact and
    effort in words, with evidence attached to each finding.
13. Run the output quality checklist before the report leaves your hands.

- Check indexation basics per URL: status code, canonical target, robots
  directives, and whether the page appears in the sitemap as itself.
- Verify the page is linked internally from relevant pages, since an
  orphaned page can look like a content problem when it is a link problem.
- Compare the rendered page against the source where JavaScript builds
  content, so audited text is the text search engines can see.
- Flag duplicate titles, descriptions, and headings across the set, not
  only within a single page, using the metadata audit sheet.
- Note page experience basics that block reading: intrusive popups,
  unreadable contrast, or content hidden behind interaction.

## Output
- A report in `data/reporting-templates/audit-report-template.md` format.
- Findings grouped: metadata, headings, content, links, schema, intent.
- A cannibalization verdict per suspect query, with GSC evidence or an
  explicit "not checked" where data was unavailable.
- Fix instructions exact enough to hand to a developer or writer.
- A priority order with reasoning, not invented impact figures.
- Open questions and unchecked areas listed plainly at the end.

- A recheck plan: what to verify after fixes ship, in which tool, and
  after how much time, so the audit closes the loop.
- A keep list naming what already works and must not be changed during
  fixes, protecting rankings the page already earns.

## Quality bar
- Every finding cites the page element, source, and check date.
- Title and meta advice respects how Google actually builds snippets.
- No statistic, volume, or ranking figure appears without a real source.
- Retired schema types are never recommended as visibility plays.
- Cannibalization is diagnosed from data, not from similar titles alone.
- Fixes preserve what works; the audit does not rewrite by default.
- Sample rows in sheets are labeled as sample data.

## Failure fixes
- Audit says fine but page still lags: recheck intent fit, internal
  links, and whether an AI answer sits above the result in the SERP.
- Title link shows different text: align title element, H1, og:title,
  and prominent on-page title instead of stuffing the title tag harder.
- Snippet ignores the meta description: make the description genuinely
  more descriptive for the query, or accept the content snippet if better.
- Merge recommended but risky: confirm intent overlap in GSC first, keep
  the stronger URL, redirect permanently, and update links and sitemap.
- Findings overwhelm the user: deliver the top fixes first with the full
  report attached, ordered by impact and effort.
- Data missing mid-audit: stop, mark the section not checked, and ask for
  GSC or crawl access rather than filling gaps with assumptions.
- Fixes ship but findings return: add the audit checks to the publish
  checklist so new pages inherit the standards automatically.
- Audit scope creeps sitewide: finish the agreed URL set first, then
  propose the wider crawl as a separate, scoped piece of work.
