---
schema_version: 1
id: TC-1535
title: Transaction - Attributes under Bytes section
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
  - C2276031
  jira: []
---

## Objective

Transaction - Attributes under Bytes section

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
| 4 | 4.Check the Bytes related dimensions | — |
| 5 | a. bytes_downloaded | — |
| 6 | b. bytes_uploaded | — |
| 7 | c. total_bytes | — |
| 8 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2276031. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
