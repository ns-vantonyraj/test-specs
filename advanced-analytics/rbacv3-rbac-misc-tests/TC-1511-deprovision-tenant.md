---
schema_version: 1
id: TC-1511
title: Deprovision tenant
product: Advanced Analytics
feature: RBACv3 RBAC misc tests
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
  - C2197976
  jira: []
---

## Objective

Deprovision tenant

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Tenant related tables are deleted |

## Expected Results

- Tenant related tables are deleted

## Notes

Migrated from TestRail C2197976. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC misc tests.
