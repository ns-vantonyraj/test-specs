---
schema_version: 1
id: TC-2761
title: Validate Data Discrepancy on Most Used Cloud Storage  widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463810
  jira: []
---

## Objective

Validate Data Discrepancy on Most Used Cloud Storage  widget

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
| 2 | On the widget click the hamburger button | Measures -  Application Events #Events |
| 3 | Click on Explore Data from here option | Dimensions - Shortened App |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -  Application Events #Events
- Dimensions - Shortened App

## Notes

Migrated from TestRail C2463810. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
