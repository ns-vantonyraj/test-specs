---
schema_version: 1
id: TC-2508
title: Validate Filters on Blocked Malicious Sites Details Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462934
  jira: []
---

## Objective

Validate Filters on Blocked Malicious Sites Details Widget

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
| 2 | Update the values on the filter: | Dimensions - URL |
| 3 | Álerts Event Date Required | Measures - Categories, Alerts, Users |
| 4 | Álerts Alert Type | — |
| 5 | Álerts Action | — |
| 6 | Álerts Application | — |
| 7 | Álerts Sanctioned (Yes / No) | — |
| 8 | Álerts User | — |
| 9 | Álerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - URL
- Measures - Categories, Alerts, Users

## Notes

Migrated from TestRail C2462934. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
