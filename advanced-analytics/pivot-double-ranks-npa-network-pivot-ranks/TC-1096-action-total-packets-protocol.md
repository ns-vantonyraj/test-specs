---
schema_version: 1
id: TC-1096
title: Action-total_packets-Protocol
product: Advanced Analytics
feature: Pivot / Double Ranks NPA (Network) Pivot ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_npa_ranks_tests.py
    name: TestNPARanksEndToEnd::test_network_pivot_ranks4
traceability:
  covers:
  - C1502569
  jira: []
---

## Objective

Action-total_packets-Protocol

## Preconditions

- For GCP (649) : https://lookerhavip.qa.local/looks/649
- folder: https://lookerhavip.qa.local/folders/379
- For AWS (215) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/215
- folder: https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/folders/39

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/215 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502569. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks.
