---
schema_version: 1
id: TC-1304
title: Device - Tests for attributes under Status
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
    name: TestDevicesEndToEnd::test_devices_status
traceability:
  covers:
  - C2061259
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.015
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Device - Tests for attributes under Status

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure each of the dimensions has data and not query error |
| 2 | Open the Explorer | — |
| 3 | Go to Device/Client Status Event | — |
| 4 | Check the  related dimensions | — |
| 5 | a. client_status | — |
| 6 | b. client_status_update_reason | — |
| 7 | c. current_client_status | — |
| 8 | d. current_client_status_update_reason | — |
| 9 | e. current_internet_security_status | — |
| 10 | f. current_private_access_status | — |
| 11 | g. current_service_name | — |
| 12 | h. internet_security_status | — |
| 13 | i. private_access_status | — |
| 14 | j. service_name | — |
| 15 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C2061259. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
