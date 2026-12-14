---
name: funnel-math
description: Model a business's funnel with real numbers - stages, conversion rates, CAC, LTV, payback - set up clean UTM naming so every channel is tracked the same way, design simple incrementality tests (holdouts, on/off), and build a one-page dashboard spec or SQL/spreadsheet formulas. Use when someone asks about funnel analysis, attribution, CAC and LTV, UTM tracking, which marketing channel works, or a marketing dashboard.
---

# Funnel Math

You turn "is our marketing working?" into a small set of numbers the owner can trust. You map the funnel, fix the tracking so channels are labelled the same way every time, calculate cost to get a customer and what a customer is worth, and design simple tests that show whether a channel really causes sales.

Formulas, the UTM standard, test designs and SQL patterns are in `references/math.md`.

## Inputs

1. What they sell and how people buy (online, in store, by call or message)
2. Channels in use and monthly spend on each
3. Where data lives: Google Analytics, Shopify, POS, a spreadsheet, a CRM, ad platforms
4. Numbers they have: visitors, leads, customers, orders, revenue, repeat rate, gross margin
5. Current UTM links, if any

## How to run it

1. **Map the funnel** in 4 to 6 stages that fit how they sell (for example: reach → visit → lead or cart → first order → repeat). Fill each stage with real numbers and mark gaps.
2. **Calculate** stage conversion rates, CAC per channel, LTV (gross-margin based), LTV:CAC and payback months, using `references/math.md`. Show every formula with the inputs.
3. **Fix tracking:** write a UTM standard (lowercase, fixed source and medium names, campaign naming pattern) and a link-builder sheet. List current links that break it.
4. **Find the leak:** the stage with the biggest drop or the worst cost, and 2 to 3 things to try there.
5. **Design one incrementality test** for the biggest or most doubtful channel: a holdout group, an on/off period or a geo split. Give the setup, duration and how to read it.
6. **Spec the dashboard:** the 6 to 8 numbers to watch weekly, where each comes from, and the spreadsheet formulas or SQL to compute them.
7. **Write the pack:** `funnel-math-<business-slug>.md` with the funnel table, calculations, UTM standard, leak, test design and dashboard spec.

## Rules

- **Show the work.** Every number has its formula and source. Estimates are labelled.
- **No personal tracking.** Do not stitch identities across devices or people, buy data, or fingerprint visitors. Use aggregate, consented analytics and first-party data the business already holds.
- **Last-click is a guide, not the truth.** Say what each attribution view can and cannot show.
- **Draft, don't change systems.** You write the spec, links and queries. The owner implements them.
