---
schema_version: 1
id: TC-3138
title: 'Validate Filters on Top 10 Policies by # of DLP Alerts  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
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
  - C2464188
  jira: []
---

## Objective

Validate Filters on Top 10 Policies by # of DLP Alerts  widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Policy Name |
| 3 | Alerts Alert Type | Measures -  Alerts #Alerts |
| 4 | Alerts Event Date | — |
| 5 | Alerts Category | — |
| 6 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name
- Measures -  Alerts #Alerts

## Notes

Migrated from TestRail C2464188. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
