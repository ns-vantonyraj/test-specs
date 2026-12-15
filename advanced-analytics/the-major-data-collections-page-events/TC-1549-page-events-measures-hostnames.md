---
schema_version: 1
id: TC-1549
title: 'Page Events - Measures - # Hostnames'
product: Advanced Analytics
feature: The Major Data Collections Page Events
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
  - C2364075
  jira: []
---

## Objective

Page Events - Measures - # Hostnames

## Preconditions

- Ingest the test event via the data-qe
- Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measures should have the data. |
| 3 | Go to Page Event | — |
| 4 | Check the Hostname measures | — |
| 5 | a. Select Hostname dimension | — |
| 6 | b. Select #Hostnames | — |
| 7 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2364075. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
