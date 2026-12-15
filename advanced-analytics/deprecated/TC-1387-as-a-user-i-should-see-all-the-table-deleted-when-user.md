---
schema_version: 1
id: TC-1387
title: As a user I should see all the table deleted when user deprovision the NAA
product: Advanced Analytics
feature: Deprecated
component: deprecated
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C2104658
  jira: []
---

## Objective

As a user I should see all the table deleted when user deprovision the NAA

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | When the user deprovision, |
| 2 | — | All the table deleted, and follow the behaviour of all the event from NAA |

## Expected Results

- When the user deprovision,
- All the table deleted, and follow the behaviour of all the event from NAA

## Notes

Migrated from TestRail C2104658. Source section: Deprecated.
