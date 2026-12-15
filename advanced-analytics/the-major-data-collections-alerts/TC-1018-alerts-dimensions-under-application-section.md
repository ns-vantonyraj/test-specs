---
schema_version: 1
id: TC-1018
title: Alerts - Dimensions under Application Section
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
    name: TestRavenEndToEnd::test_alert5
traceability:
  covers:
  - C1502484
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.016
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Alerts - Dimensions under Application Section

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
| 4 | Check the Application related dimensions | — |
| 5 | a. App Suite | — |
| 6 | b. Application | — |
| 7 | c. Application Company Name | — |
| 8 | d. Application Fixed Name | — |
| 9 | e. Application ID | — |
| 10 | f. Application Instance ID | — |
| 11 | g. Application Instance Name | — |
| 12 | h. Application Instance Type | — |
| 13 | i. Application Session ID | — |
| 14 | j. Category | — |
| 15 | k. CCI | — |
| 16 | l. CCL | — |
| 17 | m. Domain | — |
| 18 | n. Dynamic Classification (Yes/No) | — |
| 19 | o. Instance Tags | — |
| 20 | p. Other Category | — |
| 21 | q. Referer | — |
| 22 | r. Site | — |
| 23 | s. Telemetry App | — |
| 24 | t. URL | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502484. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
