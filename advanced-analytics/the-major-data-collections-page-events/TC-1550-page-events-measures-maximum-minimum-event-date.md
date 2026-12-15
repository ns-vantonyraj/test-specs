---
schema_version: 1
id: TC-1550
title: Page Events - Measures - Maximum / Minimum Event Date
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
  - C2364076
  jira: []
---

## Objective

Page Events - Measures - Maximum / Minimum Event Date

## Preconditions

- Ingest the test event via the data-qe
- Use the default filter (7 days)

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension and measure should have the data. |
| 3 | Go to Page Event | The date should match the filter |
| 4 | Check the Maximum / Minimum Event Date Measure | e.g. Max : 7/14, Mini: 7/18 |
| 5 | a. Select Maximum / Minimum Event Date Measure | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension and measure should have the data.
- The date should match the filter
- e.g. Max : 7/14, Mini: 7/18

## Notes

Migrated from TestRail C2364076. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
