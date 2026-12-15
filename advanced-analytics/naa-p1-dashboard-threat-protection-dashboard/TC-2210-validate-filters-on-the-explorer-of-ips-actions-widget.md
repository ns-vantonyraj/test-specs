---
schema_version: 1
id: TC-2210
title: 'Validate Filters on the explorer of IPS Actions

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462626
  jira: []
---

## Objective

Validate Filters on the explorer of IPS Actions
widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions: Alerts Action |
| 3 | Alerts Event Date | Measures : Alerts #Alerts |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Signature ID | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Action
- Measures : Alerts #Alerts

## Notes

Migrated from TestRail C2462626. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
