---
schema_version: 1
id: TC-3236
title: 'Validate Data Discrepancy on Top 10 Users by #Files Transferred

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
  - C2464456
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Users by #Files Transferred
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
| 2 | On the widget click the hamburger button | 1.Dimension - Endpoint Events Hardware Device Type, Endpoint Events Username |
| 3 | Click on Explore Data from here option | Measures - #Files |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- 1.Dimension - Endpoint Events Hardware Device Type, Endpoint Events Username
- Measures - #Files

## Notes

Migrated from TestRail C2464456. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
