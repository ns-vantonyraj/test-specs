---
schema_version: 1
id: TC-2914
title: Validate Filters on Alerts by Action Taken widget
product: Advanced Analytics
feature: NAA P2 Dashboard Transaction Events Insights Dashboard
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
  - C2463963
  jira: []
---

## Objective

Validate Filters on Alerts by Action Taken widget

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
| 2 | Update the values on the filter: | Measures - Transaction Events #Events |
| 3 | Transaction Events Event Date | 2.Dimensions - Transaction Event Alert Type ,Action taken |
| 4 | Transaction Events Alert Name | — |
| 5 | Transaction Events Application | — |
| 6 | Transaction Events User | — |

## Expected Results

- Widget data should show :
- Measures - Transaction Events #Events
- 2.Dimensions - Transaction Event Alert Type ,Action taken

## Notes

Migrated from TestRail C2463963. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Transaction Events Insights Dashboard.
