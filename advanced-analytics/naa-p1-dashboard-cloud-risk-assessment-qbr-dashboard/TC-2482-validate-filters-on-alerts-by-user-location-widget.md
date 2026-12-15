---
schema_version: 1
id: TC-2482
title: Validate Filters on Alerts by User Location Widget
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
  - C2462908
  jira: []
---

## Objective

Validate Filters on Alerts by User Location Widget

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
| 2 | Update the values on the filter: | Dimensions - Destination City, Source Location |
| 3 | Álerts Event Date Required | Measures - Alerts |
| 4 | Álerts Destination Country | — |
| 5 | Álerts Alert Type | — |
| 6 | Álerts Access Method | — |
| 7 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Destination City, Source Location
- Measures - Alerts

## Notes

Migrated from TestRail C2462908. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
