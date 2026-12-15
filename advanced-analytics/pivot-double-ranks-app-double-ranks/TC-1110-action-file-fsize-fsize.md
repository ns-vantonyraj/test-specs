---
schema_version: 1
id: TC-1110
title: action-file-fsize-fsize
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
    name: TestDoubleRanksEndToEnd::test_app_ranks2
traceability:
  covers:
  - C1502583
  jira: []
---

## Objective

action-file-fsize-fsize

## Preconditions

- For GCP (467)
- For AWS (192) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/192

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/192 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502583. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks.
