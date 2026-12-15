---
schema_version: 1
id: TC-2514
title: Validate Filters on Applications with UBA Alerts this period Widget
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
  - C2462940
  jira: []
---

## Objective

Validate Filters on Applications with UBA Alerts this period Widget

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
| 2 | Update the values on the filter: | Measures - Applications |
| 3 | Álerts Alert Type | — |
| 4 | Álerts Event Date Required | — |
| 5 | Álerts Sanctioned (Yes / No) | — |
| 6 | Álerts Access Method | — |

## Expected Results

- Widget data should show :
- Measures - Applications

## Notes

Migrated from TestRail C2462940. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
