---
schema_version: 1
id: TC-3127
title: Validate Data Discrepancy on % of AI apps for which there is no genAI usage policy - Percentage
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
  - C2464177
  jira: []
---

## Objective

Validate Data Discrepancy on % of AI apps for which there is no genAI usage policy - Percentage widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Validate Filters on% of AI apps for which there is no genAI usage policy -  widget |
| 2 | On the widget click the hamburger button | — |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Validate Filters on% of AI apps for which there is no genAI usage policy -  widget

## Notes

Migrated from TestRail C2464177. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
