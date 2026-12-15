---
schema_version: 1
id: TC-1119
title: activity-devices-os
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
    name: TestDoubleRanksEndToEnd::test_pivot_ranks7
traceability:
  covers:
  - C1502592
  jira: []
---

## Objective

activity-devices-os

## Preconditions

- For GCP (661)
- For AWS (181) : https://naa-looker.qe.us-east-1.npe.aws.netskope.io:9999/folders/386

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.qe.us-east-1.npe.aws.netskope.io:9999/looks/661 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502592. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App events - Pivot Ranks.
