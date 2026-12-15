---
schema_version: 1
id: TC-1330
title: Page events - the src_geo_location should not return null
product: Advanced Analytics
feature: The Major Data Collections Page Events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_page_tests.py
    name: TestRavenEndToEnd::test_page_source_location_does_not_null
traceability:
  covers:
  - C2084739
  jira: []
---

## Objective

Page events - the src_geo_location should not return null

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
| 4 | Check the Source Location Dimension | — |
| 5 | a. Select Source Location Dimension | — |
| 6 | Click Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C2084739. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Page Events.
