# Starter Prompts — Keyword & Intent Work

Copy-paste prompts for keyword clustering and search-intent work. Replace the
bracketed parts with real values. Every prompt assumes the honesty rules of
this pack: real facts only, "not checked" instead of invented numbers, and no
ranking guarantees.

## 1. Build clusters from a real page list

> Read `data/page.json` and my list of existing pages at [path or paste list].
> Group the topics into keyword clusters where each cluster has one search
> intent and one target URL. Use the format in
> `data/keyword-templates/keyword-cluster-sheet.md`. Leave search volume as
> "not checked" — do not estimate volumes. Flag any cluster where two
> existing pages compete for the same intent.

## 2. Classify intent for a query list

> Here is a list of real queries from [GSC export / client / other named
> source, with date]: [paste queries]. Classify each query's intent
> (informational, navigational, commercial investigation, transactional,
> local) and say in one line what the searcher is trying to do. If a query is
> ambiguous, say so and name the two most likely intents instead of forcing
> one.

## 3. Map clusters to pages (find the gaps)

> Using `data/keyword-templates/keyword-cluster-sheet.md` and the page facts
> in `data/page.json`, map each cluster to an existing page or mark it "no
> page yet". For "no page yet" clusters, say whether the business actually
> offers the thing the searcher wants. Do not recommend a page for a service,
> product, or location the business does not really have.

## 4. Turn GSC queries into cluster candidates

> Here is a GSC query export for [property] covering [date range]:
> [paste or attach]. Group the queries into clusters by shared intent. Keep
> the real clicks, impressions, and average position from the export with the
> date range attached. Do not add search-volume figures from anywhere else;
> write "not checked" for volume.

## 5. Check one page against its cluster

> The page at [URL] is meant to serve the cluster "[cluster name]" from
> `data/keyword-templates/keyword-cluster-sheet.md`. Read the page and tell
> me: does its title, H1, and opening content match that cluster's intent?
> Quote the exact title and H1 you found. List mismatches as questions to
> confirm, not as facts about what searchers want.

## 6. Supporting keywords without stuffing

> For the cluster "[cluster name]" (primary keyword: [keyword], intent:
> [intent]), list supporting keywords and related entities a helpful page on
> this topic would naturally cover. Base them on the real services and facts
> in `data/page.json`. Do not give search volumes or difficulty scores unless
> I provide them from a named tool.

## 7. Local cluster sanity check

> The business serves [real service area from data/page.json]. Review the
> local clusters in `data/keyword-templates/keyword-cluster-sheet.md` and
> flag any cluster targeting a place the business does not really serve.
> Suggest removing or parking those rows rather than building pages for them.

## 8. Cannibalization check

> Compare the "Target URL" and "Current page" columns in
> `data/keyword-templates/keyword-cluster-sheet.md` with this GSC page data
> for [date range]: [paste or attach]. List clusters where more than one page
> is getting impressions for the same intent, with the real figures and date
> range. Recommend which page should own the cluster and why, based on intent
> match — not on invented traffic claims.

## 9. Prioritize clusters honestly

> Prioritize the clusters in `data/keyword-templates/keyword-cluster-sheet.md`
> using only what is recorded there: GSC figures with dates, whether a page
> exists, and whether the business really offers the service. Where data is
> missing, say "not checked" and treat the cluster as unranked rather than
> guessing its value. Do not promise rankings or traffic for any cluster.

## 10. Update the sheet after a check

> I just checked [tool name] on [date] for these keywords: [paste keyword +
> figure pairs exactly as the tool showed them]. Update the search-volume
> column in `data/keyword-templates/keyword-cluster-sheet.md` with the figure,
> the tool name, and the date for those rows only. Leave every other row as
> "not checked".
