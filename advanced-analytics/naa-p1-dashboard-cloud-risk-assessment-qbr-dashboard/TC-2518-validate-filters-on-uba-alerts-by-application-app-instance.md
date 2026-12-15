---
schema_version: 1
id: TC-2518
title: Validate Filters on UBA Alerts by Application/App Instance Widget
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
  - C2462944
  jira: []
---

## Objective

Validate Filters on UBA Alerts by Application/App Instance Widget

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
| 2 | Update the values on the filter: | Dimensions - Alert Name, Application, Application Instance ID, Instance Type |
| 3 | Álerts Alert Type | Measures - Alerts |
| 4 | Álerts Event Date Required | — |
| 5 | Álerts Alert Name | — |
| 6 | Álerts Access Method | — |
| 7 | Álerts Sanctioned (Yes / No) | — |
| 8 | Álerts User | — |
| 9 | Alerts Application | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Name, Application, Application Instance ID, Instance Type
- Measures - Alerts

## Notes

Migrated from TestRail C2462944. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
