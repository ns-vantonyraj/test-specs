---
schema_version: 1
id: TC-1735
title: Validate Filters on Sensitive Data Movement to Unmanaged Applications widget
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
  - C2457928
  jira: []
---

## Objective

Validate Filters on Sensitive Data Movement to Unmanaged Applications widget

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
| 2 | Update the values on the filter: | Dimensions - Alert Applications, Pivot Ranks |
| 3 | Event Date: Last 90 Days | Measures - Application Event Sum - File Size |
| 4 | Category : Cloud Storage | — |
| 5 | Managed Apps (Yes / No) : Yes | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Applications, Pivot Ranks
- Measures - Application Event Sum - File Size

## Notes

Migrated from TestRail C2457928. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
