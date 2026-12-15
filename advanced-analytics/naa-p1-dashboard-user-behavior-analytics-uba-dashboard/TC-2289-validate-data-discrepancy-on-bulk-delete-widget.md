---
schema_version: 1
id: TC-2289
title: 'Validate Data Discrepancy on Bulk Delete

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard User Behavior Analytics (UBA) Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462713
  jira: []
---

## Objective

Validate Data Discrepancy on Bulk Delete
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions: Alerts Event Date, Alerts User, Alerts Application, Alerts Application Instance ID |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Event Date, Alerts User, Alerts Application, Alerts Application Instance ID
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2462713. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
