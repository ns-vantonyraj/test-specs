---
schema_version: 1
id: TC-1635
title: 'Incident Events - Measures - #Device Types'
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2449459
  jira: []
---

## Objective

Incident Events - Measures - #Device Types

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
| 4 | 4.Check the Device Types measures | — |
| 5 | a. Select Device Type dimension | — |
| 6 | b. Select #Device Types | — |
| 7 | 5.Click Run | — |

## Expected Results

- 1.There is no Looker ML Query Error
- 2.Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2449459. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
