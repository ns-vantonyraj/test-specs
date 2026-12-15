---
schema_version: 1
id: TC-3191
title: Validate Filters on the explorer of  API Protection DLP Policies Alert Trend widget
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
  - C2464411
  jira: []
---

## Objective

Validate Filters on the explorer of  API Protection DLP Policies Alert Trend widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Policy Name, Alerts Event Name |
| 3 | Alerts Event Date | Measures - Alerts # Alerts |
| 4 | Alerts Policy Name | — |
| 5 | Alerts Alert Type | — |
| 6 | Alerts Access Method | — |
| 7 | Alerts Destination Country | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name, Alerts Event Name
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464411. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
