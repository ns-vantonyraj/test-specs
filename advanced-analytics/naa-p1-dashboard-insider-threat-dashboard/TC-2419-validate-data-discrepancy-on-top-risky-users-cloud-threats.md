---
schema_version: 1
id: TC-2419
title: Validate Data Discrepancy on Top Risky Users - Cloud Threats widget
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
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
  - C2462845
  jira: []
---

## Objective

Validate Data Discrepancy on Top Risky Users - Cloud Threats widget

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
| 2 | On the widget click the hamburger button | Dimensions - Page Event Users |
| 3 | Click on Explore Data from here option | Measures - Alerts, Totals, Risky User, Total Count |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Event Users
- Measures - Alerts, Totals, Risky User, Total Count

## Notes

Migrated from TestRail C2462845. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
