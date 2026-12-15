---
schema_version: 1
id: TC-3325
title: Validate Filters on explorer of Recent Events widget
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
  - C2464545
  jira: []
---

## Objective

Validate Filters on explorer of Recent Events widget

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
| 2 | Update the values on the filter: | Dimensions - Transaction Events Event Timestamp, Transaction Events Transaction ID, Transaction Events User, Transaction Events Domain, Transaction Events URI, Transaction Events Site, Transaction Events Source IP, Transaction Events Alert Name, Transaction Events Action |
| 3 | Transaction Events Event Date | Calculations - Alert Name, Action Taken |
| 4 | Transaction Events Domain | — |
| 5 | Transaction Events URI | — |
| 6 | Transaction Events Request Content Header | — |
| 7 | Transaction Events Transaction ID | — |
| 8 | Transaction Events Alert Type | — |
| 9 | Transaction Events Alert Name | — |
| 10 | Transaction Events User | — |
| 11 | Transaction Events Action Taken (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Event Timestamp, Transaction Events Transaction ID, Transaction Events User, Transaction Events Domain, Transaction Events URI, Transaction Events Site, Transaction Events Source IP, Transaction Events Alert Name, Transaction Events Action
- Calculations - Alert Name, Action Taken

## Notes

Migrated from TestRail C2464545. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Transaction Events Investigation - correct.
