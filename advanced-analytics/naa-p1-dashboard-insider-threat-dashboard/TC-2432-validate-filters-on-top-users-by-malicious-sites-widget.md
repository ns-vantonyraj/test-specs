---
schema_version: 1
id: TC-2432
title: Validate Filters on Top Users by Malicious Sites Widget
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
  - C2462858
  jira: []
---

## Objective

Validate Filters on Top Users by Malicious Sites Widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - User, Action, Action Taken |
| 3 | Álerts Event Date Required | Measures - Alerts, Sites, HTTP Transaction |
| 4 | Álerts Type | — |
| 5 | Álerts User Group | — |
| 6 | Álerts User | — |

## Expected Results

- Widget data should show :
- Dimensions - User, Action, Action Taken
- Measures - Alerts, Sites, HTTP Transaction

## Notes

Migrated from TestRail C2462858. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
