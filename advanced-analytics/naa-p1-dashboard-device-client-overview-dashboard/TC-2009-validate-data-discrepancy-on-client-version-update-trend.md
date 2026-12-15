---
schema_version: 1
id: TC-2009
title: Validate Data Discrepancy on Client Version Update Trend Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Device Client Overview-Dashboard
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
  - C2462269
  jira: []
---

## Objective

Validate Data Discrepancy on Client Version Update Trend Widget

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
| 2 | On the widget click the hamburger button | Dimensions-  Client Version (Major Release) General, Client Version Update Date - Historical Data |
| 3 | Click on Explore Data from here option | Measures - Hostnames |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions-  Client Version (Major Release) General, Client Version Update Date - Historical Data
- Measures - Hostnames

## Notes

Migrated from TestRail C2462269. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
