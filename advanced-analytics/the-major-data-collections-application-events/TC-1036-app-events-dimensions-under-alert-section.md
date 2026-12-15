---
schema_version: 1
id: TC-1036
title: App Events - Dimensions under Alert Section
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
    name: TestRavenEndToEnd::test_app_alert
traceability:
  covers:
  - C1502505
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.021
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

App Events - Dimensions under Alert Section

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
| 5 | a. Alert (Yes/No) | — |
| 6 | b. Alert Name | — |
| 7 | c. Alert Type | — |
| 8 | d. Justification Reason | — |
| 9 | e. Justification Type | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502505. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
