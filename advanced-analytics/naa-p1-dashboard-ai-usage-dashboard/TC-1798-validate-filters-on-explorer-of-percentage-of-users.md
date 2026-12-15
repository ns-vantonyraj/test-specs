---
schema_version: 1
id: TC-1798
title: "Validate Filters on explorer of Percentage of Users Querying AI Apps\n widget"
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2461980
  jira: []
---

## Objective

Validate Filters on explorer of Percentage of Users Querying AI Apps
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
| 2 | Update the values on the filter: | Dimensions - Percentage of users accessing AI apps |
| 3 | Application Events Event Date | Measures - Users,AI Users |
| 4 | Application Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Percentage of users accessing AI apps
- Measures - Users,AI Users

## Notes

Migrated from TestRail C2461980. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
