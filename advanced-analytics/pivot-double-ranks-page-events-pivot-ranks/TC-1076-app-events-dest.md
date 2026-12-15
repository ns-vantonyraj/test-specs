---
schema_version: 1
id: TC-1076
title: App-Events-Dest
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
    name: TestPageRanksEndToEnd::test_page_pivot_ranks1
traceability:
  covers:
  - C1502549
  jira: []
---

## Objective

App-Events-Dest

## Preconditions

- For GCP (637)
- For AWS (308) : https://naa-looker.qe.us-east-1.npe.aws.netskope.io:9999/folders/308

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and not query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/231 | — |

## Expected Results

- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C1502549. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Pivot Ranks.
