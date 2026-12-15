---
schema_version: 1
id: TC-2898
title: 'Validate Filters on Top 10 Actions by # Alerts  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463947
  jira: []
---

## Objective

Validate Filters on Top 10 Actions by # Alerts  widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures - Alerts #Alerts |
| 3 | — | Dimensions - Alerts  Access Method , Alerts Action ,Alerts Application , Alerts CCL |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions - Alerts  Access Method , Alerts Action ,Alerts Application , Alerts CCL

## Notes

Migrated from TestRail C2463947. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
