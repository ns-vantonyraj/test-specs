---
schema_version: 1
id: TC-3754
title: domain-#org-blocked
product: Advanced Analytics
feature: Pivot / Double Ranks CFW Pivot Ranks
component: looker-events
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_cfw_ranks_tests.py
    name: TestCFWRanksEndToEnd::test_cfw_ranks_domain_org_blocked
traceability:
  covers:
  - C51318796
  jira: []
---

## Objective

domain-#org-blocked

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

Migrated from TestRail C51318796. Source section: Looker functionality > Events > Looker Features > Pivot / Double Ranks > CFW Pivot Ranks.
