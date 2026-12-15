---
schema_version: 1
id: TC-1648
title: Incident Events - Measures - Formatted Measures
product: Advanced Analytics
feature: The Major Data Collections Incident Events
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
  - C2449472
  jira: []
---

## Objective

Incident Events - Measures - Formatted Measures

## Preconditions

- 1.Ingest the test event via the data-qe
- 2.Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | 1.There is no Looker ML Query Error |
| 2 | 2.Open the Explorer | 2.Each of the dimension and measures should have the data. |
| 3 | 3.Go to Incident Event | — |
| 4 | 4.Check the Formatted measures | — |
| 5 | a. Select Sum - Bytes Downloaded (GB) | — |
| 6 | b. Select Sum - Bytes Downloaded (KB) | — |
| 7 | c. Select Sum - Bytes Downloaded (MB) | — |
| 8 | d. Select Sum - Bytes Uploaded (GB) | — |
| 9 | e. Select Sum - Bytes Uploaded (KB) | — |
| 10 | f. Select Sum - Bytes Uploaded (MB) | — |
| 11 | g. Select Sum - File Size (GB) | — |
| 12 | h. Select Sum - File Size (KB) | — |
| 13 | i. Select Sum - File Size (MB) | — |
| 14 | j. Select Sum - Total Bytes (GB) | — |
| 15 | k. Select Sum - Total Bytes (KB) | — |
| 16 | l. Select Sum - Total Bytes (MB) | — |
| 17 | Click Run | — |

## Expected Results

- 1.There is no Looker ML Query Error
- 2.Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2449472. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
