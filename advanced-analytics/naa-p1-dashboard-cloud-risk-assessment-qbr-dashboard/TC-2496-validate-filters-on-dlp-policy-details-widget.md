---
schema_version: 1
id: TC-2496
title: Validate Filters on DLP Policy Details widget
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
  - C2462922
  jira: []
---

## Objective

Validate Filters on DLP Policy Details widget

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
| 2 | Update the values on the filter: | Dimensions - Application, Application Instance ID, DLP Rule Severity, Access Method, Activity, Action, Policy Name |
| 3 | Álerts Event Date Required | Measures - Alerts, Objects |
| 4 | Álerts Alert Type | — |
| 5 | Álerts Access Method | — |
| 6 | Álerts User | — |
| 7 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Application Instance ID, DLP Rule Severity, Access Method, Activity, Action, Policy Name
- Measures - Alerts, Objects

## Notes

Migrated from TestRail C2462922. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
