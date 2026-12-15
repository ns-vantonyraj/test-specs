---
schema_version: 1
id: TC-2708
title: Validate Filters on Objects with sensitive data by region  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Security Posture Management Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2463757
  jira: []
---

## Objective

Validate Filters on Objects with sensitive data by region  widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures -Alerts #Alerts , Alerts #Objects |
| 3 | — | Dimensions - Alerts Destination Location , Alerts Destination Country |

## Expected Results

- Widget data should show :
- Measures -Alerts #Alerts , Alerts #Objects
- Dimensions - Alerts Destination Location , Alerts Destination Country

## Notes

Migrated from TestRail C2463757. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
