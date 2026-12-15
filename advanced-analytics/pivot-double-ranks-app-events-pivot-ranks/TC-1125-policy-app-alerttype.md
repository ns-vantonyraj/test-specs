---
schema_version: 1
id: TC-1125
title: policy-app-alerttype
product: Advanced Analytics
feature: Pivot / Double Ranks App events - Pivot Ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_app_double_ranks_tests.py
    name: TestDoubleRanksEndToEnd::test_pivot_ranks8
traceability:
  covers:
  - C1502598
  jira: []
---

## Objective

policy-app-alerttype

## Preconditions

- For GCP (662)
- For AWS (187) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/187

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/187 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502598. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App events - Pivot Ranks.
