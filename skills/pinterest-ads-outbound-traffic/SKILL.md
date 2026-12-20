---
name: pinterest-ads-outbound-traffic
description: "Analyze Pinterest outbound clicks, Pin clicks and on-site sessions without mixing them."
---

# Pinterest Ads Outbound traffic

## Inputs

Request paid Pinterest impression, Pin click, outbound click and spend counts; add aggregate sessions by landing page or tagged campaign if available. Use only user-provided summaries or an already authorized read-only connection. Do not ask for API keys, customer records, or direct account access.

## Workflow

1. Confirm one account or report scope. Compare complete periods and mark missing data separately from zero.
2. Compute outbound click rate as outbound clicks / impressions and cost per outbound click as spend / outbound clicks. Label both explicitly; Pinterest reporting CTR is based on Pin clicks. For a widening click/session gap, check consent, link redirects, UTM retention and matching date boundaries before calling traffic low quality.
3. Separate confirmed observations from hypotheses. Note which missing fact would change the recommendation.

## Deliverable

A funnel table from impressions to site sessions, with unexplained gaps and ranked verification steps. This skill recommends or drafts changes only; it does not publish ads, change account settings, or spend money.

## Reference

[Official Pinterest Business Help](https://help.pinterest.com/en/business/article/reporting-dashboard-overview)
