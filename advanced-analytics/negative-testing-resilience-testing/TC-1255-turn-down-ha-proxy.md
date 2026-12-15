---
schema_version: 1
id: TC-1255
title: Turn Down HA Proxy
product: Advanced Analytics
feature: Negative Testing Resilience Testing
component: looker-negative
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C1981519
  jira: []
---

## Objective

Turn Down HA Proxy

## Preconditions

- Apply the GCP access

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Turn down HA proxy by collaborate with PE team | The user should see the error message |

## Expected Results

- The user should see the error message

## Notes

Migrated from TestRail C1981519. Source section: Looker functionality > Negative Testing > Resilience Testing.
