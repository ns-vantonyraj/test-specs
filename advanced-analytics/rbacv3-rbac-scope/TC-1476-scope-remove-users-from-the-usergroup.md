---
schema_version: 1
id: TC-1476
title: Scope - remove users from the usergroup
product: Advanced Analytics
feature: RBACv3 RBAC Scope
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2197941
  jira: []
---

## Objective

Scope - remove users from the usergroup

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | We should not see data from removed users |

## Expected Results

- We should not see data from removed users

## Notes

Migrated from TestRail C2197941. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Scope.
