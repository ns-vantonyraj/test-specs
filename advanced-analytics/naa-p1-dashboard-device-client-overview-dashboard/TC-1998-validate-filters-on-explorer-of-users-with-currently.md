---
schema_version: 1
id: TC-1998
title: Validate Filters on explorer of Users With Currently Disabled Devices Widget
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
  - C2462258
  jira: []
---

## Objective

Validate Filters on explorer of Users With Currently Disabled Devices Widget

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
| 2 | Update the values on the filter: | Measures -  Users |
| 3 | Devices Event Date | — |
| 4 | Devices Current Client Status ("Disabled") | — |
| 5 | Devices Hostname | — |
| 6 | Devices User | — |
| 7 | Devices OS | — |
| 8 | Devices User Group | — |
| 9 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Measures -  Users

## Notes

Migrated from TestRail C2462258. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
