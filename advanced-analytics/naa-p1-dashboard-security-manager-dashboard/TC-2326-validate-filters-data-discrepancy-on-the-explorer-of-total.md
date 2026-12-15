---
schema_version: 1
id: TC-2326
title: 'Validate Filters Data Discrepancy on the explorer of Total Downloaded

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
  - C2462751
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Total Downloaded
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
| 2 | Update the values on the filter: | Measures - Applications Event Sum - File Size (GB) |
| 3 | Applications Event Date | — |
| 4 | Applications Event Activity | — |
| 5 | Applications Event Category | — |

## Expected Results

- Widget data should show :
- Measures - Applications Event Sum - File Size (GB)

## Notes

Migrated from TestRail C2462751. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
