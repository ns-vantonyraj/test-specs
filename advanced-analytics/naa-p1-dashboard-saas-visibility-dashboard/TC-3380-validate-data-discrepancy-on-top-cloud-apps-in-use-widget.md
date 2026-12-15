---
schema_version: 1
id: TC-3380
title: Validate Data Discrepancy on Top Cloud Apps in Use widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464776
  jira: []
---

## Objective

Validate Data Discrepancy on Top Cloud Apps in Use widget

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
| 2 | On the widget click the hamburger button | Dimension - Page Events Application, Page Events Category |
| 3 | Click on Explore Data from here option | 2.Measures - Page Events #Sessions |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimension - Page Events Application, Page Events Category
- 2.Measures - Page Events #Sessions

## Notes

Migrated from TestRail C2464776. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
