---
schema_version: 1
id: TC-1005
title: 'Page Events - Measures - #Events'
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
  test_refs: []
traceability:
  covers:
  - C1502471
  jira: []
---

## Objective

Page Events - Measures - #Events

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
| 1 | Navigate to the Looker | 1. There is no Looker ML Query Error |
| 2 | Open the Explorer | 2. Each of the dimension and measures should have the data. |
| 3 | Go to Page Event | — |
| 4 | Check the Application measures | — |
| 5 | a. Select Application dimension | — |
| 6 | b. Select #Events | — |
| 7 | Click Run | — |

## Expected Results

- 1. There is no Looker ML Query Error
- 2. Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C1502471. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
