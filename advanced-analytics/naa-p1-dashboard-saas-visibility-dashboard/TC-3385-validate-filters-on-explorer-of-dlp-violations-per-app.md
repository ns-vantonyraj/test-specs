---
schema_version: 1
id: TC-3385
title: Validate Filters on explorer of DLP Violations per App Instance widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464781
  jira: []
---

## Objective

Validate Filters on explorer of DLP Violations per App Instance widget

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
| 2 | Update the values on the filter: | Dimensions - Álerts DLP Profile, Álerts Application, Álerts Application Instance ID |
| 3 | Álerts Application Instance ID | Measures - Alerts #Alerts |
| 4 | Álerts DLP Profile | — |
| 5 | Álerts Event Date | — |
| 6 | Filter actions | — |
| 7 | Álerts Sanctioned (Yes / No) | — |
| 8 | Álerts User | — |

## Expected Results

- Widget data should show :
- Dimensions - Álerts DLP Profile, Álerts Application, Álerts Application Instance ID
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464781. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
