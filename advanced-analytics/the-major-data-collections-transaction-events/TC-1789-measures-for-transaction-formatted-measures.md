---
schema_version: 1
id: TC-1789
title: 'Measures for transaction #Formatted Measures'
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
  - C2460600
  jira: []
---

## Objective

Measures for transaction #Formatted Measures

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
| 5 | a. sum_bytes_downloaded_gb | — |
| 6 | b. sum_bytes_downloaded_kb | — |
| 7 | c. sum_bytes_downloaded_mb | — |
| 8 | d. sum_bytes_uploaded_gb | — |
| 9 | e. sum_bytes_uploaded_kb | — |
| 10 | f. sum_bytes_uploaded_mb | — |
| 11 | g. sum_file_size_gb | — |
| 12 | h. sum_file_size_kb | — |
| 13 | i. sum_file_size_mb | — |
| 14 | j. sum_total_bytes_gb | — |
| 15 | k. sum_total_bytes_kb | — |
| 16 | l. sum_total_bytes_mb | — |
| 17 | Click Run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C2460600. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Transaction events.
