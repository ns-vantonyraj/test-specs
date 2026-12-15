---
schema_version: 1
id: TC-1553
title: App Events - Maximum Event Date
product: Advanced Analytics
feature: The Major Data Collections Application Events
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
  - C2364391
  jira: []
---

## Objective

App Events - Maximum Event Date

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
| 3 | Go to Application Event | — |
| 4 | Check the Maximum/Minimum Event Date measures | — |
| 5 | a. Select Maximum Event Date | — |
| 6 | b. Select Minimum Event Date | — |
| 7 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measures should have the data.

## Notes

Migrated from TestRail C2364391. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Application Events.
