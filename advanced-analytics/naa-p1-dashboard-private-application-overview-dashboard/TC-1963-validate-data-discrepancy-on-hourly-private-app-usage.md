---
schema_version: 1
id: TC-1963
title: 'Validate Data Discrepancy on Hourly Private App Usage by #Users, Events and Total widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462223
  jira: []
---

## Objective

Validate Data Discrepancy on Hourly Private App Usage by #Users, Events and Total widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Event Hour of Day, Publisher CN |
| 3 | Click on Explore Data from here option | Measures - Events, Users, Sum - Bytes Downloaded, Sum - Bytes Uploaded |
| 4 | Validate data | Calculations - Total Bytes (MB) |

## Expected Results

- Widget data should show :
- Dimensions - Event Hour of Day, Publisher CN
- Measures - Events, Users, Sum - Bytes Downloaded, Sum - Bytes Uploaded
- Calculations - Total Bytes (MB)

## Notes

Migrated from TestRail C2462223. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
