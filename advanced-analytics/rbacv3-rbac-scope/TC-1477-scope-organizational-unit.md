---
schema_version: 1
id: TC-1477
title: Scope - Organizational unit
product: Advanced Analytics
feature: RBACv3 RBAC Scope
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_cfw_rbac_scope_ou
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_network_rbac_scope_ou
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_alert_rbac_scope_ou
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_page_rbac_scope_ou
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_incidents_rbac_scope_ou
traceability:
  covers:
  - C2197942
  jira: []
---

## Objective

Scope - Organizational unit

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | We should see data from only this OU |
| 2 | — | Supported Scope Query |
| 3 | — | https://docs.google.com/spreadsheets/d/1T1UqwFWG8nvhCiB9bhbA-aGBGpxdBULDVJ1kofBFzPc/edit?gid=0#gid=0 |

## Expected Results

- We should see data from only this OU
- Supported Scope Query
- https://docs.google.com/spreadsheets/d/1T1UqwFWG8nvhCiB9bhbA-aGBGpxdBULDVJ1kofBFzPc/edit?gid=0#gid=0

## Notes

Migrated from TestRail C2197942. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Scope.
