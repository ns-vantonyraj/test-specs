---
schema_version: 1
id: TC-2674
title: 'Validate Filters on Top 5 Organization Units by # of Malicious Site Alerts    widget'
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463723
  jira: []
---

## Objective

Validate Filters on Top 5 Organization Units by # of Malicious Site Alerts    widget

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
| 3 | — | Dimensions - Alerts Malsite Category,Alerts Organization Unit |
| 4 | — | Calculations - Row Totals |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions - Alerts Malsite Category,Alerts Organization Unit
- Calculations - Row Totals

## Notes

Migrated from TestRail C2463723. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
