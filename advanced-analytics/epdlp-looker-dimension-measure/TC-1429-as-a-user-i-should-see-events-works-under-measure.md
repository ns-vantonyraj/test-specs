---
schema_version: 1
id: TC-1429
title: 'As a user I should see #Events works under measure'
product: Advanced Analytics
feature: EPDLP Looker dimension Measure
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_epdlp_tests.py
    name: TestEPDLPEndToEnd::test_epdlp_count_timestamp_measures
traceability:
  covers:
  - C2104703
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

As a user I should see #Events works under measure

## Preconditions

- set measure to P1
- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | As a user I should see #Events works under measure, include Timestamp,  Device Name, User, Hostname (this is displayed as â€˜Endpointâ€™ on Skope IT) |
| 2 | Open the Explorer | Make sure the each of the dimension has the data and not query error |
| 3 | Go to Endpoint Event | — |
| 4 | Check the Events  measures | — |
| 5 | a. Select Timestamp,  Device Name, User, Hostname dimension | — |
| 6 | b. Select #Events | — |
| 7 | Click Run | — |

## Expected Results

- As a user I should see #Events works under measure, include Timestamp,  Device Name, User, Hostname (this is displayed as â€˜Endpointâ€™ on Skope IT)
- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2104703. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure.
