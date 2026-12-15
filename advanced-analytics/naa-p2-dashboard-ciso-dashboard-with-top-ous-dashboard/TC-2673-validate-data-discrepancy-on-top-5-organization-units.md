---
schema_version: 1
id: TC-2673
title: 'Validate Data Discrepancy on Top 5 Organization Units by # of Malicious Site Alerts  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463722
  jira: []
---

## Objective

Validate Data Discrepancy on Top 5 Organization Units by # of Malicious Site Alerts  widget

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
| 3 | Click on Explore Data from here option | Dimensions - Alerts Malsite Category,Alerts Organization Unit |
| 4 | Validate data | Calculations - Row Totals |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions - Alerts Malsite Category,Alerts Organization Unit
- Calculations - Row Totals

## Notes

Migrated from TestRail C2463722. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
