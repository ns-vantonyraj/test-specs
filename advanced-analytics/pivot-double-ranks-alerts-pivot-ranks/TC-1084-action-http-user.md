---
schema_version: 1
id: TC-1084
title: action-http-user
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
    name: TestAlertRanksEndToEnd::test_alert_pivot_ranks6
traceability:
  covers:
  - C1502557
  jira: []
---

## Objective

action-http-user

## Preconditions

- For GCP (671)
- For AWS (177) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/177

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/177 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502557. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alerts - Pivot Ranks.
