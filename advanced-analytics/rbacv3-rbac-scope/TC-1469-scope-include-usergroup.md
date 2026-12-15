---
schema_version: 1
id: TC-1469
title: Scope - include usergroup
product: Advanced Analytics
feature: RBACv3 RBAC Scope
component: looker-integration
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C2197934
  jira: []
---

## Objective

Scope - include usergroup

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | We should see data only related to the users in usergroup |

## Expected Results

- We should see data only related to the users in usergroup

## Notes

Migrated from TestRail C2197934. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Scope.
