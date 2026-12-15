---
schema_version: 1
id: TC-1195
title: 'Incident Events - Measures - #Applications'
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_incident_measures
traceability:
  covers:
  - C1502679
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

Incident Events - Measures - #Applications

## Preconditions

- 1.Ingest the event via the data-qe repo
- 2.Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measures should have the data. |
| 3 | Go to Incident Event | — |
| 4 | Check the Application measures | — |
| 5 | a. Select Application dimension | — |
| 6 | b. Select #Applications | — |
| 7 | Click  Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C1502679. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
