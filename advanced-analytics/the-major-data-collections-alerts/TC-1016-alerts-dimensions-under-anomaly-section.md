---
schema_version: 1
id: TC-1016
title: Alerts - Dimensions under Anomaly Section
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
    name: TestRavenEndToEnd::test_alert3
traceability:
  covers:
  - C1502482
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.022
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Alerts - Dimensions under Anomaly Section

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
| 4 | Check the Anamoly related dimensions | — |
| 5 | a. Anamoly Severity | — |
| 6 | b. Anamoly Severity ID | — |
| 7 | c. Anamoly Type | — |
| 8 | d. Exfiltration - Download Application | — |
| 9 | e. Proximity - Last Application | — |
| 10 | f. Proximity - Last City | — |
| 11 | g. Proximity - Last Country | — |
| 12 | h. Proximity - Last Country Code | — |
| 13 | i. Proximity - Last Device | — |
| 14 | j. Proximity - Last Region | — |
| 15 | k. Proximity - Last Timestamp | — |
| 16 | l. Threshold | — |
| 17 | m. Threshold Time | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502482. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
