# Worked Example: On-Page SEO End to End

> **SAMPLE — fictional business, sample numbers.** "Example Glow Med Spa" and `example.com` are invented for this walkthrough. Every number in this file is a sample number, labeled as such, to show the shape of the work. Do not treat any figure here as real data, a benchmark, or an expected result. In your own project, replace all of it with your real page and real Google Search Console data.

This example follows the 30-day plan in `WORKFLOW.md` for one priority page: a laser hair removal service page for a fictional med spa. It shows what each skill produces, in order, using the data files in `data/`.

---

## Step 0: The business and the page (SAMPLE)

- **Business:** Example Glow Med Spa (fictional)
- **Website:** example.com (fictional)
- **Priority page:** `https://example.com/laser-hair-removal/` (fictional URL)
- **Goal:** Make the page match what searchers want, present clearly in search results, and connect properly to the rest of the site. No ranking or traffic outcome is promised or assumed.

### page.json filled summary (SAMPLE)

The filled `data/page.json` for this page records, in summary:

- **Page topic:** Laser hair removal service page
- **Audience:** Adults in the spa's local area researching or ready to book laser hair removal
- **Offer:** Consultation and treatment sessions at the spa (details as stated on the fictional page)
- **Current title tag:** "Laser Hair Removal | Example Glow Med Spa"
- **Current meta description:** Missing (none set)
- **Current H1:** "Laser Hair Removal"
- **Known facts supplied:** Business name, city, phone number, opening hours, services list, practitioner names — all fictional sample values in the real file
- **Unknown / not supplied:** Treatment pricing (the fictional business does not publish prices), device model, number of sessions typically required

Anything unknown stays blank in the file. Skills must not invent it later.

---

## Week 1: Data, intent, and clusters

### Intent call (search-intent-analysis)

- **Primary cluster intent:** Commercial-to-transactional. Searchers comparing local providers and deciding where to book.
- **Secondary intent:** Informational. Questions about how it works, whether it hurts, how many sessions, and suitability for different skin types.
- **Intent call:** The service page should serve the commercial intent first — what the treatment is, who it suits, what happens at an appointment, trust signals, and a clear booking path — with a short FAQ-style section answering the top informational questions on the same page. A separate guide page can carry the deep informational content and link to this page.
- **Mismatch found:** The current page opens with a long history of laser technology. That serves neither intent well and pushes booking information far down the page.

### Cluster map (keyword-clustering)

Sample cluster map (terms are illustrative, no search volumes — volumes were not supplied and are not invented):

| Cluster | Example terms (SAMPLE) | Owning page |
|---|---|---|
| Laser hair removal service (local) | laser hair removal near me; laser hair removal [city]; laser hair removal clinic | `/laser-hair-removal/` (this page) |
| Laser hair removal cost | laser hair removal cost; laser hair removal prices | Not checked — business does not publish prices; decision needed before creating a page |
| Laser hair removal guide | how laser hair removal works; does laser hair removal hurt; how many sessions | `/guides/laser-hair-removal-guide/` (planned) |
| Other services | botox [city]; facial treatments [city] | Their own service pages |

- **Cannibalization check:** A blog post titled "Laser Hair Removal in [City]: Everything You Need to Know" overlaps the service cluster. Recommendation: retitle and refocus the post as the guide page, or merge its useful sections into the service page and redirect it. Decision recorded; not actioned in this example.

### GSC sheet excerpt (gsc-data-analysis) — SAMPLE numbers

Sample excerpt from `data/gsc-templates/` (fictional export, sample numbers only):

| Query (SAMPLE) | Impressions (SAMPLE) | Clicks (SAMPLE) | CTR (SAMPLE) | Avg. position (SAMPLE) |
|---|---:|---:|---:|---:|
| laser hair removal [city] | 1,240 | 38 | sample rate | 8.4 |
| laser hair removal near me | 860 | 19 | sample rate | 11.2 |
| example glow med spa laser | 210 | 44 | sample rate | 2.1 |
| does laser hair removal hurt | 390 | 3 | sample rate | 14.6 |

Reading the sample sheet the honest way:

- The page earns impressions for its main cluster but sits low on the first page or on the second page for the non-branded terms, so clicks are modest. That is a position story first, not automatically a title problem.
- The branded query performs as expected for a business name search.
- The informational query earns impressions the service page is not built to satisfy — supporting the guide-page plan.
- No universal "good CTR" is applied. CTR is judged against position and query type, and this sample baseline is saved for like-for-like comparison after changes.

---

## Week 2: Audit and metadata

