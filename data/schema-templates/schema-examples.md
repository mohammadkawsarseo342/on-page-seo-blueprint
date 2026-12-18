# Schema Examples (JSON-LD)

**SAMPLE DATA:** every name, URL, price, and fact in the examples below is
fictional and labeled as sample. Replace all of it with real facts that are
visible on the real page before using any of it. Never ship sample values.

## Rules — read first

- **Markup must match visible text.** Names, authors, prices, opening hours,
  questions and answers in schema must be the same facts a visitor can see on
  the page. Marking up invisible or invented facts is spammy and can earn a
  manual action.
- **No self-serving ratings.** Do not mark up reviews/ratings about your own
  business on your own site to chase stars; Google treats self-serving review
  markup as ineligible for rich results.
- **Validate in the Rich Results Test** (Google's tool) after adding markup,
  and record the date and result. "Valid" means the markup parses and is
  eligible to be considered — it does not guarantee display.
- **Markup does not guarantee display.** Google decides whether to show a
  rich result. Schema helps machines understand the page; it is not a ranking
  lever you can promise results from, and no outcome is guaranteed.
- **Only mark up what is real.** If the business has no physical location, no
  listed price, or no named author, leave that property out. Empty beats
  invented, every time.
- Keep one consistent entity: the same business name, URL, and logo across
  Organization / LocalBusiness / WebSite markup and the visible site.

## Retired rich-result types — do not chase these

Google has retired several rich results. The schema.org types may still be
valid vocabulary, but they earn nothing in Google Search:

- **HowTo** — rich results retired in 2023.
- **Sitelinks search box** (WebSite `potentialAction` SearchAction) — retired
  in 2024. The WebSite type itself is still used for site name (below).
- **2025 batch** — a group of less-used rich result types retired during
  2025; check Google's current structured-data documentation before adding
  any niche type, and treat anything not listed there as earning nothing.
- **FAQPage** — FAQ rich results retired in May 2026 (see the FAQPage note
  below).

Before adding any type not shown here, check Google's current documentation
and record the check date. If it is not documented as supported, assume it
earns nothing in Google.

## Organization

For the business/brand behind the site. Use real name, URL, and logo.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Glow Med Spa (SAMPLE)",
  "url": "https://example.com/",
  "logo": "https://example.com/sample-logo.png",
  "sameAs": [
    "https://example.com/sample-social-profile"
  ]
}
```

Notes: `sameAs` lists real, official profiles only. Do not add profiles the
business does not control.

## WebSite (site name)

Helps Google understand the site's preferred name. Note: the sitelinks search
box feature was retired in 2024, so no `potentialAction` is included.

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Example Glow Med Spa (SAMPLE site name)",
  "url": "https://example.com/"
}
```

## Article with author

For articles/guides with a real, named author. The author name and
credentials must match what is visible on the page (byline / author box).

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Sample Article Headline (SAMPLE)",
  "author": {
    "@type": "Person",
    "name": "Jane Example (SAMPLE author)",
    "jobTitle": "Sample job title — replace with the real author's real role"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Example Glow Med Spa (SAMPLE)",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/sample-logo.png"
    }
  },
  "datePublished": "2026-01-01",
  "dateModified": "2026-01-01",
  "mainEntityOfPage": "https://example.com/sample-article"
}
```

Notes: dates above are sample placeholders — use the article's real
published/modified dates. Do not invent an author or credentials to fill
this in; if there is no real named author, say so and reconsider the markup.

## BreadcrumbList

Mirror the breadcrumb trail actually shown (or the real site hierarchy).

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home (SAMPLE)",
      "item": "https://example.com/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Services (SAMPLE)",
      "item": "https://example.com/services"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Example Laser Treatment (SAMPLE)",
      "item": "https://example.com/services/example-laser-treatment"
    }
  ]
}
```

## LocalBusiness

For a real business with a real location customers can visit. Every field
must match visible page facts (name, address, phone, hours).

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Example Glow Med Spa (SAMPLE)",
  "url": "https://example.com/",
  "telephone": "+1-555-0100",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Sample Street",
    "addressLocality": "Example City",
    "addressRegion": "EX",
    "postalCode": "00000",
    "addressCountry": "US"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "09:00",
      "closes": "17:00"
    }
  ]
}
```

Notes: the phone, address, and hours above are sample placeholders. Use a
more specific subtype (for example a medical or store subtype) only when it
truthfully describes the business. No `aggregateRating` for your own
business's own reviews — that is self-serving markup.

## Product + Offer

Only for a real product with a real, current price visible on the page.

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Sample Product Name (SAMPLE)",
  "description": "Sample description — replace with the real product description visible on the page.",
  "image": "https://example.com/sample-product.jpg",
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/sample-product",
    "priceCurrency": "USD",
    "price": "0.00",
    "availability": "https://schema.org/InStock"
  }
}
```

Notes: the price above is a zero sample placeholder, deliberately not a
plausible price. Put a price in markup only when that exact price is real,
current, and visible on the page. Availability must reflect reality too —
do not mark out-of-stock items as in stock.

## Service

For a real service the business provides, typically on a service page.

```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Example Laser Treatment (SAMPLE)",
  "serviceType": "Sample service type",
  "provider": {
    "@type": "LocalBusiness",
    "name": "Example Glow Med Spa (SAMPLE)",
    "url": "https://example.com/"
  },
  "areaServed": "Example City (SAMPLE — replace with the real service area)",
  "url": "https://example.com/services/example-laser-treatment"
}
```

Notes: `areaServed` must be places the business genuinely serves. Do not add
an Offer/price to a Service unless the price is real, current, and visible
on the page.

## FAQPage — note on retirement

FAQ rich results in Google were retired in May 2026. FAQPage markup is still
valid schema.org vocabulary and may be understood by other systems, but it
earns nothing in Google Search — do not add it expecting a Google rich
result, and do not sell it to a client on that basis. If FAQ content exists
on the page because it genuinely helps readers, the visible questions and
answers are what matter; any markup must match them exactly. Treat "add FAQ
schema to win rich results" advice as out of date.

## Before shipping any schema

- [ ] Every value replaced with a real fact visible on the page; no sample
      names, URLs, prices, or dates remain.
- [ ] No self-serving rating/review markup.
- [ ] No retired type added in expectation of a Google rich result.
- [ ] Validated in the Rich Results Test; date and result recorded (or
      honestly marked "not checked").
- [ ] Client told plainly: valid markup does not guarantee display or any
      ranking outcome.
