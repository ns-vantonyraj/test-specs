---
schema_version: 1
id: TC-1189
title: Attributes under Malsite Section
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
    name: TestIncidentEndToEnd::test_incident_malsite
traceability:
  covers:
  - C1502673
  jira: []
---

## Objective

Attributes under Malsite Section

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
| 4 | Check Malsite related dimension | — |
| 5 | a. Malsite Category | — |
| 6 | b. Malsite City | — |
| 7 | c. Malsite Country | — |
| 8 | d. Malsite Country Code | — |
| 9 | e. Malsite First Seen | — |
| 10 | f. Malsite Last Seen | — |
| 11 | g. Malsite Region | — |
| 12 | h. Malsite Severity | — |
| 13 | i. Malsite Severity ID | — |
| 14 | Click run | — |

## Expected Results

- Make sure the each of the dimension has the data and no query error

## Notes

Migrated from TestRail C1502673. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
