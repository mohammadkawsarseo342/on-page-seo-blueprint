---
name: internal-linking
description: "Plan and fix internal links, anchor text, orphan pages, and hub-and-spoke clusters. Use when the user asks for internal linking, link silos, orphan pages, anchor text, click depth, or why a page is not being found."
---

## When to use it
- Important pages get little traffic, few impressions, or no indexation.
- A cluster of related pages needs a hub-and-spoke structure.
- Anchors are vague, stuffed, duplicated, or point to the wrong page.
- New pages were published without links from existing relevant pages.
- A merge or URL change left internal links pointing at redirects.
- Do not chase an ideal links-per-page number; none exists.
- Pair with `on-page-audit` when linking is part of a full-page review.
- Pair with `content-brief-builder` to plan links before writing.

## Inputs needed — do not guess
- A crawl or sitemap export of real URLs, with the date it was taken.
- `data/page.json` for priority pages, clusters, and target intents.
- `data/keyword-templates/keyword-cluster-sheet.md` for cluster groupings.
- GSC Pages data if indexation or impressions are part of the claim.
- The current internal links per priority page, from a crawl, not memory.
- Which pages are money pages, hubs, spokes, or support content.
- If the URL list is incomplete, say so; orphan findings are then partial.
- Redirect and canonical status for any URL about to receive new links.

## Exact steps
1. Confirm every page the user cares about is linked from at least one
   other page; Google finds pages mainly through links.
2. Find orphans by comparing crawl results against the sitemap and GSC:
   URLs in the sitemap with no internal links are the first fix list.
3. Verify links are real `<a href>` links; onclick handlers and styled
   spans are not reliably crawlable and must be replaced.
4. Build clusters as hub-and-spoke, a practitioner pattern: the pillar
   links to every spoke, each spoke links back to the pillar and to two
   or three genuinely related siblings.
5. Check click depth from the homepage; within roughly three clicks is a
   common practitioner working target, not a Google rule.
6. Place links in main content near the statement they support; main-
   content links carry more meaning than boilerplate footer links.
7. Write anchor text that is descriptive, reasonably concise, and relevant
   to both the source and destination pages; "click here" is poor anchor
   text and gets rewritten.
8. Vary anchors naturally across links to the same page, with no stuffing,
   and never send the same anchor text to two different pages.
9. Treat image link alt text as the anchor text and write it accordingly.
10. Link new pages from the hub and siblings at publish time, and add a
    link from the new page back out; never publish into isolation.
11. After any merge, update internal links and the sitemap to the surviving
    URL instead of relying on the redirect chain.
12. Prune or retarget links to redirected, canonicalized, or noindexed
    URLs so equity and users land on the intended page.
13. Re-crawl after changes and diff the link graph against the plan.

- Check pagination, filter, and faceted URLs do not absorb the internal
  links meant for the canonical category or hub page.
- Confirm breadcrumb links reflect the real hierarchy and use the same
  descriptive naming as the destination pages.
- Audit footer and sidebar links separately; boilerplate links should
  support navigation, not substitute for in-content linking.
- Look for pages linked only from a sitemap, an XML file, or a single
  low-value page, and upgrade their source pages.
- Verify anchor text on the hub matches each spoke's actual topic, so
  readers can predict the destination before clicking.
- After a redesign, re-check that template links survived; navigation
  changes silently orphan sections more often than content edits do.
- Keep a simple link map for the cluster so new spokes slot into the
  structure instead of being appended wherever space allows.

## Output
- An orphan list with the source pages that should link to each orphan.
- A cluster map: pillar, spokes, sibling links, and missing connections.
- An anchor rewrite table: source page, old anchor, new anchor, target.
- A click-depth report for priority pages, labeled as a working target.
- A fix list for non-crawlable links, redirect links, and duplicate anchors.
- Open questions where page priority or cluster membership is unconfirmed.
- The crawl date and source behind every link claim made.

- A before-and-after link count per priority page, from crawl data with
  dates, showing exactly what the fix changed.
- A publish-time linking checklist: hub link, sibling links, outbound
  link back, and anchor wording recorded before the page goes live.

## Quality bar
- Every priority page has at least one real, crawlable internal link.
- Anchors describe the destination honestly and read naturally in context.
- No anchor is stuffed, repeated mechanically, or split across two targets.
- Links help the reader at the point of need, not only the crawler.
- Hub, spoke, and sibling relationships match the cluster sheet.
- No link points at a redirect when the final URL is known.
- Findings state their data source and date; unchecked areas say so.

## Failure fixes
- Page indexed but invisible: check internal links and intent match before
  rewriting content; an unlinked page is a discovery problem first.
- Orphans keep appearing: add a publish checklist step that requires hub
  and sibling links before any new URL goes live.
- Anchors look optimized to a fault: vary wording, shorten, and remove
  exact-match repetition that reads unnaturally.
- Two pages compete for one query: check whether internal anchors send
  mixed signals, then diagnose cannibalization in `on-page-audit`.
- Depth is fine but spokes still weak: strengthen hub content and sibling
  relevance instead of adding boilerplate links everywhere.
- Links added but nothing changes quickly: re-crawl to confirm the links
  exist in rendered HTML, then measure in GSC over a stated period.
- Links exist but in JavaScript-only menus: replace critical navigation
  with real links in rendered HTML and re-crawl to confirm.
- Hub page links everywhere but ranks for nothing: the hub itself may
  lack intent focus; brief it as a real page, not a link list.
- Sibling links feel forced: relevance beats symmetry, so link fewer
  siblings well rather than every spoke to every other spoke.
