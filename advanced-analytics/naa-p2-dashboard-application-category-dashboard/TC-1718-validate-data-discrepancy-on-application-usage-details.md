---
schema_version: 1
id: TC-1718
title: Validate Data Discrepancy on Application Usage Details widget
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
  - C2457911
  jira: []
---

## Objective

Validate Data Discrepancy on Application Usage Details widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events category, Application Events Applications, Application Events CCL, Application Events Sanctioned(Yes/No) |
| 3 | Click on Explore Data from here option | Measures - Application Events #Events, Application Events #User, Application Events #Sessions, Application Events #FileSize |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events category, Application Events Applications, Application Events CCL, Application Events Sanctioned(Yes/No)
- Measures - Application Events #Events, Application Events #User, Application Events #Sessions, Application Events #FileSize

## Notes

Migrated from TestRail C2457911. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
