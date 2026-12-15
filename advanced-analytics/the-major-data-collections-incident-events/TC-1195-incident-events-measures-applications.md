---
schema_version: 1
id: TC-1195
title: 'Incident Events - Measures - #Applications'
product: Advanced Analytics
feature: The Major Data Collections Incident Events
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
  - C1502679
  jira: []
---

## Objective

Incident Events - Measures - #Applications

## Preconditions

- 1.Ingest the event via the data-qe repo
- 2.Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | 1.There is no Looker ML Query Error |
| 2 | 2.Open the Explorer | 2.Each of the dimension and measures should have the data. |
| 3 | 3.Go to Incident Event | — |
| 4 | 4.Check the Application measures | — |
| 5 | a. Select Application dimension | — |
| 6 | b. Select #Applications | — |
| 7 | 5.Click  Run | — |

## Expected Results

- 1.There is no Looker ML Query Error
- 2.Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C1502679. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
