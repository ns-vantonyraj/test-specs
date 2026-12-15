---
schema_version: 1
id: TC-2492
title: Validate Filters on DLP Policy/Profile Widget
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
  - C2462918
  jira: []
---

## Objective

Validate Filters on DLP Policy/Profile Widget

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
| 2 | Update the values on the filter: | Dimensions - Application, Application Instance ID, DLP Profile, Policy Name |
| 3 | Álerts Alert Type | Measures - Alerts |
| 4 | Álerts DLP Profile | — |
| 5 | Álerts Application | — |
| 6 | Álerts Event Date Required | — |
| 7 | Álerts Sanctioned (Yes / No) | — |
| 8 | Álerts Access Method | — |
| 9 | Álerts User | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Application Instance ID, DLP Profile, Policy Name
- Measures - Alerts

## Notes

Migrated from TestRail C2462918. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
