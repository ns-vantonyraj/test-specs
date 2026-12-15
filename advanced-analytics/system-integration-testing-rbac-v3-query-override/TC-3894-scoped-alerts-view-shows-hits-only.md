---
schema_version: 1
id: TC-3894
title: Scoped alerts view shows hits only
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
  - C51669559
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Scoped alerts view shows hits only

## Preconditions

- NAA-enabled STG01 tenant (35120); alert fixtures ingested; embed holder assigned the scoped role

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Poll alert_scope_query until it matches this run's compiled SQL. 2. Open the scoped alerts view as the embed role holder. | Scoped alerts view shows hit fixtures only. |

## Expected Results

- Scoped alerts view shows hit fixtures only.

## Notes

Migrated from TestRail C51669559. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
