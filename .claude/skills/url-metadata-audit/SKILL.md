---
name: url-metadata-audit
description: "Use when the user asks to audit a URL, title tag, meta description, canonical, robots directives, or indexability, or asks why a page is not indexed. Also use when the user asks to check metadata across pages before a rewrite or migration."
---

# URL and Metadata Audit

Checks the technical basics search engines read first: URL structure,
title element, meta description, canonical, robots directives, and
whether the page can be indexed and shown with a snippet at all. Facts
come from the live page or its source, never from assumption.

## When to use it

- The user asks why a page is not indexed or not showing in results.
- Auditing one page before title, heading, or content work begins.
- Checking metadata across a set of pages for duplicates or gaps.
- Before or after a migration, redesign, or URL change.
- A snippet looks wrong, truncated oddly, or pulled from odd text.
- Canonical or robots settings are suspected of hiding a page.
- Verifying a page is snippet-eligible for AI features and rich results.
- Recording baseline metadata before any optimization change.

## Inputs needed — do not guess

- `data/page.json` — the URL under audit and the page's purpose.
- `data/audit-templates/url-metadata-audit-sheet.md` — the sheet this
  audit fills in, row by row, with check dates.
- `data/audit-templates/on-page-audit-checklist.md` — the wider
  checklist this audit feeds into.
- `data/keyword-templates/keyword-cluster-sheet.md` — intended target
  query, so metadata can be judged against intent.
- `data/gsc-templates/gsc-query-sheet.md` — whether the page draws
  impressions, which is evidence about indexation.
- Access to the live page and its HTML source, or a faithful export;
  if neither exists, findings are labeled not checked.
- The sitemap and robots.txt locations, if the user can supply them.
- CMS constraints: who can change URLs, titles, and canonicals.

## Exact steps

1. Fetch the live page and record final URL after redirects, status
   code, and the date and time of the check.
2. Judge the URL itself: simple descriptive words, hyphens between
   words, lowercase consistency, no long IDs or needless parameters
   where a clean path is possible.
3. Read the title element exactly as served; check it exists, is
   descriptive and concise, unique to this page, and free of repeated
   boilerplate and keyword stuffing.
4. Read the meta description exactly as served; check it exists, is
   unique, describes this page specifically, and is not a keyword list.
5. Check the canonical tag: present, self-referencing for the preferred
   URL, absolute, and pointing at an indexable page, not a redirect.
6. Check robots meta and X-Robots-Tag for noindex, nofollow, nosnippet,
   and max-snippet directives, and record who set them if known.
7. Confirm snippet eligibility: nosnippet and data-nosnippet restrict
   display, and nosnippet also stops AI Overviews and AI Mode drawing
   directly on the page, so flag them when visibility is the goal.
8. Check the main visual title and H1: one clear main title, matching
   the title element's meaning, in the same language and script.
9. Check og:title and other prominent text, since Google builds title
   links from several sources and contradictions invite rewrites.
10. Verify the page is linked from at least one other page on the site
    with a crawlable anchor link; orphan pages are hard to discover.
11. Compare the URL against sitemap and Search Console coverage where
    available; a page in neither, or only in the sitemap, is a flag.
12. Check structured data presence at a glance and route detail to the
    schema skill; markup must match visible page content.
13. Record every finding in `data/audit-templates/url-metadata-audit-sheet.md`
    with severity, evidence, and check date.
14. Separate blockers (not indexable, wrong canonical) from polish
    (wording improvements) so fixes happen in the right order.

## Output

- A completed audit sheet row set: URL, status, title element, meta
  description, canonical, robots directives, H1, og:title, dates.
- Blockers first: anything preventing indexing or snippet display.
- Duplicate or boilerplate metadata flagged across audited pages.
- URL quality notes with a redirect plan if a change is truly needed.
- Orphan-page findings and the internal-link fix they require.
- Severity and evidence for each finding, no unsupported claims.
- Not-checked labels wherever source or access was unavailable.
- Hand-off notes for `title-meta-optimization` and the schema skill.

## Quality bar

- Every value is copied from the served page or source, character for
  character; paraphrased metadata hides the exact problem.
- Title guidance is accurate: Google builds title links automatically
  from the title element, main visual title, headings, og:title, other
  prominent text, anchor text, and links pointing to the page.
- The title element is treated as the strongest suggestion, not a
  guarantee of what Google displays.
- Snippet guidance is accurate: snippets come primarily from page
  content, and the meta description is used when it describes the page
  better for that query, so both must be genuinely descriptive.
- URL changes are recommended sparingly, always with a permanent
  redirect (301 or 308), updated internal links, and sitemap updates.
- Lowercase consistency is enforced in recommendations so one page
  does not exist under several case variants.
- No metadata recommendation stuffs keywords; stuffing titles, meta
  descriptions, or alt text violates spam policy and helps nobody.
- Indexability verdicts cite evidence: directives found, status code,
  Search Console impressions, or an explicit not-checked label.
- Retired rich-result types are not chased; schema notes only flag
  types Google still supports in its gallery as of late 2026.
- Dates travel with findings, because metadata changes underfoot.

## Failure fixes

- Page returns an error or redirect loop: stop metadata work, report
  the status evidence, and route the fix to whoever controls hosting.
- Canonical points to another page unintentionally: flag as a blocker,
  explain the page is asking Google to index the other URL instead.
- Noindex found on a page meant to rank: confirm intent with the user
  before recommending removal; some pages are hidden on purpose.
- Title element missing or duplicated site-wide: route to
  `title-meta-optimization` with the audit sheet as evidence.
- Snippet shows odd text: check whether the meta description is absent
  or generic, and whether prominent page text contradicts it.
- URL is ugly but ranking and linked: usually keep it; a cosmetic URL
  change costs redirects and risk for little gain, and say so plainly.
- Source access unavailable: audit what is visible, label the rest not
  checked, and ask for source access or an export to finish.
- Directives conflict between robots.txt and meta tags: record both,
  explain which Google honors for indexing versus crawling, and ask
  who owns the configuration before recommending a change.
