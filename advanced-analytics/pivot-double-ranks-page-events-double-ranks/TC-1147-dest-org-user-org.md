---
schema_version: 1
id: TC-1147
title: dest-org-user-org
product: Advanced Analytics
feature: Pivot / Double Ranks Page events - Double ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_ranks_tests.py
    name: TestPageRanksEndToEnd::test_page_ranks5
traceability:
  covers:
  - C1502620
  jira: []
---

## Objective

dest-org-user-org

## Preconditions

- For GCP (459)
- For AWS (241) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/241

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and not query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/241 | — |

## Expected Results

- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C1502620. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Double ranks.
