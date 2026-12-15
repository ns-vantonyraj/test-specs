---
schema_version: 1
id: TC-1190
title: Attributes under Object Section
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
    name: TestIncidentEndToEnd::test_incident_object_policy
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_incident_object
traceability:
  covers:
  - C1502674
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: skipped
  last_duration_sec: 0.001
  consecutive_failures: 0
  flakiness_score: 0.0
  window:
    runs: 2
    failures: 0
    since: '2026-12-15'
---

## Objective

Attributes under Object Section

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
| 4 | Check Object related dimension | — |
| 5 | a. From Object | — |
| 6 | b. Object ID | — |
| 7 | c. Object Name | — |
| 8 | d. Object Type | — |
| 9 | e. To Object | — |
| 10 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502674. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
