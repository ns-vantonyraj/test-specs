---
schema_version: 1
id: TC-1740
title: "Validate Data Discrepancy onTop 10 Policies by # Alerts\n widget"
product: Advanced Analytics
feature: NAA P2 Dashboard Application Category Dashboard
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
  - C2457933
  jira: []
---

## Objective

Validate Data Discrepancy onTop 10 Policies by # Alerts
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Policy Name |
| 3 | Click on Explore Data from here option | Measures - Alerts Sum - DLP Rule Count, Alerts Applications, Alerts Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name
- Measures - Alerts Sum - DLP Rule Count, Alerts Applications, Alerts Alerts

## Notes

Migrated from TestRail C2457933. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
