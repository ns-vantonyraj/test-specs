---
schema_version: 1
id: TC-1523
title: Repeat the above tests with transaction events data collection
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
  - C2197988
  jira: []
---

## Objective

Repeat the above tests with transaction events data collection

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | All the above tests should pass |

## Expected Results

- All the above tests should pass

## Notes

Migrated from TestRail C2197988. Source section: Looker functionality > System & Integration Testing > RBACv3 > Different Data collections.
