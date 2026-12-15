---
schema_version: 1
id: TC-1935
title: Validate Data Discrepancy on Downloaded (GB) Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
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
  - C2462195
  jira: []
---

## Objective

Validate Data Discrepancy on Downloaded (GB) Widget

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
| 2 | On the widget click the hamburger button | Dimensions-  Bytes Downloaded, Downloaded |
| 3 | Click on Explore Data from here option | Measures - Total Bytes Uploaded |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions-  Bytes Downloaded, Downloaded
- Measures - Total Bytes Uploaded

## Notes

Migrated from TestRail C2462195. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
