---
schema_version: 1
id: TC-1482
title: Obfuscation - User IPs  (wo any conditional)
product: Advanced Analytics
feature: RBACv3 Obfuscation Tests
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
  - C2197947
  jira: []
---

## Objective

Obfuscation - User IPs  (wo any conditional)

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | All the userip related attributes should be obfuscated |

## Expected Results

- All the userip related attributes should be obfuscated

## Notes

Migrated from TestRail C2197947. Source section: Looker functionality > System & Integration Testing > RBACv3 > Obfuscation Tests.
