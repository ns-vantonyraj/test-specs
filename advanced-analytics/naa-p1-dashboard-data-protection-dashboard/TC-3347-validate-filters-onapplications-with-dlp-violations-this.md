---
schema_version: 1
id: TC-3347
title: 'Validate Filters onApplications With DLP Violations this period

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
  - C2464712
  jira: []
---

## Objective

Validate Filters onApplications With DLP Violations this period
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
| 2 | Update the values on the filter: | Dimensions - Period Over Period Period Name |
| 3 | Alerts Alert Type | Measures - Alerts #Objects, Reference Period, Difference, Previous Period  " |
| 4 | Alerts Event Date | — |
| 5 | Period Over Period Reference Date | — |
| 6 | Period Over Period Timeframe | — |
| 7 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- "Widget data should show :
- Dimensions - Period Over Period Period Name
- Measures - Alerts #Objects, Reference Period, Difference, Previous Period  "

## Notes

Migrated from TestRail C2464712. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
