---
schema_version: 1
id: TC-2632
title: Validate Filters on Top Domains by Bytes Transferred Details widget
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
  - C2463681
  jira: []
---

## Objective

Validate Filters on Top Domains by Bytes Transferred Details widget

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
| 2 | Update the values on the filter: | Measures -  Sum - Total Bytes (MB) , Sum- Bytes Uploaded (MB) , Sum- Bytes Downloaded(MB),Transaction Events #Events |
| 3 | Transaction Events Event Date | Dimensions - Transaction Events Domain |
| 4 | Transaction Events Transaction ID | — |
| 5 | Transaction Events User | — |
| 6 | Transaction Events URI | — |
| 7 | Transaction Events Application | — |
| 8 | Transaction Events Site | — |

## Expected Results

- Widget data should show :
- Measures -  Sum - Total Bytes (MB) , Sum- Bytes Uploaded (MB) , Sum- Bytes Downloaded(MB),Transaction Events #Events
- Dimensions - Transaction Events Domain

## Notes

Migrated from TestRail C2463681. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Transaction Events - Activity Summary Dashboard.
