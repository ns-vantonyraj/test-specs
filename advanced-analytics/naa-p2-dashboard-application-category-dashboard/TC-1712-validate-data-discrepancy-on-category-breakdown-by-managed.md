---
schema_version: 1
id: TC-1712
title: Validate Data Discrepancy on Category Breakdown by Managed vs. Unmanage widget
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
  - C2457905
  jira: []
---

## Objective

Validate Data Discrepancy on Category Breakdown by Managed vs. Unmanage widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events category |
| 3 | Click on Explore Data from here option | Measures - Managed Apps, Unmanaged Apps, Application Events Applications |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events category
- Measures - Managed Apps, Unmanaged Apps, Application Events Applications

## Notes

Migrated from TestRail C2457905. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
