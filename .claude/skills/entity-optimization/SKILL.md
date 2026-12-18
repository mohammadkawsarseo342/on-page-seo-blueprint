---
name: entity-optimization
description: "Make the people, brands, places, products, and organizations on a page clear, consistent, and disambiguated. Use when the user asks about entities, semantic SEO, entity salience, knowledge panels, sameAs, or why Google confuses their brand with another."
---

## When to use it
- Google or AI answers confuse the brand, person, or product with another.
- A page mentions key things vaguely: "the clinic", "our founder", "it".
- Facts about the same entity differ across page, schema, and profiles.
- The user asks how to strengthen entity signals without stuffing keywords.
- A local or multi-location business has unclear place and service entities.
- A new author, product, or location page needs a clean entity footprint.
- Do not use it to fabricate a knowledge panel or claim one is owed.
- Pair with `schema-markup` when Organization or Person markup is planned.
- Pair with `semantic-content-optimization` for subtopic coverage gaps.

## Inputs needed — do not guess
- `data/page.json` for the page's primary topic, brand, and location facts.
- The exact legal or trading name, spelling, and capitalization used.
- Named people with real roles; never invent credentials or job titles.
- Real addresses, service areas, phone numbers, and opening hours.
- Authoritative profile URLs that genuinely belong to the entity.
- `data/schema-templates/schema-examples.md` for the markup patterns used.
- Competitor or namesake entities actually checked, with date and source;
  unchecked confusion claims are written as "not checked".
- If ownership of a profile cannot be confirmed, ask; do not link it.

## Exact steps
1. Build an entity inventory for the page: people, brands, places,
   products, services, and organizations actually mentioned.
2. For each entity, record the one canonical name and every variant found
   on the page, in schema, and on profiles; flag each inconsistency.
3. Name entities clearly and consistently in visible text at first mention,
   then use natural short forms; do not repeat the full name mechanically.
4. Disambiguate namesakes with real distinguishing facts: city, industry,
   founder, founding context, or product line — only facts that are true.
5. State relationships in plain sentences: who founded what, who works
   where, which product belongs to which brand, which area is served.
6. Cover the subtopics and related entities the topic genuinely includes,
   using related terms naturally; there is no density target to hit.
7. Align every fact across the page, its schema, and external profiles:
   name, address, phone, hours, and descriptions must not contradict.
8. Add sameAs links only to authoritative profiles that are real, current,
   and controlled by or clearly about the entity.
9. Where Organization, LocalBusiness, Person, or Product schema is used,
   keep every property matched to visible page content; see `schema-markup`.
10. Give authors a real byline and author page when expertise is claimed,
    linking the person entity to their other genuine work.
11. Check internal anchor text names the destination entity descriptively
    instead of "click here" or a bare keyword string.
12. Remove entity stuffing: lists of city names, brand variants, or product
    names inserted only for search engines get cut.
13. Note which entities the page should be known for and which are merely
    mentioned, so future pages reinforce the right associations.

- Check the about page and contact page carry the same canonical name,
  address, and phone as the homepage and any LocalBusiness schema.
- Confirm product names match packaging, store listings, and support docs;
  a name that differs by channel splits the entity signal.
- Give each distinct service its own clear naming instead of overlapping
  labels that make two services look like one, or one look like two.
- Where a person is the brand, state the relationship explicitly on both
  the person page and the organization page, in visible text.
- Review image file names and alt text for entity names used honestly,
  not as another place to repeat keywords.
- List entities mentioned only in passing and decide whether each needs
  a link, a definition, or removal to keep the page focused.

## Output
- An entity inventory table: entity, type, canonical name, variants found.
- An inconsistency list with the exact locations that disagree.
- Rewritten first-mention and relationship sentences, ready to paste.
- A sameAs candidate list, each marked verified, unverified, or rejected.
- Schema property corrections, handed to `schema-markup` for validation.
- Open questions for any fact the user has not confirmed.
- A short note on what entity work cannot do: it clarifies, it does not
  guarantee a knowledge panel, citation, or ranking change.

- A consistency checklist the user can reuse when opening a new location,
  launching a product, or adding an author.
- The exact pages and profiles that still disagree, ordered by how
  visible each contradiction is to customers.

## Quality bar
- One canonical name per entity, used consistently everywhere checked.
- Every distinguishing fact is true and sourced from the user or the page.
- No invented credentials, awards, founding dates, or profile links.
- Visible text carries the clarity; schema only mirrors what is visible.
- Related entities appear because the topic includes them, not for volume.
- A reader who knows nothing can tell who, what, and where within a minute.
- Sample entities in examples are labeled as sample data.

## Failure fixes
- Brand still confused with a namesake: strengthen distinguishing facts on
  the homepage and about page, align profiles, and check sameAs accuracy.
- AI answers describe the entity wrongly: fix the source facts on the
  site and profiles first; there is no separate AI-only entity file for
  Google and no special schema that forces a correction.
- Schema rejected or ignored: confirm the type is still supported, the
  properties match visible text, and validate with the Rich Results Test.
- Multiple locations blur together: give each location its own page with
  its own name, address, hours, and internal links; do not merge facts.
- Author entity looks thin: add a real bio, real credentials, and links
  to genuine work; never pad with invented qualifications.
- Entity list reads like stuffing: rewrite as sentences a customer would
  value, or delete the mentions that serve no reader.
- Profiles cannot be updated because access is lost: document the stale
  facts, fix what the site controls, and flag recovery as a user task.
- Two authors share one byline name: add distinguishing real details such
  as role or location, and separate author pages for each person.
