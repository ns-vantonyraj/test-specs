---
schema_version: 1
id: TC-2944
title: 'Validate filters on # of Alerts by Alert Type, Category &amp; Application widget'
product: Advanced Analytics
feature: NAA P2 Dashboard New Visualizations Dashboard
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
  - C2463993
  jira: []
---

## Objective

Validate filters on # of Alerts by Alert Type, Category &amp; Application widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Alert Type, Alerts Category, Alerts Application |
| 3 | Alerts Category | Measures - Alerts #Alerts |
| 4 | Alerts Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Alert Type, Alerts Category, Alerts Application
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2463993. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > New Visualizations Dashboard.
