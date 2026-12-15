---
schema_version: 1
id: TC-2494
title: Validate Filters Data Discrepancy on DLP Policy Alerts - Trend Over Time widget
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
  - C2462920
  jira: []
---

## Objective

Validate Filters Data Discrepancy on DLP Policy Alerts - Trend Over Time widget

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
| 2 | Update the values on the filter: | Dimensions - Event Date |
| 3 | Álerts Event Date Required | Measures - Alerts |
| 4 | Álerts Policy Name | — |
| 5 | Álerts Alert Type | — |
| 6 | Álerts Access Method | — |
| 7 | Álerts User | — |
| 8 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Event Date
- Measures - Alerts

## Notes

Migrated from TestRail C2462920. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
