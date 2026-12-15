---
schema_version: 1
id: TC-2378
title: Validate Filters on explorer of Top Risky Users - All Risk Indicator Categories Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462804
  jira: []
---

## Objective

Validate Filters on explorer of Top Risky Users - All Risk Indicator Categories Widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Dimensions - Page Events User |
| 3 | — | Measures - Events, Uploads To Non-Corp Instances, Alerts, Bulk Uploads (UBA), Alerts, Malware, Alerts, Malsites, Alerts, DLP Policy Alerts, Alerts, Compromised Credentials, Alerts, Bulk Downloads (UBA), Alerts, Shared User Credentials, Events, User Proceed Events, Totals, Risky Users, Total Count |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User
- Measures - Events, Uploads To Non-Corp Instances, Alerts, Bulk Uploads (UBA), Alerts, Malware, Alerts, Malsites, Alerts, DLP Policy Alerts, Alerts, Compromised Credentials, Alerts, Bulk Downloads (UBA), Alerts, Shared User Credentials, Events, User Proceed Events, Totals, Risky Users, Total Count

## Notes

Migrated from TestRail C2462804. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
