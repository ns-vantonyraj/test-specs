---
schema_version: 1
id: TC-1186
title: Attributes under General Section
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
    name: TestIncidentEndToEnd::test_incident_general
traceability:
  covers:
  - C1502670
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

Attributes under General Section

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
| 4 | Check General related dimension | — |
| 5 | a. Access Method | — |
| 6 | b. Activity | — |
| 7 | c. Application Activity | — |
| 8 | d. Bcc | — |
| 9 | e. Bypass Traffic (Yes / No) | — |
| 10 | f. Bytes Downloaded | — |
| 11 | g. Bytes Uploaded | — |
| 12 | h. Cc | — |
| 13 | i. Connection Duration | — |
| 14 | j. Connection End Time | — |
| 15 | k. Connection ID | — |
| 16 | l. Connection Start Time | — |
| 17 | m. Forward To Proxy Profile | — |
| 18 | n. Gateway | — |
| 19 | o. HTTP Transaction Count | — |
| 20 | p. Incident ID | — |
| 21 | q. Netskope Host POP | — |
| 22 | r. Netskope Host POP Location | — |
| 23 | s. Role | — |
| 24 | t. SSL Decrypt Policy (Yes / No) | — |
| 25 | u. Subject | — |
| 26 | v. Total Bytes | — |
| 27 | w. Traffic Type | — |
| 28 | x. Transaction ID | — |
| 29 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502670. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
