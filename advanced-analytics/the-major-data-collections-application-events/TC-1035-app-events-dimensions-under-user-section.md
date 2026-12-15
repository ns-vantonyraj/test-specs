---
schema_version: 1
id: TC-1035
title: App Events  - Dimensions under User Section
product: Advanced Analytics
feature: The Major Data Collections Application Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_app_tests.py
    name: TestRavenEndToEnd::test_app_user
traceability:
  covers:
  - C1502504
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.022
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

App Events  - Dimensions under User Section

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
| 3 | Go to App Event | — |
| 4 | Check the User related dimensions | — |
| 5 | a. Acting User | — |
| 6 | b. Browser | — |
| 7 | c. Browser version | — |
| 8 | d. Device Classification | — |
| 9 | e. Device Management ID | — |
| 10 | f. Device Type | — |
| 11 | g. From User | — |
| 12 | f. From User Category | — |
| 13 | h. Hostname | — |
| 14 | i. Organization Unit | — |
| 15 | j.  Organization Unit Level1 | — |
| 16 | k. Organization Unit Level2 | — |
| 17 | l. Organization Unit Level3 | — |
| 18 | m. Organization Unit Level4 | — |
| 19 | n. OS | — |
| 20 | o. OS Version | — |
| 21 | p. Shared Credential User | — |
| 22 | q. To User | — |
| 23 | r. To User Category | — |
| 24 | s. User Agent | — |
| 25 | t. User Category | — |
| 26 | u. User Group | — |
| 27 | v. User IP | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502504. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
