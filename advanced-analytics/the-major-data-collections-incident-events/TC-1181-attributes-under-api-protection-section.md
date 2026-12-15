---
schema_version: 1
id: TC-1181
title: Attributes under API protection Section
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C1502664
  jira: []
---

## Objective

Attributes under API protection Section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | 2.Open the Explorer | — |
| 3 | 3.Go to Incident Event | — |
| 4 | 4.Check API protection related dimension | — |
| 5 | a. Retro Scan Name | — |
| 6 | b. Scan Type | — |
| 7 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502664. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
