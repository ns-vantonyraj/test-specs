---
schema_version: 1
id: TC-2716
title: Validate Filters on Top types of sensitive data by region  widget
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
  - C2463765
  jira: []
---

## Objective

Validate Filters on Top types of sensitive data by region  widget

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
| 2 | — | Measures - Alerts #Objects |
| 3 | — | Dimensions - Alerts Destination Country, Alerts Policy Name |

## Expected Results

- Widget data should show :
- Measures - Alerts #Objects
- Dimensions - Alerts Destination Country, Alerts Policy Name

## Notes

Migrated from TestRail C2463765. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
