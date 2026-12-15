---
schema_version: 1
id: TC-1548
title: Page events - Dimensions under Policy section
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
  - C2364074
  jira: []
---

## Objective

Page events - Dimensions under Policy section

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
| 2 | Open the Explorer | Each of the dimension should have the data. |
| 3 | Go to Page Event | — |
| 4 | Check the Policy related dimensions | — |
| 5 | a. Action | — |
| 6 | b. Policy Name | — |
| 7 | c. RBI Template Name | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C2364074. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
