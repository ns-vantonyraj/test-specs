---
schema_version: 1
id: TC-2844
title: Validate Filters on the explorer of Top 20 Categories with Malsite Violations widget
product: Advanced Analytics
feature: NAA P2 Dashboard Security Operations Dashboard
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
  - C2463893
  jira: []
---

## Objective

Validate Filters on the explorer of Top 20 Categories with Malsite Violations widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Malsite Category |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Malsite Category
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2463893. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
