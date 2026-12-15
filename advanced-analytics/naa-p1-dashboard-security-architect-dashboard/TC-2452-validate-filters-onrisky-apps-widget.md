---
schema_version: 1
id: TC-2452
title: Validate Filters onRisky Apps widget
product: Advanced Analytics
feature: NAA P1 Dashboard Security Architect Dashboard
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
  - C2462878
  jira: []
---

## Objective

Validate Filters onRisky Apps widget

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
| 2 | Update the values on the filter: | Measures - Page Events # Applications, RiskyAppsCounts |
| 3 | Page Events Event Date | Calculations- %RiskyApps |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events Access Method | — |

## Expected Results

- Widget data should show :
- Measures - Page Events # Applications, RiskyAppsCounts
- Calculations- %RiskyApps

## Notes

Migrated from TestRail C2462878. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Architect Dashboard.
