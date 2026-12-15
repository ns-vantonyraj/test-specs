---
schema_version: 1
id: TC-3891
title: Query validation accepts mapped fields and rejects unknown
product: Advanced Analytics
feature: System & Integration Testing RBAC V3 Query Override
component: looker-integration
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51669556
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Query validation accepts mapped fields and rejects unknown

## Preconditions

- NAA-enabled STG01 tenant (35120); RBAC v3 API token

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Call the query-validation API per event type with a well-formed query on a mapped field. 2. Repeat with a query on an unknown field. | Mapped-field query validates; unknown-field query does not. Note: 'ne' operator is accepted (documented live discrepancy). |

## Expected Results

- Mapped-field query validates; unknown-field query does not. Note: 'ne' operator is accepted (documented live discrepancy).

## Notes

Migrated from TestRail C51669556. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
