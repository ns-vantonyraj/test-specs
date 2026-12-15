---
schema_version: 1
id: TC-1555
title: Attributes under Application CCI Section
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
  - C2364398
  jira: []
---

## Objective

Attributes under Application CCI Section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open the Explorer | — |
| 3 | 3 .Go to Network Event | — |
| 4 | Check the Ápplication CCI related dimensions | — |
| 5 | a.CCI Application Category | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2364398. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Network events a.k.a NPA events.
