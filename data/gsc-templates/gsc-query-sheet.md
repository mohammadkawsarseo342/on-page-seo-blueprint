# GSC Query Sheet

One row per query + page pair, recorded from a real Google Search Console
export or a real look at the Performance report. This sheet records what GSC
actually showed — nothing else.

## Instructions

- Record only figures you actually saw in GSC, and always with the date range
  and the property they came from. If you have not checked, write
  **"not checked"** — never fill in a plausible number.
- Access to GSC is granted by the property owner through Google's own screens
  (Settings → Users and permissions in Search Console). Never ask for or
  accept a Google password in chat, email, or a document.
- **Branded Y/N:** mark Y when the query contains the business name or a clear
  misspelling of it. Keep branded and non-branded rows separable; they behave
  differently and mixing them hides what is really happening.
- **Intent:** informational, navigational, commercial investigation,
  transactional, local — the searcher's intent, judged from the query wording.
- **Action:** the concrete next step for this row (for example: improve title,
  add internal link, merge with another page, leave alone, ask client). "Leave
  alone" is a valid action.
- **Checked date:** the date you recorded the row. GSC data changes; an old
  row without a checked date cannot be trusted later.

## Metric interpretation warnings — read before drawing conclusions

- **Impressions are not "people who saw it."** An impression is counted when
  a result is loaded on a results page, including results far below the fold
  that nobody scrolled to. High impressions with low clicks can simply mean
  the page appears low on the page, not that the title is bad.
- **Average position is a mean of the topmost result.** For each impression,
  GSC takes the position of the highest-ranking URL from the property, then
  averages across impressions. It is an average, not a fixed rank: a page can
  average position 8 while appearing anywhere from the top to page two
  depending on the searcher, device, and location.
- **There is no universal "good" CTR.** Click-through rate depends on the
  query, the intent, branded vs non-branded, the device, and what else is on
  the results page (ads, maps, AI Overviews, other features). Compare a row
  against its own past over equal periods, not against a benchmark percentage
  from an article.
- **Rare queries are withheld.** GSC does not show every query; low-volume
  queries are omitted for privacy, so the rows you see will not add up to the
  totals in the report. Absence of a query in the export does not prove nobody
  searched it.
- **Position and CTR move for many reasons** — seasonality, competitors,
  Google changes, the page itself. One row changing is a prompt to look, not
  proof of a cause.

## Query table

Property: [GSC property, e.g. sc-domain:example.com — replace with the real one]
Export/report date: [YYYY-MM-DD]

| Query | Page | Clicks | Impressions | CTR | Avg. position | Device | Country | Date range | Branded (Y/N) | Intent | Action | Checked date |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |

## Before you use this sheet in a deliverable

- [ ] Every figure came from GSC and carries its date range and property.
- [ ] Branded and non-branded rows are distinguishable.
- [ ] No conclusion treats impressions as views, average position as a fixed
      rank, or CTR as comparable to a universal benchmark.
- [ ] Rows you did not check say "not checked", not a guessed number.
