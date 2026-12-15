---
schema_version: 1
id: TC-1090
title: dlprule-objects-filetype
product: Advanced Analytics
feature: Pivot / Double Ranks Alerts - Pivot Ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alerts_ranks_tests.py
    name: TestAlertRanksEndToEnd::test_alert_pivot_ranks4
traceability:
  covers:
  - C1502563
  jira: []
---

## Objective

dlprule-objects-filetype

## Preconditions

- For GCP (669)
- For AWS (178) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/178

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/178 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502563. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alerts - Pivot Ranks.
