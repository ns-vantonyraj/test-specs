---
schema_version: 1
id: TC-1950
title: Validate Filters on Top Private Apps by Total Bytes widget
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
  - C2462210
  jira: []
---

## Objective

Validate Filters on Top Private Apps by Total Bytes widget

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
| 2 | Update the values on the filter: | Dimensions - Application, Destination Host |
| 3 | Network Events Event Date Required | Measures - Sum Bytes Downloaded, Sum Bytes Uploaded |
| 4 | Network Events Traffic Type | Calculations - Total Bytes, Total Bytes (MB) |

## Expected Results

- Widget data should show :
- Dimensions - Application, Destination Host
- Measures - Sum Bytes Downloaded, Sum Bytes Uploaded
- Calculations - Total Bytes, Total Bytes (MB)

## Notes

Migrated from TestRail C2462210. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
