---
schema_version: 1
id: TC-1617
title: As a user, I should see the object_name dimension query properly for incident events when user
  attribute tenant_privacy_field_object enabled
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
  - path: data_qe/tests/raven_tests/raven_incidents_tests.py
    name: TestIncidentEndToEnd::test_object_name_incident
traceability:
  covers:
  - C2402106
  jira: []
---

## Objective

As a user, I should see the object_name dimension query properly for incident events when user attribute tenant_privacy_field_object enabled

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Update the User Attribute tenant_privacy_field_object to True | — |
| 2 | Select the object_name dimension from the Incident view | — |
| 3 | Query | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2402106. Source section: Looker functionality > Events > Data Collections > The Major Data Collections > Incident Events.
