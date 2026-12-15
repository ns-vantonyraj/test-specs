---
schema_version: 1
id: TC-1930
title: Validate Filters on Private Access Publisher Usage by Bytes Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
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
  - C2462190
  jira: []
---

## Objective

Validate Filters on Private Access Publisher Usage by Bytes Widget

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
| 2 | Update the values on the filter: | Dimensions - User, Publisher CN, Policy Name, Destination Host |
| 3 | Network Events Event Date Required | Measures - Sum Bytes Downloaded, Sum Bytes Uploaded |
| 4 | Network Events Publisher CN | Calculations - Total Bytes |
| 5 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - User, Publisher CN, Policy Name, Destination Host
- Measures - Sum Bytes Downloaded, Sum Bytes Uploaded
- Calculations - Total Bytes

## Notes

Migrated from TestRail C2462190. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
