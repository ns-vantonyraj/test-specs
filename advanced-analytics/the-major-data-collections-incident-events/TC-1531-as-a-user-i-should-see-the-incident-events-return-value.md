---
schema_version: 1
id: TC-1531
title: As a user, I should see the incident events return value for shared_credential_user
product: Advanced Analytics
feature: The Major Data Collections Incident Events
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_shared_credential_user_incident
traceability:
  covers:
  - C2239108
  jira: []
---

## Objective

As a user, I should see the incident events return value for shared_credential_user

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2239108. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
