---
schema_version: 1
id: TC-1258
title: Simulate the empty BQ Table Field
product: Advanced Analytics
feature: Negative Testing Negative Functional Test
component: looker-negative
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C1981522
  jira: []
---

## Objective

Simulate the empty BQ Table Field

## Preconditions

- Apply the GCP access

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Try to delete BQ table field user value to empty in testing environment | The looker ML should do the error handling and return the error code |

## Expected Results

- The looker ML should do the error handling and return the error code

## Notes

Migrated from TestRail C1981522. Source section: Looker functionality > Negative Testing > Negative Functional Test.
