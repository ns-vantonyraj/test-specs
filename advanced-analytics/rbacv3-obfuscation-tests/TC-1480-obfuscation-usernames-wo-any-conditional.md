---
schema_version: 1
id: TC-1480
title: Obfuscation - Usernames (wo any conditional)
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
  - C2197945
  jira: []
---

## Objective

Obfuscation - Usernames (wo any conditional)

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | All the user related attributes should be obfuscated |

## Expected Results

- All the user related attributes should be obfuscated

## Notes

Migrated from TestRail C2197945. Source section: Looker functionality > System & Integration Testing > RBACv3 > Obfuscation Tests.
