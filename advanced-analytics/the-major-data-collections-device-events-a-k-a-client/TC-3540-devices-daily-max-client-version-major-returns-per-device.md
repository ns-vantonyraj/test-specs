---
schema_version: 1
id: TC-3540
title: Devices - daily_max_client_version_major returns per-device daily highest major version
product: Advanced Analytics
feature: The Major Data Collections Device Events a.k.a Client Status Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_devices_tests.py
    name: TestDevicesEndToEnd::test_devices_daily_max_client_version_major
traceability:
  covers:
  - C48953288
  jira:
  - id: ENG-1032017
    type: plan
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.018
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Devices - daily_max_client_version_major returns per-device daily highest major version

## Preconditions

- Ingest same-day client_status events for two devices via the data-qe repo (raven_devices_tests.py):
- Device A (dailymaxtest_a@netskope.com, one nsdeviceuid): 3 events with non-monotonic majors 110.5.0.1, 118.2.0.3, 112.0.0.9.
- Device B (dailymaxtest_b@netskope.com, different nsdeviceuid): 1 event with client_version 105.1.0.7.
- Ensure all events land in icebergnaa client_status_staging for the tenant before querying Looker.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to Looker | devices.daily_max_client_version_major returns the highest client major version per device per day, scoped by nsdeviceuid, regardless of ingest order |
| 2 | Open the Explorer | — |
| 3 | Select model Netskope, view devices | — |
| 4 | Add fields: devices.username, devices.daily_max_client_version_major | — |
| 5 | Add filter: devices.ns_tenant_id = <tenant_id> | — |
| 6 | Add filter: devices.last_seen_device_event_timestamp_time = absolute window anchored to event send time (make_looker_time_filter) | — |
| 7 | Add filter: devices.username = dailymaxtest% | — |
| 8 | Click Run | — |
| 9 | Compare daily_max_client_version_major for device A vs device B | — |

## Expected Results

- devices.daily_max_client_version_major returns the highest client major version per device per day, scoped by nsdeviceuid, regardless of ingest order

## Notes

Migrated from TestRail C48953288. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
