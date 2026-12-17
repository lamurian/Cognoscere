---
title: 'Xendit Subscriptions: Failed-Cycle Retries, Plan Lifecycle and Webhooks'
description: 'Xendit Recurring Plans: retry config as de facto grace period, RESUME vs STOP, statuses, webhook events, deactivate/PATCH, api-version, delivery semantics.'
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

Xendit has no field named grace period. The de facto grace window is the retry
schedule on the plan: retry_interval (create schema enum DAY or null),
retry_interval_count (1-365) and total_retry (1-10), plus
failed_attempt_notifications (attempt numbers 1-10) @xenditplansapi2026. Each
attempt walks up to 5 ranked payment tokens in order before the next retry
@xenditrecovery2025.

failed_cycle_action (default RESUME): RESUME keeps the plan running after a
cycle fails; STOP inactivates the plan @xenditplansapi2026.
recurring.plan.inactivated fires on merchant deactivation or on failed cycles
under STOP @xenditplansapi2026. A failed immediate_payment also inactivates the
plan @xenditplansapi2026.

payment_link_for_failed_attempt (default false) sends the payer a one-time
Payment Link per failed attempt; paying it stops retries for that cycle, and the
method used is not saved to the plan @xenditrecovery2025.

Plan status: ACTIVE, INACTIVE, PENDING, REQUIRES_ACTION @xenditplansapi2026.
INACTIVE is terminal: inactive plans cannot be reactivated
@xenditsubscriptions2026. Cycle status: SCHEDULED, PENDING, RETRYING, FAILED,
SUCCEEDED, CANCELLED; attempt types INITIAL, RETRY, FORCED, PAYMENT_LINK, with
next_retry_timestamp @xenditsubscriptionwebhook2026.

Webhooks: recurring.plan.activated and recurring.plan.inactivated;
recurring.cycle.created, retrying (retry scheduled), succeeded, failed (all
retries exhausted) and force_attempt_failed @xenditsubscriptionwebhook2026. Plan
activation also sends a separate cycle.created for the first cycle
@xenditplansapi2026.

Management: POST /recurring/plans/{id}/deactivate stops all later cycles and
marks the plan inactive @xenditdeactivateplan2026. PATCH /recurring/plans/{id}
can change amount, items, payment_tokens (non-empty), schedule, notification
settings, payment_link_for_failed_attempt and metadata. It cannot change
failed_cycle_action @xenditupdateplan2026. Create, deactivate and PATCH declare
an api-version header with enum 2026-01-01. The spec does not mark it required
@xenditplansapi2026 @xenditdeactivateplan2026.

Delivery: verify the x-callback-token header and expect duplicates. Do not
assume order; for example, cycle.succeeded can arrive before plan.activated
@xenditwebhooks2025. Undelivered webhooks are retried up to 6 times with backoff
over 24h (15m, 1h, 3h, 6h, 12h, 24h) @xenditwebhookbehavior2025.

## Key Points

- No grace_period field; grace = retry_interval x retry_interval_count x
  total_retry (max 10).
- RESUME (default): failed cycle ends FAILED, plan stays ACTIVE. STOP: plan goes
  INACTIVE.
- INACTIVE is terminal; re-subscribe means a new plan.
- Overview prose writes recurring_plan.activated; the webhook spec uses
  recurring.plan.activated.
- Make the webhook handler idempotent and order-independent; verify
  x-callback-token.

## Sources

- @xenditplansapi2026
- @xenditrecovery2025
- @xenditsubscriptions2026
- @xenditsubscriptionwebhook2026
- @xenditdeactivateplan2026
- @xenditupdateplan2026
- @xenditwebhooks2025
- @xenditwebhookbehavior2025

## Relevant notes

- [RackNerd Billing and Auto-Renewal Policy](Resources/racknerd-billing-and-auto-renewal-policy.md)
- [Konsulin FHIR Count-Query Budget: Blaze Indexing and Client Rate Limit](Resources/konsulin-fhir-count-query-budget-blaze-indexing-and-client-rate-limit.md)
- [Hetzner Cloud — Billing Model, Pricing and Contract Terms](Resources/hetzner-cloud-billing-model-pricing-and-contract-terms.md)
- [SciSpace (Typeset): Mechanism, Model Provenance, and Free Tier](Resources/scispace-typeset-mechanism-model-provenance-and-free-tier.md)
- [Paseo Subagent Management Architecture](Resources/paseo-subagent-management-architecture.md)