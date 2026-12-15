---
schema_version: 1
id: TC-1165
title: Transaction - Attributes under Alert section
product: Advanced Analytics
feature: The Major Data Collections Transaction events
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
  - C1502642
  jira: []
---

## Objective

Transaction - Attributes under Alert section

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
| 3 | 3.Go to Transaction Events | — |
| 4 | 4.Check the  related dimensions | — |
| 5 | a. alert_name | — |
| 6 | b. alert_type | — |
| 7 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502642. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
