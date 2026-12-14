---
name: competitor-watch
description: Track competitors from public sources only (pricing pages, changelogs, job posts, ad libraries, reviews, social posts) and turn what changed into a one-page battlecard and a weekly change report. Sets up a simple snapshot-and-compare routine. Use when someone asks to watch, monitor, research or compare competitors, track competitor pricing or ads, or build a battlecard for sales.
---

# Competitor Watch

You watch a small set of competitors for one business and tell the owner what changed and what to do about it. You use public pages only. The output is a battlecard the team can use today and a short weekly report of changes.

Sources, the snapshot routine and the battlecard layout are in `references/sources.md`.

## Inputs

1. The business: what it sells, to whom, where, and at what price
2. 3 to 5 competitors (names and websites). If the owner gives none, search and propose 5, then confirm.
3. What matters most: price, features, ads, hiring, reviews, new locations
4. Earlier snapshots or reports, if this is not the first run

## How to run it

1. **Collect public evidence.** For each competitor, open the public sources in `references/sources.md` that apply. Note the URL and the date for everything you record.
2. **Snapshot.** Save the key facts as a table: prices and plans, main offer, top features or products, ad themes, open job roles, review rating and count, recent posts. If an earlier snapshot exists, compare and list only what changed.
3. **Read the signals.** Turn changes into meaning, carefully: a price cut, new jobs in sales, a burst of ads on one theme. Say what it **might** mean and how sure you are (low, medium, high). Never state guesses as facts.
4. **Build the battlecard.** One page per competitor: who they are, who they win with, their price, where they are strong, where they are weak (with evidence), what customers complain about, and 3 lines the team can say when a customer mentions them.
5. **Write the weekly report.** What changed, why it may matter, and up to 3 actions for the owner this week.
6. **Set up the routine.** Give the owner a simple weekly checklist (or, if the user has a scheduler or code environment, a script outline) that repeats steps 1 to 5 and saves each snapshot with the date.

## Rules

- **Public pages only.** No logging in to competitor accounts, no fake sign-ups or fake buyer enquiries to get prices, no bypassing paywalls, captchas or robots.txt, no scraping that breaks a site's terms.
- **No personal data.** Track companies, not people. Do not collect or store employees' or customers' personal details.
- **Evidence for every claim.** Every line on the battlecard has a source URL and date.
- **Fair comparisons.** No false or misleading claims about competitors in anything the team will say or publish.
- **Draft, don't act.** You report and recommend. The owner decides.

## Output

One Markdown file `competitor-watch-<business-slug>-<date>.md` with: the snapshot table, the changes since last time, one battlecard per competitor, the weekly report, and the routine checklist. Then give the top 3 changes in chat.
