---
schema_version: 1
id: TC-1560
title: 'Measures - #Network Sessions'
product: Advanced Analytics
feature: The Major Data Collections Network events a.k.a NPA events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_npa_tests.py
    name: TestRavenEndToEnd::test_npa8
traceability:
  covers:
  - C2364406
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.014
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Measures - #Network Sessions

## Preconditions

- Ingest the test event via the data-qe
- Use the default filter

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
| 4 | Check the  #Network Sessions measures | — |
| 5 | a. Select  #Network Sessions | — |
| 6 | Click on Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2364406. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events.
