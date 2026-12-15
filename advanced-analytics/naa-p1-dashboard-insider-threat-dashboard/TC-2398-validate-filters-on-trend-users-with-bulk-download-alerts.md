---
schema_version: 1
id: TC-2398
title: 'Validate Filters on Trend # Users with Bulk Download Alerts Widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462824
  jira: []
---

## Objective

Validate Filters on Trend # Users with Bulk Download Alerts Widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Event Date |
| 3 | Álerts Event Date Required | Measures - Users |
| 4 | Álerts Alert Name | — |
| 5 | Álerts Application Instance ID | — |
| 6 | Álerts User Group | — |
| 7 | Álerts User | — |

## Expected Results

- Widget data should show :
- Dimensions - Event Date
- Measures - Users

## Notes

Migrated from TestRail C2462824. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
