---
schema_version: 1
id: TC-2488
title: Validate filters on DLP Policy Alerts by Severity widget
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
  - C2462914
  jira: []
---

## Objective

Validate filters on DLP Policy Alerts by Severity widget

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
| 2 | Update the values on the filter: | Dimensions - DLP Rule Severity, Custom sort severity                                2. Measures - Alerts |
| 3 | Álerts Alert Type | — |
| 4 | Álerts Event Date Required | — |
| 5 | Álerts Sanctioned (Yes / No) | — |
| 6 | Álerts File Password Protected (Yes / No) | — |
| 7 | Álerts Access Method | — |
| 8 | Álerts User | — |

## Expected Results

- Widget data should show :
- Dimensions - DLP Rule Severity, Custom sort severity                                2. Measures - Alerts

## Notes

Migrated from TestRail C2462914. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
