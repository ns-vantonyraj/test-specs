---
schema_version: 1
id: TC-1134
title: site-#devicetypes-users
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
  test_refs: []
traceability:
  covers:
  - C1502607
  jira: []
---

## Objective

site-#devicetypes-users

## Preconditions

- For GCP (730) :https://lookerhavip.qa.local/looks/730
- folder:https://lookerhavip.qa.local/folders/544
- For AWS (202) :https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/202
- folder: https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/folders/45

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/202 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502607. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks.
