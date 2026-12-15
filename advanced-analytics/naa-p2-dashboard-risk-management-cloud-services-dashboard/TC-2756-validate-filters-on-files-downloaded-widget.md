---
schema_version: 1
id: TC-2756
title: Validate Filters on Files Downloaded  widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463805
  jira: []
---

## Objective

Validate Filters on Files Downloaded  widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures -Applications Events Sum- File Size(GB),Count of Md5 |

## Expected Results

- Widget data should show :
- Measures -Applications Events Sum- File Size(GB),Count of Md5

## Notes

Migrated from TestRail C2463805. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
