---
schema_version: 1
id: TC-1127
title: src-filesz-app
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
    name: TestDoubleRanksEndToEnd::test_pivot_ranks6
traceability:
  covers:
  - C1502600
  jira: []
---

## Objective

src-filesz-app

## Preconditions

- For GCP (660)
- For AWS (182) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/182

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/182 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502600. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App events - Pivot Ranks.
