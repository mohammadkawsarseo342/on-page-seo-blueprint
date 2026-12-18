# URL & Metadata Audit Sheet

One row per URL, recorded from the live page (or a crawl/export you name).
This is the factual backbone of an on-page audit: what each URL actually
returns and declares today.

## Instructions

- Record what the page actually shows, not what it should show. Copy the
  title tag, meta description, and H1 exactly as found; fixes go in the Fix
  column, not by quietly editing the observed values.
- **Status:** the HTTP status you observed (for example 200, 301, 404), and
  where a redirect goes. If you did not check, write "not checked".
- **Title length:** character count of the title as found. Length is a
  display consideration, not a ranking rule — record it, do not treat any
  character count as a guarantee of how Google will display the title.
- **Canonical:** the canonical URL declared on the page, or "none found", or
  "not checked". Note when the canonical points to a different URL than the
  page itself.
- **Indexable:** yes / no / not checked, based on what you observed (robots
  meta, X-Robots-Tag, robots.txt where relevant). State the evidence in
  Issues when it is "no".
- **In sitemap:** yes / no / not checked, against the sitemap you actually
  opened (name it in Notes or the header below).
- **Internal links in:** count or list from a named source (crawl, CMS, manual
  check) with date. If unknown, "not checked" — do not guess a count.
- **Issues:** only problems you observed. Separate "observed" from "suspected"
  in your wording; a suspicion is a question to verify, not a finding.
- **Fix / Done date:** the agreed fix and the date it was actually done.
  Leave Done date empty until the fix is live and re-checked.

Site: [domain]
Sitemap checked: [sitemap URL or "not checked"]
Audit date: [YYYY-MM-DD]
Source of observations: [live pages / named crawl tool + date / CMS export + date]

## Audit table

| URL | Status | Title tag (as found) | Title length (chars) | Meta description (as found) | H1 (as found) | Canonical | Indexable | In sitemap | Internal links in | Issues | Fix | Done date |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  | not checked | not checked | not checked |  |  |  |
|  |  |  |  |  |  |  | not checked | not checked | not checked |  |  |  |
|  |  |  |  |  |  |  | not checked | not checked | not checked |  |  |  |

## Patterns to look for once rows are filled

- Duplicate or near-duplicate titles/meta descriptions across URLs.
- Missing H1, multiple H1s, or an H1 that contradicts the title's intent.
- Canonicals pointing away from the page, or indexable pages missing from the
  sitemap (and non-indexable pages present in it).
- Important pages with few or no internal links in.
- Redirect chains or important URLs returning errors.

Each pattern you report must point back to specific rows above — no finding
without the observed evidence behind it.
