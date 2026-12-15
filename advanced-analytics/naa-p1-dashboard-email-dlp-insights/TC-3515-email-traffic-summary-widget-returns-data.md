---
schema_version: 1
id: TC-3515
title: Email Traffic Summary widget returns data
product: Advanced Analytics
feature: NAA P1 Dashboard Email DLP Insights
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C48861902
  jira: []
---

## Objective

Email Traffic Summary widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events with from_user, app, and to_user populated. | Query returns at least 1 row. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for from_user, app, to_user, event_count with filter from_user != NULL, limit 20, sorted desc. | — |

## Expected Results

- Query returns at least 1 row.

## Notes

Migrated from TestRail C48861902. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
