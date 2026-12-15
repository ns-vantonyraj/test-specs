---
schema_version: 1
id: TC-2885
title: Validate Data Discrepancy on Destination Countries with Critical &amp; High DLP Alerts  widget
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
  - C2463934
  jira: []
---

## Objective

Validate Data Discrepancy on Destination Countries with Critical &amp; High DLP Alerts  widget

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
| 3 | Click on Explore Data from here option | Dimensions - Alerts  Destination Country,Alerts DLP Rule Severity |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Alerts
- Dimensions - Alerts  Destination Country,Alerts DLP Rule Severity

## Notes

Migrated from TestRail C2463934. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
