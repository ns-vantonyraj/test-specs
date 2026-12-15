---
schema_version: 1
id: TC-1169
title: Transaction - Attributes under Policy section
product: Advanced Analytics
feature: The Major Data Collections Transaction events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C1502646
  jira: []
---

## Objective

Transaction - Attributes under Policy section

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
| 4 | 4.Check the Policy related dimensions | — |
| 5 | a. action | — |
| 6 | b. action_taken_yes_no | — |
| 7 | c. policy_name | — |
| 8 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502646. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
