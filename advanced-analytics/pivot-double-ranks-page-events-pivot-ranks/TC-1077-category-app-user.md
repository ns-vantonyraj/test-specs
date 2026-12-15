---
schema_version: 1
id: TC-1077
title: Category-App-User
product: Advanced Analytics
feature: Pivot / Double Ranks Page events - Pivot Ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_ranks_tests.py
    name: TestPageRanksEndToEnd::test_page_pivot_ranks2
traceability:
  covers:
  - C1502550
  jira: []
---

## Objective

Category-App-User

## Preconditions

- For GCP (638)
- For AWS (237) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/237

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | - https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/237 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502550. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks.
