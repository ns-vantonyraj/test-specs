---
schema_version: 1
id: TC-2020
title: 'Validate Filters on Private Access Status (#Events)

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
  - C2462280
  jira: []
---

## Objective

Validate Filters on Private Access Status (#Events)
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
| 2 | Update the values on the filter: | Dimensions - Private Access Client Status - Historical Data |
| 3 | Devices Event Date Required | Measures - Events |
| 4 | Devices Service Name | — |
| 5 | Devices Private Access Client Status | — |
| 6 | Devices Hostname | — |
| 7 | Devices User | — |
| 8 | Devices OS | — |
| 9 | Devices User Group | — |
| 10 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions - Private Access Client Status - Historical Data
- Measures - Events

## Notes

Migrated from TestRail C2462280. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
