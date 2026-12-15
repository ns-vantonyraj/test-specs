---
schema_version: 1
id: TC-1137
title: action-category-#apps-category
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
  test_refs: []
traceability:
  covers:
  - C1502610
  jira: []
---

## Objective

action-category-#apps-category

## Preconditions

- For GCP (805) : https://lookerhavip.qa.local/looks/805
- folder:https://lookerhavip.qa.local/folders/727
- For AWS (219) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/219
- folder: https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/folders/44

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/219 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502610. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Double Ranks.
