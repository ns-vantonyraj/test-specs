---
schema_version: 1
id: TC-3759
title: Incident update - change severity
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_update_tests.py
    name: TestIncidentEndToEnd::test_update_severity_and_validate
traceability:
  covers:
  - C51318864
  jira: []
---

## Objective

Incident update - change severity

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | generate a batch of incidents sharing an object id | — |
| 2 | mark incident in batch with latest timestamp | — |
| 3 | post batch (by placing into  kafka) | — |
| 4 | call API (using objectid ) to  update the incident batch. Request severity field change (eg. Low to high) | — |
| 5 | retrieve the batch using object-id | — |
| 6 | Verify that the severity update was applied to the incident in the batch with latest timestamp | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C51318864. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
