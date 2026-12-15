---
schema_version: 1
id: TC-2841
title: Validate Data Discrepancy on Top 20 Malicious URLs Blocked widget
product: Advanced Analytics
feature: NAA P2 Dashboard Security Operations Dashboard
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
  - C2463890
  jira: []
---

## Objective

Validate Data Discrepancy on Top 20 Malicious URLs Blocked widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts URL |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts URL
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2463890. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
