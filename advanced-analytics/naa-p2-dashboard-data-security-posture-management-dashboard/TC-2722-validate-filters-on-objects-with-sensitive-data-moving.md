---
schema_version: 1
id: TC-2722
title: Validate Filters on Objects with sensitive data moving to unmanaged apps  widget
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
  - C2463771
  jira: []
---

## Objective

Validate Filters on Objects with sensitive data moving to unmanaged apps  widget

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
| 2 | — | Measures - Alerts #Alerts |
| 3 | — | 2.Dimensions - Alerts Activity , Alerts Application , Pivot Ranks Pivot Rank |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- 2.Dimensions - Alerts Activity , Alerts Application , Pivot Ranks Pivot Rank

## Notes

Migrated from TestRail C2463771. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
