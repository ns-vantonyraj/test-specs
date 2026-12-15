---
schema_version: 1
id: TC-1342
title: Alerts - the src_geo_location should not return null
product: Advanced Analytics
feature: The Major Data Collections Alerts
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
  - C2087592
  jira: []
---

## Objective

Alerts - the src_geo_location should not return null

## Preconditions

- 1. Ingest the test event via the data-qe
- 2. Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | 1. There is no Looker ML Query Error |
| 2 | Open the Explorer | 2. Each of the dimension should have the data. |
| 3 | Go to Alert Event | — |
| 4 | Check the Source measures | — |
| 5 | a. Select src_geo_location | — |
| 6 | Click Run | — |

## Expected Results

- 1. There is no Looker ML Query Error
- 2. Each of the dimension should have the data.

## Notes

Migrated from TestRail C2087592. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Alerts.
