---
schema_version: 1
id: TC-3111
title: Validate Data Discrepancy on % of AI apps for which customer data is used for learning purposes
  - Percentage  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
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
  - C2464161
  jira: []
---

## Objective

Validate Data Discrepancy on % of AI apps for which customer data is used for learning purposes - Percentage  widget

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
| 2 | On the widget click the hamburger button | Measures - Ai Application - Data for learning, Ai Applications Total Count |
| 3 | Click on Explore Data from here option | Calculations- Percentage of Ai Apps Using Data for Learning Purposes |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Ai Application - Data for learning, Ai Applications Total Count
- Calculations- Percentage of Ai Apps Using Data for Learning Purposes

## Notes

Migrated from TestRail C2464161. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
