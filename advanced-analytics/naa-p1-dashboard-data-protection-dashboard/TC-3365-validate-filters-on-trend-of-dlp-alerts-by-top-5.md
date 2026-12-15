---
schema_version: 1
id: TC-3365
title: 'Validate Filters on Trend of # DLP Alerts by Top 5 Applications

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464730
  jira: []
---

## Objective

Validate Filters on Trend of # DLP Alerts by Top 5 Applications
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
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Alerts Event Date |
| 3 | Pivot Ranks Pivot Ranked Dimension | Measures - Alerts # Alerts |
| 4 | Pivot Ranks Pivot Ranked Measure | — |
| 5 | Alerts Alert Type | — |
| 6 | Alerts Event Date | — |
| 7 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- "Widget data should show :
- Dimensions - Alerts Event Date
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464730. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
