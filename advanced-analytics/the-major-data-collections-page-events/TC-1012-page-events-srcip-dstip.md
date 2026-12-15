---
schema_version: 1
id: TC-1012
title: Page events - SrcIP & DstIP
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
  - C1502478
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

Page events - SrcIP & DstIP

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
| 4 | Check the SrcIP & DstIP Dimension | — |
| 5 | a. Select SrcIP & DstIP Dimension | — |
| 6 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C1502478. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
