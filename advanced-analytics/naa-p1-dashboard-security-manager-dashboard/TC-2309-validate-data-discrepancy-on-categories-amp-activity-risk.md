---
schema_version: 1
id: TC-2309
title: 'Validate Data Discrepancy on Categories &amp; Activity Risk Level Currently Allowed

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
  - C2462734
  jira: []
---

## Objective

Validate Data Discrepancy on Categories &amp; Activity Risk Level Currently Allowed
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
| 2 | On the widget click the hamburger button | Dimensions: Applications Events Category, Default Allow, Activity Risk |
| 3 | Click on Explore Data from here option | Measures - Application Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Applications Events Category, Default Allow, Activity Risk
- Measures - Application Events #Events

## Notes

Migrated from TestRail C2462734. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
