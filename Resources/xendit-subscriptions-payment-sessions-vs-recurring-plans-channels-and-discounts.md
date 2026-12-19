---
title: 'Xendit Subscriptions: Payment Sessions vs Recurring Plans, Channels and Discounts'
description: 'Creating Xendit subscriptions via POST /sessions (SUBSCRIPTION) vs POST /recurring/plans: schedule limits, checkout flow timing, zero amounts, Indonesian MIT channels, discount handling.'
author: pi
editor: lam
date: 2026-12-19T14:21:42.585Z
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

Session checkout timing: the SUBSCRIPTION session only authenticates and links
the payment method; no money is captured at checkout. Successful checkout yields
payment_token.activation, payment_session.completed, recurring.plan.activated
and recurring.cycle.created. recurring.cycle.succeeded fires only when the
scheduler processes a cycle at anchor_date (plus payment.succeeded). Immediate
capture (payment.capture + recurring.cycle.succeeded right after plan creation)
happens only when immediate_payment: true is set on the plan, and the session
subscription object has no immediate_payment field @xenditsubscriptions2026
@xenditplansapi2026 @xenditsessionsapi2026.

## Key Points

- Session SUBSCRIPTION: no YEAR interval, anchor day <= 28, amount > 0, no
  items.
- SUBSCRIPTION session checkout links the payment method only; the first charge
  is the first cycle at anchor_date.
- anchor_date must be >= the session expires_at; Xendit rejects an earlier
  anchor.
- First cycle.succeeded therefore lands at anchor_date, not at checkout; anchor
  day > 28 rolls forward to the 1st of next month.
- Recurring plan: YEAR allowed, total_retry <= 10, items with negative
  net_unit_amount for discounts.
- No coupon object anywhere; compute discounts merchant-side.
- ID recurring rails: cards, BRI direct debit, DANA, GoPay, OVO, ShopeePay; no
  VA or QRIS.

## Sources

- @xenditsubscriptions2026
- @xenditsessionsapi2026
- @xenditplansapi2026

## Relevant notes

- [Xendit Subscriptions: Failed-Cycle Retries, Plan Lifecycle and Webhooks](Resources/xendit-subscriptions-failed-cycle-retries-plan-lifecycle-and-webhooks.md)
- [Xendit Test Mode: Simulating Subscription Cycles and Card Failures](Resources/xendit-test-mode-simulating-subscription-cycles-and-card-failures.md)
- [RackNerd Billing and Auto-Renewal Policy](Resources/racknerd-billing-and-auto-renewal-policy.md)
- [Hetzner Cloud — Billing Model, Pricing and Contract Terms](Resources/hetzner-cloud-billing-model-pricing-and-contract-terms.md)
- [Rumahweb VPS Murah Indonesia — 512 MB Plan at Rp50,000/month](Resources/rumahweb-vps-murah-indonesia-512-mb-plan-at-rp50-000-month.md)