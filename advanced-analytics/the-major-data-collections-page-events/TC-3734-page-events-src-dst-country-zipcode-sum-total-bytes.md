---
schema_version: 1
id: TC-3734
title: Page events - Src/Dst Country, zipcode, sum_total_bytes
product: Advanced Analytics
feature: The Major Data Collections Page Events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_tests.py
    name: TestRavenEndToEnd::test_page6
traceability:
  covers:
  - C51318758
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

Page events - Src/Dst Country, zipcode, sum_total_bytes

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C51318758. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
