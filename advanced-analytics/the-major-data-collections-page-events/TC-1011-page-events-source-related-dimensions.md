---
schema_version: 1
id: TC-1011
title: Page events - Source related Dimensions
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
    name: TestRavenEndToEnd::test_page4
traceability:
  covers:
  - C1502477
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

Page events - Source related Dimensions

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
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension should have the data. |
| 3 | Go to Page Event | — |
| 4 | Check the Source related dimensions | — |
| 5 | a. Source City | — |
| 6 | b. Source Country | — |
| 7 | c. Source Country Code | — |
| 8 | d. Source IP | — |
| 9 | e Source Location | — |
| 10 | f. Source region / State | — |
| 11 | g. Source Zipcode | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C1502477. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
