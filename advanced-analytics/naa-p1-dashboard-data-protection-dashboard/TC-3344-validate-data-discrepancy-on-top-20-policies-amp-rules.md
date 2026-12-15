---
schema_version: 1
id: TC-3344
title: 'Validate Data Discrepancy on Top 20 Policies &amp; Rules with DLP Violations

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
  - C2464709
  jira: []
---

## Objective

Validate Data Discrepancy on Top 20 Policies &amp; Rules with DLP Violations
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Action |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts, Alerts #Objects |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Action
- Measures - Alerts #Alerts, Alerts #Objects

## Notes

Migrated from TestRail C2464709. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
