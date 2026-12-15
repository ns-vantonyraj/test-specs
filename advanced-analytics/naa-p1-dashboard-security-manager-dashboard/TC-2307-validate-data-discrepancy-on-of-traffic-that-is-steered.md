---
schema_version: 1
id: TC-2307
title: 'Validate Data Discrepancy on % of Traffic that is steered and NOT bypassed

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
  - C2462732
  jira: []
---

## Objective

Validate Data Discrepancy on % of Traffic that is steered and NOT bypassed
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
| 2 | On the widget click the hamburger button | Measures - Bypassed Total Events , Page Events #Events, Letter Grade, Percentage not Inspected |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Bypassed Total Events , Page Events #Events, Letter Grade, Percentage not Inspected

## Notes

Migrated from TestRail C2462732. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
