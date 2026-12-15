---
schema_version: 1
id: TC-1142
title: src-user-#downloadbytes-src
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
    name: TestCFWRanksEndToEnd::test_cfw_ranks_src_user_downloadbytes_src
traceability:
  covers:
  - C1502615
  jira: []
---

## Objective

src-user-#downloadbytes-src

## Preconditions

- For GCP (816) : https://lookerhavip.qa.local/looks/816
- folder:https://lookerhavip.qa.local/folders/727
- For AWS (213) :https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/213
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
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/213 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502615. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Double Ranks.
