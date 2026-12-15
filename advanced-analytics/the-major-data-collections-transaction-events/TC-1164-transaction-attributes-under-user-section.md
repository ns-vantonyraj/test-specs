---
schema_version: 1
id: TC-1164
title: Transaction - Attributes under User section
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
  - C1502641
  jira: []
---

## Objective

Transaction - Attributes under User section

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
| 4 | 4.Check the User  related dimensions | — |
| 5 | a. browser | — |
| 6 | b. browser_version | — |
| 7 | c. device_type | — |
| 8 | d. organization_unit | — |
| 9 | e. os f. user | — |
| 10 | g. user_group | — |
| 11 | h. user_ip | — |
| 12 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502641. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
