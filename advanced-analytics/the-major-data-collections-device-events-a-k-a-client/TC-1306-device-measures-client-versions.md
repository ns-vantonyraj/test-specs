---
schema_version: 1
id: TC-1306
title: 'Device - Measures #Client Versions'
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
    name: TestDevicesEndToEnd::test_devices_measures
traceability:
  covers:
  - C2061261
  jira: []
---

## Objective

Device - Measures #Client Versions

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
| 4 | Check the  related measures | — |
| 5 | a. client_versions measures | — |
| 6 | b. Client Version dimension | — |
| 7 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C2061261. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
