---
schema_version: 1
id: TC-2757
title: Validate Data Discrepancy on Allowed Categories by Total Bytes  widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463806
  jira: []
---

## Objective

Validate Data Discrepancy on Allowed Categories by Total Bytes  widget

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
| 2 | On the widget click the hamburger button | Measures - Page Events Sum - Total Bytes |
| 3 | Click on Explore Data from here option | Dimensions - Page Events Category |
| 4 | Validate data | Calculations - Category , Sum - Total Bytes |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum - Total Bytes
- Dimensions - Page Events Category
- Calculations - Category , Sum - Total Bytes

## Notes

Migrated from TestRail C2463806. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
