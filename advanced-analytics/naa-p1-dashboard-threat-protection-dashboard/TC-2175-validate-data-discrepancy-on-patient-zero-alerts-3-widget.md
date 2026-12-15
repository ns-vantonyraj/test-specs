---
schema_version: 1
id: TC-2175
title: 'Validate Data Discrepancy on Patient Zero Alerts 3

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462591
  jira: []
---

## Objective

Validate Data Discrepancy on Patient Zero Alerts 3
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
| 2 | On the widget click the hamburger button | Dimensions: Alerts Malware File MD5,Alerts Users, Alerts Hostname, Alerts File Type, Alerts Access Method, Alerts Action |
| 3 | Click on Explore Data from here option | Measures - Names |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Malware File MD5,Alerts Users, Alerts Hostname, Alerts File Type, Alerts Access Method, Alerts Action
- Measures - Names

## Notes

Migrated from TestRail C2462591. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
