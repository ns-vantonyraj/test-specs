---
schema_version: 1
id: TC-1305
title: Device - Tests for attributes which are "Current"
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
    name: TestDevicesEndToEnd::test_devices_current
traceability:
  covers:
  - C2061260
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.02
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Device - Tests for attributes which are "Current"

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
| 4 | Check the current related dimensions | — |
| 5 | a. current_user | — |
| 6 | b. current_client_version | — |
| 7 | c. current_client_version_major_release | — |
| 8 | d. current_device_classification_status | — |
| 9 | e. current_device_make | — |
| 10 | f. current_device_management_id | — |
| 11 | g. current_device_model | — |
| 12 | h. current_hostname | — |
| 13 | i. current_os | — |
| 14 | j. current_client_status | — |
| 15 | k. current_client_status_update_reason | — |
| 16 | l. current_internet_security_status | — |
| 17 | m. current_private_access_status | — |
| 18 | n. current_service_name | — |
| 19 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C2061260. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
