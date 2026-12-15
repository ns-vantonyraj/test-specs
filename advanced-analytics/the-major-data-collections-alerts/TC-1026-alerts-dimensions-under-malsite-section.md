---
schema_version: 1
id: TC-1026
title: Alerts - Dimensions under Malsite Section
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
    name: TestRavenEndToEnd::test_alert11
traceability:
  covers:
  - C1502494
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

Alerts - Dimensions under Malsite Section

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
| 4 | Check the Malsite related dimensions | — |
| 5 | a. Malsite Category | — |
| 6 | b. Malsite City | — |
| 7 | c. Malsite Country | — |
| 8 | d. Malsite Country Code | — |
| 9 | e. Malsite Regrion | — |
| 10 | f. Malsite Severity | — |
| 11 | g. Malsite Severity ID | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502494. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
