---
schema_version: 1
id: TC-1156
title: Attributes under User Section
product: Advanced Analytics
feature: The Major Data Collections Network events a.k.a NPA events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_npa_tests.py
    name: TestRavenEndToEnd::test_npa1
traceability:
  covers:
  - C1502631
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.017
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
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
| 3 | Go to Network Event | — |
| 4 | Check the Users related dimensions | — |
| 5 | a. Device Type | — |
| 6 | b. Organization Unit | — |
| 7 | c. Organization Unit1 | — |
| 8 | d. Organization Unit2 | — |
| 9 | e. Organization Unit3 | — |
| 10 | f. Organization Unit4 | — |
| 11 | g. OS | — |
| 12 | h. OS Version | — |
| 13 | i. User | — |
| 14 | j. User Group | — |
| 15 | k. User IP | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502631. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events.
