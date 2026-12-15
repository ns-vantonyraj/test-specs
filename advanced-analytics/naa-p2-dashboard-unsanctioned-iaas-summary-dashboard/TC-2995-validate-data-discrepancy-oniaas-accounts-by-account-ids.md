---
schema_version: 1
id: TC-2995
title: Validate Data Discrepancy onIaaS Accounts by Account IDs, and Users widget
product: Advanced Analytics
feature: NAA P2 Dashboard Unsanctioned IaaS Summary dashboard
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
  - C2464044
  jira: []
---

## Objective

Validate Data Discrepancy onIaaS Accounts by Account IDs, and Users widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events Applications Instance ID, Formatted Instance ID, Application Events User |
| 3 | Click on Explore Data from here option | Measures - Application Events #Users |
| 4 | Validate data | — |

## Expected Results

- "Widget data should show :
- Dimensions - Application Events Applications Instance ID, Formatted Instance ID, Application Events User
- Measures - Application Events #Users

## Notes

Migrated from TestRail C2464044. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Unsanctioned IaaS Summary dashboard.
