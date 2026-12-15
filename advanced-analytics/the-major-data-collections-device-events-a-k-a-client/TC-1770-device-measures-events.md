---
schema_version: 1
id: TC-1770
title: 'Device - Measures #Events'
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
    name: TestDevicesEndToEnd::test_devices_measures
traceability:
  covers:
  - C2460580
  jira: []
---

## Objective

Device - Measures #Events

## Preconditions

- Ingest the test event via the data-qe
- Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open the Explorer | — |
| 3 | Go to Device/Client Status Event | — |
| 4 | Check the #Events measures | — |
| 5 | a. Select #Events measures | — |
| 6 | b. Select Events Actor dimensions | — |
| 7 | Click on Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2460580. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
