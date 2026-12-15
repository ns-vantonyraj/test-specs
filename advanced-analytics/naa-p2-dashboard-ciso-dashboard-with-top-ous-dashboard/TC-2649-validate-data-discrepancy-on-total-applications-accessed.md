---
schema_version: 1
id: TC-2649
title: Validate Data Discrepancy on Total Applications accessed this period widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463698
  jira: []
---

## Objective

Validate Data Discrepancy on Total Applications accessed this period widget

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
| 2 | On the widget click the hamburger button | Measures - Page Events #Applications |
| 3 | Click on Explore Data from here option | Dimensions - Period Over Period Period Name |
| 4 | Validate data | Calculations - Reference Period , Difference ,Previous Period |

## Expected Results

- Widget data should show :
- Measures - Page Events #Applications
- Dimensions - Period Over Period Period Name
- Calculations - Reference Period , Difference ,Previous Period

## Notes

Migrated from TestRail C2463698. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
