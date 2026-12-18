---
name: semantic-content-optimization
description: "Optimize a page's topical and semantic coverage without keyword stuffing. Use when the user asks to improve topical depth, cover subtopics, add related terms, fix thin content, win a featured snippet, or make a page more likely to be cited in AI answers."
---

## When to use it
- A page ranks or nearly ranks but reads thin, narrow, or repetitive.
- The user asks for related terms, subtopics, LSI-style coverage, or depth.
- A page should answer a question cleanly enough for a featured snippet.
- A page is indexed and snippet-eligible but is not cited in AI answers.
- A rewrite must match search intent better: informational, navigational,
  transactional, commercial investigation, or local.
- Do not use it to chase a keyword density target; none exists.
- Do not use it to pad word count; there is no word-count target.
- Pair with `entity-optimization` when named things are unclear.
- Pair with `content-brief-builder` when the page does not exist yet.

## Inputs needed — do not guess
- The live page URL and its full current text, checked on a stated date.
- `data/page.json` for the page's primary cluster, intent, and audience.
- `data/keyword-templates/keyword-cluster-sheet.md` for the cluster terms.
- `data/competitor-templates/competitor-gap-sheet.md` if competitors were
  actually checked; if not checked, write "not checked" and ask.
- Google Search Console queries for the page, if available, with date range.
- What the business can truthfully claim: services, areas, prices, proof.
- First-hand material only the author has: photos, tests, cases, data.
- If intent, audience, or real offer is empty, ask; never invent it.
- Sample or placeholder data must be labeled as sample wherever it appears.

## Exact steps
1. State the intent in one sentence and check the page type matches what
   already ranks for that intent; flag a format mismatch before rewriting.
2. List the subtopics the topic genuinely includes, from the cluster sheet,
   real user questions, and checked competitor pages — not from imagination.
3. Map each subtopic to one heading; structure headings hierarchically,
   descriptively, with one clear main title and no skipped levels for styling.
4. Mark each subtopic covered, thin, missing, or out of scope, with the
   exact heading or paragraph that proves the judgment.
5. For every missing subtopic, write what the reader needs to decide or do,
   then draft the passage from real facts supplied by the user or the page.
6. Use related terms naturally where they name real things; delete any
   sentence that exists only to repeat the primary keyword.
7. Put an answer-first passage under each question heading: a self-contained
   block that still makes sense quoted alone, roughly 40-60 words for a
   paragraph snippet as a practitioner pattern, not a Google rule.
8. Match snippet shape to query shape: paragraph for definitions, a real
   list for steps or items, a real table for comparisons.
9. Cover genuine follow-up questions, because a page can be cited in an AI
   answer for a follow-up it never ranked for on its own.
10. Add original, first-hand material where it exists; people-first content
    is now part of core ranking since the helpful content system was
    retired as a separate system in March 2024.
11. Check image alt text: descriptive, concise, relevant; empty alt for
    decorative images; stuffed alt text is spam and must be rewritten.
12. Check the URL still uses simple descriptive words with hyphens; if it
    must change, plan a permanent redirect and update internal links.
13. Re-read for stuffing: repeated exact phrases, keyword lists, and
    boilerplate blocks repeated across pages all get cut or rewritten.
14. Record every change against the heading it touched, so the user can
    approve line by line instead of trusting a summary.

- Check that the opening passage names the topic, audience, and outcome
  plainly, so a reader and a snippet extractor both get oriented fast.
- Verify comparisons use real criteria the buyer cares about, in a table
  only when the underlying facts are checked and current.
- Confirm local pages name the real service area once clearly instead of
  repeating city lists that read as stuffing.
- Make sure definitions define the term before using jargon built on it.

## Output
- A coverage map: subtopic, status, heading, action taken or still needed.
- The revised heading outline in hierarchy order.
- New or rewritten passages, each tied to its source fact or marked as
  needing a fact from the user.
- Answer-first blocks flagged as snippet and AI-citation candidates, with
  the note that selection is automatic and never owned or claimed.
- A cut list: stuffed, duplicated, or off-intent text removed, with reasons.
- Open questions where a fact was empty, phrased as direct asks.
- The date and source for every external claim used in the rewrite.

- A short summary of what changed, what was cut, and what still needs a
  fact from the user, so approval takes minutes not another meeting.
- Suggested follow-up pages for subtopics that outgrew this page, each
  with its own intent, instead of bloating the current URL.

## Quality bar
- Every subtopic earns its place by serving the stated intent.
- No keyword density figure, word-count target, or ranking promise appears.
- Passages stand alone when quoted; pronouns do not depend on prior text.
- Related terms read like normal expert writing, not a term list.
- Facts match the page, schema, and profiles; contradictions are flagged.
- Nothing is claimed about competitors that was not actually checked.
- The page answers the main question early, then earns depth below it.

## Failure fixes
- Rankings flat after adding length: check intent and format match first;
  more words on the wrong page type rarely fixes anything.
- Snippet lost or never won: confirm the page ranks well, the answer block
  sits directly under a question heading, and the text is visible HTML.
- AI answer cites others: strengthen answer-first passages, original
  material, and follow-up coverage; no special schema or llms.txt is
  needed for Google, and extra markup does not guarantee citation.
- Traffic falls while rankings hold: an AI answer may sit above the link;
  check the GSC generative AI report impressions before rewriting blindly.
- Recovery after a core update is slow: improvements tend to show after
  later core updates, not overnight; say so plainly instead of promising.
- Two own pages cover the same subtopics for one query: treat it as
  possible cannibalization and hand off to `on-page-audit` diagnosis.
- Headings promise answers the text never gives: rename the heading or
  write the missing passage; a mismatched heading erodes trust fast.
