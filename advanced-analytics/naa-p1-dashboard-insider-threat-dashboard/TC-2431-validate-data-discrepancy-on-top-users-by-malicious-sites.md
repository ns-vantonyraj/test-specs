---
schema_version: 1
id: TC-2431
title: Validate Data Discrepancy on Top Users by Malicious Sites widget
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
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
  - C2462857
  jira: []
---

## Objective

Validate Data Discrepancy on Top Users by Malicious Sites widget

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
| 2 | On the widget click the hamburger button | Dimensions - User, Action, Action Taken |
| 3 | Click on Explore Data from here option | Measures - Alerts, Sites, HTTP Transaction |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - User, Action, Action Taken
- Measures - Alerts, Sites, HTTP Transaction

## Notes

Migrated from TestRail C2462857. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
