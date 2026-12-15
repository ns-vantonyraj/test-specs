---
schema_version: 1
id: TC-3890
title: Query-fields vocabulary covers the 9 NAA event types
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
  - C51669555
  jira:
  - id: ENG-1434824
    type: plan
---

## Objective

Query-fields vocabulary covers the 9 NAA event types

## Preconditions

- NAA-enabled STG01 tenant (35120); Looker/Trino access; RBAC v3 API token

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Call the completion API for each of the 9 NAA event types (no aig). 2. Compare the returned field vocabulary against the Dev field-mapping table. | Completion API offers every field the mapping table requires per dataset; aig is not offered. |

## Expected Results

- Completion API offers every field the mapping table requires per dataset; aig is not offered.

## Notes

Migrated from TestRail C51669555. Source section: Looker functionality > System & Integration Testing > RBAC V3 Query Override.
