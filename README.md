# The Claude On-Page SEO Blueprint

**Better Data. Better Skills. Better Rankings.**

On-page SEO skills for Claude, built around one simple idea: expert answers need real data.

A skill on its own can only give generic advice. A skill fed with your real page, your real Google Search Console data, your real competitors, and your real business facts can give advice that fits your site — what to fix first, what to leave alone, and what has not been checked yet.

That is what this pack does. Sixteen focused skills cover the on-page work: search intent, keyword clusters, titles and meta descriptions, headings, entities, E-E-A-T and content quality, internal links, schema, content briefs, audits, and click-through rate work. Data templates hold the facts, so Claude works from your page instead of guessing.

## An honest note on results

You may have seen marketing for packs like this that promises "Page 1 Rankings" and "Massive Organic Traffic." This README does not promise that, because no one honestly can.

No skill pack, tool, agency, or consultant can guarantee a Page 1 ranking, a traffic increase, or any specific position in Google. Rankings depend on your market, your competitors, your site history, your content, links, technical health, and Google's own systems, which change over time. Anyone who promises a guaranteed ranking is selling you a story, not a result.

What this pack can do is help you make better on-page decisions, faster, with your real data in front of you: clearer titles, pages that match what searchers actually want, cleaner heading structure, stronger internal links, correct schema, and a repeatable audit and reporting habit. Those improvements give a page a better chance to perform. They do not guarantee that it will.

## The 16 skills

| Skill | What it does |
|---|---|
| on-page-seo-master | The starting point: routes your question to the right skill and keeps the whole workflow in order. |
| search-intent-analysis | Works out what searchers behind a query actually want, so the page matches the job. |
| keyword-clustering | Groups related keywords into clusters, one clear topic per page, and flags overlap. |
| gsc-data-analysis | Reads your Google Search Console data in context and turns it into next actions. |
| competitor-content-gap | Compares your page with competing pages to find real content and structure gaps. |
| url-metadata-audit | Checks URLs, titles, meta descriptions, and other metadata across a set of pages. |
| title-meta-optimization | Writes and tests title tags and meta descriptions that are clear, honest, and clickable. |
| heading-silo-architecture | Plans heading hierarchy and hub-and-spoke page structure so topics connect cleanly. |
| semantic-content-optimization | Improves topical coverage and clarity without keyword stuffing or word-count targets. |
| entity-optimization | Checks that the key people, places, services, and concepts on a page are clear and complete. |
| eeat-content-quality | Reviews experience, expertise, authority, and trust signals and overall content quality. |
| internal-linking | Plans internal links and anchor text so important pages are findable and well supported. |
| schema-markup | Chooses, writes, and validates structured data that matches the visible page content. |
| content-brief-builder | Turns intent, clusters, gaps, and entities into a clear brief for a writer. |
| on-page-audit | Runs a structured on-page audit and ranks findings by priority and effort. |
| ctr-optimization | Finds pages where better titles and snippets could earn more clicks from existing impressions. |

## Architecture

```text
on-page-seo-blueprint/
├── .claude/
│   └── skills/
│       ├── on-page-seo-master/
│       ├── search-intent-analysis/
│       ├── keyword-clustering/
│       ├── gsc-data-analysis/
│       ├── competitor-content-gap/
│       ├── url-metadata-audit/
│       ├── title-meta-optimization/
│       ├── heading-silo-architecture/
│       ├── semantic-content-optimization/
│       ├── entity-optimization/
│       ├── eeat-content-quality/
│       ├── internal-linking/
│       ├── schema-markup/
│       ├── content-brief-builder/
│       ├── on-page-audit/
│       └── ctr-optimization/
├── data/
│   ├── page.json
│   ├── page-example.json
│   ├── keyword-templates/
│   ├── gsc-templates/
│   ├── competitor-templates/
│   ├── audit-templates/
│   ├── reporting-templates/
│   └── schema-templates/
├── examples/
│   └── on-page-seo-example.md
├── WORKFLOW.md
├── GLOSSARY.md
├── README.md
└── LICENSE
```

The skills live in `.claude/skills/` so Claude Code can discover and use them directly. The `data/` folder holds your real facts: `page.json` for the page you are working on, `page-example.json` as a filled sample to copy from, and template folders for keywords, GSC exports, competitor notes, audits, reporting, and schema. The `examples/` folder contains a full worked example with a fictional business, clearly labeled as a sample.

## How to use

### 1. Put the pack in your project

Clone or copy this folder into your project so the `.claude/skills/` folder sits at the project root. Claude Code will then discover the 16 skills automatically and can invoke them when your request matches.

If you do not use Claude Code, you can use the same files in a Claude.ai Project instead: create a Project, add the skill files and your filled data files as project knowledge, and paste the relevant skill instructions into your conversation when you need them. Claude Code is the smoother path, but it is not the only path.

### 2. Fill the data first, with real facts

Before asking for advice, fill `data/page.json` with the real facts about the page: its URL, topic, audience, offer, and current title and headings. Then fill the data sheets that match your task — keyword lists in `data/keyword-templates/`, Search Console exports in `data/gsc-templates/`, competitor notes in `data/competitor-templates/`, and so on.

