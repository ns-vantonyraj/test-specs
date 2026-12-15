---
schema_version: 1
id: TC-1114
title: obj-app-device-app
product: Advanced Analytics
feature: Pivot / Double Ranks App - Double ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C1502587
  jira: []
---

## Objective

obj-app-device-app

## Preconditions

- For GCP (470)
- For AWS (204) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/204

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/204 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502587. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks.
