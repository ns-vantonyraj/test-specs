---
schema_version: 1
id: TC-1180
title: Attributes under User Section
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
    name: TestIncidentEndToEnd::test_incident_user
traceability:
  covers:
  - C1502662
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

Attributes under User Section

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
| 4 | Check User related dimension | — |
| 5 | a. Acting User | — |
| 6 | b. Browser | — |
| 7 | c. Browser Version | — |
| 8 | d. Device Classification | — |
| 9 | e. Device ID | — |
| 10 | f. Device Management ID | — |
| 11 | g. Device Type | — |
| 12 | h. From User | — |
| 13 | i. From User Category | — |
| 14 | j. Hostname | — |
| 15 | k. Organization Unit | — |
| 16 | l. Organization Unit Level1 | — |
| 17 | m. Organization Unit Level2 | — |
| 18 | n. Organization Unit Level3 | — |
| 19 | o. Organization Unit Level4 | — |
| 20 | p. OS | — |
| 21 | q. OS Version | — |
| 22 | r. Shared Credential User | — |
| 23 | s. To User | — |
| 24 | t. To User Category | — |
| 25 | u. User | — |
| 26 | v. User Agent | — |
| 27 | w. User Category | — |
| 28 | x. User Group | — |
| 29 | y. User IP | — |
| 30 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502662. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
