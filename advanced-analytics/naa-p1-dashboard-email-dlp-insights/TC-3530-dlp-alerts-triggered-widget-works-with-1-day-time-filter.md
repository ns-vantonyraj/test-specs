---
schema_version: 1
id: TC-3530
title: DLP Alerts Triggered widget works with 1-day time filter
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
  - C48861917
  jira: []
---

## Objective

DLP Alerts Triggered widget works with 1-day time filter

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send DLP alert events with recent timestamps. | Query returns non-empty results and alert_event.event_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for alert_event.event_count with event_timestamp_date=1 day. | — |

## Expected Results

- Query returns non-empty results and alert_event.event_count > 0.

## Notes

Migrated from TestRail C48861917. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
