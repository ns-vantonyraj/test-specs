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
  test_refs:
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_app_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_cfw_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_network_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_devices_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_alert_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_page_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_incidents_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_epdlp_rbac_scope_usergroup
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_txn_rbac_scope_usergroup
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
