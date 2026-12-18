---
name: heading-silo-architecture
description: "Use when the user asks for heading structure, H1 H2 H3 outline, content silo or hub-and-spoke structure, or how to organize a page or topic cluster. Also use when the user asks which subtopics deserve their own page versus a section."
---

# Heading and Silo Architecture

Designs the heading outline for a page and the hub-and-spoke silo that connects
a pillar page to its supporting pages. Structure serves readers first: a clear
hierarchy they can scan, which also helps search engines understand the page.

## When to use it

- The user asks for an H1, H2, H3 outline for a page or article.
- Planning a topic cluster: pillar page plus supporting spoke pages.
- A long page feels unstructured and readers cannot scan it.
- Deciding whether a subtopic is a section or its own page.
- Headings are stuffed, skipped for styling, or written for robots.
- Rewriting a page after a competitor gap analysis.
- Internal linking needs a defined hub-and-spoke map to follow.
- Featured snippet or AI citation opportunities need answer blocks.

## Inputs needed — do not guess

- `data/page.json` — page topic, audience, goal, and where it sits in
  the site's topic structure.
- `data/keyword-templates/keyword-cluster-sheet.md` — cluster, primary
  query, variants, and the hub-and-spoke grouping already mapped.
- `data/competitor-templates/competitor-gap-sheet.md` — subtopics and
  questions ranking pages cover, with check dates.
- `data/audit-templates/on-page-audit-checklist.md` — current heading
  findings if the page already exists.
- `data/gsc-templates/gsc-query-sheet.md` — real queries and follow-up
  questions the page already attracts.
- Existing site structure: parent category and sibling pages.
- Content the user can genuinely write well for each proposed section.
- Brand voice rules for heading style, if the user has them; existing URLs.

## Exact steps

1. Confirm the cluster and intent; the outline answers the primary
   query first, then the follow-up questions searchers ask next.
2. Write the H1 as one clear main title matching the title element's
   meaning; Google guidance favors one clear main title, and there is
   no magic rule about H1 count to game.
3. List candidate H2 sections from the gap sheet, real queries, and
   searcher follow-ups; cut sections that serve a different intent.
4. Order H2s by reader need: direct answer early, then depth, proof,
   comparisons, practical detail, and next steps.
5. Add H3s only where a section genuinely subdivides; never skip
   heading levels for visual styling, use CSS for looks instead.
6. Write headings descriptively in searcher language, naming entities
   clearly and consistently, without stuffing variants into every line.
7. Mark question headings where a self-contained answer block sits
   directly below; practitioner pattern is a focused paragraph of
   roughly 40 to 60 words that stands alone when quoted.
8. Match answer shape to query shape: paragraph for definitions, list
   for steps or items, table for comparisons, in visible HTML text.
9. Decide section versus separate page: a subtopic with its own intent
   and cluster becomes a spoke page; a supporting detail stays a section.
10. Draw the silo: pillar page links to each spoke, each spoke links
    back to the pillar and to genuinely relevant sibling spokes.
11. Specify anchor text direction for silo links: descriptive, concise,
    relevant to both pages, varied naturally, never the same anchor
    sent to two different pages.
12. Check every planned page will be linked from at least one other
    page with a crawlable anchor link; no orphans by design.
13. Record the outline and silo map in the audit checklist notes and
    update the cluster sheet if page assignments changed.
14. Hand the outline to content writing with the answer blocks, entity
    list, and internal-link placements marked.

## Output

- A full heading outline: H1, H2s, and H3s in order, with the job of
  each section stated in a few words.
- Question headings flagged with their answer-block shape and length
  guidance, labeled as practitioner pattern.
- Section-versus-page decisions with the intent reasoning behind each.
- A silo map: pillar, spokes, and the links between them, with anchor
  text direction for each link.
- Entities to name clearly in each section, drawn from the gap sheet.
- Sections cut or deferred, with reasons; not-checked evidence labeled.
- Updated cluster sheet assignments if the structure changed mapping.

## Quality bar

- Hierarchy is logical and scannable: a reader skimming headings alone
  understands what the page covers and in what order.
- One clear main title in the H1, descriptive headings throughout, and
  no skipped levels chosen for font size.
- Headings use searcher language and named entities, with related
  terms appearing naturally; there is no keyword density target.
- Answer blocks stand alone: quoted out of context, as featured
  snippets and AI answers quote passages, they still make sense.
- Featured snippet expectations stay honest: Google selects snippets
  automatically from well-ranking pages, formats follow query shape,
  selection is dynamic, and no markup can claim a snippet.
- Silo links are real anchor links with descriptive text; image links
  use alt text as the anchor, and vague anchors like click here are
  avoided. There is no ideal number of links per page to hit.
- Every page in the silo is reachable through links, since Google
  finds pages mainly through links; orphans are found by comparing
  crawl results against the sitemap and Search Console.
- Structure matches intent: transactional pages lead with the offer
  and proof, informational pages lead with the answer.
- No section exists only to hold keywords; each earns its place by
  answering a real reader need.
- The outline is writable by the user's team with the expertise and
  material they actually have.

## Failure fixes

- Outline mirrors a competitor exactly: rebuild from searcher
  questions, gap evidence, and the user's own experience instead.
- Too many H2s for one page: promote distinct intents to spoke pages
  and keep the pillar focused, linked, and scannable.
- Headings stuffed with variants: rewrite in plain descriptive
  language; stuffing headings is spam behavior and reads badly.
- Levels skipped for styling: restore hierarchy and fix appearance in
  CSS, explaining that headings are structure, not font controls.
- Answer block depends on surrounding text: rewrite it to stand alone,
  naming the entity and answering fully in the block itself.
- Spoke pages planned but never linked: add pillar and sibling links
  to the plan with owners, or cut the spokes until they can be linked.
- Same anchor text points to two pages: differentiate anchors so each
  describes its destination, and record the change in the silo map.
- User wants a heading count formula: explain none exists; size the outline
  to the topic, intent, and evidence instead.
