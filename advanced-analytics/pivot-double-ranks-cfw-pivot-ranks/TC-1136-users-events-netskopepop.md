---
schema_version: 1
id: TC-1136
title: users-#events-netskopepop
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
    name: TestCFWRanksEndToEnd::test_cfw_ranks_users_events_netskopepop
traceability:
  covers:
  - C1502609
  jira: []
---

## Objective

users-#events-netskopepop

## Preconditions

- For GCP (732) : https://lookerhavip.qa.local/looks/732
- folder:https://lookerhavip.qa.local/folders/544
- For AWS (193) :https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/193
- folder:https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/folders/45

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/193 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502609. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks.
