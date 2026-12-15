---
schema_version: 1
id: TC-2899
title: Validate Data Discrepancy on Disabled Accounts in Use (Past 7 days) widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463948
  jira: []
---

## Objective

Validate Data Discrepancy on Disabled Accounts in Use (Past 7 days) widget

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
| 2 | On the widget click the hamburger button | Measures - Application Events #Applications |
| 3 | Click on Explore Data from here option | Dimensions - Appliction Events User, Appliction Events  Device Type, Appliction Events  Device Classification |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Application Events #Applications
- Dimensions - Appliction Events User, Appliction Events  Device Type, Appliction Events  Device Classification

## Notes

Migrated from TestRail C2463948. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
