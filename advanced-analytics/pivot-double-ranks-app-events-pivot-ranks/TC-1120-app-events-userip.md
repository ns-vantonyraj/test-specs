---
schema_version: 1
id: TC-1120
title: App-Events-UserIP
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
    name: TestDoubleRanksEndToEnd::test_pivot_ranks1
traceability:
  covers:
  - C1502593
  jira: []
---

## Objective

App-Events-UserIP

## Preconditions

- For GCP (654)
- For AWS (189) : https://naa-looker.qe.us-east-1.npe.aws.netskope.io:9999/folders/386

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.qe.us-east-1.npe.aws.netskope.io:9999/looks/654 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502593. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App events - Pivot Ranks.
