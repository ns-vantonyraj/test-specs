---
schema_version: 1
id: TC-2018
title: 'Validate Filters on Internet Security Status (#Events)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Device Client Overview-Dashboard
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
  - C2462278
  jira: []
---

## Objective

Validate Filters on Internet Security Status (#Events)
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
| 2 | Update the values on the filter: | Dimensions - Device Internet Security Status - Historical Data |
| 3 | Devices Event Date Required | Measures - Events |
| 4 | Devices User | — |
| 5 | Devices Service Name | — |
| 6 | Devices Internet Security Status | — |
| 7 | Devices Hostname | — |
| 8 | Devices OS | — |
| 9 | Devices User Group | — |
| 10 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions - Device Internet Security Status - Historical Data
- Measures - Events

## Notes

Migrated from TestRail C2462278. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
