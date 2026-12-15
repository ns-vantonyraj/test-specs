---
schema_version: 1
id: TC-1631
title: App Events - Dimensions under UEBA Section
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
  - C2411452
  jira: []
---

## Objective

App Events - Dimensions under UEBA Section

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
| 3 | Go to Alert Event | — |
| 4 | Check the Source related dimensions | — |
| 5 | a.UBA Ap1 | — |
| 6 | b. UBA Ap2 | — |
| 7 | c. UBA Inst1 | — |
| 8 | d. UBA Inst2 | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2411452. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
