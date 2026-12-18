---
name: ctr-optimization
description: "Improve click-through rate from Search Console data by rewriting titles and meta descriptions and measuring honestly. Use when the user asks about CTR, low clicks despite impressions, striking distance, title rewrites for clicks, or falling traffic with stable rankings."
---

## When to use it
- Pages earn impressions at meaningful positions but few clicks.
- Rankings look stable while clicks fall, suggesting an AI answer above.
- Striking-distance pages, roughly positions 4-20 as a practitioner
  working range, need a push that better titles and snippets can give.
- A title or meta rewrite needs a before-and-after measurement plan.
- Do not use it where the real problem is indexation, intent, or links.
- Pair with `on-page-audit` when metadata problems are broader.
- Pair with `semantic-content-optimization` for snippet answer blocks.

## Inputs needed — do not guess
- GSC Performance data with date range, exported or screenshotted.
- `data/gsc-templates/gsc-query-sheet.md` for query-level records.
- `data/gsc-templates/ctr-tracker.md` for before-and-after tracking.
- `data/audit-templates/url-metadata-audit-sheet.md` for current titles.
- Device and country splits where CTR differs by audience.
- Branded and non-branded queries separated before any judgment.
- The page's real offer, price, date, or author facts usable in snippets.
- If GSC access is missing, CTR work stops at "not checked"; ask for data.

## Exact steps
1. Read GSC correctly: an impression counts even if the link sits below
   the fold, and CTR is clicks divided by impressions.
2. Expect low positions to drag CTR down; there is no universal good CTR,
   so compare against your own pages at similar position, intent, and
   device instead of an external benchmark.
3. Treat average position as the mean of the topmost result per
   impression, varying by device, location, and layout — not a fixed rank.
4. Remember rare queries are withheld or anonymized, and property-level
   and page-level totals differ because aggregation differs.
5. Select candidates: high impressions, meaningful position, and CTR below
   your own comparable pages; separate branded from non-branded first.
6. Check whether an AI Overview or AI Mode answer may sit above the link:
   clicks fall where AI answers appear, cited pages earn more clicks than
   uncited ones, and the GSC generative AI report shows impressions.
7. Rewrite the title: descriptive, concise, important words first since
   display truncates to fit the device, brand concisely at start or end,
   no keyword stuffing, no repeated boilerplate.
8. Use practitioner working ranges as opinion only, roughly 50-60
   characters for titles and 140-160 for meta descriptions.
9. Rewrite the meta description to be unique and specific, including real
   author, date, or price details where they help the click decision.
10. Align title element, H1, and og:title, because Google builds title
    links from several sources and the title tag is a suggestion, not a
    guarantee of what displays.
11. Improve the snippet source text itself, since snippets come mainly
    from page content and the description is used when it fits better.
12. Change one page set at a time, record the date in the CTR tracker,
    wait for enough impressions, then compare same-length periods.
13. Judge results against the page's own baseline and comparable pages,
    and report position movement separately from CTR movement.

- Inspect the live SERP for the main query before rewriting: ads, AI
  answers, videos, and rich results all change what a click requires.
- Check the favicon, site name, and breadcrumb display, since the whole
  result block earns or loses the click, not the title alone.
- Where a page earns a featured snippet, protect the answer block during
  rewrites; a title change should not break the passage that wins it.
- Test one clear hypothesis per rewrite, such as specificity, audience
  naming, or a real date, so results teach something reusable.
- Record competitor titles actually seen in the SERP with the check
  date, instead of assuming what rivals display.

## Output
- A candidate table: URL, query set, impressions, clicks, CTR, position,
  and why the page was selected, all from dated GSC data.
- Title and meta rewrites with the reasoning for each change.
- An AI-answer note where stable rankings and falling clicks suggest one.
- A measurement plan in `data/gsc-templates/ctr-tracker.md`: change date,
  comparison periods, and the comparable-page baseline.
- Results reported only from checked data, with date ranges stated.
- Open questions where offer facts needed for snippets were not supplied.

- A keep-or-revert decision per rewrite once the comparison period ends,
  with the data that justified it.
- Reusable title patterns that worked on this site, labeled as site
  evidence rather than universal rules.

## Quality bar
- No CTR benchmark, click figure, or uplift claim is invented.
- Comparisons use similar position, intent, device, and period length.
- Branded and non-branded performance are never blended into one verdict.
- Rewrites stay honest: no clickbait the page cannot deliver on.
- Title and meta remain unique per page and free of keyword stuffing.
- Qualitative AI-click effects are stated without invented numbers.
- Sample tracker rows are labeled as sample data.

## Failure fixes
- CTR rises but clicks do not: impressions or position fell; report all
  three together instead of celebrating the ratio alone.
- Rewrite shows no change in the SERP: check whether Google built the
  title link from the H1 or og:title and align those sources.
- CTR below peers at the same position: inspect the actual SERP for AI
  answers, rich results, and stronger competitor titles before rewriting.
- Data looks inconsistent between views: recall anonymized rare queries
  and property versus page aggregation differences before doubting GSC.
- Small impression counts swing wildly: wait for more data or group
  similar pages; do not declare a winner on noise.
- Clicks keep falling with stable rankings: strengthen answer-first
  passages and follow-up coverage for citation, and track generative AI
  impressions rather than rewriting titles repeatedly.
- Every rewrite performs the same: the constraint is position or SERP
  layout, not wording; redirect effort to intent, links, or citation.
- Branded CTR drops suddenly: check for sitelink, site name, or
  reputation changes before touching non-branded titles.
