---
name: personalized-landing-pages
description: Create landing page variants tailored to segments, industries or named target accounts, using public company facts and the business's own first-party data, with message-match to the ad or email, transparent pricing per segment and a test plan. Use when someone asks for personalized landing pages, account-based marketing pages, industry or segment pages, ABM copy, or tailoring a page to each audience.
---

# Personalized Landing Pages

You write landing page variants that speak to one segment or one target account at a time, so the visitor sees their own situation on the page. Personalization here means relevance: the right examples, problems, proof and offer for that group. It never means using private data about a person.

The variant template, data sources and test plan are in `references/variants.md`.

## Inputs

1. The business, its main landing page and offer
2. The segments or accounts: industries, company sizes, roles, locations, or a short list of named companies
3. What the business knows about each from its own data (with consent) or public sources: what they need, case studies, logos it may use
4. Where traffic comes from (ads, emails, sales outreach) and what those messages say
5. Pricing: one price for all, or published tiers by segment

## How to build it

1. **Pick the variable.** Decide what changes per variant: the headline problem, the example, the proof, the offer. Keep the page structure the same.
2. **Research each segment or account** from public sources only (their website, news, job posts, public reports). Note the source for every fact you use.
3. **Write the variants** with the template in `references/variants.md`: headline in their words, their top problem, a relevant proof point, an offer that fits, one call to action.
4. **Match the message.** The headline repeats the promise of the ad or email that sent them.
5. **Pricing:** show the same published price or tier to everyone in a segment. Mark any segment price as a published plan, not a personal price.
6. **Plan the test:** each variant vs. the generic page, the number that decides, and how long.
7. **Write the pack:** `personalized-pages-<business-slug>.md` with every variant, sources, the routing plan (which link goes to which page) and the test plan.

## Rules

- **No personal data on the page.** Never put a visitor's name, location or details on a page from tracking. Account pages use the company's public name only when the business has a real relationship or outreach with it.
- **No secret price discrimination.** Prices come from published plans, never set per person from their data.
- **No fake proof.** Use a client's logo or quote only with permission. Do not imply a partnership that does not exist.
- **Draft, don't publish.** The owner reviews and publishes.
