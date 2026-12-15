---
schema_version: 1
id: TC-1129
title: action-totalbytes-app
product: Advanced Analytics
feature: Pivot / Double Ranks CFW Pivot Ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_cfw_ranks_tests.py
    name: TestCFWRanksEndToEnd::test_cfw_ranks_action_totalbytes_app
traceability:
  covers:
  - C1502602
  jira: []
---

## Objective

action-totalbytes-app

## Preconditions

- For GCP (726) : https://lookerhavip.qa.local/looks/726
- folder:https://lookerhavip.qa.local/folders/544
- For AWS (194) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/194
- folder: https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/folders/45

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/194 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502602. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks.
