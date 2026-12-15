---
schema_version: 1
id: TC-1644
title: Incident Events - Measures - Sum - DLP Rule Count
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
  - C2449468
  jira: []
---

## Objective

Incident Events - Measures - Sum - DLP Rule Count

## Preconditions

- 1.Ingest the test event via the data-qe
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
| 4 | 4.Check the Sum - DLP Rule Count measures | — |
| 5 | a. Select DLP Rule Count dimension | — |
| 6 | b. Select #Sum - DLP Rule Count | — |
| 7 | Click Run | — |

## Expected Results

- 1.There is no Looker ML Query Error
- 2.Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2449468. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
