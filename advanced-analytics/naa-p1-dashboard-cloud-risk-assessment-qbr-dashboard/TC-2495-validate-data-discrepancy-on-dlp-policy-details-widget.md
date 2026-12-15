---
schema_version: 1
id: TC-2495
title: Validate Data Discrepancy on DLP Policy Details widget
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
  - C2462921
  jira: []
---

## Objective

Validate Data Discrepancy on DLP Policy Details widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application, Application Instance ID, DLP Rule Severity, Access Method, Activity, Action, Policy Name |
| 3 | Click on Explore Data from here option | Measures - Alerts, Objects |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Application Instance ID, DLP Rule Severity, Access Method, Activity, Action, Policy Name
- Measures - Alerts, Objects

## Notes

Migrated from TestRail C2462921. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
