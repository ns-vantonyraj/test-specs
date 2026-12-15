---
schema_version: 1
id: TC-2477
title: 'Validate Data Discrepancy on To-Do: Applications that may need to be managed Widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462903
  jira: []
---

## Objective

Validate Data Discrepancy on To-Do: Applications that may need to be managed Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application, Application Instance ID, Application Instance Name , Activity |
| 3 | Click on Explore Data from here option | Measures - Sum File Size (MB) |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Application Instance ID, Application Instance Name , Activity
- Measures - Sum File Size (MB)

## Notes

Migrated from TestRail C2462903. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
