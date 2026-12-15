---
schema_version: 1
id: TC-3119
title: Validate Data Discrepancy on% of AI apps for which there is no tenant isolation support - Percentage
  widget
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
  - C2464169
  jira: []
---

## Objective

Validate Data Discrepancy on% of AI apps for which there is no tenant isolation support - Percentage widget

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
| 2 | On the widget click the hamburger button | Measures - Ai Application - tenant isolation, Ai Applications Total Count, Percentage of Ai Apps without tenant isolation |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Ai Application - tenant isolation, Ai Applications Total Count, Percentage of Ai Apps without tenant isolation

## Notes

Migrated from TestRail C2464169. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