### Competitor gap findings (competitor-content-gap) — SAMPLE

Three fictional competing pages were recorded in `data/competitor-templates/`. Sample findings:

- Competitors name the practitioner who performs treatments; this page does not. Gap: add real practitioner names and credentials (supplied by the business, not invented).
- Competitors include a "what to expect at your appointment" section; this page jumps from technology history to a booking button. Gap: add an appointment walkthrough.
- Competitors answer suitability questions (skin types, preparation, aftercare) on the service page; this page does not. Gap: short suitability and aftercare sections.
- Competitors show prices; this business chooses not to. That is a business decision, not an error. The page should say how pricing is confirmed (for example, at consultation) instead of leaving a silent gap. No prices are invented.

### URL and metadata audit (url-metadata-audit)

- URL `/laser-hair-removal/` is clear and matches the cluster. Keep.
- Title tag exists but is generic and does not name the city the cluster targets.
- Meta description missing. Google is generating snippets from page text, including the technology-history opening.
- Two other service pages share the same title pattern with only the service name swapped. Acceptable, but each should name its own differentiator where true.

### Title and meta before/after (title-meta-optimization) — SAMPLE wording

**Before**

- Title: "Laser Hair Removal | Example Glow Med Spa"
- Meta description: (none)

**After (sample wording, to be approved by the business)**

- Title: "Laser Hair Removal in [City] | Example Glow Med Spa"
- Meta description: "Laser hair removal at Example Glow Med Spa in [City]. See how treatment works, who it suits, and what to expect at your appointment. Book a consultation."

Notes recorded with the change:

- Title links are built automatically by Google; the title tag is a suggestion. The new title is clearer, but what shows may still be rewritten.
- No price, discount, or outcome claim is included, because none was supplied.
- Change date recorded in `data/audit-templates/` so CTR can be compared like for like later.

---

## Week 3: Content, headings, entities, and E-E-A-T

### Heading outline (heading-silo-architecture) — SAMPLE

Proposed structure for the page (H1 once, H2 sections, H3 subsections):

```text
H1: Laser Hair Removal in [City]
  H2: What laser hair removal does
  H2: Who it suits
    H3: Skin and hair types
    H3: When to wait or choose another treatment
  H2: What to expect at your appointment
    H3: Before treatment
    H3: During treatment
    H3: Aftercare
  H2: How many sessions people usually need
  H2: Meet your practitioner
  H2: Pricing and consultation
  H2: Common questions
  H2: Book a consultation
```

The technology-history opening is cut to two short sentences under "What laser hair removal does." The hub page for treatments links to this page and sibling service pages; the planned guide page links here with descriptive anchor text.

### Semantic coverage (semantic-content-optimization)

- Added coverage: suitability, preparation, aftercare, session expectations, and what happens at the appointment — the gaps found in Week 2.
- No word-count target was set and no keyword density was chased. Sections end when the question is answered.
- The main cluster terms appear naturally in the title, H1, opening, and a few headings. No stuffing.

### Entity coverage (entity-optimization) — SAMPLE

| Entity | Status on page |
|---|---|
| Example Glow Med Spa (business) | Named, consistent |
| [City] (service area) | Added to title, H1, and opening |
| Laser hair removal (service) | Named clearly throughout |
| Practitioner name and credentials | Missing — business to supply real names; not invented |
| Device or technology name | Not supplied — marked "not checked," left out rather than guessed |
| Related services (facials, injectables) | Named only in internal-link section |

### E-E-A-T and content quality (eeat-content-quality)

- This is a YMYL-adjacent health service, so accuracy and trust carry extra weight.
- Findings: no named practitioner, no credentials, no review or update date, contact details only in the footer.
- Fixes: add real practitioner name and qualifications, a "last reviewed" date once the business reviews the text, and visible phone and address near the booking section.
- Framing kept honest: E-E-A-T is not a specific ranking factor; trust matters most. Helpful content has been part of core ranking since March 2024, so the goal is a genuinely helpful page, not signal gaming.
- No fake reviews were added, and no star rating was claimed anywhere.

### Content brief (content-brief-builder)

A brief was produced for the planned guide page covering: informational intent, its cluster, proposed outline, entities to name, internal links to and from the service page, schema choice (Article, if the guide is published as an article), and trust requirements (named author or reviewer). The brief explicitly forbids inventing session counts, prices, or results claims.

---

## Week 4: Links, schema, and CTR

### Internal link plan (internal-linking) — SAMPLE

