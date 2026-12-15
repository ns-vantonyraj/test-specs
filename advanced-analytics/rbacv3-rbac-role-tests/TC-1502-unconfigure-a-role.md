---
schema_version: 1
id: TC-1502
title: Unconfigure a role
product: Advanced Analytics
feature: RBACv3 RBAC Role tests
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
  - C2197967
  jira: []
---

## Objective

Unconfigure a role

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | No more RBAC associated with this tenant user |

## Expected Results

- No more RBAC associated with this tenant user

## Notes

Migrated from TestRail C2197967. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Role tests.
