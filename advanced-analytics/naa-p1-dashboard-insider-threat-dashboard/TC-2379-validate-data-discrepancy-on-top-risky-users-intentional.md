---
schema_version: 1
id: TC-2379
title: Validate Data Discrepancy on Top Risky Users - Intentional Risky Behavior Widget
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
  - C2462805
  jira: []
---

## Objective

Validate Data Discrepancy on Top Risky Users - Intentional Risky Behavior Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Page Events User |
| 3 | Click on Explore Data from here option | Measures - Application Events, Uploads To Non-Corp Instances, Alerts, Bulk Uploads (UBA), Bulk Downloads (UBA), Alerts, User Shared Credentials, Totals, Risky Users, Total Count |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User
- Measures - Application Events, Uploads To Non-Corp Instances, Alerts, Bulk Uploads (UBA), Bulk Downloads (UBA), Alerts, User Shared Credentials, Totals, Risky Users, Total Count

## Notes

Migrated from TestRail C2462805. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
