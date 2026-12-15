---
schema_version: 1
id: TC-1987
title: "Validate Data Discrepancy on Top 15 Categories by # of Malicious Site Alerts\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Security Leader-Dashboard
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
  - C2462247
  jira: []
---

## Objective

Validate Data Discrepancy on Top 15 Categories by # of Malicious Site Alerts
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Malware Type, Malware, Trojan, Virus, Null |
| 3 | Click on Explore Data from here option | Measures - Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Malware Type, Malware, Trojan, Virus, Null
- Measures - Alerts

## Notes

Migrated from TestRail C2462247. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Leader-Dashboard.
