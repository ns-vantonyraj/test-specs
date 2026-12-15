---
schema_version: 1
id: TC-2367
title: "Validate Data Discrepancy on User Activity by Sessions, Applications and Total Bytes\r\nwidget"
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
  - C2462792
  jira: []
---

## Objective

Validate Data Discrepancy on User Activity by Sessions, Applications and Total Bytes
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
| 2 | On the widget click the hamburger button | Dimensions: Page Events User |
| 3 | Click on Explore Data from here option | Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes |
| 4 | Validate data | Calculations - App Count 99th Percentile, Session Count 99th Percentile |

## Expected Results

- Widget data should show :
- Dimensions: Page Events User
- Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes
- Calculations - App Count 99th Percentile, Session Count 99th Percentile

## Notes

Migrated from TestRail C2462792. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
