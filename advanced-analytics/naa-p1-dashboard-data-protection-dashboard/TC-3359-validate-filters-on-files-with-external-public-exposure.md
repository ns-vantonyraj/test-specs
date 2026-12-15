---
schema_version: 1
id: TC-3359
title: 'Validate Filters on Files With External/Public Exposure by Application

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464724
  jira: []
---

## Objective

Validate Filters on Files With External/Public Exposure by Application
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
| 2 | Update the values on the filter: | Dimensions - Alerts Exposure |
| 3 | Alerts Event Date | Measures - Events #Objects |
| 4 | Alerts Exposure | — |
| 5 | Alerts Access Method | — |
| 6 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Exposure
- Measures - Events #Objects

## Notes

Migrated from TestRail C2464724. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
