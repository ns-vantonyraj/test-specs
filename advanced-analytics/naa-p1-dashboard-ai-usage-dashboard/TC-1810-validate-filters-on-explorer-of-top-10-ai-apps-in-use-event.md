---
schema_version: 1
id: TC-1810
title: Validate Filters on explorer of Top 10 AI Apps in Use (Event &amp; User Count) widget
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
  - C2461992
  jira: []
---

## Objective

Validate Filters on explorer of Top 10 AI Apps in Use (Event &amp; User Count) widget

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
| 2 | Update the values on the filter: | Dimensions - Applications |
| 3 | Application Events Event Date | Measures - Events, Users |
| 4 | Application Events Application | — |
| 5 | Application Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Applications
- Measures - Events, Users

## Notes

Migrated from TestRail C2461992. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
