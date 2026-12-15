---
schema_version: 1
id: TC-1192
title: Attributes under Quarantine Section
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_incident_quarantine
traceability:
  covers:
  - C1502676
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: skipped
  last_duration_sec: 0.001
  consecutive_failures: 0
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 0
    since: '2026-12-15'
---

## Objective

Attributes under Quarantine Section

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
| 3 | Go to Incident Event | — |
| 4 | Check Quarantine related dimension | — |
| 5 | a. Quarantine Action Reason | — |
| 6 | b. Quarantine Application | — |
| 7 | c. Quarantine Application Instance | — |
| 8 | d. Quarantine Failure | — |
| 9 | e. Quarantine File Name | — |
| 10 | f. Quarantine Original File Name | — |
| 11 | g. Quarantine Original File Path | — |
| 12 | h. Quarantine Original File Version | — |
| 13 | i. Quarantine Original Shared Type | — |
| 14 | j. Quarantine Profile | — |
| 15 | k. Quarantine Profile Custodian | — |
| 16 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502676. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
