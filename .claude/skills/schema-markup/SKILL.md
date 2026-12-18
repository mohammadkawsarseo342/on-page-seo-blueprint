---
name: schema-markup
description: "Choose, write, and validate structured data that matches visible page content. Use when the user asks for schema markup, JSON-LD, rich results, FAQ schema, review stars, breadcrumbs, or why a rich result is not showing."
---

## When to use it
- A page qualifies for a supported rich result and has no markup yet.
- Existing markup is invalid, outdated, or mismatched with visible text.
- The user asks for FAQ, HowTo, or review markup that may be retired.
- Organization, LocalBusiness, Product, Article, or Event facts need
  machine-readable clarity that mirrors the page.
- Do not add schema to chase AI answers; no special schema is required
  for AI Overviews or AI Mode beyond indexed, snippet-eligible pages.
- Pair with `entity-optimization` for names, sameAs, and fact consistency.
- Pair with `on-page-audit` when markup is one finding among many.

## Inputs needed — do not guess
- The live page and its visible facts, checked on a stated date.
- `data/page.json` for page type, business facts, and primary entity.
- `data/schema-templates/schema-examples.md` for the pack's patterns.
- Real prices, dates, ratings, authors, and addresses — empty means omit
  the property or ask; never invent a value to complete the markup.
- Whether reviews shown are genuinely from customers and visible on-page.
- Current markup on the page, extracted, not assumed.
- The target rich result and why this page type qualifies for it.

## Exact steps
1. Confirm the type is still supported in Google's rich results gallery
   as of late 2026: Article, BreadcrumbList, Carousel, Course list,
   Dataset, Discussion forum, Education Q&A, Employer aggregate rating,
   Event, Image metadata, Job posting, Local business, Math solver,
   Movie, Organization, Product, Profile page, Q&A, Recipe, Review
   snippet, Software app, Speakable, Subscription/paywalled content,
   Vacation rental, and Video.
2. Note the limits: BreadcrumbList is desktop only since January 2025,
   and Dataset appears in Dataset Search only.
3. Refuse retired types as rich-result plays: HowTo (September 2023),
   sitelinks search box (November 2024), Course Info, ClaimReview,
   Estimated Salary, Learning Video, Special Announcement, and Vehicle
   Listing (2025), Practice problems (January 2026), and FAQ rich
   results for all sites (May 2026).
4. Explain FAQPage remains a valid schema.org type but earns nothing in
   Google; leaving retired markup in does no harm and earns nothing.
5. Match every property to visible page content; structured data must
   match visible text, and hidden or invented facts are removed.
6. Reject self-serving review or aggregateRating markup on the business's
   own pages; it is ineligible and must not be added.
7. Write JSON-LD, the preferred format, with one clear main entity per
   page and consistent names across page, schema, and profiles.
8. Use sameAs only for authoritative profiles that are real and verified.
9. Validate with the Rich Results Test and fix every error; treat
   warnings as decisions to record, not noise to ignore silently.
10. State plainly that valid markup does not guarantee rich result
    display; Google decides whether and how to show it.
11. Re-check markup after any page edit that changes price, date, author,
    or availability, so schema never drifts from the visible page.
12. Record the type, properties, validation date, and result per URL.

- Confirm dates use a clear, unambiguous format and reflect the real
  event, publication, or expiry date shown to visitors.
- Check image properties point to real images on the page, not stock
  placeholders or logos presented as product photos.
- Keep author and publisher entities consistent with bylines and the
  Organization markup used across the site.
- For Product markup, align price and availability with the visible
  offer and update both together when either changes.
- For LocalBusiness markup, match opening hours, address, and phone to
  the contact page and profiles, character for character where possible.
- Remove markup for content that was deleted from the page; stale schema
  describing invisible content is a mismatch, not a bonus.

## Output
- The JSON-LD block, ready to paste, with sample values labeled as sample.
- A property-to-visible-text map proving each value appears on the page.
- A retired-type note where the user asked for markup that earns nothing.
- Validation results with date, errors fixed, and warnings explained.
- A list of properties omitted because the real fact was not supplied.
- Open questions for any fact needed before markup can be completed.

- A maintenance note naming who updates markup when prices, dates, or
  authors change, so accuracy does not depend on memory.
- A plain-English summary of what each type can and cannot earn, so
  expectations are set before the markup ships.

## Quality bar
- Every value is real, current, and visible on the page.
- No fake reviews, ratings, prices, dates, or authors appear anywhere.
- Only supported types are presented as rich-result opportunities.
- JSON-LD validates cleanly in the Rich Results Test.
- Names and facts match the page and profiles exactly.
- The output never promises display, clicks, or ranking improvement.
- Retired markup is described honestly: harmless to leave, earns nothing.

## Failure fixes
- Valid markup, no rich result: confirm eligibility, page quality, and
  query fit; display is Google's choice and is never guaranteed.
- Rich result disappeared: check whether the type was retired, the page
  content changed, or properties stopped matching visible text.
- FAQ markup added for visibility: explain the May 2026 retirement and
  redirect effort to answer-first passages and snippet quality instead.
- Review stars requested for own testimonials: refuse self-serving markup
  and suggest collecting genuine third-party reviews instead.
- Errors after a redesign: re-extract markup, re-validate, and align
  properties with the new visible content before resubmitting anything.
- Schema contradicts the page: the visible page wins; fix or remove the
  property the same day the contradiction is found.
- Markup validates but describes a different page after a template
  change: re-extract, compare against visible text, and correct or remove.
- Multiple conflicting blocks describe one entity: consolidate to one
  clear main entity and delete duplicates that disagree.
