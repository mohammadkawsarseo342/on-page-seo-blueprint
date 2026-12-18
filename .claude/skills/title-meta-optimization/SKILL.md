---
name: title-meta-optimization
description: "Use when the user asks to write or improve a title tag, meta description, title link, or search snippet, or asks why Google changed their title. Also use when the user asks for higher click-through from search results without misleading searchers."
---

# Title and Meta Optimization

Writes title elements and meta descriptions that describe the page
accurately and earn the click honestly. Google builds the displayed
title link automatically and chooses snippets dynamically, so this
skill makes the strongest clear suggestion rather than promising an
exact display.

## When to use it

- The user asks for a title tag or meta description for a page.
- Existing titles are duplicated, boilerplate, stuffed, or vague.
- Google displays a different title than the one the user wrote.
- Impressions are healthy but clicks lag similar pages on the site.
- A page's intent or angle changed and metadata must follow.
- Launching a page and needing metadata that matches its H1 and content.
- Reviewing metadata after a cluster or intent change.
- Preparing variants to test, with tracking set up before the change.

## Inputs needed — do not guess

- `data/page.json` — page topic, audience, goal, brand name, constraints.
- `data/keyword-templates/keyword-cluster-sheet.md` — primary query and
  intent for this page; metadata serves that cluster, not every variant.
- `data/audit-templates/url-metadata-audit-sheet.md` — current title
  element, meta description, H1, and og:title exactly as served.
- `data/gsc-templates/gsc-query-sheet.md` — real queries and position,
  so CTR is judged in context, not in isolation.
- `data/gsc-templates/ctr-tracker.md` — past title changes and dates,
  so a new variant is not a repeat of a failed one.
- The page content itself: metadata must describe what is actually on
  the page, including real specifics such as author, date, or price
  only when those facts are true and visible.
- Brand rules: how the brand name is written, and where it sits.
- If content is not final, metadata is a draft; label it as such.

## Exact steps

1. Confirm intent and primary query from the cluster sheet; write for
   the searcher behind that query, in their language and script.
2. Read the current title element, H1, main visual title, and og:title
   from the audit sheet; note contradictions Google may resolve itself.
3. Draft the title element: descriptive, concise, one clear main title,
   important words early, brand concisely at the start or end.
4. Apply the practitioner working range of roughly 50 to 60 characters
   as a guide, labeled as opinion; Google sets no character limit and
   truncates the title link to fit the device.
5. Check the draft against spam policy: no keyword stuffing, no
   repeated boilerplate across pages, no misleading claims.
6. Align title element, H1, and og:title in meaning; they need not be
   identical, but they must not tell three different stories.
7. Draft the meta description: unique to this page, specific, honest,
   with real details where they help the searcher decide.
8. Apply the practitioner working range of roughly 140 to 160
   characters as a guide, labeled as opinion, not a Google rule.
9. Remember snippet mechanics: snippets come primarily from page
   content, and the meta description is used when it describes the
   page better for that query, so the opening content matters too.
10. Check the first visible paragraphs can serve as a good snippet for
    the primary query; suggest edits if they cannot.
11. Verify no snippet controls block display unintentionally: nosnippet,
    max-snippet, and data-nosnippet restrict snippets, and nosnippet
    also stops AI Overviews and AI Mode drawing directly on the page.
12. Produce two or three honest variants when testing is planned, each
    differing in angle, not in keyword repetition.
13. Log the chosen title, date, and reasoning in
    `data/gsc-templates/ctr-tracker.md` before it goes live.
14. Set the review date far enough out for meaningful data, and compare
    CTR only against similar position, intent, and device afterwards.

## Output

- Recommended title element and meta description, ready to paste.
- One or two alternate variants with the angle difference explained.
- Character counts for each draft, labeled with the practitioner range
  as opinion rather than a rule.
- Alignment notes for H1 and og:title where they should change too.
- Snippet-readiness notes for the opening page content.
- A CTR tracker entry: old title, new title, date, review date.
- Claims check: every specific in the metadata verified on the page.
- Not-checked labels if live metadata or content could not be read.

## Quality bar

- Accuracy first: metadata describes the real page; no bait, no
  invented prices, dates, ratings, or superlatives the page cannot prove.
- Title-link mechanics are stated correctly: Google builds title links
  from the title element, main visual title, headings, og:title, other
  prominent text, anchor text, links pointing to the page, and WebSite
  structured data; the title element is the strongest suggestion.
- Every page gets its own title and description; duplicated boilerplate
  is flagged and replaced, not shuffled.
- Important words come first because display truncates to fit devices.
- Brand appears concisely at the start or end, consistently site-wide.
- Same language and script as the page content throughout.
- No keyword lists in meta descriptions and no stuffing anywhere;
  related terms appear only where they read naturally.
- CTR expectations stay honest: position and result features move CTR
  more than wording alone, and no universal good CTR exists.
- Testing changes one meaningful thing at a time and waits for data.
- Variants are genuinely different angles a searcher would value.

## Failure fixes

- Google rewrote the title: compare title element, H1, og:title, and
  anchor text for contradictions or stuffing, fix the weakest signal,
  and explain that display is ultimately Google's choice.
- Title truncates badly: move important words earlier and cut
  boilerplate; do not chase an exact character count as if it were law.
- CTR low but position low too: fix content, intent fit, and links
  first; metadata cannot rescue a result few searchers reach.
- Meta description ignored: check it is unique and specific, then
  improve opening content, since snippets draw primarily from content.
- User wants clickbait or stuffed titles: decline, explain spam policy
  and trust cost, and offer the strongest honest variant instead.
- Brand name eats the title: shorten to the concise brand form or move
  it to the end, keeping the descriptive part dominant.
- Same title needed on near-duplicate pages: differentiate by the real
  difference, such as location or variant, or consolidate the pages.
- No data after a change: wait for the review date, widen the range,
  and record inconclusive honestly rather than declaring a win.
