---
schema_version: 1
id: TC-1729
title: Validate Filters on the explorer of Risky Application & Traffic Details widget
product: Advanced Analytics
feature: NAA P2 Dashboard Application Category Dashboard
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
  - C2457922
  jira: []
---

## Objective

Validate Filters on the explorer of Risky Application & Traffic Details widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Category, Application Events Applications, Application Events Applications Instance ID, Application Events Instance Tags, Application Events Activity, Application Events User,Application Events Sanctioned (Yes/No), Application Events CCl |
| 3 | Event Date: Last 90 Days | Measures - Application Event Sum - File Size |
| 4 | Category : Cloud Storage | — |
| 5 | Managed Apps (Yes / No) : Yes | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Category, Application Events Applications, Application Events Applications Instance ID, Application Events Instance Tags, Application Events Activity, Application Events User,Application Events Sanctioned (Yes/No), Application Events CCl
- Measures - Application Event Sum - File Size

## Notes

Migrated from TestRail C2457922. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
