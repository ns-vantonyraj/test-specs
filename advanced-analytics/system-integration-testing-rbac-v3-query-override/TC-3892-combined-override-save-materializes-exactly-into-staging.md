---
schema_version: 1
id: TC-3892
title: Combined override save materializes exactly into staging
product: Advanced Analytics
feature: System & Integration Testing RBAC V3 Query Override
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51669557
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Combined override save materializes exactly into staging

## Preconditions

- NAA-enabled STG01 tenant (35120); role created with combined overrides; rbac_v3 DAG triggered

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Save the combined override set to the role. 2. Trigger rbac_v3. 3. Read the rbac_staging_v3 row for the role. | JQL map byte-equal to the saved overrides per dataset; compiled SQL keys present; no keys for override-less datasets; legacy global columns empty; rbac_user_update_v3 carries this run's overrides. |

## Expected Results

- JQL map byte-equal to the saved overrides per dataset; compiled SQL keys present; no keys for override-less datasets; legacy global columns empty; rbac_user_update_v3 carries this run's overrides.

## Notes

Migrated from TestRail C51669557. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
