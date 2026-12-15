---
schema_version: 1
id: TC-3517
title: DLP Policies Triggered widget returns data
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
  - C48861904
  jira: []
---

## Objective

DLP Policies Triggered widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events referencing DLP policies. | Query returns non-empty results and count_of_policy_name > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker with dynamic field count_distinct on alert_event.policy. | — |

## Expected Results

- Query returns non-empty results and count_of_policy_name > 0.

## Notes

Migrated from TestRail C48861904. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
