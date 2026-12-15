---
schema_version: 1
id: TC-1816
title: 'Validate Filters on the explorer of Top 20 User Groups with High AI Usage

  widget'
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
  - C2461998
  jira: []
---

## Objective

Validate Filters on the explorer of Top 20 User Groups with High AI Usage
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
| 2 | Update the values on the filter: | Dimensions - User Group |
| 3 | Application Events Event Date | Calculations - percentage of Users accessing AI apps |
| 4 | Application Events Access Method | Measures - Users, AI Users, |
| 5 | Application Events Application | — |
| 6 | Application Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - User Group
- Calculations - percentage of Users accessing AI apps
- Measures - Users, AI Users,

## Notes

Migrated from TestRail C2461998. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
