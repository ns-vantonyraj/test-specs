---
schema_version: 1
id: TC-3893
title: Scoped view shows hits and hides no-match events per dataset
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
  - C51669558
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Scoped view shows hits and hides no-match events per dataset

## Preconditions

- NAA-enabled STG01 tenant (35120); hit/no-match fixtures ingested; embed holder assigned the scoped role

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | As the embed holder (sudo), open each scoped dataset view. 2. Check hit fixtures are visible and shared no-match fixtures are not. | Per case/dataset, the converted query's hit events are visible and no-match events hidden on the un-narrowed run-scoped result. Note: cfw leg vacuous (network twin) — evidence pending on closed ENG-1480917. |

## Expected Results

- Per case/dataset, the converted query's hit events are visible and no-match events hidden on the un-narrowed run-scoped result. Note: cfw leg vacuous (network twin) — evidence pending on closed ENG-1480917.

## Notes

Migrated from TestRail C51669558. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
