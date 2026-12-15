---
schema_version: 1
id: TC-2883
title: Validate Data Discrepancy on Source to Destination Country by Application and Policy  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463932
  jira: []
---

## Objective

Validate Data Discrepancy on Source to Destination Country by Application and Policy  widget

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
| 2 | On the widget click the hamburger button | Measures - Alerts |
| 3 | Click on Explore Data from here option | Dimensions - Alerts Source Country ,Formatted Soure Country ,Alerts Application , Formatted Application Name ,Alerts Policy Name , Formatted Policy Name, Alerts Destination Country , Formatted Destination Country |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Alerts
- Dimensions - Alerts Source Country ,Formatted Soure Country ,Alerts Application , Formatted Application Name ,Alerts Policy Name , Formatted Policy Name, Alerts Destination Country , Formatted Destination Country

## Notes

Migrated from TestRail C2463932. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
