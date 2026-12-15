---
schema_version: 1
id: TC-3898
title: Negation filter applied with questioned meaning (no-space neq)
product: Advanced Analytics
feature: System & Integration Testing RBAC V3 Query Override
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51669563
  jira:
  - id: ENG-1434824
    type: plan
  - id: ENG-1499249
    type: plan
---

## Objective

Negation filter applied with questioned meaning (no-space neq)

## Preconditions

- NAA-enabled STG01 tenant (35120); per-TC role created via create_role_rbac_v3

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Save page_events override: usergroup neq'aws-usergroup-standing-rbac' (no space, as customers type it). 2. Trigger rbac_v3. 3. Read the staging row's compiled SQL. | Contract pending Dev ruling (ENG-1499249): observed compile is EXISTS(... group_id_normalized <> 'X') = 'user has at least one group other than X' — a user in {X, A} still passes; is that intended? Re-enable this TC with a recast contract after the ruling. |

## Expected Results

- Contract pending Dev ruling (ENG-1499249): observed compile is EXISTS(... group_id_normalized <> 'X') = 'user has at least one group other than X' — a user in {X, A} still passes; is that intended? Re-enable this TC with a recast contract after the ruling.

## Notes

Migrated from TestRail C51669563. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
