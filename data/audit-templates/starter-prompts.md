# Starter Prompts — One per Skill

Copy-paste prompts, one for each of the 16 skills in this pack, plus three
follow-ups. Replace bracketed parts with real values. All prompts assume the
pack's honesty rules: real facts only, "not checked" instead of invented
numbers, sample data labeled, and no ranking guarantees.

## 1. on-page-seo-master

> Use the on-page-seo-master skill. The page facts are in `data/page.json`
> (filled from real facts — flag anything empty instead of inventing it).
> Plan the on-page work for [URL] serving the cluster "[cluster name]" from
> `data/keyword-templates/keyword-cluster-sheet.md`: intent, title/meta,
> headings, content, entities, internal links, and schema, in priority order.
> Mark anything you cannot verify as "not checked".

## 2. search-intent-analysis

> Use the search-intent-analysis skill. For the query "[query]" and the
> cluster "[cluster name]" in
> `data/keyword-templates/keyword-cluster-sheet.md`, analyze the search
> intent: what the searcher wants, what page type and format serve it, and
> what would make them leave. Base it on the query wording and any real GSC
> data in `data/gsc-templates/gsc-query-sheet.md`; if the intent is ambiguous,
> say so.

## 3. keyword-clustering

> Use the keyword-clustering skill. Group these real queries — [paste list
> with its source and date] — into clusters with one intent and one target
> URL each, using `data/keyword-templates/keyword-cluster-sheet.md`. Leave
> search volume as "not checked" unless I provide figures from a named tool.
> Flag clusters where two existing pages compete.

## 4. gsc-data-analysis

> Use the gsc-data-analysis skill. Analyze the GSC data in
> `data/gsc-templates/gsc-query-sheet.md` (property and date ranges are
> recorded there). Separate branded from non-branded, name the pages and
> queries that matter most, and recommend actions. Respect the metric
> warnings in that sheet: impressions include below-the-fold results, average
> position is a mean of the topmost result, and there is no universal good
> CTR.

## 5. competitor-content-gap

> Use the competitor-content-gap skill. I observed these competitor pages on
> [date]: [URLs]. Fill in `data/competitor-templates/competitor-gap-sheet.md`
> from what is actually on those pages — structure and subtopics in your own
> words, never copied text. For each gap, say what we lack and what we can do
> better using only the real proof in `data/page.json`.

## 6. url-metadata-audit

> Use the url-metadata-audit skill. Audit these URLs — [list] — and record
> status, title, title length, meta description, H1, canonical, indexable,
> sitemap presence, and internal links in, using
> `data/audit-templates/url-metadata-audit-sheet.md`. Copy values exactly as
> found; write "not checked" for anything you did not verify, and put fixes
> in the Fix column only.

## 7. title-meta-optimization

> Use the title-meta-optimization skill. For [URL], using the real facts in
> `data/page.json` and the cluster intent from
> `data/keyword-templates/keyword-cluster-sheet.md`, propose title tag and
> meta description options. Each must be unique, honest, and free of claims
> the page cannot support. Record the current title/meta and a GSC baseline
> in `data/gsc-templates/ctr-tracker.md` before anything changes.

## 8. heading-silo-architecture

> Use the heading-silo-architecture skill. Design the heading structure for
> [URL] and its place in the site silo, using the cluster sheet at
> `data/keyword-templates/keyword-cluster-sheet.md` and the page facts in
> `data/page.json`. One H1, logical H2/H3 order, headings that describe their
> sections. Show which related pages this page should link to and receive
> links from.

## 9. semantic-content-optimization

> Use the semantic-content-optimization skill. Review the content of [URL]
> against the cluster "[cluster name]": which subtopics and related terms a
> searcher with this intent expects, what is missing, and what is padded.
> Ground every suggestion in the real services and facts in `data/page.json`;
> do not suggest covering services or locations the business does not have.

## 10. entity-optimization

> Use the entity-optimization skill. Using the main entities in
> `data/page.json`, check how [URL] names the business, its services, people,
> and locations. Flag inconsistencies with the rest of the site and with the
> schema present, and propose clear, consistent entity naming. Only use
> entities that are real and confirmed.

## 11. eeat-content-quality

> Use the eeat-content-quality skill. Review [URL] for experience, expertise,
> authoritativeness, and trust signals: named author with real credentials,
> real proof points, accurate business identity, honest claims. Use
> `data/page.json` and `data/audit-templates/client-intake.md` as the fact
> sources. List what proof is missing and what the client must supply —
> never invent credentials, reviews, or results.

## 12. internal-linking

> Use the internal-linking skill. Using the internal links recorded in
> `data/page.json` and `data/audit-templates/url-metadata-audit-sheet.md`,
> map how [URL] is linked within the site. Propose new internal links with
> descriptive anchor text from relevant pages, and flag important pages with
> few or no links in. Every proposed link must be a crawlable href to a real
> page.

## 13. schema-markup

> Use the schema-markup skill. Based on the schema types recorded in
> `data/page.json` and the examples in
> `data/schema-templates/schema-examples.md`, propose JSON-LD for [URL] using
> only facts visible on the page. Replace every sample value with real facts,
> include no self-serving ratings, and tell me how to validate it in the Rich
> Results Test. Do not promise the markup will display.

## 14. content-brief-builder

> Use the content-brief-builder skill. Build a brief for a new page serving
> the cluster "[cluster name]" from
> `data/keyword-templates/keyword-cluster-sheet.md`, using the business facts
> and proof in `data/page.json` and the intake answers in
> `data/audit-templates/client-intake.md`. Include intent, title/meta
> direction, heading outline, entities, internal links, and a list of facts
> the writer must not invent.

## 15. on-page-audit

> Use the on-page-audit skill. Run the full checklist in
> `data/audit-templates/on-page-audit-checklist.md` on [URL]. Mark every item
> Pass, Fix, or Not checked — honestly, with evidence for each Fix. Then
> write the findings into `data/reporting-templates/audit-report-template.md`
> with data sources, dates, and a not-checked list.

## 16. ctr-optimization

> Use the ctr-optimization skill. Using the baseline rows in
> `data/gsc-templates/ctr-tracker.md` and the query data in
> `data/gsc-templates/gsc-query-sheet.md`, identify pages where a title/meta
> change is worth testing. For each, state the hypothesis, change one thing
> at a time where possible, and define the equal-period comparison that will
> judge it. Do not compare CTR to a universal benchmark.

## Follow-up prompts

### A. Verify before delivery

> Run `data/audit-templates/output-quality-checklist.md` over the deliverable
> you just produced. For each item, confirm it or fix the deliverable. Pay
> special attention to: every number sourced and dated, no invented
> statistics, no guarantees, sample data labeled, and "not checked" used
> honestly.

### B. Monthly reporting

> Use `data/reporting-templates/monthly-report-template.md` to draft this
> month's report for [period] against the equal-length comparison period.
> Use only the GSC figures I provide here — [paste figures with property and
> date ranges] — plus the changes logged in
> `data/gsc-templates/ctr-tracker.md`. Anything I did not provide is
> "not checked", including AI Overview observations.

### C. What is still unknown?

> List everything in `data/page.json`, the cluster sheet, and the audit
> checklist that is empty or marked "not checked". For each item, say who can
> confirm it (client, GSC access via Google's own screens, a named tool) and
> what decision it blocks. Do not fill any gap by assumption.
