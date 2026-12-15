---
schema_version: 1
id: TC-2091
title: Validate Data Discrepancy Top Application Activities widget
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462398
  jira: []
---

## Objective

Validate Data Discrepancy Top Application Activities widget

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
| 2 | On the widget click the hamburger button | Dimension - Activity |
| 3 | Click on Explore Data from here option | Measures - Events, Sum-File Size |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimension - Activity
- Measures - Events, Sum-File Size

## Notes

Migrated from TestRail C2462398. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
