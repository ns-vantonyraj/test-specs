---
schema_version: 1
id: TC-3177
title: "Validate Filters on explorer of  Top Policies Triggered \nwidget"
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
  - C2464397
  jira: []
---

## Objective

Validate Filters on explorer of  Top Policies Triggered 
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
| 2 | Update the values on the filter: | Dimensions - Alerts policy name , Pivot Ranks pivot Rank |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Policy Name | — |
| 5 | Alerts Category | — |
| 6 | Alerts Alert Type | — |
| 7 | Pivot Ranks Pivot Ranked Dimension | — |
| 8 | Pivot Ranks Pivot Ranked Measure | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts policy name , Pivot Ranks pivot Rank
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464397. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
