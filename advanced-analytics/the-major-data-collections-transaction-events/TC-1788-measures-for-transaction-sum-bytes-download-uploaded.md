---
schema_version: 1
id: TC-1788
title: 'Measures for transaction #Sum - Bytes Download/Uploaded/FileSize/TotalBytes'
product: Advanced Analytics
feature: The Major Data Collections Transaction events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2460599
  jira: []
---

## Objective

Measures for transaction #Sum - Bytes Download/Uploaded/FileSize/TotalBytes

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
| 4 | 4.Check the related Measures | — |
| 5 | a. sum_bytes_downloaded | — |
| 6 | b. sum_bytes_uploaded | — |
| 7 | c. sum_file_size | — |
| 8 | d. sum_total_bytes | — |
| 9 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2460599. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
