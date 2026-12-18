# Workflow: The 30-Day On-Page SEO Plan

This plan sequences all 16 skills over 30 days, week by week, for one site or one priority page set. It assumes you have copied the pack into your project and can use the skills with Claude Code, or through a Claude.ai Project.

Two habits run through the whole month:

- **Data before advice.** Fill the relevant file in `data/` with real facts before invoking a skill. Anything you cannot fill in stays blank and gets marked "not checked."
- **One change set at a time.** Ship a week's changes, note the date, and measure later. Changing everything at once makes it impossible to learn what helped.

Start every session with **on-page-seo-master**. Tell it which week and step you are on, and point it at your data files. It routes you to the specialist skill and keeps the order straight.

No step in this plan promises a ranking, traffic, or click outcome. The plan improves the on-page factors you control and measures the result honestly in Google Search Console.

---

## Week 1 (Days 1–7): Data, intent, and clusters

Goal: know what each important page is for, and which searches it should serve.

### Day 1–2: Set up your data

- Copy the pack into your project so `.claude/skills/` is discoverable.
- Fill `data/page.json` for your most important page: URL, topic, audience, offer, current title, current headings, and business facts. Use `data/page-example.json` as the model.
- Export recent query and page data from Google Search Console into `data/gsc-templates/`. Keep the raw export unchanged; work on a copy.

Skills used: **on-page-seo-master** to plan the month and confirm your data is complete enough to start.

### Day 3–4: Search intent

- For each priority page and its main queries, run **search-intent-analysis**. Record the dominant intent (informational, navigational, commercial, transactional), what the searcher wants to accomplish, and what format the results page rewards.
- Flag mismatches: a sales page trying to rank for a "how to" query, or a blog post sitting on a buying query. These are usually your biggest on-page wins.

### Day 5–6: Keyword clusters

- Run **keyword-clustering** on your keyword list and Search Console queries. Group related terms into clusters, assign one primary cluster per page, and list supporting terms.
- Flag overlap: two pages chasing the same cluster is a cannibalization risk. Decide which page owns the cluster before you write anything.

### Day 7: Read your Search Console baseline

- Run **gsc-data-analysis** on your export. Record impressions, clicks, CTR, and average position for priority pages and queries, with the date range noted.
- Read the numbers in context: CTR depends on position, query type, device, and results-page features. There is no universal "good CTR" to chase.
- Save this as your baseline. Every later comparison uses the same page set and a like-for-like period.

Week 1 skills: on-page-seo-master, search-intent-analysis, keyword-clustering, gsc-data-analysis.

---

## Week 2 (Days 8–14): Audit and metadata

Goal: find what is broken or unclear, then fix how your pages present themselves in search.

### Day 8–9: Competitor gap check

- For each priority page, record the competing pages that already rank for its cluster in `data/competitor-templates/`.
- Run **competitor-content-gap** to compare coverage, structure, format, and trust signals. Note real gaps — topics or questions competitors answer that you do not — and ignore anything that would require inventing facts about your business.

### Day 10–11: URL and metadata audit

- Run **url-metadata-audit** across your priority pages: URL clarity, duplicate or missing titles, duplicate or missing meta descriptions, and metadata that no longer matches the page.
- Remember that title links are built automatically by Google. Your title tag is a strong suggestion, not a guarantee of what shows.

### Day 12–13: Titles and meta descriptions

- Run **title-meta-optimization** for the pages flagged in the audit. Write titles that name the topic clearly, match intent, and stay honest about what the page delivers. Write meta descriptions as a short, accurate summary that earns the click without overpromising.
- Keep a before-and-after record in `data/audit-templates/` with the date of each change, so Week 4 CTR work can measure the effect.

### Day 14: Full on-page audit, first pass

- Run **on-page-audit** on your priority pages using everything gathered so far. The output is a priority list: fix now, fix next, monitor, and "not checked" items that need data you do not have yet.
- Fix the "fix now" items that are safe and quick. Park the rest for Weeks 3 and 4.

Week 2 skills: competitor-content-gap, url-metadata-audit, title-meta-optimization, on-page-audit.

---

## Week 3 (Days 15–21): Content, headings, entities, and E-E-A-T

Goal: make the page itself the clearest, most trustworthy answer for its cluster.

### Day 15–16: Heading and silo architecture

- Run **heading-silo-architecture** for each priority page and its topic area. Check that headings form a logical hierarchy, that each section answers one sub-question, and that hub pages and supporting pages connect in a clear hub-and-spoke structure.
- Fix heading order and vague headings. Headings are signposts for readers first; clarity helps search engines too.

### Day 17–18: Semantic content improvement

- Run **semantic-content-optimization** on the page content. Close the real coverage gaps found in Week 2, answer the follow-up questions searchers ask, and cut filler.
- There is no word-count target and no keyword-density target. A page is long enough when it fully serves the intent, and not before.

### Day 19: Entity coverage

