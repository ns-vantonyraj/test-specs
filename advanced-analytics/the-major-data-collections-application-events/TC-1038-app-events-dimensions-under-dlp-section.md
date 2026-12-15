---
schema_version: 1
id: TC-1038
title: App Events - Dimensions under DLP Section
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
    name: TestRavenEndToEnd::test_app_dlp
traceability:
  covers:
  - C1502509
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

App Events - Dimensions under DLP Section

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
| 4 | Check the DLP related dimensions | — |
| 5 | a. DLP Failed (Yes/No) | — |
| 6 | b. DLP Failed Reason | — |
| 7 | c. DLP File Name | — |
| 8 | d. DLP Incident ID | — |
| 9 | e. DLP Is Unique Count (Yes/No) | — |
| 10 | f. DLP Parent Incident ID | — |
| 11 | g. DLP Profile | — |
| 12 | h. DLP Rule | — |
| 13 | i. DLP Rule Count | — |
| 14 | j. DLP Rule Score | — |
| 15 | k. DLP Rule Severity | — |
| 16 | l. DLP Rule Unique Count | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502509. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
