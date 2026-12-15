---
schema_version: 1
id: TC-1436
title: 'As a user I should see #Device works under measure'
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
    name: TestEPDLPEndToEnd::test_epdlp_devices_policy_users_measures
traceability:
  covers:
  - C2104710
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

As a user I should see #Device works under measure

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
| 1 | Navigate to the Looker | As a user I should see #Device works under measure. Include Device ID, Device Name, Device Serial Number, Hardware Device Type, Model, Manufacturer User, Hostname (this is displayed as â€˜Endpointâ€™ on Skope IT) |
| 2 | Open the Explorer | Make sure the each of the dimension has the data and not query error |
| 3 | Go to Endpoint Event | — |
| 4 | Check the Device  measures | — |
| 5 | a. Select Device ID, Device Name, Device Serial Number, Hardware Device Type, Model, Manufacturer User, Hostname dimension | — |
| 6 | b. Select #Device | — |
| 7 | Click Run | — |

## Expected Results

- As a user I should see #Device works under measure. Include Device ID, Device Name, Device Serial Number, Hardware Device Type, Model, Manufacturer User, Hostname (this is displayed as â€˜Endpointâ€™ on Skope IT)
- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2104710. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > EPDLP Looker dimension > Measure.
