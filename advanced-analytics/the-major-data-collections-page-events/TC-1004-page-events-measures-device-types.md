---
schema_version: 1
id: TC-1004
title: 'Page Events - Measures - #Device Types'
product: Advanced Analytics
feature: The Major Data Collections Page Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_tests.py
    name: TestRavenEndToEnd::test_page7
traceability:
  covers:
  - C1502470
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

Page Events - Measures - #Device Types

## Preconditions

- 1. Ingest the test event via the data-qe
- 2. Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | — |
| 2 | Open the Explorer | — |
| 3 | Go to Page Event | — |
| 4 | Check the Application measures | — |
| 5 | a. Select Device Type dimension | — |
| 6 | b. Select #Device Types | — |
| 7 | Click Run | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C1502470. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
