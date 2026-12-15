---
schema_version: 1
id: TC-1365
title: Verify scope with different custom queries with OR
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
  - C2093885
  jira: []
---

## Objective

Verify scope with different custom queries with OR

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify with queries like "app qe 'Box' or access_method eq 'API Connector'" etc. | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2093885. Source section: Looker functionality > System & Integration Testing > RBACv2.
