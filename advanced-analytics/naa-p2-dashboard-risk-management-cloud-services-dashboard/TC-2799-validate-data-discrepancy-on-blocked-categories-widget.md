---
schema_version: 1
id: TC-2799
title: Validate Data Discrepancy on Blocked Categories  widget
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
  - C2463848
  jira: []
---

## Objective

Validate Data Discrepancy on Blocked Categories  widget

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
| 2 | On the widget click the hamburger button | Measures - Alerts#Blocked Events |
| 3 | Click on Explore Data from here option | 2.Dimensions - Alerts Category |
| 4 | Validate data | 3.Calcualtions - Category ,#Blocked Events |

## Expected Results

- Widget data should show :
- Measures - Alerts#Blocked Events
- 2.Dimensions - Alerts Category
- 3.Calcualtions - Category ,#Blocked Events

## Notes

Migrated from TestRail C2463848. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
