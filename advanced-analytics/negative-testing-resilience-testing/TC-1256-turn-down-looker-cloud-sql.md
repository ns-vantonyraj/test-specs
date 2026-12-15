---
schema_version: 1
id: TC-1256
title: Turn Down Looker Cloud SQL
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
  - C1981520
  jira: []
---

## Objective

Turn Down Looker Cloud SQL

## Preconditions

- Apply the GCP access

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Try to config the unknown Looker Cloud SQL access | The user suppose to see the error message |

## Expected Results

- The user suppose to see the error message

## Notes

Migrated from TestRail C1981520. Source section: Looker functionality > Negative Testing > Resilience Testing.