- Run **entity-optimization**. List the key entities for the topic — services, places, people, products, conditions, methods — and check each is named clearly, defined where needed, and consistent across the page.
- Clear entity naming helps readers and helps search systems understand what the page is about, including for AI Overviews and AI Mode, where being indexed and snippet-eligible is the technical requirement.

### Day 20–21: E-E-A-T and content quality

- Run **eeat-content-quality**. Check for real experience signals, named and qualified authors where appropriate, accurate sourcing, current information, and clear business identity and contact details.
- Keep the framing honest: E-E-A-T is not a specific ranking factor. It describes qualities Google's systems are designed to reward, and trust matters most. Helpful content has been part of core ranking since March 2024, so people-first quality is the strategy, not a trick.
- Where the review finds thin or outdated sections, brief the rewrite with **content-brief-builder** so a writer (or you) has intent, cluster, gaps, entities, and trust requirements in one document.

Week 3 skills: heading-silo-architecture, semantic-content-optimization, entity-optimization, eeat-content-quality, content-brief-builder.

---

## Week 4 (Days 22–28): Links, schema, and CTR

Goal: connect the site properly, mark up what is true, and earn more clicks from the impressions you already have.

### Day 22–23: Internal linking

- Run **internal-linking**. Map which pages link to each priority page, find orphan pages with no internal links, and plan new links from relevant hub and supporting pages with descriptive anchor text.
- Link where it helps the reader move to the next useful page. Avoid stuffing the same exact-match anchor everywhere.

### Day 24–25: Schema markup

- Run **schema-markup**. Choose structured data types that match the visible page: for example Organization, LocalBusiness, Service, Article, or BreadcrumbList where they genuinely apply.
- Schema must match visible text. No invented ratings, no fake reviews, no offers that are not on the page. Do not chase FAQ rich results (retired for all sites in May 2026) or HowTo rich results (retired in 2023). AI Overviews and AI Mode need no special schema; indexed and snippet-eligible is enough.
- Validate the markup before publishing and record what was added in `data/schema-templates/`.

### Day 26–27: CTR optimization

- Run **ctr-optimization** using your Week 1 baseline and any newer Search Console data. Find pages with meaningful impressions where the title or snippet could plausibly earn more clicks, and test clearer titles or meta descriptions.
- Judge CTR in context — position, query type, and results-page features, including AI answers that can reduce clicks where they appear. Change one element at a time and record the date.

### Day 28: Content briefs for what is missing

- For gaps that need new pages rather than edits, run **content-brief-builder** again to produce full briefs: intent, cluster, outline, entities, internal links in and out, schema choice, and trust requirements.
- Check each brief against Week 1 clusters so new pages do not cannibalize existing ones.

Week 4 skills: internal-linking, schema-markup, ctr-optimization, content-brief-builder.

---

## Days 29–30: Review, report, and set the monthly cycle

### Day 29: Re-audit and compare

- Run **on-page-audit** again on the same priority pages. Mark Week 2 findings as fixed, still open, or "not checked," and note anything new.
- Run **gsc-data-analysis** on the latest export and compare with the Week 1 baseline over a like-for-like period. Report what changed, what did not, and what is too early to judge. Do not invent numbers to fill gaps.

### Day 30: Report and plan next month

- Write the month-end report using `data/reporting-templates/`: changes made with dates, baseline versus current Search Console figures, open items, and next month's priorities.
- Ask **on-page-seo-master** to turn the open items into next month's task list, ordered by likely impact and effort.

Days 29–30 skills: on-page-audit, gsc-data-analysis, on-page-seo-master.

---

## The monthly cycle after day 30

On-page SEO is maintenance, not a one-time fix. After the first 30 days, repeat a lighter monthly cycle:

1. **Week 1 of the month — Measure.** Export fresh Search Console data and run **gsc-data-analysis**. Compare with the previous period, like for like. Note pages gaining or losing impressions and clicks, and check whether AI answers are affecting click patterns on your main queries.
2. **Week 2 — Refresh.** Pick the highest-priority pages from the data. Re-check intent with **search-intent-analysis** if the results page has shifted, re-run **competitor-content-gap** on your top cluster, and update content, headings, and entities with **semantic-content-optimization**, **heading-silo-architecture**, and **entity-optimization** as needed.
3. **Week 3 — Improve presentation.** Run **url-metadata-audit** on new or changed pages, refresh titles and meta descriptions with **title-meta-optimization**, and continue **ctr-optimization** tests, one change at a time.
4. **Week 4 — Connect and verify.** Add internal links to new content with **internal-linking**, check schema still matches visible text with **schema-markup**, review trust and quality with **eeat-content-quality**, brief any new pages with **content-brief-builder**, and close the month with an **on-page-audit** spot-check and a short report.

Every quarter, redo the Week 1 foundations: refresh **keyword-clustering** so new pages and queries are assigned to clusters, and confirm no two pages are competing for the same cluster.

Keep the same rules every month: real data only, no invented numbers, "not checked" where data is missing, and no ranking or traffic promises — to yourself, your team, or your clients.
