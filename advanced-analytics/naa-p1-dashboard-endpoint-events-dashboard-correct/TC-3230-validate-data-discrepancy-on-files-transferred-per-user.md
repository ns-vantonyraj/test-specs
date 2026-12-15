---
schema_version: 1
id: TC-3230
title: 'Validate Data Discrepancy on #Files Transferred per User, by Device Type

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Endpoint Events Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C2464450
  jira: []
---

## Objective

Validate Data Discrepancy on #Files Transferred per User, by Device Type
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
| 2 | On the widget click the hamburger button | 1.Dimension - Endpoint Events Username, Endpoint Events Hardware Device Type |
| 3 | Click on Explore Data from here option | Measures - #Files |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- 1.Dimension - Endpoint Events Username, Endpoint Events Hardware Device Type
- Measures - #Files

## Notes

Migrated from TestRail C2464450. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
