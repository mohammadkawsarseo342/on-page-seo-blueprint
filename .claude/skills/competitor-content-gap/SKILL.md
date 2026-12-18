---
name: competitor-content-gap
description: "Use when the user asks what competitors cover that they do not, for a content gap analysis, why competitors rank higher, or which subtopics and questions a page is missing. Also use when the user asks how to make a page more complete than ranking rivals."
---

# Competitor Content Gap

Compares the user's page against the pages that actually rank for its
cluster, and turns the difference into an honest improvement list:
missing subtopics, entities, questions, formats, and proof. The goal is
a genuinely better page for searchers, never a copy of a rival.

## When to use it

- The user asks what competitors cover that their page does not.
- A page is stuck below rivals despite matching intent and format.
- Planning a rewrite and needing a completeness checklist first.
- Deciding which subtopics, questions, or examples to add.
- Checking whether a topic needs original data, tools, or media.
- Before building a new page in a competitive cluster.
- When AI answers cite rivals and the user asks why not their page.
- Reviewing whether headings cover the topic as fully as ranking pages.

## Inputs needed — do not guess

- `data/page.json` — the page, its goal, audience, and constraints.
- `data/keyword-templates/keyword-cluster-sheet.md` — the cluster and
  primary query the comparison is anchored to.
- `data/competitor-templates/competitor-gap-sheet.md` — competitor URLs
  already recorded, with check dates; stale rows get re-checked.
- `data/gsc-templates/gsc-query-sheet.md` — queries the page already
  draws, so gaps are judged against real demand signals.
- The live results page for the primary query, dated, with location and
  device noted, to identify who actually ranks today.
- The full text or headings of the top ranking pages, read directly;
  never summarize a competitor page nobody opened.
- What the user can uniquely offer: experience, data, photos, tools,
  credentials, local knowledge. Ask if this is unrecorded.
- No invented competitor traffic, rankings history, or backlink counts.

## Exact steps

1. Confirm the cluster, primary query, and intent before comparing;
   comparing against pages serving a different intent misleads.
2. Capture the current ranking set from the live results page, with
   date, location, and device recorded in the gap sheet.
3. For each ranking page, record page type, format, and angle: guide,
   comparison, product page, tool, video-led, or local page.
4. Extract each page's heading outline to see which subtopics and
   follow-up questions the ranking set consistently covers.
5. List entities named across rivals: products, places, people, methods,
   standards. Consistent naming of entities helps clarity; note which
   entities the user's page never mentions.
6. Note answer shapes: question headings with a self-contained answer
   directly below, lists, and tables that match the query shape.
7. Note proof elements: original photos, first-hand experience, data,
   author credentials, reviews, pricing detail, or worked examples.
8. Note media and usability: images with descriptive alt text, video,
   calculators, downloads, and how scannable the page is on mobile.
9. Build the gap table: element, rivals covering it, user's page status
   (present, thin, missing), and searcher value of adding it.
10. Separate table stakes from differentiators: what every ranking page
    has, versus what could make the user's page the best answer.
11. Filter gaps through honesty: only recommend additions the user can
    support with real experience, data, or expertise.
12. Prioritize gaps by searcher value and effort, not by rival word
    counts; there is no word-count target to match.
13. Write findings into `data/competitor-templates/competitor-gap-sheet.md`
    with check dates, and hand heading gaps to `heading-silo-architecture`.
14. Flag any gap that really signals a separate cluster and page, and
    route it back to `keyword-clustering` instead of bloating this page.

## Output

- The ranking set used, with date, location, and device of the check.
- A gap table: subtopics, entities, questions, formats, and proof,
  each marked present, thin, or missing on the user's page.
- Table-stakes items separated from genuine differentiators.
- A prioritized addition list with the searcher value of each item.
- Original-content opportunities only the user can credibly supply.
- Items deliberately not recommended, with the reason recorded.
- Updated `data/competitor-templates/competitor-gap-sheet.md`.
- Not-checked labels for any rival page that could not be read.

## Quality bar

- Every competitor claim traces to a page actually opened and dated;
  no rival is described from memory or from its title alone.
- Coverage gaps are judged by searcher need, not by matching rival
  length; longer is not automatically more helpful.
- People-first standard: additions must help the reader complete their
  task, not merely echo what rivals wrote for search engines.
- Experience and expertise are shown, not asserted: first-hand detail,
  real examples, and named qualified authors where relevant.
- For YMYL topics, trust gaps (credentials, sourcing, accuracy) rank
  above cosmetic gaps, because trust carries more weight there.
- Answer-first passages are recommended where a question deserves a
  direct answer; such passages also serve featured snippets and AI
  citation, which Google selects automatically and nobody can claim.
- No copying: structure and coverage can be learned from, wording and
  original assets cannot be lifted from competitors.
- Entity coverage is about clarity and completeness, with no keyword
  density target and no stuffing of related terms.
- Schema observations note only types Google still supports for rich
  results; retired types are not recommended as opportunities.
- The gap list is short enough to act on, ranked, and owned.

## Failure fixes

- Ranking set is all big brands or aggregators: look for the angle or
  sub-intent where a focused page can genuinely be the best answer.
- Rivals cover a subtopic the user cannot support: record it as a
  known gap, seek a qualified contributor, or narrow the page promise.
- Gap sheet rows are stale: re-check the live results page and date
  the new rows; never present old observations as current.
- Every rival looks identical: differentiation must come from original
  experience, data, media, or service, not from rewording the same list.
- User wants to copy a rival outline exactly: explain the risk, then
  rebuild the outline from searcher questions and the user's strengths.
- Featured snippet held by a rival: recommend a question heading with
  a self-contained answer block below it, and state plainly that
  Google selects snippets automatically and selection is dynamic.
- Competitor page blocked or unreadable: mark it not checked and base
  the table on the pages that could be read, saying so.
- Gaps keep growing the page: split distinct intents into their own
  cluster and page, linked from this one, instead of one endless page.
