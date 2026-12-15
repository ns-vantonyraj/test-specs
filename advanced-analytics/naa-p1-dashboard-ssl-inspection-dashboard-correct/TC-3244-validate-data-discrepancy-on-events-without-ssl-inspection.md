---
schema_version: 1
id: TC-3244
title: Validate Data Discrepancy on Events without SSL inspection  widget
product: Advanced Analytics
feature: NAA P1 Dashboard SSL Inspection Dashboard - correct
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
  - C2464464
  jira: []
---

## Objective

Validate Data Discrepancy on Events without SSL inspection  widget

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
| 2 | On the widget click the hamburger button | Measures - Transaction Events #Events |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Transaction Events #Events

## Notes

Migrated from TestRail C2464464. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SSL Inspection Dashboard - correct.
