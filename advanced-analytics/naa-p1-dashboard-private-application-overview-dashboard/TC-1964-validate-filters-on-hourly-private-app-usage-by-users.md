---
schema_version: 1
id: TC-1964
title: 'Validate Filters on Hourly Private App Usage by #Users, Events and Total Widget'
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
  - C2462224
  jira: []
---

## Objective

Validate Filters on Hourly Private App Usage by #Users, Events and Total Widget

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
| 2 | Update the values on the filter: | Dimensions - Event Hour of Day, Publisher CN |
| 3 | Network Events Event Date Required | Measures - Events, Users, Sum - Bytes Downloaded, Sum - Bytes Uploaded |
| 4 | Network Events Traffic Type | Calculations - Total Bytes (MB) |

## Expected Results

- Widget data should show :
- Dimensions - Event Hour of Day, Publisher CN
- Measures - Events, Users, Sum - Bytes Downloaded, Sum - Bytes Uploaded
- Calculations - Total Bytes (MB)

## Notes

Migrated from TestRail C2462224. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
