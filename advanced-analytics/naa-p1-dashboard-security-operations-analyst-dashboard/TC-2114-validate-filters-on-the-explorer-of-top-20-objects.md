---
schema_version: 1
id: TC-2114
title: "Validate Filters on the explorer of Top 20 Objects by # Alerts\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Security Operations Analyst_Dashboard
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
  - C2462421
  jira: []
---

## Objective

Validate Filters on the explorer of Top 20 Objects by # Alerts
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
| 2 | Update the values on the filter: | Dimensions: Alerts Object Name |
| 3 | Alerts Event Date | Measures - Alerts |
| 4 | Alerts Object Name | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Object Name
- Measures - Alerts

## Notes

Migrated from TestRail C2462421. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Operations Analyst_Dashboard.
