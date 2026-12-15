---
schema_version: 1
id: TC-2322
title: 'Validate Filters Data Discrepancy on the explorer of User Groups/OUs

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
  - C2462747
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of User Groups/OUs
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
| 2 | Update the values on the filter: | Dimensions - Alerts User Group |
| 3 | Álerts Event Date | Measures - # of Groups |
| 4 | Álerts User Group | Calculations - Total Groups |

## Expected Results

- Widget data should show :
- Dimensions - Alerts User Group
- Measures - # of Groups
- Calculations - Total Groups

## Notes

Migrated from TestRail C2462747. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
