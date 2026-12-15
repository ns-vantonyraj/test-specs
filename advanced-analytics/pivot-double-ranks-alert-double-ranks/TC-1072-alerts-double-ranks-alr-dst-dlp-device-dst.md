---
schema_version: 1
id: TC-1072
title: "Alerts Double ranks -  \t alr-dst-dlp-device-dst"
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
    name: TestAlertRanksEndToEnd::test_alert_ranks5
traceability:
  covers:
  - C1502545
  jira: []
---

## Objective

Alerts Double ranks -  	 alr-dst-dlp-device-dst

## Preconditions

- For GCP (632)
- For AWS (166) : https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/166

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open | — |
| 3 | https://naa-looker.dev.us-east-1.npe.aws.netskope.io:9999/looks/166 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502545. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > Alert - Double Ranks.
