---
schema_version: 1
id: TC-2215
title: 'Validate Data Discrepancy on Users Affected

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: deprecated
deprecated:
  reason: 'duplicate of TC-2161'
  since: '2026-12-15'
  superseded_by: TC-2161
automation:
  test_refs: []
traceability:
  covers:
  - C2462631
  jira: []
---

## Objective

Validate Data Discrepancy on Users Affected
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
| 2 | On the widget click the hamburger button | Measures : Distinct Users |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures : Distinct Users

## Notes

Migrated from TestRail C2462631. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
