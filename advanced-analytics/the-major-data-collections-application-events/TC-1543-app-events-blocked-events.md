---
schema_version: 1
id: TC-1543
title: 'App Events - #Blocked Events'
product: Advanced Analytics
feature: The Major Data Collections Application Events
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
  - C2364069
  jira: []
---

## Objective

App Events - #Blocked Events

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
| 3 | Go to Application Event | — |
| 4 | Check the Blocked Events measures | — |
| 5 | a. Select Alert dimension | — |
| 6 | b. Select #Blocked Events | — |
| 7 | Click Run | — |

## Expected Results

- 1. There is no Looker ML Query Error
- 2. Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2364069. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
