---
schema_version: 1
id: TC-1030
title: Alerts - Dimensions under Quarantine Section
product: Advanced Analytics
feature: The Major Data Collections Alerts
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alerts_tests.py
    name: TestRavenEndToEnd::test_alert13
traceability:
  covers:
  - C1502498
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.015
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Alerts - Dimensions under Quarantine Section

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
| 4 | Check the Quarantine related dimensions | — |
| 5 | a. Quarantine Action Reason | — |
| 6 | b. Quarantine Application Instance | — |
| 7 | c. Quarantine Failure | — |
| 8 | d. Quarantine File Name | — |
| 9 | e. Quarantine Original File Name | — |
| 10 | f. Quarantine Original File Path | — |
| 11 | g. Quarantine Original File Version | — |
| 12 | h. Quarantine Original Shared Type | — |
| 13 | i. Quarantine Profile | — |
| 14 | j. Quarantine Profile Custodian | — |
| 15 | Quarantine | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502498. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
