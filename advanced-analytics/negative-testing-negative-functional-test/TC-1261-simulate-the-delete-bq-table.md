---
schema_version: 1
id: TC-1261
title: Simulate the delete BQ table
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
  - C1981525
  jira: []
---

## Objective

Simulate the delete BQ table

## Preconditions

- Access the GCP access

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Try to adjust the delete the exiting BQ table | The Looker ML should do the error handling and return the error code |

## Expected Results

- The Looker ML should do the error handling and return the error code

## Notes

Migrated from TestRail C1981525. Source section: Looker functionality > Negative Testing > Negative Functional Test.
