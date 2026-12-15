---
schema_version: 1
id: TC-1325
title: Alerts -Gateway dimensions
product: Advanced Analytics
feature: The Major Data Collections Alerts
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_app_tests.py
    name: TestRavenEndToEnd::test_app_gateway
  - path: data_qe/tests/raven_tests/raven_alerts_tests.py
    name: TestRavenEndToEnd::test_alert_gateway
traceability:
  covers:
  - C2077545
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.019
  consecutive_failures: 2
  flakiness_score: 0.0
  window:
    runs: 2
    failures: 2
    since: '2026-12-15'
---

## Objective

Alerts -Gateway dimensions

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open the Explorer | — |
| 3 | Go to Alert Event | — |
| 4 | Check the General related dimensions | — |
| 5 | a. Gateway | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2077545. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
