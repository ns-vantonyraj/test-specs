---
schema_version: 1
id: TC-1410
title: As a user I should see Executable Signed (Y/N) under file dimension
product: Advanced Analytics
feature: EPDLP Looker dimension file
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_epdlp_tests.py
    name: TestEPDLPEndToEnd::test_epdlp_general_file
traceability:
  covers:
  - C2104683
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.012
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

As a user I should see Executable Signed (Y/N) under file dimension

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | As a user I should see Executable Signed (Y/N) under file dimension |
| 2 | Open the Explorer | Make sure the each of the dimension has the data and not query error |
| 3 | Go to Endpoint Event | — |
| 4 | Check the Policy related dimensions | — |
| 5 | a.  Executable Signed (Y/N) dimensions | — |
| 6 | Click Run | — |

## Expected Results

- As a user I should see Executable Signed (Y/N) under file dimension
- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2104683. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > file.
