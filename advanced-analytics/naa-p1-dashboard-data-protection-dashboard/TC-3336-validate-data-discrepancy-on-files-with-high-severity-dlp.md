---
schema_version: 1
id: TC-3336
title: Validate Data Discrepancy on Files with High Severity DLP Violations this period widget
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
  - C2464701
  jira: []
---

## Objective

Validate Data Discrepancy on Files with High Severity DLP Violations this period widget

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
| 2 | On the widget click the hamburger button | Dimensions - Period Over Period Period Name |
| 3 | Click on Explore Data from here option | Measures - Alerts #Objects, Reference Period, Difference, Previous Period |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Period Name
- Measures - Alerts #Objects, Reference Period, Difference, Previous Period

## Notes

Migrated from TestRail C2464701. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
