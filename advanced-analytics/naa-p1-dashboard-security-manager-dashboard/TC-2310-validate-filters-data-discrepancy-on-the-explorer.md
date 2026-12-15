---
schema_version: 1
id: TC-2310
title: 'Validate Filters Data Discrepancy on the explorer of Categories &amp; Activity Risk Level Currently
  Allowed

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
  - C2462735
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Categories &amp; Activity Risk Level Currently Allowed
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
| 2 | Update the values on the filter: | Dimensions: Applications Events Category, Default Allow, Activity Risk |
| 3 | Page Events Event Date | Measures - Application Events #Events |
| 4 | Custom Fields Default Allow | — |
| 5 | Ápplication Events Activity | — |
| 6 | Ápplication Events Category | — |
| 7 | Ápplication Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions: Applications Events Category, Default Allow, Activity Risk
- Measures - Application Events #Events

## Notes

Migrated from TestRail C2462735. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
