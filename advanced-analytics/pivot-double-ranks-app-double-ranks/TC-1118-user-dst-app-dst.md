---
schema_version: 1
id: TC-1118
title: user-dst-app-dst
product: Advanced Analytics
feature: Pivot / Double Ranks App - Double ranks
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
    name: TestDoubleRanksEndToEnd::test_app_ranks9
traceability:
  covers:
  - C1502591
  jira: []
---

## Objective

user-dst-app-dst

## Preconditions

- For GCP (463)
- For AWS (184) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/184

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/184 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502591. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks.
