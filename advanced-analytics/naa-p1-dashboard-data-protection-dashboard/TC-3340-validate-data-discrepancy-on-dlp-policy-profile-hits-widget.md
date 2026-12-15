---
schema_version: 1
id: TC-3340
title: 'Validate Data Discrepancy on DLP Policy/Profile Hits

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464705
  jira: []
---

## Objective

Validate Data Discrepancy on DLP Policy/Profile Hits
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Source Country, Formatted Source Country, Alerts Policy Name, Alerts DLP Name, Alerts Applications, Alerts Destination Country, Formatted Destination Country |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Source Country, Formatted Source Country, Alerts Policy Name, Alerts DLP Name, Alerts Applications, Alerts Destination Country, Formatted Destination Country
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464705. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
