---
schema_version: 1
id: TC-1046
title: 'App Events - #Events'
product: Advanced Analytics
feature: The Major Data Collections Application Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_app_tests.py
    name: TestRavenEndToEnd::test_app_measure_event_count
traceability:
  covers:
  - C1502519
  jira: []
---

## Objective

App Events - #Events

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
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measures should have the data. |
| 3 | Go to Application Event | — |
| 4 | Check the Events measures | — |
| 5 | a. Select Application dimension | — |
| 6 | b. Select #Events | — |
| 7 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C1502519. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
