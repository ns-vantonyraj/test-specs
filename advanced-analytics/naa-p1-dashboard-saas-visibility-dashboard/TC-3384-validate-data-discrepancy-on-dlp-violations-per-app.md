---
schema_version: 1
id: TC-3384
title: Validate Data Discrepancy on DLP Violations per App Instance widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464780
  jira: []
---

## Objective

Validate Data Discrepancy on DLP Violations per App Instance widget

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
| 2 | On the widget click the hamburger button | Dimensions - Álerts DLP Profile, Álerts Application, Álerts Application Instance ID |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Álerts DLP Profile, Álerts Application, Álerts Application Instance ID
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464780. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
