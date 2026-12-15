---
schema_version: 1
id: TC-3363
title: 'Validate Filters on Trend of DLP Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464728
  jira: []
---

## Objective

Validate Filters on Trend of DLP Alerts
widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Alerts Event Date |
| 3 | Alerts Alert Type | Measures - Alerts # Alerts |
| 4 | Alerts Event Date | — |
| 5 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- "Widget data should show :
- Dimensions - Alerts Event Date
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464728. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
