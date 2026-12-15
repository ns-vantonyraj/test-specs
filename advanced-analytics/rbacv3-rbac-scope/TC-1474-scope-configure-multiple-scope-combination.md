---
schema_version: 1
id: TC-1474
title: Scope - configure multiple scope combination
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
  - C2197939
  jira: []
---

## Objective

Scope - configure multiple scope combination

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | The result will be "OR" of all the configs |
| 2 | — | EG - app = 'Box' or app = 'Amazon' |

## Expected Results

- The result will be "OR" of all the configs
- EG - app = 'Box' or app = 'Amazon'

## Notes

Migrated from TestRail C2197939. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Scope.
