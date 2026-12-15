---
schema_version: 1
id: TC-2897
title: 'Validate Data Discrepancy on Top 10 Actions by # Alerts widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2463946
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Actions by # Alerts widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Measures - Alerts #Alerts |
| 3 | Click on Explore Data from here option | Dimensions - Alerts  Access Method , Alerts Action ,Alerts Application , Alerts CCL |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions - Alerts  Access Method , Alerts Action ,Alerts Application , Alerts CCL

## Notes

Migrated from TestRail C2463946. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
