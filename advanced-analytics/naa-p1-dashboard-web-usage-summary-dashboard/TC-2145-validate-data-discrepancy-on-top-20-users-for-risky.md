---
schema_version: 1
id: TC-2145
title: 'Validate Data Discrepancy on Top 20 Users for Risky Categories

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Web Usage Summary-Dashboard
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
  - C2462561
  jira: []
---

## Objective

Validate Data Discrepancy on Top 20 Users for Risky Categories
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
| 2 | On the widget click the hamburger button | Dimensions - Page Events User, Page Events Category, Page Events Site, Page Events Bytes Uploaded, Page Events Bytes Downloaded, Page Events Total Bytes |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User, Page Events Category, Page Events Site, Page Events Bytes Uploaded, Page Events Bytes Downloaded, Page Events Total Bytes

## Notes

Migrated from TestRail C2462561. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Usage Summary-Dashboard.
