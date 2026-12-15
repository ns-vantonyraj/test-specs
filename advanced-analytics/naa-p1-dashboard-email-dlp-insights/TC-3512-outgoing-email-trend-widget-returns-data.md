---
schema_version: 1
id: TC-3512
title: Outgoing Email Trend widget returns data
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
  - C48861899
  jira: []
---

## Objective

Outgoing Email Trend widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events spread across multiple timestamps. | Query returns at least 1 date-bucketed row. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app_event.event_count and app_event.event_timestamp_date sorted by event_count desc. | — |

## Expected Results

- Query returns at least 1 date-bucketed row.

## Notes

Migrated from TestRail C48861899. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
