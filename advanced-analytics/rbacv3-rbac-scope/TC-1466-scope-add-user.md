---
schema_version: 1
id: TC-1466
title: Scope - add user
product: Advanced Analytics
feature: RBACv3 RBAC Scope
component: looker-integration
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C2197931
  jira: []
---

## Objective

Scope - add user

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | SQL: | We should see data only related to the user |
| 2 | SELECT | — |
| 3 | rbac_user, | — |
| 4 | scope_hasUsersScope, | — |
| 5 | scope_users, | — |
| 6 | obfs_item.hasObfuscation, | — |
| 7 | obfs_item.obfuscation_fields | — |
| 8 | FROM | — |
| 9 | ns_qe_tenant_35120.rbac_staging_v3 | — |
| 10 | CROSS JOIN UNNEST(obfs) AS t (obfs_item) | — |
| 11 | WHERE | — |
| 12 | obfs_item.data_set = 'naa_alerts' | — |
| 13 | AND rbac_user LIKE '%jersey%' | — |

## Expected Results

- We should see data only related to the user

## Notes

Migrated from TestRail C2197931. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC Scope.
