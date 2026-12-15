---
schema_version: 1
id: TC-1141
title: policy-site-#users-policy
product: Advanced Analytics
feature: Pivot / Double Ranks CFW Double Ranks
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
    name: TestCFWRanksEndToEnd::test_cfw_ranks_policy_site_users_policy
traceability:
  covers:
  - C1502614
  jira: []
---

## Objective

policy-site-#users-policy

## Preconditions

- For GCP (818) : https://lookerhavip.qa.local/looks/818
- folder:https://lookerhavip.qa.local/folders/727
- For AWS (211) :https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/211
- folder:https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/folders/44

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/211 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502614. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Double Ranks.
