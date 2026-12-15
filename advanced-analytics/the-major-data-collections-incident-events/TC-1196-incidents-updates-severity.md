---
schema_version: 1
id: TC-1196
title: Incidents Updates - Severity
product: Advanced Analytics
feature: The Major Data Collections Incident Events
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
  - C1502680
  jira: []
---

## Objective

Incidents Updates - Severity

## Preconditions

- 1.Ingest the event via the data-qe repo
- 2.Use the default filter

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | 1.Navigate to the Looker | 1.There is no Looker ML Query Error |
| 2 | 2.Open the Explorer | 2.Each of the dimension should have the data. |
| 3 | 3.Go to Incident Event | — |
| 4 | 4.Check the DLP Dimensions | — |
| 5 | a. Select Object Name Dimensions | — |
| 6 | b. Select DLP Incident Severity  Dimensions | — |
| 7 | 5.Click  Run | — |

## Expected Results

- 1.There is no Looker ML Query Error
- 2.Each of the dimension should have the data.

## Notes

Migrated from TestRail C1502680. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
