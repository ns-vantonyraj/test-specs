---
schema_version: 1
id: TC-3089
title: Validate Data Discrepancy on IaaS CSA Alerts widget
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS CSA Dashboard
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
  - C2464139
  jira: []
---

## Objective

Validate Data Discrepancy on IaaS CSA Alerts widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Event Date, Alerts CSA Account ID, Alerts CSA Account Name, Alerts CSA Asset Tags, Alerts CSA Profile Name , Alerts CSA Region Name |
| 3 | Click on Explore Data from here option | Alerts CSA Resource Category ,Alerts CSA Severity, Alerts Object Name, Alerts Alert Type ,Alerts Application, Alerts Alert Name, Alerts Application Instance ID, Alerts Application Instance Name |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Event Date, Alerts CSA Account ID, Alerts CSA Account Name, Alerts CSA Asset Tags, Alerts CSA Profile Name , Alerts CSA Region Name
- Alerts CSA Resource Category ,Alerts CSA Severity, Alerts Object Name, Alerts Alert Type ,Alerts Application, Alerts Alert Name, Alerts Application Instance ID, Alerts Application Instance Name

## Notes

Migrated from TestRail C2464139. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS CSA Dashboard.
