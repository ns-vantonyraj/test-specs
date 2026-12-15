---
schema_version: 1
id: TC-3220
title: 'Validate Data Discrepancy on Trend of Endpoint Alerts Overtime

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Endpoint Events Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C2464440
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Endpoint Alerts Overtime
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
| 2 | On the widget click the hamburger button | 1.Dimensions - Endpoint Events Event Date |
| 3 | Click on Explore Data from here option | Measures - Page Events #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- 1.Dimensions - Endpoint Events Event Date
- Measures - Page Events #Alerts

## Notes

Migrated from TestRail C2464440. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
