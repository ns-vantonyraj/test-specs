---
schema_version: 1
id: TC-1556
title: 'Measures - #Applications'
product: Advanced Analytics
feature: The Major Data Collections Network events a.k.a NPA events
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
  - C2364402
  jira: []
---

## Objective

Measures - #Applications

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
| 3 | Go to Network Event | — |
| 4 | Check the Application measures | — |
| 5 | a. Select Application dimension | — |
| 6 | b. Select #Applications | — |
| 7 | Click Run | — |

## Expected Results

- 1. There is no Looker ML Query Error
- 2. Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2364402. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events.
