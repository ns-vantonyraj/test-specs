---
schema_version: 1
id: TC-3883
title: user-blocked-app
product: Advanced Analytics
feature: Pivot / Double Ranks App - Double ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_app_double_ranks_tests.py
    name: TestDoubleRanksEndToEnd::test_pivot_ranks2
traceability:
  covers:
  - C51319411
  jira: []
---

## Objective

user-blocked-app

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C51319411. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > App - Double ranks.
