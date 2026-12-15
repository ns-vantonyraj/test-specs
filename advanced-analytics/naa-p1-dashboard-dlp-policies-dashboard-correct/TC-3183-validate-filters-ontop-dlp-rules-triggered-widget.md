---
schema_version: 1
id: TC-3183
title: 'Validate Filters onTop DLP Rules Triggered

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard DLP Policies Dashboard - correct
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
  - C2464403
  jira: []
---

## Objective

Validate Filters onTop DLP Rules Triggered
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
| 2 | Update the values on the filter: | Dimensions- Alerts DLP rule |
| 3 | Alerts Event Date | Measures -  Alerts # Alerts |
| 4 | Alerts Alert Type | — |
| 5 | Alerts DLP Rule | — |

## Expected Results

- Widget data should show :
- Dimensions- Alerts DLP rule
- Measures -  Alerts # Alerts

## Notes

Migrated from TestRail C2464403. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
