---
schema_version: 1
id: TC-2706
title: Validate Filters on Objects with sensitive data by app and instance  widget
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
  - C2463755
  jira: []
---

## Objective

Validate Filters on Objects with sensitive data by app and instance  widget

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
| 2 | — | Measures -Alerts #Objects |
| 3 | — | Dimensions - Alerts Application ,Alerts Application Instance ID |

## Expected Results

- Widget data should show :
- Measures -Alerts #Objects
- Dimensions - Alerts Application ,Alerts Application Instance ID

## Notes

Migrated from TestRail C2463755. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
