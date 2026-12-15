---
schema_version: 1
id: TC-2555
title: Validate Data Discrepancy on Trend of Threats &amp; Adoption widget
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
  - C2463604
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Threats &amp; Adoption widget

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
| 2 | On the widget click the hamburger button | Measures - Alerts #Alerts, #Policies , Page Events # Users ,Page Events # Applications |
| 3 | Click on Explore Data from here option | Dimensions- Alerts Event Week |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts, #Policies , Page Events # Users ,Page Events # Applications
- Dimensions- Alerts Event Week

## Notes

Migrated from TestRail C2463604. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
