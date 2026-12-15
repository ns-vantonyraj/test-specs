---
schema_version: 1
id: TC-2074
title: "Validate Filters on explorer of Events with Errors\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Network Admin-Dashboard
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
  - C2462381
  jira: []
---

## Objective

Validate Filters on explorer of Events with Errors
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
| 2 | Update the values on the filter: | Measures - Events |
| 3 | Alerts Alert Type | — |
| 4 | Alerts Event Date | — |
| 5 | Period Over Period Reference Date | — |
| 6 | Period Over Period Timeframe | — |

## Expected Results

- Widget data should show :
- Measures - Events

## Notes

Migrated from TestRail C2462381. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Network Admin-Dashboard.
