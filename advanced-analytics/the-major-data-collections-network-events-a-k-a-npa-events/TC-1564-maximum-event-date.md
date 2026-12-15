---
schema_version: 1
id: TC-1564
title: Maximum Event Date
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
  - C2364410
  jira: []
---

## Objective

Maximum Event Date

## Preconditions

- v

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Network Event | — |
| 4 | 4.Check the Maximum Event Date measures | — |
| 5 | a. Select Maximum Event Date | — |
| 6 | Click on Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2364410. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events.
