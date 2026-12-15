---
schema_version: 1
id: TC-1187
title: Attributes under Legal hold Section
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_incident_legalhold
traceability:
  covers:
  - C1502671
  jira: []
---

## Objective

Attributes under Legal hold Section

## Preconditions

- Ingest the event via the data-qe repo

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to the Looker | Make sure the each of the dimension has the data and no query error |
| 2 | Open the Explorer | — |
| 3 | Go to Incident Event | — |
| 4 | Check Legal hold related dimension | — |
| 5 | a. Legal Hold Custodian Email | — |
| 6 | b. Legal Hold Custodian Name | — |
| 7 | c. Legal Hold Destination Application | — |
| 8 | d. Legal Hold Destination Application Instance | — |
| 9 | e. Legal Hold File Name | — |
| 10 | f. Legal Hold File Path | — |
| 11 | g. Legal Hold File Version | — |
| 12 | h. Legal Hold Original File Name | — |
| 13 | i. Legal Hold Profile Name | — |
| 14 | j. Legal Hold Shared Type | — |
| 15 | k. Legal Hold Shared With | — |
| 16 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502671. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
