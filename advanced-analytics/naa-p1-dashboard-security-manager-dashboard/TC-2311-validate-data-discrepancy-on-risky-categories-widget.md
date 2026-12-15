---
schema_version: 1
id: TC-2311
title: 'Validate Data Discrepancy on Risky Categories

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Manager-Dashboard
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
  - C2462736
  jira: []
---

## Objective

Validate Data Discrepancy on Risky Categories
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
| 2 | On the widget click the hamburger button | Dimensions: PageEvents Category |
| 3 | Click on Explore Data from here option | Measures - Page Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: PageEvents Category
- Measures - Page Events #Events

## Notes

Migrated from TestRail C2462736. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
