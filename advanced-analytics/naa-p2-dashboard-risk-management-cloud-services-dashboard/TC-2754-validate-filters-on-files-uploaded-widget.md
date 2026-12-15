---
schema_version: 1
id: TC-2754
title: Validate Filters on Files Uploaded  widget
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
  - C2463803
  jira: []
---

## Objective

Validate Filters on Files Uploaded  widget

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

Migrated from TestRail C2463803. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
