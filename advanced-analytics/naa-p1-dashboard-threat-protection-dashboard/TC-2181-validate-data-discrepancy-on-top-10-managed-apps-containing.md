---
schema_version: 1
id: TC-2181
title: 'Validate Data Discrepancy on Top 10 Managed Apps Containing Malware

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462597
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Managed Apps Containing Malware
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
| 2 | On the widget click the hamburger button | Dimensions: Alerts Application |
| 3 | Click on Explore Data from here option | Measures : Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Application
- Measures : Alerts #Alerts

## Notes

Migrated from TestRail C2462597. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
