---
schema_version: 1
id: TC-3101
title: Validate Data Discrepancy on Top 10 Organization Unit Using Risky AI Apps widget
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
  - C2464151
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Organization Unit Using Risky AI Apps widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events Organization Unit Level1 |
| 3 | Click on Explore Data from here option | Measures - Application Events #Applications |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Organization Unit Level1
- Measures - Application Events #Applications

## Notes

Migrated from TestRail C2464151. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
