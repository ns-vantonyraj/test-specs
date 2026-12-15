---
schema_version: 1
id: TC-3719
title: npa-domain-site-user-domain-site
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
    name: TestNPARanksEndToEnd::test_network_ranks6
traceability:
  covers:
  - C51318743
  jira: []
---

## Objective

npa-domain-site-user-domain-site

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

Migrated from TestRail C51318743. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > NPA (Network) Pivot ranks.
