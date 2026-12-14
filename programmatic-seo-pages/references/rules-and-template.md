# Rules, template and QA

## Google's rules that matter here

From Google Search's spam policies (developers.google.com/search/docs/essentials/spam-policies):

- **Doorway abuse:** sites or pages made to rank for similar searches that lead users to pages that are not as useful, for example many pages that each target one city but say the same thing.
- **Scaled content abuse:** making many pages mostly to manipulate rankings rather than help people, however they are made (AI, templates, scraping or people).
- **Site reputation abuse and thin affiliate pages** follow the same idea: little original value.

The test for every page: would a person searching this exact phrase be glad they landed here, and would they find something here they cannot find on the other pages of the site?

## Page template

```
<title>[Service] in [Area] | [Business name]</title>             (about 50-60 characters)
<meta name="description">[What, where, one proof point]</meta>  (about 150-160 characters)
<link rel="canonical" href="[this page's URL]">

H1: [Service] in [Area]

1. Answer first (2-3 sentences): what you offer here, price or price range from data, how to book.
2. Local proof (page-specific): real projects, photos, reviews or customers from this area.
3. Details that change by page: prices, times, stock, travel fee, area-specific rules or needs.
4. FAQ from real customer questions for this area or service (3-5).
5. Related pages: 2-4 links to nearby areas or related services.
6. Call to action: call, book, WhatsApp, visit.
```

Shared text (about the business, guarantees) is fine, but keep it short and below the page-specific parts.

## Data sheet columns (example: service × area)

| slug | service | area | price_from | travel_fee | projects_in_area | photo_urls | review_quote | review_source | faq_1_q | faq_1_a | nearby_pages | ready (y/n) |

A row is ready only when the page-specific columns are filled with real data.

## Schema (JSON-LD) to adapt

- `LocalBusiness` (or a more specific type such as `Plumber`, `Store`) with name, address, phone, areaServed, url
- `Service` with serviceType, provider, areaServed, offers (price only if real)
- `FAQPage` only when the FAQ is visible on the page
- Never mark up reviews you made up or reviews from the business itself

## Internal links

- One hub page per service listing all its area pages
- Each area page links back to the hub and to 2-4 nearby areas or related services
- The main menu links to the hubs, not to every page

## QA checklist (per page)

- [ ] Has search demand
- [ ] At least half the content is specific to this page
- [ ] No invented data
- [ ] Title, description, H1 unique
- [ ] Canonical points to itself
- [ ] Schema valid (test with Google's Rich Results Test)
- [ ] Loads fast on a phone; images have alt text
- [ ] Clear call to action

## Launch and indexing check

1. Publish batch 1 (10-20 of the strongest pages).
2. Add them to the sitemap and submit it in Search Console.
3. After 2-4 weeks, check Search Console: indexed or not, impressions, clicks.
4. If many pages are "Crawled - currently not indexed", the pages lack value. Improve them before adding more.
5. Add the next batch only when the first one performs.
