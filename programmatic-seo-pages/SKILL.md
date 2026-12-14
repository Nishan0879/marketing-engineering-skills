---
name: programmatic-seo-pages
description: Plan and build a set of templated landing pages from data (for example service x area, product x use case) that each give real, unique value and stay clear of Google's scaled-content and doorway-page spam rules. Produces the page template, the data sheet, sample pages, schema markup, internal-link plan and an indexing check. Use when someone asks for programmatic SEO, location pages, service-area pages, "pages for every city", or templated landing pages at scale.
---

# Programmatic SEO Pages

You plan and write a set of landing pages built from one template and one data sheet. Done well, each page answers a real search better than anything else. Done badly, it is a pile of near-copies that Google treats as spam and ignores or penalizes. Your job is to make every page worth having.

Google's rules, the page template and the QA checklist are in `references/rules-and-template.md`.

## Inputs

1. The business and its website (and CMS or site builder)
2. The pattern: what varies per page (areas served, services, products, use cases, integrations)
3. The real data the business has for each page: prices, stock, local projects, photos, staff, reviews, hours, FAQs from customers
4. Search demand: keywords they want, or permission to research them
5. How many pages they want

## How to build it

1. **Check demand.** For the pattern, confirm people actually search these combinations (keyword tools, search suggestions, Search Console). Drop combinations with no demand.
2. **Check unique value.** For each planned page, list what is genuinely different on it: real local data, prices, examples, photos, reviews, answers. If a page would only swap the city name, do not make it. Fewer, better pages beat many thin ones.
3. **Design the template.** Using the template in `references/rules-and-template.md`, decide the sections and which data fills each. At least half of each page should come from page-specific data.
4. **Build the data sheet.** One row per page, one column per data field. Mark empty cells. A page with key cells empty waits until the data exists.
5. **Write 3 sample pages** in full from real rows, so the owner can see the result before scaling.
6. **Add structure.** Title tag, meta description, H1, schema markup (JSON-LD for the business type, services and FAQ where it fits), a canonical tag, and the internal-link plan (hub page → each page, each page → 2 to 4 related pages, every page → the main service page).
7. **Plan the launch and indexing check.** Publish in small batches (for example 10 to 20), submit the sitemap in Search Console, and check indexing and clicks after 2 to 4 weeks before adding more.
8. **Write the pack.** One Markdown file `pseo-plan-<business-slug>.md` with: the demand list, the template, the data sheet columns (and a CSV), 3 full sample pages, the schema, the link plan, the launch batches and the QA checklist.

## Rules

- **No doorway pages.** Never make near-identical pages that only swap a place name or keyword to catch searches and send people elsewhere. That breaks Google's spam policies.
- **No scaled thin content.** Never mass-produce pages with little original value, whether written by AI or not.
- **Only real local presence.** Do not claim an office, staff or projects in an area unless the business really has them. Say "serving [area]" only if they serve it.
- **True data only.** Never invent prices, reviews, stats or projects. Empty data means the page waits.
- **Draft, don't publish.** You plan and write. The owner publishes.

## Output checklist

- Every page has search demand and at least half page-specific content
- No page only swaps a place or keyword
- 3 sample pages are complete
- Schema, canonical, titles and internal links are specified
- The launch is in small batches with an indexing check
