# Formulas, UTM standard, tests, SQL

## Formulas

```
stage conversion       = people at next stage ÷ people at this stage
CAC (per channel)      = spend on channel ÷ new customers from channel
blended CAC            = all marketing spend ÷ all new customers
gross profit per order = average order value × gross margin
LTV (simple)           = gross profit per order × orders per customer over a set period (e.g. 12 months)
LTV:CAC                = LTV ÷ CAC        (3:1 is a common healthy target; small shops often aim for faster payback instead)
payback months         = CAC ÷ gross profit per customer per month
```

Use gross margin, not revenue, in LTV. Say which time window LTV covers.

## UTM standard

- All lowercase, no spaces (use hyphens).
- `utm_source` = where: facebook, instagram, google, tiktok, newsletter, whatsapp, qr-card
- `utm_medium` = type: paid-social, paid-search, organic-social, email, sms, referral, print
- `utm_campaign` = yyyy-mm_goal_offer, e.g. 2026-12_sales_winter-sale
- `utm_content` = the ad or link variant, e.g. hook-a, video-2

Keep a sheet: date, URL, source, medium, campaign, content, final link, owner.

## Incrementality tests

| Design | How | Good for |
|---|---|---|
| Holdout | Randomly keep 10-20% of a list or audience from seeing it; compare | Email, SMS, retargeting |
| On/off | Pause a channel for 2-4 weeks, compare with the weeks before and after | Brand search, small channels |
| Geo split | Run in some areas, not similar others; compare | Local ads, print, radio |

Read: lift = (result in test group − result in control) ÷ result in control. Watch for seasonality and other changes during the test.

## SQL patterns (adapt table names)

```sql
-- New customers and revenue by first-order channel, per month
SELECT date_trunc('month', first_order_at) AS month,
       first_utm_source, first_utm_medium,
       COUNT(*) AS new_customers,
       SUM(first_order_value) AS first_revenue
FROM customers
GROUP BY 1,2,3
ORDER BY 1,2,3;

-- Repeat rate within 90 days
SELECT date_trunc('month', first_order_at) AS cohort,
       AVG(CASE WHEN second_order_at <= first_order_at + interval '90 days' THEN 1 ELSE 0 END) AS repeat_90d
FROM customers
GROUP BY 1 ORDER BY 1;
```

Spreadsheet: use COUNTIFS / SUMIFS by month and source for the same numbers.

## Weekly dashboard (6-8 numbers)

Spend · new customers · blended CAC · CAC by top 2 channels · conversion at the leak stage · repeat rate · gross profit · LTV:CAC (monthly)
