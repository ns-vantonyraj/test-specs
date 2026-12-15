---
schema_version: 1
id: TC-1073
title: "Alerts Double ranks -  \t alr-org-policy-sessions-policy"
product: Advanced Analytics
feature: Pivot / Double Ranks Alert - Double Ranks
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
    name: TestAlertRanksEndToEnd::test_alert_ranks6
traceability:
  covers:
  - C1502546
  jira: []
---

## Objective

Alerts Double ranks -  	 alr-org-policy-sessions-policy

## Preconditions

- For GCP (635)
- For AWS (161) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/161

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/161 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502546. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks.
