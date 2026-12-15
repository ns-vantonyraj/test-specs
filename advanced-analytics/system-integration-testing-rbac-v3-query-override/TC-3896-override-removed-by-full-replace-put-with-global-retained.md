---
schema_version: 1
id: TC-3896
title: Override removed by full-replace PUT with global retained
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
  - C51669561
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Override removed by full-replace PUT with global retained

## Preconditions

- NAA-enabled STG01 tenant (35120); role created with alerts override + global query; 2 manual trigger pairs

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Create role with {alerts: Workday} override + global app eq 'Box'. 2. Trigger rbac_v3; verify before-removal staging row (override + global compiled). 3. PUT removal ({} + global); trigger again; verify after-removal row. | Before-removal row: override JQL/SQL keys + global SQL entry. After-removal row: override keys gone, global-derived SQL entry retained. |

## Expected Results

- Before-removal row: override JQL/SQL keys + global SQL entry. After-removal row: override keys gone, global-derived SQL entry retained.

## Notes

Migrated from TestRail C51669561. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
