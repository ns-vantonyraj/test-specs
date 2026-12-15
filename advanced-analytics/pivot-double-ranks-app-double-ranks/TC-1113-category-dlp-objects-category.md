---
schema_version: 1
id: TC-1113
title: category-dlp-objects-category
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
    name: TestDoubleRanksEndToEnd::test_app_ranks4
traceability:
  covers:
  - C1502586
  jira: []
---

## Objective

category-dlp-objects-category

## Preconditions

- For GCP (465)
- For AWS (197) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/197

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/197 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502586. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks.
