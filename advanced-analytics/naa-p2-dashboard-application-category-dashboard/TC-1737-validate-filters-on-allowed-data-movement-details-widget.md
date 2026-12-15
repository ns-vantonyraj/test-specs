---
schema_version: 1
id: TC-1737
title: "Validate filters on Allowed Data Movement Details\r\nwidget"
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
  - C2457930
  jira: []
---

## Objective

Validate filters on Allowed Data Movement Details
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
| 2 | Update the values on the filter: | Dimensions - Application Events Category, Application Events Applications,Application Events Activity |
| 3 | Event Date: Last 90 Days | Measures - Application Event Sum - File Size, Application Events User, Application Events Objects |
| 4 | Category : Cloud Storage | — |
| 5 | Managed Apps (Yes / No) : Yes | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Category, Application Events Applications,Application Events Activity
- Measures - Application Event Sum - File Size, Application Events User, Application Events Objects

## Notes

Migrated from TestRail C2457930. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
