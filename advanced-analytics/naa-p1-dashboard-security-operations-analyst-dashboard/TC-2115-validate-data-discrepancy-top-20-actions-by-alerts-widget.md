---
schema_version: 1
id: TC-2115
title: "Validate Data Discrepancy Top 20 Actions by # Alerts\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Security Operations Analyst_Dashboard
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
  - C2462422
  jira: []
---

## Objective

Validate Data Discrepancy Top 20 Actions by # Alerts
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Access Method, API Connector, Client, Endpoint, GRE , Inline, IPSec, mcafee, Total |
| 3 | Click on Explore Data from here option | Measures - Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Access Method, API Connector, Client, Endpoint, GRE , Inline, IPSec, mcafee, Total
- Measures - Alerts

## Notes

Migrated from TestRail C2462422. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Operations Analyst_Dashboard.
