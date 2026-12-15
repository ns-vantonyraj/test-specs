---
schema_version: 1
id: TC-2438
title: Validate Filters on Users with Compromised Credentials Widget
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
  - C2462864
  jira: []
---

## Objective

Validate Filters on Users with Compromised Credentials Widget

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
| 2 | Update the values on the filter: | Dimensions - User |
| 3 | Álerts Event Date Required | Measures - Alerts |
| 4 | Álerts User | — |
| 5 | Álerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - User
- Measures - Alerts

## Notes

Migrated from TestRail C2462864. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
