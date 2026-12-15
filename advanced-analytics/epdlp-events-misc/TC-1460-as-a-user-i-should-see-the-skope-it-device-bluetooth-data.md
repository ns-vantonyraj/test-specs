---
schema_version: 1
id: TC-1460
title: As a user, I should see the Skope IT Device Bluetooth data display same as looker
product: Advanced Analytics
feature: EPDLP Events MISC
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
    name: TestEPDLPEndToEnd::test_epdlp_device_control_usb_network_bluetooth_printer
traceability:
  covers:
  - C2157202
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.017
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

As a user, I should see the Skope IT Device Bluetooth data display same as looker

## Preconditions

- Simulate the EPDLP data. Compare with USB/Printer/Network/BlueTooth Control data
- https://docs.google.com/spreadsheets/d/1n8YwwqQ2jwggbtmPptibJdkwLvECqzTxlWELPCmjias/edit?gid=1848614994#gid=1848614994

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2157202. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > MISC.
