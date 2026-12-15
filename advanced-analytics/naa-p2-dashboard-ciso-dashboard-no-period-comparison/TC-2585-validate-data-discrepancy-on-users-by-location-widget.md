---
schema_version: 1
id: TC-2585
title: Validate Data Discrepancy on Users by Location widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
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
  - C2463634
  jira: []
---

## Objective

Validate Data Discrepancy on Users by Location widget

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
| 2 | On the widget click the hamburger button | Measures - Page Events #Events , Page Events #Users,Page Events #Applications |
| 3 | Click on Explore Data from here option | Dimensions- Page Events Source Location , Page Events Source City |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Page Events #Events , Page Events #Users,Page Events #Applications
- Dimensions- Page Events Source Location , Page Events Source City

## Notes

Migrated from TestRail C2463634. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
