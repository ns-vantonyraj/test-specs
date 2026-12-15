---
schema_version: 1
id: TC-1830
title: 'Validate Filters on the explorer of Top AI Domains (Transactions Data)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2462012
  jira: []
---

## Objective

Validate Filters on the explorer of Top AI Domains (Transactions Data)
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
| 2 | Update the values on the filter: | Dimensions - Transaction Application, Transaction Events Domain, Transaction Events Referer |
| 3 | Transaction Events Event Date | Measures - Transaction Events Users,Transaction Events Events, Transaction Events Sum - Bytes Uploaded (KB), Transaction Events Sum - Bytes Uloaded (KB) |
| 4 | Transaction Events Application | — |
| 5 | Transaction Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Application, Transaction Events Domain, Transaction Events Referer
- Measures - Transaction Events Users,Transaction Events Events, Transaction Events Sum - Bytes Uploaded (KB), Transaction Events Sum - Bytes Uloaded (KB)

## Notes

Migrated from TestRail C2462012. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
