---
schema_version: 1
id: TC-2349
title: "Validate Data Discrepancy on Top 5 Organization Units by # of Unsanctioned Risky Applications\r\
  \nwidget"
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
  - C2462774
  jira: []
---

## Objective

Validate Data Discrepancy on Top 5 Organization Units by # of Unsanctioned Risky Applications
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
| 2 | On the widget click the hamburger button | Dimensions: Page Events CCL,Page Events Organization Unit, Total |
| 3 | Click on Explore Data from here option | Measures - Page Events Sum - Total Bytes |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events CCL,Page Events Organization Unit, Total
- Measures - Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462774. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
