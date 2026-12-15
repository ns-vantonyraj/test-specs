---
schema_version: 1
id: TC-1341
title: Page events - the dst_geo_location should not return null
product: Advanced Analytics
feature: The Major Data Collections Page Events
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
  - C2087591
  jira: []
---

## Objective

Page events - the dst_geo_location should not return null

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
| 4 | Check the Destination Location Dimension | — |
| 5 | a. Select Destination Location Dimension | — |
| 6 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C2087591. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
