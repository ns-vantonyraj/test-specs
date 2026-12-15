---
schema_version: 1
id: TC-3899
title: organization_unit startswith saves and compiles to right-anchored like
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
  - C51669564
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

organization_unit startswith saves and compiles to right-anchored like

## Preconditions

- NAA-enabled STG01 tenant (35120); per-TC role created via create_role_rbac_v3; ENG-1468311 fix present

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Save organization_unit startswith '<hit-OU>' override (5 datasets). 2. Trigger rbac_v3. 3. Verify the staging row's JQL/SQL maps. | Save returns 200; staging row has 5 startswith JQL keys and 5 right-anchored like SQL keys (like 'value%'); no global entry. |

## Expected Results

- Save returns 200; staging row has 5 startswith JQL keys and 5 right-anchored like SQL keys (like 'value%'); no global entry.

## Notes

Migrated from TestRail C51669564. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
