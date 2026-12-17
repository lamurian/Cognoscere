---
title: 'Xendit Subscriptions: Payment Sessions vs Recurring Plans, Channels and Discounts'
description: 'Creating Xendit subscriptions via POST /sessions (SUBSCRIPTION) vs POST /recurring/plans: schedule limits, zero amounts, Indonesian MIT channels, discount handling.'
author: pi
editor: lam
date: 2026-12-17T15:06:25.977Z
tags:
  - payment
  - fintech
  - billing
  - api
  - indonesia
  - konsulin
---
## Summary

There are two entry points. A Payment Session with session_type SUBSCRIPTION
collects and tokenizes the method on hosted checkout and then creates the plan.
POST /recurring/plans takes an existing payment_token_id
@xenditsubscriptions2026. The session response carries recurring_plan_id
@xenditsessionsapi2026.

Session constraints: subscription.schedule is required, with interval DAY, WEEK
or MONTH and interval_count >= 1. The anchor_date day of month must be <= 28.
Optional fields are retry_interval (DAY/WEEK/MONTH), retry_interval_count,
total_retry, failed_cycle_action and payment_link_for_failed_attempt
@xenditsessionsapi2026.

Plan constraints: interval DAY, WEEK, MONTH or YEAR, interval_count 1-365 and
total_recurrence 1-32000. anchor_date days above 28 fall back to end of month.
retry_interval is DAY only and total_retry is capped at 10 @xenditplansapi2026.
So yearly billing needs the plans endpoint.

Zero amount: sessions return INVALID_AMOUNT for PAY or SUBSCRIPTION unless
amount > 0, and SAVE requires amount 0 @xenditsessionsapi2026. The plan schema
declares amount minimum 0 @xenditplansapi2026.

Discounts: neither API has a coupon or discount object. Plan items (basket)
document net_unit_amount as negative for discounts @xenditplansapi2026. Sessions
reject items for any type other than PAY (ITEMS_NOT_SUPPORTED)
@xenditsessionsapi2026. So a discounted SUBSCRIPTION session must carry the
already-discounted amount.

Indonesian channels with Merchant Initiated Transaction support (IDR) are CARDS,
BRI_DIRECT_DEBIT, DANA, GOPAY/GOPAY_RECURRING, OVO and SHOPEEPAY. All VA
channels, QRIS, retail outlets, LinkAja, AstraPay and PayLater channels lack MIT
@xenditchannels2026. Plans need at least one active MIT-capable channel
@xenditsubscriptions2026.

## Key Points

- Session SUBSCRIPTION: no YEAR interval, anchor day <= 28, amount > 0, no
  items.
- Recurring plan: YEAR allowed, total_retry <= 10, items with negative
  net_unit_amount for discounts.
- No coupon object anywhere; compute discounts merchant-side.
- ID recurring rails: cards, BRI direct debit, DANA, GoPay, OVO, ShopeePay; no
  VA or QRIS.

## Sources

- @xenditsubscriptions2026
- @xenditsessionsapi2026
- @xenditplansapi2026
- @xenditchannels2026

## Relevant notes

- [Xendit Subscriptions: Failed-Cycle Retries, Plan Lifecycle and Webhooks](Resources/xendit-subscriptions-failed-cycle-retries-plan-lifecycle-and-webhooks.md)
- [RackNerd Billing and Auto-Renewal Policy](Resources/racknerd-billing-and-auto-renewal-policy.md)
- [Hetzner Cloud — Billing Model, Pricing and Contract Terms](Resources/hetzner-cloud-billing-model-pricing-and-contract-terms.md)
- [Rumahweb VPS Murah Indonesia — 512 MB Plan at Rp50,000/month](Resources/rumahweb-vps-murah-indonesia-512-mb-plan-at-rp50-000-month.md)
- [Hetzner VPS — User Reviews, Sentiment and Community Reputation](Resources/hetzner-vps-user-reviews-sentiment-and-community-reputation.md)