---
schema_version: 1
id: TC-2638
title: Validate Filters on Top Apps by Total Bytes Transferred widget
product: Advanced Analytics
feature: NAA P2 Dashboard Transaction Events - Activity Summary Dashboard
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
  - C2463687
  jira: []
---

## Objective

Validate Filters on Top Apps by Total Bytes Transferred widget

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
| 2 | Update the values on the filter: | Measures - Transaction Events Sum-Total Bytes (GB) |
| 3 | Transaction Events Event Date | Dimensions - Transaction Events Application, Transaction Events Category |
| 4 | Transaction Events Transaction ID | — |
| 5 | Transaction Events User | — |
| 6 | Transaction Events URI | — |
| 7 | Transaction Events Application | — |
| 8 | Transaction Events Site | — |

## Expected Results

- Widget data should show :
- Measures - Transaction Events Sum-Total Bytes (GB)
- Dimensions - Transaction Events Application, Transaction Events Category

## Notes

Migrated from TestRail C2463687. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Transaction Events - Activity Summary Dashboard.
