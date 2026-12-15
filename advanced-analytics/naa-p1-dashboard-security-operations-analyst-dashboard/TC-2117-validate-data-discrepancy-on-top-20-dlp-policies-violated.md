---
schema_version: 1
id: TC-2117
title: 'Validate Data Discrepancy on Top 20 DLP Policies Violated

  widget'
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
  - C2462424
  jira: []
---

## Objective

Validate Data Discrepancy on Top 20 DLP Policies Violated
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
| 2 | On the widget click the hamburger button | 1,Dimensions: Alerts Policy Name, Alerts Action |
| 3 | Click on Explore Data from here option | Measures - Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- 1,Dimensions: Alerts Policy Name, Alerts Action
- Measures - Alerts

## Notes

Migrated from TestRail C2462424. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Operations Analyst_Dashboard.
