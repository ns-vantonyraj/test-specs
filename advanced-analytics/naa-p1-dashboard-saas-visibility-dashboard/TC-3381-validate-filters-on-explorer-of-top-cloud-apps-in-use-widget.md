---
schema_version: 1
id: TC-3381
title: Validate Filters on explorer of Top Cloud Apps in Use  widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464777
  jira: []
---

## Objective

Validate Filters on explorer of Top Cloud Apps in Use  widget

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
| 2 | Update the values on the filter: | Dimension - Page Events Application, Page Events Category |
| 3 | Page Events Event Date | 2.Measures - Page Events #Sessions |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events User | — |
| 6 | Page Events Application | — |
| 7 | Page Events Application | — |

## Expected Results

- Widget data should show :
- Dimension - Page Events Application, Page Events Category
- 2.Measures - Page Events #Sessions

## Notes

Migrated from TestRail C2464777. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
