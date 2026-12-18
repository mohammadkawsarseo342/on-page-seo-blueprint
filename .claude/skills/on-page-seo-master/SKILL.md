---
name: on-page-seo-master
description: "Use when the user asks for a full on-page SEO audit, a page optimization plan, where to start with on-page SEO, or which on-page skill to run first. Also use when the user asks to check a page end to end before changing titles, headings, content, or schema."
---

# On-Page SEO Master

Orchestrator for this pack. It reads the shared data files first, audits
completeness, decides the order the specialist skills run in, and refuses
to proceed on guessed data. No skill here guarantees rankings, traffic,
or clicks; this skill only sequences honest, checkable work.

## When to use it

- The user asks for a full on-page audit or optimization plan for one page.
- The user asks where to start, or which skill in this pack runs first.
- A page is underperforming and the cause is not yet known.
- Several specialist skills could apply and someone must pick the order.
- The user hands over a URL, a keyword list, or a Search Console export
  and wants it turned into a sequenced work plan.
- Before any rewrite, when existing data must be checked for gaps first.
- When a previous audit exists and the user asks what is still missing.
- Not for a single narrow fix the user already named; run that skill.

## Inputs needed — do not guess

Read these pack files before asking the user for anything they already hold:

- `data/page.json` — page URL, topic, audience, business goal, constraints.
- `data/keyword-templates/keyword-cluster-sheet.md` — clusters and mapping.
- `data/gsc-templates/gsc-query-sheet.md` — queries, clicks, impressions.
- `data/gsc-templates/ctr-tracker.md` — dated title and CTR observations.
- `data/competitor-templates/competitor-gap-sheet.md` — competitor notes.
- `data/audit-templates/url-metadata-audit-sheet.md` — URL and metadata.
- `data/audit-templates/on-page-audit-checklist.md` — the audit checklist.
- `data/schema-templates/schema-examples.md` — schema examples to adapt.
- If a field is empty, mark it "not checked" or ask; never invent a value.
- If a sheet is missing entirely, say so and name the skill that fills it.
- Never invent search volumes, rankings, traffic, or CTR figures.
- Sample or placeholder rows stay labeled as sample data in every output.

## Exact steps

1. Load `data/page.json` and every data sheet listed above that exists.
2. Build a completeness table: file, fields present, fields empty, date
   of the data, and source of the data where the sheet records one.
3. Flag stale data: anything without a date is treated as undated, and
   undated performance data is never presented as current performance.
4. Confirm the page goal from `data/page.json`: what action or answer the
   page exists to deliver, and for whom. If blank, ask before planning.
5. Check intent before keywords: if search intent for the page topic is
   unrecorded, schedule `search-intent-analysis` first.
6. Check keyword mapping next: if clusters are unmapped or one cluster
   points at two URLs, schedule `keyword-clustering` second.
7. Check performance evidence: if the page is live and indexed, schedule
   `gsc-data-analysis` so decisions rest on real queries, not guesses.
8. Check competitor coverage: schedule `competitor-content-gap` when the
   gap sheet is empty or when content depth is the open question.
9. Check technical basics: schedule `url-metadata-audit` for URL, title
   element, meta description, canonical, robots, and indexability facts.
10. Only then schedule output skills: `title-meta-optimization` for the
    title link and snippet, `heading-silo-architecture` for structure.
11. Sequence content, entity, internal-linking, schema, and audit skills
    from the wider pack after structure is settled, not before.
12. For each scheduled skill, write the exact input it will consume and
    the exact output file or sheet section it must update.
13. Mark every step blocked, ready, or not checked; a blocked step names
    the missing input and who can supply it.
14. Present the plan and stop for approval before any page is edited.

## Output

- A completeness table covering every data file, with dates and sources.
- A sequenced plan: skill order, why that order, input, expected output.
- A missing-data list phrased as questions the user can actually answer.
- Blocked steps clearly separated from ready steps, with the blocker named.
- One recommended first action, small enough to finish and verify.
- Explicit "not checked" labels wherever evidence does not exist yet.
- No invented numbers anywhere; every figure traces to a dated source.
- A note on which sheets will be updated as each specialist skill runs.

## Quality bar

- Every recommendation traces to a data file, a checked page, or a
  clearly labeled practitioner opinion; opinion is never dressed as fact.
- Intent is settled before keywords, keywords before titles, structure
  before schema; the order is explained, not just asserted.
- Helpful, people-first content is the goal; the old helpful content
  system was retired as a separate system in March 2024 and is part of
  core ranking, so no output treats it as a separate switch to flip.
- E-E-A-T is treated correctly: experience, expertise, authoritativeness,
  and trust inform quality judgments, trust matters most, and E-E-A-T is
  not a specific ranking factor with a score to chase.
- No word-count target is set for any page; depth follows the topic.
- AI Overviews and AI Mode need no special schema and no llms.txt for
  Google; the page must be indexed and snippet-eligible, nothing more.
- Nothing in the plan advises keyword stuffing in titles, headings, alt
  text, anchors, or body copy; stuffing is spam-policy territory.
- Schema is planned only from real, visible page facts, never invented
  reviews, ratings, prices, or dates.
- The plan fits the user's real constraints in `data/page.json`, such as
  CMS limits, brand rules, and pages that must not change.
- Dates and sources travel with every performance claim in the plan.

## Failure fixes

- Data sheets empty: do not fill them from memory; run the skill that
  collects that data, or ask the user for the export or page access.
- User asks to "just optimize it": explain which decisions would be
  guesses, offer the smallest honest first step, and let them choose.
- Two URLs target the same intent: pause title work and route to
  `keyword-clustering` and `gsc-data-analysis` for cannibalization checks.
- Page not indexed: fix indexability through `url-metadata-audit` first;
  title and content work cannot help a page Google cannot index.
- Conflicting data between sheets: show both values with dates, ask
  which is current, and record the answer back into the sheet.
- User wants a ranking promise: decline plainly, offer measurable
  inputs instead — indexed, intent-matched, well-structured, linked.
- Plan grows beyond one page: split it per URL; one cluster, one page,
  one plan section, so ownership of each fix stays clear.
- Specialist skill output contradicts the plan: update the plan and the
  data sheet together, so the next run starts from corrected facts.
