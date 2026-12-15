---
schema_version: 1
id: TC-3897
title: Unconverted global pasted into every override is rejected (negative)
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
  - C51669562
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Unconverted global pasted into every override is rejected (negative)

## Preconditions

- NAA-enabled STG01 tenant (35120); per-TC role created via create_role_rbac_v3

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Save app eq 'Box' as a per-dataset override on all 9 datasets (unconverted pasted form). 2. Inspect the save response. | Save is rejected 400 (fields invalid on transaction/devices/endpoint fail-close datasets) — never stored, never widens a dataset. |

## Expected Results

- Save is rejected 400 (fields invalid on transaction/devices/endpoint fail-close datasets) — never stored, never widens a dataset.

## Notes

Migrated from TestRail C51669562. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
