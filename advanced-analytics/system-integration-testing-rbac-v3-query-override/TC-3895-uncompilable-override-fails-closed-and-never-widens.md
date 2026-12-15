---
schema_version: 1
id: TC-3895
title: Uncompilable override fails closed and never widens the dataset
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
  - C51669560
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Uncompilable override fails closed and never widens the dataset

## Preconditions

- NAA-enabled STG01 tenant (35120); per-TC role created via create_role_rbac_v3

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Save an override that cannot compile (x_policy_name eq ... on alerts). 2. Trigger rbac_v3. 3. Inspect the staging row and the applied view. | Save is rejected 400 (fail-close at save) or, if accepted, staging keeps the JQL key with no SQL key and the applied view returns 0 rows — the dataset is never widened. |

## Expected Results

- Save is rejected 400 (fail-close at save) or, if accepted, staging keeps the JQL key with no SQL key and the applied view returns 0 rows — the dataset is never widened.

## Notes

Migrated from TestRail C51669560. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
