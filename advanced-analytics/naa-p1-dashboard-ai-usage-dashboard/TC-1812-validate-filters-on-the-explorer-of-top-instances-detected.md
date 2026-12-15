---
schema_version: 1
id: TC-1812
title: 'Validate Filters on the explorer of Top Instances Detected: App|Instance|Activity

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
  - C2461994
  jira: []
---

## Objective

Validate Filters on the explorer of Top Instances Detected: App|Instance|Activity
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
| 2 | Update the values on the filter: | Dimensions - Application, Instance ID, Activity Action |
| 3 | Application Events Event Date | Measures - Events |
| 4 | Application Events Other Category | — |
| 5 | Application Events Application Instance ID | — |
| 6 | Application Events Application | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Instance ID, Activity Action
- Measures - Events

## Notes

Migrated from TestRail C2461994. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
