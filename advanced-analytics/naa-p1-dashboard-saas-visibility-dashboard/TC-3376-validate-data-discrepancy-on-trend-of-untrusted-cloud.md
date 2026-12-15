---
schema_version: 1
id: TC-3376
title: 'Validate Data Discrepancy on Trend of Untrusted Cloud Applications &amp; Total Bytes

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464772
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Untrusted Cloud Applications &amp; Total Bytes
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
| 2 | On the widget click the hamburger button | Dimensions - Page Events Event Week |
| 3 | Click on Explore Data from here option | Measures - Apps With Poor Trust Score, Page Events Sum - Total Bytes, Bytes Counts From Poor Trust Score Apps |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Event Week
- Measures - Apps With Poor Trust Score, Page Events Sum - Total Bytes, Bytes Counts From Poor Trust Score Apps

## Notes

Migrated from TestRail C2464772. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
