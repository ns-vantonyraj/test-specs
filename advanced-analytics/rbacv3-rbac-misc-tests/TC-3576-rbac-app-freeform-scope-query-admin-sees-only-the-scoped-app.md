---
schema_version: 1
id: TC-3576
title: RBAC - APP freeform scope-query admin sees only the scoped app
product: Advanced Analytics
feature: RBACv3 RBAC misc tests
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
    name: TestRBACAll::test_app_rbac_scope_user
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_app_rbac_scope_usergroup
traceability:
  covers:
  - C50046141
  jira:
  - id: DTE-9932
    type: plan
---

## Objective

RBAC - APP freeform scope-query admin sees only the scoped app

## Preconditions

- A scoped-admin RBACv3 role with a freeform (scope-query) data scope — (app eq Box) or (device_name eq SanDisk), OR-combined in one scope-query entry — is assigned to the test admin (naa-automation-rbac@netskope.com).
- APP events are ingested for per-run unique users with app = Box (the scoped app).
- Runs on STG01 tenant 35120. Looker user attribute rbac = yes for the scoped admin.
- Automated by: data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_app_rbac_scope_freeform_query (@pyrobin.case)

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest APP events for the scoped app (Box). | - The freeform (scope-query) branch authorizes app_event rows for the scoped app only. |
| 2 | Verify the rbac_staging_v3 row's scope_organization_unit_query contains 'app eq Box'. | - The unfiltered app set returned to the scoped admin is exactly {Box}. |
| 3 | Query app_event as the scoped admin with no app prefilter. | - The staging row carries the scope query string. |
| 4 | Assert the returned app set equals exactly {Box}. | — |

## Expected Results

- - The freeform (scope-query) branch authorizes app_event rows for the scoped app only.
- - The unfiltered app set returned to the scoped admin is exactly {Box}.
- - The staging row carries the scope query string.

## Notes

Migrated from TestRail C50046141. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC misc tests.
