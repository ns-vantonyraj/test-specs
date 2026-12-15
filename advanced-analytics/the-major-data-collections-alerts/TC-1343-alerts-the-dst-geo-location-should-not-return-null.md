---
schema_version: 1
id: TC-1343
title: Alerts - the dst_geo_location should not return null
product: Advanced Analytics
feature: The Major Data Collections Alerts
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_tests.py
    name: TestRavenEndToEnd::test_page_destination_location_does_not_null
traceability:
  covers:
  - C2087593
  jira: []
---

## Objective

Alerts - the dst_geo_location should not return null

## Preconditions

- 1. Ingest the test event via the data-qe
- 2. Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measures should have the data. |
| 3 | Go to Alert Event | — |
| 4 | Check the Destination measures | — |
| 5 | a. Select Destination Location | — |
| 6 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2087593. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
