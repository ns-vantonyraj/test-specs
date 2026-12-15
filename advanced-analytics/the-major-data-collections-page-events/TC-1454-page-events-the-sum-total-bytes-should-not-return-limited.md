---
schema_version: 1
id: TC-1454
title: Page events - the sum_total_bytes should not return limited count
product: Advanced Analytics
feature: The Major Data Collections Page Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_tests.py
    name: TestRavenEndToEnd::test_top_10_applications_by_total_bytes_not_return_error
traceability:
  covers:
  - C2155416
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.019
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Page events - the sum_total_bytes should not return limited count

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
| 1 | Navigate to the Looker | The Sum - Total Bytes = Bytes Downloaded + Sum - Bytes Uploaded |
| 2 | Open the Explorer | No Looker Query fails |
| 3 | Go to Page Event | — |
| 4 | Check the sum_total_bytes measures | — |
| 5 | a. Select Sum - Bytes Downloaded / Sum - Bytes Uploaded / Sum - Total Bytes | — |
| 6 | Click Run | — |

## Expected Results

- The Sum - Total Bytes = Bytes Downloaded + Sum - Bytes Uploaded
- No Looker Query fails

## Notes

Migrated from TestRail C2155416. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
