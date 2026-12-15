---
schema_version: 1
id: TC-3288
title: Validate Data Discrepancy on Top Blocks by Destination IP widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Firewall Discovery Dashboard - correct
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
  - C2464508
  jira: []
---

## Objective

Validate Data Discrepancy on Top Blocks by Destination IP widget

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
| 2 | On the widget click the hamburger button | Dimensions - Cloud Firewall Events Destination IP, Cloud Firewall Events Policy Name |
| 3 | Click on Explore Data from here option | Measures - Cloud Firewall Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Cloud Firewall Events Destination IP, Cloud Firewall Events Policy Name
- Measures - Cloud Firewall Events #Events

## Notes

Migrated from TestRail C2464508. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Firewall Discovery Dashboard - correct.
