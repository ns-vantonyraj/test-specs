---
schema_version: 1
id: TC-1620
title: 'Alerts - Measures #Device Types'
product: Advanced Analytics
feature: The Major Data Collections Alerts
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
  - C2411123
  jira: []
---

## Objective

Alerts - Measures #Device Types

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
| 3 | Go to Alert Event | — |
| 4 | Check the Devices Type measures | — |
| 5 | a. Select Device Type dimension | — |
| 6 | b. Select #Devices Type | — |
| 7 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2411123. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
