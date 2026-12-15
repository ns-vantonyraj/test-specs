---
schema_version: 1
id: TC-3524
title: Email DLP Alert Count Trend widget returns data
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
  - C48861911
  jira: []
---

## Objective

Email DLP Alert Count Trend widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events across multiple timestamps. | Query returns at least 1 date-bucketed row. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for event_count, event_timestamp_date, distinct_user_count sorted by date desc. | — |

## Expected Results

- Query returns at least 1 date-bucketed row.

## Notes

Migrated from TestRail C48861911. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
