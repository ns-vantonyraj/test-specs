---
schema_version: 1
id: TC-1139
title: category-policy-#packetsrec-app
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
    name: TestCFWRanksEndToEnd::test_cfw_ranks_category_policy_packetsrec_app
traceability:
  covers:
  - C1502612
  jira: []
---

## Objective

category-policy-#packetsrec-app

## Preconditions

- For GCP (817) : https://lookerhavip.qa.local/looks/817
- folder:https://lookerhavip.qa.local/folders/727
- For AWS (222) :https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/222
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
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/222 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502612. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Double Ranks.
