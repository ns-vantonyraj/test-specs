---
schema_version: 1
id: TC-1874
title: 'Validate Filters on the explorer of Top 10 Policies by # Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462123
  jira: []
---

## Objective

Validate Filters on the explorer of Top 10 Policies by # Alerts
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
| 2 | Update the values on the filter: | Dimensions - Alerts Policy Name, |
| 3 | Alerts Policy Name | Measures - Alerts Policy Name, Alerts Sum - DLP Rule Count, Alerts #Applications, Alerts #Alerts |
| 4 | Alerts Event Date | — |
| 5 | Alerts Category | — |
| 6 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name,
- Measures - Alerts Policy Name, Alerts Sum - DLP Rule Count, Alerts #Applications, Alerts #Alerts

## Notes

Migrated from TestRail C2462123. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
