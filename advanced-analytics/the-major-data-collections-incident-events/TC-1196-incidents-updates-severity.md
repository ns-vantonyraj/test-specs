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
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_update_tests.py
    name: TestIncidentEndToEnd::test_update_severity_and_validate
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
| 1 | Navigate to the Looker | There is no Looker ML Query Error |
| 2 | Open the Explorer | Each of the dimension should have the data. |
| 3 | Go to Incident Event | — |
| 4 | Check the DLP Dimensions | — |
| 5 | a. Select Object Name Dimensions | — |
| 6 | b. Select DLP Incident Severity  Dimensions | — |
| 7 | Click  Run | — |

## Expected Results

- There is no Looker ML Query Error
- Each of the dimension should have the data.

## Notes

Migrated from TestRail C1502680. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
