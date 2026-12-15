---
schema_version: 1
id: TC-2420
title: Validate Filters on Top Risky Users - Cloud Threats Widget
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
  - C2462846
  jira: []
---

## Objective

Validate Filters on Top Risky Users - Cloud Threats Widget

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
| 2 | — | Dimensions - Page Event Users |
| 3 | — | Measures - Alerts, Totals, Risky User, Total Count |

## Expected Results

- Widget data should show :
- Dimensions - Page Event Users
- Measures - Alerts, Totals, Risky User, Total Count

## Notes

Migrated from TestRail C2462846. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
