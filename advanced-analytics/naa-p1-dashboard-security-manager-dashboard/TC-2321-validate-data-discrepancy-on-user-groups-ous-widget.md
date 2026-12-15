---
schema_version: 1
id: TC-2321
title: 'Validate Data Discrepancy on User Groups/OUs

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Manager-Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462746
  jira: []
---

## Objective

Validate Data Discrepancy on User Groups/OUs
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Alerts User Group |
| 3 | Click on Explore Data from here option | Measures - # of Groups |
| 4 | Validate data | Calculations - Total Groups |

## Expected Results

- Widget data should show :
- Dimensions - Alerts User Group
- Measures - # of Groups
- Calculations - Total Groups

## Notes

Migrated from TestRail C2462746. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
