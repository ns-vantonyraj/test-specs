---
schema_version: 1
id: TC-3393
title: Repeat the above tests with Device data collection
product: Advanced Analytics
feature: RBACv3 Different Data collections
component: looker-integration
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_looker_dimension_sweep_tests.py
    name: TestLookerDimensionSweep::test_dimension_sweep
traceability:
  covers:
  - C2467764
  jira: []
---

## Objective

Repeat the above tests with Device data collection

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

Migrated from TestRail C2467764. Source section: Looker functionality > System & Integration Testing > RBACv3 > Different Data collections.
