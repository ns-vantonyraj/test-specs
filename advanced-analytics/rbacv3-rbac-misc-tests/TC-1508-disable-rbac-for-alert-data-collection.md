---
schema_version: 1
id: TC-1508
title: Disable RBAC for Alert data collection
product: Advanced Analytics
feature: RBACv3 RBAC misc tests
component: looker-integration
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2197973
  jira: []
---

## Objective

Disable RBAC for Alert data collection

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Alert should not show up in AA drop down |

## Expected Results

- Alert should not show up in AA drop down

## Notes

Migrated from TestRail C2197973. Source section: Looker functionality > System & Integration Testing > RBACv3 > RBAC misc tests.
