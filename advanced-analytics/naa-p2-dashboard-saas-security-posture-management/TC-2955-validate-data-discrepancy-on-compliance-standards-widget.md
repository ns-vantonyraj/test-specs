---
schema_version: 1
id: TC-2955
title: Validate Data Discrepancy on Compliance Standards widget
product: Advanced Analytics
feature: NAA P2 Dashboard SaaS Security Posture Management - Compliance Dashboard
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
  - C2464004
  jira: []
---

## Objective

Validate Data Discrepancy on Compliance Standards widget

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
| 2 | On the widget click the hamburger button | Dimensions - Compliance Standard |
| 3 | Click on Explore Data from here option | Measures - Total Findings |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Compliance Standard
- Measures - Total Findings

## Notes

Migrated from TestRail C2464004. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
