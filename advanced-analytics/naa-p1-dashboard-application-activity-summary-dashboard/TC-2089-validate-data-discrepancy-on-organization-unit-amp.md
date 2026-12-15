---
schema_version: 1
id: TC-2089
title: Validate Data Discrepancy on Organization Unit &amp; Application Instance by Total Size of Files
  widget
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462396
  jira: []
---

## Objective

Validate Data Discrepancy on Organization Unit &amp; Application Instance by Total Size of Files widget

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
| 2 | On the widget click the hamburger button | Dimension - User, Organization Unit Level1 |
| 3 | Click on Explore Data from here option | Measures - Events, Objects, Sum-File Size, Total Size of Files Uploaded, Total Size of Files Downloaded |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimension - User, Organization Unit Level1
- Measures - Events, Objects, Sum-File Size, Total Size of Files Uploaded, Total Size of Files Downloaded

## Notes

Migrated from TestRail C2462396. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
