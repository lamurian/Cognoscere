---
title: 'Xendit Test Mode: Simulating Subscription Cycles and Card Failures'
description: 'How to drive Xendit subscriptions in test mode without waiting: simulate cycle payment, force attempt, and amount-based card failure codes.'
author: pi
editor: lam
date: 2026-12-17T15:31:41.560Z
tags:
  - xendit
  - payments
  - subscriptions
  - testing
---
## Summary

Xendit test mode exposes POST /recurring/plans/{plan_id}/cycles/{id}/simulate
(test mode only, body {amount}, api-version 2026-01-01). Only cycles in
SCHEDULED status can be simulated; otherwise 403 INELIGIBLE_CYCLE_REQUEST
@xenditsimulatecycle2026.

POST /recurring/plans/{plan_id}/cycles/{id}/force_attempt manually forces a
payment attempt on a cycle before its scheduled date; it is recorded as attempt
type FORCED @xenditforceattempt2026.

Card failures can be simulated by charge amount: 10051 EXPIRED_CARD, 10053
DECLINED_BY_PROCESSOR, 10054 INSUFFICIENT_BALANCE, 10059 DECLINED_BY_ISSUER, and
others; applicable to all countries except Vietnam @xendittestcards2026.

Test cards include 4000000000001000 (VISA, 3DS frictionless) and
5200000000001005 (Mastercard, 3DS frictionless); any CVV and a future expiry
@xendittestcards2026. The first subscription checkout still needs the hosted
page; later cycles can be driven by API.

## Key Points

- Simulate cycle payment works only on SCHEDULED cycles in test mode.
- Force attempt triggers a cycle charge before its schedule.
- Pricing a test plan at 10054 IDR yields INSUFFICIENT_BALANCE failures for
  retry/grace drills.
- Frictionless 3DS test cards avoid OTP during drills.

## Sources

- @xenditsimulatecycle2026
- @xenditforceattempt2026
- @xendittestcards2026

## Relevant notes

- [Xendit Subscriptions: Payment Sessions vs Recurring Plans, Channels and Discounts](Resources/xendit-subscriptions-payment-sessions-vs-recurring-plans-channels-and-discounts.md)
- [Xendit Subscriptions: Failed-Cycle Retries, Plan Lifecycle and Webhooks](Resources/xendit-subscriptions-failed-cycle-retries-plan-lifecycle-and-webhooks.md)
- [RackNerd Billing and Auto-Renewal Policy](Resources/racknerd-billing-and-auto-renewal-policy.md)
- [Paseo Workflow: PR Revision Cycle with Agents](Resources/paseo-workflow-pr-revision-cycle-with-agents.md)
- [Cob Durability and Moisture Vulnerability](Resources/cob-durability-and-moisture-vulnerability.md)