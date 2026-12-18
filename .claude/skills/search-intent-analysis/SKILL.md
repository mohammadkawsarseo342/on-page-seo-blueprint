---
name: search-intent-analysis
description: "Use when the user asks what searchers want, what intent a keyword has, why a page does not match the results page, or what type of page to build for a topic. Also use when the user asks whether a page should be a guide, product page, comparison, or local page."
---

# Search Intent Analysis

Classifies what searchers actually want for a topic and matches the page
type and format to what already ranks. Intent is decided before keywords
are clustered or titles are written, because a page built for the wrong
intent rarely recovers through wording tweaks alone.

## When to use it

- The user asks what intent a keyword or topic carries.
- A page ranks poorly and nobody has checked intent fit yet.
- Planning a new page and choosing between guide, product, comparison,
  tool, category, or local landing page formats.
- Two planned pages might serve the same intent and collide.
- The results page shows a format the user's page does not match.
- Before keyword clustering, when clusters need an intent label each.
- When a title or heading rewrite is planned and the angle is unclear.
- When traffic arrives but conversions do not, suggesting intent mismatch.

## Inputs needed — do not guess

- `data/page.json` — topic, audience, business goal, page URL if live.
- `data/keyword-templates/keyword-cluster-sheet.md` — candidate keywords.
- `data/gsc-templates/gsc-query-sheet.md` — real queries if the page is
  live; actual queries beat imagined ones every time.
- `data/competitor-templates/competitor-gap-sheet.md` — ranking pages
  already noted, with the date they were checked.
- The live results page for the main query, checked today, with location
  and device noted, because results vary by both.
- What the business can honestly offer: product, service area, expertise.
- If no results page was checked, intent is a hypothesis; label it so.
- Never invent search volumes or claim a query is popular without data.

## Exact steps

1. Write the main query and its close variants from the cluster sheet.
2. Classify each query into one primary intent type: informational,
   navigational, transactional, commercial investigation, or local.
3. Note mixed intent honestly when a query genuinely carries two types,
   and record which type dominates the current results page.
4. Open the live results page for the main query; record date, location,
   and device alongside every observation you make.
5. List the ranking page types in order: guides, product pages, category
   pages, comparisons, videos, local listings, forums, tools.
6. Note result features present, such as a featured snippet, shopping
   results, a map pack, or an AI Overview, as intent evidence.
7. Read the top-ranking pages' titles and headings to learn the angle
   searchers are being served: definition, steps, price, best-of, near me.
8. Compare the user's page type and angle against that evidence; name
   the match or the mismatch in one plain sentence.
9. Decide the target page type and format that fits both the intent and
   what the business can genuinely deliver.
10. Define the page's job: the question it answers or action it enables,
    in the searcher's words, not the company's words.
11. List follow-up questions searchers ask next; these shape headings
    later and help the page earn citation in AI answers.
12. Record the intent verdict, evidence, and date back into
    `data/page.json` notes and the keyword cluster sheet.
13. Hand the verdict to `keyword-clustering` so clusters inherit labels.
14. If intent and business goal conflict, surface the conflict instead
    of forcing a page that serves neither searcher nor business.

## Output

- One primary intent label per query, with mixed intent flagged.
- A results-page evidence summary: page types, features, date, location,
  device, and the dominant angle among ranking pages.
- A match or mismatch verdict for the user's existing or planned page.
- The recommended page type, format, and angle, with reasoning.
- The page's job stated in one sentence, plus follow-up questions.
- Any queries that belong to a different page because intent differs.
- Hypotheses labeled as hypotheses wherever evidence was not checked.
- Updated intent fields in the data sheets, ready for the next skill.

## Quality bar

- Intent labels come from checked results pages and real queries, not
  from the keyword wording alone; wording can mislead.
- Page type matches what ranks: a transactional results page is not
  answered well by a long informational essay, and vice versa.
- People-first framing throughout: the page serves the searcher's task
  first, and business goals are met by being genuinely useful.
- YMYL topics (health, money, safety) get extra care: trust signals,
  qualified authorship, and accurate sourcing matter more there.
- E-E-A-T is described accurately as a quality framework, not a ranking
  dial; experience and expertise are shown through content, not claims.
- Local intent is checked against real service areas; a page must not
  pretend to serve places the business does not actually serve.
- Navigational queries for other brands are not targeted as if they
  were open demand; that traffic wants that brand, not this page.
- No intent verdict promises rankings; it only removes a known mismatch.
- Evidence carries dates, because results pages shift over time.
- The verdict is specific enough that a writer could draft from it.

## Failure fixes

- Results page unchecked: say intent is not checked, ask for the query
  list or check it live, and do not present a guess as a finding.
- Mixed intent with no dominant type: recommend the format that serves
  the dominant business-relevant intent and note the trade-off plainly.
- User's page type cannot change: adjust angle, headings, and internal
  links toward the dominant intent as far as honesty allows, and record
  the remaining mismatch as a known limitation.
- Queries split across intents: send the odd ones to their own cluster
  and page rather than forcing one page to serve every intent badly.
- Local results dominate but business is not local: do not fake local
  signals; target the informational or transactional slice instead.
- Intent changed since last check: re-date the evidence, update the
  sheets, and revisit title and heading decisions built on the old read.
- Searcher language differs from company language: adopt the searcher's
  words in headings and copy, keeping entity names clear and consistent.
- AI Overview answers the query fully: plan answer-first passages and
  original material so the page can be cited, not just ranked.
