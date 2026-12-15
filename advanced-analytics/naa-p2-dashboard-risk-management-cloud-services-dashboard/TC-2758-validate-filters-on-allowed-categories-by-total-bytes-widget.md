---
schema_version: 1
id: TC-2758
title: Validate Filters on Allowed Categories by Total Bytes  widget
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
  - C2463807
  jira: []
---

## Objective

Validate Filters on Allowed Categories by Total Bytes  widget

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
| 2 | Update the values on the filter: | Measures - Page Events Sum - Total Bytes |
| 3 | Page Events Event Date | Dimensions - Page Events Category |
| 4 | Page Events Category | Calculations - Category , Sum - Total Bytes |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum - Total Bytes
- Dimensions - Page Events Category
- Calculations - Category , Sum - Total Bytes

## Notes

Migrated from TestRail C2463807. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