| From (SAMPLE) | To | Anchor text (SAMPLE) | Why |
|---|---|---|---|
| Treatments hub page | `/laser-hair-removal/` | laser hair removal | Hub-to-spoke structure |
| Homepage services section | `/laser-hair-removal/` | Laser hair removal in [City] | Priority service visibility |
| Guide page (planned) | `/laser-hair-removal/` | book a laser hair removal consultation | Informational to transactional path |
| `/laser-hair-removal/` | Guide page (planned) | how laser hair removal works | Deeper reading for researchers |
| `/laser-hair-removal/` | Contact / booking page | Book a consultation | Clear next step |

- Orphan check: one old promotional page had no internal links. Recommendation: link it from a relevant page if it still matters, or retire it with a 301 redirect to the closest relevant page.
- Anchor text is descriptive and varied. The same exact-match phrase is not repeated on every link.

### Schema choice (schema-markup)

Chosen, because each matches visible page content:

- **LocalBusiness** (or the most specific applicable subtype) on the site level: real name, address, phone, opening hours — exactly as shown on the site.
- **Service** on this page: service name, provider, and area served, matching the visible text.
- **BreadcrumbList** matching the visible breadcrumb trail.

Deliberately not used:

- **FAQPage for rich results:** FAQ rich results were retired for all sites in May 2026. The common-questions section stays as helpful visible content, without chasing a retired rich result.
- **HowTo:** rich results retired in 2023, and the page is not a how-to guide.
- **Review / AggregateRating:** no real, visible reviews were supplied. Fake ratings are never added.
- **Offer with price:** prices are not published, so no price is marked up.
- **Anything "for AI Overviews":** AI Overviews and AI Mode need no special schema and no llms.txt for Google. Indexed and snippet-eligible is the requirement; clear content does the rest.

Markup was validated before publishing and recorded in `data/schema-templates/`.

### CTR test plan (ctr-optimization)

- **Baseline:** the Week 1 sample GSC excerpt, saved with its date range.
- **Change under test:** the new title tag and meta description from Week 2. One change set at a time; headings and content changes are dated separately.
- **Measurement:** compare clicks, impressions, CTR, and average position for the main cluster queries over a like-for-like period after Google has recrawled the page. Judge CTR against position and query type — there is no universal good CTR.
- **AI answer watch:** if AI Overviews appear for the informational queries, clicks may fall even if the page is cited. Cited pages tend to do better than uncited ones, so the guide page aims to be the clearest source. Impact is measured in Search Console, not assumed.
- **Decision rule:** keep, revise, or revert based on the like-for-like data. No outcome is promised in advance.

---

## Audit findings priority list (on-page-audit)

Consolidated from all four weeks, in priority order:

**Fix now**

1. Add the missing meta description and clearer title (done in Week 2, dated for measurement).
2. Replace the technology-history opening with an intent-matched opening: what it is, who it suits, next step.
3. Add appointment walkthrough, suitability, and aftercare sections (competitor gaps).
4. Add internal links from the treatments hub and homepage; resolve the orphan promotional page.

**Fix next**

5. Add real practitioner name, credentials, and review date (waiting on business-supplied facts).
6. Publish the guide page from the brief and interlink it with this page.
7. Resolve the overlapping blog post: refocus as the guide or merge and 301 redirect.
8. Add Service and BreadcrumbList schema matching visible text; validate.

**Monitor**

9. CTR and position for the main cluster after recrawl, like for like.
10. Whether AI Overviews appear for the informational queries, and the click impact in Search Console.

### What was "not checked"

Honest list of everything this example did not verify, because the data was not supplied:

- Search volumes for any term — not supplied, not invented.
- Treatment pricing and session counts — business does not publish them; left out.
- Device or technology model — not supplied.
- Practitioner credentials — fictional business; real names must come from the business.
- Technical SEO beyond on-page scope: crawl budget, site speed, Core Web Vitals, index coverage — not checked in this example.
- Backlinks and off-page authority — out of scope for this pack, not checked.
- Competitor traffic, rankings history, or revenue — not available and not estimated.
- Whether any change improved rankings or traffic — unknowable in advance and not promised. Only later Search Console data, compared like for like, can say what happened.

---

## What this example shows

The workflow is the point: real data first, intent before writing, clusters before pages, audit before edits, honest titles, clear headings, named entities, trust signals that are true, internal links that help readers, schema that matches visible text, and CTR judged in context. Every step used the data provided, marked the rest "not checked," and promised no ranking, traffic, or click outcome.

Replace Example Glow Med Spa with your real business, the sample numbers with your real Search Console export, and run the same steps from `WORKFLOW.md`.
