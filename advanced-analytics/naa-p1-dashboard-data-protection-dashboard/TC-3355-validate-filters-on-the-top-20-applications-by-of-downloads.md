---
schema_version: 1
id: TC-3355
title: 'Validate Filters on the Top 20 Applications by # of Downloads widget'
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
  - C2464720
  jira: []
---

## Objective

Validate Filters on the Top 20 Applications by # of Downloads widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Applications, Application Events Applications Instance ID |
| 3 | Application Events Activity | Measures - Application Events #Events |
| 4 | Application Events Event Date | — |
| 5 | Application Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Applications, Application Events Applications Instance ID
- Measures - Application Events #Events

## Notes

Migrated from TestRail C2464720. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
