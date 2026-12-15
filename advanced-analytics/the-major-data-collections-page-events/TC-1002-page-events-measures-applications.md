---
schema_version: 1
id: TC-1002
title: 'Page Events - Measures - #Applications'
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
    name: TestRavenEndToEnd::test_page7
traceability:
  covers:
  - C1502468
  jira: []
---

## Objective

Page Events - Measures - #Applications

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
| 3 | Go to Page Event | — |
| 4 | Check the Application measures | — |
| 5 | a. Select Application dimension | — |
| 6 | b. Select #Applications | — |
| 7 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C1502468. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
