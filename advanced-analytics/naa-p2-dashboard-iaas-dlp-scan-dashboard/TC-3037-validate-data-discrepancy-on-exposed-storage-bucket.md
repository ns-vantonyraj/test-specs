---
schema_version: 1
id: TC-3037
title: Validate Data Discrepancy on Exposed Storage Bucket Subtotal Chart widget
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS DLP Scan Dashboard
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
  - C2464087
  jira: []
---

## Objective

Validate Data Discrepancy on Exposed Storage Bucket Subtotal Chart widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts CSA Asset Tags, Alerts CSA Account Name, Alerts Object Name, Alerts Application |
| 3 | Click on Explore Data from here option | Measures -  Alerts #objects |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts CSA Asset Tags, Alerts CSA Account Name, Alerts Object Name, Alerts Application
- Measures -  Alerts #objects

## Notes

Migrated from TestRail C2464087. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS DLP Scan Dashboard.
