---
schema_version: 1
id: TC-2377
title: Validate Data Discrepancy on Top Risky Users - All Risk Indicator Categories Widget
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
  - C2462803
  jira: []
---

## Objective

Validate Data Discrepancy on Top Risky Users - All Risk Indicator Categories Widget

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
| 3 | Click on Explore Data from here option | Measures - Events, Non-Corp Instances, Alerts, Bulk Uploads, Alerts, Malware, Alerts, Malsites, Alerts, DLP Policy Alerts, Alerts, Compromised Credentials, Alerts, Bulk Downloads, Alerts, Shared User Credentials, Events, User Proceed Events, Totals, Risky Users, Total Count |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User
- Measures - Events, Non-Corp Instances, Alerts, Bulk Uploads, Alerts, Malware, Alerts, Malsites, Alerts, DLP Policy Alerts, Alerts, Compromised Credentials, Alerts, Bulk Downloads, Alerts, Shared User Credentials, Events, User Proceed Events, Totals, Risky Users, Total Count

## Notes

Migrated from TestRail C2462803. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
