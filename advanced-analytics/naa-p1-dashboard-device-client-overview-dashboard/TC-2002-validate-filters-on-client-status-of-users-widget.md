---
schema_version: 1
id: TC-2002
title: Validate Filters on Client Status of Users Widget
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
  - C2462262
  jira: []
---

## Objective

Validate Filters on Client Status of Users Widget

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
| 2 | Update the values on the filter: | Dimensions - Devices Current Client Status |
| 3 | Devices Event Date | Measures - Users |
| 4 | Devices User | — |
| 5 | Devices Service Name | — |
| 6 | Devices Hostname | — |
| 7 | Devices OS | — |
| 8 | Devices User Group | — |
| 9 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions - Devices Current Client Status
- Measures - Users

## Notes

Migrated from TestRail C2462262. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
