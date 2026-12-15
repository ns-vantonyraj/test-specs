---
schema_version: 1
id: TC-1323
title: Page events - Gateway
product: Advanced Analytics
feature: The Major Data Collections Page Events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_tests.py
    name: TestRavenEndToEnd::test_page_gateway
traceability:
  covers:
  - C2077226
  jira: []
---

## Objective

Page events - Gateway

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
| 2 | Open the Explorer | Each of the dimension should have the data. |
| 3 | Go to Page Event | — |
| 4 | Check the Gateway Dimension | — |
| 5 | a. Select Gateway Dimension | — |
| 6 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C2077226. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
