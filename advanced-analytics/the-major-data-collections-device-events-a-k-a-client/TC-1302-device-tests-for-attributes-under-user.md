---
schema_version: 1
id: TC-1302
title: Device - Tests for attributes under User
product: Advanced Analytics
feature: The Major Data Collections Device Events a.k.a Client Status Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_devices_tests.py
    name: TestDevicesEndToEnd::test_devices_user
traceability:
  covers:
  - C2061256
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.021
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Device - Tests for attributes under User

## Preconditions

- ingest_event_validation_via_data_qe_repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and not query error |
| 2 | Open the Explorer | — |
| 3 | Go to Device/Client Status Event | — |
| 4 | Check the  user  related dimensions | — |
| 5 | a. current_user | — |
| 6 | b. organization_unit | — |
| 7 | c. user | — |
| 8 | d. user_group | — |
| 9 | click on Run | — |

## Expected Results

- Make sure the each of the dimension has the data and not query error

## Notes

Migrated from TestRail C2061256. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
