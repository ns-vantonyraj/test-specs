---
schema_version: 1
id: TC-1184
title: Attributes under DLP Section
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
    name: TestIncidentEndToEnd::test_incident_dlp
traceability:
  covers:
  - C1502668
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

Attributes under DLP Section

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
| 4 | Check DLP related dimension | — |
| 5 | a. Assignee | — |
| 6 | b. DLP File Name | — |
| 7 | c. DLP Incident ID | — |
| 8 | d. DLP Incident Severity Status | — |
| 9 | e. DLP Incident Status | — |
| 10 | f. DLP Is Unique Count (Yes / No) | — |
| 11 | g. DLP Parent Incident ID | — |
| 12 | h. DLP Profile | — |
| 13 | i. DLP Rule | — |
| 14 | j. DLP Rule Count | — |
| 15 | k. DLP Rule Score | — |
| 16 | l. DLP Rule Severity | — |
| 17 | m. DLP Unique Count | — |
| 18 | n. Historical Assignee | — |
| 19 | o. Historical Assignee Last Update Time | — |
| 20 | p. Historical DLP Incident Severity Status | — |
| 21 | q. Historical DLP Incident Status | — |
| 22 | r. Historical DLP Incident Status Last Update Time | — |
| 23 | s. Historical DLP Severity Status Last Update Time | — |
| 24 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502668. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
