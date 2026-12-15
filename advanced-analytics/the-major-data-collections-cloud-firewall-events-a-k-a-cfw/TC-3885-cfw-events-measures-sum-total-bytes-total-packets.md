---
schema_version: 1
id: TC-3885
title: CFW Events - Measures - Sum - Total Bytes / Total Packets
product: Advanced Analytics
feature: The Major Data Collections Cloud Firewall events a.k.a CFW events
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51397370
  jira: []
---

## Objective

CFW Events - Measures - Sum - Total Bytes / Total Packets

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
| 3 | 3.Go to Cloud Firewall Event | — |
| 4 | 4.Check the Sum - Total Bytes and Sum - Total Packets measures | — |
| 5 | a. Select Total Bytes dimension | — |
| 6 | b. Select Total Packets dimension | — |
| 7 | c. Select Sum - Total Bytes measures | — |
| 8 | d. Select Sum - Total Packets measures | — |
| 9 | Click Run | — |

## Expected Results

- 1.There is no Looker ML Query Error
- 2.Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C51397370. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Cloud Firewall events a.k.a CFW events.
