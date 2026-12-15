---
schema_version: 1
id: TC-3527
title: Top 10 DLP Profiles Triggered widget returns data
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
  - C48861914
  jira: []
---

## Objective

Top 10 DLP Profiles Triggered widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events referencing DLP profiles. | Query returns at least 1 row. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for alert_event.event_count and alert_event.dlp_profile, limit 10, sorted desc. | — |

## Expected Results

- Query returns at least 1 row.

## Notes

Migrated from TestRail C48861914. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
