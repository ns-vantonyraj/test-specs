---
schema_version: 1
id: TC-1501
title: Disassoicate a role with tenant admin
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
  - C2197966
  jira: []
---

## Objective

Disassoicate a role with tenant admin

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

Migrated from TestRail C2197966. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Role tests.
