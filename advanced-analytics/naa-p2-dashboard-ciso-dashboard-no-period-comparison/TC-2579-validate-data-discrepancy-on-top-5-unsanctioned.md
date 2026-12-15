---
schema_version: 1
id: TC-2579
title: Validate Data Discrepancy on Top 5 Unsanctioned Applications widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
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
  - C2463628
  jira: []
---

## Objective

Validate Data Discrepancy on Top 5 Unsanctioned Applications widget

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
| 2 | On the widget click the hamburger button | Measures - Page Events Application |
| 3 | Click on Explore Data from here option | Dimensions- Page Events Sum - Bytes Uploaded ,Page Events Sum- Bytes Downloaded ,Page Events Sum - Total Bytes (GB) |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Application
- Dimensions- Page Events Sum - Bytes Uploaded ,Page Events Sum- Bytes Downloaded ,Page Events Sum - Total Bytes (GB)

## Notes

Migrated from TestRail C2463628. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
