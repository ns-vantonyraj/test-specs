---
schema_version: 1
id: TC-2614
title: Validate Filters on Justification Reason Information for Blocked users widget
product: Advanced Analytics
feature: NAA P2 Dashboard Coaching Policy Dashboard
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
  - C2463663
  jira: []
---

## Objective

Validate Filters on Justification Reason Information for Blocked users widget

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
| 2 | — | Measures- Alerts #Users, Alerts #Alerts,Alerts #Objects |
| 3 | — | Dimensions- Alerts Justification Type, Alerts Justification Reason |

## Expected Results

- Widget data should show :
- Measures- Alerts #Users, Alerts #Alerts,Alerts #Objects
- Dimensions- Alerts Justification Type, Alerts Justification Reason

## Notes

Migrated from TestRail C2463663. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Coaching Policy Dashboard.
