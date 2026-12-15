---
schema_version: 1
id: TC-1360
title: Verify Scope with User group not matching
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
  - C2093880
  jira: []
---

## Objective

Verify Scope with User group not matching

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Should not be able to see events belonging to usergroup | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2093880. Source section: Looker functionality > System & Integration Testing > RBACv2.
