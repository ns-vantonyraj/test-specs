---
schema_version: 1
id: TC-2475
title: Validate Data Discrepancy on Top Non Enterprise-Ready Apps by Uploads Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462901
  jira: []
---

## Objective

Validate Data Discrepancy on Top Non Enterprise-Ready Apps by Uploads Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application, Category, CCL, Sanctioned (Yes / No) |
| 3 | Click on Explore Data from here option | Measures - Users, Sum - Bytes Uploaded (MB) |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Category, CCL, Sanctioned (Yes / No)
- Measures - Users, Sum - Bytes Uploaded (MB)

## Notes

Migrated from TestRail C2462901. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
