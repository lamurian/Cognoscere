---
title: 'Konsulin Federation Listings: endpoint_url and Direct Channel (commodity) vs Webhook'
description: What the Konsulin gateway listing contract says about endpoint_url, the commodity direct channel versus webhook invocation, and the authentication gap on direct calls @unknown2026f.
author: pi
editor: lam
date: 2026-12-25T06:52:46.075Z
tags:
  - konsulin
  - federation
  - gateway
  - api
  - n8n
  - security
  - authentication
---
## Summary

POST /v1/listings requires endpoint_url on every listing, for both invocation
kinds. The contract defines it as the absolute https URL (path and query
allowed, no user info, no fragment, at most 2048 chars, printable ASCII) where
buyers communicate with the provider after authorization. The n8n package
validates exactly that and sends it with the creation body @unknown2026f.

Invocation selects the delivery channel. commodity (default) is a direct channel
only: the buyer talks to endpoint_url, not through gateway webhooks, and no mode
is sent. webhook is invoked through the gateway's webhooks, requires a signed
mode claim (sync or async) bound to the delivery, and is answered by Send Result
within the 13 second sync deadline or posted back asynchronously @unknown2026f.

How a direct commodity call to endpoint_url is authenticated is not specified in
the contract text available in this repo. Nothing described there prevents a
party from calling the URL directly; authorization is left to the provider's
endpoint. With metering: gateway a paid purchase grants lifetime access at the
gateway, while metering: provider explicitly leaves quota and expiry to the
provider's endpoint. The published contract does not name a token, header or
signature for those direct calls, and Konsulin Trigger verifies only
gateway-signed ks-delivery+jwt and ks-event+jwt tokens, so a bare direct call
gets 401 and the trigger is not a commodity endpoint_url @unknown2026f.

## Key Points

- endpoint_url is required for all listings, including webhook ones; it is a
  validated https URL with no user info or fragment, max 2048 chars
  @unknown2026f
- invocation: commodity is the default and means direct channel only;
  invocation: webhook routes invocations through the gateway and needs mode sync
  or async @unknown2026f
- webhook deliveries are authenticated by the gateway: ks-delivery+jwt
  signature, kid from the gateway JWKS, claims, body hash, sealed JWE envelope,
  replay dedupe, then local service/sender allowlist and rate limit
  @unknown2026f
- commodity direct calls have no such gateway-signed delivery token in the
  documented contract; the provider owns authorization, quota and expiry at
  endpoint_url, especially with metering: provider @unknown2026f
- Konsulin Trigger refuses any request without a gateway-signed token (401), so
  it cannot directly serve as endpoint_url for a commodity listing @unknown2026f
- Gap: the contract does not specify how a buyer proves entitlement when calling
  endpoint_url; treat direct calls as unauthenticated unless the provider adds
  its own authorization @unknown2026f

## Sources

- @unknown2026f

## Relevant notes

- [Xendit Subscriptions: Payment Sessions vs Recurring Plans, Channels and Discounts](Resources/xendit-subscriptions-payment-sessions-vs-recurring-plans-channels-and-discounts.md)
- [Patient Data Sovereignty in EHR Architectures](Resources/patient-data-sovereignty-in-ehr-architectures.md)
- [Xendit Subscriptions: Failed-Cycle Retries, Plan Lifecycle and Webhooks](Resources/xendit-subscriptions-failed-cycle-retries-plan-lifecycle-and-webhooks.md)
- [Security Model Comparison for EHR Systems](Resources/security-model-comparison-for-ehr-systems.md)
- [Executive Summary: Leveraging Meshtastic and LoRa for Federated FHIR-Based EHR](Resources/executive-summary-leveraging-meshtastic-and-lora-for-federated-fhir-based-ehr.md)