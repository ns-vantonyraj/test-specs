---
schema_version: 1
id: TC-1257
title: Turn Down BigQuery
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
  - C1981521
  jira: []
---

## Objective

Turn Down BigQuery

## Preconditions

- Apply the GCP access

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Try to config the unknown Big Query | Should see the error message |

## Expected Results

- Should see the error message

## Notes

Migrated from TestRail C1981521. Source section: Looker functionality > Negative Testing > Resilience Testing.
