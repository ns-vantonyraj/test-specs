---
schema_version: 1
id: TC-2939
title: Validate Data Discrepancy on User Country to Application to Destination Country widget
product: Advanced Analytics
feature: NAA P2 Dashboard New Visualizations Dashboard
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
  - C2463988
  jira: []
---

## Objective

Validate Data Discrepancy on User Country to Application to Destination Country widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | "Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Page Events Source Country,Page Events Application,Page Events Destination Country |
| 3 | Click on Explore Data from here option | Measures - Page Events Sum - Total Bytes |
| 4 | Validate data | — |

## Expected Results

- "Widget data should show :
- Dimensions - Page Events Source Country,Page Events Application,Page Events Destination Country
- Measures - Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2463988. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > New Visualizations Dashboard.
