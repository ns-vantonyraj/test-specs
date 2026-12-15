---
schema_version: 1
id: TC-3710
title: npa-action-policy-policy
product: Advanced Analytics
feature: Pivot / Double Ranks NPA (Network) Pivot ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_npa_ranks_tests.py
    name: TestNPARanksEndToEnd::test_network_ranks2
traceability:
  covers:
  - C51318719
  jira: []
---

## Objective

npa-action-policy-policy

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

Migrated from TestRail C51318719. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks.
