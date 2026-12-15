---
schema_version: 1
id: TC-3518
title: DLP Rules Hit widget returns data
product: Advanced Analytics
feature: NAA P1 Dashboard Email DLP Insights
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C48861905
  jira: []
---

## Objective

DLP Rules Hit widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events with non-zero dlp_rule_count values. | Query returns non-empty results and alert_event.sum_dlp_rule_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for alert_event.sum_dlp_rule_count. | — |

## Expected Results

- Query returns non-empty results and alert_event.sum_dlp_rule_count > 0.

## Notes

Migrated from TestRail C48861905. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
