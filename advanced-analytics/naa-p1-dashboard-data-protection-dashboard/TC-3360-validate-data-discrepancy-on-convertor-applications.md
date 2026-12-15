---
schema_version: 1
id: TC-3360
title: "Validate Data Discrepancy on Convertor Applications with Data Owned by Vendor \nwidget"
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
  - C2464725
  jira: []
---

## Objective

Validate Data Discrepancy on Convertor Applications with Data Owned by Vendor 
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
| 1 | Verify the visual data on the widget | "Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Page Events Applications |
| 3 | Click on Explore Data from here option | Measures - Page Events #Users,  Page Events #Sessions, page Events Sum - Bytes Downloaded, page Events Sum - Bytes Uploaded, page Events Sum - Total Bytes |
| 4 | Validate data | — |

## Expected Results

- "Widget data should show :
- Dimensions - Page Events Applications
- Measures - Page Events #Users,  Page Events #Sessions, page Events Sum - Bytes Downloaded, page Events Sum - Bytes Uploaded, page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2464725. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
