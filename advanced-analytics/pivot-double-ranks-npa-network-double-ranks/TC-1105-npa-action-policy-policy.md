---
schema_version: 1
id: TC-1105
title: npa-action-policy-policy
product: Advanced Analytics
feature: Pivot / Double Ranks NPA (Network) Double ranks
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
    name: TestNPARanksEndToEnd::test_network_ranks2
traceability:
  covers:
  - C1502578
  jira: []
---

## Objective

npa-action-policy-policy

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.qe.us-east-1.npe.aws.netskope.io:9999/looks/625 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502578. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Double ranks.
