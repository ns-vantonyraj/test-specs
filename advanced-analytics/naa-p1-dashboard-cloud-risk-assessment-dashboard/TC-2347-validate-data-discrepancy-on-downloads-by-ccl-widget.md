---
schema_version: 1
id: TC-2347
title: 'Validate Data Discrepancy on Downloads by CCL

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462772
  jira: []
---

## Objective

Validate Data Discrepancy on Downloads by CCL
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
| 2 | On the widget click the hamburger button | Dimensions: Page Events CCL, |
| 3 | Click on Explore Data from here option | Measures - Page Events Sum - Bytes Downloaded |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events CCL,
- Measures - Page Events Sum - Bytes Downloaded

## Notes

Migrated from TestRail C2462772. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
