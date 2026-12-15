---
schema_version: 1
id: TC-1863
title: "Validate Data Discrepancy on Top Countries by Bytes Uploaded\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462112
  jira: []
---

## Objective

Validate Data Discrepancy on Top Countries by Bytes Uploaded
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
| 2 | On the widget click the hamburger button | Dimensions - Page Events Source Country |
| 3 | Click on Explore Data from here option | Measures - Page Events Sum - Bytes Downloaded |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Source Country
- Measures - Page Events Sum - Bytes Downloaded

## Notes

Migrated from TestRail C2462112. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
