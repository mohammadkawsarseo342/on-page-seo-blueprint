---
name: eeat-content-quality
description: "Review and strengthen experience, expertise, authoritativeness, and trust signals on a page. Use when the user asks about E-E-A-T, content quality, YMYL trust, author bios, credibility, or recovering from a core update."
---

## When to use it
- A page covers health, money, safety, or other YMYL topics.
- The user asks whether content looks trustworthy enough to rank or convert.
- Pages are anonymous, undated, unsourced, or written without experience.
- A site lost visibility around a core update and wants a quality review.
- AI-drafted content needs a human experience and accuracy pass.
- Do not use it to promise an E-E-A-T score; no such score exists in GSC.
- Do not treat E-E-A-T as a specific ranking factor; it is a quality lens.
- Pair with `entity-optimization` for author and organization clarity.
- Pair with `on-page-audit` when quality is one part of a wider audit.

## Inputs needed — do not guess
- The live page text, byline, dates, and author page, checked with date.
- `data/page.json` for topic, audience, and any YMYL classification.
- The author's real experience and credentials; empty means ask, not invent.
- First-hand material available: cases, tests, photos, data, interviews.
- Sources the page relies on, with links that actually support the claims.
- `data/audit-templates/output-quality-checklist.md` for the review pass.
- GSC data if a core-update drop is claimed, with date range and source;
  an unmeasured drop is written as "not checked".
- Business facts that build trust: address, contact route, policies.

## Exact steps
1. Classify the topic: YMYL pages get the strictest review, because
   quality signals carry more weight where health, money, or safety
   decisions are involved.
2. Check experience: does the page show first-hand use, visits, tests, or
   cases, or does it only restate what anyone could write?
3. Check expertise: is a named author with relevant, real credentials
   attached, and does the content depth match the claimed expertise?
4. Check authoritativeness: do reputable others cite, link, or recognize
   this author or organization for this topic, based on checked evidence?
5. Check trust first and hardest, since trust is the most important of
   the four: accurate claims, clear sourcing, honest limits, real contact
   details, and no deceptive presentation.
6. Remember a page need not show all four signals; judge which ones this
   topic and intent actually call for instead of forcing every signal.
7. Verify every factual claim against its source; delete or soften claims
   no source supports, and date any claim that can go stale.
8. Add people-first value: original information, complete answers to the
   real question, and a reason to choose this page over the alternatives.
9. Fix authorship mechanics: byline, author page, review date where a real
   review happened, and update notes that say what actually changed.
10. Remove trust leaks: fake reviews, invented statistics, stock-photo
    "team" members, hidden affiliate intent, and exaggerated promises.
11. For YMYL advice, add appropriate caution: limits of the advice, when
    to seek a qualified professional, and no diagnosis or guarantee
    language the business cannot stand behind.
12. Record each fix as evidence added, claim corrected, or signal still
    missing, so progress is visible without inventing a score.

- Check that contact routes actually work: a trust signal that bounces,
  rings out, or leads nowhere damages trust more than its absence.
- Verify testimonials name real customers with permission, or remove
  them; anonymous praise with stock photos is a trust leak.
- Confirm pricing, refund, and money-back wording on the page matches the
  real policy, using such wording only where the business truly offers it.
- Look for content written to chase a trend the author has no experience
  in, and recommend narrowing, co-authoring, or not publishing.
- Check that statistics carry a source and date beside them, not in a
  footnote nobody can trace back to the claim.
- Review comment or community handling where relevant: unanswered
  complaints under expert content undercut the expertise claim.

## Output
- A four-part review: experience, expertise, authoritativeness, trust,
  each with evidence found, gaps, and exact fixes.
- A claim-by-claim correction list with sources and dates.
- Author and organization trust fixes: byline, bio, contact, policies.
- A prioritized fix order, YMYL and trust items first.
- Open questions where credentials or proof must come from the user.
- A plain note that quality raters do not control rankings and rater
  data is not used directly in algorithms, so no rater score is chased.

- A do-not-publish list for claims that could not be sourced or proof
  that could not be verified, with what would make each publishable.
- Suggested first-hand assets to create next: a test, a case study, an
  interview, or original photos, each with an owner.

## Quality bar
- No invented credentials, reviews, statistics, or first-hand claims.
- Every strong claim traces to a source checked on a stated date.
- Trust fixes outrank cosmetic expertise decoration.
- The page reads as written for people first, not for search engines.
- Dates reflect real publication or real review, never refreshed fakery.
- Limits and uncertainty are stated where a reader could be harmed.
- Sample bios or placeholder proof are labeled as sample data.

## Failure fixes
- Core-update drop with no quick rebound: explain recovery tends to show
  after later core updates, not overnight; keep improving, keep measuring.
- Author has no credentials to show: lean on demonstrated experience,
  transparent process, and sourcing instead of inventing qualifications.
- Page is accurate but generic: add first-hand material, original data,
  or a named practitioner's judgment; restated consensus rarely stands out.
- Trust signals exist but contradict each other: align name, address,
  phone, and claims across page, schema, and profiles before adding more.
- User asks for an E-E-A-T score or checklist score: explain none exists
  in GSC, then deliver the evidence-based review instead.
- AI-drafted text sounds fluent but empty: require a human expert pass,
  real examples, and source checks before publishing.
- Everything looks polished but nothing is provable: downgrade claims to
  what evidence supports and rebuild proof before republishing.
- Expert author exists but never reviews drafts: add a real review step
  with dates, or remove the implied endorsement from the byline.
