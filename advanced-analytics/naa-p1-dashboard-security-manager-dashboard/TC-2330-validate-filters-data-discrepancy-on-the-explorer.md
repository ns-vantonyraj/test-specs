---
schema_version: 1
id: TC-2330
title: 'Validate Filters Data Discrepancy on the explorer of Traffic Bypassed (#Events)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Manager-Dashboard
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
  - C2462755
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Traffic Bypassed (#Events)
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
| 2 | Update the values on the filter: | Dimensions: Page Events SSL Decrypt Policy (Yes/No), Page Events ByPass Traffic(Yes/No) |
| 3 | Page Events Event Date | Measures - Page Events #Events |
| 4 | Page Events SSL Decrypt Policy (Yes / No) | — |
| 5 | Page Events Bypass Traffic (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events SSL Decrypt Policy (Yes/No), Page Events ByPass Traffic(Yes/No)
- Measures - Page Events #Events

## Notes

Migrated from TestRail C2462755. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
