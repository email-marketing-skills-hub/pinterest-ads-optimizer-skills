---
name: pinterest-ads-conversion-measurement
description: "Diagnose Pinterest tag or conversion-event measurement and duplicate reporting using sanitized evidence."
---

# Pinterest Ads Conversion measurement

## Inputs

Request aggregate event counts by day, last known configuration changes, and sanitized Pinterest Events Manager diagnostics. Do not collect endpoint credentials, event payloads containing customer details or user identifiers. Use only user-provided summaries or an already authorized read-only connection. Do not ask for API keys, customer records, or direct account access.

## Workflow

1. Confirm one account or report scope. Compare complete periods and mark missing data separately from zero.
2. Check the checkout or lead event occurs once at completion, and review value, currency and reference identifiers using redacted examples. If browser and server events coexist, investigate whether the same business event is counted twice and confirm the current official deduplication requirements before writing a proposed fix.
3. Separate confirmed observations from hypotheses. Note which missing fact would change the recommendation.

## Deliverable

An event-by-event matrix of expected behavior, evidence, issue, owner and verification step. No live events are sent. This skill recommends or drafts changes only; it does not publish ads, change account settings, or spend money.

## Reference

[Official Pinterest Business Help](https://help.pinterest.com/en/business/article/install-the-pinterest-tag)
