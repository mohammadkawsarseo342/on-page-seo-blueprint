# On-Page Audit Checklist

Use per page. Mark every item one of: **Pass**, **Fix**, or **Not checked**.
"Not checked" is an honest, acceptable answer — an item you did not actually
look at must never be marked Pass. Record the page URL, the date, and the
evidence for anything marked Fix.

Page URL:
Target cluster (from `data/keyword-templates/keyword-cluster-sheet.md`):
Page facts record: `data/page.json` (filled from real facts)
Audit date:
Auditor:

## 1. Intent match

- [ ] The page type (service, product, guide, location…) matches the
      cluster's search intent. — Pass / Fix / Not checked
- [ ] The opening content answers the searcher's main need without making
      them hunt. — Pass / Fix / Not checked
- [ ] The page does not promise a service, product, price, or location the
      business does not really offer. — Pass / Fix / Not checked
- [ ] The next step offered (call, book, buy, read on) fits the intent. —
      Pass / Fix / Not checked

## 2. Title & meta

- [ ] Title tag exists, is unique on the site, and names the topic honestly.
      — Pass / Fix / Not checked
- [ ] Title is not stuffed with repeated keywords or locations. —
      Pass / Fix / Not checked
- [ ] Meta description exists, is unique, and describes this page (not a
      generic site blurb). — Pass / Fix / Not checked
- [ ] Title and meta make no claim the page does not support (price, offer,
      superlative, guarantee). — Pass / Fix / Not checked

## 3. Headings

- [ ] Exactly one H1, matching the page topic and intent. —
      Pass / Fix / Not checked
- [ ] H2/H3 structure follows a logical order a reader can scan. —
      Pass / Fix / Not checked
- [ ] Headings describe their sections; none are keyword lists in disguise.
      — Pass / Fix / Not checked

## 4. Content quality / E-E-A-T

- [ ] Content is written from real facts about this business, not generic
      filler that could describe anyone. — Pass / Fix / Not checked
- [ ] Author is named where authorship matters, with real, verifiable
      credentials (from `data/page.json`). — Pass / Fix / Not checked
- [ ] Proof points are real and showable (reviews, photos, credentials, case
      details with permission). — Pass / Fix / Not checked
- [ ] Prices, offers, and availability shown are real and current, or absent.
      — Pass / Fix / Not checked
- [ ] No invented statistics, testimonials, or results anywhere on the page.
      — Pass / Fix / Not checked
- [ ] Contact / business identity information is present and consistent. —
      Pass / Fix / Not checked

## 5. Entities & semantic coverage

- [ ] Main entities from `data/page.json` are named clearly and consistently.
      — Pass / Fix / Not checked
- [ ] Subtopics a searcher with this intent would expect are covered, or
      consciously left to a linked page. — Pass / Fix / Not checked
- [ ] Related terms appear naturally in context; nothing reads as keyword
      stuffing. — Pass / Fix / Not checked

## 6. Internal links

- [ ] The page receives internal links from relevant pages (recorded in
      `data/page.json` / audit sheet). — Pass / Fix / Not checked
- [ ] Outgoing internal links point to relevant next pages. —
      Pass / Fix / Not checked
- [ ] Anchor text is descriptive (says what the destination is), not
      "click here" or a stuffed keyword phrase. — Pass / Fix / Not checked
- [ ] Links are crawlable (real href links, not script-only buttons). —
      Pass / Fix / Not checked
- [ ] No broken internal links found on the page. — Pass / Fix / Not checked

## 7. Images & alt text

- [ ] Images are relevant to this page and this business (real photos where
      the page claims real work/results). — Pass / Fix / Not checked
- [ ] Alt text describes the image for someone who cannot see it; decorative
      images are handled as decorative. — Pass / Fix / Not checked
- [ ] No alt text is a keyword list. — Pass / Fix / Not checked
- [ ] Image file sizes / dimensions are reasonable for the page (observed,
      not assumed). — Pass / Fix / Not checked

## 8. URL

- [ ] URL is readable, stable, and reflects the page topic. —
      Pass / Fix / Not checked
- [ ] URL returns a 200 status (or the intended redirect) when checked. —
      Pass / Fix / Not checked
- [ ] Canonical tag is present and points where intended. —
      Pass / Fix / Not checked
- [ ] Page is indexable as intended and present in the sitemap if it should
      be. — Pass / Fix / Not checked

## 9. Schema

- [ ] Schema types present are recorded in `data/page.json` from the live
      page, not assumed. — Pass / Fix / Not checked
- [ ] Markup matches visible page text (names, prices, authors, FAQs). —
      Pass / Fix / Not checked
- [ ] No self-serving rating/review markup. — Pass / Fix / Not checked
- [ ] Markup validated in Google's Rich Results Test (record date/result, or
      Not checked). — Pass / Fix / Not checked

## 10. Cannibalization check

- [ ] No other page targets the same cluster with the same intent (checked
      against the cluster sheet and, where available, GSC page data). —
      Pass / Fix / Not checked
- [ ] If another page does compete, the owning page is decided and noted. —
      Pass / Fix / Not checked / Not applicable

## 11. GSC baseline

- [ ] Baseline clicks, impressions, CTR, and average position recorded in
      `data/gsc-templates/gsc-query-sheet.md` with date range and property,
      or marked "not checked". — Pass / Fix / Not checked
- [ ] Branded vs non-branded queries for this page are distinguishable. —
      Pass / Fix / Not checked

## Audit summary

- Fixes found (list, in priority order):
- Items not checked (list honestly — these are not passes):
- Facts still needed from the client:
- Next check date:
