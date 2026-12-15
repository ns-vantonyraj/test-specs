---
schema_version: 1
id: TC-3548
title: Device -  Tests for device_classification_custom_status attribute under General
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
  test_refs: []
traceability:
  covers:
  - C49162703
  jira: []
---

## Objective

Device -  Tests for device_classification_custom_status attribute under General

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure each of the dimensions has data and not query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Device/Client Status Event | — |
| 4 | 4.Check the related dimensions: device_classification_custom_status | — |
| 5 | Click Run | — |

## Expected Results

- Make sure each of the dimensions has data and not query error

## Notes

Migrated from TestRail C49162703. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Device Events a.k.a Client Status Events.
