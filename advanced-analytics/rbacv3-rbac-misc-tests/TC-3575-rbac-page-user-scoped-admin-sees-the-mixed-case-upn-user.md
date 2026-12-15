---
schema_version: 1
id: TC-3575
title: RBAC - PAGE user-scoped admin sees the mixed-case UPN user in the role's user list
product: Advanced Analytics
feature: RBACv3 RBAC misc tests
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_rbac_all_tests.py
    name: TestRBACAll::test_page_rbac_scope_user_mixed_case
traceability:
  covers:
  - C50046140
  jira:
  - id: ENG-1230248
    type: plan
  - id: ENG-1344346
    type: plan
  - id: ENG-1252417
    type: plan
---

## Objective

RBAC - PAGE user-scoped admin sees the mixed-case UPN user in the role's user list

## Preconditions

- The standing user NAA-AWS-RBAC-Standing-User-Mixed@netskope.com (UPPERCASE-bearing UPN) exists as a member of NO usergroup.
- A scoped-admin RBACv3 role assigns this user via the user-list data scope only: rbac_staging_v3.scope_users carries the RAW mixed-case entry, and no group/OU/freeform scope can authorize the user's rows, so only the user-scope (scope_users) branch can.
- Page events for the user are ingested with lowercase ur_normalized and scope-neutral app/OU/user_group values (no scoped app, no scoped OU — inherited scoped stamps would authorize the row through the OU/freeform OR-branches and mask the defect).
- Runs on STG01 tenant 35120. Looker user attribute rbac = yes for the scoped admin.
- Automated by: data_qe/tests/raven_tests/raven_rbac_all_tests.py::TestRBACAll::test_page_rbac_scope_user_mixed_case (@pyrobin.case; xfail until the ENG-1252417 scope_users fix deploys, then XPASS)

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ensure the standing user NAA-AWS-RBAC-Standing-User-Mixed@netskope.com exists (idempotent create; member of NO usergroup). | - The scoped admin's page_event query returns the mixed-case user's rows: the lowercase ur_normalized event column must match the RAW scope_users entry. |
| 2 | Send page events for that user: user = raw mixed-case UPN, ur_normalized = lowercase, scope-neutral app/OU values so only the user-scope branch can authorize the row. | - Until the ENG-1252417 scope_users lower() fix deploys, the result is an empty set (test is xfail); XPASS after the fix lands and the mark is removed. |
| 3 | Scope the RBACv3 admin role's user list with the RAW mixed-case email, assign it to the test admin, and wait for the rbac_staging_v3 row whose scope_users contains the raw entry. | — |
| 4 | Query page_event as the scoped admin, filtered to the user's lowercase email. | — |
| 5 | Assert the result set equals exactly {naa-aws-rbac-standing-user-mixed@netskope.com}. | — |

## Expected Results

- - The scoped admin's page_event query returns the mixed-case user's rows: the lowercase ur_normalized event column must match the RAW scope_users entry.
- - Until the ENG-1252417 scope_users lower() fix deploys, the result is an empty set (test is xfail); XPASS after the fix lands and the mark is removed.

## Notes

Migrated from TestRail C50046140. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC misc tests.
