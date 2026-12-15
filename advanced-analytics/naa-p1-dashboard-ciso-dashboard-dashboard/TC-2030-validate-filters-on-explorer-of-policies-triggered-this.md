---
schema_version: 1
id: TC-2030
title: "Validate Filters on explorer of Policies Triggered this period\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard CISO Dashboard_Dashboard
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
  - C2462337
  jira: []
---

## Objective

Validate Filters on explorer of Policies Triggered this period
widget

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
| 2 | Update the values on the filter: | Dimensions - Percentage of users accessing AI apps |
| 3 | Alerts Event Date | Measures - Users,AI Users |
| 4 | Period Over Period Reference Date | — |
| 5 | Period Over Period Timeframe | — |

## Expected Results

- Widget data should show :
- Dimensions - Percentage of users accessing AI apps
- Measures - Users,AI Users

## Notes

Migrated from TestRail C2462337. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
