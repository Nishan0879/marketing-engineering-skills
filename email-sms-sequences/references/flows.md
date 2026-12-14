# Flows, timing and deliverability

## Core flows

| Flow | Trigger | Messages | Timing (default) | Stop when | Judge by |
|---|---|---|---|---|---|
| Welcome | Joins list | 3 | Now, day 2, day 5 | First purchase | First-purchase rate in 14 days |
| Abandoned cart | Cart left, email known | 2-3 | 1 h, 24 h, (48 h) | Purchase | Recovered revenue |
| Post-purchase | First order delivered | 2 | Day 1 (how to use), day 10 (next item) | Second order | Repeat rate in 60 days |
| Win-back | No order in 2× usual gap | 2-3 | Day 0, 7, 14 | Purchase or unsubscribe | Reactivated customers |
| Renewal / reminder | Subscription or service due | 2 | 7 days before, 1 day before | Renewed | Renewal rate |
| Churn risk | Drop in use, failed payment, complaint | 1-2 | Same day, day 3 | Resolved | Saved customers |

Start with Welcome + Post-purchase for most shops. Add Abandoned cart for online stores.

## Message shape

- Email: subject (under ~45 characters), preview text, 50-150 words, one button.
- SMS: under 160 characters, business name first, one link, how to stop.
- WhatsApp: use approved templates for messages outside the 24-hour reply window.

## Send timing

Start with the owner's busiest buying hours. Test one other time slot later. Do not send between late night and early morning local time.

## A/B test basics

- One change per test.
- Wait for at least a few hundred recipients per side, or 2 weeks, before calling it.
- Write the result and keep the winner as the new default.

## Deliverability checklist

- [ ] Sending domain has SPF, DKIM and DMARC set up
- [ ] Sending from a real address on the business domain, not a free mailbox
- [ ] Unsubscribe link in every email (one-click where the tool supports it)
- [ ] List cleaned: remove hard bounces, and people with no opens in 6+ months get a last re-permission email, then removal
- [ ] Complaint rate kept very low; stop and review if it climbs
- [ ] Plain text version included
- [ ] Links point to the business's own domain or a trusted shortener
