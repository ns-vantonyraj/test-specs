---
schema_version: 1
id: TC-1366
title: Verify with a combination of different scopes
product: Advanced Analytics
feature: System & Integration Testing RBACv2
component: looker-integration
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2093886
  jira: []
---

## Objective

Verify with a combination of different scopes

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | When there are multiple scopes, it is treated as OR of all the scopes | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2093886. Source section: Looker functionality > System & Integration Testing > RBACv2.
