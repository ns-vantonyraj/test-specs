---
schema_version: 1
id: TC-1344
title: Transaction event ''Error Type' field should not empty
product: Advanced Analytics
feature: The Major Data Collections Transaction events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2093107
  jira: []
---

## Objective

Transaction event ''Error Type' field should not empty

## Preconditions

- https://netskope.atlassian.net/browse/ENG-392195
- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | Transaction event ''Error Type' field should not empty |
| 2 | 2.Open the Explorer | Make sure the each of the dimension has the data and no query error |
| 3 | 3.Go to Transaction Events | — |
| 4 | 4.Check the Error Type related dimensions | — |
| 5 | Click Run | — |

## Expected Results

- Transaction event ''Error Type' field should not empty
- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2093107. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