Use real facts only. If you do not know something, leave it blank or mark it unknown. A blank field leads to an honest "not checked." An invented number leads to confident, wrong advice.

### 3. Start with the master skill and follow the workflow

Start with `on-page-seo-master`. Tell it your goal and point it at your filled data files. It will route you to the right specialist skill and keep the steps in a sensible order.

For a full pass over a site or a key page, follow the 30-day plan in `WORKFLOW.md`. It sequences all 16 skills week by week, then sets up a monthly cycle after day 30.

Ready-to-copy starter prompts are in `data/audit-templates/starter-prompts.md`. Use them as a first message, then replace the bracketed parts with your real page and goal.

## Rules every skill follows

Every skill in this pack follows the same ground rules:

- **Real data only.** Advice is based on the page, data files, and exports you provide. If the data is not there, the skill says so.
- **No invented numbers.** No made-up search volumes, CTR figures, traffic estimates, rankings, or statistics. Sample numbers appear only in clearly labeled examples.
- **"Not checked" is a valid answer.** If something was not in the data provided, the skill marks it "not checked" instead of guessing.
- **No guarantees.** No skill promises rankings, traffic, clicks, or revenue. See the honest note above.
- **No keyword stuffing.** Pages are written for people first. There is no keyword-density target and no word-count target.
- **Schema matches visible text.** Structured data must describe content that is actually visible on the page. No hidden claims, no invented offers.
- **No fake reviews.** Review schema and ratings are used only for real, visible reviews. Never invent ratings or testimonials.
- **E-E-A-T is not a ranking factor.** Experience, expertise, authoritativeness, and trustworthiness are concepts Google uses to describe content quality; E-E-A-T itself is not a specific ranking factor you can directly optimize. Of the four, trust matters most.
- **Helpful content is part of core ranking.** Since March 2024, Google's helpful content system has been part of its core ranking systems, not a separate classifier to game. Write helpful, people-first content because it is what the core systems reward.
- **AI Overviews need no special schema.** For Google AI Overviews and AI Mode, there is no special schema type and no llms.txt requirement. A page needs to be indexed and eligible to show a snippet. That is the technical bar; the rest is clear, helpful content.

A few more facts the skills are built on:

- Title links in search results are built automatically by Google. Your title tag is a suggestion, not a command — Google may rewrite it.
- FAQ rich results were retired for all sites in May 2026, and HowTo rich results were retired in 2023. The schema skill will not recommend chasing either.
- Search Console metrics need context. There is no universal "good CTR" — a healthy click-through rate depends on position, query type, device, and what else is on the results page.

## FAQ

### Will this rank me on Page 1?

No one can promise that, and this pack does not. It helps you improve the on-page factors you control — intent match, titles, headings, content quality, internal links, schema, and click appeal — using your real data. Whether that moves a page to Page 1 depends on your competition and many factors outside on-page SEO. Treat any guaranteed-ranking claim, from anyone, as a red flag.

### Do I need Claude Code?

Claude Code is the recommended setup because it discovers the skills in `.claude/skills/` automatically and can read your data files directly. But you can also use the pack in a Claude.ai Project by adding the skill and data files as project knowledge and pasting skill instructions into the chat when needed. The skills themselves are plain Markdown, so they travel well.

### Can I use it for clients?

Yes. The pack is MIT licensed, so you can use it in client work, including paid work. Keep each client's data separate — one `data/` folder per client or per site — and apply the same honesty rules with clients: no invented numbers in reports, and no ranking promises in proposals.

### Where does the data come from?

From you and your tools. You fill `data/page.json` with the page's real facts, export query and page data from Google Search Console into `data/gsc-templates/`, record competitor pages in `data/competitor-templates/`, and keep keyword lists in `data/keyword-templates/`. The skills read what you provide. They do not invent search volumes or pull numbers from nowhere, and anything missing is marked "not checked."

### How long until results?

There is no honest fixed timeline. Some fixes, like a clearer title, can change how a result looks as soon as Google recrawls the page. Content and internal-linking improvements usually need weeks to months of crawling, indexing, and comparison against competitors before you can judge them. Use the monthly cycle in `WORKFLOW.md` to measure with Search Console data rather than guessing, and compare like-for-like periods.

### What about AI Overviews and falling clicks?

Where AI Overviews or AI Mode answers appear, clicks to websites tend to fall, because some searchers get their answer on the results page. That is a real shift, and this pack does not hide it. Two honest responses: first, pages that are cited in AI answers tend to do better than pages that are not, so clear, well-structured, trustworthy content still matters. Second, there is no special schema or llms.txt trick for Google AI features — a page needs to be indexed and snippet-eligible. Focus on being the clearest, most trustworthy source for the question, and measure the impact in Search Console instead of chasing rumored hacks.

## Licence

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Mohammad Kawsar.

You are free to use, copy, modify, and distribute this pack, including for commercial and client work, as long as the copyright and licence notice are kept. The pack is provided "as is," without warranty of any kind.
