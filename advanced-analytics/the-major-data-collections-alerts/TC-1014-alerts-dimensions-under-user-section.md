---
schema_version: 1
id: TC-1014
title: Alerts - Dimensions under User Section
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
    name: TestRavenEndToEnd::test_alert_user
traceability:
  covers:
  - C1502480
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.023
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Alerts - Dimensions under User Section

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
| 4 | Check the User related dimensions | — |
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
| 15 | k. Matched User | — |
| 16 | l. Organization Unit | — |
| 17 | m. Organization Unit1 | — |
| 18 | n. Organization Unit2 | — |
| 19 | o. Organization Unit3 | — |
| 20 | p. Organization Unit4 | — |
| 21 | q. OS | — |
| 22 | r. OS Version | — |
| 23 | s. Shared Credential User | — |
| 24 | t. To User | — |
| 25 | u. To User Category | — |
| 26 | v. User | — |
| 27 | w. User Agent | — |
| 28 | x. User Category | — |
| 29 | y. User Group | — |
| 30 | z. User IP | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502480. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
