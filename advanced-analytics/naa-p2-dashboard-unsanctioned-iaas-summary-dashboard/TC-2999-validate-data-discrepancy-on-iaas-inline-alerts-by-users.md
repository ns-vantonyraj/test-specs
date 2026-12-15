---
schema_version: 1
id: TC-2999
title: "Validate Data Discrepancy on IaaS Inline Alerts by Users, Applications, Alert Names and # Alerts\
  \ \nwidget"
product: Advanced Analytics
feature: NAA P2 Dashboard Unsanctioned IaaS Summary dashboard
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
  - C2464048
  jira: []
---

## Objective

Validate Data Discrepancy on IaaS Inline Alerts by Users, Applications, Alert Names and # Alerts 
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
| 1 | Verify the visual data on the widget | "Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Alerts Events Date, Alerts User, Alerts Applications, Alerts Alert Type, Alerts Alert Name, Alerts Object Name, Alerts Access Method |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- "Widget data should show :
- Dimensions - Alerts Events Date, Alerts User, Alerts Applications, Alerts Alert Type, Alerts Alert Name, Alerts Object Name, Alerts Access Method
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464048. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Unsanctioned IaaS Summary dashboard.
