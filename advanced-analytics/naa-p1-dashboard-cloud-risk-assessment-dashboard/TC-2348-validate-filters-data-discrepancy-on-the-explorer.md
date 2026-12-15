---
schema_version: 1
id: TC-2348
title: 'Validate Filters Data Discrepancy on the explorer of Downloads by CCL

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462773
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Downloads by CCL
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
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions: Page Events CCL, |
| 3 | Page Events Event Date | Measures - Page Events Sum - Bytes Downloaded |

## Expected Results

- Widget data should show :
- Dimensions: Page Events CCL,
- Measures - Page Events Sum - Bytes Downloaded

## Notes

Migrated from TestRail C2462773. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
