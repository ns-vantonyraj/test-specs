---
schema_version: 1
id: TC-1472
title: Scope - exclude usergroup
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
  - C2197937
  jira: []
---

## Objective

Scope - exclude usergroup

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | We should see data for users not in usergroup |

## Expected Results

- We should see data for users not in usergroup

## Notes

Migrated from TestRail C2197937. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Scope.
