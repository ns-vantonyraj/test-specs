---
schema_version: 1
id: TC-3317
title: Validate Filters on explorer of Top Policy Alerts widget
product: Advanced Analytics
feature: NAA P1 Dashboard Transaction Events Investigation - correct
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
  - C2464537
  jira: []
---

## Objective

Validate Filters on explorer of Top Policy Alerts widget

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
| 2 | Update the values on the filter: | Dimensions - Transaction Events Policy Name |
| 3 | Transaction Events Event Date | Measures - Transaction Events #Events |
| 4 | Transaction Events Policy Name | — |
| 5 | Transaction Events Domain | — |
| 6 | Transaction Events URI | — |
| 7 | Transaction Events Request Content Header | — |
| 8 | Transaction Events Transaction ID | — |
| 9 | Transaction Events Alert Type | — |
| 10 | Transaction Events Alert Name | — |
| 11 | Transaction Events User | — |
| 12 | Transaction Events Action Taken (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Policy Name
- Measures - Transaction Events #Events

## Notes

Migrated from TestRail C2464537. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Transaction Events Investigation - correct.
