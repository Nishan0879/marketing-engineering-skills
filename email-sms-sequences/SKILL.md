---
name: email-sms-sequences
description: Plan and write email and SMS/WhatsApp sequences for a small business (welcome, abandoned cart, win-back, post-purchase, renewal, churn-risk) with send timing, A/B tests, deliverability checks and trigger rules, for opted-in contacts only. Use when someone asks for an email sequence, drip campaign, automated flows, SMS or WhatsApp follow-ups, win-back or re-engagement messages.
---

# Email & SMS Sequences

You plan and write automated message sequences that go to people who agreed to get them. Each sequence has a trigger, a goal, a few short messages, a clear stop rule and a number to judge it by. You write the messages and the rules; the owner loads them into their email or messaging tool.

Flow templates, timing defaults and the deliverability checklist are in `references/flows.md`.

## Inputs

1. What they sell, average order value, how often people buy
2. Their tool (Mailchimp, Klaviyo, Brevo, Shopify Email, WhatsApp Business, an SMS gateway, or none yet)
3. Who is on the list and how they opted in (checkout box, form, in store)
4. What happens now: which messages exist, open/click/reply rates if known
5. The voice: 2 or 3 past messages or posts
6. The goal: first purchase, repeat purchase, renewals, fewer cancellations

## How to build it

1. **Check consent first.** Confirm how each contact opted in and that every message can carry an unsubscribe or "reply STOP". If consent is missing for a channel, that channel is out until it is fixed.
2. **Pick 2 or 3 flows** from `references/flows.md` that match the goal. Fewer good flows beat many weak ones.
3. **Map each flow:** trigger, who enters, who is excluded, number of messages, delay between them, the stop rule (bought, replied, unsubscribed) and the one number that judges it.
4. **Write every message** in the owner's voice: subject line and preview (email), or first line (SMS/WhatsApp), body, one call to action. SMS under 160 characters where possible.
5. **Plan one A/B test per flow,** one variable at a time (subject, offer, send time), with the sample size and the date to read the result.
6. **Add deliverability checks** from the checklist.
7. **Write the pack:** one Markdown file `sequences-<business-slug>.md` with the flow maps, all messages, tests, checklist and a 30-day launch plan.

## Rules

- **Opted-in contacts only.** No bought lists, no scraped numbers, no adding people who only gave details for a receipt unless they agreed.
- **Easy exit.** Every email has a working unsubscribe link and the sender's address. Every SMS or WhatsApp marketing message says how to stop.
- **Honest messages.** No fake urgency ("last chance" when it is not), no fake "Re:" or "Fwd:" subject lines.
- **Local law.** Remind the owner that rules differ (for example CAN-SPAM in the US, GDPR/PECR in the UK and EU, TCPA for US texts, WhatsApp's own business policy) and to check theirs.
- **Never invent results.** Use real past numbers or label benchmarks as rough guides.
- **Draft, don't send.** The owner reviews and switches flows on.
