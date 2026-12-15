---
schema_version: 1
id: TC-3173
title: Validate Filters on explorer of Users Triggering Alerts This Month widget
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
  - C2464393
  jira: []
---

## Objective

Validate Filters on explorer of Users Triggering Alerts This Month widget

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
| 2 | Update the values on the filter: | Dimensions - Period Over Period Name |
| 3 | Alerts Event Date | Measures - Alerts #Alerts , Alerts #Users |
| 4 | Period Over Period Reference Date | Calculations- Reference Period, Difference, Previous Period |
| 5 | Period Over Period Timeframe | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Name
- Measures - Alerts #Alerts , Alerts #Users
- Calculations- Reference Period, Difference, Previous Period

## Notes

Migrated from TestRail C2464393. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
