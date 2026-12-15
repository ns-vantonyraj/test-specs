---
schema_version: 1
id: TC-2896
title: Validate Filters on Trend of Bytes Downloaded by Application Score (CCL)   widget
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
  - C2463945
  jira: []
---

## Objective

Validate Filters on Trend of Bytes Downloaded by Application Score (CCL)   widget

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
| 2 | Update the values on the filter: | Measures - Page Events Sum - Bytes Downloaded |
| 3 | Page Events Event Date | Dimensions - Page Events CCL |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum - Bytes Downloaded
- Dimensions - Page Events CCL

## Notes

Migrated from TestRail C2463945. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
