---
schema_version: 1
id: TC-2205
title: 'Validate Data Discrepancy on Trend: IPS Signatures Matched

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462621
  jira: []
---

## Objective

Validate Data Discrepancy on Trend: IPS Signatures Matched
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
| 2 | On the widget click the hamburger button | Dimensions: Alerts Event Date |
| 3 | Click on Explore Data from here option | Measures : Distinct CTEP Signature |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Event Date
- Measures : Distinct CTEP Signature

## Notes

Migrated from TestRail C2462621. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
