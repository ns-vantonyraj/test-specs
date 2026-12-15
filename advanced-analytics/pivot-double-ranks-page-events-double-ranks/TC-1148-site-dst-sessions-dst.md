---
schema_version: 1
id: TC-1148
title: site-dst-sessions-dst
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
    name: TestPageRanksEndToEnd::test_page_ranks6
traceability:
  covers:
  - C1502621
  jira: []
---

## Objective

site-dst-sessions-dst

## Preconditions

- For GCP (460)
- For AWS (239) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/239

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/239 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502621. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Double ranks.
