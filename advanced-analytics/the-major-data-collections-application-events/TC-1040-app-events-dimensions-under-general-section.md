---
schema_version: 1
id: TC-1040
title: App Events - Dimensions under General Section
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
    name: TestRavenEndToEnd::test_app_general
traceability:
  covers:
  - C1502511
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

App Events - Dimensions under General Section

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
| 3 | Go to Application Event | — |
| 4 | Check the General related dimensions | — |
| 5 | a. Access Method | — |
| 6 | b. Activity | — |
| 7 | c. Application Activity | — |
| 8 | d. Connection Duration | — |
| 9 | e. Connection ID | — |
| 10 | f. Creation Timestamp | — |
| 11 | h. Forward To Proxy Profile | — |
| 12 | i. Gateway | — |
| 13 | j. JA3 | — |
| 14 | k. JA3s | — |
| 15 | l. Netskope Host POP | — |
| 16 | m. Netskope Host POP Location | — |
| 17 | o. Traffic Type | — |
| 18 | p. Transaction ID | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502511. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
