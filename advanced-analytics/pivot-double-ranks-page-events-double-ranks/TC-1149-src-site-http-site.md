---
schema_version: 1
id: TC-1149
title: src-site-http-site
product: Advanced Analytics
feature: Pivot / Double Ranks Page events - Double ranks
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
  - C1502622
  jira: []
---

## Objective

src-site-http-site

## Preconditions

- For GCP (458)
- For AWS (238) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/238

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/238 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502622. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Page events - Double ranks.
