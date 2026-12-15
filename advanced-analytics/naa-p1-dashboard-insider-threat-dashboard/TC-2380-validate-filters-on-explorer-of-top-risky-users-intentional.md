---
schema_version: 1
id: TC-2380
title: Validate Filters on explorer of Top Risky Users - Intentional Risky Behavior Widget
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
  - C2462806
  jira: []
---

## Objective

Validate Filters on explorer of Top Risky Users - Intentional Risky Behavior Widget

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
| 3 | — | Measures - Application Events, Uploads To Non-Corp Instances, Alerts, Bulk Uploads (UBA), Bulk Downloads (UBA), Alerts, User Shared Credentials, Totals, Risky Users, Total Count |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User
- Measures - Application Events, Uploads To Non-Corp Instances, Alerts, Bulk Uploads (UBA), Bulk Downloads (UBA), Alerts, User Shared Credentials, Totals, Risky Users, Total Count

## Notes

Migrated from TestRail C2462806. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
