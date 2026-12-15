---
schema_version: 1
id: TC-2894
title: Validate Filters on Trend of Bytes Uploaded by Application Score (CCL)   widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2463943
  jira: []
---

## Objective

Validate Filters on Trend of Bytes Uploaded by Application Score (CCL)   widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Measures - Page Events Sum - Bytes Uploaded |
| 3 | Page Events Event Date | Dimensions - Page Events CCL |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum - Bytes Uploaded
- Dimensions - Page Events CCL

## Notes

Migrated from TestRail C2463943. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
