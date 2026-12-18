---
name: keyword-clustering
description: "Use when the user asks to group keywords, cluster keywords by intent, map keywords to pages, decide which keywords belong on one page, or fix keyword cannibalization. Also use when the user asks which page should target which keyword."
---

# Keyword Clustering

Groups keywords by shared intent and results-page overlap, assigns one
primary cluster to each page, and maps every cluster to exactly one URL.
Done well, this prevents two of the user's own pages competing for the
same query with the same intent.

## When to use it

- The user has a keyword list and asks how to group or organize it.
- Planning which pages to build and what each page should target.
- Two existing pages seem to target the same topic or query.
- A page attracts queries that clearly belong to a different page.
- Before writing titles and headings, when the target query is unclear.
- Merging, splitting, or retiring pages and needing a clean map.
- After intent analysis, to turn intent labels into page assignments.
- When internal linking needs a hub-and-spoke structure to follow.

## Inputs needed — do not guess

- `data/page.json` — site, topic scope, existing page inventory.
- `data/keyword-templates/keyword-cluster-sheet.md` — the raw keyword
  list with any source, date, and intent labels already recorded.
- `data/gsc-templates/gsc-query-sheet.md` — real queries per page, the
  strongest evidence of what each page already attracts.
- `data/competitor-templates/competitor-gap-sheet.md` — topics rivals
  cover, for spotting clusters the site is missing entirely.
- The live results pages for borderline keywords, checked with date,
  location, and device noted.
- Existing URLs and their current titles, so mapping respects reality.
- No invented search volumes: if a volume column is empty, it stays
  empty or is filled only from a named, dated source the user supplies.
- Business priorities from the user: which services or products matter.

## Exact steps

1. Load the keyword list and remove exact duplicates, keeping variants
   that signal different intent, such as price, near me, or how to.
2. Attach the intent label from `search-intent-analysis` to each keyword;
   cluster within an intent first, never across intents by wording alone.
3. For borderline pairs, check results-page overlap: if the same pages
   rank for both queries, that is practitioner evidence they belong in
   one cluster; if different pages rank, keep them apart.
4. Name each cluster after its primary query, written the way a searcher
   would type it, not stuffed with modifiers.
5. Choose one primary keyword per cluster and list supporting variants
   and related terms beneath it; variants inform copy, not density.
6. Map each cluster to exactly one target URL: existing page, planned
   page, or explicitly "no page yet" with a reason.
7. Check the map for collisions: two URLs assigned the same cluster, or
   one URL assigned two clusters with different intents. Resolve both.
8. Check against Search Console data: if two live URLs already draw the
   same query with the same intent, flag possible cannibalization.
9. Decide the survivor page for any collision by backlinks, clicks,
   history, and intent fit, using dated data only.
10. Plan the fix per collision: merge and permanently redirect, or
    differentiate intent through title, H1, angle, and internal links.
11. Order clusters into hub-and-spoke groups where a pillar page links
    to spoke pages and spokes link back and to relevant siblings.
12. Record cluster, intent, primary keyword, variants, target URL, and
    status in `data/keyword-templates/keyword-cluster-sheet.md`.
13. Mark every cluster not checked against a live results page as such.
14. Hand the finished map to title, heading, and internal-linking work.

## Output

- A cluster table: cluster name, intent, primary keyword, variants,
  target URL, and status (existing, planned, merge, differentiate).
- A collision list naming the competing URLs and the chosen fix.
- Hub-and-spoke groupings that internal linking can follow directly.
- Clusters with no page yet, separated into build, later, and skip.
- Evidence notes: which clusters were checked against live results
  pages, on what date, and which remain unchecked hypotheses.
- Updated `data/keyword-templates/keyword-cluster-sheet.md` as the
  single source of truth for keyword-to-page mapping.
- No volume, difficulty, or traffic figures that lack a dated source.
- A short list of decisions the user must confirm before pages merge.

## Quality bar

- One primary cluster per page and one page per cluster; exceptions are
  named, justified by genuinely different intents, and recorded.
- Clustering follows shared intent and results-page overlap, the
  practitioner method, not word similarity alone; similar words with
  different intent stay in different clusters.
- Multiple pages for similar queries are fine when intents genuinely
  differ, and the sheet says what that difference is.
- No keyword density target appears anywhere; copy uses related terms
  and named entities naturally, with entities named clearly.
- Cannibalization is diagnosed from evidence: same query, same intent,
  Google swapping between the site's own URLs over time.
- Merge fixes use a permanent redirect (301 or 308), which acts as a
  canonical signal; a temporary 302 does not serve that purpose.
- Canonical tags are reserved for near-duplicates that must stay live,
  and noindex for pages with no search value, not as merge shortcuts.
- After any merge, internal links and the sitemap are updated to point
  at the survivor, and the plan says so explicitly.
- Sample keywords, if any were used to illustrate format, stay labeled.
- The map is usable by a writer without further interpretation.

## Failure fixes

- Keyword list has no sources or dates: label the whole sheet undated,
  cluster by intent only, and ask for the source before prioritizing.
- Two clusters look identical: check results-page overlap live; merge
  them if the same pages rank, keep both if intents truly differ.
- One page attracts two intents in Search Console: split the weaker
  intent into its own page or accept the mix and record why.
- Survivor choice is unclear: compare backlinks, clicks, and history
  from dated exports; if data is missing, ask instead of guessing.
- User wants one page per keyword variant: explain cannibalization
  plainly and show how variants strengthen one strong page instead.
- Cluster has no business value: mark it skip with a reason rather than
  building a page nobody on the team will maintain.
- Planned page duplicates an existing one: map the cluster to the
  existing URL and route the work to improving that page instead.
- Redirects already in place point at retired URLs: flag them for the
  audit checklist so chains and loops get cleaned up.
