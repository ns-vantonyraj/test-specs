---
schema_version: 1
id: TC-1303
title: Device -  Tests for attributes under General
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
    name: TestDevicesEndToEnd::test_devices_general
traceability:
  covers:
  - C2061257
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

Device -  Tests for attributes under General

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
| 5 | a.city | — |
| 6 | b. client_installation_date | — |
| 7 | c. client_installation_time | — |
| 8 | d. client_supported_status | — |
| 9 | e. client_version | — |
| 10 | f. client_version_major_release | — |
| 11 | g. current_client_version | — |
| 12 | h. current_client_version_major_release | — |
| 13 | i. current_device_classification_status | — |
| 14 | j. current_device_make | — |
| 15 | k. current_device_management_id | — |
| 16 | l. current_device_model | — |
| 17 | m. current_hostname | — |
| 18 | n. current_os | — |
| 19 | o. device_classification_status | — |
| 20 | p. device_id | — |
| 21 | q. device_make | — |
| 22 | r. device_management_id | — |
| 23 | s. device_model | — |
| 24 | t. hostname | — |
| 25 | u. last_event_actor | — |
| 26 | v. last_seen_device_event_timestamp_date | — |
| 27 | w. last_seen_device_event_timestamp_time | — |
| 28 | x. netskope_host_pop | — |
| 29 | y. os | — |
| 30 | z. os_version | — |
| 31 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C2061257. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
