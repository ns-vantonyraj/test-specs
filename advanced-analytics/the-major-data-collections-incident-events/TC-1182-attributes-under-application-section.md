---
schema_version: 1
id: TC-1182
title: Attributes under Application Section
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
    name: TestIncidentEndToEnd::test_incident_app
traceability:
  covers:
  - C1502665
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

Attributes under Application Section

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
| 4 | Check Application related dimension | — |
| 5 | a. Application | — |
| 6 | b. Application Instance ID | — |
| 7 | c. Application Instance Name | — |
| 8 | d. Application Instance Type | — |
| 9 | e. Application Session ID | — |
| 10 | f. Category | — |
| 11 | g. CCI | — |
| 12 | h. CCL | — |
| 13 | i. Domain | — |
| 14 | j. Dynamic Classification (Yes / No) | — |
| 15 | k. Other Category | — |
| 16 | l. Referer | — |
| 17 | m. Site | — |
| 18 | n. Telemetry App | — |
| 19 | o. URL | — |
| 20 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502665. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
