---
schema_version: 1
id: TC-1478
title: Scope JQL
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
    name: TestRBACAll::test_cfw_rbac_scope_freeform_query
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_network_rbac_scope_freeform_query
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_alert_rbac_scope_freeform_query
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_page_rbac_scope_freeform_query
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_incidents_rbac_scope_freeform_query
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_epdlp_rbac_scope_freeform_query
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_txn_rbac_scope_freeform_query
traceability:
  covers:
  - C2197943
  jira: []
---

## Objective

Scope JQL

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | This will work only with limited queries for AA |

## Expected Results

- This will work only with limited queries for AA

## Notes

Migrated from TestRail C2197943. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Scope.
