---
name: gsc-data-analysis
description: "Use when the user asks to analyze Google Search Console data, find striking-distance queries, explain clicks impressions CTR or average position, or diagnose keyword cannibalization. Also use when the user shares a Search Console export and asks what it means."
---

# GSC Data Analysis

Reads Google Search Console performance data honestly: what the numbers
mean, what they cannot mean, and which pages deserve work first. Every
figure in the output traces to a dated export; nothing is estimated and
presented as measured.

## When to use it

- The user shares a Search Console export and asks what it shows.
- Finding queries close to page one that a content improvement could lift.
- Explaining a drop or rise in clicks, impressions, or position.
- Checking whether two pages compete for the same query.
- Deciding which pages to improve first with limited time.
- Reviewing title and snippet performance after a metadata change.
- Verifying whether a page is indexed and drawing impressions at all.
- Preparing a before-and-after record for an on-page change.

## Inputs needed — do not guess

- `data/gsc-templates/gsc-query-sheet.md` — queries with clicks,
  impressions, CTR, and average position, plus export date and range.
- `data/gsc-templates/ctr-tracker.md` — dated title changes and the
  observations recorded after each change.
- `data/page.json` — which pages matter to the business and why.
- `data/keyword-templates/keyword-cluster-sheet.md` — intended mapping,
  so actual queries can be compared against intended ones.
- The property type and filters used for the export, if recorded.
- Device, country, and search-type breakdowns when the question needs
  them; without them, say the breakdown was not checked.
- If no export exists, ask for one or for Search Console access details
  the user can provide; never fabricate performance numbers.
- Date range matters: a few days of data supports weaker claims than
  three months, and the output must say which range was used.

## Exact steps

1. Record the export date, date range, property, and filters at the top
   of the analysis; every later claim inherits those limits.
2. Sanity-check totals: property-level and page-level aggregation can
   differ, and rare queries are withheld or anonymized, so query rows
   may not sum to the property total. Note this, do not force a match.
3. Sort queries by impressions to see demand the page already touches,
   then by clicks to see what actually earns visits.
4. Interpret CTR correctly: clicks divided by impressions, dragged down
   by low positions; an impression counts even when the link sat below
   the fold and was never seen.
5. Interpret average position correctly: the mean of the topmost result
   position per impression, varying by device, location, and layout.
6. Flag striking-distance queries, a practitioner term for roughly
   positions 4 to 20, as candidates for content and link improvements;
   label the range as a working convention, not a Google standard.
7. Compare CTR only against the site's own pages at similar position,
   intent, and device; there is no universal good CTR to benchmark to.
8. Diagnose cannibalization: filter one query, open the Pages tab, use
   three or more months, and check whether two own URLs swap places
   for the same query with the same intent.
9. For each cannibalized query, name the survivor by backlinks, clicks,
   and history, then route the fix to `keyword-clustering`.
10. Spot intent drift: queries the page attracts that belong to another
    cluster, and intended queries the page never appears for.
11. Check the generative AI report in Search Console where available;
    it shows impressions in AI features, and absence of data is
    recorded as not checked, not as zero.
12. Rank opportunities by evidence strength: high impressions, near
    page-one positions, intent fit, and business value from page.json.
13. Write findings into `data/gsc-templates/gsc-query-sheet.md` notes
    and log any title change into `data/gsc-templates/ctr-tracker.md`.
14. End with the next action per page and what to re-measure, and when.

## Output

- An analysis header: export date, range, property, filters, limits.
- Top queries by impressions and by clicks, with position context.
- A striking-distance list with the page, query, and suggested fix type.
- CTR observations compared only within the site's own similar pages.
- Cannibalization findings with competing URLs and survivor reasoning.
- Intent-drift notes: wrong queries attracted, intended queries missing.
- A prioritized action list tied to business value, not vanity metrics.
- Explicit "not checked" labels for breakdowns or reports not reviewed.

## Quality bar

- No invented statistics: every number comes from the dated export, and
  qualitative claims stay qualitative when data is thin.
- CTR is never judged against an external benchmark figure; position,
  intent, device, and result features explain most variation.
- Average position is never read as a fixed rank; it is a mean across
  impressions that shifts with device, location, and layout.
- Anonymized and withheld rare queries are acknowledged, so missing
  rows are not mistaken for zero demand.
- AI Overview and AI Mode impact is described qualitatively: clicks
  tend to fall where AI answers appear, and cited pages tend to earn
  more clicks than uncited ones; no percentages are attached.
- Before-and-after comparisons use matched date ranges and note any
  seasonality or site changes that could explain movement instead.
- Title-change effects are tracked in the CTR tracker with dates, and
  enough time is allowed before judging; a few days proves little.
- Recommendations name the skill that executes them, so analysis turns
  into sequenced work rather than a report nobody acts on.
- Sample rows in templates are never reported as the site's real data.
- The user can re-run the same export later and compare like with like.

## Failure fixes

- Export missing or undated: stop, ask for a dated export, and offer
  the exact clicks to produce one; do not analyze from memory.
- Totals do not reconcile: explain aggregation differences and withheld
  queries, then analyze trends rather than forcing arithmetic.
- CTR looks low at a low position: explain the position effect before
  recommending a title rewrite; fix ranking inputs first.
- Two URLs swap for one query: treat as cannibalization only when
  intent is the same; different intents may both legitimately rank.
- Sudden impression drop: check indexability and manual actions first
  via `url-metadata-audit`, then content or demand explanations.
- Query data too sparse: widen the date range, aggregate by page or
  cluster, and downgrade claim strength in the output accordingly.
- User asks what CTR they should have: explain why no universal figure
  exists and build the comparison from their own similar pages.
- AI feature impressions unclear: check the generative AI report, and
  if unavailable, record not checked rather than assuming zero.
