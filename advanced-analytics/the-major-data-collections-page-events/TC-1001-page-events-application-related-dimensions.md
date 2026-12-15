---
schema_version: 1
id: TC-1001
title: Page events - Application related Dimensions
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
    name: TestRavenEndToEnd::test_page1
traceability:
  covers:
  - C1502465
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 60.15
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Page events - Application related Dimensions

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
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension should have the data. |
| 3 | Go to Page Event | — |
| 4 | Check the Application related dimensions | — |
| 5 | a. Application | — |
| 6 | b. Application Company Name | — |
| 7 | c. Application Fixed Name | — |
| 8 | d. Application ID | — |
| 9 | e. Application session ID | — |
| 10 | f. Category | — |
| 11 | g. CCI | — |
| 12 | h. CCL | — |
| 13 | i. Domain | — |
| 14 | j. Referer | — |
| 15 | k. Site | — |
| 16 | l. URL | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C1502465. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
