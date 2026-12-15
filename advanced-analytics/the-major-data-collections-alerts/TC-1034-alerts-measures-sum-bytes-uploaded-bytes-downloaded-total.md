---
schema_version: 1
id: TC-1034
title: Alerts - Measures Sum Bytes Uploaded/Bytes Downloaded/Total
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
    name: TestRavenEndToEnd::test_alert_measures
traceability:
  covers:
  - C1502502
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.021
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Alerts - Measures Sum Bytes Uploaded/Bytes Downloaded/Total

## Preconditions

- 1. Ingest the test event via the data-qe
- 2. Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measures should have the data. |
| 3 | Go to Alert Event | — |
| 4 | Check the Application measures | — |
| 5 | Select below dimension dimension | — |
| 6 | a. Sum - Bytes Downloaded | — |
| 7 | b. Sum - Bytes Uploaded | — |
| 8 | c. Sum - DLP Rule Count | — |
| 9 | d. Sum - File Size | — |
| 10 | e. Sum - Total Bypes | — |
| 11 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C1502502. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
