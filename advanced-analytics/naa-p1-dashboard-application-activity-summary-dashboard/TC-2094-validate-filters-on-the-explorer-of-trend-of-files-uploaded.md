---
schema_version: 1
id: TC-2094
title: Validate Filters on the explorer of  Trend of Files Uploaded/Downloaded widget
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462401
  jira: []
---

## Objective

Validate Filters on the explorer of  Trend of Files Uploaded/Downloaded widget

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
| 2 | Update the values on the filter: | Dimension - Event Week |
| 3 | Application Events Events Date | Measures - Upload File Sizes, Download File Sizes |
| 4 | Application Events Application | — |
| 5 | Application Events Sanctioned (Yes / No) | — |
| 6 | Application Events Organization Unit Level1 | — |

## Expected Results

- Widget data should show :
- Dimension - Event Week
- Measures - Upload File Sizes, Download File Sizes

## Notes

Migrated from TestRail C2462401. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
