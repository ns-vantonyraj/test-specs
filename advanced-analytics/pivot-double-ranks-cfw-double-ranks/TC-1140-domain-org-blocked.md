---
schema_version: 1
id: TC-1140
title: domain-#org-blocked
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
    name: TestCFWRanksEndToEnd::test_cfw_ranks_domain_org_blocked
traceability:
  covers:
  - C1502613
  jira: []
---

## Objective

domain-#org-blocked

## Preconditions

- For GCP (806) : https://lookerhavip.qa.local/looks/806
- folder:https://lookerhavip.qa.local/folders/727
- For AWS (212) :https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/212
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
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/212 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502613. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Double Ranks.
