---
schema_version: 1
id: TC-2397
title: 'Validate Data Discrepancy on Trend # Users with Bulk Download Alerts Widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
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
  - C2462823
  jira: []
---

## Objective

Validate Data Discrepancy on Trend # Users with Bulk Download Alerts Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Event Date |
| 3 | Click on Explore Data from here option | Measures - Users |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Event Date
- Measures - Users

## Notes

Migrated from TestRail C2462823. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
