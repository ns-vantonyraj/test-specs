---
schema_version: 1
id: TC-2565
title: "Validate Data Discrepancy on Top 15 Categories by # of Malware Alerts\n widget"
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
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
  - C2463614
  jira: []
---

## Objective

Validate Data Discrepancy on Top 15 Categories by # of Malware Alerts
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Measures - Alerts #Alerts |
| 3 | Click on Explore Data from here option | Dimensions- Alerts Malware Type, Alerts Category |
| 4 | Validate data | Calcuations - Row Totals |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions- Alerts Malware Type, Alerts Category
- Calcuations - Row Totals

## Notes

Migrated from TestRail C2463614. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
