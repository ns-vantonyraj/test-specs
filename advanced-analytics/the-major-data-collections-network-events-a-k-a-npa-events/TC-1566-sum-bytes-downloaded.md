---
schema_version: 1
id: TC-1566
title: Sum - Bytes Downloaded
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
  - C2364412
  jira: []
---

## Objective

Sum - Bytes Downloaded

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
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Network Event | — |
| 4 | 4.Check the Sum - Bytes Downloaded measures | — |
| 5 | a. Select Sum - Bytes Downloaded | — |
| 6 | Click on Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2364412. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events.
