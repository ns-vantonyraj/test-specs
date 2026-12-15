---
schema_version: 1
id: TC-1461
title: As a user, I should see the endpoint event dlp_incident_id match to the incident events
product: Advanced Analytics
feature: EPDLP Events MISC
component: looker-events
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_epdlp_incident
traceability:
  covers:
  - C2158729
  jira: []
---

## Objective

As a user, I should see the endpoint event dlp_incident_id match to the incident events

## Preconditions

- Simulate the EPDLP data. Compare with USB/Printer/Network/BlueTooth Control data
- https://docs.google.com/spreadsheets/d/1n8YwwqQ2jwggbtmPptibJdkwLvECqzTxlWELPCmjias/edit?gid=1848614994#gid=1848614994

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2158729. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > EPDLP Events > MISC.
