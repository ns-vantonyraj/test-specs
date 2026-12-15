---
schema_version: 1
id: TC-2075
title: 'Validate Data Discrepancy on Errors by Type

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Network Admin-Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462382
  jira: []
---

## Objective

Validate Data Discrepancy on Errors by Type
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Error Type |
| 3 | Click on Explore Data from here option | Measures - Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Error Type
- Measures - Events

## Notes

Migrated from TestRail C2462382. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Network Admin-Dashboard.
