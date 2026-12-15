---
schema_version: 1
id: TC-2713
title: Validate Data Discrepancy on Publicly exposed objects with sensitive data (DLP violations) widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Security Posture Management Dashboard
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
  - C2463762
  jira: []
---

## Objective

Validate Data Discrepancy on Publicly exposed objects with sensitive data (DLP violations) widget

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
| 2 | On the widget click the hamburger button | Measures - Alerts #Objects |
| 3 | Click on Explore Data from here option | Dimensions - Custom Exposure , Alerts Application |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Alerts #Objects
- Dimensions - Custom Exposure , Alerts Application

## Notes

Migrated from TestRail C2463762. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
