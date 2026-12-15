---
schema_version: 1
id: TC-3324
title: Validate Data Discrepancy on Recent Events widget
product: Advanced Analytics
feature: NAA P1 Dashboard Transaction Events Investigation - correct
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
  - C2464544
  jira: []
---

## Objective

Validate Data Discrepancy on Recent Events widget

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
| 2 | On the widget click the hamburger button | Dimensions - Transaction Events Event Timestamp, Transaction Events Transaction ID, Transaction Events User, Transaction Events Domain, Transaction Events URI, Transaction Events Site, Transaction Events Source IP, Transaction Events Alert Name, Transaction Events Action |
| 3 | Click on Explore Data from here option | Calculations - Alert Name, Action Taken |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Event Timestamp, Transaction Events Transaction ID, Transaction Events User, Transaction Events Domain, Transaction Events URI, Transaction Events Site, Transaction Events Source IP, Transaction Events Alert Name, Transaction Events Action
- Calculations - Alert Name, Action Taken

## Notes

Migrated from TestRail C2464544. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Transaction Events Investigation - correct.
